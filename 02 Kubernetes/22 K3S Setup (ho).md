# K3S Setup - hands on
TIME: 15 min

[K3S homepage](https://k3s.io/)
K3S is a minimalistic Kubernetes distribution which moved all Kubernetes components into containers and reduced them to the absolute minimum. 

But in the end, K3S is a fully functioning Kubernetes distribution, which has its Target on lightweight setups like:
- Embedded Computers
- Closed Product shipping
- Secured Docker application deployments

## Reset LAB VM
Please reset your LAB VM to the minimal setup and start with the exercise below:

## Prepare the OS
```bash
# Update system
dnf -y upgrade

# Install essential tools
dnf -y install vim tar wget jq git bash-completion lsof curl

# Disable swap (required for Kubernetes)
sed -i '/swap/d' /etc/fstab
swapoff -a

# Configure firewall
dnf -y install firewalld
systemctl enable firewalld --now
firewall-cmd --permanent --zone=public --set-target=ACCEPT
firewall-cmd --zone=public --add-masquerade --permanent

# Open required ports for K3s
firewall-cmd --permanent --add-port=6443/tcp  # Kubernetes API server
firewall-cmd --permanent --add-port=10250/tcp # Kubelet API
firewall-cmd --permanent --add-port=8472/udp  # Flannel VXLAN
firewall-cmd --reload

# Reboot to ensure all changes take effect
reboot
```

## Install K3S
```bash
# Install K3s with default settings
curl -sfL https://get.k3s.io | sh

# Check service status
cat /etc/systemd/system/k3s.service
systemctl status k3s

# Set up kubectl for regular user (optional)
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
export KUBECONFIG=~/.kube/config

# Verify installation
kubectl get nodes
kubectl version --short

# Check all pods are running
kubectl get pods --all-namespaces

# Wait for all system pods to be ready
kubectl wait --for=condition=Ready pods --all --all-namespaces --timeout=300s
```

## Create Wildcard DNS for ingress routing
-   Create a CNAME
```
*.vm-name.domain.tld -> vm-name.domain.tld
```    
If you can't do so, you have to create entries in your hosts file for every application in the labs.
No problem, but not really nerdy! ;-/


## Install Helm
```bash
 curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | sh
 grep 'helm completion bash' $HOME/.bashrc || echo 'source <(helm completion bash)' >> $HOME/.bashrc
 grep KUBECONFIG $HOME/.bashrc || echo 'export KUBECONFIG=/etc/rancher/k3s/k3s.yaml' >> $HOME/.bashrc
```

## Prepare Bash environment
- Add this lines to your `$HOME/.bashrc`
```bash
source <(kubectl completion bash)

export PS1='### \D{%d.%m.%Y_%H:%M} \u@\e[1;32m\h\e[m:\w \e[1;33m✯ $(kubectl config view -o jsonpath="{.contexts[].context.namespace}")\e[m \n# '

genpasswd() {
   local l=$1
   [ "$l" == "" ] && l=16
   tr -dc A-Za-z0-9_=., < /dev/urandom | head -c ${l} | xargs 
}
```

# Get an overview
- view all the running pods
kubectl get pods --all-namespaces
```
NAMESPACE     NAME                                      READY   STATUS    RESTARTS   AGE
kube-system   coredns-7448499f4d-rn9hs                  1/1     Running   0          45m
kube-system   local-path-provisioner-5ff76fc89d-57nb8   1/1     Running   0          45m
kube-system   metrics-server-86cbb8457f-zzwgt           1/1     Running   0          45m
kube-system   svclb-traefik-28glk                       2/2     Running   0          45m
kube-system   traefik-97b44b794-6xng4                   1/1     Running   0          45m
```
Please discuss the components you see with your class.
<!--stackedit_data:
eyJoaXN0b3J5IjpbOTYxODM3MTYzXX0=
-->