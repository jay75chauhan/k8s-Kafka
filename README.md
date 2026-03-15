# Kafka Stack Helm Chart

A Kubernetes Helm chart for deploying Apache Kafka with the Strimzi operator, Kafka UI, metrics, and alerting on AWS EKS.

## Overview

This chart provides a complete Kafka stack for Kubernetes, including:

- **Strimzi Kafka Operator** (v0.48.0) - Manages Kafka clusters using Kubernetes-native CRDs
- **Apache Kafka** (v4.1.0) - Distributed message broker using KRaft mode (Raft consensus without ZooKeeper)
- **Kafka UI** (v0.7.2) - Web-based interface for cluster management and monitoring
- **Prometheus Metrics** - Native Kafka metrics exportation
- **Alert Rules** - Kafka-specific Prometheus alert rules (optional)

Perfect for development, testing, and production Kafka deployments on Kubernetes.

## Prerequisites

- Kubernetes 1.20+
- Helm 3.0+
- Enough cluster resources for Kafka pod placement (see Configuration)
- (Optional) Prometheus for metrics collection
- (Optional) Persistent volumes with `gp3` storage class (AWS EBS)

## Quick Start

### 1. Add Chart Dependencies

```bash
helm dependency update
```

### 2. Install the Chart

```bash
helm install kafka-stack . \
  --namespace kafka \
  --create-namespace \
  --values values.yaml
```

Or with custom values:

```bash
helm install kafka-stack . \
  --namespace kafka \
  --create-namespace \
  -f values.yaml \
  --set kafka.replicas=3 \
  --set kafka.brokers.replicas=3
```

### 3. Verify Installation

```bash
# Check operator deployment
kubectl get deployment -n kafka

# Check Kafka cluster status
kubectl get kafka -n kafka

# Check all pods
kubectl get pods -n kafka
```

## Configuration

### Kafka Cluster

Edit the `values.yaml` file to customize:

**Key settings:**

```yaml
kafka:
  name: kafka-cluster # Cluster name
  version: 4.1.0 # Kafka version
  replicas: 1 # Number of brokers (dev = 1)
  useNodePools: true # Use separate controller/broker pools
  kraft:
    enabled: true # Use KRaft mode (no ZooKeeper)

  # Controller configuration
  controllers:
    replicas: 1
    storage:
      size: 5Gi
      class: gp3
    resources:
      requests: { cpu: "100m", memory: "256Mi" }
      limits: { cpu: "250m", memory: "512Mi" }

  # Broker configuration
  brokers:
    replicas: 1
    storage:
      size: 5Gi
      class: gp3
    resources:
      requests: { cpu: "250m", memory: "512Mi" }
      limits: { cpu: "500m", memory: "1Gi" }

  # Metrics collection
  metrics:
    enabled: true

  # Alerts (requires Prometheus)
  alerts:
    enabled: false
```

### Node Affinity & Taints

Pods are scheduled on nodes with `intent=kafka` label and `kafka=true:NoSchedule` taint:

```bash
# Label and taint a node
kubectl label node <node-name> intent=kafka
kubectl taint nodes <node-name> kafka=true:NoSchedule

# Example for 3 nodes
for i in 1 2 3; do
  NODE="node-$i"
  kubectl label node $NODE intent=kafka
  kubectl taint nodes $NODE kafka=true:NoSchedule
done
```

### Storage Class

Default storage class is `gp3` (AWS EBS). Modify in `values.yaml`:

```yaml
kafka:
  controllers:
    storage:
      class: gp3 # or ebs, local, etc.
  brokers:
    storage:
      class: gp3
```

### Kafka UI Configuration

```yaml
kafkaUi:
  image:
    repository: provectuslabs/kafka-ui
    tag: v0.7.2

  cluster:
    name: kafka-cluster
    bootstrapServers: kafka-cluster-kafka-bootstrap.kafka.svc.cluster.local:9092
    securityProtocol: PLAINTEXT # or SSL, SASL_PLAINTEXT, SASL_SSL

  service:
    type: ClusterIP # or LoadBalancer, NodePort
```

## Accessing Kafka

### Bootstrap Server

For internal cluster communication:

```
kafka-cluster-kafka-bootstrap.kafka.svc.cluster.local:9092
```

### Port Forward to Kafka Bootstrap

```bash
kubectl port-forward -n kafka svc/kafka-cluster-kafka-bootstrap 9092:9092
```

Then connect from localhost:

```bash
kafka-console-producer --broker-list localhost:9092 --topic my-topic
kafka-console-consumer --bootstrap-server localhost:9092 --topic my-topic --from-beginning
```

### Kafka UI Web Interface

Access the Kafka UI web dashboard:

```bash
# Port forward to Kafka UI
kubectl port-forward -n kafka svc/kafka-stack-ui 8080:8080

# Open browser: http://localhost:8080
```

Or expose via Service:

```bash
kubectl patch svc kafka-stack-ui -n kafka -p '{"spec": {"type": "LoadBalancer"}}'
kubectl get svc kafka-stack-ui -n kafka
```

## Monitoring & Metrics

### Enable Prometheus Metrics

Metrics are enabled by default. To disable:

```bash
helm install kafka-stack . \
  --set kafka.metrics.enabled=false
```

### Prometheus Integration

Kafka exports JMX metrics via a configmap. Configure your Prometheus to scrape:

```yaml
scrape_configs:
  - job_name: "kafka"
    kubernetes_sd_configs:
      - role: pod
        namespaces:
          names: [kafka]
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_strimzi_io_cluster]
        action: keep
        regex: kafka-cluster
      - source_labels: [__meta_kubernetes_pod_port_name]
        action: keep
        regex: metrics
```

### View Metrics

```bash
# Port forward to a Kafka broker
kubectl port-forward -n kafka kafka-cluster-kafka-0 9404:9404

# Scrape metrics
curl http://localhost:9404/metrics
```

### Alert Rules

Enable optional Prometheus alert rules:

```yaml
kafka:
  metrics:
    alerts:
      enabled: true
      prometheusRuleName: kafka-alerts
```

Alerts include:

- Broker offline detection
- Message replication lag
- Consumer lag threshold
- Disk usage warnings

## Common Operations

### Create a Topic

```bash
kubectl exec -it kafka-cluster-kafka-0 -n kafka -- \
  bin/kafka-topics.sh \
    --create \
    --topic my-topic \
    --bootstrap-server localhost:9092 \
    --partitions 3 \
    --replication-factor 1
```

### List Topics

```bash
kubectl exec -it kafka-cluster-kafka-0 -n kafka -- \
  bin/kafka-topics.sh \
    --list \
    --bootstrap-server localhost:9092
```

### Check Consumer Groups

```bash
kubectl exec -it kafka-cluster-kafka-0 -n kafka -- \
  bin/kafka-consumer-groups.sh \
    --list \
    --bootstrap-server localhost:9092
```

### Scale Brokers

```bash
# Edit the KafkaNodePool for brokers
kubectl edit kafkaNodePool kafka-cluster-broker-pool -n kafka

# Change replicas field and save
# Or use helm:
helm upgrade kafka-stack . \
  --set kafka.brokers.replicas=3
```

### Delete the Kafka Cluster

```bash
# Delete the release (keeps PVCs by default)
helm uninstall kafka-stack -n kafka

# Delete namespace
kubectl delete namespace kafka

# Optional: Delete persistent volumes (data loss!)
kubectl delete pvc -n kafka --all
```

## Project Structure

```
.
├── Chart.yaml                      # Helm chart metadata
├── values.yaml                     # Default configuration values
├── charts/
│   └── strimzi-kafka-operator-*.tgz # Strimzi operator dependency
├── templates/
│   ├── _helpers.tpl               # Helm template helpers
│   ├── namespace.yaml             # Kubernetes namespace
│   ├── kafka.yaml                 # Kafka cluster & node pools (KRaft)
│   ├── kafka-ui.yaml              # Kafka UI deployment & service
│   ├── kafka-metrics-configmap.yaml # JMX metrics configuration
│   ├── kafka-podmonitor.yaml      # Prometheus PodMonitor
│   └── kafka-alerts.yaml          # Prometheus alert rules
└── README.md                       # This file
```

## Troubleshooting

### Pods Not Scheduling

Check node labels and taints:

```bash
# Verify node has correct label
kubectl get nodes --show-labels | grep intent=kafka

# Verify node has correct taint
kubectl describe node <node-name> | grep Taints
```

### Kafka Cluster Not Ready

```bash
# Check cluster status
kubectl describe kafka kafka-cluster -n kafka

# Check pod logs
kubectl logs kafka-cluster-kafka-0 -n kafka
kubectl logs kafka-cluster-controller-0 -n kafka

# Check operator logs
kubectl logs -l app.kubernetes.io/name=strimzi-cluster-operator -n kafka
```

### Storage Issues

```bash
# Check PVC status
kubectl get pvc -n kafka
kubectl describe pvc <pvc-name> -n kafka

# Verify storage class exists
kubectl get storageclass
```

### Kafka UI Connection Issues

```bash
# Check Kafka UI pod logs
kubectl logs -l app.kubernetes.io/component=kafka-ui -n kafka

# Verify bootstrap server connectivity from UI pod
kubectl exec -it <kafka-ui-pod> -n kafka -- \
  nc -zv kafka-cluster-kafka-bootstrap.kafka.svc.cluster.local 9092
```

### Metrics Not Appearing in Prometheus

```bash
# Check if PodMonitor is created
kubectl get podmonitor -n kafka

# Check metrics endpoint on broker
kubectl port-forward kafka-cluster-kafka-0 -n kafka 9404:9404
curl http://localhost:9404/metrics | head -20
```

## Performance Tuning

### Development Environment

Default configuration (1 controller + 1 broker):

- Uses KRaft for simplicity (no ZooKeeper)
- Minimal resource requests
- Single storage volume
- Good for learning and testing

### Production Environment

Recommended configuration:

- 3+ controller replicas for HA
- 3+ broker replicas for replication
- Dedicated nodes with taint/label
- Higher resource limits (CPU, memory, storage)
- Enable monitoring and alerts
- Configure security (SASL, TLS)
- Use persistent storage on separate volumes

Example values for production:

```yaml
kafka:
  replicas: 3
  controllers:
    replicas: 3
    resources:
      requests: { cpu: "500m", memory: "1Gi" }
      limits: { cpu: "1000m", memory: "2Gi" }
  brokers:
    replicas: 3
    resources:
      requests: { cpu: "1000m", memory: "2Gi" }
      limits: { cpu: "2000m", memory: "4Gi" }
  metrics:
    enabled: true
  alerts:
    enabled: true
```

## Security

### TLS/SSL

To enable TLS, add listeners configuration to `kafka.yaml`.

### SASL Authentication

Configure SASL users in the Kafka CR credentials section.

### Network Policies

Implement Kubernetes NetworkPolicies to restrict traffic to/from Kafka.

## Support & Resources

- [Strimzi Documentation](https://strimzi.io/docs/)
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [Kafka UI GitHub](https://github.com/provectus/kafka-ui)
- [Prometheus Operator](https://prometheus-operator.dev/)

## License

This Helm chart is provided as-is. Strimzi is licensed under Apache 2.0.
