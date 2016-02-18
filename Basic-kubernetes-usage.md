# Basic Kubernetes Usage

Kubernetes is mostly managed using the kubectl binary. If you don't have that command installed in your path, reference the installing kubernetes tutorial. [Setting up a kubernetes cluster](Setting up a kubernetes cluster)

### kubectl get

Fetches information.

Listing off some of the more obvious ones first

Some knowledge is required, visit http://kubernetes.io/v1.0/docs/user-guide/README.html for a concept guide. If you aren't sure what any of the following are, RTFM;

Terms:
Cluster, Node, Pod, Label, Selector, Replication Controller, Service, Volume, Namespace

```
root@kube01:~/kubernetes-1.1.7/cluster# kubectl get nodes
NAME            LABELS                                 STATUS
169.44.62.101   kubernetes.io/hostname=169.44.62.101   Ready
169.44.62.99    kubernetes.io/hostname=169.44.62.99    Ready
169.55.21.75    kubernetes.io/hostname=169.55.21.75    Ready
```

```
root@kube01:~/kubernetes-1.1.7/cluster# kubectl get service
NAME           LABELS                                    SELECTOR            IP(S)           PORT(S)
frontend       name=frontend                             name=frontend       192.168.3.99    80/TCP
kubernetes     component=apiserver,provider=kubernetes   <none>              192.168.3.1     443/TCP
nginx          name=nginx                                name=nginx          192.168.3.106   80/TCP
redis-master   name=redis-master                         name=redis-master   192.168.3.12    6379/TCP
redis-slave    name=redis-slave                          name=redis-slave    192.168.3.98    6379/TCP
```

```
root@kube01:~/kubernetes-1.1.7/cluster# kubectl get rc
CONTROLLER     CONTAINER(S)   IMAGE(S)                                 SELECTOR            REPLICAS
frontend       php-redis      gcr.io/google_samples/gb-frontend:v3     name=frontend       3
nginx          nginx          mischgasm/nginx:v5                       name=nginx          3
redis-master   master         redis                                    name=redis-master   1
redis-slave    worker         gcr.io/google_samples/gb-redisslave:v1   name=redis-slave    2
```

```
root@kube01:~/kubernetes-1.1.7/cluster# kubectl get pods
NAME                 READY     STATUS    RESTARTS   AGE
frontend-39xyg       1/1       Running   0          2d
frontend-3rtfm       1/1       Running   0          2d
frontend-yqk4t       1/1       Running   0          2d
nginx-04oil          1/1       Running   0          1d
nginx-9pd92          1/1       Running   0          1d
nginx-fmzh9          1/1       Running   0          1d
redis-master-kblc1   1/1       Running   1          4d
redis-slave-i7p5p    1/1       Running   0          4d
redis-slave-sqisd    1/1       Running   0          4d
```

```
root@kube01:~/kubernetes-1.1.7/cluster# kubectl describe pods/nginx-04oil
Name:                           nginx-04oil
Namespace:                      default
Image(s):                       mischgasm/nginx:v5
Node:                           169.44.62.101/169.44.62.101
Labels:                         name=nginx
Status:                         Running
Reason:
Message:
IP:                             172.16.56.5
Replication Controllers:        nginx (3/3 replicas created)
Containers:
  nginx:
    Image:              mischgasm/nginx:v5
    State:              Running
      Started:          Tue, 16 Feb 2016 00:33:24 -0600
    Ready:              True
    Restart Count:      0
Conditions:
  Type          Status
  Ready         True
No events.

root@kube01:~/kubernetes-1.1.7/cluster#
```

### kubectl \<create|delete>

create or destroy pods, services, replication controllers, and probably more

Parameters can be specified manually, but you are almost always better off creating a .yaml file that has a specification for the thing you want to create.

This is an example .yaml file for the guestbook example frontend

`~/kubernetes/examples/guestbook/`

```
apiVersion: v1
kind: ReplicationController
metadata:
  name: frontend
  labels:
    name: frontend
spec:
  replicas: 3
  selector:
    name: frontend
  template:
    metadata:
      labels:
        name: frontend
    spec:
      containers:
      - name: php-redis
        image: gcr.io/google_samples/gb-frontend:v3
        env:
        - name: GET_HOSTS_FROM
          #value: dns
          # If your cluster config does not include a dns service, then to
          # instead access environment variables to find service host
          # info, comment out the 'value: dns' line above, and uncomment the
          # line below.
          value: env
        ports:
        - containerPort: 80
```

This is an example showing the creation and deletion of this replication controller.

```
root@kube01:~/kubernetes-1.1.7/examples/guestbook# kubectl get pods
NAME                 READY     STATUS    RESTARTS   AGE
nginx-04oil          1/1       Running   0          1d
nginx-9pd92          1/1       Running   0          1d
nginx-fmzh9          1/1       Running   0          1d
redis-master-kblc1   1/1       Running   1          4d
redis-slave-i7p5p    1/1       Running   0          4d
redis-slave-sqisd    1/1       Running   0          4d
root@kube01:~/kubernetes-1.1.7/examples/guestbook# kubectl create -f frontend-controller.yaml
replicationcontrollers/frontend
root@kube01:~/kubernetes-1.1.7/examples/guestbook# kubectl get pods
NAME                 READY     STATUS    RESTARTS   AGE
frontend-673p9       0/1       Running   0          3s
frontend-knlrj       0/1       Running   0          3s
frontend-yqpvo       0/1       Running   0          3s
nginx-04oil          1/1       Running   0          1d
nginx-9pd92          1/1       Running   0          1d
nginx-fmzh9          1/1       Running   0          1d
redis-master-kblc1   1/1       Running   1          4d
redis-slave-i7p5p    1/1       Running   0          4d
redis-slave-sqisd    1/1       Running   0          4d
root@kube01:~/kubernetes-1.1.7/examples/guestbook# kubectl delete -f frontend-controller.yaml
replicationcontrollers/frontend
root@kube01:~/kubernetes-1.1.7/examples/guestbook# kubectl get pods
NAME                 READY     STATUS    RESTARTS   AGE
nginx-04oil          1/1       Running   0          1d
nginx-9pd92          1/1       Running   0          1d
nginx-fmzh9          1/1       Running   0          1d
redis-master-kblc1   1/1       Running   1          4d
redis-slave-i7p5p    1/1       Running   0          4d
redis-slave-sqisd    1/1       Running   0          4d
root@kube01:~/kubernetes-1.1.7/examples/guestbook#
```

This is an example service.yaml file from the guestbook service example

```
apiVersion: v1
kind: Service
metadata:
  name: frontend
  labels:
    name: frontend
spec:
  # if your cluster supports it, uncomment the following to automatically create
  # an external load-balanced IP for the frontend service.
  #type: LoadBalancer
  type: NodePort
  ports:
    # the port that this service should serve on
    - port: 80
      nodePort: 30000
  selector:
    name: frontend
```

The port on the service must match the containerPort on the replication controller. I also believe the containerPort must match the port the software in the container is actually serving on, so just changing the port in the replication controller will probably not work without adjusting the container image as well. (Not sure.)

We have three choices for networking our services,

**hostPort**: The simplest option; if the containers serving port is available on a node, it will put a copy of itself on the node and use the host networking. Only one container can exist on each node in this way for each port.


**NodePort**: Containers are created on ephermeral ports and an INCOMING connection to the NodePort is forwarded via a DNAT (Address:Port change from a specified incoming port)

**LoadBalancer**: Currently only supported on the Google Compute Cloud, automatically configures load balancing for containers for a service via an internal IP address that can be exposed. In this way services can lay on top of each other and form dependencies.

---

Unfortunately none of those networking choices really work out for running a local kubernetes cluster in any kind of production environment. Looking into putting HAProxy in the cluster as a container and implementing it as a load balancer.