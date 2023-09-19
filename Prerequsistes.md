Welcome to the Local-3Tier-Deployment wiki!

Lets do the prerequisites and installation snapshots for reference

I am using Mac Book Air with M1 chip, created a folder locally with name : [Local-3Tier-Deployment](https://github.com/mano444/Local-3Tier-Deployment)


- **Java Development Kit (JDK)**: [Install JDK](https://www.oracle.com/java/technologies/javase-downloads.html)

I already have jdk installed on my system 


<img width="885" alt="Screenshot 2023-09-17 at 8 23 13 PM" src="https://github.com/mano444/Local-3Tier-Deployment/assets/66671306/a00a2f09-2b58-4e6b-9421-fe60b381d291">




- **Maven**: [Install Maven](https://maven.apache.org/install.html)

Downloaded maven zip file locally from https://dlcdn.apache.org/maven/maven-3/3.9.4/binaries/apache-maven-3.9.4-bin.zip
* unzipped it 

<img width="972" alt="Screenshot 2023-09-17 at 9 39 54 PM" src="https://github.com/mano444/Local-3Tier-Deployment/assets/66671306/0e3d094a-de1e-492c-a869-304f423827bc">

Go to the path and follow below commands 
*  mv apache-maven-3.9.4  /usr/local/bin 
* cd /usr/local/bin/apache-maven-3.9.4/
* sudo chmod +x .
* mvn --version
* (then mvn works everywhere locally ) 

- **Application Server (e.g., Tomcat)**: [Install Tomcat](http://tomcat.apache.org/)
*  mv apache-maven-3.9.4  /usr/local/bin 
* cd /usr/local/bin/apache-tomcat-10.1.13/
* sudo chmod +x .
* tomcat --version

<img width="896" alt="Screenshot 2023-09-17 at 11 47 50 PM" src="https://github.com/mano444/Local-3Tier-Deployment/assets/66671306/65659c71-8bf2-4334-9e83-d657b022b4bf">

run ./startup.sh and you would see default apache page in http://localhost:8080/ 



- **Database Server (e.g., MySQL)**: [Install MySQL](https://dev.mysql.com/downloads/installer/)

* Follow instructions to download mysql, remember root pwd created at this stage( we need to use it to interact with mysql in terminal) 
* check sql service is running or not 
* check mysql --version , connect to sql with root pwd created 

*  export PATH="/usr/local/mysql/bin:$PATH"
* launchctl list | grep mysql        
*  % mysql --version                         


<img width="896" alt="Screenshot 2023-09-18 at 9 18 00 PM" src="https://github.com/mano444/Local-3Tier-Deployment/assets/66671306/d55b4431-444c-40f7-ad44-3a18213aee74">




