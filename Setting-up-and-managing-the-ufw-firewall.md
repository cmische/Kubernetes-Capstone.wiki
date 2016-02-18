# iptables

iptables is a kernal module that manipulates incoming and outgoing connections, ufw is a frontend for iptables that aims to make the syntax less complicated for simple use cases. (UFW = uncomplicated firewall)

iptables has a filter table (default) a nat tables, and a mangle table

Our filter table sets up our firewall basically, kubernetes uses our nat tables to do some changing of destination ports and addresses to reach containers properly.

iptables tables can be viewed with the following command and switched

`iptables -L`

will list the default filter table

`iptables -t nat -L`

will list the nat table

`iptables -t nat -L -n`

will display ip addresses and ports instead of resolving host names automatically.

read `man iptables` for more help.

----

# UFW

UFW is the program we will use to manage our firewall, as it simplifies things a bit and enforces proper syntax.

`ufw status` will show you the current state of the firewall

`ufw disable` and `ufw enable` are used to disable and enable the firewall respectively

`ufw status verbose` will show you extended information and the default policy for Incoming, Outgoing, and Routed packets

`ufw allow <port>` is used to allow traffic on a port through the firewall

`ufw allow <address>` is used to allow all traffic from a source address

`ufw status numbered` will show you your firewall rules with corresponding numberes

`ufw delete <number>` with confirmation, will delete the corresponding firewall rule

`man ufw` for more information

Here's a sample output

```
root@kube01:~/kubernetes-1.1.7/cluster/ubuntu# ufw status
Status: active

To                         Action      From
--                         ------      ----
22                         ALLOW       Anywhere
Anywhere                   ALLOW       127.0.0.1
Anywhere                   ALLOW       169.55.21.75
Anywhere                   ALLOW       169.44.62.101
Anywhere                   ALLOW       169.44.62.99
80                         ALLOW       Anywhere
8080                       ALLOW       Anywhere
6443                       ALLOW       Anywhere
30000                      ALLOW       Anywhere
37000:54000/tcp            ALLOW       Anywhere
37000:54000/udp            ALLOW       Anywhere
6379                       ALLOW       Anywhere
30001                      ALLOW       Anywhere
22 (v6)                    ALLOW       Anywhere (v6)

root@kube01:~/kubernetes-1.1.7/cluster/ubuntu#
```

What our nat table looks like currently from a kubernetes install. UFW makes the filter table a freaking mess.

```
root@kube01:~# iptables -t nat -L -n
Chain PREROUTING (policy ACCEPT)
target     prot opt source               destination
KUBE-PORTALS-CONTAINER  all  --  0.0.0.0/0            0.0.0.0/0            /* handle ClusterIPs; NOTE: this must be before the NodePort rules */
KUBE-NODEPORT-CONTAINER  all  --  0.0.0.0/0            0.0.0.0/0            ADDRTYPE match dst-type LOCAL /* handle service NodePorts; NOTE: this must be the last rule in the chain */
DOCKER     all  --  0.0.0.0/0            0.0.0.0/0            ADDRTYPE match dst-type LOCAL

Chain INPUT (policy ACCEPT)
target     prot opt source               destination

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination
KUBE-PORTALS-HOST  all  --  0.0.0.0/0            0.0.0.0/0            /* handle ClusterIPs; NOTE: this must be before the NodePort rules */
KUBE-NODEPORT-HOST  all  --  0.0.0.0/0            0.0.0.0/0            ADDRTYPE match dst-type LOCAL /* handle service NodePorts; NOTE: this must be the last rule in the chain */
DOCKER     all  --  0.0.0.0/0           !127.0.0.0/8          ADDRTYPE match dst-type LOCAL

Chain POSTROUTING (policy ACCEPT)
target     prot opt source               destination
MASQUERADE  all  --  172.16.81.0/24       0.0.0.0/0

Chain DOCKER (2 references)
target     prot opt source               destination
RETURN     all  --  0.0.0.0/0            0.0.0.0/0

Chain KUBE-NODEPORT-CONTAINER (1 references)
target     prot opt source               destination
REDIRECT   tcp  --  0.0.0.0/0            0.0.0.0/0            /* default/frontend: */ tcp dpt:30000 redir ports 38261
REDIRECT   tcp  --  0.0.0.0/0            0.0.0.0/0            /* default/nginx: */ tcp dpt:30001 redir ports 60220

Chain KUBE-NODEPORT-HOST (1 references)
target     prot opt source               destination
DNAT       tcp  --  0.0.0.0/0            0.0.0.0/0            /* default/frontend: */ tcp dpt:30000 to:169.55.21.75:38261
DNAT       tcp  --  0.0.0.0/0            0.0.0.0/0            /* default/nginx: */ tcp dpt:30001 to:169.55.21.75:60220

Chain KUBE-PORTALS-CONTAINER (1 references)
target     prot opt source               destination
REDIRECT   tcp  --  0.0.0.0/0            192.168.3.12         /* default/redis-master: */ tcp dpt:6379 redir ports 50234
REDIRECT   tcp  --  0.0.0.0/0            192.168.3.98         /* default/redis-slave: */ tcp dpt:6379 redir ports 43971
REDIRECT   udp  --  0.0.0.0/0            192.168.3.10         /* kube-system/kube-dns:dns */ udp dpt:53 redir ports 50535
REDIRECT   tcp  --  0.0.0.0/0            192.168.3.10         /* kube-system/kube-dns:dns-tcp */ tcp dpt:53 redir ports 40767
REDIRECT   tcp  --  0.0.0.0/0            192.168.3.27         /* kube-system/kube-ui: */ tcp dpt:80 redir ports 37269
REDIRECT   tcp  --  0.0.0.0/0            192.168.3.1          /* default/kubernetes: */ tcp dpt:443 redir ports 40566
REDIRECT   tcp  --  0.0.0.0/0            192.168.3.99         /* default/frontend: */ tcp dpt:80 redir ports 38261
REDIRECT   tcp  --  0.0.0.0/0            192.168.3.106        /* default/nginx: */ tcp dpt:80 redir ports 60220

Chain KUBE-PORTALS-HOST (1 references)
target     prot opt source               destination
DNAT       tcp  --  0.0.0.0/0            192.168.3.12         /* default/redis-master: */ tcp dpt:6379 to:169.55.21.75:50234
DNAT       tcp  --  0.0.0.0/0            192.168.3.98         /* default/redis-slave: */ tcp dpt:6379 to:169.55.21.75:43971
DNAT       udp  --  0.0.0.0/0            192.168.3.10         /* kube-system/kube-dns:dns */ udp dpt:53 to:169.55.21.75:50535
DNAT       tcp  --  0.0.0.0/0            192.168.3.10         /* kube-system/kube-dns:dns-tcp */ tcp dpt:53 to:169.55.21.75:40767
DNAT       tcp  --  0.0.0.0/0            192.168.3.27         /* kube-system/kube-ui: */ tcp dpt:80 to:169.55.21.75:37269
DNAT       tcp  --  0.0.0.0/0            192.168.3.1          /* default/kubernetes: */ tcp dpt:443 to:169.55.21.75:40566
DNAT       tcp  --  0.0.0.0/0            192.168.3.99         /* default/frontend: */ tcp dpt:80 to:169.55.21.75:38261
DNAT       tcp  --  0.0.0.0/0            192.168.3.106        /* default/nginx: */ tcp dpt:80 to:169.55.21.75:60220
root@kube01:~#
```