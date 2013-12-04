### Buildpack information for Cloud Foundry v2

[Custom buildpacks](http://docs.cloudfoundry.com/docs/using/deploying-apps/buildpacks.html)

### List of available buildpacks

### Built-in:

* https://github.com/cloudfoundry/java-buildpack
* https://github.com/cloudfoundry/heroku-buildpack-ruby
* https://github.com/cloudfoundry/heroku-buildpack-nodejs

### Community created:

* https://github.com/glyn/virgo-buildpack
* https://github.com/jmcc0nn3ll/jetty-buildpack
* https://github.com/dmikusa-pivotal/cf-php-apache-buildpack
* https://github.com/mstine/heroku-buildpack-clojure
* https://github.com/BrianMMcClain/heroku-buildpack-haskell
* https://github.com/michaljemala/cloudfoundry-buildpack-go
* https://github.com/hmalphettes/heroku-buildpack-go
* https://github.com/Orange-OpenSource/java-buildpack/blob/jonas/docs/container-jonas.md
* https://github.com/dmikusa-pivotal/cf-test-buildpack
* https://github.com/cloudfoundry-community/nginx-buildpack
* https://github.com/cloudfoundry-community/.net-buildpack
* https://github.com/ephoning/heroku-buildpack-python
* https://github.com/joshuamckenty/heroku-buildpack-python
* https://github.com/strongloop/dist-paas-buildpack
* https://github.com/friism/heroku-buildpack-mono with sample app that compiles during staging https://github.com/jbayer/nancy-demo-hosting-self

### Known-to-work unmodified Heroku buildpacks:

* https://github.com/heroku/heroku-buildpack-php
* https://github.com/iphoting/heroku-buildpack-php-tyler
* https://github.com/heroku/heroku-buildpack-python
* https://github.com/heroku/heroku-buildpack-scala with https://github.com/jbayer/hello-scala

### Will not work:

* https://github.com/ryandotsmith/null-buildpack - this uses a Procfile run type of 'program' which CF does not support, and also CF will detect the app as "flapping" as it is not long-running

### Buildpacks plus manual steps

* [[Joomla CMS on Cloud Foundry v2]]

### Old posts prior to buildpack support

* [Play! support](https://github.com/cloudfoundry-community/cf-docs-contrib/wiki/Play)
* [[Downloading apps]]