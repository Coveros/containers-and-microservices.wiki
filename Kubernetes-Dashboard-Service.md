# Kubernetes Dashboard Service

Simple NodePort service to expose the kubernetes dashboard. Can be accessed as

`https://yourIP:31009`

You need a token to login. Use this command (in a root shell (sudo bash)):

`token=$(microk8s.kubectl -n kube-system get secret | grep default-token | cut -d " " -f1); microk8s.kubectl -n kube-system describe secret $token`

## Port Forward

You can either deploy a NodePort service (snippet below), or just start a port-forward:

`microk8s kubectl port-forward -n kube-system service/kubernetes-dashboard 31009:443 --address 0.0.0.0
Then visit http://yourIP:31009`

**NOTE: THIS MIGHT NOT WORK IN CHROME DUE TO CERTIFICATE PROBLEM. TRY WITH FIREFOX.**