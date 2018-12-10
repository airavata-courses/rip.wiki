# Assignment 4

## GOAL
Goal of assignment 3 implement certain functionalities as requested by the mentor.
Some of the major functionalities include:
1) Allowing the user to view the uploaded files
2) Allow the user to obtain the JSON information of the metadata, select the required files to generate a graph to view the graph on the webpage.
3) Another problem we faced was that when the user requests to view the list of files uploaded, the request goes to only one of the three ThriftServers and the list returned is the list of files uploaded to the server processing the request from it's local storage.

## Problems faced
Consider the current architectural diagram :

<a href="https://ibb.co/qBBQpVS"><img src="https://i.ibb.co/H778q3S/1.png" alt="1" border="0"></a>

1. The user uploads the file from the front end module. The file is broken down into multiple chunks which are to be uploaded.
2. The requests hit one of the three ThriftServer instances and and the first chuck is written to it. The consecutive requests carrying the next chuck gets redirected to any of those three instances. If the chuck is redirect to the same server as that of the previous, the write operations succeeds. If the chunk is redirected to a different instance then operation fails as there are no previously written chunks.

### Proposed solution 1:
We can take advantage of a **Network Access Storage (NAS)** which can be used to **mount multiple nodes to the same disk** and all the read and write operations are taken care of by using the **Network File System (NFS) protocol** as shown in the diagram below:

<a href="https://ibb.co/wgy81Wg"><img src="https://i.ibb.co/ZXdvC8X/2.png" alt="2" border="0"></a>

The other problem that we faced was that the infrastructure provided to us does not support this feature as shown below

<a href="https://ibb.co/2NR0r5B"><img src="https://i.ibb.co/tXnw635/problem.png" alt="problem" border="0"></a>

and it would need admin privileged for openstack to enable it.

<a href="https://ibb.co/YXJHNsF"><img src="https://i.ibb.co/ypKHNjc/auth-Error.png" alt="auth-Error" border="0"></a>

### Proposed solution 2:
Instead of using a NAS Storage we could use a google drive.
The google drive authentication is as follows:
1) The user navigates to the website, signin and get authenticated with gdrive.
2) An access token is returned to the front end module, upload and retrieve functionalities are done using the Access token.

<a href="https://ibb.co/4pZnxNK"><img src="https://i.ibb.co/7KJdFyj/3.png" alt="3" border="0"></a>

After uploading the FileID is returned from the gdrive API which is passed on from front end to the thriftserver and then to the JSONParser. The JSONParser downloads the file from gdrive using the FileID and parses it.

The problem here is that there are multiple access tokens to be managed since there are three instances of front end. Thus maintaining a single authentication session was not possible. Moreover the same access token is required all the other services which interacts with gdrive. 

One possible solution was to have a centralized Access token management system such as IdentityServer/Keycloak 

<a href="https://ibb.co/YccQDbn"><img src="https://i.ibb.co/GWWpsFY/4.png" alt="4" border="0"></a>

## Project

The website is hosted at this [link](somelink)

for testing the upload functionalities the input files can be found in [Assignment 2 Wiki](https://github.com/airavata-courses/rip/wiki/Assignment-2-Setup)

The various end-points for the thrift server can be found in [Assignment 3 Wiki](https://github.com/airavata-courses/rip/wiki/Assignment-3)

The REST ens-points are as follows:

IP: 149.165.156.103

1. IP:3001/upload - for file upload service
2. IP:3001/download - for file download service and getting list of files
3. IP:3001/getallfiles - for getting the list of uploaded files
4. IP:3001/getjsonfile - for getting the coordinates of the element in the file

Jenkins is hosted [here](http://149.165.156.103:5555). Contact our team to obtain user ID and Password.