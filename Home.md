Common Threads
---

This wiki will house information about the project as well as where to find further information.

### Table of Contents
* [Branching Rules](branching-rules)
* [Merging Rules](merging-rules)
* [Style Guides](style-guides)
* [Quick Docs](quick-docs)

### Summary of Workflow
1) Issue is created
    a) With Designers
    b) Found on own
    c) During Sprint Meeting
2) It is prioritized and Assigned in Sprint Planning
3) Branch is created off of `Dev`
    a) Development Starts
    b) Tests are written and pass
    c) Any other transient errors are fixed
4) Branch is Pull Requested back into `Dev`
    a) Travis CI passes
    b) Reviewers Approve Code

...

5) After N issues have been merged and It works with UI and API New Feature Branch
    a) Merge `Dev` into `master`
    b) Create New Branch `feature#`
