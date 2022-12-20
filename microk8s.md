<pre>
root@microk8s:~/microk8s# microk8s kubectl create deployment test-nginx --image=nginx
deployment.apps/test-nginx created
root@microk8s:~/microk8s# microk8s kubectl get pods -o wide
NAME                          READY   STATUS    RESTARTS   AGE   IP           NODE        NOMINATED NODE   READINESS GATES
test-nginx-5d84c8d9d4-b5z6h   1/1     Running   0          12s   10.1.222.7   microk8s1   <none>           <none>
root@microk8s:~/microk8s# k get node -o wide
NAME        STATUS   ROLES    AGE    VERSION   INTERNAL-IP    EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION      CONTAINER-RUNTIME
microk8s1   Ready    <none>   131m   v1.25.4   192.168.0.77   <none>        Ubuntu 22.04.1 LTS   5.15.0-46-generic   containerd://1.6.9
microk8s    Ready    <none>   12h    v1.25.4   192.168.0.75   <none>        Ubuntu 22.04.1 LTS   5.15.0-46-generic   containerd://1.6.9
root@microk8s:~/microk8s# microk8s kubectl exec test-nginx-7f4c594655-nh9mb -- env
Error from server (NotFound): pods "test-nginx-7f4c594655-nh9mb" not found
root@microk8s:~/microk8s# microk8s kubectl exec test-nginx-5d84c8d9d4-b5z6h -- env
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
HOSTNAME=test-nginx-5d84c8d9d4-b5z6h
NGINX_VERSION=1.23.3
NJS_VERSION=0.7.9
PKG_RELEASE=1~bullseye
KUBERNETES_PORT_443_TCP_PORT=443
KUBERNETES_PORT_443_TCP_ADDR=10.152.183.1
KUBERNETES_SERVICE_HOST=10.152.183.1
KUBERNETES_SERVICE_PORT=443
KUBERNETES_SERVICE_PORT_HTTPS=443
KUBERNETES_PORT=tcp://10.152.183.1:443
KUBERNETES_PORT_443_TCP=tcp://10.152.183.1:443
KUBERNETES_PORT_443_TCP_PROTO=tcp
HOME=/root
root@microk8s:~/microk8s# microk8s kubectl exec -it test-nginx-7f4c594655-nh9mb --bash
error: unknown flag: --bash
See 'kubectl exec --help' for usage.
root@microk8s:~/microk8s# microk8s kubectl exec -it test-nginx-7f4c594655-nh9mb -- bash
Error from server (NotFound): pods "test-nginx-7f4c594655-nh9mb" not found
root@microk8s:~/microk8s# k get pods
NAME                          READY   STATUS    RESTARTS   AGE
test-nginx-5d84c8d9d4-b5z6h   1/1     Running   0          95s

root@microk8s:~/microk8s# microk8s kubectl exec -it test-nginx-5d84c8d9d4-b5z6h -- bash
root@test-nginx-5d84c8d9d4-b5z6h:/# hostname
test-nginx-5d84c8d9d4-b5z6h
root@test-nginx-5d84c8d9d4-b5z6h:/# cat /etc/hosts
# Kubernetes-managed hosts file.
127.0.0.1       localhost
::1     localhost ip6-localhost ip6-loopback
fe00::0 ip6-localnet
fe00::0 ip6-mcastprefix
fe00::1 ip6-allnodes
fe00::2 ip6-allrouters
10.1.222.7      test-nginx-5d84c8d9d4-b5z6h
root@test-nginx-5d84c8d9d4-b5z6h:/# exit
exit
root@microk8s:~/microk8s# microk8s kubectl logs  test-nginx-5d84c8d9d4-b5z6h
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
2022/12/20 19:03:48 [notice] 1#1: using the "epoll" event method
2022/12/20 19:03:48 [notice] 1#1: nginx/1.23.3
2022/12/20 19:03:48 [notice] 1#1: built by gcc 10.2.1 20210110 (Debian 10.2.1-6)
2022/12/20 19:03:48 [notice] 1#1: OS: Linux 5.15.0-46-generic
2022/12/20 19:03:48 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 65536:65536
2022/12/20 19:03:48 [notice] 1#1: start worker processes
2022/12/20 19:03:48 [notice] 1#1: start worker process 29
2022/12/20 19:03:48 [notice] 1#1: start worker process 30
root@microk8s:~/microk8s# microk8s kubectl scale deployment test-nginx --replicas=5
deployment.apps/test-nginx scaled
root@microk8s:~/microk8s# k get pods -o wide
NAME                          READY   STATUS    RESTARTS   AGE     IP             NODE        NOMINATED NODE   READINESS GATES
test-nginx-5d84c8d9d4-b5z6h   1/1     Running   0          2m48s   10.1.222.7     microk8s1   <none>           <none>
test-nginx-5d84c8d9d4-q4rr6   1/1     Running   0          6s      10.1.222.8     microk8s1   <none>           <none>
test-nginx-5d84c8d9d4-v2km7   1/1     Running   0          6s      10.1.128.203   microk8s    <none>           <none>
test-nginx-5d84c8d9d4-7xjdr   1/1     Running   0          6s      10.1.222.9     microk8s1   <none>           <none>
test-nginx-5d84c8d9d4-r6xct   1/1     Running   0          6s      10.1.128.204   microk8s    <none>           <none>
root@microk8s:~/microk8s# microk8s kubectl expose deployment test-nginx --type="NodePort" --port 80
service/test-nginx exposed
root@microk8s:~/microk8s# k get pods -o wide
NAME                          READY   STATUS    RESTARTS   AGE     IP             NODE        NOMINATED NODE   READINESS GATES
test-nginx-5d84c8d9d4-b5z6h   1/1     Running   0          3m15s   10.1.222.7     microk8s1   <none>           <none>
test-nginx-5d84c8d9d4-q4rr6   1/1     Running   0          33s     10.1.222.8     microk8s1   <none>           <none>
test-nginx-5d84c8d9d4-v2km7   1/1     Running   0          33s     10.1.128.203   microk8s    <none>           <none>
test-nginx-5d84c8d9d4-7xjdr   1/1     Running   0          33s     10.1.222.9     microk8s1   <none>           <none>
test-nginx-5d84c8d9d4-r6xct   1/1     Running   0          33s     10.1.128.204   microk8s    <none>           <none>
root@microk8s:~/microk8s# k get svc -o wide
NAME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE   SELECTOR
kubernetes   ClusterIP   10.152.183.1     <none>        443/TCP        12h   <none>
test-nginx   NodePort    10.152.183.217   <none>        80:31233/TCP   13s   app=test-nginx
root@microk8s:~/microk8s# curl 10.152.183.217
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
root@microk8s:~/microk8s#
</pre>
