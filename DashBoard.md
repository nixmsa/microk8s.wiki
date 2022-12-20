<pre>

<html>
</head>
<body>
<h1>Dashboard</h1>

</body>
</html>

dashboard

root@microk8s:~# microk8s enable dashboard dns
Infer repository core for addon dashboard
Infer repository core for addon dns
Enabling Kubernetes Dashboard
Infer repository core for addon metrics-server
Enabling Metrics-Server
serviceaccount/metrics-server created
clusterrole.rbac.authorization.k8s.io/system:aggregated-metrics-reader created
clusterrole.rbac.authorization.k8s.io/system:metrics-server created
rolebinding.rbac.authorization.k8s.io/metrics-server-auth-reader created
clusterrolebinding.rbac.authorization.k8s.io/metrics-server:system:auth-delegator created
clusterrolebinding.rbac.authorization.k8s.io/system:metrics-server created
service/metrics-server created
deployment.apps/metrics-server created
apiservice.apiregistration.k8s.io/v1beta1.metrics.k8s.io created
clusterrolebinding.rbac.authorization.k8s.io/microk8s-admin created
Adding argument --authentication-token-webhook to nodes.
Restarting nodes.
Metrics-Server is enabled
Applying manifest
serviceaccount/kubernetes-dashboard created
service/kubernetes-dashboard created
secret/kubernetes-dashboard-certs created
secret/kubernetes-dashboard-csrf created
secret/kubernetes-dashboard-key-holder created
configmap/kubernetes-dashboard-settings created
role.rbac.authorization.k8s.io/kubernetes-dashboard created
clusterrole.rbac.authorization.k8s.io/kubernetes-dashboard created
rolebinding.rbac.authorization.k8s.io/kubernetes-dashboard created
clusterrolebinding.rbac.authorization.k8s.io/kubernetes-dashboard created
deployment.apps/kubernetes-dashboard created
service/dashboard-metrics-scraper created
deployment.apps/dashboard-metrics-scraper created
secret/microk8s-dashboard-token created

If RBAC is not enabled access the dashboard using the token retrieved with:

microk8s kubectl describe secret -n kube-system microk8s-dashboard-token

Use this token in the https login UI of the kubernetes-dashboard service.

In an RBAC enabled setup (microk8s enable RBAC) you need to create a user with restricted
permissions as shown in:
https://github.com/kubernetes/dashboard/blob/master/docs/user/access-control/creating-sample-user.md

Enabling DNS
Applying manifest
serviceaccount/coredns created
configmap/coredns created
deployment.apps/coredns created
service/kube-dns created
clusterrole.rbac.authorization.k8s.io/coredns created
clusterrolebinding.rbac.authorization.k8s.io/coredns created
Restarting kubelet
Adding argument --cluster-domain to nodes.
Adding argument --cluster-dns to nodes.
Restarting nodes.
DNS is enabled
root@microk8s:~#

root@microk8s:~# microk8s kubectl get services -n kube-system
NAME                        TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)                  AGE
metrics-server              ClusterIP   10.152.183.216   <none>        443/TCP                  75s
kubernetes-dashboard        ClusterIP   10.152.183.115   <none>        443/TCP                  60s
dashboard-metrics-scraper   ClusterIP   10.152.183.200   <none>        8000/TCP                 60s
kube-dns                    ClusterIP   10.152.183.10    <none>        53/UDP,53/TCP,9153/TCP   59s
root@microk8s:~#


root@microk8s:~#  microk8s config | grep token
    token: citURVhWSDF3eW12amw2ZCtacjAwWFlRLzNqcTJHcGFVWHk1clZXTlFuYz0K
root@microk8s:~#


##
 	Enable Dashboard add-on on primary Node. 
https://192.168.0.75:10443/#/pod?namespace=default

root@microk8s:~#  microk8s config | grep token
    token: citURVhWSDF3eW12amw2ZCtacjAwWFlRLzNqcTJHcGFVWHk1clZXTlFuYz0K
root@microk8s:~# microk8s kubectl port-forward -n kube-system service/kubernetes-dashboard --address 0.0.0.0 10443:443
Forwarding from 0.0.0.0:10443 -> 8443
Handling connection for 10443
E1220 20:25:36.886331   31136 portforward.go:391] error copying from local connection to remote stream: read tcp4 192.168.0.75:10443->192.168.0.52:55698: read: connection reset by peer
Handling connection for 10443
citURVhWSDF3eW12amw2ZCtacjAwWFlRLzNqcTJHcGFVWHk1clZXTlFuYz0K
</pre>





