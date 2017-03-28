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
$ oc cluster up --version="$(git log -1 --pretty=%h )" --host-config-dir=$HOME/openshift.local.config --host-data-dir=$HOME/openshift.local.etcd --host-pv-dir=$HOME/openshift.local.volumes --routing-suffix=10.245.2.2.nip.io
# then cluster down
$ oc cluster down
# edit the config file, updating enableTemplateServiceBroker from false to true:
$ vim ~/openshift.local.config/master/master-config.yaml  
# then, cluster it back up yo
$  oc cluster up --version="$(git log -1 --pretty=%h )" --use-existing-config --host-config-dir=$HOME/openshift.local.config --host-data-dir=$HOME/openshift.local.etcd --host-pv-dir=$HOME/openshift.local.volumes --routing-suffix=10.245.2.2.nip.io
# NOTE: you may get a docker version error. Mine stated:
#   WARNING: Docker version is 1.10.3, it needs to be >= 1.12.0
# may have to resolve this if things are wonky
```

## NOTE: we are currently not using the template broker, we are using the ups broker.... 

```bash
# FIX THIS UP, but do these two first from teh CLI, then make the last in the web console
[vagrant@localhost origin]$ oc create -f https://gist.githubusercontent.com/spadgett/80f844c380b94e0adacfc614013bc774/raw/9e88765d93f5d435c1abc9fad2cda6dea4562ed9/ups-broker-deployment.yaml
deployment "ups-broker" created
[vagrant@localhost origin]$ oc create -f https://gist.githubusercontent.com/spadgett/80f844c380b94e0adacfc614013bc774/raw/9e88765d93f5d435c1abc9fad2cda6dea4562ed9/ups-broker-service.yaml
```

The last is a cluster scoped resource. doesnt matter what project you create it in....
https://gist.github.com/spadgett/80f844c380b94e0adacfc614013bc774

Then, in the service catalog project go to the controller manager, get its pod, look at the logs and look for these lines:

```bash
I0328 14:32:19.794825       1 controller.go:189] Successfully converted catalog payload from Broker ups-broker to service-catalog API
I0328 14:32:19.795249       1 controller.go:192] Reconciling serviceClass user-provided-service (broker ups-broker)
I0328 14:32:19.797452       1 controller.go:199] Reconciled serviceClass user-provided-service (broker ups-broker)
```

Then, you will need to have the web console catalog running locally so that you can see what is in the catalog so that you can see what you have to provision.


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

Use [this file](https://gist.github.com/jwforres/78d8c2a939e5e69e31ddd32471ce79fd) to deploy the service catalog, either via the web console, or `oc create -f` with [the raw version](https://gist.githubusercontent.com/jwforres/78d8c2a939e5e69e31ddd32471ce79fd/raw/518ffcd3139671f04aad9f21342f845c992f5543/gistfile1.txt).

```bash 
# NOTE: be sure to use a project named `service-catalog`, the api server name will be at
# apiserver-<project-name>.nip.io
$ oc process -f https://gist.githubusercontent.com/jwforres/78d8c2a939e5e69e31ddd32471ce79fd/raw/518ffcd3139671f04aad9f21342f845c992f5543/gistfile1.txt | oc create -f -
```

Now, double check that things are running.  

- visit the [web console](https://localhost:9000)
- if its not, then:
```JavaScript 
// from the usual directory, HOWEVER, you will need to tinker with your 
// config.local.json. I find it easier to swap your host like this:
//var hostIP = '127.0.0.1';       // localhost
var hostIP = '10.245.2.2';        // => if Vagrant
// var hostIP = '172.30.0.0/16'   // => if Docker
var hostPort = ':8443';
var fullHost = hostIP + hostPort;

  window.OPENSHIFT_CONFIG = {
    apis: {
      hostPort: fullHost,
      prefix: "/apis"
    },
    api: {
      openshift: {
        hostPort: fullHost,
        prefix: "/oapi"
      },
      k8s: {
        hostPort: fullHost,
        prefix: "/api"
      }
    },
    auth: {
      oauth_authorize_uri: 'https://' + fullHost + "/oauth/authorize",
      oauth_redirect_base: "https://localhost:9000/dev-console",
      oauth_client_id: "openshift-web-console",
      logout_uri: ""
    },
    loggingURL: "",
    metricsURL: "https://metrics-openshift-infra." + hostIP + ".nip.io/hawkular/metrics",
    // you need this:
    // or things won't work!
    additionalServers: [{
      protocol: "https",
      hostPort: "apiserver-service-catalog." + hostIP + ".nip.io",
      prefix: "/apis"
    }]
  };

  window.OPENSHIFT_VERSION = {
    openshift: "dev-mode",
    kubernetes: "dev-mode"
  };
```
Once console is ok, check that you can hit the catalog directly (?) [https://apiserver-service-catalog.10.245.2.2.nip.io/](https://apiserver-service-catalog.10.245.2.2.nip.io/).


## The broker

After this, you will want to deploy the broker from within the web console.  There are other ways to do it, but they are currently messy.  Get [this yaml file](https://gist.github.com/spadgett/5706a3bf284a24775c4b4f35f91b1dcc), navigate to the create page, and give it a go.

And..... it dont work for me at this point because the catalog is janky and I can't hit it directly above, and i think that the `additionalServers` is causing the console to freak out.

## Build the web console catalog 

If all is well, go back to [this doc](https://github.com/spadgett/origin-web-catalog/wiki/Running-the-Catalog-with-the-Template-Broker), scroll to the bottom & follow the last bit of instructions to build & run the web console catalog.
