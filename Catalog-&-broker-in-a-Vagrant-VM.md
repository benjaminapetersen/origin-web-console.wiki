Based on [Running the catalog with the template broker](https://github.com/spadgett/origin-web-catalog/wiki/Running-the-Catalog-with-the-Template-Broker), which is related to [wip catalog & template broker](https://github.com/benjaminapetersen/origin-web-console/wiki/WIP-Deprecated:-Template-service-broker-(local-docker,-UI-team-specific)).

## Vagrant up

This guide assumes you have previously used Vagrant via something like the [contributing doc](https://github.com/openshift/origin/blob/master/CONTRIBUTING.adoc#develop-on-virtual-machine-using-vagrant).

If you haven't recently, its time to get a clean fedora inst:

```bash
$ cd /go/src/github.com/openshift/origin
$ vagrant box remove fedora_inst
$ vagrant up 
# lots happens...
$ vagrant ssh 
```

## Updating go

Inside the VM, if go is out of date, time to update:

```bash
$ go version  
# go version go1.6.2 linux/amd64  <-- if this is less than 1.7, and it is, gotta update
# download a new tar, urls for file should be here: https://golang.org/doc/install?download=go1.8.linux-amd64.tar.gz
$ wget https://storage.googleapis.com/golang/go1.8.linux-amd64.tar.gz
# untar it, may need `sudo`
$ tar -C /usr/local -xzf go1.8.linux-amd64.tar.gz
# delete your old go, may need `sudo`
$ which go
$ rm /bin/go
#
# then update the $PATH in your base profile
$ vim ~/.bash_profile
# add this line:
#  PATH=$PATH:/usr/local/go/bin
# exit & ssh again to reload
$ exit
$ vagrant ssh
# test if the new go shows up:
$ which go
$ go version
```

## make release
 
Even with the above go in your `$PATH`, you'll have to fiddle with make release a bit.

```bash 
$ cd /data/src/github.com/openshift/origin
# sudo won't use your .bash_profile
$ sudo GOROOT=/usr/local/go/ PATH=$PATH:/usr/local/go/bin make release
```

## Onward...to things.







## Build and run origin

You'll need to run with latest `origin/master` to have the template broker. These instructions assume you're using `oc cluster up` and already have `oc` in your `PATH`.

Clone the openshift/origin repository.

```
$ cd /path/to/clone/to
$ git clone https://github.com/openshift/origin.git
$ cd origin
```

Build the images for cluster up.

```
$ make release
```

If using a Mac, this has to be

```
$ WARN=1 make release
```

Cluster up to create the initial config.

```
$ mkdir ~/openshift.local.{config,volumes,etcd}
$ oc cluster up --version="$(git log -1 --pretty=%h )" --host-config-dir=$HOME/openshift.local.config --host-data-dir=$HOME/openshift.local.etcd --host-pv-dir=$HOME/openshift.local.volumes
```

## Edit master-config.yaml and cluster roles

Cluster down to edit the config.

```
$ oc cluster down
$ vim ~/openshift.local.config/master/master-config.yaml
```

Add the following line to the bottom of the config:

```yaml
enableTemplateServiceBroker: true
```

Save the file, then cluster up.

```
$ oc cluster up --version="$(git log -1 --pretty=%h )" --use-existing-config --host-config-dir=$HOME/openshift.local.config --host-data-dir=$HOME/openshift.local.etcd --host-pv-dir=$HOME/openshift.local.volumes
```

### **TEMPORARY HACK: DO NOT DO THIS ON ANY REAL CLUSTER!**

Allow `system:unauthenticated` access to the template broker.

```
$ oc login -u system:admin
$ oc adm policy reconcile-cluster-roles --confirm
$ oc adm policy add-cluster-role-to-group templateservicebroker-client system:unauthenticated
```

## Run the service catalog

Create a project for the catalog.

```
$ oc login -u developer -p developer
$ oc new-project service-catalog
```

Deploy the [service catalog template](https://gist.github.com/jwforres/78d8c2a939e5e69e31ddd32471ce79fd).

```
$ oc process -f https://gist.githubusercontent.com/jwforres/78d8c2a939e5e69e31ddd32471ce79fd/raw/518ffcd3139671f04aad9f21342f845c992f5543/gistfile1.txt | oc create -f -
```

When the deployment completes, check that it is running at https://apiserver-service-catalog.127.0.0.1.nip.io/  (https://apiserver-service-catalog.10.245.2.2.nip.io/ if in vagrant, etc. depending on how you are running)

## Add the template broker to the catalog

You'll need to use `kubectl` or a development web console to add the broker to the catalog. The broker YAML is here:

https://gist.github.com/spadgett/5706a3bf284a24775c4b4f35f91b1dcc

### Using kubectl

**TODO: provide specific instructions**

If you use `kubectl`, refer to the [service catalog API server walkthrough](https://github.com/kubernetes-incubator/service-catalog/blob/master/docs/v1/api-server-walkthrough.md) for setting it up.
### Using the web console

If you have a web console development environment, you can add the service catalog as an additional server to `OPENSHIFT_CONFIG` in `config.local.js`.

```js
  additionalServers: [{
    protocol: "https",
    hostPort: "apiserver-service-catalog.127.0.0.1.nip.io",
    prefix: "/apis"
  }]
```

Then use Add to Project -> Import YAML to add the broker.

## Build and run origin-web-catalog

Install Node and Bower if you don't have them (see the console [README](https://github.com/openshift/origin-web-console#contributing) for instructions). Then clone the catalog repository.

```
$ cd /path/to/clone/to
$ git clone https://github.com/openshift/origin-web-catalog.git
$ cd origin-web-catalog
```

Follow the catalog [quick start](https://github.com/openshift/origin-web-catalog#quick-start) to build the catalog.

Save the following file to `app/config.local.js`. You will need to edit the config for your environment if you aren't using `cluster up`.

https://gist.github.com/spadgett/740027c0e38d8e3851e16f5d61130efb

Run the catalog.

```
$ npm run start
```

Open https://localhost:9001 then login as developer:developer. You should see the OpenShift templates and image streams loaded in the catalog services.