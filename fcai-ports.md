## FCAI Ports
This describes connections to / between FCAI components.

---
### Front-end


#### FCAI UI
- docker_host:30400
 
#### FCAI DB
- docker_host:30600

---
### Back-end

#### HDFS
- gateway:50010 (dfs.datanode.address)
- gateway:50475 (dfs.datanode.https.address)
- gateway:8010 (dfs.datanode.ipc.address)
- master:50070 (dfs.namenode.http-address)
- master:50470 (dfs.namenode.https-address)
- master:8020 (dfs.namenode.rpc-address)


#### YARN
- master:8188 (yarn.timeline-service.webapp.address)
- master:8190 (yarn.timeline-service.webapp.https.address)
- 

#### Zookeeper
- master:2181
- gateway:2181