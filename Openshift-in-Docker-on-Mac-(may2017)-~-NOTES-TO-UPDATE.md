```bash 
oc cluster up --version=latest --host-config-dir=/Users/bpeterse/go/data/openshift.local.config --host-data-dir=/Users/bpeterse/go/data/openshift.local.etcd
```
```bash 
oc cluster up —use-existing-config --version=latest --host-config-dir=/Users/bpeterse/go/data/openshift.local.config --host-data-dir=/Users/bpeterse/go/data/openshift.local.etcd
```



new broker template:
NOTE: must have additionalServers before do this step else it will fail 
https://gist.github.com/spadgett/9493aa1d8abf801594a1373ed4eea48b
set project name to ups-broker
set image to quay.io/kubernetes-service-catalog/user-broker:canary


if Cannot create broker "ups-broker". The API version servicecatalog.k8s.io/v1alpha1 for kind Broker is not supported by this server.
means controller manager not running?