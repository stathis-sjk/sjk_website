---
layout: layouts/page.njk
title: Scaled Deployments with EKS
client: Fintech Scale-up
summary: Migrated from single-VM Docker to EKS with IaC, cutting infra costs by 32% and reducing deployment lead time from days to minutes.
date: 2025-06-01
---

## Problem

Deploys were manual, infra costs were growing, and outages were hard to diagnose.

## Outcome

- Costs reduced **32%**
- Deployment time down to **<10 minutes**
- Dashboards & alerts with actionable SLOs

## Approach

1. Terraform AWS + EKS
2. GitHub Actions CI/CD
3. Observability: Prometheus, Grafana, Loki
