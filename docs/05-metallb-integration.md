# 5. MetalLB Integration

## 5.1 Introduction

MetalLB was used as part of the networking infrastructure in the OpenShift deployment for Newton EP, Singapore.

MetalLB is a load-balancer implementation designed for Kubernetes environments that do not have access to an external cloud-provider load-balancing service.

It provides a way to expose Kubernetes services externally using IP addresses from a configured address pool.

In this project, MetalLB formed part of the supporting infrastructure for providing load-balancing functionality within the OpenShift environment.

## 5.2 Why Is MetalLB Required?

In Kubernetes, a Service of type `LoadBalancer` provides an external entry point to a workload.

In cloud environments, an external load balancer can often be provisioned automatically through the cloud provider.

However, in on-premises and private infrastructure environments, this functionality may not be available by default.

MetalLB addresses this requirement by providing load-balancing capabilities within the cluster's network environment.

## 5.3 How MetalLB Works

At a high level, MetalLB provides external IP address allocation and network advertisement for Kubernetes services.

Its operation involves two main responsibilities:

**1. IP Address Allocation**

MetalLB allocates an external IP address to a Kubernetes Service of type `LoadBalancer` from a configured address pool.

**2. IP Address Advertisement**

MetalLB makes the allocated IP address reachable through the network using its supported advertisement mechanisms.

This allows external clients to access services through the assigned IP address.

## 5.4 MetalLB and OpenShift

MetalLB can be integrated into OpenShift to provide load-balancing functionality in environments where an external cloud-provider load balancer is not available.

It helps expose services running within the cluster to other systems on the network.

This is particularly relevant to enterprise and on-premises environments where networking infrastructure must be configured to support external service access.

## 5.5 Important MetalLB Components

The following are important concepts associated with MetalLB:

| Component | Purpose |
|---|---|
| MetalLB Operator | Manages the MetalLB installation and lifecycle in OpenShift |
| IPAddressPool | Defines the IP address ranges available for allocation |
| L2Advertisement | Configures Layer 2 address advertisement |
| BGPAdvertisement | Configures BGP-based address advertisement |
| LoadBalancer Service | Requests an externally accessible IP address |

The exact advertisement method depends on the network design and deployment configuration.

## 5.6 Importance of Load Balancing

Load balancing is important because it provides a mechanism for distributing access to services and making workloads reachable through external network addresses.

In a cluster environment, it helps separate the external access mechanism from the individual application pods running inside the cluster.

MetalLB provides this functionality for environments that do not have a cloud-provider load balancer.

## 5.7 Summary

MetalLB provided load-balancing functionality as part of the OpenShift infrastructure.

Understanding its role helped provide exposure to Kubernetes service networking and the requirements for exposing services in on-premises and private infrastructure environments.

---

*Note: This document explains MetalLB concepts and its role in the project. The specific address pools, advertisement mode, network ranges, and customer configuration have been excluded.*
