# When internal RKE2 certificates renewall failed in `~/.kube/config`
```shell
# Back up the current configuration.
mv -v $HOME/.kube/config $HOME/.kube/config.bkp
# Generate the configuration file again:
$sudo cp -piv /etc/rancher/rke2/rke2.yaml $HOME/.kube/config
# Update the configuration file with the correct namespace:
rke2 certificate check --output table
kubectl cluster-info
openssl s_client -connect 127.0.0.1:6443 < /dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
kubectl config set-context --current --namespace=helium
kubectl get pods
```
See [VxRail: Kubectl Commands Return: You Must be Logged in to the Server Unauthorized | Dell US](https://www.dell.com/support/kbdoc/en-us/000212809/dell-vxrail-kubectl-commands-return-you-must-be-logged-in-to-the-server-unauthorized)
