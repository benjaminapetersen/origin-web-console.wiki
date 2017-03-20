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

Next, we need to build the appropriate release binaries and images for the server:
```bash
  # Might need the version 1.8
  $ export OS_BUILD_ENV_GOLANG=1.8
  # This is very helpful, little more output
  $ export OS_DEBUG=true
  # WARN=1 is required for Mac on `make release` for now, see:
  # https://github.com/openshift/origin/issues/13464
  $ WARN=1 make release   # this take long time....  go get coffee. and maybe a bagel.  a nice bagel.
```

We also need to build clients for our Mac environment:
```bash
  $ OS_BUILD_ENV_PRESERVE=_output/local/bin/darwin/ hack/env OS_BUILD_PLATFORMS=darwin/amd64 make build WHAT=cmd/oc
```

Next, enable the template service broker in the MasterConfig:
```bash
  # make release creates images tagged `:latest` and with the SHA of the last commit
  # you may not want the PullAlways behavior from `:latest`, so instruct `cluster up`
  # to use the images tagged with the last SHA:
  $ oc cluster up --version="$( git log -1 --pretty=%h )"
  # exit the master-config.yml, which is in the `origin` container:
  $ docker exec -it origin bash
  $ cp /var/lib/origin/openshift.local.config/master/master-config.yaml{,.original}
  $ openshift ex config patch /var/lib/origin/openshift.local.config/master/master-config.yaml.original --patch='{"enableTemplateServiceBroker": true}' > /var/lib/origin/openshift.local.config/master/master-config.yaml
  $ exit
  # restart the cluster from your host for the config change to take effect
  $ oc cluster down
  $ oc cluster up --version="$( git log -1 --pretty=%h )" --use-existing-config --metrics
``` 

now, reconcile cluster roles:

```bash
  # we did not build the `openshift` binary or make the `oadm` symlink for brevity's sake
  # before, so we will not have `oadm` on the local machine. We just use the one on the
  # master container instead
  $ docker exec origin oadm policy reconcile-cluster-roles
```

<!-- 
Some things to check if things are fishy at this point:
  $ docker ps | grep origin
  $ docker images
-->

- then: 
```bash
$ oc login -u developer -p developer
# The test scripts expect this project to exist (maybe? or were they supposed to make it?)
$ oc new-project demo
```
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

