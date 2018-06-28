## FCAI Ports 1.0.1
This list ports used in connections to / between FCAI components.

---
### Front-end

#### FCAI UI
- ambari:30400 (browser & API access)
 
#### FCAI DB2
- ambari:30600 (db2 SSL)
- ambari:30500 (db2 non-SSL)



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
- master:8030 (yarn.resourcemanager.scheduler.address)
- master:8025 (yarn.resourcemanager.resource-tracker.address)
- master:8050 (yarn.resourcemanager.address)
- master:8141 (yarn.resourcemanager.admin.address)
- gateway:45454 (yarn.nodemanager.address)

#### MapReduce
- master:10020 (mapreduce.jobhistory.address)
- gateway:13562 (mapreduce.shuffle.port)

#### Hive
- master:10001 (hive.server2.thrift.http.port)
- master:9083 (hive.metastore)
- master:50111 (webhcat templeton)

#### Spark
- master:18081 (spark.history.ui)
- master:4038 (spark.thriftserver.ui)
- master:10016 (hive.server2.thrift.port)

#### Zookeeper
- master:2181
- gateway:2181

---
### Management (Ambari)

#### Ambari
- ambari:8081 (UI & API)
- ambari:8440 (agent handshake)
- ambari:8441 (agent heratbeat)