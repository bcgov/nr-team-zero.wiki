Checklist:
1. Go through IIT-D Team Member Handbook - https://intranet.gov.bc.ca/assets/intranet/iit/cmo-pdf-and-excel-files/iitd_team_member_handbook_2020.pdf
2. Attend the next Agile Fundamentals session
3. Attend the next Openshift 101 training

# What does Team Zero do?
  Team Zero is focused on modernizing legacy applications. The Information, Innovation and Technology Division (IIT-D) manages around 400 applications that belong to the Natural Resource Sector (Agriculture (AGRI), Energy, Mines and Petroleum Resources (EMPR), Environment and Climate Change Strategy (ENV), Forests, Lands, Natural Resource Operations, and Rural Development (FLNRORD) and Indigenous Relations and Reconciliation (IRR).

  These applications are mostly hosted on legacy servers. Team Zero is working on moving these applications from legacy servers to Openshift, making sure they are Cloud Native (Refer: https://thenewstack.io/10-key-attributes-of-cloud-native-applications) and using Continuous Delivery Principles (Refer: https://dzone.com/refcardz/continuous-delivery-patterns)

 Team Zero is currently focused on delivering Continuous Integration and Continuous Delivery Pipeline (Ci/CD) (Refer https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment)

# Being Agile

  Team Zero works in 2-week iterations and has daily standups, bi-weekly Sprint Planning, Sprint Review, and Sprint Retrospective and weekly backlog grooming sessions. 

  Daily Standup: Each team member talks about what they worked on yesterday, what they will work on today and about any blockers. 
  Backlog Grooming: During this session, we add new items to the backlog, and ensure all stories are written in the user story format, have a good description, have subtasks and have acceptance criteria.
  Sprint Planning: We plan on what we will work on in the next sprint, keeping in mind to pull in tasks based on our previous sprint Velocity (Number of story points completed) and set a goal that can be demoed during the Sprint Review to our major stakeholders.

# Day 1 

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

    1. We have 2 pipelines; One for making application changes 