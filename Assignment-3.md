# Assignment 3 Wiki

## GOAL
Goal of assignment 3 is to make the application scalable, fault tolerance and load balanced. We have provided the links to compare a few of the serious offered and how they behave when scaled (3 times) vs single instance. We used jmeter to generate the performance graphs.

## Technologies used:
We have used jenkins to deploy various services as a docker container. To be more specific it is a docker swarm configuration in the scaled version, while it is a docker-compose  file in the unscaled version.

The scaled version consists of two worker nodes with a single manager all in the same swarm.

To obtain an user ID and password to look at our [Jenkins configuration](http://149.165.156.103:5555) kindly drop us a message.

## Problems faced:
Since our application largely deals with files, one of the services was not scalable as it led to file inconsistencies across various nodes. Thus we provided two separate link to test a scaled and an unscaled version.

**Note:** file upload might not work in the scaled version.

## Performance graphs:
1. [GetFile service in scaled mode.](https://getfileservicescaled.herokuapp.com/)
2. [GetFile service in unscaled mode.](https://getfileservicesuncaled.herokuapp.com/)
3. [Echo service in scaled mode.](https://echoservicescaled.herokuapp.com/index.html)
4. [Echo service in unscaled mode.](https://getfileservicesuncaled.herokuapp.com/index.html)

