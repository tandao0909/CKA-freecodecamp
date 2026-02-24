# Turn swap off, for better memory management

```bash
# 1 time command
sudo swapoff -a

# go in effect after reboot
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```