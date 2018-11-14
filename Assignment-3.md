# Assignment 3 Wiki

## GOAL
Goal of assignment 3 is to make the application scalable, fault tolerance and load balanced. We have provided the links to compare a few of the serious offered and how they behave when scaled (3 times) vs single instance. We used jmeter to generate the performance graphs.

## Technologies used:
We have used jenkins to deploy various services as a docker container. To be more specific it is a docker swarm configuration in the scaled version, while it is a docker-compose  file in the unscaled version.

The scaled version consists of two worker nodes with a single manager all in the same swarm.


<a href="https://ibb.co/iwsoX0"><img src="https://preview.ibb.co/c9dTX0/stack.png" alt="stack" border="0"></a>


To obtain an user ID and password to look at our [Jenkins configuration](http://149.165.156.103:5555) kindly drop us a message.

## Thrift endpoints
Use the scaled or unscaled service's IP as mentioned below along with the port numbers
1. Scaled service: 129.114.104.73
2. Unscaled service : 149.165.156.103

The following are the services offered by the server
1. IP:8888/upload - for file upload service*
2. IP:8888/download - for file download service and getting list of files*
3. IP:8888/echo - for message echo service
4. IP:8888/getjsonfile - for getting the coordinates of the element in the file

**Note * indicates** : Might not work for scaled service.
For the required files to upload check assignment2 wiki page.

## Problems faced:
Since our application largely deals with files, one of the services was not scalable as it led to file inconsistencies across various nodes. Thus we provided two separate link to test a scaled and an unscaled version.

**Note:** file upload might not work in the scaled version.

## Performance graphs:
1. [GetFile service in scaled mode.](https://getfileservicescaled.herokuapp.com/)
2. [GetFile service in unscaled mode.](https://getfileservicesuncaled.herokuapp.com/)
3. [Echo service in scaled mode.](https://echoservicescaled.herokuapp.com/index.html)
4. [Echo service in unscaled mode.](https://getfileservicesuncaled.herokuapp.com/index.html)

