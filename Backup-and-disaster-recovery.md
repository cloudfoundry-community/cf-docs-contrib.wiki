This page documents best practises for backup and disaster recovery of a production Cloud Foundry clusters.

## AWS, bosh-bootstrap & bosh-cloudfoundry

Assumptions:

* Inception-server via [cloudfoundry-community/inception-server](https://github.com/cloudfoundry-community/inception-server) 
* BOSH via [cloudfoundry-community/bosh-bootstrap](https://github.com/cloudfoundry-community/bosh-bootstrap) 
* Cloud Foundry via [cloudfoundry-community/bosh-cloudfoundry](https://github.com/cloudfoundry-community/bosh-cloudfoundry)
* Deployed to AWS

#### Inception-server

##### Backup procedure
* Make an AWS AMI from the inception server
* Make a backup of [your workstation]::`~/.inception-server`

##### Recovery procedure
* Launch a new instance from your backup AWS AMI
* Restore the backup of [your workstation]::`~/.inception-server`
* Reassign the elastic IP (as specified in `~/.inception_server/settings.yml`

#### MicroBOSH

##### Backup procedure
* `bosh backup` makes a `.tgz` of MicroBOSH director to the persistent disk of the MicroBOSH
```
vcap@<your-microBOSH>:~$ tar -tvzf /var/vcap/store/director/backup.tgz
-rw-r--r-- vcap/vcap    551680 2013-11-03 17:06 logs.tgz
-rw-r--r-- vcap/vcap    622600 2013-11-03 17:06 task_logs.tgz
-rw-r--r-- vcap/vcap     97086 2013-11-03 17:06 director_db.sql
-rw-r--r-- vcap/vcap 2541332276 2013-11-03 17:11 blobs.tgz
```

##### Recovery procedure

#### Cloud Foundry

##### Backup procedure

##### Recovery procedure