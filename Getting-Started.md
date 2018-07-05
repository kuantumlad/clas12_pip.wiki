# Contents
In order to use the ElectronPID package in your analysis code, you must first follow this guide. There are two methods to go about doing this: (1) cloning the repo and using maven to create the package, (2) using the JAR that is distributed to you. We will go over step 1, the hardest of the two options. Skip to step 3 if you want to use the package in a groovy script.

_This guide assumes you have java already installed **and** are working on JLAB's farm_

0. Setting up COATJAVA
1. Cloning the Repository 
2. Using Maven to create the JAVA ARchive 
3. Using PIP in Groovy
4. Using PIP as a Maven Dependency

# 0. Setting up COATJAVA

If you do not already have COATJAVA you can find instructions on how to set it up in your local work environment [here.](https://github.com/JeffersonLab/clas12-offline-software/blob/master/README.md)

# 1. Cloning the Repository

The Java ARchive file, JAR file, is like a zip file that contains compiled java code (.class) in addition to meta data. Essentially it provides you with access to all the various classes you may want to use in your code. There is no JAR directly available for release in the current version of the project so you must first clone this project from github to a desired path within your work space. First:

```shell 
mkdir /u/home/[USERNAME]/clasElectronPID
cd /u/home/[USERNAME]/clasElectronPID
git clone https://github.com/kuantumlad/clas12_pip.git
```

# 2. Using Maven to Create the JAR
Maven can not communicate to the outside world on the ifarm, so to get around this you must first ssh into jlabl5

```shell
ssh -Y jlabl5
cd /u/home/[USERNAME]/clasElectronPID
```
Another approach is to follow the steps under the **JLAB Certificates** section at this [site](https://github.com/JeffersonLab/clas12-offline-software/wiki/Troubleshooting) to overcome certificate issues with maven 

To be sure Maven is actually installed, it is best to check the version by typing `mvn --version` into the console. You should see
```bash
Apache Maven 3.0.5 (Red Hat 3.0.5-17)
Maven home: /usr/share/maven
Java version: 1.8.0_161, vendor: Oracle Corporation
Java home: /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.161-0.b14.el7_4.x86_64/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "3.10.0-693.21.1.el7.x86_64", arch: "amd64", family: "unix"
```

Included in the repository that was cloned is the `pom.xml` file that is the heart of the project's configuration in Maven. While scary looking the pom file contains all the information needed to build this project in the way you want. Want to use the project in a groovy script. Easy. Use this as a dependency in your code? Done. We will get to those later items later, but for now we do not need to know everything in the pom file. 

The overall structure of the pom file is found [here](https://github.com/kuantumlad/clas12_pip/blob/master/pom.xml)

Next you will need to cd to the directory the pom file is in and type into the terminal

```bash
mvn compile
mvn package
```

The last of the output from maven should resemble
```bash
[INFO] --- maven-jar-plugin:2.4:jar (default-jar) @ ElectronPID ---
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 6.951 s
[INFO] Finished at: 2018-03-23T13:31:41-04:00
[INFO] Final Memory: 22M/962M
[INFO] ------------------------------------------------------------------------
```

# 3. Using PIP in Groovy

First download the latest release of the Particle ID Electron Package from the Release tab on the github page. Next, `cd` to the home directory and look for a `.groovy` folder. If you do not have one make the directory by typing `mkdir .groovy`, cd into that and if no `lib` directory exists then make one. Move the electron PIP JAR file into `~.groovy/lib/` . Better yet you can download the JAR file into that folder using github. It is now that you will be able to use the ElectronPID package in your groovy scripts by adding the following line at the beginning of the .groovy file: 

```javascript
package org.jlab.clas.analysis.clary 
```

That's it!

# 4. Using PIP as a Maven Dependency

If instead of writing analysis code in a groovy script using PIP, you would rather use JAVA it is still possible to integrate the PIP project into your project with some modifications to your new project's pom file. This will require installing the PIP artifact (an artifact is a file, typically a JAR, that used in the repositories) into the local maven repository. 

To install the ElectronPID into the local maven repository first cd to the location with the PIP pom file and then in the terminal type:

```bash
mvn clean install
```

This will create a file location with the path name as defined by the groupId tag within the .m2 directory (located in /home/). To list the items within the local repository that maven will call in building the new project do

`ls /u/home/[USERNAME]/.m2/repository/org/jlab/clas/analysis/clary/ElectronPID/1.0-SNAPSHOT/`

In principle you should see the .jar and .pom file as well as 2 other files. If this is the case then the install went correctly. 

To incorporate this into your new project, open up the new project's pom.xml file and add the following between the xml dependencies tags:

```xml
<dependency>                                                                                                                                                                                      
    <groupId>org.jlab.clas.analysis.clary</groupId>                                                                                                                                                 
    <artifactId>ElectronPID</artifactId>                                                                                                                                                            
    <version>1.0-SNAPSHOT</version>                                                                                                                                                                 
    <type>jar</type>                                                                                                                                                                                
    <scope>system</scope>                                                                                                                                                                           
    <systemPath>/u/home/[USERNAME]/clasElectronPID/target/ElectronPID-1.0-SNAPSHOT.jar</systemPath>                                                                                           
</dependency>    
```

Then in-between the repositories tag add:
```xml
<repository>                                                                                                                                                                                      
   <id>ElectronPID</id>                                                                                                                                                                            
   <url>file://u/home/[USERNAME]/clasElectronPID/target/ElectronPID-1.0.SNAPSHOT.jar</url>                                                                                                   
</repository> 
```

To finish this step go the the directory with the new project's pom file to execute the following maven commands:

```bash
mvn compile
mvn package
```

ADD HOW TO GET CODE TO EXECUTE