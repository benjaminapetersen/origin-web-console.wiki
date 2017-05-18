# Setting up a dev environment using Docker for Mac and `oc cluster up`

## Install Docker for Mac

1. Install [Docker for Mac v1.12.1](https://download.docker.com/mac/stable/1.12.1.12133/Docker.dmg) making sure you meet the [prerequisites](https://docs.docker.
com/docker-for-mac/#/what-to-know-before-you-install).

   > *Do not* update Docker past v1.12.x as there are known compatibility issues

<!-- PREVIOUSLY: we were able to use 1.13.1, but from 1.12.6-1.13.1 docker changed stuff & things are just... wonky.
1. Install [Docker for Mac v1.13.1](https://download.docker.com/mac/stable/1.13.1.15353/Docker.dmg) making sure you meet the [prerequisites](https://docs.docker.com/docker-for-mac/#/what-to-know-before-you-install).

  Note:  Do not update Docker past v1.13.1 as there are known compatibility issues with newer versions of Docker and `oc`.
-->

1. Once Docker is running, add an insecure registry of `172.30.0.0/16`:
   1. From the Docker menu in the toolbar, select `Preferences...`
   1. Click on `Daemon` in the preferences dialog
   1. Under `Insecure registries:`, click on the `+` icon to add a new entry
   1. Enter `172.30.0.0/16` and press `return`
   1. Click on `Apply and Restart`

1. You will also want to increase the memory and CPU you give Docker
   1. From the Docker menu in the toolbar, select `Preferences...`
   1. Click on the `Advanced` tab
   1. Set `CPUs` to something between 4 and 8
   1. Set memory to at least 6 or 8gig (esp if you have metrics running, else you may be able to get by with less)
   1. Click on `Apply and Restart`

1. Install `socat`
   1. Socat is a command line utility that allows for bidirectional data transfer. 
   1. If not already installed, install [Homebrew for Mac](http://brew.sh/)
   1. Install socat

      Open Terminal and run:

      ```bash
      $ brew install socat
      ```

## Install the OC binary

1. Install the `oc` binary 

   * by building `oc` locally (recommended so you have the latest)

     1. Within your [origin](https://github.com/openshift/origin) fork, run

        `hack/build-go.sh cmd/oc`

        Note:  [go](http://golang.org/) (and a [GOPATH](https://github.com/openshift/origin/blob/master/CONTRIBUTING.adoc#develop-locally-on-your-host)) is required to run the build-go.sh command.

     1. Determine path to oc binary built in the previous step (e.g., `~/go/src/github.com/openshift/origin/_output/local/bin/darwin/amd64`)

```bash
  # if you previously installed oc, check where:
  $ which oc   # /usr/local/bin/oc
  # remove it
  $ rm /usr/local/bin/oc
  # and copy the newly built oc to the prev oc's location:
  $ cp ~/go/src/github.com/openshift/origin/_output/local/bin/darwin/amd64/oc /usr/local/bin/oc
  # or, do the following & just add it to your path so you can rebuild whenever you feel like it & not have to 
  # move the file around
  $ sudo nano ~/.bash_profile
  # Add the following, using your correct `oc` binary path
  $ export PATH=$PATH:~/go/src/github.com/openshift/origin/_output/local/bin/darwin/amd64 
```

   * OR using homebrew with: `brew install openshift-cli`
   
   * OR by downloading the Mac OS `oc` binary from [openshift-origin-client-tools-VERSION-mac.zip](https://github.com/openshift/origin/releases) and place it in your path.

     > Please be aware that the 'oc cluster' set of commands are only available in the 1.3+ or newer releases.

## Cluster up

1. Open a new Terminal window (so the changes from the previous step are loaded) and run

 ```bash
  # the --use-existing-config flag is optional
  # --version=latest is ideal, but we find that in dev things break
  # --use-existing-config is essential between cluster down / cluster up, if you want to save state
  # --host-data-dir is helpful so you can manipulate files between cluster down / cluster up
  $ oc cluster up --metrics --version=v3.6.0-alpha.1 --use-existing-config --host-data-dir=~/go/data
  #
  # Be mindful of output, you will need this info later to ensure the web console can talk to the server:
  # 
  # The server is accessible via web console at:
  #    https://127.0.0.1:8443
  #
  # The metrics service is available at:
  #    https://metrics-openshift-infra.127.0.0.1.nip.io 
  #
  # You are logged in as:
  #    User:     developer
  #
  # To login as administrator:
  #    oc login -u system:admin
 ```

 To stop your cluster, run:
 
 ```bash
  $ oc cluster down
 ```

## Running the Catalog & Broker

```bash
# create directories for persistence
$ mkdir ~/go/data/openshift.local.{config,volumes,etcd}
# cluster up for defaults (we will then cluster down & edit)
$ oc cluster up --version=v3.6.0-alpha.1 --host-config-dir=$HOME/go/data/openshift.local.config --host-data-dir=$HOME/go/data/openshift.local.etcd --host-pv-dir=$HOME/go/data/openshift.local.volumes 
# cluster down
$ oc cluster down
# edit the config file, updating enableTemplateServiceBroker from false to true:
$ vim ~/go/data/openshift.local.config/master/master-config.yaml  
# then, cluster it back up
$  oc cluster up --version=v3.6.0-alpha.1 --use-existing-config --host-config-dir=$HOME/go/data/openshift.local.config --host-data-dir=$HOME/go/data/openshift.local.etcd --host-pv-dir=$HOME/go/data/openshift.local.volumes 
# 
# NOTE:
# the flag --routing-suffix=10.245.2.2.nip.io
# can be used as a hack to fix metrics if you have issues
# if it does not, then you will have to edit your local /etc/hosts file to help overcome this flaw
#
# NOTE: 
# --version=latest is likely sufficient, unless you really need to pin to a particular commit, then:
# --version="$(git log -1 --pretty=%h )"
```
## Now, some evil and dangerous stuff

Allow system:unauthenticated access to the template broker. Yup. Bad. But good, for dev, but bad. 

```bash
# not in a real env else you be crazy
$ oc login -u system:admin
$ oc adm policy reconcile-cluster-roles --confirm
$ oc adm policy add-cluster-role-to-group templateservicebroker-client system:unauthenticated
```

Create a Service Catalog Project

```bash
$ oc login -u developer -p developer
$ oc new-project service-catalog
```
Deploy the Catalog Template


## Deploy the catalog template
<!-- 
PREV FILES:
- https://gist.github.com/jwforres/78d8c2a939e5e69e31ddd32471ce79fd
-->

Use [this file](https://gist.github.com/jwforres/78d8c2a939e5e69e31ddd32471ce79fd) to deploy the service catalog, either via the web console, or `oc create -f` with [the raw version](https://gist.githubusercontent.com/jwforres/78d8c2a939e5e69e31ddd32471ce79fd/raw/cf4c55fc38a1bd20baa90a97ca5def03b1aceec3/gistfile1.txt).

```bash 
# NOTE: be sure to use a project named `service-catalog`, the api server name will be at
# apiserver-<project-name>.nip.io
$ oc process -f https://gist.githubusercontent.com/jwforres/78d8c2a939e5e69e31ddd32471ce79fd/raw/518ffcd3139671f04aad9f21342f845c992f5543/gistfile1.txt | oc create -f -
```
Now would be a good time to ensure things are running. Check the web console

## Run the Web Console

1. Within your [origin-web-console](https://github.com/openshift/origin-web-console) fork, create or edit `app/config.local.js` with the following contents:

```JavaScript
  // likely at this point you have or still run Openshift in a variety of environments.
  // To keep from having a bunch of duplicate configs, keep the hosts in vars at the 
  // top of your config, then swap the one that is actually in use:
  var vagrantHost = '10.245.2.2';
  var dockerHost = '127.0.0.1';    // I am currently using Docker
  var localHost = 'localhost';
  var port = ':8443';  // all use the same port

  // now, pick what you are actually using:
  var host = dockerHost;
  var hostAndPort = host + port;

  // and the following config should work:
  var OPENSHIFT_CONFIG = {
    apis: {
      hostPort: hostAndPort,
      prefix: "/apis"
    },
    api: {
      openshift: {
        hostPort: hostAndPort,
        prefix: "/oapi"
      },
      k8s: {
        hostPort: hostAndPort,
        prefix: "/api"
      }
    },
    auth: {
      oauth_authorize_uri: hostAndPort + "/oauth/authorize",
      oauth_redirect_base: "https://localhost:9000/dev-console",
      oauth_client_id: "openshift-web-console",
      logout_uri: ""
    },
    loggingURL: "",
    metricsURL: "https://metrics-openshift-infra." + host + ".xip.io/hawkular/metrics"
  };

  window.OPENSHIFT_VERSION = {
    openshift: "dev-mode",
    kubernetes: "dev-mode"
  };

  // export the config
  window.OPENSHIFT_CONFIG = OPENSHIFT_CONFIG;
  console.log('using the following OPENSHIFT_CONFIG: ', window.OPENSHIFT_CONFIG);
```

1. `grunt serve`

1. Visit [https://localhost:9000](https://localhost:9000)

1. Visit [https://metrics-openshift-infra.127.0.0.1.nip.io/hawkular/metrics](https://metrics-openshift-infra.127.0.0.1.nip.io/hawkular/metrics) & approve otherwise you will not get metrics.
