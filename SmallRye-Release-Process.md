# SmallRye Release Process

This wiki page is intended to document the Release Process of the SmallRye Projects.

## Present

Currently, most SmallRye projects use [Semaphore CI](https://semaphoreci.com) for Builds and Releases. The process is straightforward. Any successful build can be promoted and released via the Semaphore CI UI via the _Deploy Manually_ action. This action will trigger a set of commands that ultimately will execute the Maven Release Plugin to perform the release and publish to Maven Central.

### Limitations

While the process in Semaphore CI works, there are some limitations that we are looking to remove:

* Being able to run the build with multiple JVM versions
* Hard to extend and place additional checks
* User permissions managed in the tool
* No clean state after release failure

## Future

[Github Actions](https://github.com/features/actions) is under investigation and may possibly reduce the limitations and open up the possibilities for extensions. Github Actions are a Gthub feature, so they integrate directly with the Github Repo and provide a way to execute Workflows on Github Events.

### Proposal

Ideally the Release Process should follow these steps:

* A committer triggers a Release
* The Release needs approval for other committers
* The Release must pass the following checks:
  * The branch being released must have a passing build
  * A Milestone with the version being released must exist
  * The Milestone being released must have all Issues closed and Pull Requests merged
  * The Sonar Quality Gates must be passing
* Set the version to be released
* Tag the code being released
* Publish binaries to Maven Central
* Create the Release change log
* Publish the change log in a Github Release
* Leave the code ready for the next development iteration

### Implementations

#### Shell and Kotlin scripts

In SmallRye Mutity, Clement did a fantastic work to implement most of these requirements. These are implemented with shell (for Git and Maven) and kotlin scripts (for Github API's calls).

The master is using the 999-SNAPSHOT version to avoid a commit during the release process bumping the and for the development version to never change.

The release is initiated via a curl command, by posting a payload that checks what version should be released and branch to use. This is done by checking previous tags and either incrementing the minor or the micro version. The version is then used with the Maven Version Plugin to update the project version, tag the code and deploy to Maven Central.

After the release is done, a Changelog is generated from the issues associated with the Milestone and a Github Release is created in the Project Repository.

##### Resources
* https://github.com/smallrye/smallrye-mutiny/blob/master/.github/workflows/build-master.yml
* https://github.com/smallrye/smallrye-mutiny/blob/master/.github/workflows/deployment.yml
* https://github.com/smallrye/smallrye-mutiny/blob/master/CONTRIBUTING.md#deployment-and-release

#### Pull Request

Alternative, a Release Process via opening a Pull Request can be achieved. The trick is to keep a file in the repository with the project version that can be changed and committed just with the content of the version to be released. The branch of the commit indicates which branch should be used for release.

The Pull Request allows you to implement and perform all the checks as part of the Pull Request status. The built-in features of review and approval allow for other committers to approve or veto the release.

The Pull Request Merge will actually trigger the build and it can even be done by reusing the scripts developed in SmallRye Mutiny.












