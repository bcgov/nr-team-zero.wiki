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

 The first stage configured in the Jenkinsfile is the Build Stage.
        This stage runs the npm run build command and as part of this command, first verifies if the source branch and target branch are out of sync.
 
  

