How ranks are intended to work:

  * positive variable rank indicates at which level of CLet a variable is
    existentially bound.  They are like reverse de Bruijn indices, i.e. they
    grow to the inside rather than to the outside.  Positive ranks are tracked
    by the generalisation engine in `state.pool` (see below).

  * variables with ranks 0 are considered unregistered, i.e. unknown to the
    unifier and generalisation engine.  Fresh variables with 0 rank are created
    by the client.  Variables must be registered before being used.  Variables
    with rank 0 should never appear in generalisation engine or the unifier.

  * variables with rank -1 are considered generic.  Generic variables without
    structure are quantifiers - they should be listed in a forall.  Conversely,
    every variable listed in a forall must have rank -1 and no structure.  (That
    second invariant might be temporarily invalidated when unifying inferred
    type of a let-bound term with a type annotation on the let-binder - see
    `SolverLo`.)  Generic variables can also have structure - these variables
    form a structure of a quantified type with quantifiers at (some of) the
    leaves.  I am confused about nesting of non-generic variables inside generic
    variables and vice versa.  I've dedicated a separate bullet point to this
    towards the end, once all the other facts are established.

  * `state.young` stores the current rank

  * `state.pool` is an array that stores variables registered at each rank.
    Unifier updates the ranks but not this array.  Indices of the array are from
    `1` to `state.young`, which means that no-registered variables (those with
    rank 0) are not stored in the pool.

  * comment in inferno source code says:

    > The rank of a variable is set to the current rank when the variable is
    > first created. During the lifetime of a variable, its rank can only
    > decrease.

    Importantly, freshly created variables have rank 0 and when they are
    registered their rank increases to `state.young`.  A variable that is being
    registered must have rank 0 - already registered variables cannot be
    registered again.  Quantifiers can only be instantiated, not registered.

  * during unification lower rank is picked.  There's a potential pitfall here:
    if we unify a registered variable with a quantifier the resulting rank will
    be -1.  **Question:** does this actually happen during typechecking?  I
    imagine this could happen when unifying a let signature with a type inferred
    for the bound term.

  * During generalisation the engine performs downward and upward propagation.
    (These are now marked with comments in `Generalize`).  In original inferno
    these worked like this:

    - Downward propagation updates a child's rank, based on its father rank;
      there is no need for a child's rank to exceed its father's rank.

    - Upward propagation updates a father's rank, based the ranks of all of its
      children: there is no need for a father's rank to exceed the maximum of
      its children's ranks.  (Note: 1 (denoted as `base_rank`) is taken as the
      initial accumulator value for the fold performed in upward propagation,
      since it's a neutral element of `max`.)

    Further comment in inferno states:

    > It may be worth noting that downward propagation is required, as (for
    > instance) [instantiate] assumes that a non-generic variable cannot have
    > generic children. Upward propagation is an optional optimization; without
    > it, we would perform slightly more copying, but that would be harmless.

    This is true in inferno but seems the other way around in FreezeML(X):
    commenting out downward propagation doesn't break any of the existing
    examples, but commenting out upward propagation breaks a lot of code.

    In FreezeML(X) (and inferno) when we encounter a non-generic variable during
    instantiation we just return it without copying.  In FreezeML(X) however it
    is possible (and allowed) that a non-generic variable contains nested
    quantified types and thus generic variables.  What it should never contain
    are unbound quantifiers, because then these quantifiers won't get
    instantiated.  (It wouldn't even be clear how to instantiate them - if they
    are unbound it means they are not on the witnesses list.)  However, I don't
    understand how downward propagation would prevent this.  If a non-generic
    variable (say, of rank 2) contains a generic child (of rank -1) then
    downward propagation would not affect the child's rank in any way since the
    rank can only decrease but not increase, and thus a call to `adjust_rank`
    would do nothing.  I also don;t understand why commenting out downward
    propagation does not break any of the FreezeML(X) examples, but breaks
    things in original inferno.

    As for upward propagation the reason why things get complicated in
    FreezeML(X) is because variables nested inside non-generic variables are
    allowed to have rank -1.  Concretely, if a variable's structure is a
    quantified type with no free variables then all its children have rank -1.
    In this situation applying inferno upward propagation leads to father
    receiving rank `-1`.  The problem here is that, depending on the situation,
    this may or may not be the right thing to do:

      1. It definitely isn't the right thing to do if a variable whose all
         children are generic is in the `state.pool`.  If a variable with
         negative rank ends up being in the pool it will lead to an exception
         because ranks are used to index `sorted` array.

      2. However, if a variable has only generic children and itself appears
         inside a quantified type but is *not* in the pool then it should
         receive rank -1, i.e. it should be marked as generic.

    Until now I have only encountered situations described in the first bullet
    point so haven't bothered with dealing with the second bullet.  My idea for
    a solution is that if a variable contains only generic children then it
    should keep its current rank unchanged.  **I am not convinced that my
    current implementation of this is correct.**

    This also interacts with generalisation.  If a variable has only generic
    children and we keep its rank unchanged this can result in variable being
    generalised.  Concretely, a variable representing `(∀ a. a → a) → (∀ a. a →
    a)` (type of `auto`) may have rank 2 while all of its children have rank -1
    (see [here](https://github.com/jstolarek/inferno/issues/6#issuecomment-725511804)).
    If we are exiting a rank 2 let then this variable will be generalised and
    receive rank -1.  We are now in a situation where we don't have any
    quantifiers in a type and a generic variable appears at the top level of a
    type.  Moreover, because this is the type of a let-bound term it will have
    incorrect negative rank.  See bugs #9 and #6 and comment in `SolverLo`.
    Solution I applied is to set unbound generic variables in the inferred type
    to the current rank.

  * Finally, let's go back to nesting of generic and non-generic variables.  I
    am confused as to when this exactly is permitted.  The guiding principle is
    that variables marked as generic (rank -1) are copied as part of
    instantiation, whereas non-generic variables are preserved without copying.

    - In a quantified type all variables that form the structure of a type
      should be generic to ensure they are copied during instantiation.

    - But at the same type it is fine for a generic variable to contain a
      non-generic one, e.g. type `Int` is represented as non-generic variable
      with non-recursive structure.  But what if the structure of non-generic
      variable was recursive?  I see no reason to disallow this but I have not
      identified a case where this arises.

    - Non-generic variables are not copied and not traversed recursively during
      instantiation.  What if a non-generic variable contains a nested
      quantified type?  I believe this is correct, as long as there are no
      unbound quantifiers - c.f. `G.all_generic_vars_bound` assertions in
      `SolverLo`.

    - There was also bug #9 that caused problems when dealing with unquantified
      types.  See comment on line 320 in `SolverLo`, that explains when such
      situations arise, and [this
      comment](https://github.com/jstolarek/inferno/issues/9#issuecomment-733656421)
      that explains currently used solution.
