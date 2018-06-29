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
- Configuration
  - Ambari PostgreSQL database (refer to https://www.postgresql.org/docs/9.2/static/backup.html for backup option, e.g. _pg_dumpall_ or file system level backup)
    - If the file system level option is chosen, backup _/var/lib/pgsql/data_
  - IOP service configuration directories
- Software
  - FCAI
    - master
    - gateway
  - IOP