### Buildpack information for Cloud Foundry v2

[Custom buildpacks](http://docs.cloudfoundry.org/buildpacks/custom.html)

### List of available buildpacks

### Built-in:

* https://github.com/cloudfoundry/java-buildpack
* https://github.com/cloudfoundry/ruby-buildpack
* https://github.com/cloudfoundry/nodejs-buildpack
* https://github.com/cloudfoundry/php-buildpack
* https://github.com/cloudfoundry/go-buildpack
* https://github.com/cloudfoundry/python-buildpack
* https://github.com/cloudfoundry/staticfile-buildpack
* https://github.com/cloudfoundry/binary-buildpack
* https://github.com/cloudfoundry/dotnet-core-buildpack
* https://github.com/cloudfoundry/r-buildpack
* https://github.com/cloudfoundry/nginx-buildpack

### Community created:

* https://github.com/HelloWhizzy/DjangoCloudFoundryBuildPack - A hellodjango buildpack that allows you to rapidly create Django based Apps. It assumes Postgresql as the backend.

* https://github.com/oetiker/sourcey-buildpack - A generic buildpack with the ability to easily compile required software packages. Originally, the purpose of this buildpack was to bring good perl support to Cloud Foundry, but it turned out to be useful for compiling just about anything. To simplify the build process, sourcey comes with a plugin system to easily add new compilation helpers into the system. Examples of packages that work out of the box:
    * perl 5.20 with cpanminus
    * postgresql 9.3
    * most `./configure && make install` type applications
* https://github.com/cloudfoundry-community/cppcms-buildpack
* https://github.com/cloudfoundry-community/tomee-buildpack
* https://github.com/glyn/virgo-buildpack
* https://github.com/jmcc0nn3ll/jetty-buildpack
* https://github.com/mstine/heroku-buildpack-clojure
* https://github.com/cloudfoundry-community/cf-meteor-buildpack
* https://github.com/BrianMMcClain/heroku-buildpack-haskell
* https://github.com/mikegehard/cloudfoundry-buildpack-haskell-stack
* https://github.com/michaljemala/cloudfoundry-buildpack-go
* https://github.com/hmalphettes/heroku-buildpack-go
* https://github.com/Orange-OpenSource/java-buildpack/blob/jonas/docs/container-jonas.md
* https://github.com/dmikusa-pivotal/cf-test-buildpack
* https://github.com/cloudfoundry-community/.net-buildpack
    * supports Mono 3.4.0
* https://github.com/ephoning/heroku-buildpack-python
    * supports Python 2, Python 3, Pypy.
* https://github.com/joshuamckenty/heroku-buildpack-python
    * does not support Python 3.
* https://github.com/ihuston/python-conda-buildpack
    * Python buildpack which uses [conda](http://conda.pydata.org) for binary package management. Useful for apps using the [PyData stack](http://pydata.org/downloads/).
* https://github.com/ihuston/ipython-notebook-buildpack
    * Ipython-notebook-buildpack is a Cloud Foundry buildpack for exposing IPython Notebook files.
* Not maintained as it's not required to support Strongloop any more. https://github.com/strongloop/dist-paas-buildpack
* https://github.com/friism/heroku-buildpack-mono 
    * with sample app that compiles during staging https://github.com/jbayer/nancy-demo-hosting-self
* https://github.com/zendtech/zend-server-php-buildpack-bluemix - Official Zend Server PHP buildpack for IBM Bluemix (works on other CF clouds too).
* https://github.com/ryandotsmith/null-buildpack
    * this uses a Procfile run type of 'program' which CF does not support, but it will work if you use a 'web' type instead of a 'program' type in your Procfile or by specifying the command yourself during the push
* https://github.com/tsl0922/java-buildpack 
    * adds maven build support for the original java-buildpack
* JBoss buildpack https://github.com/cloudfoundry-community/jboss-buildpack
* https://github.com/cloudfoundry/ibm-websphere-liberty-buildpack
* https://github.com/ChrisWhealy/cf-buildpack-erlang
* https://github.com/cloudfoundry-community/container-info-buildpack
    * a buildpack that allows exploring around the Cloud Foundry runtime container. Useful when creating other buildpacks to discover the staging and runtime environment setup / restrictions
* https://github.com/cloudfoundry-community/nginx-buildpack [deprecated in favor of [staticfile-buildpack](https://github.com/cloudfoundry-community/staticfile-buildpack)]
* https://github.com/HashNuke/heroku-buildpack-elixir
* https://github.com/gogolok/cloudfoundry-buildpack-elixir
* https://github.com/mendix/cf-mendix-buildpack
* https://github.com/cloudfoundry-community/swift-buildpack
    * Last supported Swift version is DEVELOPMENT-SNAPSHOT-2016-05-03-a (see https://github.com/cloudfoundry-community/swift-buildpack/blob/master/manifest.yml#L14). You may try https://github.com/IBM-Swift/swift-buildpack, which works well with the most recent versions of Swift and IBM's own Kitura framework runs on top of it, with other CF clouds as well.
* https://github.com/cloudfoundry-community/dotnet-core-buildpack
    * Supports .NET Core 1.0 RC2
* https://github.com/springernature/cf-rundeck-buildpack
* https://github.com/springernature/cf-sonarqube-buildpack
* https://github.com/alexandreroman/markdown-buildpack
    * a buildpack that converts Markdown pages to HTML pages
* https://github.com/GoogleCloudPlatform/buildpacks
* https://github.com/lighthouse-no/cf-buildpack-rust - Targets the SAP Cloud Foundry environment

### Known-to-work unmodified Heroku buildpacks:

* https://github.com/heroku/heroku-buildpack-php
* https://github.com/iphoting/heroku-buildpack-php-tyler
* https://github.com/emk/heroku-buildpack-rust
* https://github.com/heroku/heroku-buildpack-scala with https://github.com/jbayer/hello-scala
* https://github.com/tonycoco/heroku-buildpack-ember-cli

### Buildpacks plus manual steps

* [[Joomla CMS on Cloud Foundry v2]]

### Old posts prior to buildpack support

* [Play! support](https://github.com/cloudfoundry-community/cf-docs-contrib/wiki/Play)
* [[Downloading apps]]

### Known non-working Heroku buildpacks:
* https://github.com/heroku/heroku-buildpack-python