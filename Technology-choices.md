# On-prem or in the cloud?????

- study why we go on-prem?

# Operating system we will use?
- Debian ?
- ubuntu ?
- rocky ?
- a dedicated lightweight os oriented specifically for kubernetes ??

# kubernetes deployment method?
- kubeAdm
- rancher
- kubespray

# storage for the cluster
- block storage or file persona storage
- KubeFS ? (CNCF incubating state)
- ROOK ? (CNCF graduate)
- NFS shares ?
- Ceph cluster ?
- trueNAS for NFS ?

# Kubernetes networking = CNI cluster Network Interface
- Service mesh : ISTIO
- CNI: eBPF based with cilium ?
- reverse proxy which one?
- load balancer or not?
   - if not we stick with NodePort” and “externalIPs” 
   - if we choose for on-premise loadbalancer : MetalLB

# automatisation
- ansible 👍 
     - in container or in vm ?
- puppet ? really needed?
- learning helm charts

# Monitoring
- Prometheus 👍 
- optional grafana dashboard

# key management and key vault
- hashicorp vault ?
- SPIRE ??

# CI/CD pipeline
- argo CD
- github actions
