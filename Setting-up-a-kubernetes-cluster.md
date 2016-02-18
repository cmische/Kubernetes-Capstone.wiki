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

```
root@kube01:~/kubernetes-1.1.7/cluster# ./kube-up.sh 
... Starting cluster using provider: ubuntu
... calling verify-prereqs
Identity added: /root/.ssh/id_rsa (/root/.ssh/id_rsa)
... calling kube-up
No local binaries for kube-up, downloading... 
~/kubernetes-1.1.7/cluster/ubuntu ~/kubernetes-1.1.7/cluster
Prepare flannel 0.4.0 release ...
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   608    0   608    0     0   3629      0 --:--:-- --:--:-- --:--:--  3640
100 2393k  100 2393k    0     0  2311k      0  0:00:01  0:00:01 --:--:-- 3616k
Prepare etcd 2.0.12 release ...
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   607    0   607    0     0   3569      0 --:--:-- --:--:-- --:--:--  3570
100 3713k  100 3713k    0     0   551k      0  0:00:06  0:00:06 --:--:--  917k
Prepare kubernetes 1.0.3 release ...
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   149    0   149    0     0    878      0 --:--:-- --:--:-- --:--:--   881
  0     0    0   593    0     0   2620      0 --:--:-- --:--:-- --:--:--  2620
100  116M  100  116M    0     0  26.4M      0  0:00:04  0:00:04 --:--:-- 28.1M
~/kubernetes-1.1.7/cluster/ubuntu/kubernetes/server ~/kubernetes-1.1.7/cluster/ubuntu ~/kubernetes-1.1.7/cluster
~/kubernetes-1.1.7/cluster/ubuntu ~/kubernetes-1.1.7/cluster
Done! All your commands locate in kubernetes/cluster/ubuntu/binaries dir
~/kubernetes-1.1.7/cluster
Deploying master and node on machine 169.55.21.75

Password: 
Password: 
make-ca-cert.sh                                                                                                 100% 3270     3.2KB/s   00:00    
config-default.sh                                                                                               100% 3281     3.2KB/s   00:00    
util.sh                                                                                                         100%   19KB  19.4KB/s   00:00    
kube-proxy.conf                                                                                                 100%  684     0.7KB/s   00:00    
kubelet.conf                                                                                                    100%  644     0.6KB/s   00:00    
flanneld.conf                                                                                                   100%  577     0.6KB/s   00:00    
kubelet                                                                                                         100% 2155     2.1KB/s   00:00    
kube-proxy                                                                                                      100% 2230     2.2KB/s   00:00    
flanneld                                                                                                        100% 2131     2.1KB/s   00:00    
kube-scheduler.conf                                                                                             100%  674     0.7KB/s   00:00    
kube-controller-manager.conf                                                                                    100%  744     0.7KB/s   00:00    
etcd.conf                                                                                                       100%  664     0.7KB/s   00:00    
flanneld.conf                                                                                                   100%  568     0.6KB/s   00:00    
kube-apiserver.conf                                                                                             100%  674     0.7KB/s   00:00    
etcd                                                                                                            100% 2073     2.0KB/s   00:00    
kube-controller-manager                                                                                         100% 2672     2.6KB/s   00:00    
flanneld                                                                                                        100% 2131     2.1KB/s   00:00    
kube-scheduler                                                                                                  100% 2360     2.3KB/s   00:00    
kube-apiserver                                                                                                  100% 2358     2.3KB/s   00:00    
reconfDocker.sh                                                                                                 100% 1759     1.7KB/s   00:00    
etcd                                                                                                            100% 6494KB   6.3MB/s   00:00    
etcdctl                                                                                                         100% 6041KB   5.9MB/s   00:00    
kube-controller-manager                                                                                         100%   32MB  31.7MB/s   00:00    
flanneld                                                                                                        100% 8695KB   8.5MB/s   00:00    
kube-scheduler                                                                                                  100%   17MB  17.1MB/s   00:01    
kube-apiserver                                                                                                  100%   38MB  38.0MB/s   00:00    
kubelet                                                                                                         100%   34MB  34.0MB/s   00:00    
kube-proxy                                                                                                      100%   17MB  16.9MB/s   00:00    
flanneld                                                                                                        100% 8695KB   8.5MB/s   00:00    
Password: 
[sudo] password to start master: 
etcd start/running, process 24417
Connection to 169.55.21.75 closed.
Deploying node on machine 169.44.62.101

Password: 
Password: 
config-default.sh                                                                                               100% 3281     3.2KB/s   00:00    
util.sh                                                                                                         100%   19KB  19.4KB/s   00:00    
reconfDocker.sh                                                                                                 100% 1759     1.7KB/s   00:00    
kube-proxy.conf                                                                                                 100%  684     0.7KB/s   00:00    
kubelet.conf                                                                                                    100%  644     0.6KB/s   00:00    
flanneld.conf                                                                                                   100%  577     0.6KB/s   00:00    
kubelet                                                                                                         100% 2155     2.1KB/s   00:00    
kube-proxy                                                                                                      100% 2230     2.2KB/s   00:00    
flanneld                                                                                                        100% 2131     2.1KB/s   00:00    
kubelet                                                                                                         100%   34MB  17.0MB/s   00:02    
kube-proxy                                                                                                      100%   17MB  16.9MB/s   00:01    
flanneld                                                                                                        100% 8695KB   8.5MB/s   00:01    
Password: 
[sudo] password to start node: 
flanneld start/running, process 12277
Connection to 169.44.62.101 closed.
Deploying node on machine 169.44.62.99

Password: 
Password: 
config-default.sh                                                                                               100% 3281     3.2KB/s   00:00    
util.sh                                                                                                         100%   19KB  19.4KB/s   00:00    
reconfDocker.sh                                                                                                 100% 1759     1.7KB/s   00:00    
kube-proxy.conf                                                                                                 100%  684     0.7KB/s   00:00    
kubelet.conf                                                                                                    100%  644     0.6KB/s   00:00    
flanneld.conf                                                                                                   100%  577     0.6KB/s   00:00    
kubelet                                                                                                         100% 2155     2.1KB/s   00:00    
kube-proxy                                                                                                      100% 2230     2.2KB/s   00:00    
flanneld                                                                                                        100% 2131     2.1KB/s   00:00    
kubelet                                                                                                         100%   34MB  17.0MB/s   00:02    
kube-proxy                                                                                                      100%   17MB  16.9MB/s   00:01    
flanneld                                                                                                        100% 8695KB   8.5MB/s   00:01    
Password: 
[sudo] password to start node: 
flanneld start/running, process 15964
Connection to 169.44.62.99 closed.
Validating masterPassword: 
Password: 
Password: 

Validating capstone@169.55.21.75Password: 
Password: 
Password: 

Validating capstone@169.44.62.101Password: 
Password: 
Password: 

Validating capstone@169.44.62.99Password: 
Password: 
Password: 


Kubernetes cluster is running.  The master is running at:

  http://169.55.21.75:8080

Using master 169.55.21.75
It looks as if you don't have a compiled kubectl binary

If you are running from a clone of the git repo, please run
'./build/run.sh hack/build-cross.sh'. Note that this requires having
Docker installed.

If you are running from a binary release tarball, something is wrong. 
Look at http://kubernetes.io/ for information on how to contact the 
development team for help.
root@kube01:~/kubernetes-1.1.7/cluster# 
```

You'll probably want to copy `/kubernetes/cluster/ubuntu/binaries/kubectl` into your local path somewhere like `/usr/bin/` so that you can use kubectl commands without having to provide the absolute path to the binary.

Troubleshooting
----

### kubectl not found

If you continue getting the following error still

```
It looks as if you don't have a compiled kubectl binary

If you are running from a clone of the git repo, please run
'./build/run.sh hack/build-cross.sh'. Note that this requires having
Docker installed.

If you are running from a binary release tarball, something is wrong. 
Look at http://kubernetes.io/ for information on how to contact the 
development team for help.
```

you can append this last location line to `~/kubernetes/cluster/kubectl.sh` then it should be able to locate the binary properly

```
locations=(
    "${KUBE_ROOT}/_output/dockerized/bin/${host_os}/${host_arch}/kubectl"
    "${KUBE_ROOT}/_output/local/bin/${host_os}/${host_arch}/kubectl"
    "${KUBE_ROOT}/platforms/${host_os}/${host_arch}/kubectl"
    "${KUBE_ROOT}/cluster/ubuntu/binaries/kubectl"
  )
```

### no connection to api server on ubuntu 

(kube-api fails to start)

check to make sure `DenyEscalatingExec` plugin isn't configured to start in `/etc/default/kube-apiserver`
Try removing it if you find it there. This plugin doesn't work in Ubuntu, at least in v1.17

Additional info
----

DNS and a graphical kubernetes UI server can be deployed by running 
`~/kubernetes-1.1.7/cluster/<provider>/deployAddons.sh`

The default way to access the UI is on your master with port 8080 `http://169.55.21.75:8080/ui`