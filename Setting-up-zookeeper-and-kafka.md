# This page helps setting up zookeeper and kafka on windows and Linux systems

## Windows:
Download zookeeper from [here](https://zookeeper.apache.org/) and extract the contents.

Download kafka from [here](https://kafka.apache.org/downloads) extract the contents.

**Note:** Download the binaries

1. Goto your Zookeeper config directory. For me its C:\zookeeper\conf

2. Rename file “zoo_sample.cfg” to “zoo.cfg”

3. Open zoo.cfg in any text editor like notepad but I prefer notepad++.

4. Find & edit dataDir=/tmp/zookeeper to :\zookeeper\data

5. Add entry in System Environment Variables as we did for Java

    a. Add in System Variables ZOOKEEPER_HOME = C:\zookeeper

    b. Edit System Variable named “Path” add ;%ZOOKEEPER_HOME%\bin;

6. You can change the default Zookeeper port in zoo.cfg file (Default port 2181).

7. Run Zookeeper by opening a new cmd and type zkserver.


## References:
1. https://dzone.com/articles/running-apache-kafka-on-windows-os