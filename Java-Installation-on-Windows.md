1. Download and install [JDK 1.8](http://bit.ly/javaJdkDownload) for windows base on your OS
1. add JAVA_HOME to Environment System Variables 
* On your windows, search for **Environment Variables**
* * Click **New** under **System Variables**
* * * Variable name: **JAVA_HOME**
* * * Variable value: **C:\Program Files\Java\jdk1.8.0_73**
* * Click **OK**
3. add **JAVA_HOME** system variables to **Path**
* Double click the **Path** in **System variables**
* * Click **New**
* * * %JAVA_HOME%\bin
* * Click **Ok** button
* Open Command Prompt to verify installation
```bash
C:\>java -version
```
_It should display the java version installed and configured to the system_
* Type **echo %JAVA_HOME%** and hit enter
```bash
C:\>echo %JAVA_HOME%
C:\Program Files\Java\jdk1.8.0_73
```