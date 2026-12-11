## Questions 1 What is Jenkins?

Jenkins is an	Open source software  
Jenkins is an	Automation server  
Jenkins can	Help to automate the software development process.  
Jenkins can	Automate the process with continuous integration and facilitate technical aspects of continuous delivery.  
Jenkins has written in	Java  

Jenkins is an open source automation server. Jenkins is a continuous integration tool developed in Java. Jenkins helps to automate the non-human part of software development process, with continuous integration and facilitating technical aspects of continuous delivery.

## Questions 2 Why do we use Jenkins?
Jenkins is an open-source continuous integration software tool written in the Java programming language for testing and reporting on isolated changes in a larger code base in real time.
The Jenkins software enables developers to find and solve defects in a code base rapidly and to automate testing of their builds.

## Questions 3 What is Maven and what is Jenkins?
• Maven: Apache Maven is a software build and project management tool that compiles source code, manages external dependencies, and packages applications.  
• Jenkins: Jenkins is an open-source automation server used to implement Continuous Integration and Continuous Delivery (CI/CD) pipelines.  
### • Key Difference: Maven defines how an individual project is built and packaged, while Jenkins automates when and where those builds, tests, and deployments run
## Questions 4 What is meant by continuous integration in Jenkins?
Continuous integration is a process in which all development work is integrated as early as possible. The resulting artifacts are automatically created and tested. This process allows to identify errors as early as possible. Jenkins is a popular open source tool to perform continuous integration and build automation.
## Questions 5 Why do we use Jenkins with selenium?
Running Selenium tests in Jenkins allows you to run your tests every time your software changes and deploy the software to a new environment when the tests pass. Jenkins can schedule your tests to run at specific time.
### Jenkins CI CD Interview Questions 
## 6) What are CI Tools?
Answer # Here is the list of the top 8 Continuous Integration tools:  
Jenkins  
TeamCity  
Travis CI  
Go CD  
Bamboo  
GitLab CI  
CircleCI  
 Codeship  
# Jenkins Pipeline Interview Questions
## 7) What is a CI CD pipeline?
Answer  A continuous integration and deployment pipeline (CD/CI) is such an important aspect of a software project. It saves a ton of manual, error-prone deployment work. It results in higher quality software for continuous integration, automated tests, and code metrics.
## 8) What is continuous integration and deployment?
Answer # Continuous Integration (CI) is a development practice that requires developers to integrate code into a shared repository several times a day. Each check-in is then verified by an automated build, allowing teams to detect problems early.
##  9) What is the difference between Maven, Ant and Jenkins?
Answer  Maven and ANT are build tool but main difference is that maven also provides dependency management, standard project layout and project management. On difference between Maven, ANT and Jenkins, later is a continuous integration tool which is much more than build tool.
## 10) What is a Jenkinsfile?
Answer  A Jenkinsfile is a text file that contains the definition of a Jenkins Pipeline and is checked into source control.
Creating a Jenkinsfile, which is checked into source control, provides a number of immediate benefits:
1. Code review/iteration on the Pipeline
2. Audit trail for the Pipeline
3. Single source of truth for the Pipeline, which can be viewed and edited by multiple members of the project.


# Part 1: 20 Technical Interview Questions and Answers

## 1. What is Jenkins, and why is it used in DevOps?
Answer: Jenkins is an open-source automation server commonly used to automate software build, test, and delivery workflows. In this session, we used Jenkins for Continuous Integration: it connected to a GitHub repository, compiled Java code, ran it, and triggered builds when new changes were detected.

## 2. What is Continuous Integration (CI)?
Answer: Continuous Integration is a development practice in which developers integrate code changes frequently. An automated process checks the changes by performing activities such as compilation, building, and testing. The goal is to find integration problems early and reduce manual effort.

## 3. What is the difference between CI and deployment?
Answer: CI focuses on integrating code and automatically validating it through build and test activities. Deployment is the process of releasing the resulting application or artifact into an environment. The session focused on CI in the development and testing flow, not deployment.

## 4. What is a Jenkins Freestyle project?
Answer: A Freestyle project is a basic Jenkins job that can be configured through the Jenkins UI. We used it to connect a GitHub repository, select a branch, add shell build steps, and configure Poll SCM. It is useful for learning and for straightforward jobs.

## 5. What is the difference between a Freestyle job and a Pipeline job?
Answer: A Freestyle job is mainly configured through the Jenkins UI. A Pipeline job defines the workflow as code, commonly using a Jenkinsfile and Groovy-based pipeline syntax. The session used Freestyle for the initial hands-on exercise and introduced Pipeline as a topic for a later class.

## 6. What is the difference between JRE and JDK?
Answer: JRE (Java Runtime Environment) provides what is needed to run Java applications. JDK (Java Development Kit) includes development tools such as the Java compiler (javac). Jenkins may run with a Java runtime, but compiling Java source code on the Jenkins server requires a JDK.

## 7. Why did the Jenkins build fail when only JRE was installed?
Answer: The job used javac HelloWorld.java to compile the source file. The javac compiler is provided by the JDK, not by a JRE-only installation. Installing the JDK resolved the javac-not-found error.

## 8. What is the purpose of the Jenkins workspace?
Answer: A Jenkins job uses a workspace directory to check out source code and run build steps. In the session's Freestyle job, Jenkins retrieved the GitHub repository and executed the Java commands against the checked-out source. The workspace is where the job performs its work.

## 9. What is Source Code Management (SCM) in Jenkins?
Answer: SCM configuration tells Jenkins where the source code is stored and which version-control system and branch to use. In the demo, the GitHub repository URL and branch were configured in the job so Jenkins could retrieve the Java source code.

## 10. What is Poll SCM in Jenkins?
Answer: Poll SCM makes Jenkins periodically check the configured source repository for changes. If it detects a new change, Jenkins triggers the job. In the session, * * * * * was used to check every minute for demonstration purposes.

## 11. What is the difference between Poll SCM and a webhook?
Answer: Poll SCM checks the repository at scheduled intervals. A webhook is a push-based mechanism in which GitHub notifies Jenkins when an event such as a push occurs. Poll SCM can introduce a delay until the next check; a webhook can trigger the job soon after the event. Webhook setup was mentioned but not demonstrated in this session.

## 12. Explain the five fields in a cron expression.
Answer: The five fields are:

minute hour day-of-month month day-of-week

For example, 0 8 * * 1-5 means 8:00 AM, Monday through Friday. The expression * * * * * means every minute.

## 13. What does javac HelloWorld.java do?
Answer: It compiles the Java source file and generates a .class bytecode file. It does not package the application into a JAR or WAR artifact. The class name and filename must match exactly, including case.

## 14. What is Maven, and what is pom.xml?
Answer: Maven is a build automation and dependency-management tool for Java projects. It reads pom.xml (Project Object Model), which defines project information, dependencies, and build configuration. Maven can download required dependencies from repositories such as Maven Central.

## 15. What is the difference between mvn test and mvn clean package?
Answer: mvn test runs the project's test phase. mvn clean package cleans previous build output, compiles the project, runs the configured tests, and packages the application into an artifact such as a JAR or WAR, subject to the project's configuration.

## 16. What is the purpose of the Jenkins Console Output?
Answer: Console Output contains the log messages generated during a job run. It helps identify which stage or command failed and provides clues about the root cause. In the session, it was used to diagnose the branch mismatch and missing Java compiler.

## 17. Why should a Jenkins server use a static IP in a real environment?
Answer: A dynamic IP can change when a VM is stopped or restarted, which can make the Jenkins URL inaccessible at its previous address. A static or reserved IP keeps the endpoint stable. The session highlighted this as a production consideration for a GCP VM.

## 18. Why use the Role-Based Authorization Strategy plugin?
Answer: It allows administrators to assign permissions based on roles instead of giving every user full administrator access. For example, a developer role can receive only the permissions needed to read or create jobs. This supports more controlled access to Jenkins.

## 19. What is the purpose of Jenkins agents (formerly commonly called slaves)?
Answer: Agents are machines that execute build workloads assigned by the Jenkins controller. Distributing builds to agents can reduce load on the controller and help scale build execution. The session mentioned this architecture as an upcoming topic and warned against running all builds on the controller.

## 20. What is a build artifact?
Answer: A build artifact is an output produced by the build process, such as a JAR or WAR file. Compilation creates Java bytecode, while a build tool such as Maven can compile, test, and package the application into a distributable artifact. in Jenkins:
1. Maven 2 project
2. Git
3. Amazon EC2
4. HTML publisher
5. Copy artifact
