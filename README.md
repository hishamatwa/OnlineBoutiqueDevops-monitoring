# Online Boutique Monitoring and Alerting

This repository contains the monitoring and alerting setup for the Online Boutique microservices application running on Kubernetes: Prometheus, Grafana, Alertmanager and a custom `PrometheusRule` that was tested end to end.

It is the last part of the Online Boutique DevOps series. The application is built by Jenkins, packaged with Helm and deployed by Argo CD (see the repositories below); this repository adds observability on top.

> Jump to: [Monitoring with Prometheus and Grafana](#monitoring-with-prometheus-and-grafana) · [Prometheus Alerts](#prometheus-alerts) · [Monitoring Files](#monitoring-files)

---

## Repositories

### Application Source Code

```text
https://github.com/hishamatwa/OnlineBoutiqueDevops
```

This repository contains the Online Boutique microservices source code.

### Helm Chart Repository

```text
https://github.com/hishamatwa/OnlineBoutiqueDevops-Helm-Chart
```

This repository contains the Helm chart used to deploy the application to Kubernetes.

### CI/CD and GitOps Repository

```text
https://github.com/hishamatwa/OnlineBoutiqueDevops-CI-CD
```

This repository contains the Jenkins pipeline files and the Argo CD application configuration.

---

## Project Goal

The goal of this project is to build a complete DevOps workflow for a microservices application.

The workflow includes:

- Building Docker images using Jenkins
- Pushing images to Docker Hub
- Updating Helm image tags automatically
- Deploying the application using Argo CD
- Monitoring the application using Prometheus and Grafana
- Creating custom alerts for application health

---

## Final Workflow

```text
Developer pushes code
        |
        v
Jenkins pipeline runs
        |
        v
Docker image is built
        |
        v
Docker image is pushed to Docker Hub
        |
        v
Helm values.yaml is updated with the new image tag
        |
        v
Argo CD detects the Git change
        |
        v
Argo CD syncs the Kubernetes cluster
        |
        v
Application is deployed
        |
        v
Prometheus and Grafana monitor the application
```

---

## Jenkins Role

Jenkins is used for the CI part of the workflow.

Each service has its own Jenkins pipeline file.

The Jenkins pipeline does the following:

1. Clones the application source repository
2. Clones the Helm chart repository
3. Builds a Docker image for the selected service
4. Pushes the Docker image to Docker Hub
5. Updates the image tag inside the Helm chart values file
6. Pushes the updated Helm chart back to GitHub

Jenkins does not deploy directly to Kubernetes in the final workflow.

Deployment is handled by Argo CD.

---

## Helm Chart Role

The Helm chart repository contains the Kubernetes manifests for the Online Boutique application.

The `values.yaml` file contains image tags for each microservice.

Example:

```yaml
imageTags:
  frontendservice: frontendservice-1
  productcatalogservice: productcatalogservice-1
  currencyservice: currencyservice-1
  cartservice: cartservice-1
  paymentservice: paymentservice-1
  shippingservice: shippingservice-1
  emailservice: emailservice-1
  checkoutservice: checkoutservice-1
  recommendationservice: recommendationservice-1
  adservice: adservice-1
```

When Jenkins builds a new image, it updates the related image tag in this file.

---

## Argo CD Role

Argo CD is used for the CD/GitOps part of the workflow.

Argo CD watches the Helm chart repository.

When Jenkins updates the Helm chart repository, Argo CD detects the change and syncs the Kubernetes cluster automatically.

The Argo CD application file is stored in:

```text
argocd/online-boutique-application.yaml
```

---

## Argo CD Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application

metadata:
  name: online-boutique
  namespace: argo-cd

spec:
  project: default

  source:
    repoURL: https://github.com/hishamatwa/OnlineBoutiqueDevops-Helm-Chart.git
    targetRevision: main
    path: .

  destination:
    server: https://kubernetes.default.svc
    namespace: online-boutique

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

---

## Why One Argo CD Application Was Used

One Argo CD application was used because the Online Boutique services are deployed from one Helm chart.

The chart contains all application services, and all services are deployed to the same Kubernetes namespace.

This keeps the GitOps structure simple and easy to manage.

---

## Kubernetes Deployment

The application is deployed in the following namespace:

```text
online-boutique
```

The running services include:

- frontendservice
- productcatalogservice
- currencyservice
- cartservice
- paymentservice
- shippingservice
- emailservice
- checkoutservice
- recommendationservice
- adservice
- redis-cart

The application was verified using:

```bash
kubectl get pods -n online-boutique
```

All application pods were running successfully.

---

## Rollback Test

Rollback was tested using GitOps.

The image tag for `adservice` was changed in the Helm chart repository from a newer image tag to an older image tag.

Argo CD detected the Git change and synced the cluster.

The deployed image was verified using:

```bash
kubectl describe deploy adservice -n online-boutique | grep Image
```

This confirmed that the application rollback was successful.

---

## Monitoring with Prometheus and Grafana

Prometheus and Grafana were added to monitor the Online Boutique application running on Kubernetes.

The monitoring stack was installed using Helm with the `kube-prometheus-stack` chart.

This installed:

- Prometheus
- Grafana
- Alertmanager
- Prometheus Operator
- kube-state-metrics
- node-exporter

Prometheus was exposed using NodePort:

```text
32001
```

Grafana was exposed using NodePort:

```text
32000
```

---

## Monitoring Access

Prometheus can be opened using:

```text
http://192.168.1.9:32001
```

Grafana can be opened using:

```text
http://192.168.1.9:32000
```

Grafana login:

```text
Username: admin
Password: from Kubernetes secret
```

Grafana password command:

```bash
kubectl get secret -n monitoring monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo
```

---

## Prometheus Verification

Prometheus was used to query Online Boutique metrics using PromQL.

Running pods query:

```promql
sum(kube_pod_status_phase{namespace="online-boutique",phase="Running"})
```

This confirmed that 11 pods were running in the `online-boutique` namespace.

Pod restarts query:

```promql
sum(increase(kube_pod_container_status_restarts_total{namespace="online-boutique"}[1h]))
```

This confirmed that there were no pod restarts in the last hour.

Prometheus targets were also checked to confirm that metrics were being scraped successfully.

---

## Grafana Dashboards

Grafana was connected to Prometheus.

The default Kubernetes dashboards were used to view:

- Pod networking
- CPU usage
- Memory usage

A custom Grafana dashboard was also built for Online Boutique, with panels for:

- Running pods
- Pod restarts in the last hour
- Pod phases
- CPU usage by pod
- Memory usage by pod

---

## Prometheus Alerts

Custom Prometheus alert rules were added using a `PrometheusRule` resource.

The alert rules file is stored in:

```text
monitoring/online-boutique-alerts.yaml
```

The alert checks if any pod in the `online-boutique` namespace is not running.

A test pod with a wrong image was created to verify the alert behavior.

The test pod file is stored in:

```text
monitoring/alert-test-pod.yaml
```

The alert successfully changed from `Pending` to `Firing`, which proves that the custom alert rule works correctly.

After the test, the test pod was deleted to return the cluster to a clean state.

---

## Monitoring Files

```text
monitoring/
  alert-test-pod.yaml          # pod with a wrong image, used to trigger the alert
  online-boutique-alerts.yaml  # PrometheusRule with the custom alert
```

---

## Useful Commands

Check application pods:

```bash
kubectl get pods -n online-boutique
```

Check monitoring pods:

```bash
kubectl get pods -n monitoring
```

Check monitoring services:

```bash
kubectl get svc -n monitoring
```

Check PrometheusRule:

```bash
kubectl get prometheusrule -n monitoring
```

Apply alert rules:

```bash
kubectl apply -f monitoring/online-boutique-alerts.yaml
```

Test alert:

```bash
kubectl apply -f monitoring/alert-test-pod.yaml
```

Delete alert test pod:

```bash
kubectl delete -f monitoring/alert-test-pod.yaml
```

---

## Final Result

The project now has a complete CI/CD and GitOps workflow.

Jenkins builds and pushes Docker images.

Helm stores the Kubernetes deployment configuration.

Argo CD deploys the application automatically using GitOps.

Prometheus and Grafana monitor the application.

Custom alerts were created and tested successfully.

