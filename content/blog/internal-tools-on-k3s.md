---
title: "Running Internal Tools on K3s: GitLab, Jenkins, and ArgoCD on a 3-Node Cluster"
date: 2026-03-24
description: "How I set up a lightweight Kubernetes cluster to host internal development tools with GitOps workflows."
tags: [kubernetes, k3s, argocd, jenkins, gitlab, haproxy, tailscale]
draft: true
ShowToc: true
---

## Why K3s Over Full Kubernetes

<!-- Resource constraints, simplicity, single-binary install. Why K3s was the right fit for internal tooling vs. k8s or Docker Compose. -->

## Cluster Setup

<!-- 1 master, 2 workers. Hardware/VM specs. OS choice. How K3s was installed and configured. -->

## What's Running on the Cluster

### GitLab

<!-- Self-hosted GitLab for source control. How it's deployed (Helm chart or manifests), resource allocation, persistent storage. -->

### Jenkins

<!-- CI/CD pipelines. How Jenkins is configured, what it builds, how it integrates with GitLab. -->

### ArgoCD

<!-- GitOps workflow: changes to manifests in git automatically sync to the cluster. How apps are defined and managed. -->

### Other Internal Tools

<!-- Any additional apps running on the cluster. Brief mention of what they do. -->

## Networking and Access

### HAProxy for Load Balancing

<!-- How external traffic reaches services. HAProxy config highlights, SSL termination, routing rules. -->

### Tailscale for Secure Remote Access

<!-- Why Tailscale over a traditional VPN. How it's set up on the cluster nodes. Access control. -->

## Managing Deployments

<!-- Helm charts vs. raw YAML manifests. When each is used and why. How upgrades and rollbacks work. -->

## Challenges and Gotchas

<!-- Resource limits on a small cluster. Storage management. Debugging issues specific to K3s. Things that surprised you. -->

## What's Next

<!-- Plans for the cluster. Scaling, adding more tools, improving the GitOps workflow. -->
