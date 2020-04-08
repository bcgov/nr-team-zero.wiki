## Images Used

  Team Zero has mostly been working with the java-oracle stack so far. For packaging artifacts using maven, we used the [openshift18-openjdk](https://access.redhat.com/containers/#/registry.access.redhat.com/redhat-openjdk-18/openjdk18-openshift) image. Since it needs to access the BC government artifactory to download dependencies, the mvn settings are mounted during the build in the build config.

 The ha-tomcat9 image which is build in-house is used to host the applications. The source code for this image is stored in https://github.com/BCDevOps/ha-tomcat9/ github repository. Earlier, the jboss-webserver 3 with tomcat 9 image was being used, this image doesn't support Kubernetes clustering yet due to which, we build the in-house tomcat image. This image is build manually and stored in a common namespace and tagged as and when required to other openshift namespaces.


## Common Jenkins

   Team Zero is working on lifting and shifting legacy applications to Openshift and this process will involve moving approximately 400 apps, which implies 400 namespaces. It is not ideal to use 400 Jenkins, one for each application since this would lead to wastage of server resources. A common jenkins is being hosted where all application pipelines would run. Team Zero is working on making this possible by adding roles to manage access to these jobs. Currently, the jobs for each application will be manually created and the configuration will be copied to the [nrm-jenkins]() repository to make the job persistent. The jenkins is build and deployed manually from local workstation using the pipeline-cli. 