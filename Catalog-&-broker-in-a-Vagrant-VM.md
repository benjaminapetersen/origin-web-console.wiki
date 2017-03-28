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

## Clustering up

```bash
# cluster up, creating a new config
$ mkdir ~/openshift.local.{config,volumes,etcd}
# we dont want the existing $KUBECONFIG, as we will change the config file location:
$ unset KUBECONFIG
$ oc cluster up --version="$(git log -1 --pretty=%h )" --host-config-dir=$HOME/openshift.local.config --host-data-dir=$HOME/openshift.local.etcd --host-pv-dir=$HOME/openshift.local.volumes
# then cluster down
$ oc cluster down
# edit the config file, updating enableTemplateServiceBroker from false to true:
$ vim ~/openshift.local.config/master/master-config.yaml  
# then, cluster it back up yo
$  oc cluster up --version="$(git log -1 --pretty=%h )" --use-existing-config --host-config-dir=$HOME/openshift.local.config --host-data-dir=$HOME/openshift.local.etcd --host-pv-dir=$HOME/openshift.local.volumes
# NOTE: you may get a docker version error. Mine stated:
#   WARNING: Docker version is 1.10.3, it needs to be >= 1.12.0
# may have to resolve this if things are wonky
```

## Now, do evil and dangerous things

Allow system:unauthenticated access to the template broker. Yup.  Bad.

```bash
# not in a real env
$ oc login -u system:admin
$ oc adm policy reconcile-cluster-roles --confirm
$ oc adm policy add-cluster-role-to-group templateservicebroker-client system:unauthenticated
```

## Create a service catalog project

```bash
$ oc login -u developer -p developer
$ oc new-project service-catalog
```

## Deploy the catalog template

Use [this file](https://gist.github.com/jwforres/78d8c2a939e5e69e31ddd32471ce79fd) to deploy the service catalog, either via the web console, or `oc create -f` with [the raw version](https://gist.githubusercontent.com/jwforres/78d8c2a939e5e69e31ddd32471ce79fd/raw/518ffcd3139671f04aad9f21342f845c992f5543/gistfile1.txt)


