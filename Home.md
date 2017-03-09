# Development and Releases workflow

Our Git workflow is based on the [Trunk/Cactus workflow](https://barro.github.io/2016/02/a-succesful-git-branching-model-considered-harmful). We have, obviously, considered other workflows including the infamous [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/), however with a highly dynamic team of contributors of various levels of experience, GitFlow was not the easiest thing to introduce.

## Development
### QLACK team members
_This is for long-term contributors, being members of the QLACK Development team on GitHub._

If you want to use any QLACK module for development, you simply `clone` the `master` branch of the respective repo. Since `master` is the default branch name in Git (unless you specify otherwise) there is nothing special here other than e.g. `git clone https://github.com/eurodyn/Qlack2.git`.

In order to quickly export all QLACK repos we provide a few utility scripts under [QLACK-GHUtils](https://github.com/eurodyn/Qlack2-GHUtils). If you're on Windows, we strongly recommend [Cygwin](https://www.cygwin.com/) or similar.

### Third-party contributions
You may fork the repo you want to contribute and issue Pull Requests against the `master` branch. A team member will promptly review your PR and either merge it or suggest additional changes.

### Version check
Please note that after we have tagged a particular release *we do not* automatically bump the version attribute of the respective `pom.xml` to `-SNAPSHOT`. This is to ease future releases and to avoid releasing new versions with no changes. So, before you push your changes to any repo, *please check* that the project for which you are about to push your commit is on `-SNAPSHOT` status; if it is not, please push the updated `pom.xml` as part of your push.

## Release process
1. Make sure you have the latest commits from all `master` branches.
2. Update `-SNAPSHOT` project artifacts to releases, e.g. `mvn versions:set -DnewVersion=2.0.0`
3. Update QLACK dependencies in all modules to use the new releases, e.g. `mvn versions:use-releases -Dincludes=com.eurodyn.qlack2*`
4. Verify that no `-SNAPSHOT` references exist, e.g. `grep -R --include="pom.xml" SNAPSHOT .`
5. Build and make sure all tests pass.
6. Commit in your local `master` and push.
7. Git tag with the new version, push your tag.

## Patches & Hotfixes
To create a patch or a hotfix for a previous version:

1. Checkout the tag you need to base your hotfix on.
2. Create a new branch named after the version number of your hotfix. For example, if the current version is 2.1.2 and you need to create a hotfix on 2.1.0, you should name your branch as 2.1.0.1.
3. Perform your changes, build and make sure all tests pass.
4. Commit your changes to 2.1.0.1.
5. Push 2.1.0.1 branch.
6. Git tag 2.1.0.1 and push your tag.
