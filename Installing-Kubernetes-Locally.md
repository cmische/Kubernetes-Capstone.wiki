The kubernetes documentation worked perfect for me on my up-to-date Debian Jessie linux installation

http://kubernetes.io/v1.1/docs/getting-started-guides/docker.html#step-three-run-the-service-proxy

Just some small notes on bits that may not be covered there:

----

### Prerequisites ==

1.You need to have docker installed on one machine.

2.Your kernel should support memory and swap accounting. Ensure that the following configs are turned on in your linux kernel:
{{{
    CONFIG_RESOURCE_COUNTERS=y
    CONFIG_MEMCG=y
    CONFIG_MEMCG_SWAP=y
    CONFIG_MEMCG_SWAP_ENABLED=y
    CONFIG_MEMCG_KMEM=y
}}}
1.Enable the memory and swap accounting in the kernel, at boot, as command line parameters as follows:
{{{
    GRUB_CMDLINE_LINUX="cgroup_enable=memory swapaccount=1"
}}}

----

Just gonna go over quick how to verify those things, as after you get those, the install should work perfectly.

Found this page on stackoverflow: http://stackoverflow.com/questions/34478673/how-to-update-check-the-ubuntu-kernel-configuration

Which explains that kernal configuration options can be found in /boot/config-*  (where * represents any sequence of characters afterwords, a common representation)

The grub options can be found in /etc/default/grub

By changing the config options in both of these files accordingly and rebooting, you should be good to install kubernetes according to the documentation.

----

Added copy of current kubernetes docs to svn in the /docs directory. The document refered to is at /svn/docs/getting-started-guides/docker.md as well for installing a local docker cluster.
{{{
root@Shaggy:/home/carlin# kubectl get svc nginx
NAME      LABELS      SELECTOR    IP(S)        PORT(S)
nginx     run=nginx   run=nginx   10.0.0.122   80/TCP
}}}
All in all, I was able to access the web service by pointing my browser at the given url from within the network my server was on http://10.0.0.122:80/