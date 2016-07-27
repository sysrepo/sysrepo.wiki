**Any contributions to the sysrepo datastore code base are welcome**. However, there are some rules that need to be followed:

1. **Introduce yourself.** Please subscribe to [sysrepo-devel mailing list](http://lists.sysrepo.org/listinfo) and announce that you'll be a new contributor.
2. **Select a task.** There is plenty of work that needs to be done on several fronts (from the highest priority to the lowest):
    * _Bugs_: [issues](https://github.com/sysrepo/sysrepo/issues) marked with the `bug` label with no assignee.
    * _Enhancements_: [issues](https://github.com/sysrepo/sysrepo/issues) marked with the `enhancement` label with no assignee.
    * _New features_: Listed in the [TODO list](https://github.com/sysrepo/sysrepo/wiki/TODO-List).
    * _Your ideas_: Discuss them on the [sysrepo-devel mailing list](http://lists.sysrepo.org/listinfo), we are definitely open to them!
3. **Assign the task.** For _Bugs_ and _Enhancements_ use the assign button on the GitHub page. For _New features_, please write to the [sysrepo-devel mailing list](http://lists.sysrepo.org/listinfo).
4. **Write the code.** Fork sysrepo to your GitHub account and start coding. In sysrepo code, we tend to follow the [libyang coding style](https://github.com/CESNET/libyang/blob/master/CODINGSTYLE) with some minor exceptions. Read some code and try to get familiar with the existing style.
5. **Write the tests.** This is a very important step that cannot be skipped, not even for bugfixes. Always have your code covered by unit tests. Once you open a pull request, [Codecov](https://codecov.io/github/sysrepo/sysrepo?branch=master) will automatically measure your code coverage. If your new code is not covered enough (in general at least to 75%), it cannot be merged.
6. **Open a pull request.** For bugs, open it into `master` branch, for all other tasks into `devel` branch. We merge `devel` into `master` regularly, after some testing period.
7. **Wait for review and address the comments.** The reviewers sometimes tend to be too strict. Bear with them. The ultimate goal of all of us is a great code quality.