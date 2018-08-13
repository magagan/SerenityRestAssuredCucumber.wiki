1. Download and install jdk 1.8 [JDK 1.8](http://bit.ly/javaJdkDownload)
1. add JAVA_HOME to bash_profile 
* Terminal: **vi ~/.bash_profile**
```bash
export JAVA_HOME=$(/usr/libexec/java_home)
```
* open a new terminal to check if properly configure
* type **echo $JAVA_HOME** and hit enter
```bash
$ echo $JAVA_HOME
/Library/Java/JavaVirtualMachines/jdk1.8.0_102.jdk/Contents/Home
```
