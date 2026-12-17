# Rancher Fleet Lab

Hands-on GitOps lab using Rancher Fleet to automate Kubernetes
application deployment, configuration management and continuous delivery.

This lab runs on the existing three-node RKE2 cluster built in my
[Rancher Lab](https://github.com/t-watts/rancher-lab).

## Environment

| Component | Configuration |
|---|---|
| Infrastructure | AWS EC2 |
| Operating System | Rocky Linux 9.9 |
| Kubernetes | RKE2 v1.34.13 |
| Rancher | v2.14.3 |
| Fleet | v0.15.4 |
| Workspace | fleet-local |
| Target Cluster | local |
| Application | NGINX |

## Repository Structure

```text
apps/
└── nginx/
    ├── deployment.yaml
    ├── service.yaml
    └── fleet.yaml
docs/
└── images/
```

## GitOps Deployment

Configured Fleet to monitor the main branch of this repository,
targeting the `apps/nginx` directory.

Deployed NGINX with two replicas and a ClusterIP service in the
`fleet-demo` namespace without manually applying application manifests.

![Initial deployment](docs/images/fleet-initial-deployment-01.png)

## Application Scaling

Updated the replica count from two to three in Git.
Fleet detected the commit and reconciled the deployment.

![Replica scaling](docs/images/fleet-replica-scaling-02.png)

## Drift Detection

Manually scaled the deployment outside of Git to introduce
configuration drift.

```bash
kubectl scale deployment nginx --replicas=1 -n fleet-demo
```

Fleet detected the discrepancy and reported the deployment as Modified.

![Drift detection](docs/images/fleet-drift-detection-03.png)

## Drift Correction

Enabled self-healing and forced drift correction on the Fleet GitRepo.

```yaml
correctDrift:
  enabled: true
  force: true
```

Fleet restored the deployment to the desired state of three replicas
without modifying the application manifests in Git.

![Drift correction](docs/images/fleet-drift-correction-04.png)

## Validation

- Application deployment through Git.
- Automated synchronization of Git changes.
- Configuration drift detection.
- Automated drift correction.
- GitRepo and Bundle status validation.

## Future Enhancements

- Helm chart deployments with custom values.
- Multi-cluster deployment targeting.
- Git-based application rollbacks.

## Related Projects

- [Rancher Lab](https://github.com/t-watts/rancher-lab)
- [AWS Infrastructure Lab](https://github.com/t-watts/tim-lab)
- [DevOps Toolkit](https://github.com/t-watts/devops-toolkit)
