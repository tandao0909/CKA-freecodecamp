## Persist kernel modules loading on reboot
First, we need to config the kernel module to load these 2 on reboot:
```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
```
- overlay is for overlay filesystem, allow a base read-only image, and a writeable image on top for fast and efficient start time in terms of disk space.
- br_netfilter allows bridge network traffic to be processed by iptables, which is required for kube-proxy to handle pod-to-pod and pod-to-service networking.

## Actually load the module now (only need 1 time, no need after reboot)

```bash
sudo modprobe overlay
sudo modprobe br_netfilter  
```

## Config the bridge parameter

We need to config the bridge behavior to route packets between nodes.

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
```

Then we need to actually apply the config (1 time only, no need after reboot)

```bash
sudo sysctl --system
```

## Install containerd

```bash
sudo apt-get update && sudo apt-get install -y containerd
```

## Config containerd to use systemd cgroup

```bash
sudo mkdir -p /etc/containerd

sudo containerd config default | sudo tee /etc/containerd/config.toml

sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

sudo systemctl restart containerd

sudo systemctl enable containerd
```