# Enterprise Infrastructure Automation & DevOps Lab

A hands-on infrastructure engineering project focused on enterprise networking, network automation, cloud infrastructure, and DevOps practices.

## Project Objectives

- Design and simulate a multi-site enterprise network.
- Implement routing protocols such as OSPF.
- Automate network configuration using Python and Ansible.
- Provision cloud infrastructure using Terraform and Microsoft Azure.
- Build CI/CD pipelines with GitHub Actions.
- Deploy containerized applications using Docker and Kubernetes.
- Implement monitoring and observability.

## Technology Stack

Linux | Docker | Containerlab | FRRouting | Python | Ansible | Git | GitHub Actions | Terraform | Azure | Kubernetes | Prometheus | Grafana

## Project Phases

1. Network Infrastructure and Automation
2. Azure Infrastructure as Code
3. Docker and Kubernetes
4. CI/CD Automation
5. Monitoring and Observability

## Current Status

Phase 1: Network Infrastructure and Automation — In progress.

## Documentation

Architecture diagrams, configuration files, test results, and deployment instructions will be added as the project progresses.
----------------------------------------------------------------------

## Three-router network lab

- Set up Docker and Containerlab in Ubuntu on WSL2.
- Pulled the FRRouting image `quay.io/frrouting/frr:10.4.1`.
- Defined three routers and two inter-router links in
  [lab.clab.yml](network/topology/lab.clab.yml).

Deploy the lab from the repository root:

```bash
sudo containerlab deploy -t network/topology/lab.clab.yml
```

The three router containers were running, but their inter-router
interfaces were initially missing. A dry run identified both missing
links. Running the deployment again added them to the existing
containers. Interface checks confirmed that all four link endpoints
were present and up.

------------------------------------------------------------------------
