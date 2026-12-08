# 4. OpenShift Cluster Deployment

## 4.1 Introduction

A major part of the project involved deploying a Red Hat OpenShift cluster within the customer's air-gapped environment.

The deployment used **Red Hat CoreOS (RHCOS)** as the operating system for the OpenShift cluster nodes.

The cluster infrastructure consisted of three main node roles:

- Bootstrap node
- Control-plane nodes
- Worker nodes

Since the environment was disconnected from external networks, the deployment relied on the resources and container images prepared and made available within the internal environment.

## 4.2 OpenShift Cluster Architecture

An OpenShift cluster is made up of multiple nodes that work together to provide a platform for running and managing containerized applications.

Each node has a specific responsibility within the cluster.

### Bootstrap Node

The bootstrap node is used during the initial OpenShift installation process.

Its main purpose is to help establish the initial control-plane environment and support the cluster bootstrapping process.

The bootstrap node is temporary and is no longer required once the installation has completed successfully.

### Control-Plane Nodes

Control-plane nodes are responsible for managing the OpenShift cluster.

They host the components responsible for cluster management, configuration, scheduling, and maintaining the desired state of the environment.

Their responsibilities include:

- Managing cluster resources.
- Maintaining the cluster's desired state.
- Coordinating workload scheduling.
- Providing the Kubernetes API through which the cluster is managed.
- Supporting the operation of OpenShift platform services.

Multiple control-plane nodes can be used to provide high availability.

### Worker Nodes

Worker nodes provide the compute resources required to run containerized applications and workloads.

They are managed by the control plane and execute the workloads scheduled onto them.

Their responsibilities include:

- Running application containers.
- Providing compute and memory resources.
- Running workload-related Kubernetes components.
- Communicating with the control plane to maintain the desired cluster state.

## 4.3 Red Hat CoreOS (RHCOS)

Red Hat CoreOS is the operating system designed for Red Hat OpenShift cluster nodes.

Unlike a general-purpose Linux installation, RHCOS is specifically designed to work as part of an OpenShift environment.

Some important characteristics include:

- Designed for containerized workloads.
- Integrated with the OpenShift platform.
- Uses an image-based operating system management approach.
- Supports consistent operating system configuration across cluster nodes.
- Managed through OpenShift mechanisms such as Machine Config Operator.

RHCOS provides the operating system foundation for the bootstrap, control-plane, and worker nodes.

## 4.4 Deployment in an Air-Gapped Environment

Deploying OpenShift in a disconnected environment requires additional preparation compared with a standard connected installation.

The cluster cannot directly retrieve the required container images from external registries.

Therefore, the required images must first be mirrored into an internal container registry.

The deployment process can be understood through the following stages:

**1. Infrastructure Preparation**

Prepare the infrastructure and resources required for the OpenShift nodes within the restricted environment.

**2. Image Availability**

Ensure that the required OpenShift release images and other necessary container images are available through the internal registry.

**3. Bootstrap Initialization**

Start the bootstrap process to establish the initial cluster control-plane environment.

**4. Control-Plane Deployment**

Bring up the control-plane nodes and establish the services required to manage the cluster.

**5. Worker Node Deployment**

Join the worker nodes to the cluster so that they can provide resources for running containerized workloads.

**6. Cluster Validation**

Verify that the cluster components are operational and that the environment is functioning as expected.

## 4.5 Understanding the Relationship Between the Nodes

The three node roles work together to establish the OpenShift environment.

| Node | Main Responsibility |
|---|---|
| Bootstrap | Supports the initial cluster installation |
| Control Plane | Manages and coordinates the cluster |
| Worker | Runs application workloads |

During installation, the bootstrap node helps establish the control plane. Once the control plane is operational and installation is complete, the bootstrap node is no longer required.

The control plane then manages the worker nodes and coordinates the workloads running across the cluster.

## 4.6 Importance of Cluster Validation

After deploying the cluster, validation is necessary to confirm that the environment is functioning correctly.

In an enterprise environment, it is important to examine not only whether the cluster starts successfully but also how it behaves when infrastructure components become unavailable.

As part of this project, controlled node and router failure scenarios were used to examine the availability and resilience of the deployed environment.

These activities helped provide practical exposure to OpenShift cluster operations and infrastructure-level validation.

## 4.7 Summary

The OpenShift deployment involved establishing a cluster using RHCOS-based infrastructure within a restricted network environment.

The bootstrap node supported the initial installation, the control-plane nodes managed the cluster, and the worker nodes provided the resources required to run workloads.

Combined with the internal image registry and disconnected deployment approach, this provided the foundation for operating OpenShift within the customer's air-gapped environment.

---

*Note: This document describes the general cluster architecture and deployment workflow. Exact node counts, IP addresses, hostnames, installation configurations, and customer-specific infrastructure details have been excluded.*
