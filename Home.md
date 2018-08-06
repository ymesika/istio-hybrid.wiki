# Short Name

Using Istio Across Private and Public Clusters

# Short Description

Create a hybrid cloud by connecting services between private and public Kubernetes clusters using Istio and an IPSec VPN.

# Offering Type

Cloud

# Introduction

A step-by-step instructions for creating a hybrid Multi-Cluster by connecting micro-services between IBM Cloud Private (ICP) and IBM Cloud Kubernetes Service (IKS) Kubernetes clusters using Istio and strongSwan VPN.

# Author

By Yossi Mesika

# Code

* https://github.com/ymesika/istio-hybrid
<!--
# Demo

* link to demo video

# Video

* link to youtube video
-->
# Overview

In this Code Pattern, we will create a hybrid cloud by connecting services
between [IBM Cloud Private](https://www.ibm.com/cloud/private) (ICP) and
[IBM Cloud Kubernetes Service](https://www.ibm.com/cloud/container-service)
(IKS) Kubernetes clusters using [Istio](https://istio.io/). We assume that
the ICP is not accessible from outside of the organization network but can
still access the IKS cluster. Therefore allows us to setup a bi-directional
communication between services running on ICP and IKS through a VPN tunnel
initiated by the ICP cluster.

When you complete this Code Pattern, you will understand how to:

* Connect a private and a public cloud using a VPN tunnel
* Distribute micro-services between the private and public clusters yet maintain bi-directional connectivity
* Use Istio to conduct the multi-cluster traffic routing

# Flow

![](https://github.com/ymesika/istio-hybrid/raw/master/doc/images/IKS_ICP_arch.png)

1. Users of the Guestbook app use their browser to access the Guestbook web page
served by the `guestbook` service from the public cloud.
1. Upon submission of a guest comment, the `guestbook` service needs to enrich
it with an emoticon base on the submitted text tone. The `guestbook` service
calls the `analyzer` service with the submitted text for the tone analysis. The
`guestbook` service calls the `analyzer` service as if it was a local service.
I.e. the service/app hasn't been modified to support remote services.
1. `analyzer` service is running on the remote private cloud therefore call is
routed by Istio through the VPN tunnel into the Ingress gateway of the private
cloud.
1. `analyzer` service calls the _Watson Tone Analyzer_ service with the received
text payload and get back the tone analysis result from the public service.
1. Once response from `analyzer` service has arrived the `guestbook` adds the
matching emoticon to the submitted text in the web page.

# Included components

* [Kubernetes Cluster](https://console.bluemix.net/docs/containers/container_index.html):
Create and manage your own cloud infrastructure and use Kubernetes as your
container orchestration engine.
* [Istio](https://istio.io/): An open platform to connect, manage, and secure
micro-services.

# Featured technologies

* [Containers](https://www.ibm.com/cloud-computing/bluemix/containers): Virtual
software objects that include all the elements that an app needs to run.
* [Hybrid Integration](https://www.ibm.com/cloud-computing/bluemix/hybrid-architecture):
Enabling customers to draw on the capabilities of public cloud service providers
while using private cloud deployment for sensitive applications and data.
* [Micro-services](https://www.ibm.com/developerworks/community/blogs/5things/entry/5_things_to_know_about_microservices?lang=en):
Collection of fine-grained, loosely coupled services using a lightweight
protocol to provide building blocks in modern application composition in the
cloud.

<!--

# Blog

## Blog Title

## Blog Author

## Blog Content

-->

# Links

* [IBM Cloud Kubernetes Service](https://www.ibm.com/cloud/container-service)
* [IBM Cloud Private](https://www.ibm.com/cloud/private)
* [Watson Tone Analyzer](https://www.ibm.com/watson/services/tone-analyzer/)
* [strongSwan OpenSource IPSec VPN](https://www.strongswan.org/)
* [Istio](https://istio.io/)
