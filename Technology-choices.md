# On-prem or in the cloud??

- finding arguments why we made a decision for cloud or on-prem

## Operating system we will use?
- Debian 👍 
- ubuntu
- Rocky Linux
- OS specifically for Kubernetes like 'container linux' ?? -> better performance and lightweight but can add some complexity!

## kubernetes deployment method?
- kubeAdm <-
- rancher
- kubespray

## Storage for the cluster
- Block storage? object storage? or file persona storage?
- KubeFS ? (CNCF incubating state)
- ROOK ? (CNCF graduate)
- Ceph cluster ?
- MINio - object storage
- longhorn -> when using rancher
- trueNAS can deliver block, object and file storage (S3,block zfs, ,NFS,..).  <<<---

## Kubernetes networking = CNI cluster Network Interface
- CNI: cilium 👍 
- reverse proxy which one?
- load balancer or not?
   - if not we stick with NodePort” and “externalIPs” 
   - if we choose for on-premise loadbalancer : MetalLB

## automatisation
- ansible 👍 
     - in container or in vm ?
     - try to do as much automation as possible with ansible
     - install ansible AWX
- puppet -> only if we have the spare time to deploy it.

## Monitoring
- Prometheus 👍 
- network monitoring ....
- optional grafana dashboard
- alertmanager
- jeager
- new relic
- ELK stack

## key management and key vault
- hashicorp vault + terraform ?
- SPIRE ??
- azure vault
- google cloud key management service
- AWS key management service

## CI/CD pipeline
- argo CD
- github actions <--
- jenkins
- gitLab
- circleCI
