# Redhat Openshift

## 1. Install Redhat Openshift Local cluster
  * crc tool 
  * Enabling monitoring for cluster: 
    - Set Memory: `crc config set memory 14336`
    - enable monitoring: `crc config set enable-cluster-monitoring true`
  * 
## 2. Post Installation verification commands
  * `oc get routes -n openshift-console`
  * `oc whoami --show-console`
  * `crc console --credentials`
  * `oc new-project learning-ns`
  * `oc status -n learning-ns` 
