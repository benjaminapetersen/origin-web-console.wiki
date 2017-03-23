## Running with the Open Service Broker API

Contacts:
- Jim Minter
- #jmintre irc
- jim-minter github
- also Paul Morie, Ben Parees for service catalog 

NOTE: this is NOT using Vagrant, rather this is running locally on Docker. Be sure you have [Docker for mac installed](https://docs.docker.com/docker-for-mac/install/).  Then follow the [Docker on mac](https://github.com/benjaminapetersen/origin-web-console/wiki/Dev-env-setup-::-Docker-(forked-from-rhamilto)) instructions to run `origin-web-console` locally, pointed at the API in the docker containers (rather than the previous virtual machine with Vagrant).

First, checkout Jim's [service broker branch](https://github.com/openshift/origin/pull/12953):
```bash
# cd to origin, if you are not there yet. 
$ cd /path/to/openshift/origin
$ git remote add jim-minter https://github.com/jim-minter/origin.git
$ git fetch jim-minter
$ git checkout --track jim-minter/template_service_broker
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
  # `docker exec -it`  
  $ docker exec --interactive --tty origin bash
  $ cp /var/lib/origin/openshift.local.config/master/master-config.yaml{,.original}
  $ openshift ex config patch /var/lib/origin/openshift.local.config/master/master-config.yaml.original --patch='{"enableTemplateServiceBroker": true}' > /var/lib/origin/openshift.local.config/master/master-config.yaml
  $ exit
  # restart the cluster from your host for the config change to take effect
  $ oc cluster down
  # currently not using  --metrics, building --version=<git-log-tag> will not be compatible with --metrics
  $ oc cluster up --version="$( git log -1 --pretty=%h )" --use-existing-config
``` 

now, reconcile cluster roles:

```bash
  # we did not build the `openshift` binary or make the `oadm` symlink for brevity's sake
  # before, so we will not have `oadm` on the local machine. We just use the one on the
  # master container instead
  # rather than `docker exec origin oadm policy reconcile-cluster-roles`
  $ oc login -u system:admin
  $ oc adm policy reconcile-cluster-roles
```

<!-- 
Some things to check if things are fishy at this point:
  # look at the running docker containers (ps=processes)
  $ docker ps | grep origin
  $ docker images
-->

- then you will need the project `demo` to use the rest of the scripts provided: 
```bash
$ oc login -u developer -p developer
$ oc new-project demo
```

Now use the yaml file in the test-scripts dir to create resources:
```bash
# to do the following, you will have to be system:admin
$ oc login -u system:admin
# there are a few scripts in pkg/template/servicebroker/test-scripts
$ oc create -f pkg/template/servicebroker/test-scripts/clusterrole.yaml 
# and then you should create the following:
$ oc create -f examples/sample-app/application-template-stibuild.json -n openshift
# now return to whatever user you were previously using (developer:developer)
```
Now, you can attempt to run (from the `pkg/template/servicebroker/test-scripts` directory, these are not written to run from other dirs):
```bash
# do not run these as system:admin, use a non-admin user
$ oc login -u developer -p developer
# then make requesterUsername available to the following scripts
export requesterUsername=<your-non-admin-user>
$ cd pkg/template/servicebroker/test-scripts
$ ./catalog.sh
$ ./provision.sh
```

Now, see if you can get template instances. By running provision, you provision/instantiate (you choose the word) one of those services into a service instance with the template service broker, the service instance is represented internally by two objects:
1) the templateinstance
2) what is currently called a templatebrokeruuidmap
the existence of these two things confirms that an instantiation has occured
and when you run deprovision, they are removed.

Take a look at these objects.
NOTE: you MUST use the built version of `oc`, if you are using a different version of `oc` it will not recognize the `templateinstances` resource & will complain!
```bash
# NOTE: as stated above, if you get:
#   the server doesn't have a resource type "templateinstances"
# You are not using the version of oc compiled with this branch.  You'll have to build it!
oc get templateinstances 
# look for status.conditions.status = "True" and status.conditions.type = Ready
# then you will know the provision worked.  if the condition is instantiatefailed, there should be an error message
oc get templateinstances -o yaml


oc get templatebrokeruuidmaps -o yaml
```

> TIP: Its not ideal, but if you ran the above `make build WHAT=cmd/oc`, you can create an `ocDev` alias in your `.bash_profile` and point at the built version with something like `alias ocDev='/Users/bpeterse/go/src/github.com/openshift/origin/_output/local/bin/darwin/amd64/oc'`.  That way, you can keep your `oc` from homebrew as your default for commands like `oc cluster up`, but still have this handy for `oc get templateinstances`.  This should go away.


## Setting up the catalog

Once we have the Broker, we can setup the catalog & get them to talk to each other.  

Deploy the catalog with the template [in this gist](https://gist.github.com/jwforres/78d8c2a939e5e69e31ddd32471ce79fd), you can create the file & use `oc create -f` or you can paste it into the web console.

```bash
oc create -f path/to/the/service-catalog.yaml
```

Check the Monitoring page at `dev-console/project/<project-name>/browse/events` to see if things run as expected.

::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
# WIP NOTES (to clean up and migrate into instructions above)
::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::

### Deploying the catalog via template 

This [gist file](https://gist.github.com/jwforres/78d8c2a939e5e69e31ddd32471ce79fd) is necessary.

### Update the above reconcile commands 

Simplify some of the instructions above by removing `docker exec`, we don't actually need to exec into the origin container.

after logging in as cluster admin:

```bash
  oc login -u system:admin
```
replace:

```bash
  docker exec origin oadm policy reconcile-cluster-roles
```
with:

```bash
  oc adm policy reconcile-cluster-roles
```


### Metrics 

leave metrics off, currently bilding with Jim's branch 
will not run metrics, as we look for a matching tag on 
the metrics deployer image w/your running origin.  Since 
we are building origin off an arbitrary tag based on the 
current state, there will be no match:

Example of the error:

```bash
  # origin is at tag 643678c
  # there is no metrics-deployer with this tag. 
  Back-off pulling image "openshift/origin-metrics-deployer:643678c"
```

### Talking to the Broker with the Catalog 

Create a broker resource with the url for your running template broker.  

- use [this file]( https://github.com/kubernetes-incubator/service-catalog/blob/master/contrib/examples/apiserver/broker.yaml)
- not sure if `authSecret` is needed

### Updates to cluster up

We can update cluster up to write the config to a dir on the host as well as define a pvc dir.  This is ideal for us:

```bash
oc cluster up --version="$(git log -1 --pretty=%h )" --use-existing-config --host-config-dir=$HOME/openshift.local.config --host-data-dir=$HOME/openshift.local.etcd --host-pv-dir=$HOME/openshift.local.volumes
```


