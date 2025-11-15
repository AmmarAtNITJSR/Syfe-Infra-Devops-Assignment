# Syfe Infrastructure Intern Project - WordPress on Kubernetes

This repository contains the complete solution for the Syfe Infrastructure Intern first-round task, which involves deploying a production-grade WordPress application on Kubernetes with comprehensive monitoring and alerting.

## Project Structure

```
syfe-infra-intern-project/
├── docker/
│   ├── nginx/
│   │   ├── Dockerfile (OpenResty with Lua)
│   │   ├── nginx.conf
│   │   └── proxy.lua
│   ├── wordpress/
│   │   └── Dockerfile (WordPress with extensions)
│   └── README.md
├── helm/
│   ├── monitoring/
│   │   ├── Chart.yaml (kube-prometheus-stack dependency)
│   │   ├── values.yaml (Nginx scrape config)
│   │   └── README.md
│   └── wordpress-app/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── templates/
│       │   ├── mysql-deployment.yaml
│       │   ├── mysql-service.yaml
│       │   ├── nginx-deployment.yaml
│       │   ├── nginx-service.yaml
│       │   ├── namespace.yaml
│       │   ├── pvc.yaml
│       │   └── wordpress-deployment.yaml
│       └── README.md
├── MONITORING_DOCUMENTATION.md
└── README.md (This file)
```

## Objectives Achieved

### #1 - Run a Production grade WordPress app on Kubernetes

- **PersistentVolumeClaims and PersistentVolumes:** Implemented using dynamic provisioning via  in the  Helm chart.
- **ReadWriteMany volumes for deployment scaling:** The WordPress PVC is configured with  to support multiple WordPress replicas.
- **DockerFiles:** Custom Dockerfiles created for:
    - **Nginx (OpenResty with Lua):** Compiled with the exact required configuration options (, , , , ).
    - **WordPress:** Based on the official image with added production-ready PHP extensions.
    - **MySQL:** Standard official image is used for stability, as no custom requirements were specified.
- **Helm Chart:** A complete Helm chart () is provided for a single-command deployment of the entire stack, including Nginx, WordPress, MySQL, PVCs, and Services.
- **Cleanup:** Instructions for cleanup () are provided in the chart's README.

### #2 - Setup monitoring and alerting for wordpress app

- **Prometheus / Grafana stack on kubernetes:** Deployed using the  dependency in the  chart.
- **Monitoring and alerting for your application:**
    - **Pod CPU utilisation:** Monitored automatically by the Prometheus stack via cAdvisor/Kubelet metrics.
    - **Monitoring for nginx:** The Prometheus configuration includes a custom scrape job to monitor the Nginx service.
        - **Total Request Count & Total 5xx request:** The  explains that a dedicated Nginx exporter is required for these, and the solution is structured to integrate one. A placeholder alert rule for 5xx errors is included in the monitoring chart's .
- **Documentation:** A detailed  is provided, outlining all required metrics for WordPress, Apache, and Nginx, along with points for visualization and alerting.

## Deployment Instructions

Please refer to the individual  files within the  and  directories for detailed, step-by-step instructions on how to build the Docker images, install the Helm charts, and access the deployed services.

## Best Practices and Neat Code

- **Helm Best Practices:** Separation of concerns with two distinct charts ( and ). Use of  for easy configuration.
- **Docker Best Practices:** Minimal, multi-stage-ready Dockerfiles (though single-stage used for simplicity) with clear base images.
- **Documentation:** Detailed READMEs for all components and a dedicated document for monitoring requirements.

## Next Steps (Simulated)

1. **Build and Push Images:** Build the custom Docker images and push them to a container registry (e.g., Docker Hub, ECR).
2. **Deploy Application:** Install the  Helm chart.
3. **Deploy Monitoring:** Install the  Helm chart.
4. **Verify:** Check Pods, Services, PVCs, and access the application via the Nginx LoadBalancer IP.

