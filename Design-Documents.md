### Application Runtime / CAPI

- [Cloud Controller API Semantic Versioning](https://docs.google.com/document/d/1wWqqgSJsLc4FFvRhSUo6m7hriJm0J6U_kiMbAJFvMb8/edit?usp=sharing)- Replaced by CAPI V3
- [IBM Design Proposal for High Availability Policies in v2](https://docs.google.com/document/d/1KIiC8HGb7dWvenMM1b6WTZ_Vjj_ab1mx6MoeFLtW7DE/edit?usp=sharing) - Not started
- [Users and Roles Improvements ](https://docs.google.com/document/d/1C8maLOAXYIbCrxY4zoPjgifoE1CPZsyN4ey8W-VERwA/edit?usp=sharing) - seems to have been removed?
- CC API V3 - Started [details](https://www.pivotaltracker.com/epic/show/1334418) 
   - [App Process Types](https://docs.google.com/a/pivotal.io/document/d/1-dF6xK4Qb6f6jYLGZOHqcZI4N3whhV9oQFg83katQH0/edit#heading=h.p38h03aa9gy0) and its [progressive API changes rollouts](https://drive.google.com/file/d/0B8_a6MZ3KbMlcG5aMkVLSEZDdkE/view?usp=sharing) 
   - [API style guide](https://github.com/cloudfoundry/cc-api-v3-style-guide)
   - [V3 API Proposals index](https://docs.google.com/document/d/1g48YPBfwXT8kNrJYroBNkhlCtROe53INEEzvhQaAUOI/edit) 
      - [V3 Asynchronous Operations Proposal](https://docs.google.com/document/d/1CWmumhtyY0EAatDmg0zNkSSfpMDAHKfAIpoQI6whaC4/edit#heading=h.9gyizaiw43on)
      - [V3 Audit Events Proposal](https://docs.google.com/document/d/1MbTBD-dgu4zb2wlr4c3UETbaCtwSBUnOvgqzWYX967E/edit#heading=h.mh4vgzhx39zy)
      - [V3 Domains Proposal](https://docs.google.com/document/d/1HbJU3zYwiMVveIh_I4rJFDf-1zd9DxUiwRm9FsaWe_s/edit)
      - [V3 environment variable group proposal](https://docs.google.com/document/d/16xqyAhlNRQ6qbekpe1divRR2RPaUejK21NGXOCzO3zo/edit)
      - [V3 quotas proposal](https://docs.google.com/document/d/1NeEmXiYyKAZfHzAoJdtfIyB4utKf8rZmJ9ou1nWspwQ/edit)
      - [V3 routes proposal](https://docs.google.com/document/d/1EGJu6BvU-1GewpGqcpBUV7wiPqGY1Myi-cZafaflqCw/edit)
         - [V3 Routes Update Sub-Proposal](https://docs.google.com/document/d/1Sh1cTHs2lN2KccjIWzSyG4wrtquKI2sMXeyZ4MWIqFI/edit#heading=h.au9bn42gfxx4)
         - [CLI Routes Review](https://docs.google.com/document/d/1Hr1zASf7PVzxsoPvJp1bvkJlG2ClEDm8SyhwAIkYqaM/edit#heading=h.fiewmrthtan7)
      - [V3 ASG Proposal](https://docs.google.com/document/d/1Awzf3Wo83DH0VcqRvbOloI1O8tipiw7QkpDnYzQlvrM/edit)
      - [V3 Users + Roles Proposal](https://docs.google.com/document/d/1EA65UN3Xsi0EuX-3YfbFNqtJGseFr6FGBt2SR9c4Aqk/edit)
   - [GUID Hiding on V3 API](https://docs.google.com/document/d/1dwmuZ0zQsd2N1LzBHS14NN1XFcNEg9RFlrA1UDkbdlA/edit?usp=drivesdk)
   - [To-many relationships](https://docs.google.com/document/d/1vNPdobA21D_eLt73z5erDDDbd3ScSC3eCMX62Xi_lfo/edit) from [slack thread](https://cloudfoundry.slack.com/archives/CJ8UUQWCU/p1593534419059500)
   - [Error codes](https://docs.google.com/document/d/1Hnl0WDbMGIvr_4eekr8nGJZaB-JTC3CKgJbaDcLLZMk/edit) from [slack thread](https://cloudfoundry.slack.com/archives/CJ8UUQWCU/p1593534419059500)
   - [Manifest diffing (to support diff output on push)](https://docs.google.com/document/d/1ZvUN6wzyZ7Ik9ebbJy3w4ZR-gK0kkONRp_7wtobf2mg/edit) from [slack thread](https://cloudfoundry.slack.com/archives/CJ8UUQWCU/p1593534419059500) 
   - [V2 API Deprecation Plan](https://docs.google.com/document/d/1KFZogeeexOqFf13oKHloe2QAorLh9OqwQHp8JvBl9lY/edit) - [cf-dev@ thread](https://lists.cloudfoundry.org/g/cf-dev/topic/29809681#8528)
- [Event Notification](https://docs.google.com/document/d/1GrIAf8EjW_mz3HUg5Nn4R43d28IkeqH2iYQZHQLfDDQ/edit#) - Not started
- Deployment and operations:
   - [Decomposing cf-release and Extracting Deployment Strategies](https://docs.google.com/document/d/1Viga_TzUB2nLxN_ILqksmUiILM1hGhq7MBXxgLaUOkY/edit#heading=h.qam414rpl0xe) - Completed
   - [Support for split deployments in cf-deployment](https://docs.google.com/document/d/1l4v7ocYph_Al20j6TVF6ylRrUKyFH9hSwxxSbIcZ0wM/edit#heading=h.4o5dyhtmsd2i) - (cf-dev [thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Proposal-for-split-deployments-in-cf-deployment-td7524.html))
   - [CF-Deployment 5.0 Scope](https://docs.google.com/document/d/1C8DYPaohFHN8pg1QHQQtgqaZqoGXATSf3ErDaML4FPQ/edit?usp=sharing)
   - [CF-Deployment 6.0 Scope](https://docs.google.com/document/d/1LMr2Ik5T_3lY99I6CBE5_1-hRRixBlDPPqKxh-rARR0/edit#)
- [Organization Blacklisting for Public Service Plans in CloudFoundry](https://docs.google.com/document/d/1AJ5R38Agacrhse4pI9dA0-ix5XFyLu5Mz5oDp1FQBiU/edit) - Implemented ([doc](http://docs.cloudfoundry.org/services/access-control.html))
- Placement and isolation 
    - [App Placement and High Availability Placement Pools](https://docs.google.com/a/pivotal.io/document/d/1GNjQwGBh0BvfAYpX0LTUYn6h4oLz7v4P9pNy0xHZtMw/edit#) - Old, the latest on this proposal is now in Elastic Clusters listed below
   - Elastic Clusters
      - Original [CF elastic clusters](https://docs.google.com/document/d/1BZL4GwluaRtUVfeW-j8_ezBJQmwnhGqcMNvQIy9ltZE/edit#) proposal. [Story](https://www.pivotaltracker.com/epic/show/2225040)
      - [Service Discovery within Elastic Clusters](https://docs.google.com/document/d/1aMpIXsPpB6O_oJsoazOl7kGajc3sRnlrflQFCtysfx8/edit)
   - [Workload isolation](https://docs.google.com/document/d/1LXpgzq3DEw1-2sutws1S43f5gz0b13ZS9x5ni5qqVZ0/edit#)
   - [Isolation segments](https://docs.google.com/document/d/1JPjKxo0JT5rqKZV1XtpydL6ehlyKIk7ipNWMCz2xyKE/edit) - Completed
      - [Routing for Isolation Segments](https://docs.google.com/document/d/1FFW8YwKeBK1DuSXFHH_wxGpSZpOpkPN5yOUB-03whsI/edit#heading=h.pho1q7ub9qvs) - Implemented
      - [V3 CC API adaptions for Isolation segments](https://docs.google.com/document/d/1QhAXY8bpwVv0e2vlbslcStFjbS1JK1G-xv8QHW8dBn8/edit)
      - [Loggregator Isolation](https://docs.google.com/document/d/1w_j6pf9v-lobXEfUmOYWKTyCtRLmKsOayVRfS2kZQPs/edit#heading=h.h4kd8w9hjl6t) - [cf-dev@](http://cf-dev.70369.x6.nabble.com/cf-dev-Feature-Narrative-Isolated-Loggregator-Components-td8484.html) thread
- [CF Java client 2.0 redesign](https://docs.google.com/document/d/1Ui-67dBPYoADltErL80xXYEr_INPqdNJG9Va4gPBM-I/edit#heading=h.7gypq7vjwrk2) - Implemented
- [Application Security Groups](https://docs.google.com/document/d/1519mrEKPuJmDKR3G-adV6eQFXkxY4cTObtzQrCCE2vM) - Implemented ([docs](http://docs.cloudfoundry.org/adminguide/app-sec-groups.html))
- [App Containers - Warden Docker Comparsion](https://docs.google.com/a/pivotal.io/document/d/14GadHWivndeC-iyP-dChUPXbfptPCg5Sl7inD97jimc/edit#heading=h.ua3g628t91zg) - Implemented
- [Performance Acceptance Testing Suite](https://docs.google.com/document/d/1LiFyOtt8tNSfJQwlgBpMD_vqYVDNTy4Oj3LqZidgL18/edit?usp=sharing)
- [Notifications Component](https://github.com/cloudfoundry-incubator/notifications/blob/master/API.md)  - Implemented & Deprecated
- [Diego - DEA Redesign](https://drive.google.com/file/d/0BzowTjPNRrlzeHoyeTFoUWlla2M/edit)  - Implemented
   - [Docker images in Diego](https://docs.google.com/a/pivotal.io/document/d/12akzXK4yYU1Jf3YKIf3heDT5taN8qEHMGICJ8SAQxQw/edit#heading=h.gjdgxs)  - Implemented
   - [Private Docker repositories](https://docs.google.com/document/d/1r5hdlJoShwJzPBDLxxUfxx7tzPBw94-yfenBckaZwBg/edit#heading=h.41bj9vea6pxk) - [cf-dev@ thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Proposal-Private-Docker-repository-support-tp6213.html)
      - [Private Docker repositories - solutions exploration](https://docs.google.com/document/d/1r5hdlJoShwJzPBDLxxUfxx7tzPBw94-yfenBckaZwBg/edit#)
   - See [diego-design-notes](https://github.com/cloudfoundry-incubator/diego-design-notes) for additional diego specs
   - [CF+Diego Components using etcd and Consul](https://docs.google.com/document/d/1spdQ2KGAank7nvgflZWa03zNIMSMxiWG-5mEYleeZf8/edit)  - Implemented
   - [Garden union file system](https://docs.google.com/document/d/1Xid7rYY-RalvWDKr5AQjqEYgwtRn4aGizuarBKq1vS0/edit#) - ([Slack thread](https://cloudfoundry.slack.com/archives/garden/p1445240669003976))
   - [Droplets & rootfs as OCI images](https://docs.google.com/document/d/16_dnhUW3CmM4KV6HDJlGuBfTl-RL2oUee7n028Lhojs/edit#) - Starting
   - [Diego Cell API](https://docs.google.com/document/d/1NN49qJYdjgW0Yz_sAo-JCXs22AU9zsAorFtwI94KhYQ) - ([Slack thread](https://cloudfoundry.slack.com/archives/communal-garden/p1461265658000235))
   - [Garden Pods inception](https://docs.google.com/document/d/1KnGH6TdbU8_7__iFQZtacatr22DqBiQf4maKUsZzYgU/edit#)
   - [Diego 2.0 breaking changes](https://docs.google.com/document/d/19RPbphzK6osx6gA_L-V8Q-ggZD5JpUy3xhkK3KconpU/edit) (cf-dev [thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Proposal-for-breaking-changes-in-Diego-v2-0-tp8257.html))
   - [Use Containerd to run containers in Garden-RunC](https://docs.google.com/document/d/11hFXFPAz4yHtphYQArmhAqw5nD4KgMVmXRWIrE2D7Ko/edit#heading=h.kvslhkygykgw)
   - [Readability Improvements to Diego Component Logs](https://docs.google.com/document/d/1D3GK2IUGQz_3fCuuLPNWz7Yb8eiKKZ9k-78LwNHWtuU/edit#heading=h.qjqvzv8l0orm) - 
   - [CPU Sharing and Metrics in CF](https://docs.google.com/document/d/16TvBsZSInjy7zoboSQWRJo30lmxr07tvd40_GzpfD3I/edit#) - [cf-dev@ thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Feature-Narrative-Proposal-Let-s-fix-CPU-Sharing-and-Metrics-in-CF-td8766.html)
   - [Enabling secure communication between Cloud Controller and Diego](https://docs.google.com/document/d/1pdxC1DqROqk72BDw--6b5v2r0K7Jpp9l-FbO6tlkQDs/edit)
- [Env variable groups](https://docs.google.com/document/d/1Z7_1DKpC4kD5Nv0y-KYgmR3UHJyeEFeO8Vzm24KlUfQ/edit#heading=h.ojebwazn31v)  - Implemented
- [CF Notifications Service](https://docs.google.com/document/d/1or_hD33BRWxd4zywsFwUQt_KGcaH3R9a6p3CHaH8p5I/edit)  - Implemented
- Bits and blobstore
   - [Bits Service Proposal](https://docs.google.com/document/d/1kIjBuJJ0ZiJRPzMJW8dtce26jhAHbK7KotY9416YMEI/edit#) - Implemented
   - [Push App-Bits Directly to Bits-Service](https://docs.google.com/document/d/1Wun0SJJlhYZtHmmgYSqY6Inoj48XIMUPfcWUgHGOoeI/edit#heading=h.jt9xhnt7o7n6)
   - [Workflows of CC to Bits integration](https://docs.google.com/drawings/d/1ByN2QNSln-lYZUHeAZ0y-owD2JtpBvyCp_H8T_hbCLg/edit)
- Container networking - Implemented
   - Original [Container networking for applications](https://docs.google.com/document/d/1zQJqIEk4ldHH5iE5zat_oKIK8Ejogkgd_lySpg_oV_s/edit#heading=h.rv9r1vkzpih9) proposal
   - [Container networking vision](https://www.cloudfoundry.org/vision-future-container-networking-cloud-foundry/)
   - [Container Networking Policy - Technical Design](https://docs.google.com/document/d/1HDS89TJKD7ACG6cqQHph5BdNSKLt8jvo6sPGBZ5DmsM/edit?usp=sharing)
      - [container-networking-notes](https://github.com/cloudfoundry-incubator/container-networking-notes/) repo
      - [Evaluating alternative batteries-included SDNs](https://docs.google.com/document/d/1UCsikP57PYFctf0s4v4gD0bLbZfPfXlP7IIKmHqHH9E/edit)
      - [Traffic Identification proposal](https://docs.google.com/document/d/1HebYqg7O3eVA1jgN8Vjn8uhARDtrgTcJyTxNyR8x1Es/edit#) - ([slack thread](https://cloudfoundry.slack.com/archives/container-networking/p1481555418000343))
      - [App Identity outside CF](https://docs.google.com/document/d/1qc-fqFC4c16lOSdry49k9NfsdotCsnpVssOwSjLheSk/edit#)
      - [Converging on logging for ASGs and container networking](https://docs.google.com/document/d/1Gh_Z0NNg3VhrMnJpW_I6JpgNyFw-3vq0smnRZClP3i4/edit?usp=sharing)
      - [Silk design notes](https://docs.google.com/document/d/1jPHyJCgN8whknebc9Hz8McMo9KwxEpv2F4PX6lEDMog/edit#heading=h.we5ivtaryz3z) and [Silk FAQ](https://docs.google.com/document/d/1jsipqT8wYe0I8-qpqG43aXDqnxpeNPqS9JeVNEmi2k0/edit#heading=h.dtqdorrp9f88)
      - [Polyglot service discovery](https://docs.google.com/document/d/1Kix6QzXn8Q2Rbgdl97S4E6xsHUTSfKUQJKrBv7JzAVc/edit#)
- [Support of tasks](https://docs.google.com/document/d/1CCHDUa2UWRjXkxEdksX4M9BGQ8hBqiMys46wxeF5XE4/edit#heading=h.adroscawmfc1)
- Persistence:
   - [Proposal for Cloud Foundry Persistence](https://docs.google.com/document/d/1A1PVnwB7wdzrWq2ZTjNrDFULlmyTUSsOuWeih8kdUtw/edit?disco=AAAAAixHX1w)
   - [Persistent volumes on CF](https://docs.google.com/document/d/1FPTOI1Wqhceh_7SsSICuhhosbtCw6PDCEvLbsxrep0A/edit#heading=h.vinh3rytrb45) and [Volume Services manual](https://docs.google.com/document/d/1YtPMY9EjxlgJPa4SVVwIinfid_fshCF48xRhzyoZhrQ/edit#heading=h.s9fh85r5yfs0) 
      - [Volume Services v2.9](http://docs.cloudfoundry.org/services/volume-services.html)
      - [Volume Services v2.10](https://docs.google.com/document/d/1aiKQgKLLPFD8vkXXazhAgGzJKW6nRwwWkEJc_xc5tOg/edit#heading=h.a7rgvc5qnl7x)
         - [LDAP integration in nfs-volume-release](https://docs.google.com/document/d/1DLLbCNSRcE4jTcTLQrRWFCIWseXYSAjqlY2Csu0ws18/edit#)
- [Application autoscaling service](https://docs.google.com/document/d/1HHhj9ZK-trI_VVDR34bwOnWem83UAq5_Pjr9imRTazY/edit#heading=h.rvipb1o68uyt)
- Application life cycle
   - [Application Releases and Rollback](https://docs.google.com/document/d/1sIViZyeCri2URHAt57YW4n482cBav3b5dOgP6D_vr4A/edit#heading=h.1086xxj7y653) - HPE suggested. Not started. Replaced CAPI V3 ( [cf-dev thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Application-Releases-and-Rollback-Feature-Narrative-td4815.html#a4819))
   - [Zero downtime application updates](https://docs.google.com/document/d/116I_mOWjZcPeIbUvvsh-jAcwpoE_mGPD_SkCel5xXuU/edit#heading=h.ah2mu674txs8) ([cf-dev thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Proposal-Platform-support-zero-downtime-deployments-td6659.html))
- Security
   - [Proposed approach for installing trusted system certificates in containers](https://docs.google.com/document/d/1csNcaP8dqq6RALCfCOCuOg00uPPlaL8OcD45R9oPor4/edit#) - ([Slack thread](https://cloudfoundry.slack.com/archives/buildpacks/p1464208781001020))
   - [Instance Identity Credentials](https://docs.google.com/document/d/1OWrqaNEQkl8VXd8r3W6GgDEXxd3sXw5C-20dAu76HOk/edit#) - done
   - [Credhub product summary](https://docs.google.com/document/d/1iG28J2Lm8RY3BXCZqqNWO7v-G1ppcdK8cizlhbN_o4g/edit?usp=sharing)
   - [Securing Service Instance Credentials](https://docs.google.com/document/d/1Sp7gNqyOyJgsaMUIGde6BCvSiqwvSQQK9PNdZycIBnM/edit#) (in credhub) - [cf-dev@ thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Feature-Proposal-Securing-Service-Instance-Credentials-tp7902.html)
- [CF Permissions](https://docs.google.com/document/d/1PqPaZYvdsKzg-RuEerKypP4vPItk5iB0Q-rpFt8qugo/edit#) incubation team
- [CF Dev](https://docs.google.com/document/d/1QBTstRXN-1MmINZr1b1G5K6cM6bptQRvsafg_nyP8I8/edit#) local Bosh/CF/Service deployment - [cf-dev@](http://cf-dev.70369.x6.nabble.com/cf-dev-Proposal-for-Incubation-in-the-Extensions-PMC-CF-Dev-tp8392.html) thread.
   - [CF Dev Telemetry](https://docs.google.com/document/d/1nyKGaS9HDs7jcL2VMI9NRxFP1NPO4Xc1RDhzJT939o0/edit)
- [Egress Policies with Service Brokers](https://docs.google.com/document/d/1Irnjmu4gWrWjqF196xnl6IxZjH6Vif0NT9Mn6QuRjpg/edit?usp=sharing) - Cf-dev@ [thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Automating-Security-Groups-and-Brokered-Services-td8456.html)
- [Metadata for Cloud Controller API Resources](https://docs.google.com/a/pivotal.io/document/d/1Ebko_wNu4wWLnAdHg6wmydEMTx_IdwYnb4Ys0mxVmM4/edit?disco=AAAAB5L1r5A&ts=5b22a753&usp=comment_email_document) - Implemented [user manual](https://docs.cloudfoundry.org/adminguide/metadata.html)
   - [Metadata Workflows With CLI Options](https://docs.google.com/document/d/1fVO3nA0T5uApN5yWqSZaD3ddZQClCzogeivKxhriLJs/edit)
   - Metadata in application manifest [story](https://www.google.com/url?q=https://www.pivotaltracker.com/story/show/163924841&sa=D&ust=1556285461435000&usg=AFQjCNGMrPNv0dgD-Me4ar5mb5Z82Cw1iA)
- [Server side app manifest](https://docs.google.com/document/d/1JBWFP86t5mgu7_Cie97AIDlsFGyHIGsfJb3kmcNtHZE/edit?ts=5a58115a) - started [cf-dev@ thread](https://lists.cloudfoundry.org/g/cf-dev/message/7649?p=,,,20,0,0,0::Created,,proposal+to+move+app+manifest+processing+logic+to+a+server+side+API,20,2,0,8011437) [epic](https://www.pivotaltracker.com/epic/show/3867153)
   - [API proposal](https://docs.google.com/document/d/1fxp2lhT_SIxXXrjJJg2cN6ADHxZdkzyb5zHdQAwQtyI/edit#)
   - [Existing V2 behaviors](https://docs.google.com/document/d/1Qv-svQXy4VzGcfYsAEY3lPGMJMFl3ChKha9Uf_kmG6k/edit)
   - [V3 Server-Side Multi-App Manifests Proposal](https://docs.google.com/document/d/1z-0Ev-QCtuoT8nJCoNaVJmkMPNk4PYi_VGWzc8CwBIs/edit#) - Started [Epic](https://www.pivotaltracker.com/epic/show/4112079) [api doc](http://v3-apidocs.cloudfoundry.org/version/3.69.0/index.html#space-manifest)
- [Advanced Deployment Strategies Proposal](https://docs.google.com/document/d/1C0uT5BDUjzcVnFx_h-LqNle1zKMqDdS22usmmNV00IE/edit)


### Services
- [Cloud Foundry Service Broker v2 API](https://docs.google.com/a/pivotal.io/document/d/1qXnEI0pfTs_nUq4w4iMr3RHknLYgFDTYvOe76hugg28/edit) - Complete ([Documentation](http://docs.cloudfoundry.org/services/api.html))
- [Service Dashboard SSO](https://docs.google.com/a/pivotal.io/document/d/1ojU5lFgVcLf9BCKIO481xdweFAb-Y3Vj1CM6KhmqSis/edit) - Complete ([Documentation](http://docs.cloudfoundry.org/services/dashboard-sso.html))
- [Service Usage Events](https://docs.google.com/a/pivotal.io/document/d/1OTH9CGxaSmfDf3F1rkZmSIN3ylGxD6YltCebz14hLoQ/edit) - Complete ([Documentation](http://apidocs.cloudfoundry.org/))
- [Update service instance (e.g. upgrade plan)](https://docs.google.com/a/pivotal.io/document/d/1SITSBB4WKlpBoV3akTwLOk7olFF_ZhRdv8RtPunMM2I/edit) - Complete ([Documentation](http://docs.cloudfoundry.org/services/api.html))
- [Asynchronous Service Instance Provisioning](https://docs.google.com/document/d/12ghe1B3YPhHLGcAOgJe_1PcpDUbhaaz1RentoWepwsA/edit?usp=sharing) - Complete ([Documentation](http://docs.cloudfoundry.org/services/asynchronous-operations.html))
- [Arbitrary Provision Parameters](https://docs.google.com/document/d/1QYHH3T4Dy1tjLj-FrkrVhgfgCzQCyIlTCIPBe9RMFAs/edit?usp=sharing) - Complete ([Documentation](http://docs.cloudfoundry.org/services/api-v2.5.html))
- [Provision credentials without bind (Service Keys)](https://docs.google.com/document/d/1rHH-QeMKHEksLoFKYh3XfzSY3EBgQCf-tFoj0SF0a7Q/edit?usp=sharing) - Complete ([Documentation](http://docs.cloudfoundry.org/services/api.html))
- [User-managed (Private) Service Brokers](https://docs.google.com/document/d/1azArNcDtOjiq5wHx0BCS3OABfJf1PufPmc0OqfkFq7c/edit?usp=sharing) - In progress [details](https://www.pivotaltracker.com/epic/show/1958398)
- [Service Broker User delegation during provisionning](https://docs.google.com/document/d/1DoAbJa_YiGIJbOZ_zPzakh7sc4TB9Tmadq41cfSX0dw/edit?usp=sharing) ( [cf-dev thread](http://cf-dev.70369.x6.nabble.com/cf-dev-service-broker-user-delegation-beyond-service-dashboard-tt2658.html))- Not started
- [Reducing state in service brokers](https://docs.google.com/document/d/1QzrG3d9-RgB7v5W44jnwgDuQWgqqPosASyCunLwfYF0/edit)
- Kubo: [Kubernetes on bosh](https://docs.google.com/document/d/1ZOFD5nBQC_vh9CmKHOGT7ugtNaJQ1t03jkLVsyDOH6k/edit#). [Slides](https://docs.google.com/presentation/d/1z-qGCcHLlPpz5LtS0TOcvBZIK4hUQ4GhB-jjQyHEF3c/edit#slide=id.g1d413a0051_0_13), cf-dev [thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Incubation-Proposal-Kubo-Kubernetes-on-BOSH-td6856.html) - Implemented
- Sharing services instances across orgs and spaces:
   - [Proposal email thread](http://cf-dev.70369.x6.nabble.com/Re-cf-dev-Re-Proposal-Sharing-service-instances-across-orgs-and-spaces-td7101.html)
   - [UX and CAPI changes](https://docs.google.com/document/d/1lPdHCOJ7lZIJkSN6bTaG5xpv5_AFP_eupZsXGc99ufo/edit#)
   - [CAPI Service Instance Sharing Design](https://docs.google.com/document/d/1V5m7L6TPMdR1phRWqzjzCoQIlw44FWZHjKxBsDjUaQQ/edit#heading=h.jrol36ywo0sr)
      - [Explore: Shared Service Instance Resource](https://docs.google.com/document/d/1mzWw3JOOqYZoo4OJbpZ0Dr0g_3OzvcHC5WiuL27VihQ/edit#heading=h.l69z41xu7ian)
      - [Explore: Using a /v3/service_instance_shares Endpoint](https://docs.google.com/document/d/1mzWw3JOOqYZoo4OJbpZ0Dr0g_3OzvcHC5WiuL27VihQ/edit#)
- [Orphan service mitigation](https://docs.google.com/document/d/11iXxAciCIQpCvrnzmGoEqQIbIVxpn6VDYlm_SVuq9TU/edit) - [Story](https://www.pivotaltracker.com/story/show/154966738)
- [Multi-Service Registration](https://docs.google.com/document/d/1_OBnFCsL3ru43PEXocsCc3EuGaM0YLHjr0iAoXnakt4/edit#) 
- [Async service bindings](https://docs.google.com/document/d/1qbQBZVRAmOotabW-oFuvuLqi0yo_w690lrWGpV_2LWU/edit#) - [Story](https://www.pivotaltracker.com/story/show/155360889)
   - [CLI Design: Supporting Asynchronous Bindings](https://docs.google.com/document/d/1nFnfIs-PT5HQHuyx8_rre_KgxS8AXcMfpP0daHSvOIc/edit?ts=5b102d19#)
   - [CC API Design: Asynchronous Service Bindings](https://docs.google.com/document/d/1qbQBZVRAmOotabW-oFuvuLqi0yo_w690lrWGpV_2LWU/edit#heading=h.b2k32ao90y6z) - [Story](https://www.pivotaltracker.com/story/show/155360889)
- Granular updates ([sapi epic](https://www.pivotaltracker.com/epic/show/4177932)
   - [Feature Narrative: Service Instance Upgrades](https://docs.google.com/document/d/11a0iAX7oQjKk2YdbBb-NvU9MnFchGO8ncDb7LGgwB_Q/edit)
   - [servicebroker/#628 pr](https://github.com/openservicebrokerapi/servicebroker/pull/628)
   - [**Explore** Minimal Granular Upgrades Experience](https://docs.google.com/document/d/1UyQrbPUWw-6tk0mUuaOIrok-yRHZPqLEayefH3U3wJU/edit#)
- Independent service manager
   - [Phage Exploration](https://docs.google.com/document/d/14s4v4A6hxhE7HNHptD-V_JVAHnZoQiXYgmsg-3MYKlk/edit#heading=h.rhd8ec6ztpw)
   - [Decision making time: Amoeba vs Phage](https://docs.google.com/document/d/1DvkaxfYAbRuuFhBKJW06wfwe28q49SxP4rk-hgaibP0/edit)
- [Services CAPI V3 VAT progress spreadsheet](https://docs.google.com/spreadsheets/d/1s1MlwosXoyCrD_1E2oUMgqsnmnDBLJjV8hUBP3JAMIs/edit#gid=1281850809)
- [Improving `cf service` UX](https://docs.google.com/document/d/16MNsq2PpDRjAB_oEDixQHZdbS7mDVg-1Lx_9ugYxFpg/)
- [Enhanced experience for Service Bindings in the CF CLI](https://docs.google.com/document/d/1fHmEqer3SphWdSDFlgunQJeyO5pHCB1mW60uZHXii_0/edit)



### Logging (see also [loggregator project board](https://github.com/cloudfoundry/loggregator-release/projects/1))
- [Application Logging with Loggregator](https://docs.google.com/a/pivotal.io/document/d/1MrIAia4QRDSQH0lPwxRB9_ChNVIhB-ZrSnSE3AivQVw/edit)  - Implemented
- [Go Runtime instrumentation](https://docs.google.com/document/d/1fqw4GeQ1LEZXpYSbG9m9ganXxt9xYwfzSULOfgjZ2R8/edit)  - Implemented
- [Metrics Architectural Direction](https://docs.google.com/document/d/1t04YnszHbCR0a9uxtyWHm3WWKLJwuDmQDjiRFK4-D-c/edit?usp=sharing) (gone)
 - [Emitter Library for HTTP Proposal](https://docs.google.com/document/d/1rWE6UA9fIemBI-20NAAA9NPSKDy9glNO02pHVq_3lJo/edit)
 - [Emitter Library for Events](https://docs.google.com/document/d/1NgFdz1LAZ5S7luxZda5CikoyF4nVAvRb_nQ3NKphEo0/edit)
 - [cf-component resources and utilization](https://docs.google.com/document/d/1lmF2E97T5A0q21Lqdj8cRl2bfnH8Fp4tIKYtGU1wLjw/edit)
 - [initialization process for the emitter libraries](https://docs.google.com/document/d/1CBA7HhG3Rf7J2iYHyLQ5-cVR_s9iLVEGDr9C29QkJN0/edit)
- [Reliable logs](https://docs.google.com/document/d/1AhNDiuZef0rlNB9aCbBO-0DbBz_bC6iixHaWdjtBIHY/edit) - ([cf-dev thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Reliable-Logging-Feature-Narrative-for-Community-comment-tt3142.html))
- [Security logging](https://docs.google.com/document/d/1Prll_cEfWZwENJ53_AeGfVm2Ct_acPcraMsCHs1LWeQ/edit?usp=sharing) - Done - [Epic](https://www.pivotaltracker.com/epic/show/2417461)
- [Tagged metrics](https://docs.google.com/document/d/1tXLmq2yzMRnehKIrHI_LoLqw9TgRxWOL82yZooMJ65k/edit#)
- [Loggregator Health Check Nozzle](https://docs.google.com/document/d/1rqlSDssaNk7B9TUmHhjUsn1-FeUNX8odslc-T_3ixck/edit)
- [Scalable syslog](https://docs.google.com/document/d/1B31BWuPVGYIbQaEVfFhmTmp8_5t8RwGGHY_4q4unojI/edit#heading=h.qd5b0aiq5bbv) - Implemented - (cf-dev [thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Loggregator-Architecture-Change-Independently-Scalable-Syslog-td6409.html))
- [Application metrics forwarding](https://docs.google.com/document/d/1hjMO3plNBDwtqCgVIYsayhCcl0k-H0Hzvaaam4SSkto/edit#) - (cf-dev [thread](https://lists.cloudfoundry.org/archives/list/cf-dev@lists.cloudfoundry.org/thread/TZTZZF4PRZF36NUUBHPQMQUHEURANRQS/) )
- Firehose refinements:
   - [Developer Segmented Firehose - Dedicated Service Instance Metrics and Logs for Developers](https://docs.google.com/document/d/1z5aVaUn0J3sG3q5tGB1viDxAF70HZ1BYnF9vUe-c0j4/edit#) (cf-dev [thread](https://lists.cloudfoundry.org/archives/list/cf-dev@lists.cloudfoundry.org/thread/TZTZZF4PRZF36NUUBHPQMQUHEURANRQS/) ) - Variation [Nozzle as a service ](https://docs.google.com/document/d/12VqZrx_ltZHVMv0AFB3jloYBFbNtVhLDhVDHXtaWxXA/edit#)
   - [Specified Selector Subscription Model and Reference Model](https://docs.google.com/document/d/1vr4vtmlCS0HxyO2AtCcpnv8fFCteIjDf6UJbtMU-_oA/edit) in V2 API ( [cf-dev@ thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Loggregator-V2-API-is-GA-for-Ingress-td8064.html))
- [noisy neighbor measurements improvements](https://docs.google.com/document/d/19CI185yhEAD4wcdHoYTLJQZFkBhWZ4c17yBMxJ4yT-U/edit) ([cf-dev thread](http://cf-dev.70369.x6.nabble.com/cf-dev-New-Loggregator-Feature-Proposals-td8118.html))
- [improved persistence architecture feature proposal](https://docs.google.com/document/d/1yhfl0EB_MkHkh4JdRZXGeQMx_BDMCuB-SpPuSrD3VOU/edit) (recent log par app caching,  [cf-dev thread](http://cf-dev.70369.x6.nabble.com/cf-dev-New-Loggregator-Feature-Proposals-td8118.html)))
- [Proposal for PMC Incubation of Unified Logging](https://docs.google.com/document/d/1ISmtxrLW8svIRwzw0je4OH1cOEY3va3E-z45_pfgKBM/edit#)
- [Loggregator Isolation](https://docs.google.com/document/d/1w_j6pf9v-lobXEfUmOYWKTyCtRLmKsOayVRfS2kZQPs/edit#heading=h.h4kd8w9hjl6t) - [cf-dev@](https://lists.cloudfoundry.org/g/cf-dev/topic/14533853#7875) thread
- [Syslog Drains for all Apps in a Space](https://docs.google.com/document/d/1Wi8WnS4avVhNLxn2TV9CwCsWH4kjlAPoXWDVzWDIQwE/edit) - [cf-dev@](https://lists.cloudfoundry.org/g/cf-dev/topic/15605285#7887) 
- [Loggregator Service Drains](https://docs.google.com/document/d/1TWNucsNDbQD9Oxmc4ibOsKPdgmcw-AAPM-qAfnABdNU/edit#)


### Buildpack life cycle - In progress [Epic](https://www.pivotaltracker.com/n/projects/993188/epics/2362529)

- [Cloud Foundry Buildpacks](https://docs.google.com/a/pivotal.io/document/d/19rrGUVQtAyEw5yXiqWftRlWgoNnuqWSzG5AM-jvnQ0U/view) - Implemented
- [ALM and CI Integration](https://docs.google.com/a/pivotal.io/document/d/1_C3OWS6giWx4JL_IL9YLA6jcppyQLVD-YjR0GeA8Z0s/edit#heading=h.ngubbq50ycrf) - Not started
- [Mapping Buildpack dependencies](https://docs.google.com/document/d/1y0KoHCZ5r1kCShjipnqOjcpooxPmdbaq1p9cFxi6wGA/edit#heading=h.tmszv8j6cnfd) - Implemented
- [Buildpacks: binary audit trail epic](https://docs.google.com/document/d/1vKHD0ulIq3Vw3J6-wI7AZ3peu2ZnPdXLYh0F1Rl-w8s/edit#) - Implemented
- [Staging & Runtime Hooks](https://docs.google.com/document/d/1PnTtTLwXOTG7f70ilWGlbTbi1LAXZu9zYnrUVvjr31I/edit) - Proposed (HP)
- [Binary service broker](https://docs.google.com/document/d/145aOpNoq7BpuB3VOzUIDh-HBx0l3v4NHLYfW8xt2zK0/edit)
- [Admin buildpack location](https://docs.google.com/document/d/1APcx1EbdRDtGiUfXEbiM2-7Sq-wxMGS85a5ICt65HTc/edit#) - (HPE suggestion in [cf-dev thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Admin-Buildpack-Location-Feature-Narrative-tt4843.html) )
- Multiple buildpacks:
   - ~~[Multiple CF Buildpack Support](https://docs.google.com/document/d/1YEzw_g1MRBzEOhSGNPVLHpyf2BGHqFITy38fsDnDBfI/edit#heading=h.kmy9rovl1amn)~~ - discarded
   - [First-class support for multi-buildpacks & staging policies](https://docs.google.com/document/d/1J9Iw309UwzGC4zoxSp1rcS47XxlfrrMkYxBpiDeKfYc/edit#heading=h.999udqt6tqjo) - Implemented 
   - [Multiple CF Buildpack Support v2](https://docs.google.com/document/d/1QPdlJuPOwPkoeFIbaMZ8qPlEEeQNIlpJlDya-VL8VVU/edit#)
- [Buildpack-related meta-data](https://docs.google.com/document/d/1k7WFhnig2qVg5chLztFerGhUU5KCkOfQRczcxcVkhbg/edit) - Orange proposed - Addressed by CNB
- [Private stacks](https://docs.google.com/document/d/1_540iCJlMWQw7q4-JZHKYY_Pk3fmhcJk-vurAM4DcZQ/edit#heading=h.3mvajqhddg1n) - (Proposed by NTT, [cf-dev@](http://cf-dev.70369.x6.nabble.com/cf-dev-Proposal-of-Private-Stacks-Stacks-for-limited-users-Re-Private-Stacks-Stacks-for-limited-user-tt6039.html))

### Routing
- [CF Routing API](https://docs.google.com/a/pivotal.io/document/d/1iSrqmjRDEM0y_nIgk-iXNR9P-ODV7E-StN4UMj8y0lQ/edit)
   - [Unified Routing API Proposal](https://docs.google.com/document/d/1v941oy3Y7RRI80gmLfhPZlaahElK_Q0C3pCQewK8Z3g/edit#heading=h.bg7s74z2grl4)
   - [Routing API Performance Testing](https://docs.google.com/document/d/135SVk-3juFw2cSHjSM_E1mtuGX12o9ybxG3zxz9hC9k/edit)
- [Context Path Routing](https://docs.google.com/document/d/1H_adSiY7wGR85av9YfxxPRylSO8Q8U0ANJJTg6wpYRQ/edit?usp=sharing) - Implemented ([docs](http://docs.cloudfoundry.org/devguide/deploy-apps/routes-domains.html#create-route-with-path))
- [Route Services](https://docs.google.com/document/d/1bGOQxiKkmaw6uaRWGd-sXpxL0Y28d3QihcluI15FiIA/edit?usp=sharing) - Implemented ([docs](http://docs.cloudfoundry.org/devguide/services/route-binding.html))
   - [inception notes](https://docs.google.com/document/d/1XYHuOLISd6zIjTJClJpJYz2m_76RFECYUbyuPk7JoqY/edit)
   - [UX and CCAPI changes for Route Services and TCP Routing](https://docs.google.com/document/d/1SfwaQ1hnngfopXC_Q24cT6lbo0yFwvbAbPcCPEHeNPY/edit?usp=sharing)
   - Detailed design/implem
      - [X-Forwarded-* Headers](https://docs.google.com/document/d/1KPWll7b9QEsW9-yFvsZtzpzLgiLGE9bHF4stTSddGvw/edit)
      - [Route Services as Forwarding Proxy](https://docs.google.com/document/d/1YYusMwGlAz91Mcd6gjZYiV_igkeAHRL-XedJPr10BZ8/edit)
- [TCP Routing](https://docs.google.com/document/d/1PZE_ieAZLew6nUKIB1eaNtDWRrZt57ffqwXch0K6lVw/edit?usp=sharing) - 
- [Enhanced load-balancing](https://docs.google.com/document/d/1EKzq7Bh0_7e8iwT8ikjlLMvq7prEyuBFysWCLSolBnY/edit?usp=sharing)
- [Route integrity](https://docs.google.com/document/d/1zkPVGNnBX18rWdOpinIEtRxte3kwpVhIyS9_WM3ITqM/edit#heading=h.njcysl3usun) (Increasing Availability of Applications and the Platform Management plane during Failures with Route Registration)
- [Mutual TLS between external clients and apps in CF](https://docs.google.com/document/d/1S9NEuKyxzwI0Rn_-uLxnRQ6KFKwUm59Ot1ZYcK30XUo/edit#heading=h.ajo4szn489w5) - [Complete](https://www.pivotaltracker.com/n/projects/1358110/stories/149335203)
- Istio integration
   - [Technical Design for New Routing Control Plane](https://docs.google.com/document/d/1VldkvgWPUh13o5RCNjSvzoPFhbY9BtLqBDdk2k0z9fw/edit) leveraging Istio. - Implemented
   - [Cloud Foundry Integration with Istio Pilot and Envoy](https://docs.google.com/document/d/1LgLY0g39fzpg1_4zTckbH1mOuuSKGvYwp2tkakoe9ys/edit#) - Started
      - [Istio/CF model mapping](https://docs.google.com/presentation/d/1xgD3Ne-6xO-R7PK2nqVsZS_UcbKxsxHJEnjuPjCWdCo/edit#slide=id.g34922f7e31_0_2)
   - [Istio Router on the Container (Overlay) Network](https://docs.google.com/document/d/1oGhjjIQP50BcYZThsBv7s0bFCJZ1UPEoKu1YFDOPpqM/edit) - Implemented
   - [Istio in CF-K8s](https://docs.google.com/document/d/1D12MZbZwVPSKmq97VNSNaoJbgUchM1xSC2VRIhXu7qU/edit)
- [Weighted Routing user experience in CF](https://docs.google.com/document/d/1XDkGEe0i2t0UHBcOjJMUJhQ_ksYh-Jes3uOJiOFEqg0/edit) - [cf-dev@thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Proposal-for-weighted-routing-user-experience-in-Cloud-Foundry-td8772.html)
- [Improving Security for HTTP Ingress to CFAR Application Containers](https://docs.google.com/document/d/1DjapCLbdgGBmpuWt2P2PV-qm_vUwI_9IZHae9TbN_Pw/edit#heading=h.zd5xwj73v7p4) - [cf-dev@ thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Proposal-Improving-Security-for-HTTP-Ingress-to-CFAR-Application-Containers-td8800.html)

### BOSH
- See https://github.com/cloudfoundry/bosh-notes#bosh-notes for recent bosh design proposals
- [[Service Discovery in BOSH releases]] (2012)
- [BOSH Bootloader for Operators](https://docs.google.com/document/d/1tEOXm8K2eVpy1qTi1i4YWGrO6AXhjPl3No-UyPeLZv8/edit#)
- [BOSH-aware DNS server](https://docs.google.com/document/d/1GsS1S7XFJoeLR1kYY46u4pcX08lRDvXUrjkssuyKI4s/edit#heading=h.7kxim7xqen3v)
- [OSS BOSH Vision and Strategy 11-2018](https://docs.google.com/document/d/1pa-d7aC707dK9vvZUYIu9iytYzM9oM8YK-0M4vTp1rA/edit#heading=h.6zfydrw5ld78)
- [Lifecycle Management for k8s](https://docs.google.com/document/d/1T1ZrwSV9aXWmF1tmUoMyo9M9EvWd07f-Uv5IO7nSmtY/edit#) - [cf-bosh@ thread](https://lists.cloudfoundry.org/g/cf-bosh/topic/cff_sig_lifecycle/32723764?p=,,,20,0,0,0::recentpostdate%2Fsticky,,,20,2,0,32723764)

### Command Line Interface (CF CLI)
- [`cf help` redesign](https://docs.google.com/spreadsheets/d/1YasoPyhuajxcecV0QuFAtvnscR0ZZ1_vterDVXY8qDM/edit?usp=sharing) (June-July 2016)
- [UX Routes in App Manifests](https://docs.google.com/document/d/17c1FwsuK_YCjQhH_7CebQkjrot4sfIsbAMQ0Cwcvv0M/edit) (June-July 2016)
- [Value Substitution in App Manifest Proposal](https://docs.google.com/document/d/1yax7Hjw_YJiKwh2aAwY3r-BtuDpJvoUaPvQ7B3sTju4/edit#)
- [removing --no-start from cf push in CLI v7](https://docs.google.com/document/d/1OPJSUYXMQMtzZmVdnvwI4NiXE0xp4tuLxO3fhhXtGwI/edit)
- [New Deployment Workflows With CLI Options](https://docs.google.com/document/d/1UYa-M4LwDn4hgge0S99vxHY3BsB9CCn2ENXqJ-5PbVA/edit)


### Tooling
- [Terraform provider for Cloud Foundry](http://cf-dev.70369.x6.nabble.com/cf-dev-Terraform-for-CloudFoundry-td7969.html) - [cf-dev@](http://cf-dev.70369.x6.nabble.com/cf-dev-Terraform-for-CloudFoundry-td7969.html) thread
- [MultiApps](https://docs.google.com/document/d/1TCx_2gv2_n-StcV4lzbbaD4rma9HfaRG7O9wb6-egk4/edit) from SAP - [cf-dev@](http://cf-dev.70369.x6.nabble.com/cf-dev-Proposal-for-Incubation-in-the-Extensions-PMC-MultiApps-td8510.html) thread

### Identity
- [Simplifying Cloud Foundry Login Server](https://docs.google.com/a/pivotal.io/document/d/199eTjAbu1FtyLJtBEemlvfZdaEmYxkXOcWJIDC1kADM/edit#heading=h.l9sffzabtjr1)
- [Access Control Services](https://docs.google.com/document/d/15WKI10Rt6ktRwDJO1mi4lMgn8bKpRohYRXBk2ZDNjDo/edit#heading=h.epubgavq6yya) suggested by Dario Amiri (GE) into [vcap-dev thread](https://groups.google.com/a/cloudfoundry.org/forum/#!topic/vcap-dev/sRT8pbvR9gU)
- [UAA & SAML Integration for handling SAML claims](https://docs.google.com/document/d/107sv7YqxdoDWi2vX5Z8WHm1JaqwHZOL_wa-esn2U5cE/edit). Complete. [Epic](https://www.pivotaltracker.com/epic/show/1973850)
- [CF leveraging LDAP groups/SAML claims to derive CF org/space role memberships](https://docs.google.com/a/pivotal.io/document/d/1UBtwEma5pkivNHD1QfTXOpPZAWCBE8Az9OVoT7oO0G4/edit?usp=sharing) a.k.a "CF Roles & LDAP/SAML"
- [Revocable tokens](https://docs.google.com/document/d/1tWg5aNGyvibofavHNim6NJvhfcsNt2e1StrVfURI_Ww/edit)
- [Machine Authentication using UAA](https://docs.google.com/document/d/1_wZMVk-Ir9WAjin606CGaWehAjj3MX1ytS00bXlK2gs/edit#)
- [Invitations API](https://docs.google.com/document/d/1271CEgnj-uD2sSm6tYr0cCJy-F6jDuV1vxplAWufYnc/edit?ts=570302b1)
- [UAA Js SDK aka OIDC Sessions / Single Sign Out](https://docs.google.com/document/d/1T4Mj8llvvhGFvbPeFMVFmHOXn34WlYnQrsawn-b2FmQ/edit#heading=h.jdhy8wvulvzz) - Done [OIDC session management](https://www.pivotaltracker.com/epic/show/3799391)
- [UAA integration with Kubernetes & Istio](https://docs.google.com/document/d/1rE1CeMS6JD--O3bUyjVIA5JKrz8yfj4upgtoeKrH4ZA/edit) - Started
- [Multifactor Authentication for UAA](https://docs.google.com/a/pivotal.io/document/d/1p-1KotOLaChHBk4i2-qudlStd-gee35gndSlsRS31FI/edit?usp=sharing) - Done [Epic](https://www.pivotaltracker.com/epic/show/3720865). google-authenticator support implemented


### CF Container Runtime
* [cf-bosh@](http://cf-bosh.70367.x6.nabble.com/cf-bosh-Cloud-Foundry-and-Kubernetes-Integration-Efforts-tp2401.html) thread
   * [Cloud Foundry/Kubernetes Integration Scenarios](https://docs.google.com/document/d/11L8YQGeBwxZJ5cHbtNnY4j3BpJSiCvTrj38O-XZ2-0I/edit?usp=sharing)
      * [Pluggable Orchestration with Kube backend (“Cube/Eirini”)](https://docs.google.com/document/d/1qs6UQQDWMkfOpY19XqS3CfvI00jCns876TjplJ6E95s/edit#heading=h.poicq8c1xfqn) - cf-dev@ [thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Proposal-Pluggable-scheduling-with-Kubernetes-implementation-for-Cloud-Foundry-Project-Eirini-tp8576.html)

         * [Cloud Foundry Orchestrator Provider Interface](https://docs.google.com/document/d/1WtgHdgz8UEt4Mfem5bPgGnXREUAG4v-WSLpc_GrMkBA/edit#heading=h.mk8p8l95zout)
      * [Open Service Broker Catalog](https://docs.google.com/document/d/1jmcvqsz8I724Zqp-cm4KJWloHNtwPjgIeMC_PgA08rg/edit), i.e. peripli / service manager
         * [WG Agenda](https://docs.google.com/document/d/1vDoVN86aELWbZWKbD8ADxGSG0IbvbJccl3IPx5XdUmE/edit#heading=h.fnkmu2coyhkx)
         * [instance sharing with service manager](https://docs.google.com/document/d/1Zhs29cseL580jLdyfQc3Gns5Rti6aj7XWFW0mWK657U/edit)
      * [Containerizing Cloud Foundry](https://docs.google.com/document/d/1_IvFf-cCR4_Hxg-L7Z_R51EKhZfBqlprrs5NgC2iO2w/edit?usp=sharing)
      * [K8s-Native Routing for CF - Part 1: Routing to Apps on Eirini](https://docs.google.com/document/d/1EYRBVuQedU1r0zexgi8oMSOEFgaMNzM8JWBje3XuweU/edit#)
* [TCP Routes for CFCR Services: Possible Workflows](https://docs.google.com/document/d/1RXu-o44zxwrU5gKqsghT86hXKwgPrPpSk6-TWSTlrBs/edit#) - [cf-dev@ thread](http://cf-dev.70369.x6.nabble.com/cf-dev-Deprecate-route-sync-from-CFCR-to-CFAR-td8767.html)
* [CFCR Control Plane BBR scenarios - Bloomberg](https://docs.google.com/document/d/1NybXAXxNVdzC9TtwhD7XqxQjMm8N-kUDy1pdO_s-zV8/edit) - related [story](https://www.pivotaltracker.com/story/show/158824746)

### CF4K8S

   * [CF for K8s: Index of CFF resources and discussions](https://docs.google.com/document/d/1uPLab3F0LwbpV4ryGtaERfxdOx0Q4BCvbS8J-dVG29g/edit)
      * [Kubernetes-idiomatic⭐️ Cloud Foundry components guidelines](https://docs.google.com/document/d/1aVQkmCGmHMuCJS9h1UfO-THcP7ENdqIZe5lYtOzcPPA/edit#heading=h.tcvz5ul4wxjp)
         * Now published in [cloudfoundry-incubator/kubernetes-guidelines](https://github.com/cloudfoundry-incubator/kubernetes-guidelines/blob/master/DETAILED.md) repo
      * [Running app workloads across multiple K8s clusters via a single CF control plane](https://docs.google.com/document/d/1INyD61z6v_pfN-IGgDwWCaylMWWuMyqvpN3r4_duPGo/edit#heading=h.tstaxw1unff1)
      * [CFAR Loggregator/Eirini co-evolution discussion notes](https://docs.google.com/document/d/17WbOuPTjn2d7AONT_ffw3jcIjK2I5p-uV4gUUBPMLN8/edit#)
      * [Garden Security for Kubernetes/Eirini Inception](https://docs.google.com/document/d/1xIh0JacuPLJNE7yebN-zD-FILkjkcNZqFc1Gpfamjmw/edit)
      * [Volume Services in CF4K8S](https://docs.google.com/document/d/1VdZFeOZa2rvK-cEeUSDwMFFiiHpimcvaoJDWJPShyDk/edit)
      * [cf-for-k8s Metrics Guide](https://docs.google.com/document/d/1XdkqIJ2SeqajNyzyTOjLg_VjuatSTCtown4-0xZEH3Q/edit)
      * [Exploring CRDs in the CF App Runtime](https://docs.google.com/document/d/1mIMH4uEtIJkZjVa5mKWJoIAIeVyM4gVqO-Cx5JtYgtE/edit#)
   * [KubeCF to CFF](https://docs.google.com/document/d/1plgJudkK1X_hZZ1qkoUGJpnHNHPXBPL3ULA__KQ_GAM/edit#heading=h.6azmfk83w2pk) KubeCF incubating CFF
### Other extension projects
- [BlockHead: An Ethereum Smart Contract Service Broker](https://docs.google.com/document/d/1KjxLgFou7THOyMaUgFJ1McDVNv80BYvOMFCYn8tuypA/edit) - [cf-dev@ thread](http://cf-dev.70369.x6.nabble.com/cf-dev-BlockHeads-Broker-Proposal-for-Incubation-in-the-Extensions-td8713.html)

### Misc other reference technical docs (e.g. not yet in official docs)

- [Nats message flow reference](https://docs.google.com/document/d/1PHXRc0QAXYPbh88Nu5o60wlsuIddEJhAxiAmiq7NgKk/edit)
- [Metrics list transient reference](https://docs.google.com/spreadsheets/d/176yIaJChXEmvm-CjybmwopdRGQfDGrSzo3J_Mx8mMnk/edit#gid=1330384068)
- [Import-Path Service for Cloud Foundry Golang Repositories](https://docs.google.com/document/d/1iaucrX9V5NEDDrZYW8ooU68PFHQGMphMn_Dlsoya7WQ/edit#heading=h.bc2ghr8joeg9)
- [Word and Phrase List: Public Facing](https://docs.google.com/spreadsheets/d/1y-OI7LRZrVWRbs-ZplxFhNWRETAqFSSd9CpDPAu93W0/edit#gid=0) - Glossary/vocabulary used in documentation (Dos and don'ts)

### New 2023 CFF govervance docs
* [CFF TOC meeting notes](https://docs.google.com/document/d/1ng8rAcnrCbTm5RVNAKZ_ptqXiwcBIPgC8rbYp6A8lUo/edit#heading=h.3xng24xf236)
* [Foundational Infrastructure Working Group Meeting Notes](https://docs.google.com/document/d/1pLKTANki82JsCqPr4DE8vu4je_omA20eH96CUuRW_8Q/edit)
* https://github.com/orgs/cloudfoundry/projects
