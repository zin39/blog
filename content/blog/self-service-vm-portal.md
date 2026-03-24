---
title: "How I Replaced Manual VM Provisioning with a Self-Service Portal"
date: 2026-03-24
description: "Building a full-stack portal with Rust, React, and Terraform to automate VM provisioning on vCenter — replacing a completely manual process."
tags: [terraform, vsphere, rust, react, automation]
draft: true
ShowToc: true
---

## The Problem

<!-- Describe the pain: fully manual VM provisioning process, how requests came in, how long it took, how error-prone it was. -->

## Why I Built a Portal Instead of Just Scripting It

<!-- Explain the decision to build a full UI vs. just a CLI/script. Multiple teams needed access, approvals were required, and visibility into provisioning status was important. -->

## Architecture Overview

<!-- High-level diagram or description: React frontend → Rust backend → Terraform → vCenter. Mention the tech choices and why (Rust for reliability, React for the UI, Terraform for infrastructure-as-code). -->

## Key Features

### Approval Workflows

<!-- How requests go through an approval flow before VMs are created. Who approves, what the flow looks like. -->

### Real-Time Progress with WebSockets

<!-- How the frontend shows live Terraform output via WebSocket connections. Why polling wasn't good enough. -->

### IP Address Pool Management

<!-- How the portal manages IP allocation automatically — no more spreadsheet tracking. -->

### SSH Verification

<!-- Post-provisioning SSH check to confirm the VM is actually reachable before marking it as done. -->

## Results

<!-- 40+ VMs provisioned. Time savings. Reduced errors. Team adoption. -->

## What I'd Do Differently

<!-- Lessons learned. Anything you'd change in the architecture, UX, or process. -->
