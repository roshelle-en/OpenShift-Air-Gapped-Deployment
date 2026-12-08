# 1. Project Overview

## 1.1 Background

This project was undertaken during my internship at **MillenniumIT ESP (MIT)** as part of an enterprise infrastructure deployment for Newton EP, Singapore.

The project focused on deploying a Red Hat OpenShift Container Platform within an air-gapped environment. An air-gapped environment operates within a restricted network that does not have direct access to external resources such as public container registries.

OpenShift normally retrieves container images and other required resources from external registries during installation and operation. In a disconnected environment, these resources must first be made available locally.

Therefore, a major part of this deployment involved preparing the required images and mirroring them into an internal container registry that could be accessed by the OpenShift cluster.

## 1.2 What Is an Air-Gapped OpenShift Deployment?

An air-gapped OpenShift deployment is an installation of OpenShift in an environment where the cluster cannot directly communicate with external networks to retrieve the resources it requires.

In a conventional connected deployment, OpenShift can obtain container images from external registries. However, in a disconnected environment, the required images must be transferred into the restricted network and stored in an accessible internal registry.

This allows the cluster to retrieve the required images locally while maintaining the network restrictions of the environment.

The image-mirroring process is particularly important because OpenShift requires container images for its platform components, Operators, and updates.

## 1.3 Project Objectives

The main objectives of this project were:

1. Deploy a Red Hat OpenShift cluster within a restricted, air-gapped customer environment.
2. Prepare and mirror the required OpenShift release images and container images into an internal registry.
3. Deploy the OpenShift cluster using Red Hat CoreOS (RHCOS) infrastructure.
4. Establish the required bootstrap, control-plane, and worker node components.
5. Integrate MetalLB to provide load-balancing functionality.
6. Validate cluster operation through controlled node and router failure scenarios.
7. Support OpenShift updates using locally mirrored images.

## 1.4 Project Scope

The project covered several areas of enterprise infrastructure deployment.

| Area | Description |
|---|---|
| Air-gapped environment | Working within a restricted network without direct external registry access |
| Container image preparation | Obtaining and preparing the required images for disconnected deployment |
| Image mirroring | Mirroring images from external sources into an internal container registry |
| OpenShift deployment | Deploying the cluster using RHCOS-based nodes |
| Cluster architecture | Working with bootstrap, control-plane, and worker node roles |
| Load balancing | Using MetalLB within the OpenShift environment |
| Validation | Testing cluster behaviour under selected infrastructure failure scenarios |
| Cluster updates | Using locally mirrored images to support updates in the disconnected environment |

## 1.5 High-Level Deployment Workflow

The deployment can be understood through the following stages:

**Stage 1 – Image Preparation**

The required OpenShift release images and other container images are obtained from their external sources and prepared for use in the disconnected environment.

**Stage 2 – Image Mirroring**

The required images are mirrored into an internal container registry located within the restricted network.

**Stage 3 – OpenShift Installation**

The OpenShift cluster is deployed using the locally available resources. The deployment includes bootstrap, control-plane, and worker nodes running Red Hat CoreOS.

**Stage 4 – Networking and Load Balancing**

MetalLB is used to provide load-balancing functionality within the cluster environment.

**Stage 5 – Validation and Testing**

The deployed environment is tested through controlled node and router failure scenarios to examine its availability and resilience.

**Stage 6 – Disconnected Cluster Updates**

Locally mirrored update images are used to support cluster updates without requiring direct access to the external Red Hat registry.

## 1.6 Key Technical Concepts

The project involved working with several technologies and concepts:

- **Red Hat OpenShift:** An enterprise Kubernetes platform used to deploy and manage containerized workloads.
- **Kubernetes:** The container orchestration technology underlying OpenShift.
- **Red Hat CoreOS (RHCOS):** The operating system used by OpenShift cluster nodes.
- **Container Registry:** A service used to store and distribute container images.
- **Image Mirroring:** The process of copying container images from an external registry into an internal registry.
- **MetalLB:** A load-balancer implementation for environments where an external cloud load-balancing service is not available.
- **Air-Gapped Infrastructure:** An environment that operates within restricted network connectivity.

## 1.7 Project Outcome

The project provided practical exposure to deploying and working with an enterprise OpenShift environment in a disconnected network.

It covered the preparation of container images, internal registry usage, OpenShift cluster deployment, load-balancing integration, and validation of infrastructure resilience.

It also provided an opportunity to understand the additional planning and preparation required when deploying and maintaining container platforms in restricted enterprise environments.

---

*Note: Customer-specific infrastructure information and implementation configurations have been excluded from this documentation.*
