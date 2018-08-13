1. Download and install [Maven](https://maven.apache.org/download.cgi) (choose the zip file)
1. Unzip the download file and place it in **C:** drive
1. Add M2_HOME in bash_profile
* On your windows, search for **Environment Variables**
* * Click **New** under **System Variables**
* * * Variable name: **M2_HOME**
* * * Variable value: **C:\apache-maven-3.3.9**
* * Click **OK**
3. add **JAVA_HOME** system variables to **Path**
* Double click the **Path** in **System variables**
* * Click **New**
* * * %M2_HOME%\bin
* * Click **Ok** button
* Open Command Prompt to verify installation
```bash
C:\>mvn -version
```
_It should display the maven version installed and configured to the system_
* Type **echo %M2_HOME%** and hit enter
```bash
C:\>echo %M2_HOME%
C:\apache-maven-3.3.9
```