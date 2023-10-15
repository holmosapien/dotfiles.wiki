First stop all running containers.

```
$ kubectl get deployments | awk '{print $1}' | xargs kubectl scale deployment --replicas=0
```

Find the latest version of `kubeadm`.

```
$ apt-cache show kubeadm | grep Version | awk '{print $2}' | head
```

Remove the version hold on the `kubeadm` package and upgrade.

```
$ sudo apt-mark unhold kubeadm
$ sudo apt-get install kubeadm=<version>
```

Verify the version and generate an upgrade plan.

```
$ kubeadm version
$ sudo kubeadm upgrade plan
$ sudo kubeadm upgrade apply <version>
```

Find the latest versions of `kubelet` and `kubectl`.

```
$ apt-cache show kubelet | grep Version | awk '{print $2}' | head
$ apt-cache show kubectl | grep Version | awk '{print $2}' | head
```

Remove the holds on `kubelet` and `kubectl` packages and upgrade.

```
$ sudo apt-mark unhold kubelet kubectl
$ sudo apt-get install kubelet=<version> kubectl=<version>
```

Hold all of the packages at the new version.

```
$ sudo apt-mark hold kubeadm kubelet kubectl
```