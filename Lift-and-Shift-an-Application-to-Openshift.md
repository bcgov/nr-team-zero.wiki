## Lift and Shift Strategies

 Refer https://apps.nrs.gov.bc.ca/int/confluence/display/ZERO/Lift+and+Shift+Strategies to know more about Lift and Shift Strategies

So far, Team Zero is working on Lifting and Shifting Applications to Openshift, leaving the database behind and making minimal code changes.

For Lifting and Shifting using this strategy, the steps to be followed are:

1. Move code from svn(subversion) to git (bitbucket): Refer [here](https://apps.nrs.gov.bc.ca/int/confluence/display/ZERO/SVN+vs+BitBucket+vs+Git) for differences between git and subversion/

Applications Delivery has developed an automation script to move from svn to bitbucket

2. Convert from ant build strategy to maven build strategy: An automation [script](https://github.com/BCDevOps/nr-pipeline-ext/blob/release/0.0.1/lib/GeneratePom.js) exists to help convert ant to maven.

3. Request Namespaces for the application on Oepnshift by following instructions given [here](https://developer.gov.bc.ca/Getting-Started-on-the-DevOps-Platform/How-to-Request-a-New-OpenShift-Project).

4. Add network security policy to the created namespaces. (For now, the defaults are applied). Download the [nsp.yaml](https://github.com/bcgov/nr-team-zero/blob/master/nsp.yaml) are added) file and execute:
`oc process -n <YOURNAMESPACEHERE> -f nsp.yaml NAMESPACE=<YOURNAMESPACEHERE> | oc create -n <YOURNAMESPACEHERE> -f -`

5. Create Build and Deployment Templates and deploy on Openshift

       5.1. Create a branch

       5.2. Create folder ear and move src and pom.xml to ear folder for maintaining consistent practices with WIOF and SIWE

       5.3. Create Openshift folder, copy build templates from wiof-wiof-ear 

       5.4. Copy .pipeline folder and edit config.js with parameters specific to the application

              a. Edit name 

              b. edit git owner and repo name 

              c. edit namespace names

       5.5. Edit .pipeline/build.js

              a. Change name of build template 

       5.6. Edit .pipeline/deploy.js

              a. Change name of deployment template


       5.7. Edit openshift/*-build.yaml 

             a.  edit to suit application

        Steps 5.1 to 5.7 have been automated using the script, [initializeJavaApp.js](https://github.com/BCDevOps/nr-pipeline-ext/blob/release/0.0.1/lib/initializeJavaApp.js). It can be run, provided the repo has a .pipeline folder with package.json and package-lock.json by following the steps given below:

          ```
            # cd .pipeline
            # npm ci && npm run initialize 
          ```
   
       5.8. Get service account created by creating INFRA request

       5.9. Add access to service account in bitbucket and jira
       
       5.10. Add service account credentials to openshift namespace using:
       
       ` oc -n [namespace]-tools create secret generic --from-literal=password=<password> --from-literal=username=<username> --from-literal=url=<bitbucket-url> `

       5.11. Encrypt the service account password and upload the settings-security.xml and settings.xml as a config named 'mvn-settings' in [namespace]-tools.

       5.12. Tag the ha-tomcat9 image from Natural resource ministries Continuous Delivery Tools namespace using the command:

        `oc tag ywinub-tools/ha-tomcat9:9.0.30 [namespace]-tools/ha-tomcat9:9.0.30

       5.13. Build and Deploy the application to Oepnshift using the steps mentioned in [Getting Started](https://github.com/bcgov/nr-team-zero/wiki/Getting-Started) Page with minimal application changes.

6. Add Jenkins job for irs pipeline in common jenkins:
  Under Natural Resource Ministries Continuous Deployment namespace Jenkins, Create a Jenkins job or clone job from existing one
  Save Jenkins job configuration:
    - Go to the current jenkins job configuration, https://jenkins-url/config.xml.

    - Copy the contents and add them into nrm-jenkins repo.


 