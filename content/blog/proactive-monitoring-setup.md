---
title: "Moving From Reactive to Proactive: Setting Up Monitoring That Actually Works"
date: 2026-03-24
description: "How I deployed Prometheus, Grafana, and a TIG stack to catch infrastructure problems before users notice them."
tags: [prometheus, grafana, monitoring, alerting, telegraf, influxdb]
draft: true
ShowToc: true
---

## The Starting Point

<!-- When I joined, the team only found out about outages when the network team reported them. No dashboards, no alerts, no visibility. Describe the pain and specific incidents that made this obvious. -->

## Choosing the Stack

<!-- Why Prometheus + Grafana for general infrastructure. What was evaluated and why this won (open source, community, flexibility). -->

## Setting Up Prometheus + Grafana

### What We Monitor

<!-- CPU, memory, disk, network across all servers. Which exporters are in use (node_exporter, etc.). -->

### Alert Rules That Don't Cry Wolf

<!-- How alerts were tuned to avoid noise. Thresholds, durations, severity levels. The difference between a useful alert and one that gets ignored. -->

### Dashboard Design

<!-- How dashboards were organized — overview vs. drill-down. What's on the "main screen" vs. what's for troubleshooting. -->

## The Email Server Problem

<!-- Mail delivery issues weren't visible on the main dashboards. Queue depth, delivery latency, bounce rates — none of this was tracked. Describe a specific incident that exposed this gap. -->

## Building a Dedicated TIG Stack for Email

<!-- Why a separate stack: Telegraf for collection, InfluxDB for time-series storage, Grafana for visualization. How it complements the Prometheus setup without replacing it. -->

### Key Email Metrics

<!-- What's being tracked: queue size, delivery time, bounce/reject rates, connection counts. -->

## Results

<!-- Faster incident detection. Fewer surprises. Specific examples of problems caught early. -->

## Lessons Learned

<!-- What worked, what didn't. Advice for others setting up monitoring for the first time. -->
