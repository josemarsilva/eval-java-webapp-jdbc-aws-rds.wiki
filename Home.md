# Welcome 

Wellcome to evaluation project **eval-java-webapp-jdbc-aws-rds**


# 1. Introduction
This project is a technical evaluation project of the followings technologies, infrastructures, architecture and services:
* Java
* Java Web Application - JSP/Servlet
* Java JDBC
* Amazon RDS databases
  * Oracle
  * SQLServer
  * PostgreSQL
  * MySQL
* Amazon Elastic Beanstalk

# 2. Documentation

## 2.1. Use Case Diagram
![UseCaseDiagram](https://github.com/josemarsilva/eval-java-webapp-jdbc-aws-rds/blob/master/doc/image/UseCaseDiagram.png)


## 2.2. Deploy Diagram
![DeployDiagram](https://github.com/josemarsilva/eval-java-webapp-jdbc-aws-rds/blob/master/doc/image/DeployDiagram.png)


## 2.3. Database Model Diagram
![DbModelDbDesigner4](https://github.com/josemarsilva/eval-java-webapp-jdbc-aws-rds/blob/master/doc/image/DbModelDbDesigner4.png)


# 3. Project

## 3.1. Prerequisites

* [Eclipse Mars 2](http://www.eclipse.org/downloads/packages/release/Mars/2) for development
* *(Optional)* [[https://www.draw.io/]] for design documentation diagrams (UML Use Case)
* *(Optional)* [[https://dbdesigner.br.uptodown.com/windows]] for design documentation diagram (Database Model)
* *(Optional)* [Amazon AWS - Oracle RDS instance](https://aws.amazon.com/pt/rds/oracle/) for development and run
* *(Optional)* [Amazon AWS - ElasticBeanStalk Tomcat instance](https://aws.amazon.com/pt/elasticbeanstalk/) for development and run

## 3.2. Development

### 3.2.1. Getting Source Code

* Download from git repository:

```
C:\MyGitHomeProject> git clone https://github.com/josemarsilva/eval-java-webapp-jdbc-aws-rds.git
```

### 3.2.2. Launching a Oracle instance on Amazon AWS RDS
Follow Steps:

* Open [Amazon AWS Management Console](https://console.aws.amazon.com/console/home)
* Expand "All services" menu
* Click on "Database >> RDS" service
* On "Amazon AWS RDS Console" click on "Launch a Db Instance" or findout your already running RDS instance
* Click on your running instance details to **get** *connect string configuration values*
```
Connect Endpoint: db-treina-oracle.cfjmox99qzpa.us-east-1.rds.amazonaws.com
Port            : 1521
DB Name         : ORCL
Username        : master
Password        : ********
```


### 3.2.3. Configure your source code with *connect string configuration values* you've got
Follow Steps:

* Edit ./src/conn/ConnectionUtils.java and make sure you are returning an **Oracle** connect

```
               :
        // Here I using Oracle Database.
        // (You can change to use another database.)
        return OracleConnUtils.getOracleConnection();
               :
```

* Edit ./src/conn/OracleConnUtils.java and configure with *connect string configuration values* you've got

```
            :
       // Note: Change the connection parameters accordingly.
       String hostName = "db-treina-oracle.cfjmox99qzpa.us-east-1.rds.amazonaws.com";
       String sid = "ORCL";
       String userName = "master";
       String password = "********";
            :
```

### 3.2.4. Run your application on Tomcat Server in Eclipse
Follow Steps:

* Right click on your Eclipse project and

```
Run As >> Run on Server
```

![EclipseMars2RightClickRunAsRunOnServer-1](https://github.com/josemarsilva/eval-java-webapp-jdbc-aws-rds/blob/master/doc/image/EclipseMars2RightClickRunAsRunOnServer-1.png)

![EclipseMars2RightClickRunAsRunOnServer-2](https://github.com/josemarsilva/eval-java-webapp-jdbc-aws-rds/blob/master/doc/image/EclipseMars2RightClickRunAsRunOnServer-2.PNG)

![EclipseMars2RightClickRunAsRunOnServer-3](https://github.com/josemarsilva/eval-java-webapp-jdbc-aws-rds/blob/master/doc/image/EclipseMars2RightClickRunAsRunOnServer-3.PNG)


* Open url on your browser "http://localhost:8080/eval-java-webapp-jdbc-aws-rds" and you should see something like this

![HomePageShouldBeLikeThis](https://github.com/josemarsilva/eval-java-webapp-jdbc-aws-rds/blob/master/doc/image/HomePageShouldBeLikeThis.PNG)

# 4. Deployment
Follow Steps:

* In Amazon Elastic Beanstalk console launch a Tomcat PaaS (Plataform as a Service)

![DeployWebAppIntoAwsElasticBeanstalk-1](https://github.com/josemarsilva/eval-java-webapp-jdbc-aws-rds/blob/master/doc/image/DeployWebAppIntoAwsElasticBeanstalk-1.PNG)

* Click option to upload applicatgion war file

![DeployWebAppIntoAwsElasticBeanstalk-2](https://github.com/josemarsilva/eval-java-webapp-jdbc-aws-rds/blob/master/doc/image/DeployWebAppIntoAwsElasticBeanstalk-2.PNG)

* Upload application war filr

![DeployWebAppIntoAwsElasticBeanstalk-3](https://github.com/josemarsilva/eval-java-webapp-jdbc-aws-rds/blob/master/doc/image/DeployWebAppIntoAwsElasticBeanstalk-3.PNG)

* Open url of application

![DeployWebAppIntoAwsElasticBeanstalk-4](https://github.com/josemarsilva/eval-java-webapp-jdbc-aws-rds/blob/master/doc/image/DeployWebAppIntoAwsElasticBeanstalk-4.PNG)



# 5. References

* [[http://www.agilemodeling.com/essays/agileDocumentationBestPractices.htm]]
* [[http://o7planning.org/en/10285/create-a-simple-java-web-application-using-servlet-jsp-and-jdbc#a812038]]
* [Configure Tomcat 8 on Eclipse Mars 2](http://o7planning.org/en/10209/installing-and-configuring-tomcat-server-in-eclipse)
* [Solution for issue trying to configure Tomcat 8 on Eclipse Mars 2](https://stackoverflow.com/questions/37024876/how-to-use-tomcat-8-5-x-and-tomee-7-x-with-eclipse)
* [How to configure Tomcat Port in Eclipse](http://www.codejava.net/servers/tomcat/how-to-change-port-numbers-for-tomcat-in-eclipse)
