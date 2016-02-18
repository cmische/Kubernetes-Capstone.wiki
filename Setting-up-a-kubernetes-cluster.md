# Setting up a kubernetes cluster

We used three Ubuntu trusty vms with stable release v1.17

This guide assumes kernal parameters are configured; see https://github.com/Misch-/Kubernetes-Capstone/wiki/Installing-Kubernetes-Locally for reference. Procure yourself a few VMs that are all able to communicate and the following should go smooth.

Kubernetes has the idea of providers, which are basically the method you use to install the cluster. After downloading a release, you can see a list of current providers in the following directory;

    root@kube01:~/kubernetes-1.1.7/cluster# ls
    addons  common.sh    gke     kubectl.sh    kube-push.sh  libvirt-coreos  ovirt      saltbase             test-    network.sh  update-storage-objects.sh  vsphere
    aws     gce          images  kube-down.sh  kube-up.sh    mesos           rackspace  test-conformance.sh  test-smoke.sh    vagrant
    centos  get-kube.sh  juju    kube-env.sh   kube-util.sh  options.md      README.md  test-e2e.sh          ubuntu           validate-cluster.sh
    root@kube01:~/kubernetes-1.1.7/cluster# 