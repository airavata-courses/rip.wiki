# To set up the project for assignment 1:

## Required dependencies and tools:
1. Maven
2. MongoDB
3. Python3

create a new directory for each branch.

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

