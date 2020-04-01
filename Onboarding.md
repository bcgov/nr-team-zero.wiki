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

# Linting
In order to make sure every team's developer is on the same page in terms of code styles we implemented `Javascript Standard` convention via ESlint and Prettier plugins. Here are the steps to get installed it on your VSCode IDE:
* exec `cd nr-pipeline-ext`
* exec `npm install`
* Install [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) plugin for VSCode
* Install [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) plugin for VSCode
* Add/Edit these lines in your settings.json:
`"eslint.workingDirectories": [{ "pattern": "./*/" }],`
`"eslint.validate": ["vue", "javascript", "javascriptreact"],`
`"editor.codeActionsOnSave": {
     "source.fixAll.eslint": true
},`
`"eslint.lintTask.enable": true`

# Pull Request Workflow
* Create a branch from the fork (branch name is the description of work, i.e. shortened ticket name)
* Create PR (description contains `Jira` issue #)
* Submitter ensures all `Github Actions` completes successfully 
* Tag 2 developers (last one to touch code + one other)
* Reviewers either set the status to 'Approve' or 'Request Changes'
* Once approved, submitter `Squash and Merge` (not just `Merge`) code (kicks off `Github Actions`)
* Run migrations if needed (submitter)

# Code Review
The team agrees to focus the code review on the following topics and concerns:
### Security
* Permissions
* Privacy
* Sensitive Info
* Gov/cluster
### Code smells
* Bad architecture
* Validate and verify model adds/removes
### Testing
* Unit tests cover the change in the pull request
* Sensible unit tests
* Functionality
* Does it work?
* Regression test?
* Check edge cases
* Correctly 'solves' the issue
### Comments
* Explain the reason for the code not what the code is doing
* Effectively used - clear and where appropriate (must for complex/unique code)
* Should help future developers understand what's going on
### Industry Best Practices
* Code is reused where possible
* Remove unused, dead, and debugging code
* Performance - e.g loops, conditionals, etc
* Variable names are reasonable and easy to understand 
* Modern ES6 syntax
* Make sure null/undefined is handled
* Model changes and factories are sync'ed
* Don't console log on frontend - use logger on API
* Keep PR code less than 600 lines (generally)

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

