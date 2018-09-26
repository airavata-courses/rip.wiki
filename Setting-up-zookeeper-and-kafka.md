# This page helps setting up zookeeper and kafka on windows and Linux systems

## Windows:
Download zookeeper from [here](https://zookeeper.apache.org/) and extract the contents.

Download kafka from [here](https://kafka.apache.org/downloads) extract the contents.

**Note:** Download the binaries

### Zookeeper

1. Goto your Zookeeper config directory. For me its C:\zookeeper\conf

2. Rename file “_zoo_sample.cfg_” to “_zoo.cfg_”

3. Open zoo.cfg in any text editor like notepad but I prefer notepad++.

4. Find & edit _dataDir=/tmp/zookeeper_ to _:\zookeeper\data_

5. Add entry in System Environment Variables as we did for Java

    a. Add in System Variables _ZOOKEEPER_HOME = C:\zookeeper_

    b. Edit System Variable named “Path” add _;%ZOOKEEPER_HOME%\bin;_

6. You can change the default Zookeeper port in zoo.cfg file (Default port 2181).

7. Run Zookeeper by opening a new cmd and type zkserver.

### Kafka

1. Go to your Kafka config directory. For me its C:\kafka\config

2. Edit file “server.properties”

3. Find & edit line “log.dirs=/tmp/kafka-logs” to “log.dir= C:\kafka\kafka-logs”.

4. If your Zookeeper is running on some other machine or cluster you can edit “zookeeper.connect:2181” to your custom IP and port. For this demo we are using same machine so no need to change. Also Kafka port & broker.id are configurable in this file. Leave other settings as it is.

5. Your Kafka will run on default port 9092 & connect to zookeeper’s default port which is 2181.

### To run:

1. Start the Zookeeper by the command zkserver

2. Start kafka

`C:\kafka_versionNumber> .\bin\windows\kafka-server-start.bat .\config\server.properties`

3. Create a topic called topic1 in kafka

`C:\kafka_versionNumber>\bin\windows> kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic topic1`

## Linux:

Download the required distribution files from the official website for zookeeper and kafka as mentioned above.

### Zookeeper

1. Extract the tar file and navigate inside the folder

`$ tar -zxf zookeeper-<version>.tar.gz
$ cd zookeeper-<version>`

2. Make a folder call it data

`$ mkdir data`

3. Open zoo.conf file and change to the following configuration

`$ vi conf/zoo.cfg

tickTime = 2000
dataDir = /path/to/zookeeper/data
clientPort = 2181
initLimit = 5
syncLimit = 2`

4. To start the server type the following

`$ bin/zkServer.sh start`

### Kafka

1. Extract the tar files as follows and navigate inside

`$ tar -zxf kafka_<version> tar.gz
$ cd kafka_2.11.0.9.0.0`

2. Start kafka with the following command

`bin/kafka-server-start.sh config/server.properties`

### To run:

1. Create a topic called _topic1_ with the following command

`./kafka-topics.sh --create  --topic topic1 --zookeeper localhost:2181 --partitions 1 --replication-factor 1`

## References:
1. https://dzone.com/articles/running-apache-kafka-on-windows-os
2. https://www.tutorialspoint.com/apache_kafka/apache_kafka_installation_steps.htm
3. https://gist.github.com/pkafel/7cca260427532bf64c58407964c623d2