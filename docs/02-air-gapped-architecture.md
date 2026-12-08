# 2. Air-Gapped Architecture

## 2.1 Introduction

The Newton EP deployment involved running Red Hat OpenShift within a restricted network environment. Since the cluster did not have direct access to external container registries, the required container images had to be made available through an internal registry.

The architecture separates the external image source from the restricted customer environment. Images are obtained from an external registry, mirrored into a local container registry, and then accessed by the disconnected OpenShift cluster.

This approach allows the cluster to use the required container images while maintaining the network restrictions of the environment.

## 2.2 Architecture Diagram

The following diagram illustrates the image-mirroring and disconnected cluster update workflow.

![Air-Gapped Image Mirroring Architecture](../images/architecture.jpeg)

The architecture can be divided into three main components:

1. External Red Hat container registry.
2. Image mirroring process across the restricted network boundary.
3. Internal container registry and disconnected OpenShift cluster.

## 2.3 External Image Source

The external image source shown in the architecture is the Red Hat Quay.io container registry.

This registry provides the container images required for OpenShift platform operations and updates.

Since the customer cluster operates within a restricted network, it cannot directly retrieve these images from the external registry.

The required images must therefore be obtained and prepared before they can be used inside the disconnected environment.

## 2.4 Image Mirroring Process

Image mirroring is the process of copying the required container images from an external registry into an internal registry.

In this deployment, an administrator is involved in preparing and mirroring the Red Hat-sourced update images into the local container registry.

The process can be understood as follows:

1. Required images are sourced from the external Red Hat registry.
2. An administrator prepares the images for transfer into the restricted environment.
3. The images are mirrored into the internal container registry.
4. The internal registry makes the mirrored images available to the disconnected OpenShift cluster.

The internal registry acts as the local image source for the cluster.

## 2.5 Internal Container Registry

The internal container registry is an important component of an air-gapped OpenShift deployment.

It stores the container images that have been mirrored from external sources. The disconnected cluster can retrieve these images from the internal registry without depending on direct connectivity to the public registry.

This provides a locally accessible source for the images required by the OpenShift environment.

The internal registry also supports the disconnected cluster update process illustrated in the architecture.

## 2.6 Disconnected OpenShift Cluster

The customer environment contains the disconnected OpenShift cluster.

The cluster uses the images available in the internal registry rather than retrieving them directly from external registries.

The OpenShift infrastructure includes different node roles:

- **Bootstrap Node:** Supports the initial installation and bootstrapping process.
- **Control Plane Nodes:** Manage the cluster and its control-plane services.
- **Worker Nodes:** Provide the resources for running containerized workloads.

The cluster is deployed within the restricted network and operates using the resources made available locally.

## 2.7 Disconnected Cluster Updates

One of the important purposes of the image-mirroring architecture is to support OpenShift updates in a disconnected environment.

In a connected environment, update images can be retrieved from external sources. However, this is not possible directly from the restricted customer network.

Instead, the required update images are mirrored into the internal registry.

The disconnected cluster can then access the local copies to perform updates without requiring direct access to the external Red Hat registry.

This process is represented by the local image copy and cluster update flow in the architecture diagram.

## 2.8 Importance of the Architecture

The architecture provides several important capabilities for a restricted OpenShift environment:

- **Reduced external dependency:** The cluster does not need direct access to public container registries.
- **Local image availability:** Required container images are stored within the customer environment.
- **Disconnected updates:** OpenShift updates can use images mirrored into the internal registry.
- **Network isolation:** The restricted customer network remains separated from external registry access.
- **Centralized image storage:** The internal registry provides a common source for mirrored container images.

## 2.9 Summary

The air-gapped architecture enables OpenShift to be deployed and maintained in an environment with restricted external connectivity.

The external Red Hat registry acts as the source of the required images, while the internal container registry provides locally available copies for the disconnected cluster.

Image mirroring therefore plays an important role in both the initial deployment and the ongoing maintenance of the OpenShift environment.

---

*Note: This document describes the high-level image-mirroring architecture. Customer-specific network topology, registry endpoints, and infrastructure configurations have been excluded.*
