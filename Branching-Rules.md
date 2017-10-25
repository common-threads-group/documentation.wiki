### Branches
The collaborator will then create a branch from the `Dev` branch, this allows the collaborator to work on the task and make changes to the project without affecting the **master** branch.  If the issue you are working on is dependent on a branch that has not yet been merged into master, you will create a branch from master, merge the branch your issue is dependent on into the newly created branch, then implement your issue.  

* Keep Master Clean ( i.e. Do **not** push breaking changes to master)
* Merge branches into `Dev`. Then merge `Dev` into master when a feature is done.
* Issue specific branch names.
    * Branch names should follow pattern: `<name>-issue<issue #>-<issue description>` (ex: `nickH-issue32-sendPicturesToS3`)
    * For hot fixes branch name should follow pattern: `<name>-issueX-<hotfix description>` (ex: `nickH-issueX-removeReturn`)
    * Hot fixes are quick changes where the overhead of creating an issue is too much
* Special Branches:
    * Master - Master is reserved for the latest full features only
        * Do *NOT* push breaking changes to `master`
    * Dev - area for dev work. Used for working on different features
    * FeatureV# - Used to store previous working features. Where # is the feature number
        * After merging to `master`, `git checkout -b featureV#` to save working versions
        * Hopefully we can get each feature branch to match up in each directory *(i.e. feature3 in web-ui is compatable with feature3 in api-server)*
