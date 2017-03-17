## openshift :: template-service-broker

- Jim Minter
- #jmintre irc
- jim-minter github

- also Paul Morie, Ben Parees for service catalog 

Checkout Jim's branch:

NOTE: You will have to run `make release` in vagrant to build the images & ensure you get the latest, this will be noted later.

- install go 1.7 (it won't work on go 1.6)
  - if using vagrant, you may need to `vagrant destroy`, then `vagrant box remove fedora_inst` and `vagrant box remove fedora_deps` 
  - then you can `vagrant up` to get the latest version of the `fedora_inst` box
  - this box should come with go 1.7

```bash
  # vagrant ssh
  # download a new tar  
  $ wget https://golang.org/doc/install?download=go1.8.linux-amd64.tar.gz
  # with whatever version:
  $ tar -C /usr/local -xzf go1.8.linux-amd64.tar.gz
  # move or delete your old go
  $ which go
  $ rm /bin/go
  # or if you are worried about losing, can just rename:
  $ mv /bin/go /bin/go-old-version
  # move or copy your extracted go to the appropriate location that it existed previously:
  $ sudo cp go /bin/go
```

Run the usual vagrant setup:

```bash
  # as usual, following the typical setup (i will inline this here soon)
  $ make clean # perhaps sudo...
  $ make release # perhaps sudo...
  # TODO: rest of stuff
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

