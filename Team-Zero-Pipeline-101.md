# Terminology

## What is DevOps?

  DevOps is a culture adopted as part of Agile Software Development Methodology which advocates the frequent and faster deployment of changes to applications. A few of the major metrics that DevOps helps improve are:

     - Improve deployment frequency
     - Achieve faster time to market
     - Lower failure rate of new releases
     - Shorten time between applying fixes
     - Improve mean time to recovery (MTTR) 

## What is CI/CD? 

    CI - Continuous Integration

    CD - Continous Delivery in terms of Team Zero Implementation 

## What is Jenkins and Why do we need a pipeline?

    Jenkins is just an orchestrator. You can basically run all the commands to build and deploy an application from your command line, the same way, Jenkins just offers a shell to run those commands from a central place and store the logs. Jenkins also allows being triggered based on various git events which are handy.

  A pipeline is a jenkins terminology for a collection of different stages and configuration of what needs to be done in each stage such as build stage, deployment to dlvr stage, deployment to test stage and deployment to prod stage. Each stage can be run in sequence or in parallel.

 Jenkins supports master/slave architecture. Basically, the jenkins master is used as node that distributes the jobs across slave nodes. Each slave node is configured with 3 executors. Executors run jobs. If there is one slave, 3 pipeline jobs can run in parallel at a given time, the 4th will wait until an executor is free. So more the jobs you want to run, add more slave pods.

## Team Zero Pipeline - deconstructed

  Team Zero idealizes the [git-flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) (Refer [here](https://lucamezzalira.com/2014/03/10/git-flow-vs-github-flow/) to understand the difference between git flow and github flow)
     
 On Jenkins, a job is manually configured to poll a repository every minute looking for open Pull requests. The config of this job obtained from https://Jenkins-URL/job-name/config.xml, is stored in the Jenkins code repository to make it persistent. The Jenkins build and deployments are manually done by the DevOps specialist on the team. 

 If open Pull Requests are found or changed by commits, it triggers the [MultiBranch Pipeline ](https://jenkins.io/doc/book/pipeline/multibranch/) job to run. This job is configured to execute the [Jenkinsfile](https://jenkins.io/doc/book/pipeline/jenkinsfile/) available in the repository when run.
This Jenkinsfile is generic and can be used for any NRM repository.

### Stage 1 -  Build: The first stage configured in the Jenkinsfile is the Build Stage.

The npm run build command is invoked which runs the following scripts:

     For application pipeline, the [basicJavaAppBuild.js](https://github.com/BCDevOps/nr-pipeline-ext/blob/release/0.0.1/lib/basicJavaAppBuild.js) script is run
     For database pipeline, the [basicOracleDatabaseBuild.js](https://github.com/BCDevOps/nr-pipeline-ext/blob/release/0.0.1/lib/basicOracleDatabaseBuild.js) is run. 
       
     Both these scripts, first verify if the source branch and target branch are out of sync using the isTargetBranchOutofSync() functionality defined in [gitOperation.js](https://github.com/BCDevOps/nr-pipeline-ext/blob/release/0.0.1/lib/GitOperation.js). If the source branch and target branch are found out of sync, the pipeline would fail, follow the steps given below to make them in sync and re-initiate the pipeline run :

```
   git ls-remote origin refs/heads/TARGET_BRANCH #Returns the latest commit Hash on master
   git rebase LATEST_COMMIT_HASH
   git pull origin --rebase
   git config --global push.default simple
   git push -f
```

  The Application pipeline runs oc commands provided by pipeline-cli to process and apply the build templates placed in openshift folder within the repository.

  Both the application and database pipelines, run the jira createRFD() function to create RFDs to DLVR, Test and Prod corresponding to the RFC. The RFC information is obtained from the release branch information and this is executed only when the pull request is from the release branch to the master, or when the change is ready to go to production. The CI/CD pipeline is run, which runs all the CI(Build, deployment to Dev) stages, along with deployments to DLVR, TEST and PROD environments.

 Each RFD is labelled as auto to distinguish the RFDs created by the pipeline and also comes with one subtask each. 



### Stage 2 - Deploy to Dev: Once the build stage executes succesfully, jenkins moves on to the next stage defined in the Jenkinsfile which is Deploy to Dev. 

  Currently, there is no Deploy to Dev stage defined for the Database Pipeline. The Deploy to Dev stage in the application pipeline deploys the application to a transient dev environment, which is basically a sandbox for developer to verify his changes. This stage is present in both CI and CI/CD pipelines.

###  Stage 3 - Approve DLVR: This stage runs after the Deploy to Dev and when the target branch is master. 

   This stage waits for approval from jira. During this stage, the business/development team transitions the RFC and RFDs. Each transition sends a trigger to Jenkins job (also known as the event listener job) configured using a webhook from jira. Each transition runs the [on_jira_event](https://apps.nrs.gov.bc.ca/int/stash/projects/ZERO/repos/nrm-jenkins/browse/docker/contrib/jenkins/configuration/scripts.groovy.d/on-jira-event.groovy) project(which is a groovy script) in Jenkins. This script (to view code for verification, click [here](https://github.com/BCDevOps/nr-pipeline-ext/blob/release/0.0.1/lib/jiraEventListenerScriptForJenkins.js)) verifies the triggers for RFC or RFD issue types and checks if the following conditions are satisfied. If all the conditions are satisfied, it looks for the job with the PR number (this is obtained from information passed by jira), looks for a build corresponding to the PR number awaiting approval, verifies if the trigger from the Jira the job waiting for approval are for the same environment (DLVR, test and prod; this is done using ids for input stages in Jenkinsfile) and sends an input signal.
 The input stage in the Jenkinsfile has been configured to accept the signal provided by the System or any administrator only. If a developer clicks proceed, there will be no input signal received by Jenkins.

Note: The jira webhook can be setup by a jira administrator in bitbucket by going to settings -> jira administration -> webhooks -> there already exists a webhook that looks for transitions to RFC and RFDs in specific projects, just add the new project name to this list.  

#### Conditions for Verification

 -  RFC should be authorized to DLVR 
 -  [RFD to DLVR](https://github.com/bcgov/nr-team-zero/blob/master/RFD-Approval.png) should be approved based on given conditions 

###  Stage 4 - Deploy to DLVR: Once the input signal is received from the event listener job, Jenkins moves on to deploy the changes to DLVR.
  For the application pipeline, the [basicJavaAppDeploy.js](https://github.com/BCDevOps/nr-pipeline-ext/blob/release/0.0.1/lib/basicJavaAppDeploy.js) script is run.
  For the database pipeline, the [basicOracleDatabaseDeployment.js](https://github.com/BCDevOps/nr-pipeline-ext/blob/release/0.0.1/lib/basicOracleDatabaseDeployment.js) is run. 
  Both these scripts, again verify if the conditions for RFC and RFD are satisfied (as an additional measure to ensure jira transitions) and if ready, 
  - the application pipeline uses the oc command line from pipeline-cli to process and apply the deployment template from openshift folder in the repository
  - the database pipeline uses [liquibase](https://github.com/BCDevOps/nr-pipeline-ext/blob/release/0.0.1/lib/Liquibase.js) to migrate the changes specified in the changelog file.


###  Stage 5 - Approve TEST: This stage runs after the Deploy to Dlvr and when the target branch is master. 

 The business verifies if the changes are as specified and go back to Jira for the approving the changes to move to Test.

#### Conditions for Verification

 -  RFD to DLVR should be closed
 -  RFC should be authorized to TEST
 -  [RFD to TEST](https://github.com/bcgov/nr-team-zero/blob/master/RFD-Approval.png) should be approved based on given conditions 

###  Stage 6 - Deploy to Test: Once the input signal is received from the event listener job, Jenkins moves on to deploy the changes to Test. 

 Both the application and database scripts, again verify if the conditions for RFC and RFD are satisfied and if ready, deploy the changes to Test

###  Stage 7 - Approve PROD: This stage runs after the Deploy to Test and when the target branch is master. 

 The business verifies if the changes are as specified and go back to Jira for the approving the changes to move to Prod.

#### Conditions for Verification

 -  RFD to TEST should be closed
 -  RFC should be authorized to PROD
 -  [RFD to PROD](https://github.com/bcgov/nr-team-zero/blob/master/RFD-Approval.png) should be approved based on given conditions 

###  Stage 8 - Deploy to Prod: Once the input signal is received from the event listener job, Jenkins moves on to deploy the changes to Prod. 

 Both the application and database scripts, again verify if the conditions for RFC and RFD are satisfied and if ready, deploy the changes to Prod.

### Stage 9 - Cleanout: This stage comments the following on the pull request in bitbucket,

  During CI Stages: Asks the developer to merge their Pull Request from feature branch to release branch.
    Once the PR is merged, there is a git webhook setup from bitbucket which triggers the [on_git_event](https://apps.nrs.gov.bc.ca/int/stash/projects/ZERO/repos/nrm-jenkins/browse/docker/contrib/jenkins/configuration/scripts.groovy.d/on-gh-event.groovy) project to run on jenkins when Pull Requests are merged/deleted/declined. This job cleans up openshift objects using npm run clean on dev and build (transient) environments and deletes the source branch if not deleted.

  During CI/CD Stages: Asks the developer to close the RFC and RFD to Prod. The RFC closure and RFD to Prod closure trigger the on_jira_event project in Jenkins, which verified if RFC and RFD are both closed using the script [jiraEventListenerScriptForMerge.js](https://github.com/BCDevOps/nr-pipeline-ext/blob/release/0.0.1/lib/jiraEventListenerScriptForMerge.js) and if it ready, it merges the Pull Request.

 Once the PR is merged, there is a git webhook setup from bitbucket which triggers the [on_git_event](https://apps.nrs.gov.bc.ca/int/stash/projects/ZERO/repos/nrm-jenkins/browse/docker/contrib/jenkins/configuration/scripts.groovy.d/on-gh-event.groovy) project to run on jenkins when Pull Requests are merged/deleted/declined. This job cleans up openshift objects using npm run clean on dev and build (transient) environments and deletes the source branch if not deleted.

  Note: The bitbucket webhook can be setup by a repo administrator in bitbucket by going to settings -> webhooks -> create a webhook -> give a name -> add the url as, http://JENKINS_URL/generic-webhook-trigger/invoke>token=<token> and select the events that need to trigger this job. The token is autogenerated the first time, the Jenkins master is deployed and will not change for subsequent deployments. 