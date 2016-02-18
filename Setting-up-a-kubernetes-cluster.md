# Setting up a kubernetes cluster

We used three Ubuntu trusty vms with stable release v1.17

This guide assumes kernal parameters are configured; see https://github.com/Misch-/Kubernetes-Capstone/wiki/Installing-Kubernetes-Locally for reference. Procure yourself a few VMs that are all able to communicate and the following should go smooth.

Kubernetes has the idea of providers, which are basically the method you use to install the cluster. After downloading a release, you can see a list of current providers in the following directory;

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
 
We will be explaining an installation using ubuntu.

1. Download a stable release of kubernetes
2. Install docker on all nodes (docker-engine should be the name of the official package)
3. Edit your \<provider\>/config-default.sh file