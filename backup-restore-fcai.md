# Backing up and restoring FCAI components
If something bad happens, what do you need as backup and how do you recover?

## Front-end things to back up
- User registry (LDAP) options
  - LDIF backup via slapcat, restore via slapadd
  - backup, restore openldap back-end DBs at /var/lib/ldap 
- docker volumes
  - docker_host:/amldb (AML DB2 database)
  - docker_host:/amlcerts (certificates)
- docker images
  - docker_host: fcai-db-1.0.1.0-image.tar (fcai-db)
  - docker host: fcai-node-1.0.1.0-image.tar (fcai-node)