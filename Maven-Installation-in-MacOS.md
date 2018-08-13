1. Download and install [Maven](https://maven.apache.org/download.cgi) (choose the zip file)
1. Unzip the download file and place it which folder you want
1. Add M2_HOME in bash_profile
Terminal: **vi ~/.bash_profile**
```bash
export M2_HOME=<DIR>/apache-maven-3.3.9
export PATH=$PATH:$M2_HOME/bin
```
* open a new terminal to check if properly configure
* type **echo $M2_HOME** and hit enter
```bash
$ echo $M2_HOME
/usr/local/apache-maven/apache-maven-3.3.9
```
* type echo **mvn -version** and hit enter
```bash
$ mvn -version
Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-11T00:41:47+08:00)
Maven home: /usr/local/apache-maven/apache-maven-3.3.9
Java version: 1.8.0_102, vendor: Oracle Corporation
Java home: /Library/Java/JavaVirtualMachines/jdk1.8.0_102.jdk/Contents/Home/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "mac os x", version: "10.12.6", arch: "x86_64", family: "mac"
```
