[From this mailing list discussion](https://groups.google.com/a/cloudfoundry.org/forum/?fromgroups=#!search/Why$20are$20bosh$20.pre$20gems$20in$20secret$20s3$20account$20rather$20rubygems.org/bosh-dev/cNgcxzmWQj4/Rs2kT2RpdBMJ)

> Regarding the pre-release gems, you can add our CI gem server:

> $ gem sources -a https://s3.amazonaws.com/bosh-jenkins-gems/

> You can verify this works by running the following and looking for 1.5.0.pre.XXX gems:

> $ gem search bosh_cli -r --pre

> *** REMOTE GEMS ***

> bosh_cli (1.5.0.pre.471, 1.5.0.pre.446, 1.5.0.pre.444, 1.5.0.pre.443, 1.5.0.pre.442, 1.5.0.pre.439, 1.5.0.pre.438, 1.5.0.pre.437, 1.5.0.pre.436, 1.5.0.pre.435, 1.5.0.pre.426, 1.5.0.pre.425, 1.5.0.pre.424, 1.5.0.pre.423, 1.0.rc1)


> In our workflow, we're using bundler to get gems and have the following at the top of the Gemfile:

> source 'https://s3.amazonaws.com/bosh-jenkins-gems/'