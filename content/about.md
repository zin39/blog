---
title: "About"
layout: "single"
ShowToc: false
ShowReadingTime: false
---

I'm a System Administrator at Access World Tech. I have a B.Sc in Computer Science from Sharda University, Greater Noida (2021–2024). My day-to-day involves keeping infrastructure running, automating away repetitive work, and building internal tools that make the team's life easier.

One of the projects I'm most proud of is a [self-service VM provisioning portal](https://github.com/zin39/terraform-vcenter-vm-portal) — a full-stack app (Rust + React) that uses Terraform to spin up VMs on vCenter. It replaced a completely manual process and has provisioned over 40 VMs so far, with approval workflows, real-time progress tracking, and IP pool management.

I also set up our monitoring and alerting stack from scratch — Prometheus, Grafana, and a dedicated TIG stack for email servers. The goal was simple: catch problems before users notice them, not after the network team calls us.

Right now I'm running a K3s cluster (3 nodes) that hosts internal tools like GitLab, Jenkins, and ArgoCD. I manage everything with Helm charts, HAProxy for load balancing, and Tailscale for secure remote access. If it can be automated or self-hosted, I'm probably already working on it.
