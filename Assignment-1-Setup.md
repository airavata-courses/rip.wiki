# To set up the project for assignment 1:

## Required dependencies and tools:
1. Maven
2. MongoDB
3. Python3
4. Django

**Note:**
1. Create a new directory for each branch. 
2. Create a new Directory in C:\ call it _sharedDirectory_.

## To set up thrift server:
1. pull the code from the github using the following command

    `git clone -b ThriftServer https://github.com/airavata-courses/rip.git`
2. Navigate into the folder using command prompt and type the following command

    `mvn clean install`
3. Go into target folder and type the following

    `java -jar UploadAPI-0.0.1-SNAPSHOT.jar`
4. The server should start running o localhost:8888 to verify head over to the following [link](http://localhost:8888/welcome)
5. The following are the services offered by the server
    1. http://localhost:8888/upload - for file upload service
    2. http://localhost:8888/download - for file download service
    3. http://localhost:8888/echo - for message echo service

## Steps to run KafkaByte Extractor

1. Start the Zookeeper by the command zkserver

2. Start kafka 

   `C:\kafka_versionNumber> .\bin\windows\kafka-server-start.bat .\config\server.properties`
3. Create a topic called topic1 in kafka

    `C:\kafka_versionNumber>\bin\windows> kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic topic1`

3. Start MongoDB database

4. Clone the branch KafkaByte with the following command

    `git clone -b KafkaByte https://github.com/airavata-courses/rip.git`
   
5. Run the Program 

    `mvn clean install`

    `java -jar target/spring-boot-kafka-consumer-example-0.0.1-SNAPSHOT.jar`
    
## Steps to run Front-End Module

 **Note :** Start Thrift Server Before Django_Module.
1. To run Django_Module

   `git clone -b MongoDB_Connection_Example https://github.com/airavata-courses/rip.git`

   `cd rip`

   `python manage.py runserver`
