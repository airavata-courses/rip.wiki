# To set up the project for Assignment 2:

**UPDATE:** There is a backup client called "MightWorkClient.java" inside the ThriftServer module. Use this client just in case the Django_module does not work.

## Required dependencies and tools:
1. Maven
2. MongoDB
3. Python3
4. Django
5. NodeJs
6. VueJs

**Note:**
1. Create a new directory for each branch. 
2. Before proceeding make sure that you have kafka and zookeeper configured. If not please look at this [link](https://github.com/airavata-courses/rip/wiki/Setting-up-zookeeper-and-kafka) to configure

## To set up thrift server1.0:
1. pull the code from the github using the following command

    `git clone -b ThriftServer1.0 https://github.com/airavata-courses/rip.git`
2. Navigate into the folder using command prompt and type the following command

    `mvn clean install`
3. Go into target folder and type the following

    `java -jar UploadAPI-0.0.1-SNAPSHOT.jar`
4. The server should start running on localhost:8888 to verify head over to the following [link](http://localhost:8888/welcome)
5. The following are the services offered by the server
    1. http://localhost:8888/upload - for file upload service
    2. http://localhost:8888/download - for file download service and getting list of files
    3. http://localhost:8888/echo - for message echo service
    4. http://localhost:8888/getjsonfile - for getting the coordinates of the element in the file

## Steps to run JSONParser
1. pull the code from the github using the following command

    `git clone -b JSONParser https://github.com/airavata-courses/rip.git`
2. Navigate into the folder using command prompt and type the following command

    `mvn clean install`

3. Go into target folder and type the following

    `java -jar JSONParser-0.0.1-SNAPSHOT`
4. The server should start running on localhost:8810 and offers the following services:
    1. http://localhost:8810/getjsonfile - gets the requested file's coordinates

## Steps to run KafkaByte Extractor

1. Start the Zookeeper and kafka
2. Create a topic called topic1 (for help visit [here](https://github.com/airavata-courses/rip/wiki/Setting-up-zookeeper-and-kafka) for steps to configure kafka and zookeeper)
3. Start MongoDB database

4. Clone the branch KafkaByte with the following command

    `git clone -b KafkaByte https://github.com/airavata-courses/rip.git`
   
5. Run the Program 

    `mvn clean install`

    `java -jar target/spring-boot-kafka-consumer-example-0.0.1-SNAPSHOT.jar`

## Setup Front-end Requirements

1. For Django , you need to have the following installed:

   a)Python3
   b)PIP
   c)venv

2. For VueJs , you need to have the following installed:

   a)npm
   b)Vue Cli
   c)Axios

    
## Steps to run Front-End Module

 **Note :** Start Thrift Server Before the Front_end Module.
1. To run Front_end Module

   `git clone -b Front_end_module_1.0 https://github.com/airavata-courses/rip.git`

   `cd rip`

   `cd django_vue_try1`

1) Run Django using the following command:

    `cd API`

    `python manage.py runserver`
   

2)Switch to a new terminal tab and run VueJs using the following command:

   `cd django_vue_try1`
   
   `npm install`
    
   `npm run dev`

## Steps to run MongoManager1.1 Module
1. Clone the branch MongoManager1.1 with the following command
   
     `git clone -b MongoManager1.1 https://github.com/airavata-courses/rip.git`

2. Run the Program

     `mvn clean install`


