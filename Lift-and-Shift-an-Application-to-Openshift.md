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

5. Create Build and Deployment Templates and deploy on Openshift (March 16 )

       1. Create a branch

       2. Create folder ear and move src and pom.xml to ear folder for maintaining consistent practices with WIOF and SIWE

       3. Create Openshift folder, copy build templates from wiof-wiof-ear 

       4. Copy .pipeline folder and edit config.js with parameters specific to the application

              a. Edit name 

              b. edit git owner and repo name 

              c. edit namespace names

         5. Edit .pipeline/build.js

              a. Change name of build template 

         6. Edit .pipeline/deploy.js

              a. Change name of deployment template


       8. Edit openshift/*-build.yaml 

             a.  edit to suit application


       9. Get service account created by creating INFRA request

       10. Add access to service account in bitbucket and jira
       
       11. Add service account credentials to openshift namespace using:
       
       ` oc -n [namespace]-tools create secret generic --from-literal=password=<password> --from-literal=username=<username> --from-literal=url=<bitbucket-url> `

       12. Encrypt the service account password and upload the settings-security.xml and settings.xml as a config named 'mvn-settings' in [namespace]-tools.

       13. Tag the ha-tomcat9 image from 

Run npm run build –- --pr=0 --git.branch.name=ZERO-1271-create-build-templates --git.branch.remote=ZERO-1271-create-build-templates --git.branch.merge=ZERO-1271-create-build-templates --git.url=https://bwa.nrs.gov.bc.ca/int/stash/scm/irs/irs-war.git

           Iteration 1 : chain build

                                 irs-app-build successful (maven build)

                                 irs-build (tomcat build) failed with error: build error: stat /tmp/build/inputs/deployments/irs-war.war: no such file or directory

              Fixed by changing war file name in build config (by viewing in the irs-app-build image)

( March 16)
     12. Edit deployment config to remove wallet config and webdav config. 

     13. Copy webade-connection-jar and webade properties from wp9gel-dev in the deployment namespace  (one time task)

     14. Deploy to dev 



             Iteration 1 : fails with

            

TypeException Report

Message/index.jsp (line: [2], column: [0]) The absolute uri: [http://struts.apache.org/tags-html-el] cannot be resolved in either web.xml or the jar files deployed with this application

DescriptionThe server encountered an unexpected condition that prevented it from fulfilling the request.

Exception

org.apache.jasper.JasperException: /index.jsp (line: [2], column: [0]) The absolute uri: [http://struts.apache.org/tags-html-el] 
cannot be resolved in either web.xml or the jar files deployed with this application
	org.apache.jasper.compiler.DefaultErrorHandler.jspError(DefaultErrorHandler.java:42)
	org.apache.jasper.compiler.ErrorDispatcher.dispatch(ErrorDispatcher.java:292)
	org.apache.jasper.compiler.ErrorDispatcher.jspError(ErrorDispatcher.java:98)
	org.apache.jasper.compiler.Parser.processIncludeDirective(Parser.java:347)
	org.apache.jasper.compiler.Parser.parseIncludeDirective(Parser.java:380)
	org.apache.jasper.compiler.Parser.parseDirective(Parser.java:481)
	org.apache.jasper.compiler.Parser.parseElements(Parser.java:1445)
	org.apache.jasper.compiler.Parser.parse(Parser.java:144)
	org.apache.jasper.compiler.ParserController.doParse(ParserController.java:244)
	org.apache.jasper.compiler.ParserController.parse(ParserController.java:105)
	org.apache.jasper.compiler.Compiler.generateJava(Compiler.java:206)
	org.apache.jasper.compiler.Compiler.compile(Compiler.java:385)
	org.apache.jasper.compiler.Compiler.compile(Compiler.java:362)
	org.apache.jasper.compiler.Compiler.compile(Compiler.java:346)
	org.apache.jasper.JspCompilationContext.compile(JspCompilationContext.java:603)
	org.apache.jasper.servlet.JspServletWrapper.service(JspServletWrapper.java:399)
	org.apache.jasper.servlet.JspServlet.serviceJspFile(JspServlet.java:385)
	org.apache.jasper.servlet.JspServlet.service(JspServlet.java:329)
	javax.servlet.http.HttpServlet.service(HttpServlet.java:741)
	org.apache.tomcat.websocket.server.WsFilter.doFilter(WsFilter.java:53)
NoteThe full stack trace of the root cause is available in the server logs.

This issue was resolved using the old webade-connection-envdlvr1.jar file instead on the one created for wiof and also by adding the common.jsp file for strut tag definition in ear/src/main/webapp

To fix errors and test locally, used docker.

The application can be build and deployed in Openshift but gives the following error:      

( March 16,17,18,19,23)


Also looked like, there were issues with tomcat 9 compatibility with some jar files, so using jboss webserver with tomcat 7. 

Next Steps: Experiment with tomcat 9 to verify app is working 

         - app works with tomcat 9 but not with new webade-generic-jar










5.2 This is to continue from where step 5 (primarily experimented on OpenShift) left, and investigate setting up IRS locally with tomcat 9, our previous generic webade jar, secure connection and using Eclipse to fix problems and have working IRS locally.

(Total work spent around 3 ~ 4 days)

Steps perform:

Clone from IRS repo and switch to branch ZERO-1271-create-build-templates into local folder.
The reason of continue from that branch is:
- This branch is the initial correct structure branch.
- Although the pom.xml is hand-made (not generated) but the pom.xml has already been compared with generated pom (from initial ant/ivy) and added with missing dependencies.

Auto generate pom.xml from existing SVN ant/ivy. This isn't to replace the existing pom.xml in IRS git repo at that branch. It is meant to just for reference in case later investigation needs.
- Use nr-pipeline-ext package to generated. Command:

node ./lib/ivyToMaven.js -p

Maven pom.xml after it is generated needs to be fixed for error seen after deploy:

- Update ojdbc 7 to use ojdbc 8 as version 7 is too old:

<dependency>
  <groupId>com.oracle.jdbc</groupId>
  <artifactId>ojdbc8</artifactId>
  <version>18.3.0.0</version>
  <scope>compile</scope>
  <exclusions>
    <exclusion>
        <groupId>com.oracle.jdbc</groupId>
        <artifactId>ucp</artifactId>
    </exclusion>
  </exclusions>
</dependency>

- Add "axis" dependency to pom file as original ivy dependency does not have that (probably because it uses weblogic deployment environment and does not need this). "axis" is a webservice dependency needed for irs.



<dependency>
  <groupId>axis</groupId>
  <artifactId>axis-wsdl4j</artifactId>
  <version>1.5.1</version>
  <scope>compile</scope>
</dependency>
<dependency>
  <groupId>axis</groupId>
  <artifactId>axis</artifactId>
  <version>1.4</version>
  <scope>compile</scope>
</dependency>


This is to fix following error during tomcat start up in irs log:

[2020-03-27 05:29:55,666] - [FATAL] - [main] - org/apache/axis/client/Service

java.lang.NoClassDefFoundError: org/apache/axis/client/Service

at java.lang.ClassLoader.defineClass1(Native Method)

at java.lang.ClassLoader.defineClass(ClassLoader.java:763)

at java.security.SecureClassLoader.defineClass(SecureClassLoader.java:142)

at org.apache.catalina.loader.WebappClassLoaderBase.findClassInternal(WebappClassLoaderBase.java:2419)

at org.apache.catalina.loader.WebappClassLoaderBase.findClass(WebappClassLoaderBase.java:865)

at org.apache.catalina.loader.WebappClassLoaderBase.loadClass(WebappClassLoaderBase.java:1334)

at org.apache.catalina.loader.WebappClassLoaderBase.loadClass(WebappClassLoaderBase.java:1188)



It results into the page showing:

Message WebADE Application singleton not loaded in the servlet context. Please check the logs for errors.

Description The server encountered an unexpected condition that prevented it from fulfilling the request.

Exception

javax.servlet.ServletException: WebADE Application singleton not loaded in the servlet context.  Please check the logs for errors.

ca.bc.gov.webade.j2ee.WebADEFilter.doFilter(WebADEFilter.java:68)

ca.bc.gov.srm.app.irs.toolbox.j2ee.filter.ToolboxFilter.continueFilter(ToolboxFilter.java:131)

ca.bc.gov.srm.app.irs.toolbox.j2ee.filter.HttpRequestLoggerFilter.doHttpFilter(HttpRequestLoggerFilter.java:56)

ca.bc.gov.srm.app.irs.toolbox.j2ee.filter.ToolboxFilter.doFilter(ToolboxFilter.java:75)

org.apache.tomcat.websocket.server.WsFilter.doFilter(WsFilter.java:53)


- Updated "struts-el" dependency from 1.1 to 1.2.9:

<dependency>
  <groupId>struts</groupId>
  <artifactId>struts-el</artifactId>
  <version>1.2.9</version>
  <scope>compile</scope>
</dependency>
This is to resolve the following error:

Type Exception Report

Message /WEB-INF/jsp/layouts/layoutBase.jsp (line: [2], column: [0]) The absolute uri: [http://struts.apache.org/tags-html-el] cannot be resolved in either web.xml or the jar files deployed with this application

Description The server encountered an unexpected condition that prevented it from fulfilling the request.

Exception

org.apache.jasper.JasperException: /WEB-INF/jsp/layouts/layoutBase.jsp (line: [2], column: [0]) The absolute uri: [http://struts.apache.org/tags-html-el] cannot be resolved in either web.xml or the jar files deployed with this application

org.apache.jasper.compiler.DefaultErrorHandler.jspError(DefaultErrorHandler.java:42)

org.apache.jasper.compiler.ErrorDispatcher.dispatch(ErrorDispatcher.java:292)

org.apache.jasper.compiler.ErrorDispatcher.jspError(ErrorDispatcher.java:98)

org.apache.jasper.compiler.Parser.processIncludeDirective(Parser.java:347)

org.apache.jasper.compiler.Parser.parseIncludeDirective(Parser.java:380)

org.apache.jasper.compiler.Parser.parseDirective(Parser.java:481)

org.apache.jasper.compiler.Parser.parseElements(Parser.java:1445)



Run IRS locally. 
``	

6. Add Jenkins job for irs pipeline in common jenkins:

Under Natural Resource Ministries Continuous Deployment name space Jenkins


Create irs-app Jenkins job and clone job from existing one (in his case, from existing Hello-World-App):

Basic pipeline configuration can be referenced from project job config.xml here.



Save Jenkins job configuration:

- Go to the current jenkins job configuration, https://jenkins-url/config.xml.

- Copy the contents and add them into nrm-jenkins repo.


 