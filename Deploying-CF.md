Getting your own instance of Cloud Foundry going is tricky.

Here are some guides to get you started:

For CF v1:

* [Setting up CloudFoundry v1 on AWS](http://blog.f12.no/wp/2013/04/11/cloudfoundry-v1-setup/) by Anders

A bunch of community projects have sprung up around deploying CF v2:

Single machine CF "Dev boxes":
* [bosh-lite](https://github.com/cloudfoundry/bosh-lite) 
* [cf-nise-installer -> Nise BOSH with Vagrant](https://github.com/yudai/cf_nise_installer)
* [cf-vagrant-installer -> Chef with vagrant](https://github.com/Altoros/cf-vagrant-installer)
   * [Installing Cloud Foundry on Vagrant](http://blog.cloudfoundry.com/2013/06/27/installing-cloud-foundry-on-vagrant/)
   * [How to Deploy Cloud Foundry v2 to AWS via Vagrant	](http://www.activestate.com/blog/2013/07/how-deploy-cloud-foundry-v2-aws-vagrant)

Full environments:
* [bosh-cloudfoundry -> scripted installs to AWS and Openstack ](https://github.com/cloudfoundry-community/bosh-cloudfoundry)
* [Official (manual) guide for deploying on AWS using bosh](http://docs.cloudfoundry.com/docs/running/deploying-cf/ec2/index.html)