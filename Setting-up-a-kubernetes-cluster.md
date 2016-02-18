# Setting up a kubernetes cluster

Requirements
----

We used three Ubuntu trusty vms with stable release v1.17

This guide assumes kernal parameters are configured; see https://github.com/Misch-/Kubernetes-Capstone/wiki/Installing-Kubernetes-Locally for reference. Procure yourself a few VMs that are all able to communicate and the following should go smooth.

Pre-Setup config changes
----

Kubernetes has the idea of providers, which are basically the method you use to install the cluster. After downloading a release, you can see a list of current providers in the following directory;

```
root@kube01:~/kubernetes-1.1.7/cluster# ls -l | grep d
drwxrwxr-x 9 root root  4096 Jan 27 16:06 addons
drwxrwxr-x 8 root root  4096 Jan 27 16:06 aws
drwxrwxr-x 4 root root  4096 Jan 27 16:06 centos
drwxrwxr-x 5 root root  4096 Jan 27 16:06 gce
drwxrwxr-x 2 root root  4096 Jan 27 16:06 gke
drwxrwxr-x 6 root root  4096 Feb 16 00:32 images
drwxrwxr-x 5 root root  4096 Jan 27 16:06 juju
-rwxrwxr-x 1 root root  1027 Jan 27 16:06 kube-down.sh
drwxrwxr-x 2 root root  4096 Jan 27 16:06 libvirt-coreos
drwxrwxr-x 3 root root  4096 Jan 27 16:06 mesos
-rw-rw-r-- 1 root root   511 Jan 27 16:06 options.md
drwxrwxr-x 2 root root  4096 Jan 27 16:06 ovirt
drwxrwxr-x 3 root root  4096 Jan 27 16:06 rackspace
-rw-rw-r-- 1 root root   588 Jan 27 16:06 README.md
drwxrwxr-x 5 root root  4096 Jan 27 16:06 saltbase
drwxrwxr-x 5 root root  4096 Feb  9 01:41 ubuntu
-rwxrwxr-x 1 root root  3617 Jan 27 16:06 update-storage-objects.sh
drwxrwxr-x 2 root root  4096 Jan 27 16:06 vagrant
-rwxrwxr-x 1 root root  3820 Jan 27 16:06 validate-cluster.sh
drwxrwxr-x 3 root root  4096 Jan 27 16:06 vsphere
root@kube01:~/kubernetes-1.1.7/cluster#
```

We will be explaining an installation using ubuntu.

1. Download a stable release of kubernetes
2. Install docker on all nodes (docker-engine should be the name of the official package)
3. Edit your \<provider>/config-default.sh file

We set up our file as the following with 3 nodes, with one being a master as well as a slave.

```
root@kube01:~/kubernetes-1.1.7/cluster/ubuntu# cat config-default.sh
#!/bin/bash

# Copyright 2015 The Kubernetes Authors All rights reserved.
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

## Contains configuration values for the Ubuntu cluster

# Define all your cluster nodes, MASTER node comes first"
# And separated with blank space like <user_1@ip_1> <user_2@ip_2> <user_3@ip_3>
export nodes=${nodes:-"capstone@169.55.21.75 capstone@169.44.62.101 capstone@169.44.62.99"}

# Define all your nodes role: a(master) or i(minion) or ai(both master and minion), must be the order same
role=${role:-"ai i i"}
# If it practically impossible to set an array as an environment variable
# from a script, so assume variable is a string then convert it to an array
export roles=($role)

# Define minion numbers
export NUM_MINIONS=${NUM_MINIONS:-3}
# define the IP range used for service cluster IPs.
# according to rfc 1918 ref: https://tools.ietf.org/html/rfc1918 choose a private ip range here.
export SERVICE_CLUSTER_IP_RANGE=${SERVICE_CLUSTER_IP_RANGE:-192.168.3.0/24}  # formerly PORTAL_NET
# define the IP range used for flannel overlay network, should not conflict with above SERVICE_CLUSTER_IP_RANGE
export FLANNEL_NET=${FLANNEL_NET:-172.16.0.0/16}

# Admission Controllers to invoke prior to persisting objects in cluster
export ADMISSION_CONTROL=NamespaceLifecycle,LimitRanger,ServiceAccount,ResourceQuota,DenyEscalatingExec,SecurityContextDeny

SERVICE_NODE_PORT_RANGE=${SERVICE_NODE_PORT_RANGE:-"30000-32767"}

# Optional: Enable node logging.
ENABLE_NODE_LOGGING=false
LOGGING_DESTINATION=${LOGGING_DESTINATION:-elasticsearch}

# Optional: When set to true, Elasticsearch and Kibana will be setup as part of the cluster bring up.
ENABLE_CLUSTER_LOGGING=false
ELASTICSEARCH_LOGGING_REPLICAS=${ELASTICSEARCH_LOGGING_REPLICAS:-1}

# Optional: When set to true, heapster, Influxdb and Grafana will be setup as part of the cluster bring up.
ENABLE_CLUSTER_MONITORING="${KUBE_ENABLE_CLUSTER_MONITORING:-true}"

# Extra options to set on the Docker command line.  This is useful for setting
# --insecure-registry for local registries.
DOCKER_OPTS=${DOCKER_OPTS:-""}

# Optional: Install cluster DNS.
ENABLE_CLUSTER_DNS="${KUBE_ENABLE_CLUSTER_DNS:-true}"
# DNS_SERVER_IP must be a IP in SERVICE_CLUSTER_IP_RANGE
DNS_SERVER_IP=${DNS_SERVER_IP:-"192.168.3.10"}
DNS_DOMAIN=${DNS_DOMAIN:-"cluster.local"}
DNS_REPLICAS=${DNS_REPLICAS:-1}

# Optional: Install Kubernetes UI
ENABLE_CLUSTER_UI="${KUBE_ENABLE_CLUSTER_UI:-true}"

# Optional: Enable setting flags for kube-apiserver to turn on behavior in active-dev
#RUNTIME_CONFIG=""

# Optional: Add http or https proxy when download easy-rsa.
# Add envitonment variable separated with blank space like "http_proxy=http://10.x.x.x:8080 https_proxy=https://10.x.x.x:8443"
PROXY_SETTING=${PROXY_SETTING:-""}

root@kube01:~/kubernetes-1.1.7/cluster/ubuntu#
```

For basics, we only changed the following lines from the default install

`export nodes=${nodes:-"capstone@169.55.21.75 capstone@169.44.62.101 capstone@169.44.62.99"}`

`role=${role:-"ai i i"}`

`export NUM_MINIONS=${NUM_MINIONS:-3}`

I haven't tested it, but the following line includes DenyEscalatingExec, which we have to remove later, it causes errors while trying to start the kube-api server, this is specific to Ubuntu that doesn't use it on v1.17, it might be best to just remove it here.

`export ADMISSION_CONTROL=NamespaceLifecycle,LimitRanger,ServiceAccount,ResourceQuota,DenyEscalatingExec,SecurityContextDeny`

You'll also want to configure your provider in 
`~/kubernetes-1.1.7/cluster/kube-env.sh`

`KUBERNETES_PROVIDER=${KUBERNETES_PROVIDER:-ubuntu}`

You'll need an ssh key for your root user

```
root@kube01:~/kubernetes/cluster# ssh-keygen -t rsa -b 4096 -C "carlinmische@gmail.com"
Generating public/private rsa key pair.
Enter file in which to save the key (/root/.ssh/id_rsa): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /root/.ssh/id_rsa.
Your public key has been saved in /root/.ssh/id_rsa.pub.
The key fingerprint is:
6d:9c:89:ab:09:29:18:12:b9:a1:cd:b1:8f:90:ad:2c carlinmische@gmail.com
...
root@kube01:~/kubernetes/cluster# 
```

If you're on v1.17, verify that the file `kubernetes/cluster/saltbase/salt/generate-cert/make-ca-cert.sh` exists, the entire saltbase directory was missing from the first official stable release download I clicked. Really. Believe me, I checked a few times.

Setup
----

After that, you're ready to bring up the cluster