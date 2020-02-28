This page is intended to be a helper for new team members to get familiar with the **Zero** project

# Team Zero Vision and Goals
https://apps.nrs.gov.bc.ca/int/confluence/display/ZERO/Team+Zero+Vision+and+Goals

# How-to articles
https://apps.nrs.gov.bc.ca/int/confluence/display/ZERO/How-to+articles

# Development guide
* We use the [Forking process](https://guides.github.com/activities/forking/) in our development. [Here](https://blog.scottlowe.org/2015/01/27/using-fork-branch-git-workflow/) are more details and best practices
* [Testing guide](http://softwaretestingfundamentals.com/)
* [Jira backlog](https://apps.nrs.gov.bc.ca/int/jira/rest/scriptrunner-jira/latest/querylinks/1625/backlog)
* [Definition of Done](https://apps.nrs.gov.bc.ca/int/confluence/display/ZERO/Definition+of+Done)

# Repos
* [https://github.com/BCDevOps/bcdk](https://github.com/BCDevOps/bcdk)
* [https://github.com/BCDevOps/pipeline-cli](https://github.com/BCDevOps/pipeline-cli)
* [https://github.com/BCDevOps/nr-pipeline-ext](https://github.com/BCDevOps/nr-pipeline-ext)
* Hello world app (Java app - demo of `nr-pipeline-ext` implementation) [https://apps.nrs.gov.bc.ca/int/stash/projects/ZERO/repos/hello-world-app/browse](https://apps.nrs.gov.bc.ca/int/stash/projects/ZERO/repos/hello-world-app/browse)

# Local development
### Trying out `Hello-world` app locally to build/deploy it to Openshift
## Option 1 - use Bitbucket as a source
* Clone [Hello-world](https://apps.nrs.gov.bc.ca/int/stash/projects/ZERO/repos/hello-world-app/browse) app
* `cd hello-world-app/.pipeline`
* Set system environment variables to use them in scripts (MacOS machines):
1. `export WORKSPACE=../`
1. `export BRANCH_NAME=master`
1. `export CHANGE_BRANCH=master`
1. `export CHANGE_ID=777` (any number)
1. `export GIT_URL=https://bwa.nrs.gov.bc.ca/int/stash/scm/zero/hello-world-app.git`
* Login to [Openshift console](https://console.pathfinder.gov.bc.ca:8443/console/)
* Copy Openshift CLI Login command [screenshot](https://monosnap.com/file/maoTDeukReia1VRwQEZTCMQYSx2d7Y)
* Paste it to your terminal (bash)
* Exec `../npmw ci && DEBUG='info:*' ${WORKSPACE}/npmw run build -- --pr=${CHANGE_ID} --git.branch.name=${BRANCH_NAME} --git.branch.merge=${CHANGE_BRANCH} --git.branch.remote=${CHANGE_BRANCH} --git.url=${GIT_URL}` to start Openshift build
* Exec `../npmw ci && DEBUG='info:*' ${WORKSPACE}/npmw run deploy -- --pr=${CHANGE_ID} --env=dev --local-mode=true --git.branch.name=${BRANCH_NAME} --git.branch.merge=${CHANGE_BRANCH} --git.branch.remote=${CHANGE_BRANCH} --git.url=${GIT_URL}` to deploy your build to dev environment
## Option 2 - use your local code as a source
* Clone [Hello-world](https://apps.nrs.gov.bc.ca/int/stash/projects/ZERO/repos/hello-world-app/browse) app
* `cd hello-world-app/.pipeline`
* Login to [Openshift console](https://console.pathfinder.gov.bc.ca:8443/console/)
* Copy Openshift CLI Login command [screenshot](https://monosnap.com/file/maoTDeukReia1VRwQEZTCMQYSx2d7Y)
* Paste it to your terminal (bash)
* Exec `../npmw ci && DEBUG='info:*' ${WORKSPACE}/npmw run build -- --pr=999 --dev-mode=true` to start Openshift build
* Exec `../npmw ci && DEBUG='info:*' ${WORKSPACE}/npmw run deploy -- --pr=999 --env=dev --local-mode=true` to deploy your build to dev environment