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

### Recover terminated MicroBosh on AWS

1. Assumptions
	1. Persistent EBS volume for terminated MicroBosh is still around
	1. `bosh-deployments.yml` for terminated MicroBosh in git is up-to-date
	1. `micro_bosh.yml` for terminated MicroBosh in git is up-to-date

1. `cd path/to/deployments` (directory containing your bosh-deployments.yml file)

1. In `bosh-deployments.yml` for terminated MicroBosh
	1. Take note of its ami (e.g. ami-12345)
	1. Take note of its persistent disk's volume-id (e.g. vol-111111)

1. `mv bosh-deployments.yml bosh-deployments-old.yml`

1. Deploy a new MicroBosh
	1. `be bosh micro deploy ami-12345`
	1. Take note of the new persistent disk's volume-id (e.g. vol-222222)
	
1. On the new MicroBosh
	1. `sudo -i`
	1. `monit stop all`
	1. `watch monit summary`
	1. Wait until jobs are no longer being monitored
	1. `sv stop agent`
	1. `mount`
	1. Take note of device for `/var/vcap/store` (e.g. `/dev/xvdf1`, which corresponds to `/dev/sdf` in the AWS console)
	1. `umount /var/vcap/store`

1. In the AWS console
	1. Detach the new persistent EBS volume (vol-222222 from new `bosh-deployments.yml`) from the new MicroBosh instance
	1. Attach old persistent EBS volume (vol-111111 from old `bosh-deployments.yml`) to the new MicroBosh instance, use the same device as new persistent volume (e.g. `/dev/sdf`)

1. Back on the new MicroBosh
	1. `sudo -i`
	1. `sed -i 's/vol-222222/vol-111111/' /var/vcap/bosh/settings.json`
	1. `sv start agent`
	1. `watch monit summary`

1. `sed -i 's/vol-222222/vol-111111/' bosh-deployments.yml`
1. `rm bosh-deployments-old.yml`
1. `git commit`
1. `git push`
1. In the AWS console, delete the unused EBS volume `vol-222222`


#### Cloud Foundry

##### Backup procedure

##### Recovery procedure