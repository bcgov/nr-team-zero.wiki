Checklist:
1. Go through IIT-D Team Member Handbook - https://intranet.gov.bc.ca/assets/intranet/iit/cmo-pdf-and-excel-files/iitd_team_member_handbook_2020.pdf
2. Attend the next Agile Fundamentals session
3. Attend the next Openshift 101 training

# What does Team Zero do?
  Team Zero is focused on modernizing legacy applications. The Information, Innovation and Technology Division (IIT-D) manages around 400 applications that belong to the Natural Resource Sector (Agriculture (AGRI), Energy, Mines and Petroleum Resources (EMPR), Environment and Climate Change Strategy (ENV), Forests, Lands, Natural Resource Operations, and Rural Development (FLNRORD) and Indigenous Relations and Reconciliation (IRR).

  These applications are mostly hosted on legacy servers. Team Zero is working on moving these applications from legacy servers to Openshift, making sure they are Cloud Native (Refer: https://thenewstack.io/10-key-attributes-of-cloud-native-applications) and using Continuous Delivery Principles (Refer: https://dzone.com/refcardz/continuous-delivery-patterns)

 Team Zero is currently focused on delivering Continuous Integration and Continuous Delivery Pipeline (Ci/CD) (Refer https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment)
Also good to refer the Data and Database Development Guidelines at : https://apps.nrs.gov.bc.ca/int/confluence/display/NRMDDDG/NRM+Data+and+Database+Development+Guidelines

# Being Agile

  Team Zero works in 2-week iterations and has daily standups, bi-weekly Sprint Planning, Sprint Review, and Sprint Retrospective and weekly backlog grooming sessions. 

  Daily Standup: Each team member talks about what they worked on yesterday, what they will work on today and about any blockers. 
  Backlog Grooming: During this session, we add new items to the backlog, and ensure all stories are written in the user story format, have a good description, have subtasks and have acceptance criteria.
  Sprint Planning: We plan on what we will work on in the next sprint, keeping in mind to pull in tasks based on our previous sprint Velocity (Number of story points completed) and set a goal that can be demoed during the Sprint Review to our major stakeholders.

# Day 1 and Ahead

 1. Meet and greet your fellow team members. They are always willing to share what they know.
 2. Go through the Team Zero vision and goals on the confluence page
 3. Go through the Team Agreement
 4. Let the team know about your telework and flex days (if applicable) and also about what are your strengths and what you have worked on before.
 5. If you have got a laptop, enable 2-factor authentication in your Github account so that you can be given access to the Openshift Namespaces
 6. Install vscode (commonly used code editor in gov), git, github desktop, eclipse, oc commandline tool and node on your machine
 
Note: 
  Team Zero's product is the CI/CD pipeline. We work on automating redundant tasks and ensuring smooth deployment of application benefiting the developers, the business as well as internal IIT-D stakeholders. 
Most of the legacy applications have been developed by vendors and may not be open sourced immediately due to which they are moved to git-based version control BitBucket. All work/bugs/features/releases are tracked on Jira. Jira and Bitbucket are Atlassian products and have 1-1 link meaning, for every project in Jira, there is a project on bitBucket. The projects are determined by the application names as recorded in IRS or Infrastructure Reporting System that can be viewed at https://a100.gov.bc.ca/int/irs/.

 To help understand the pipeline, Team Zero has created a Pipeline Showcase application. 

## Pipeline Showcase Application 
  
  This is commonly known as hello-world application or party planner application amongst team zero members. So be wary of how it is addressed. 

   Code Repo: https://apps.nrs.gov.bc.ca/int/stash/projects/ZERO/repos/hello-world-app/browse
   Jira Project: ZERO
   Database Repo: https://apps.nrs.gov.bc.ca/int/stash/projects/ZERO/repos/hello-world-database/browse

### Why did we separate Application and Database Repo?

    1. We have 2 pipelines; One for making application changes and One for database migrations, we don't want the application to be redeployed for every database change. If the application needs to be changed along with a Database change, the order of these changes will be coordinated on Jira.
    2. Application and Databases mostly have separate projects in Jira and Bitbucket.

### How do you start?

    1. Explore the hello world application in Openshift at https://hello-world-prod-perrsi-prod.pathfinder.gov.bc.ca/pub/hello-world 
    2. Try changing the background color of this application (We don't mind these changes!)
      i. To change the background color, first, go to the ZERO Project in Jira (https://apps.nrs.gov.bc.ca/int/jira/projects/ZERO) and create an issue of type bug/story and describe why you would like a new color (eg: to Learn the process, or actually give it a better shade). This is where we want any team to start. We want product owners/business area/developers to create backlog items for bugs or new features. When the product owner is ready to push a change, he/she creates an RFC or a Request for Change (this is the standard practice followed by IITD). An RFC encompasses one or bug tickets.
   ii. Take charge and create an issue of type RFC in the ZERO Jira Project.
  For the next steps, Refer the video: https://apps.nrs.gov.bc.ca/int/stash/projects/ZERO/repos/teamzero-videos-and-docs/browse/Pipeline-Demo.mp4 and this document: https://apps.nrs.gov.bc.ca/int/stash/projects/ZERO/repos/teamzero-videos-and-docs/browse/PipelineFlowDiagram.docx

FAQs:
  1. What is Jenkins is not working?
     This happens very rarely, in case there are firewall issues on Openshift or bitbucket/jira server, in which case, you can run the command locally.

     1. In you hello-world-app repo, go to .pipeline folder
     2. run, npm ci
     3. run,  npm run build -- --pr=<pr-number> --git.branch.name=<current-branch-name> --git.branch.merge=<current-branch-name> --git.branch.remote=<git.branch.remote> --git.url=<git-remote-url> 
        Add, --git.change.target=<target branch>, if you want to see git verification (Git verification is used to check if source branch and target branch are out of sync)
       Add, --git.change.target=<master>, if you want to see jira changes

To run in debug mode in vscode, click on debug icon -> create a new run configuration -> select file type nodejs. This would create a file called launch.json under .vscode folder (This folder is already set to be ignored by git). Replace the file content with the following content:

```
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [

        {
            "type": "node",
            "request": "launch",
            "name": "Build",
            "cwd": "${workspaceFolder}/.pipeline",
            "program": "${workspaceFolder}/.pipeline/build.js",
            "args": [
                "--pr=<pr-node>",
                "--git.branch.name=<current-branch-name>",
                "--git.branch.merge=<current-branch-name>",
                "--git.branch.remote=<current-branch-name>",
                "--git.url=<git url>", 
                // "--change-target=<target branch>",
                // "--dev-mode=true
            ],
            "env": { "DEBUG":"*"},
            "console": "integratedTerminal"
        },
        {
            "type": "node",
            "request": "launch",
            "name": "Deploy",
            "cwd": "${workspaceFolder}/.pipeline",
            "program": "${workspaceFolder}/.pipeline/deploy.js",
            "args": [
                 "--pr=<pr-node>",
                "--git.branch.name=<current-branch-name>",
                "--git.branch.merge=<current-branch-name>",
                "--git.branch.remote=<current-branch-name>",
                "--git.url=<git url>", 
                // "--local-mode=true
            ],
            "env": { "DEBUG":"*"},
            "console": "integratedTerminal"
        },
        {
            "type": "node",
            "request": "launch",
            "name": "Clean",
            "cwd": "${workspaceFolder}/.pipeline",
            "program": "${workspaceFolder}/.pipeline/clean.js",
            "args": [
                "--env=transient",
                "--pr=<pr-node>",
                "--git.branch.name=<current-branch-name>",
                "--git.branch.merge=<current-branch-name>",
                "--git.branch.remote=<current-branch-name>",
                "--git.url=<git url>", 
                // "--change-target=<target branch>",
                // "--dev-mode=true
            ],
            "env": { "DEBUG":"*"},
            "console": "integratedTerminal"
        }
    ]
}
```

Uncomment dev-mode=true if you want the changes to be picked from your local branch instead of git, this is especially useful when openshift cannot connect to bitbucket due to firewall issues.
      For windows users, we are sorry, this option will not currently work well, since it runs the build in binary mode while using this option and uploads the directory as a tar. So what you can do for a local build is:
From the main repo dir:
       # oc -n perrsi-tools process -f openshift/hw-build.yaml | oc apply -f - 
       # oc start-build hello-world-app --from-dir=.

npm run build using [pipeline-cli](https://github.com/BCDevOps/pipeline-cli) utility (a wrapper for openshift commands) and [nr-pipeline-ext](https://github.com/BCDevOps/nr-pipeline-ext) utility (nodejs module developed by Team Zero for automating key steps in the pipeline to offer a single command line build and deploy, totally independent of the environment it is run in (jenkins/local workstation)). This basically builds an imagesteam tag for the application in Openshift. 

The pipeline-cli utility is maintained by the BC Dev Exchange.

To deploy: run,  npm run deploy -- --pr=<pr-number> --env=<env> --git.branch.name=<current-branch-name> --git.branch.merge=<current-branch-name> --git.branch.remote=<git.branch.remote> --git.url=<git-remote-url> 
        Add, --local-mode=true, if you don't want jira changes to be verified.
There are 4 envs supported (refer to .pipeline/lib/config.js); dev, dlvr, test and prod for deployment; dev and dlvr are in the same namespaces, there is an additional dlvr namespace since most NRM applications have a hosted dlvr version. The *-tools namespace is generally used for building the images and hosting applications that support deployments (like jenkins).

After deployment, don't forget to run clean to remove transient objects.
     To deploy: run,  npm run deploy -- --pr=<pr-number> --env=transient --git.branch.name=<current-branch-name> --git.branch.merge=<current-branch-name> --git.branch.remote=<git.branch.remote> --git.url=<git-remote-url>

This will help in removing objects from build and dev environments (refer to env marked as transient in .pipeline/lib/config.js) and help keep the openshift namespaces clean.

