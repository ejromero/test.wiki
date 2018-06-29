# Backing up and restoring FCAI components
If something bad happens, what do you need as backup and how do you recover?

## Front-end
- User registry (LDAP) options
  - LDIF backup via _slapcat_, restore via _slapadd_
  - backup/restore openldap back-end DBs at _/var/lib/ldap_
- docker volumes
  - backup/restore ambari:/amldb (AML DB2 database)
  - backup/restore ambari:/amlcerts (certificates)
- docker images
  - ambari:/repo/images/fcai-db-1.0.1.0-image.tar (fcai-db)
  - ambari:/repo/images/fcai-node-1.0.1.0-image.tar (fcai-node)
- configuration
  - ambari:/repo/aml-install/deploy

## Back-end (IOP)
- Data
  - HDFS
  - Hive
- IOP cluster configuration
  - Ambari PostgreSQL database (refer to https://www.postgresql.org/docs/9.2/static/backup.html for backup options, e.g. _pg_dumpall_ or file system level backup)
    - If the file system level option is chosen, backup _/var/lib/pgsql/data_
  - Open source services in IOP. See https://docs.hortonworks.com/HDPDocuments/HDP2/HDP-2.6.2/bk_iop-to-hdp-migration/content/backup_configurations.html, Backup WebHcat Configuration, Back up Hcatalog Configuration, Back up Spark Configuration
  - IOP master services configuration directories
    -  master:/etc/hadoop/4.2.5.0-0000/0/
    -  master:/etc/hadoop-httpfs
    -  mnaster:/etc/hbase/4.2.5.0-0000/0/
    -  master:/etc/hive/4.2.5.0-0000/0/
    -  master:/etc/hive2
    -  master:/etc/hive2-hcatalog
    -  master:/etc/hive2-webhcat
    -  master:/etc/pig/4.2.5.0-0000/0/
    -  master:/etc/spark2/4.2.5.0-0000/0/
    -  master:/etc/zookeeper/4.2.5.0-0000/0/
  - IOP slave services configuration directories
    - gateway:/etc/alternatives/hadoop-conf/
    - gateway:/etc/flume/4.2.5.0-0000/0/
    - gateway:/etc/hadoop/4.2.5.0-0000/0/
    - gateway:/etc/hbase/4.2.5.0-0000/0/
    - gateway:/etc/hive
    - gateway:/etc/hive-hcatalog
    - gateway:/etc/hive-webhcat
    - gateway:/etc/hive2
    - gateway:/etc/hive2-hcatalog
    - gateway:/etc/hive2-webhcat
    - gateway:/etc/pig/4.2.5.0-0000/0/
    - gateway:/etc/slider/4.2.5.0-0000/0/
    - gateway:/etc/spark2/4.2.5.0-0000/0/
    - gateway:/etc/zookeeper/4.2.5.0-0000/0/
- Software
  - FCAI
    - master
    - gateway
  - IOP