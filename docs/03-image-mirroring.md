# 3. Container Image Mirroring

## 3.1 Introduction

Container image mirroring was one of the key activities involved in preparing the OpenShift environment for deployment within the restricted customer network.

In a standard OpenShift deployment, the platform retrieves the required container images from external registries. However, an air-gapped environment does not allow the cluster to directly access these external sources.

To overcome this limitation, the required images were mirrored into an internal container registry that was accessible within the customer environment.

This allowed the OpenShift deployment and subsequent cluster operations to use locally available images.

## 3.2 Why Is Image Mirroring Required?

OpenShift depends on container images for different platform components and services.

These images are required during activities such as:

- Initial OpenShift cluster deployment.
- Running platform components and services.
- Installing and managing Operators.
- Performing OpenShift version updates.

In a disconnected environment, the cluster cannot retrieve these images directly from public registries.

Therefore, image mirroring is required to make the necessary images available within the restricted network.

## 3.3 Image Mirroring Architecture

The image-mirroring process involves two main registry environments:

**External Registry**

The external source provides the required Red Hat container images. The architecture used in this project identifies Quay.io as the external container registry.

**Internal Registry**

The internal container registry stores locally mirrored copies of the required images. It is located within the restricted customer environment and provides image access to the disconnected OpenShift cluster.

The administrator prepares the required images and mirrors them into the internal registry.

## 3.4 Image Mirroring Workflow

The high-level workflow followed this sequence:

1. **Identify the required images**

   Determine the OpenShift release images and other required container images needed for the deployment and cluster operations.

2. **Obtain the images**

   Retrieve the required Red Hat-sourced images from their external registry sources.

3. **Prepare the images for the restricted environment**

   Prepare the required image copies so they can be transferred and made available within the disconnected network.

4. **Mirror images to the internal registry**

   Copy the required images into the internal container registry within the customer environment.

5. **Make images available to OpenShift**

   Configure the deployment and cluster environment to use the locally mirrored images.

6. **Use local images for updates**

   Make the required update images available through the internal registry so that the disconnected cluster can use them during update operations.

## 3.5 Internal Registry in a Disconnected Environment

The internal container registry acts as the central image source within the restricted network.

Its main responsibilities include:

- Storing mirrored OpenShift release images.
- Providing locally available container images.
- Supporting access to the images required by the disconnected cluster.
- Providing a source for locally available update images.

By using an internal registry, the cluster does not need to retrieve the required images directly from external registries.

## 3.6 OpenShift Updates Using Mirrored Images

Image mirroring is also important for maintaining an air-gapped OpenShift environment.

OpenShift updates require access to the relevant release images. Since the customer cluster cannot directly access the external Red Hat registry, the required update images must first be mirrored into the internal registry.

The disconnected cluster can then use the locally available update images.

This process allows cluster updates to be performed while maintaining the network restrictions of the customer environment.

## 3.7 Key Concepts

| Concept | Description |
|---|---|
| Container Image | A packaged application or platform component used to create containers |
| Container Registry | A service used to store and distribute container images |
| External Registry | The original source from which the required images are obtained |
| Internal Registry | The local registry that stores mirrored image copies |
| Image Mirroring | Copying container images from one registry to another |
| Release Image | An image containing the components associated with an OpenShift release |
| Disconnected Cluster | An OpenShift cluster operating without direct access to external registries |

## 3.8 Importance of Image Mirroring

Image mirroring is essential for operating OpenShift in an air-gapped environment.

It provides:

- **Local image availability:** Required images can be accessed from within the restricted network.
- **Reduced external dependency:** The cluster does not need direct access to public registries.
- **Deployment support:** Required images are available for the disconnected installation process.
- **Update support:** Mirrored release images can be used for cluster updates.
- **Controlled image distribution:** The internal registry provides a local source for the mirrored images.

## 3.9 Summary

Container image mirroring provides the foundation for deploying and maintaining OpenShift in a disconnected environment.

By transferring the required Red Hat-sourced images into an internal container registry, the customer environment can access the resources needed for deployment and updates without requiring direct external registry connectivity.

---

*Note: This document describes the image-mirroring workflow at a high level. Specific registry addresses, image references, credentials, mirror configuration files, and customer deployment commands have been excluded.*
