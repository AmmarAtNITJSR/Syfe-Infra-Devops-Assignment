# WordPress Helm Chart

This Helm chart deploys a production-grade WordPress application on Kubernetes with MySQL database and Nginx (OpenResty) reverse proxy.

## Prerequisites

- Kubernetes cluster (v1.20+)
- Helm 3.x installed
- A storage provisioner that supports ReadWriteMany (e.g., NFS, GlusterFS) for WordPress data
- Docker images built and pushed to a registry (or available locally)

## Architecture

The deployment consists of three main components:

1. **MySQL Database:** Stores WordPress data with persistent storage (ReadWriteOnce)
2. **WordPress Application:** Multiple replicas for scalability, with shared storage (ReadWriteMany)
3. **Nginx (OpenResty):** Reverse proxy with Lua support, proxying requests to WordPress

## Installation

### Step 1: Build Docker Images

Before deploying, build the custom Docker images:

```bash
# Build the OpenResty Nginx image
docker build -t openresty-wordpress:latest ../docker/nginx/

# Build the WordPress image (or use the official image)
docker build -t wordpress:6.4.3-php8.2-apache ../docker/wordpress/
```

### Step 2: Install the Helm Chart

```bash
# Install the chart with default values
helm install my-release . -n wordpress --create-namespace

# Or, install with custom values
helm install my-release . -n wordpress --create-namespace -f custom-values.yaml
```

### Step 3: Verify the Deployment

```bash
# Check the status of the deployment
kubectl get all -n wordpress

# Check the PersistentVolumeClaims
kubectl get pvc -n wordpress

# Check the pods
kubectl get pods -n wordpress

# View logs for a specific pod
kubectl logs -n wordpress <pod-name>
```

## Configuration

Edit the `values.yaml` file to customize the deployment:

- **WordPress Configuration:** Change the title, username, password, email, and URL
- **MySQL Configuration:** Modify the root password, database name, user, and password
- **Storage:** Adjust the storage size and storage class
- **Replicas:** Change the number of WordPress replicas
- **Resources:** Modify CPU and memory requests/limits

## Accessing the Application

Once deployed, access the application using the Nginx service:

```bash
# Get the external IP of the Nginx service
kubectl get svc -n wordpress nginx-service

# Access the application
curl http://<EXTERNAL-IP>
```

If using a LoadBalancer service, the external IP will be assigned by your cloud provider. For local testing, you can use port-forward:

```bash
kubectl port-forward -n wordpress svc/nginx-service 8080:80
# Access at http://localhost:8080
```

## Scaling

To scale the WordPress deployment:

```bash
# Scale to 3 replicas
kubectl scale deployment wordpress -n wordpress --replicas=3
```

## Monitoring

The Nginx service exposes a `/nginx_status` endpoint for monitoring. Configure Prometheus to scrape this endpoint for metrics.

## Cleanup

To delete the deployment:

```bash
helm uninstall my-release -n wordpress
```

To delete the namespace and all associated resources:

```bash
kubectl delete namespace wordpress
```

## Troubleshooting

### MySQL Connection Issues

If WordPress pods are failing to connect to MySQL, verify:

1. MySQL pod is running: `kubectl get pods -n wordpress -l app=mysql`
2. MySQL service is accessible: `kubectl get svc -n wordpress mysql-service`
3. Environment variables in WordPress deployment are correct

### Storage Issues

If PersistentVolumeClaims are stuck in "Pending" state:

1. Check available storage classes: `kubectl get storageclass`
2. Ensure the storage provisioner is running
3. Check events for the PVC: `kubectl describe pvc <pvc-name> -n wordpress`

### Nginx Proxy Issues

If requests are not being proxied correctly:

1. Verify WordPress service is running: `kubectl get svc -n wordpress wordpress-service`
2. Check Nginx logs: `kubectl logs -n wordpress -l app=nginx`
3. Verify the Nginx configuration in the Dockerfile

## Notes

- The WordPress data is stored in a ReadWriteMany PVC, allowing multiple replicas to access the same data.
- MySQL uses a ReadWriteOnce PVC, as it does not support concurrent access.
- The Nginx service is exposed as a LoadBalancer by default; change the service type in `values.yaml` if needed.
- For production deployments, use a proper ingress controller and TLS certificates.

## Support

For issues or questions, refer to the main project README or contact the infrastructure team.
