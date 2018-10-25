# To set up the project for Assignment 2:

**UPDATE:** There is a backup client called "MightWorkClient.java" inside the ThriftServer module. Use this client just in case the Django_module does not work.

## Required dependencies and tools:
1. Maven
2. MongoDB [hosted. No need to install on local system]
3. Python3
4. Django
5. NodeJs
6. VueJs

**Note:**
1. Create a new directory for each branch. 
2. Before proceeding make sure that you have kafka and zookeeper configured. If not please look at this [link](https://github.com/airavata-courses/rip/wiki/Setting-up-zookeeper-and-kafka) to configure
3. To download some of the test files click on the following links
    1. [R3B_film 2_em_exc520.csv](http://s000.tinyupload.com/?file_id=19768541751315335799)
    2. [R3B_film 1_lifetime_em590.csv ](http://s000.tinyupload.com/?file_id=13252446895744495846)
    3. [R3B_soln 2_em_exc520.csv](http://s000.tinyupload.com/?file_id=60223448523358783062)
    4. [R3B_soln 2_lifetime_em620.csv](http://s000.tinyupload.com/?file_id=03527940288624510100)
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
    2. http://localhost:8888/download - for file download service and getting list of files*
    3. http://localhost:8888/echo - for message echo service*
    4. http://localhost:8888/getjsonfile - for getting the coordinates of the element in the file*

'*' See disclaimer at the end of the wiki.

## Steps to run JSONParser
1. pull the code from the github using the following command

    `git clone -b JSONParser https://github.com/airavata-courses/rip.git`
2. Navigate into the folder using command prompt and type the following command

    `mvn clean install`

3. Go into target folder and type the following

    `java -jar JSONParser-0.0.1-SNAPSHOT`
4. The server should start running on localhost:8810 and offers the following services:
    1. http://localhost:8890/getjsonfile - gets the requested file's coordinates
    
## Steps to run Front-End Module

 **Note :** Start Thrift Server Before the Front_end Module.

### Requirements
1. For Django , you need to have the following installed:

   a) Python3
   b) PIP
   c) venv

2. For VueJs , you need to have the following installed:

   a) npm
   b) Vue Cli
   c) Axios

### Setup

1. To run Front_end Module

   `git clone -b Front_end_module_1.0 https://github.com/airavata-courses/rip.git`

   `cd rip`

   `cd django_vue_try1`

2. Run Django using the following command:

    `cd API`

    `python manage.py runserver`
   

3. Switch to a new terminal tab and run VueJs using the following command:

   `cd django_vue_try1`
   
   `npm install`
    
   `npm run dev`

## Steps to run MongoManager1.1 Module
1. Clone the branch MongoManager1.1 with the following command
   
     `git clone -b MongoManager1.1 https://github.com/airavata-courses/rip.git`

2. Run the Program

     `mvn clean install`

3. Go into target folder and type the following

    `java -jar JM-0.0.1-SNAPSHOT.jar`

4. The server should start running on localhost:8810 and offers the following services:
    1. http://localhost:8810/insertservice - for inserting a set of generated coordinates for a particular experiment
    2. http://localhost:8810/getjsonfile - for obtaining a the coordinates for the given experiment

**Note:** There is no need to install mongoDB on the system as we are using a hosted solution.

## Disclaimer
The services marked by * are not available to test directly from the front end as of now. They are still available to test with the mightworkclient.java inside the ThriftServer1.0 project. All the features can be tested by running this client.


