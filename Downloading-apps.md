_This is before Cloud Foundry v2 was supported_

**Q: Is it possible to download my application from Cloud Foundry once it has been deployed?**

A: there's a [discussion on the vcap-dev mailing list about this](https://groups.google.com/a/cloudfoundry.org/d/topic/vcap-dev/Tl2KX-gXdAo/discussion). In short:

* use the Cloud Controller API
* use this [simple script](https://gist.github.com/danhigham/4705713) that will download your deployed files to a zip

In both cases, you will get back the binary / built / staged files, not the source.