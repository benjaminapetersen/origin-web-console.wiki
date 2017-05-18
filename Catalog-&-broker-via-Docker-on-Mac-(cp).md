1. Install [Docker for Mac v1.12.1](https://download.docker.com/mac/stable/1.12.1.12133/Docker.dmg) making sure you meet the [prerequisites](https://docs.docker.com/docker-for-mac/#/what-to-know-before-you-install).

   > *Do not* update Docker past v1.12.x as there are known compatibility issues

1. Once Docker is running, configure it as follows:

   1.  adjust the computing resources dedicated to Docker:
       1. From the Docker menu in the toolbar, select `Preferences...`
       1. Click `Advanced`
       1. Set `CPUs` to `4` and `Memory` to `5.0 GB`
       1. Click `Apply and Restart`

   1.  add an insecure registry of `172.30.0.0/16`:
       1. From the Docker menu in the toolbar, select `Preferences...`
       1. Click `Daemon`
       1. Under `Insecure registries:`, click on the `+` icon to add a new entry
       1. Enter `172.30.0.0/16` and press `return`
       1. Click `Apply and Restart`

1. Install `socat`
   1. If not already installed, install [Homebrew for Mac](http://brew.sh/)
   1. Install socat

      Open Terminal and run:

      ```
      $ brew install socat
      ```

1. Install the `oc` binary 

   > Please be aware that the 'oc cluster' set of commands are only available in the 1.3+ or newer releases.

   * by downloading the [macOS `oc` binary](https://github.com/openshift/origin/releases) (e.g., openshift-origin-client-tools-VERSION-mac.zip) and placing it in go/bin (e.g., /Users/rhamilto/go/bin)
     > Note:  if you don't have go installed, that's ok, but you'll need add the location of the built `oc` binary to your path:
        1. `sudo nano ~/.bash_profile`
        1. Add the following, using your correct `oc` binary path

           ```
           # oc
           export PATH=$PATH:/Users/rhamilto/go/bin 
           ```
 

   * OR by building `oc` locally (recommended if you need the latest)

     > Note:  [go](http://golang.org/) (and a [GOPATH](https://github.com/openshift/origin/blob/master/CONTRIBUTING.adoc#develop-locally-on-your-host)) is required to run the build-go.sh command

     1. Within your [origin](https://github.com/openshift/origin) fork, run

        `hack/build-go.sh cmd/oc`

     1. Determine path to oc binary built in the previous step (e.g., `/Users/rhamilto/go/src/github.com/openshift/origin/_output/local/bin/darwin/amd64`)

     1. Add the location of built `oc` binary to your path:
        1. `sudo nano ~/.bash_profile`
        1. Add the following, using your correct `oc` binary path

           ```
           # oc
           export PATH=$PATH:/Users/rhamilto/go/src/github.com/openshift/origin/_output/local/bin/darwin/amd64 
           ```

   * OR using homebrew with: `brew install openshift-cli`
   
1. Open a new Terminal window (so the changes from the previous step are loaded) and run

   ```
   $ oc cluster up --metrics --version=latest
   ```

   OR if you wish to preserve any data you create in the cluster, run:

   ```
   $ oc cluster up --metrics --version=latest --use-existing-config --host-data-dir=/Users/rhamilto/go/data
   ```

   To stop your cluster, run:
   ```
   $ oc cluster down
   ```

   > Note:  if you you suspend your laptop, you will likely need to cluster down and cluster up again to restore full cluster functionality, so you should preserve data when clustering up!

1. Within your [origin-web-console](https://github.com/openshift/origin-web-console) fork, create or edit `app/config.local.js` with the following contents:

   ```javascript
   window.OPENSHIFT_CONFIG = {
     apis: {
       hostPort: "127.0.0.1:8443",
       prefix: "/apis"
     },
     api: {
       openshift: {
         hostPort: "127.0.0.1:8443",
         prefix: "/oapi"
       },
       k8s: {
         hostPort: "127.0.0.1:8443",
         prefix: "/api"
       }
     },
     auth: {
       oauth_authorize_uri: "https://127.0.0.1:8443/oauth/authorize",
       oauth_redirect_base: "https://localhost:9000/dev-console",
       oauth_client_id: "openshift-web-console",
       logout_uri: ""
     },
     loggingURL: "",
     metricsURL: "https://hawkular-metrics-openshift-infra.127.0.0.1.nip.io/hawkular/metrics"
   };
   window.OPENSHIFT_VERSION = {
     openshift: "dev-mode",
     kubernetes: "dev-mode"
   };
   ```

1. `grunt serve`

1. Visit [https://localhost:9000](https://localhost:9000)

1. Visit [https://hawkular-metrics-openshift-infra.127.0.0.1.nip.io/hawkular/metrics](https://hawkular-metrics-openshift-infra.127.0.0.1.nip.io/hawkular/metrics)
