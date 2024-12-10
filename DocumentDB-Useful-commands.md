DocumentDB is accessible from a VPN tunnel. Please connect VPN before you execute the commands below.

**Download the Amazon DocumentDB Certificate Authority (CA) certs required to authenticate to your cluster**
```bash
wget <https://s3.amazonaws.com/rds-downloads/rds-combined-ca-bundle.pem>
```
**Connect to this cluster with the mongo shell**
Please use mongo CLI version 3.6 or below. Documentdb doesn't support Mongo client above 3.6
```bash
mongo --ssl --host test-db-instance-01.cluster-c3okxpue4gl2.us-east-1.docdb.amazonaws.com:27017 --sslCAFile rds-combined-ca-bundle.pem --username mbmadmin --password <insertYourPassword>
```
**Connect to this cluster with an application**
```bash
mongodb://mbmadmin:<insertYourPassword>@test-db-instance-01.cluster-c3okxpue4gl2.us-east-1.docdb.amazonaws.com:27017/?ssl=true&ssl_ca_certs=rds-combined-ca-bundle.pem&replicaSet=rs0&readPreference=secondaryPreferred&retryWrites=false
```