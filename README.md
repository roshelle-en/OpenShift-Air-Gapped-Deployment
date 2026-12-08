
# OpenShift Air-Gapped Deployment – Newton EP, Singapore

![Red Hat OpenShift](https://img.shields.io/badge/Red%20Hat-OpenShift-EE0000?logo=redhat&logoColor=white)
![Deployment](https://img.shields.io/badge/Deployment-Air--Gapped-blue)
![Platform](https://img.shields.io/badge/Platform-Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Load Balancing](https://img.shields.io/badge/Load%20Balancer-MetalLB-2E8B57)
![Environment](https://img.shields.io/badge/Environment-Enterprise-lightgrey)

## 1. Project Overview

This project documents an enterprise Red Hat OpenShift Container Platform (OCP) air-gapped deployment undertaken as part of my **Systems Engineer Internship at MillenniumIT ESP (MIT)** for **Newton EP, Singapore**.

The project involved deploying an OpenShift environment within a restricted network where the cluster could not directly access external container registries and online resources.

The deployment required preparing and mirroring the necessary OpenShift release images, Operator images, and container images into an internal registry before installing and configuring the cluster.

The environment included Red Hat Enterprise Linux CoreOS (RHCOS) nodes, an internal image registry, and MetalLB for load balancing. Deployment activities covered the bootstrap, control-plane, and worker nodes, followed by testing to assess cluster availability and resiliency.

This repository presents the architecture, deployment workflow, core technologies, configuration concepts, and validation activities involved in the project.

## 2. Project Objectives

The main objectives of the deployment were:

- Establish a Red Hat OpenShift environment within an air-gapped network.
- Prepare an internal image registry to host the required OpenShift release images, Operator images, and container images.
- Mirror the required installation content into the restricted environment.
- Deploy and configure RHCOS bootstrap, control-plane, and worker nodes.
- Establish the networking and load-balancing components required by the cluster.
- Integrate MetalLB to provide load-balancing capabilities for services.
- Verify cluster functionality and investigate availability under node and router failure scenarios.
- Establish a platform capable of hosting containerized workloads within the restricted network.

## 3. Architecture

The deployment followed an air-gapped architecture in which the required installation content was mirrored into an internal registry before being consumed by the OpenShift cluster.

The architecture involved the following major components:

- **Image Mirroring Environment:** Used to obtain and mirror the required OpenShift release images, Operator images, and container images.
- **Internal Image Registry:** Hosted the mirrored container images within the restricted network.
- **OpenShift Bootstrap Node:** Used during the initial cluster installation process to bring up the control plane.
- **Control Plane Nodes:** Hosted the core Kubernetes and OpenShift control-plane services.
- **Worker Nodes:** Provided the compute resources for running containerized workloads.
- **RHCOS:** Provided the operating system for the OpenShift nodes.
- **MetalLB:** Provided load-balancing functionality for services requiring externally accessible IP addresses.
- **Cluster Networking:** Enabled communication between the OpenShift nodes, services, and external network endpoints.

### Architecture Diagram

<!-- Save your architecture diagram as images/architecture.png -->

![OpenShift Air-Gapped Deployment Architecture](images/architecture.png)

*Figure 1: High-level architecture of the OpenShift air-gapped deployment.*

## 4. Air-Gapped Deployment Workflow

### 4.1. Preparing the Disconnected Environment

An air-gapped OpenShift deployment requires the installation content to be available within the restricted network before the cluster installation begins.

The preparation process involved:

- Identifying the OpenShift release images required for the deployment.
- Identifying the Operators and container images required by the environment.
- Preparing the internal registry to host the mirrored content.
- Mirroring the required release images, Operator images, and container images.
- Making the mirrored content accessible to the OpenShift installation environment.

This approach allows the cluster to obtain its required installation content from the internal registry rather than relying on direct access to external registries.

### 4.2. Internal Image Registry

The internal registry plays an important role in disconnected OpenShift deployments.

It provides a local source for the container images required during installation and subsequent cluster operations.

The registry is used to host:

- OpenShift release images.
- Operator catalog and Operator images.
- Additional container images required by the environment.

The registry configuration must allow the cluster to authenticate and retrieve the required images within the restricted network.

### 4.3. RHCOS Node Deployment

Red Hat Enterprise Linux CoreOS (RHCOS) is the operating system designed for OpenShift Container Platform nodes.

The deployment involved preparing and deploying the following node roles:

| Node | Responsibility |
|---|---|
| Bootstrap | Initializes the cluster and assists in bringing up the control plane. |
| Control Plane | Runs the core Kubernetes and OpenShift control-plane services. |
| Worker | Provides compute capacity for application workloads. |

The bootstrap, control-plane, and worker nodes were deployed as part of the cluster installation process.

### 4.4. OpenShift Cluster Initialization

Following the preparation of the disconnected environment and node deployment, the OpenShift installation process brought up the cluster components.

The installation workflow involved:

- Preparing the required installation configuration.
- Ensuring the nodes could access the required installation resources.
- Initializing the cluster through the bootstrap process.
- Bringing up the control-plane services.
- Joining the worker nodes to the cluster.
- Verifying that the cluster components became operational.

## 5. MetalLB – Load Balancing

MetalLB was included in the deployment to provide load-balancing functionality within the OpenShift environment.

In environments where an external load-balancing implementation is not otherwise available for Kubernetes `LoadBalancer` services, MetalLB can provide service IP allocation and advertise those addresses over the network.

The MetalLB implementation is an important part of the cluster networking architecture.

Key concepts associated with the integration include:

- **MetalLB Operator:** Manages the MetalLB components within OpenShift.
- **IPAddressPool:** Defines the IP addresses available for allocation to services.
- **L2Advertisement:** Advertises allocated service addresses using Layer 2 networking.
- **BGPAdvertisement:** Advertises service addresses using Border Gateway Protocol (BGP).
- **LoadBalancer Services:** Allow services to receive externally accessible IP addresses.

The exact advertisement mode and IP address pool configuration used in this environment should be documented alongside the deployment-specific configuration.

Official documentation:  
[Red Hat OpenShift – Load Balancing with MetalLB](https://docs.redhat.com/en/documentation/openshift_container_platform/4.16/html/networking/load-balancing-with-metallb)

## 6. High Availability and Resiliency Testing

Following deployment, testing was carried out to assess the availability and resiliency of the OpenShift environment.

The testing included node and router failure scenarios to observe cluster behaviour when infrastructure components became unavailable.

The main testing areas included:

- Node failure scenarios.
- Router failure scenarios.
- Cluster availability following infrastructure failures.
- Behaviour of the OpenShift environment during component failures.
- Verification of cluster recovery and service availability.

These tests provided practical exposure to the behaviour of an enterprise OpenShift environment under infrastructure failure conditions.

## 7. Technologies and Components

| Category | Technologies |
|---|---|
| Container Platform | Red Hat OpenShift Container Platform |
| Container Orchestration | Kubernetes |
| Operating System | Red Hat Enterprise Linux CoreOS (RHCOS) |
| Image Management | OpenShift release image mirroring |
| Container Registry | Internal / Mirrored Registry |
| Operator Management | OpenShift Operators |
| Load Balancing | MetalLB |
| Networking | OpenShift Cluster Networking |
| Infrastructure | Bootstrap, Control Plane and Worker Nodes |

## 8. Key Technical Areas

This project provided practical exposure to several areas of enterprise infrastructure engineering:

- Disconnected and air-gapped OpenShift deployments.
- Container image mirroring and internal registry management.
- OpenShift installation and cluster initialization.
- RHCOS node deployment and cluster architecture.
- Kubernetes and OpenShift cluster administration.
- Operator and container image management.
- MetalLB-based service load balancing.
- Infrastructure availability and resiliency testing.
- Troubleshooting distributed container platform environments.

## 9. Repository Structure

The repository is organized to separate architecture documentation, deployment procedures, configuration examples, and validation activities.

```text
openshift-air-gapped-deployment/
│
├── README.md
│
├── images/
│   └── architecture.png
│
├── docs/
│   ├── 01-project-overview.md
│   ├── 02-air-gapped-architecture.md
│   ├── 03-image-mirroring.md
│   ├── 04-internal-registry.md
│   ├── 05-rhcos-node-deployment.md
│   ├── 06-openshift-installation.md
│   ├── 07-metallb-load-balancing.md
│   ├── 08-high-availability-testing.md
│   └── 09-troubleshooting.md
│
├── configurations/
│   └── README.md
│
└── references/
    └── official-documentation.md
```

Additional documentation and sanitized configuration examples will be added as the repository is developed.

## 10. Official Documentation and References

The following official resources provide further information about the technologies and deployment concepts covered in this project.

### Red Hat OpenShift

- [OpenShift Container Platform Documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/)
- [Installing OpenShift on a Restricted Network](https://docs.redhat.com/en/documentation/openshift_container_platform/4.14/html/installing_on_bare_metal/installing-restricted-networks-bare-metal)
- [User-Provisioned Infrastructure on Bare Metal](https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/installing_on_bare_metal/user-provisioned-infrastructure)
- [Disconnected Installation and Image Mirroring](https://docs.redhat.com/en/documentation/openshift_container_platform/4.16/html/disconnected_environments/index)

### MetalLB

- [OpenShift – Load Balancing with MetalLB](https://docs.redhat.com/en/documentation/openshift_container_platform/4.16/html/networking/load-balancing-with-metallb)
- [MetalLB Official Documentation](https://metallb.io/)

### Kubernetes

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)

### Red Hat Enterprise Linux CoreOS

- [Red Hat Enterprise Linux CoreOS Documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/)

## 11. Project Context

This deployment was undertaken as part of my industrial training at **MillenniumIT ESP (MIT)**.

The project provided practical exposure to enterprise container platform deployment, disconnected infrastructure environments, cluster architecture, networking, load balancing, and infrastructure resiliency.

The repository is intended as a technical record of the project, its architecture, the technologies involved, and the concepts applied during the deployment.

---

**Note:** This repository is an independently maintained technical documentation of an internship project. It does not contain proprietary customer configurations, credentials, internal IP addresses, certificates, or confidential infrastructure information.
