# OpenShift Air-Gapped Deployment – Newton EP, Singapore

## Project Overview

This project was undertaken during my internship at **MillenniumIT ESP (MIT)** as part of an enterprise infrastructure deployment for Newton EP, Singapore.

The project involved deploying a **Red Hat OpenShift Container Platform in an air-gapped environment**, where the customer environment operated within a restricted network without direct access to external container registries.

The deployment required preparing and mirroring the necessary OpenShift release images and container images into an internal container registry, followed by deploying the OpenShift cluster using the locally available resources.

The work also involved configuring supporting infrastructure components, including MetalLB, and carrying out validation activities to examine cluster availability and resilience under different failure scenarios.

This repository documents the overall deployment approach, technologies involved, architecture, and key technical concepts. Customer-specific configurations and implementation details have been intentionally excluded.

---

## Project Objectives

The main objectives of the project were to:

- Deploy a Red Hat OpenShift cluster within an air-gapped customer environment.
- Prepare the required OpenShift release images and container images for use in a disconnected network.
- Mirror externally sourced images into an internal container registry.
- Deploy the OpenShift infrastructure, including bootstrap, control-plane, and worker nodes running Red Hat CoreOS (RHCOS).
- Configure MetalLB to provide load-balancing capabilities within the cluster environment.
- Validate cluster functionality, availability, and resilience through controlled failure scenarios.
- Support cluster updates using locally mirrored images without requiring direct external registry access.

---

## Architecture

The following diagram illustrates the image-mirroring workflow used to support OpenShift deployment and updates in the restricted customer network.

![OpenShift Air-Gapped Image Mirroring Architecture](architecture.jpeg)

### Architecture Overview

The architecture consists of two main environments:

**1. External Red Hat Image Source**

- Red Hat-sourced container images are available through the Quay.io container registry.
- Required update images are obtained and prepared by an administrator.
- The images are mirrored for use within the disconnected environment.

**2. Restricted Customer Network**

- An internal container registry stores the mirrored images.
- The disconnected OpenShift cluster retrieves the required images from this local registry.
- Cluster updates can be performed using the locally available image copies.
- The restricted network boundary prevents the cluster from relying on direct external registry access.

This approach allows the OpenShift environment to operate and receive updates while maintaining the network restrictions required by the customer.

---

## Deployment Workflow

### 1. Preparation of the Air-Gapped Environment

The deployment required preparing the necessary resources for an OpenShift installation within a restricted network.

Unlike a standard connected deployment, the cluster could not directly retrieve its required images from external registries.

Therefore, the required images and supporting resources had to be prepared and made available within the customer environment.

### 2. Image Mirroring and Internal Registry

A key part of the deployment was preparing the container images required by OpenShift.

The image-mirroring workflow involved:

- Obtaining the required Red Hat-sourced images.
- Preparing local copies of the required images.
- Mirroring the images into an internal container registry.
- Making the mirrored images available to the disconnected OpenShift environment.

This provided the cluster with an internal source for the container images required during deployment and subsequent updates.

### 3. OpenShift Cluster Deployment

The OpenShift environment was deployed using Red Hat CoreOS (RHCOS) nodes.

The deployment involved the following node roles:

- **Bootstrap Node:** Used during the initial cluster installation process.
- **Control Plane Nodes:** Responsible for managing the cluster and its control-plane services.
- **Worker Nodes:** Provide the environment in which containerized applications and workloads run.

The cluster was brought up within the restricted network using the prepared deployment resources.

### 4. MetalLB Integration

MetalLB was used as part of the cluster networking infrastructure to provide load-balancing functionality.

It supports exposing services through external IP addresses in environments where a cloud-provider load balancer is not available.

Its integration formed part of the networking setup for the OpenShift environment.

### 5. Cluster Validation and Resilience Testing

Following deployment, validation activities were carried out to examine the cluster's operation and resilience.

Testing included controlled failure scenarios involving cluster nodes and routers.

These activities helped assess how the environment behaved when infrastructure components became unavailable and whether the cluster could continue operating under those conditions.

---

## Technologies and Components

| Technology / Component | Purpose |
|---|---|
| Red Hat OpenShift | Kubernetes-based container orchestration platform |
| Red Hat CoreOS (RHCOS) | Operating system used for OpenShift cluster nodes |
| Quay.io | External container image source |
| Internal Container Registry | Local storage for mirrored container images |
| MetalLB | Load-balancing functionality within the cluster |
| Kubernetes | Container orchestration technology underlying OpenShift |
| Air-Gapped Networking | Restricted network environment without direct external registry access |

---

## Key Areas of Learning

Through this project, I gained practical exposure to:

- Deploying OpenShift in an enterprise air-gapped environment.
- Understanding the differences between connected and disconnected OpenShift deployments.
- Container image mirroring and the role of internal registries.
- OpenShift cluster architecture and the responsibilities of bootstrap, control-plane, and worker nodes.
- Red Hat CoreOS and its role in OpenShift infrastructure.
- Load-balancing concepts and MetalLB integration.
- Cluster availability, failure scenarios, and infrastructure resilience.
- Working with enterprise infrastructure requirements and restricted customer environments.

---

## Repository Structure

```text
openshift-air-gapped-deployment/
│
├── README.md
│
├── images/
│   └── architecture.jpeg
│
├── docs/
│   ├── 01-project-overview.md
│   ├── 02-air-gapped-architecture.md
│   ├── 03-image-mirroring.md
│   ├── 04-openshift-deployment.md
│   ├── 05-metallb-integration.md
│   └── 06-cluster-validation.md
│
└── references/
    └── official-documentation.md
```

Additional documentation can be added to explain the concepts and deployment workflow without including confidential customer implementation details.

---

## References

- [Red Hat OpenShift Container Platform Documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/)
- [Red Hat OpenShift Disconnected Environments](https://docs.redhat.com/en/documentation/openshift_container_platform/)
- [MetalLB Documentation](https://metallb.io/)

---

## Confidentiality Notice

This repository is intended for educational and professional documentation purposes. It describes the project at a high level based on my internship experience.

Customer-specific network information, infrastructure configurations, credentials, internal endpoints, and other confidential implementation details have been excluded.
