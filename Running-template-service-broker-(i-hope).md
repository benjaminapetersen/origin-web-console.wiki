## openshift :: template-service-broker

- Jim Minter
- #jmintre irc
- jim-minter github

- also Paul Morie, Ben Parees for service catalog 

NOTE: this is NOT using Vagrant, rather this is running locally on Docker. Be sure you have [Docker for mac installed](https://docs.docker.com/docker-for-mac/install/).

First, checkout Jim's service broker branch:
```bash
git remote add jim-minter https://github.com/jim-minter/origin.git
git fetch jim-minter
git checkout --track jim-minter/template_service_broker
```

Next, we need to build the appropriate images:
```bash
  $ export OS_BUILD_ENV_GOLANG=1.8
  $ export OS_DEBUG=true
  // NOTE: look at the things we have committed & be sure to add instructions here?
  # WARN=1 is required for Mac because of <cryptic-weird-reason> else it won't work. :)
  # The short answer is we build images for linux in a container, but then extract them out to the mac system 
  # and then *things happen* and WARN=1 fixes it so these things don't happen.
  $ WARN=1 make release   # this take long time....  go get coffee. and maybe a bagel.  a nice bagel.
  $ OS_BUILD_ENV_PRESERVE=_output/local/bin/darwin/ hack/env OS_BUILD_PLATFORMS=darwin/amd64 make build WHAT=cmd/oc
```

Next
```bash
  # make release creates images tagged `:latest` and with the SHA of the last commit
  # you may not want the PullAlways behavior from `:latest`, so instruct `cluster up`
  # to use the images tagged with the last SHA:
  $ oc cluster up --version="$( git log -1 --pretty=%h )"
```

- set enableTemplateServiceBroker: true in the master-config

I found the easiest way to set the above var is to do:

```bash
# this prob doesnt work cuz oc cluster up might wreck the file:
# openshift start --write-config=/openshift.local.config 
# so
# instead:
oc cluster up --version=latest;
oc cluster down; 
edit the file; TODO: make better notes here! enableTemplateServiceBroker: true
oc cluster up --version=latest --use-existing-config
``` 

to write out a default config file to a specified location.  Then, you can edit the file via `vim /openshift.local.config/master/master-config.yaml` and find the `enableTemplateServiceBroker: false` line to flip the bool. 

then run:

```bash
$ oc cluster up --metrics --version=latest --host-config-dir=/openshift.local.config
```

now, reconcile cluster roles:

```bash
oadm policy reconcile-cluster-roles
```

<!-- 
Some things to check if things are fishy at this point:
  $ docker ps | grep origin
  $ docker images
-->

- go to:
	- `pkg/template/servicebroker/test-scripts` (inside vagrant, this will be `/data/src/github.com/openshift/origin/pkg/tem.../test.-scripts`)
	- oc create -f <the_yaml_file_here>
- then:
	- scripts here like catalog.sh should do meaningful things against the service broker to prove it's working
- then:
	- examples/sample-app/application-template-stibuild.json
		 - ensure this template exists in the openshift namespace
- then 
	-./catalog.sh should return it
	- and ./provision.sh should provision it
	- etc
	- see README.md in the scripts directory
	- you might need to fiddle a little with the environment variables, but it should be fairly obvious

