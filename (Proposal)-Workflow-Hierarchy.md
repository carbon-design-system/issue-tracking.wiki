1. *Labels* are used to put work into broad categories of ongoing initiatives - e.g. "Patterns", "Governance"
2. *Projects* are, potentially large, multifaceted pieces of work that have a defined scope for completion
3. *Epics* are a type of issue (signified by a label) that are used to break down projects into a few pieces of well-described work. They should include a checkbox list of required tasks necessary for overall completion.
4. *Issues* are the granular tasks necessary to complete an epic.
5. *Milestones* are specific Carbon releases (e.g. `10.1`, `10.2`, etc)

As an example...

* Patterns
   * UI Shell
      * MVP UI Shell Epic with clear scope, attached to `Milestone 10.2`
         * Issue
         * Issue
         * Issue
      * UI Shell Panels Epic with clear scope, attached to `Milestone 10.3`
         * Issue
         * Issue
         * Issue

In this example, the `UI Shell` project would span two releases, and would then be "complete". The `Patterns` initiative would be ongoing.