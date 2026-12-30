# Kubernetes Monitoring & Slack Alerts

A Kubernetes monitoring project using Prometheus, Grafana, Alertmanager, and Slack notifications.

## Project Objectives

- Monitor Kubernetes cluster and pod health.
- Collect Kubernetes metrics using Prometheus.
- Visualize monitoring data in Grafana.
- Configure alert rules for Kubernetes events.
- Send alert notifications to Slack.
- Test alert firing and recovery.

## Architecture

Kubernetes Cluster
       |
       v
Prometheus
       |
       v
Alertmanager
       |
       v
Slack Notifications

Grafana connects to Prometheus for dashboards and Grafana-managed alerts.

## Technologies

- Amazon EKS
- Kubernetes
- Prometheus
- Grafana
- Alertmanager
- Slack
- Git and GitHub

## Repository Structure

- manifests/: Kubernetes YAML configuration files.

## Configuration

The Alertmanager configuration references a Kubernetes Secret named
slack-webhook. Create this secret securely before deploying the
Slack integration. Never commit webhook URLs or credentials.

## Testing

The repository includes test manifests for Slack notification
and Kubernetes pod testing.

Review each manifest before applying it to a cluster.
The Slack test rule uses vector(1), which continuously evaluates
as true until the test rule is removed.

## Security

Never commit passwords, access keys, tokens, or Slack webhooks.

## Author

Muhammad Awais
