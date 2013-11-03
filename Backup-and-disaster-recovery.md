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

##### Recovery procedure

#### Cloud Foundry

##### Backup procedure

##### Recovery procedure
