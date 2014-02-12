Get Joomla (3.1 worked for me), download and extracted it locally, and all of the rest of the commands provided below assume you are executing them from the extracted joomla directory.

`cf push --buildpack https://github.com/iphoting/heroku-buildpack-php-tyler.git` from the extracted Joomla directory and follow the prompts, and keep the generated manifest.yml file. The chosen PHP buildpack has to have zlib activated. [Daniel Mikusa's buildpack](https://github.com/dmikusa-pivotal/cf-php-apache-buildpack) has worked for some users (requires adding one line, add "extension=zlib.so" to "php.ini" to enable the zlib extension). Note that the Heroku PHP buildpack is missing something with Zlib that the iphoting php buildpack has.

If you are running on run.pivotal.io when asked to create a service, create a ClearDB MySQL service, otherwise get connection info for a MySQL DB that you will provide that is accessible from Cloud Foundry.

When the joomla starts up (you might have to push a second time if you get an error staging the application initially, I did encounter an error on my first attempt due to the large number of files in the app), then just follow the prompts. when asked to enter database information, you can get the details of the database you bound to the app already by doing:
`cf app -t APPNAME` then getting the database binding for your app by finding the URL in the output so you can enter a command like:
`cf curl get /v2/apps/APPGUIDHERE/service_bindings`

Note: the above instructions assume the `cf` cli v5, when moving to the `cf` cli v6, then setting the environment variable `CF_TRACE=true` is the same as passing the `-t` option in v5 to show all of the raw request / response information.

This output will have database connection information that you need to complete the Joomla DB config and generates a `configuration.php` file in the main app directory. you will then be asked to delete the `installation` directory. that‘s fine, but remember when doing that on a DEA the file system is ephemeral, so we need to address the file changes that we've made during the setup.

run `cf files` to get the configuration changes that currently only exist on the DEA, so you can update them locally:
`cf files joomla31 app/configuration.php`
where joomla31 is the name of the joomla app you pushed.

take the output of this file and create a `configuration.php` file locally in the extracted joomla app directory. this should have the database information and other config values entered during joomla setup.
here is the beginning of what this file will likely look like:

```
<?php
class JConfig {
    public $offline = '0';
    public $offline_message = 'This site is down for maintenance.<br /> Please check back again soon.';
    public $display_offline_message = '1';
    public $offline_image = '';
    public $sitename = 'joomla31-test';
```

delete the installation directory locally since you don't need it anymore:
`rm -rf installation`

delete the existing joomla application (keep the mysql service you created), and push the one from your local install again.
`cf delete -f`
`cf push`

once the app starts, the url should have a running joomla instance.