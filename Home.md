# Welcome to the rip wiki!

**UPDATE:** There is a backup client called "MightWorkClient.java" inside the ThriftServer module. Use this client just in case the Django_module does not work.

For setting up project for assignment 1 go [here](https://github.com/airavata-courses/rip/wiki/Assignment-1-Setup)

# Idea
We are developing an online file repository (similar to Google drive) that allows the user to upload files which consists of metadata about the light frequencies generated from a device used in the experiment under consideration.

The files are then parsed and required information / metadata are extracted and uploaded into a database which are then used for further processing.

# Technologies used (to be updated as we progress)
* Backend:
    1. OpenJPA
    2. Apache Thrift
    3. MongoDB
* Frontend:
    1. Django
    2. VueJS

# Napkin Diagram
![](https://raw.githubusercontent.com/airavata-courses/rip/master/uml_SGA.jpg)

# User Story
* The user will be able to upload the files in the portal.
* Once the files are uploaded the user will get notified when the file is parsed and ready.
* The user can see the list of uploaded files and can select the required file to view the metadata information.
* The user can also delete any uploaded files along with all its metadata.​

# Value Proportion
* The main purpose of the project is to fetch data that has been measured using instruments and create an appropriate gateway for it.
* To ensure the project is maintainable by using Microservices.

