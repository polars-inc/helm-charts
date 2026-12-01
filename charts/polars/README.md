# Polars Nanook compute: Extremely fast distributed Query Engine for DataFrames

![Version: 3.2.1](https://img.shields.io/badge/Version-3.2.1-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 0.10.2](https://img.shields.io/badge/AppVersion-0.10.2-informational?style=flat-square)

Distributed query execution engine for Polars

**Homepage:** <https://pola.rs/nanook/>

## Quick Start

Get started right away with Polars Nanook compute.

<details open="true" name="quickstart">

<summary>Service account</summary>

To install the chart, ensure you have signed up at [nanook.pola.rs](https://nanook.pola.rs/api/redirects/register) and created a workspace. In the portal, open Integrations > Infrastructure and click Connect on the Kubernetes card, or run `nanook service-account create --workspace-name <WORKSPACE> --name polars-kubernetes`. Either gives you a workspace ID, a client ID, and a client secret.

```console
$ helm repo add polars-inc https://polars-inc.github.io/helm-charts
$ helm upgrade --install polars polars-inc/polars \
    --set clusterId="My First Cluster" \
    --set license.onPrem.enabled=true \
    --set license.onPrem.clientId=<YOUR_CLIENT_ID> \
    --set license.onPrem.clientSecret=<YOUR_CLIENT_SECRET> \
    --set license.onPrem.workspaceId=<YOUR_WORKSPACE_ID>
$ kubectl port-forward svc/polars-scheduler 5051:5051
$ kubectl port-forward svc/polars-observatory 3001:3001
```

</details>

<details name="quickstart">

<summary>Enterprise license (offline)</summary>

To install the chart, ensure you have requested an Enterprise license by [contacting us](https://pola.rs/contact/) and the license file exists at `./license.json`. Setting `acceptEula=true` accepts the EULA that comes with your license.

```console
$ kubectl create secret generic polars-nanook-enterprise-license --from-file=license.json=license.json
$ helm repo add polars-inc https://polars-inc.github.io/helm-charts
$ helm upgrade --install polars polars-inc/polars \
    --set acceptEula=true \
    --set license.onPremEnterprise.enabled=true \
    --set license.onPremEnterprise.secretName=polars-nanook-enterprise-license \
    --set license.onPremEnterprise.secretProperty=license.json
$ kubectl port-forward svc/polars-scheduler 5051:5051
$ kubectl port-forward svc/polars-observatory 3001:3001
```

</details>

<details name="quickstart">

<summary>License server (offline)</summary>

To install the chart, ensure you have requested a Polars license server credential bundle (license file + TLS bundle) by [contacting us](https://pola.rs/contact/). Deploy the [`license-server`](../license-server) chart once per cluster (see its README), then point Polars at it:

```console
$ helm repo add polars-inc https://polars-inc.github.io/helm-charts
$ helm upgrade --install polars polars-inc/polars \
    --set acceptEula=true \
    --set license.licenseServer.enabled=true \
    --set license.licenseServer.uri="https://license-server.polars.svc.cluster.local:50051"
$ kubectl port-forward svc/polars-scheduler 5051:5051
$ kubectl port-forward svc/polars-observatory 3001:3001
```

</details>

Then connect to the cluster from Python as follows:

```shell
kubectl port-forward svc/polars-scheduler 5051:5051
```

```bash
uv run --isolated --with polars,polars-nanook - << 'EOF'
import polars as pl
import polars_nanook as pn

ctx = pn.ClusterContext(uri="http://localhost")

result = (
    pl.LazyFrame(
        {
            "a": [1, 2, 3],
            "b": [4, 4, 5],
        }
    )
    .with_columns(
        pl.col("a").max().over("b").alias("c"),
    )
    .remote(ctx)
    .collect()
)

print(result)
EOF
```

Then view your query progress and node metrics in the Observatory dashboard at [http://localhost:3001](http://localhost:3001):

```bash
kubectl port-forward svc/polars-observatory 3001:3001
```

The Observatory includes a **query profiler** that provides more insight into query execution:

![Query profiler stage graph](https://raw.githubusercontent.com/pola-rs/polars-static/refs/heads/master/docs/query-profiler/stage-graph-node-details.png)

> For a walkthrough of how to use the profiler to optimise queries, see the [User Guide](https://docs.nanook.pola.rs/run/query-profile/) or the [Query Profiler blog post](https://pola.rs/posts/query-profiler-instance-optimization/).

### Helm Tests

You can instead also run the provided helm tests by running `helm test polars`. The chart contains a default list of images in `.Values.tests.images` that correspond to the supported polars-nanook client versions. The tests currently always run using the runtime image specified in `.Values.runtime.composed.runtime` since the client and compute cluster need to run the same version.

## Configuration

Running Polars Nanook compute in a production environment requires some configuration. The most important aspects are described below.

### Runtime

Polars Nanook compute consists of a single scheduler and multiple workers. Both components are contained in a single binary. While the scheduler can run without any system-level dependencies, the worker node needs the following:

* Python runtime (e.g. any version)
* Polars (i.e. pip wheel)
* Additional python requirements (e.g. numpy, pyarrow)

If your Kubernetes cluster has internet access, we support installing these all at worker boot. For example, you can use the following configuration:

```yaml
runtime:
  prebuilt:
    enabled: false

  composed:
    enabled: true

    dist:
      repository: "polarsinc/polars-nanook-compute"
      tag: ""
      pullPolicy: "IfNotPresent"

    runtime:
      repository: "python"
      tag: "3.13.9-slim-bookworm"
      pullPolicy: ""

    requirements: |
      boto3==1.40.70
      urllib3==2.5.0

    polarsExtras: "async,cloudpickle,database,deltalake,fsspec,iceberg,numpy,pandas,pyarrow,pydantic,timezone"
```

Behind the scenes, this mechanism copies the Polars Nanook compute binary, wheel, uv, and a setup script from an init-container to the pod's main container. On startup of the main container, the setup script uses uv to install the polars wheel with the additional specified packages before starting the worker.

If you prefer self-building a Docker image, you can instead configure the chart to use your image:

```yaml
runtime:
  prebuilt:
    enabled: false

    runtime:
      repository: "your-prebuilt-image"
      tag: ""
      pullPolicy: ""

  composed:
    enabled: false
```

The Dockerfile for a prebuilt image can look something like this:

```Dockerfile
# your specific python version (you could also use any other base image and install python in a run statement)
FROM python:3.13.9-slim-bookworm

WORKDIR /opt

# your os-level dependencies
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    libpq-dev \
    gcc \
 && rm -rf /var/lib/apt/lists/*

# install polars with specific features enabled for these packages
ENV POLARS_EXTRAS="async,cloudpickle,database,deltalake,fsspec,iceberg,numpy,pandas,pyarrow,pydantic,timezone"

# enable bash so we can write multiline strings
SHELL ["/bin/bash", "-c"]
RUN --mount=from=ghcr.io/astral-sh/uv:0.9.8,source=/uv,target=/bin/uv \
    --mount=type=cache,target=/root/.cache/uv \
    --mount=from=polarsinc/polars-nanook-compute:0.10.2,source=/opt/whl/polars-2.1.0-py3-none-any.whl,target=/opt/polars-2.1.0-py3-none-any.whl \
    --mount=type=bind,source=./requirements.txt,target=/opt/requirements.txt \
    # install polars with extras from wheel overriding to prevent installation of runtimes as those are already included in pc-cublet \
    echo -e "\
polars[$POLARS_EXTRAS] @ file:///opt/polars-2.1.0-py3-none-any.whl\n\
polars-runtime-32; sys_platform == 'never'\n\
polars-runtime-64; sys_platform == 'never'\n\
polars-runtime-compat; sys_platform == 'never'\n" | \
  uv pip install \
  -r requirements.txt \
  "polars[$POLARS_EXTRAS] @ file:///opt/polars-2.1.0-py3-none-any.whl" \
  --system \
  --overrides=-

COPY --from=polarsinc/polars-nanook-compute:0.10.2 /opt/bin/pc-cublet /opt/bin/pc-cublet

CMD ["/opt/bin/pc-cublet", "service"]
```

Note that the helm tests will still use the runtime defined in `.Values.runtime.composed.runtime`, so ensure that this image contains the same Python version as your prebuilt image. All the Python dependencies required for the tests are already included in the image used in the helm test, and the test does not require internet access, so a prebuilt image for the tests has no direct advantage.

### Storage

Polars requires large data storage for its operation. There are two main types of storage that need to be configured:

#### Shuffle data

High-performance storage for shuffle data. The storage is only used during query execution. By default, the ephemeral volume for this is disabled, and an `emptyDir` volume is used instead. However, to prevent the host from running out of disk space during large queries, it is recommended to enable an ephemeral volume for this purpose. The feature below will add a [Generic Ephemeral Volume](https://kubernetes.io/docs/concepts/storage/ephemeral-volumes/) to each of the pods.

```yaml
shuffleData:
  ephemeralVolumeClaim:
    enabled: true
    storageClassName: "hostpath" # As configured in your k8s cluster
    size: 125Gi
```

You can also configure to shuffle to AWS S3, Google Cloud Storage, or Azure Blob Storage instead of local disk. This is currently experimental. It may reduce shuffle performance compared to an ephemeral volume using a local SSD. You may configure the credentials as shown below. The key names correspond to the [`storage_options` parameter in `scan_parquet`](https://docs.pola.rs/api/python/stable/reference/api/polars.scan_parquet.html) (e.g. `aws_access_key_id`, `aws_secret_access_key`, `account_name`, `project`). Note that you can use any other cloud provider that supports the S3 API, such as MinIO or DigitalOcean Spaces.

```yaml
shuffleData:
  # AWS S3 Storage
  s3:
    enabled: true
    endpoint: "s3://my-storage-location/path/to/dir"
    options:
      - name: aws_access_key_id
        valueFrom:
          secretKeyRef:
            name: my-s3-secret
            key: accessKeyId
      - name: aws_endpoint_url
        value: "http://localhost:9000"
  # etc.
```

```yaml
shuffleData:
  # Google Cloud Storage
  gcs:
    enabled: true
    endpoint: "gs://my-storage-location/path/to/dir"
    options:
      - name: project
        value: "my-google-cloud-project"
  # etc.
```

```yaml
shuffleData:
  # Azure Blob Storage
  abs:
    enabled: true
    endpoint: "az://my-storage-location/path/to/dir"
    options:
      - name: account_name
        value: "my-account-name"
  # etc.
```

Finally, you may also configure a shared persistent volume for shuffle data. This is useful when you have a `ReadWriteMany` storage class available in your Kubernetes cluster.

```yaml
shuffleData:
  sharedPersistentVolumeClaim:
    enabled: true
    storageClassName: "cephfs" # As configured in your k8s cluster
    size: 125Gi
```

#### Anonymous results data

For remote polars queries without a specific output sink, Polars Nanook compute can automatically add persistent sink. We call these sinks "anonymous results" sinks. Infrastructure-wise, these sinks can be backed by S3-compatible storage, Azure Blob Storage, and Google Cloud Storage, which should be accessible from all worker nodes and the python client. The data written to this location is not automatically deleted, so you need to configure a retention policy for this data yourself. You may configure the credentials as shown below. The key names correspond to the [`storage_options` parameter in `scan_parquet`](https://docs.pola.rs/api/python/stable/reference/api/polars.scan_parquet.html) (e.g. `aws_access_key_id`, `aws_secret_access_key`, `account_name`, `project`). Note that you can use any other cloud provider that supports the S3 API, such as MinIO or DigitalOcean Spaces.

Note that Anonymous Users and Anonymous Results are different. Anonymous Users refer to queries that are submitted without a username, while Anonymous Results refer to queries without an explicit output sink.

```yaml
anonymousResults:
  # AWS S3 Storage
  s3:
    enabled: true
    endpoint: "s3://my-storage-location/path/to/dir"
    presignDuration: "8h"
    options:
      - name: aws_access_key_id
        valueFrom:
          secretKeyRef:
            name: my-s3-secret
            key: accessKeyId
      - name: aws_endpoint_url
        value: "http://localhost:9000"
  # etc.
```

```yaml
anonymousResults:
  # Google Cloud Storage
  gcs:
    enabled: true
    endpoint: "gs://my-storage-location/path/to/dir"
    presignDuration: "8h"
    options:
      - name: project
        value: "my-google-cloud-project"
  # etc.
```

```yaml
anonymousResults:
  # Azure Blob Storage
  abs:
    enabled: true
    endpoint: "az://my-storage-location/path/to/dir"
    presignDuration: "8h"
    options:
      - name: account_name
        value: "my-account-name"
  # etc.
```

If you wish to disable anonymous results, keep `anonymousResults.*.enabled: false`. This will ensure that all query result output locations need to be explicitly set by users.

#### Checkpoint data

When a checkpoint location is configured, the scheduler periodically checkpoints completed query stages so that long-running queries can resume after a failure instead of restarting from scratch. Checkpointing is enabled automatically when you configure a `checkpointData` location. The location must be durable and accessible by all workers (S3-compatible, Azure Blob Storage, Google Cloud Storage, a `ReadWriteMany` persistent volume, or a shared filesystem path).

You can tune how often checkpoints are taken with `checkpoint.period`. A checkpoint is created once this period has elapsed after a stage completes. It accepts a [jiff friendly duration](https://docs.rs/jiff/latest/jiff/fmt/friendly/) (e.g. `5s`) or an ISO 8601 duration (e.g. `PT5S`).

```yaml
checkpoint:
  period: "5m"
```

The credentials are configured the same way as shuffle data — the key names correspond to the [`storage_options` parameter in `scan_parquet`](https://docs.pola.rs/api/python/stable/reference/api/polars.scan_parquet.html) (e.g. `aws_access_key_id`, `aws_secret_access_key`, `account_name`, `project`). Note that you can use any other cloud provider that supports the S3 API, such as MinIO or DigitalOcean Spaces.

```yaml
checkpointData:
  # AWS S3 Storage
  s3:
    enabled: true
    endpoint: "s3://my-storage-location/path/to/dir"
    options:
      - name: aws_access_key_id
        valueFrom:
          secretKeyRef:
            name: my-s3-secret
            key: accessKeyId
      - name: aws_endpoint_url
        value: "http://localhost:9000"
  # etc.
```

```yaml
checkpointData:
  # Google Cloud Storage
  gcs:
    enabled: true
    endpoint: "gs://my-storage-location/path/to/dir"
    options:
      - name: project
        value: "my-google-cloud-project"
  # etc.
```

```yaml
checkpointData:
  # Azure Blob Storage
  abs:
    enabled: true
    endpoint: "az://my-storage-location/path/to/dir"
    options:
      - name: account_name
        value: "my-account-name"
  # etc.
```

You may also back checkpoint data with a shared persistent volume. This is useful when you have a `ReadWriteMany` storage class available in your Kubernetes cluster. The chart creates and mounts the volume for you.

```yaml
checkpointData:
  sharedPersistentVolumeClaim:
    enabled: true
    storageClassName: "cephfs" # As configured in your k8s cluster
    size: 125Gi
```

#### Shared filesystem paths (e.g. NFS)

For anonymous results, shuffle data, and checkpoint data, you can point Polars at a shared filesystem path instead of using S3 or ephemeral volumes. This is intended for shared network filesystems (e.g. mounted via an NFS or CSI driver volume), where all pods can access the same data through a common mount point. First, add the volume and mount it into the container via the `volumes` and `volumeMounts` values, then set the `sharedFilesystem` path to tell Polars to use that mount point.

Because you define the volume yourself through `volumes`/`volumeMounts`, you can use any volume type Kubernetes supports — including CSI drivers — along with any companion volumes or environment variables your storage needs. You can also back anonymous results, shuffle data, and checkpoint data with a single mounted volume by pointing each `sharedFilesystem.path` at a different subpath under the same mount.

> **Note:** Shared filesystem paths are designed for shared network filesystems. For shuffle and checkpoint data in particular, all workers must be able to read and write to the same path — the `shared_filesystem` location is used under the hood. For anonymous results, the path must match the location mounted on the client, since the cluster returns the exact written paths back to the client.

Example using NFS for shuffle data:

```yaml
shuffleData:
  sharedFilesystem:
    enabled: true
    path: "/mnt/nfs/shuffle-data"

worker:
  deployment:
    volumes:
      - name: nfs-shuffle
        nfs:
          server: nfs-server.example.com
          path: /exports/shuffle-data
    runtimeContainer:
      volumeMounts:
        - name: nfs-shuffle
          mountPath: /mnt/nfs/shuffle-data
```

Example using NFS for anonymous results:

```yaml
anonymousResults:
  sharedFilesystem:
    enabled: true
    path: "/mnt/nfs/anonymous-results"

# Workers write the results and the scheduler deletes them, so mount the volume on both.
worker:
  deployment:
    volumes:
      - name: nfs-results
        nfs:
          server: nfs-server.example.com
          path: /exports/anonymous-results
    runtimeContainer:
      volumeMounts:
        - name: nfs-results
          mountPath: /mnt/nfs/anonymous-results

scheduler:
  deployment:
    volumes:
      - name: nfs-results
        nfs:
          server: nfs-server.example.com
          path: /exports/anonymous-results
    runtimeContainer:
      volumeMounts:
        - name: nfs-results
          mountPath: /mnt/nfs/anonymous-results
```

Example using NFS for checkpoint data:

```yaml
checkpointData:
  sharedFilesystem:
    enabled: true
    path: "/mnt/nfs/checkpoint-data"

worker:
  deployment:
    volumes:
      - name: nfs-checkpoint
        nfs:
          server: nfs-server.example.com
          path: /exports/checkpoint-data
    runtimeContainer:
      volumeMounts:
        - name: nfs-checkpoint
          mountPath: /mnt/nfs/checkpoint-data
```

#### Temporary data

Polars itself uses some temporary storage location in the streaming engine, for [out-of-core](#out-of-core) spill files, and in some cases when downloading remote files. Without spilling this is a relatively small volume; queries that spill can write a lot to it, so fast local storage helps. By default, the persistent volume for this is disabled, and an `emptyDir` volume is used instead. However, to prevent the host from running out of disk space during large queries, it is recommended to enable a persistent volume for this purpose. The feature below will add a [Generic Ephemeral Volume](https://kubernetes.io/docs/concepts/storage/ephemeral-volumes/) to each of the pods.

```yaml
temporaryData:
  ephemeralVolumeClaim:
    enabled: true
    storageClassName: "hostpath" # As configured in your k8s cluster
    size: 125Gi
```

#### Out-of-core

When memory runs low, workers spill data to disk instead of running out of memory. Spill files go to the temporary data volume, so size it for the data your largest queries spill. Spilling starts at 80% of the container memory limit, or of the node memory when no limit is set.

To keep an out-of-memory error from killing the whole worker pod (on cgroup v2 the kernel kills every process in the container), a worker aborts a task once its memory use exceeds `oomKillThresholdMB`. The default is about 95% of the container memory limit, or of the node allocatable memory when no limit is set. The query then fails with an out-of-memory error, and the worker stays up.

```yaml
worker:
  outOfCore:
    memoryBudgetFraction: 0.7 # Spill earlier than the default 0.8
    diskBudgetMB: 200000 # Abort a query that spills more than this (default 64000)
    oomKillThresholdMB: 30000 # Override the ~95% default
```

#### Observatory data

The observatory stores profiling data in an SQLite database file. By default, this file is stored in an `emptyDir`, so data is lost when the scheduler pod is recreated. This volume can also be configured as a persistent volume claim, allowing the observatory to persist profiling data across scheduler pod restarts or even cluster recreation.  The storage needed for this file is in the order of several tens of MB, depending on the number of queries and their complexity.

You can configure the chart to create a persistent volume claim by configuring these volumes:

```yaml
observatory:
  persistentVolumeClaim:
    enabled: true
    storageClassName: "hostpath" # As configured in your k8s cluster
    size: 1Gi
```

The created claim is annotated with `helm.sh/resource-policy: keep`, so it is not deleted on `helm uninstall` and the profiling data is picked up again when the chart is reinstalled under the same release name and namespace. Set `observatory.persistentVolumeClaim.retainOnUninstall` to `false` to have the claim removed with the release; whether the underlying volume is then deleted depends on the `reclaimPolicy` of its StorageClass.

Or reuse an existing volume claim as shown below. Make sure the volume has the `ReadWriteOnce` access mode as the observatory requires exclusive access to the database file.

```yaml
observatory:
  persistentVolumeClaim:
    enabled: true
    create: false
    existingClaimName: "your-persistent-volume-claim"
```

### Resource allocation and node selectors

Most of the time, it is a good idea to run Polars Nanook compute on dedicated nodes, with only one worker pod per node.

First, figure out the available resources on your nodes. This is usually lower than the actual node resources, as Kubernetes reserves some resources for system daemons. For example, if you have a cluster of 3 `m4.xlarge` nodes (4 vCPUs, 16GiB memory), you may have 3770m CPU and 14.31GiB memory available.

```yaml
worker:
  deployment:
    replicaCount: 3

    runtimeContainer:
      resources:
        requests:
          cpu: 3770m
          memory: 14.31GiB
   
        limits:
          cpu: 3770m
          memory: 14.31GiB
```

If your cluster has other workloads running on it, we still recommend running Polars Nanook compute on dedicated nodes, and using node selectors and taints/tolerations to ensure that only Polars Nanook compute pods are scheduled on those nodes. For example, you can add a node selector, toleration, and affinity rules like this:

```yaml
worker:
  deployment:
    nodeSelector:
      kubernetes.io/e2e-az-name: e2e-az1
    tolerations:
    - key: "key"
      operator: "Equal"
      value: "value"
      effect: "NoSchedule"

    affinity:
     nodeAffinity:
       requiredDuringSchedulingIgnoredDuringExecution:
         nodeSelectorTerms:
         - matchExpressions:
           - key: kubernetes.io/e2e-az-name
             operator: In
             values:
             - e2e-az1
```

A compute cluster can be fully occupied running a query, preventing new queries from being scheduled. To avoid this, you can deploy this chart multiple times in the same cluster, reserving the resources between the different deployments.

The observatory service stores host metrics and preallocates a number of bytes for host metrics. This is configurable using the `observatory.maxMetricsBytesTotal` value. The observatory needs about 50 bytes per second per node, and divides the buffer over the node count plus one. So if you have 3 nodes, and you want to store an hour of host metrics, you need to set `observatory.maxMetricsBytesTotal` to (3 + 1) * 50 * 3600 = 720000.

### Anonymous Users

By default, queries can be anonymously submitted to the scheduler. In the dashboard, queries submitted anonymously are shown as `Anonymous User` in the query list. To attach a username to a query, you can use the `NANOOK_USER_NAME` environment variable or the
`pn.Config.set_user_name()` method.

```python
import polars_nanook as pn
pn.Config.set_user_name("user@example.com")
```

To deny all queries that don't have any username attached, you can set the `denyAnonymousUsers` value to `true`.

Note that Anonymous Users and Anonymous Results are different. Anonymous Users refer to queries that are submitted without a username, while Anonymous Results refer to queries without an explicit output sink.

### Host metrics

The dashboard shows host metrics for each worker node. These metrics are exported by default and can be disabled by setting `disableHostMetrics: true`.

### Exposing the scheduler

To use Polars Nanook compute from the Python client, the scheduler endpoint must be reachable from the client. By default, the chart creates a `ClusterIP` service for the scheduler, which is only reachable from within the cluster. To expose the scheduler outside the cluster, you can change the `scheduler.services.scheduler.type` value to `LoadBalancer` or `NodePort`. We recommend using the `LoadBalancer` type and configuring TLS such that the connection to the cluster is encrypted. If you decide to use an insecure connection, give the `ClusterContext` an `http://` URI. For a certificate signed by a private CA, pass `tls_options=pn.TLSOptions(ca_cert=...)`.

When the python client can't reach the scheduler, it will fail with a connection timeout like this:

```
RuntimeError: Error setting up gRPC connection, transport error
tcp connect error
Hint: you may need to restart the query if this error persists
```

The dashboard for Polars Nanook compute can be accessed at `http://localhost:3001`, and can be exposed outside the cluster by changing the `scheduler.services.observatory.type` value to `LoadBalancer` or `NodePort`.

## Telemetry

Polars Nanook compute uses OpenTelemetry as its telemetry framework. To receive OTLP metrics and traces, configure `telemetry.otlpEndpoint` to point to your OTLP collector. Logs are written to stdout in JSON format. For the compute plane, the log level can be configured using the `logLevel` value (see values section below).

## Scaling

The worker pool can be scaled while the cluster is running, instead of holding a fixed number of workers. When enabled, the scheduler scales the worker deployment through its scale subresource, based on the worker demand of the queries that are running. See [Autoscaling](https://docs.nanook.pola.rs/run/scale-out/#autoscaling) for how queries ask for workers on an autoscaled cluster.

```yaml
scaling:
  enabled: true
  minReplicas: 0
  maxReplicas: 8

workersPerQuery:
  default: 2
```

The chart creates a Role and RoleBinding granting the scheduler access to the worker deployment's scale subresource. Set `scaling.rbac.create` to `false` to provision equivalent RBAC yourself.

Because a Deployment gives the scheduler no way to choose which pod is removed, the pool is only scaled down while no query is running.

## Lineage

OpenLineage is an open platform for collection and analysis of data lineage. See [openlineage.io](https://openlineage.io) for more information. See [OpenLineage Integration](https://docs.nanook.pola.rs/run/openlineage/) for more information on how to annotate Polars queries and inspecting them in an OpenLineage collector.

The cluster must be configured with a lineage transport endpoint, pointing at the collector. HTTP(S) is the only supported transport protocol. The following example points at an instance of Marquez deployed in the default namespace:

```yaml
lineage:
  enabled: true
  transport:
    http:
      endpoint: "http://marquez.default.svc.cluster.local:5000"
```

See [OpenLineage Integration](https://docs.nanook.pola.rs/run/openlineage/) for more information on how to annotate Polars queries and inspecting them in an OpenLineage collector.

## HDFS

Polars Nanook compute provides experimental support for using HDFS (Hadoop Distributed Filesystem) as a storage back-end, from a polars cluster. Accessing HDFS directly from the client is not included. This functionality is considered unstable.

Polars HDFS support provides pure-Rust access to the data, no JVM required on the cluster. When Iceberg is used, HDFS support also provides Rust-based native access to the metadata.

Support for accessing data and/or metadata requires explicit configuration, and may require additional infrastructure to function.

Once enabled, HDFS storage is accessible through the standard polars API, using the hdfs://host:port/ URI syntax, in combination with the use of storage_options.

```yaml
worker:
  extras:
    hdfs:
      enabled: true
    pyiceberg:
      enabled: true
```

In addition, for metadata access, two python packages must be installed on the worker virtual environment, i.e. hdfs-native and pyiceberg. Use a prebuilt image or .Values.runtime.composed.requirements.

Mount the Hadoop configuration directory into the workers with `worker.deployment.volumes` and `worker.deployment.runtimeContainer.volumeMounts`, and set `HADOOP_CONF_DIR` to the mount path in `worker.deployment.runtimeContainer.env`. For Kerberos, the worker image must contain `libgssapi-krb5-2`; the composed runtime only installs Python packages.

See [HDFS Integration](https://docs.nanook.pola.rs/run/hdfs/) for more information on how to write queries to read and write from HDFS.

## GPUs

Polars Nanook compute can run queries on NVIDIA GPUs with [cudf-polars](https://docs.rapids.ai/api/cudf/stable/cudf_polars/). GPU support is unstable. A query runs on the GPUs when it passes `engine="gpu"` to `.remote()`, see [Run queries on GPUs](https://docs.nanook.pola.rs/run/gpu/#run-a-gpu-query).

The cluster needs the [NVIDIA device plugin](https://github.com/NVIDIA/k8s-device-plugin), which the [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/) installs. Enable GPUs to have every worker request `worker.gpu.count` GPUs and install cudf-polars. Only the workers need GPUs; the scheduler can run on any node.

```yaml
worker:
  gpu:
    enabled: true
    count: 1
  deployment:
    tolerations:
      - key: nvidia.com/gpu
        operator: Exists
        effect: NoSchedule
```

GPU nodes are often tainted to keep other pods off them. The toleration above matches the taint that many clusters use. Change it to the taint on your GPU nodes.

The workers install the packages in `worker.gpu.requirements`. By default, that is cudf-polars for CUDA 13, which needs NVIDIA driver 580 or newer. It comes from the RAPIDS nightly index, which holds the cudf-polars 26.12 nightlies until 26.12 is released, and the release after that. For an older driver, install the CUDA 12 build instead:

```yaml
worker:
  gpu:
    requirements: |
      --extra-index-url https://pypi.anaconda.org/rapidsai-wheels-nightly/simple
      cudf-polars-cu12>=26.12.0a0,<26.13
      nvidia-ml-py>=12
```

cudf-polars needs Python 3.12 or later, which the default `runtime.composed.runtime` image has. Each worker installs cudf-polars and its CUDA libraries when it starts, which takes a while. The prebuilt runtime ignores `worker.gpu.requirements`: install these packages in its image instead, which also makes workers start faster.

### NVLink

GPUs exchange data over NVLink only from GPU memory that they can share with each other. With cudf-polars' default memory pool, they exchange data through host memory or the network instead, even between the GPUs of one worker.

Between the GPUs of one worker, a pool on top of `cudaMalloc` can be shared. Set it with the environment variables that cudf-polars reads its memory pool from. This pool takes its whole size up front, here 72 GiB, about 90% of the memory of an H100:

```yaml
worker:
  deployment:
    runtimeContainer:
      env:
        - name: CUDF_POLARS__MEMORY_RESOURCE_CONFIG__QUALNAME
          value: rmm.mr.PoolMemoryResource
        - name: CUDF_POLARS__MEMORY_RESOURCE_CONFIG__OPTIONS
          value: '{"upstream_mr": {"qualname": "rmm.mr.CudaMemoryResource"}, "initial_pool_size": 77309411328, "maximum_pool_size": 77309411328}'
```

Between nodes, the memory has to come from a pool that exports fabric handles, and those need an IMEX channel. On a Multi-Node NVLink system such as GB200 NVL72, a ComputeDomain of the [NVIDIA DRA driver for GPUs](https://github.com/NVIDIA/k8s-dra-driver-gpu) provides the IMEX channels. Enable it to have the chart create a ComputeDomain, give every worker a channel from it and set up the memory pool:

```yaml
worker:
  gpu:
    enabled: true
    count: 4
    computeDomain:
      enabled: true
      # 90% of a GPU with 186 GB of memory, as cudf-polars' default pool keeps at most
      releaseThreshold: 167400000000
```

The GPUs then exchange data over NVLink within a node and between the nodes of an NVLink domain. Without an IMEX channel, creating this pool fails, and so does every GPU query.

NVLink only connects the nodes of one NVLink clique, such as one NVL72 rack, which the `nvidia.com/gpu.clique` node label names. So the workers only run on nodes with that label, and all in the clique of the first worker. Workers that don't fit in that clique stay pending.

By default, the DRA driver gives the IMEX channel of a node to one pod, so each node runs at most one worker. Give each worker all GPUs of its node, because no other worker can use the rest. With the driver's alpha `ComputeDomainChannelReservations` feature gate, the workers on a node share its channel, so several workers can run on one node. This only applies to a ComputeDomain created after the gate was enabled. See [Run several workload pods per node](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/guides/compute-domain-workloads/#run-several-workload-pods-per-node).

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| Polars | <developers@polars.tech> | <https://github.com/polars-inc> |

## Source Code

* <https://github.com/pola-rs/polars>
* <https://github.com/polars-inc/helm-charts>

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| nameOverride | string | `""` | Override the name of the chart |
| fullnameOverride | string | `""` | Override the full name of the chart |
| podLabels | object | `{}` | Common labels for all resources |
| podAnnotations | object | `{}` | Common annotations for all resources |
| clusterId | string | `""` | Identifier of the cluster, e.g. `prod-eu-1`. This ID is used to identify the cluster in a multi-tenant environment. Defaults to "helm namespace/helm release name" if not set. |
| clusterDomain | string | `"cluster.local"` | Kubernetes cluster DNS domain (the suffix used in `<svc>.<ns>.svc.<domain>`). Override this if your cluster uses a non-default domain. |
| acceptEula | bool | `false` | To use this Helm Chart with an Enterprise license (offline), you must accept the EULA. If you don't accept the EULA, this chart creates a single deployment that prints the EULA. |
| license.onPrem.licenseData.enabled | bool | `false` | Enable persistent volume claim for the license data. |
| license.onPrem.licenseData.create | bool | `true` | Create the PVC resource. Set to false if you want to use an existing PVC. |
| license.onPrem.licenseData.existingClaimName | string | `""` | Override the PVC name. Defaults to "{{ fullname }}-on-prem-license-certificate". |
| license.onPrem.licenseData.storageClassName | string | `""` | storageClassName is the name of the StorageClass required by the claim. More info: https://kubernetes.io/docs/concepts/storage/persistent-volumes#class-1 |
| license.onPremEnterprise.secretName | string | `""` | Name of the Secret that holds the Enterprise license file. |
| license.onPremEnterprise.secretProperty | string | `""` | Key in that Secret that holds the license file (e.g. license.json). |
| license.licenseServer.enabled | bool | `false` | Enable connecting to offline Polars license server. |
| license.licenseServer.uri | string | `"https://license-server.polars.svc.cluster.local:50051"` | URI of the license server. |
| imagePullSecrets | list | `[]` | ImagePullSecrets is an optional list of references to secrets in the same namespace to use for pulling any of the images used by this PodSpec. If specified, these secrets will be passed to individual puller implementations for them to use. More info: https://kubernetes.io/docs/concepts/containers/images#specifying-imagepullsecrets-on-a-pod |
| runtime.prebuilt.command | list | `[]` | Entrypoint array. Not executed within a shell. The container image's ENTRYPOINT is used if this is not provided. Variable references $(VAR_NAME) are expanded using the container's environment. If a variable cannot be resolved, the reference in the input string will be unchanged. Double $$ are reduced to a single $, which allows for escaping the $(VAR_NAME) syntax: i.e. "$$(VAR_NAME)" will produce the string literal "$(VAR_NAME)". Escaped references will never be expanded, regardless of whether the variable exists or not. Cannot be updated. More info: https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/#running-a-command-in-a-shell |
| runtime.prebuilt.args | list | `[]` | Arguments to the entrypoint. The container image's CMD is used if this is not provided. Variable references $(VAR_NAME) are expanded using the container's environment. If a variable cannot be resolved, the reference in the input string will be unchanged. Double $$ are reduced to a single $, which allows for escaping the $(VAR_NAME) syntax: i.e. "$$(VAR_NAME)" will produce the string literal "$(VAR_NAME)". Escaped references will never be expanded, regardless of whether the variable exists or not. Cannot be updated. More info: https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/#running-a-command-in-a-shell |
| runtime.prebuilt.workingDir | string | `""` | Container's working directory. If not specified, the container runtime's default will be used, which might be configured in the container image. Cannot be updated. |
| runtime.prebuilt.runtime.repository | string | `"your-prebuilt-image"` | Container image name. More info: https://kubernetes.io/docs/concepts/containers/images |
| runtime.prebuilt.runtime.tag | string | `""` | Container image tag. More info: https://kubernetes.io/docs/concepts/containers/images |
| runtime.prebuilt.runtime.pullPolicy | string | `""` | Image pull policy. One of Always, Never, IfNotPresent. Defaults to Always if :latest tag is specified, or IfNotPresent otherwise. Cannot be updated. More info: https://kubernetes.io/docs/concepts/containers/images#updating-images |
| runtime.composed.dist.repository | string | `"polarsinc/polars-nanook-compute"` | Container image name. More info: https://kubernetes.io/docs/concepts/containers/images |
| runtime.composed.dist.tag | string | `""` | Container image tag. More info: https://kubernetes.io/docs/concepts/containers/images |
| runtime.composed.dist.pullPolicy | string | `"IfNotPresent"` | Image pull policy. One of Always, Never, IfNotPresent. Defaults to Always if :latest tag is specified, or IfNotPresent otherwise. Cannot be updated. More info: https://kubernetes.io/docs/concepts/containers/images#updating-images |
| runtime.composed.runtime.repository | string | `"python"` | Container image name. More info: https://kubernetes.io/docs/concepts/containers/images |
| runtime.composed.runtime.tag | string | `"3.13.9-slim-bookworm"` | Container image tag. More info: https://kubernetes.io/docs/concepts/containers/images |
| runtime.composed.runtime.pullPolicy | string | `""` | Image pull policy. One of Always, Never, IfNotPresent. Defaults to Always if :latest tag is specified, or IfNotPresent otherwise. Cannot be updated. More info: https://kubernetes.io/docs/concepts/containers/images#updating-images |
| runtime.composed.imageVolume.enabled | bool | `false` | Mount the Polars distribution image read-only as an OCI image volume instead of copying it into an emptyDir with an init container, which removes the copy and its writeback from pod startup. Only enable this where the cluster supports image volumes: Kubernetes 1.33 or later with a container runtime that implements them (containerd 2.1 or later, CRI-O 1.31 or later). |
| telemetry.otlpEndpoint | string | `""` | Endpoint to send OTLP traces and metrics to. |
| logLevel | string | `"info"` | One of "off", "error", "warn", "info", "debug", "trace". |
| workerHeartbeatIntervalSecs | int | `5` | Heartbeat interval between polars workers and the scheduler in seconds. |
| disableHostMetrics | bool | `false` | Disable host metrics collection for the dashboard |
| anonymousResults | object | `{"abs":{"enabled":false,"endpoint":"az://my-storage-location/path/to/dir","options":[],"presignDuration":"8h"},"gcs":{"enabled":false,"endpoint":"gs://my-storage-location/path/to/dir","options":[],"presignDuration":"8h"},"s3":{"enabled":false,"endpoint":"s3://my-bucket/path/to/dir","options":[],"presignDuration":"8h"},"sharedFilesystem":{"enabled":false,"path":"/mnt/nfs/anonymous-results"},"temporaryStorage":{"enabled":false,"presignDuration":"8h","presignEndpointUrl":"http://localhost:8333"}}` | Ephemeral storage for queries that don't specify a result location. Recommended to use S3 storage for persistence of results, but a volume claim may also be used. The compute plane does not automatically clean up anonymous results. |
| anonymousResults.s3 | object | `{"enabled":false,"endpoint":"s3://my-bucket/path/to/dir","options":[],"presignDuration":"8h"}` | Configure AWS S3 storage as anonymous results location. |
| anonymousResults.s3.enabled | bool | `false` | Enable AWS S3 storage for anonymous results. |
| anonymousResults.s3.endpoint | string | `"s3://my-bucket/path/to/dir"` | The entire S3 URI. If the storage location requires authentication, make sure to provide the credentials in the options field. |
| anonymousResults.s3.presignDuration | string | `"8h"` | The duration for which anonymous results should be presigned for. Either an ISO 8601 duration format or a jiff friendly duration format (see https://docs.rs/jiff/0.2.18/jiff/fmt/friendly/). e.g., 5 secs. e.g., PT5S. |
| anonymousResults.s3.options | list | `[]` | Storage options for the AWS S3 storage location. These correspond to Object Store's `AmazonS3ConfigKey`. More info: https://docs.rs/object_store/latest/object_store/aws/enum.AmazonS3ConfigKey.html |
| anonymousResults.temporaryStorage | object | `{"enabled":false,"presignDuration":"8h","presignEndpointUrl":"http://localhost:8333"}` | Configure using quick-start temporary storage server |
| anonymousResults.temporaryStorage.enabled | bool | `false` | This will be removed in version 4.0.0. use `.collect()` on a polars query instead or set up anonymous results using s3/abc/gcp/sharedfs. Enable temporary S3 storage for anonymous results. This will deploy a seaweedfs mini deployment. |
| anonymousResults.temporaryStorage.presignDuration | string | `"8h"` | The duration for which anonymous results should be presigned for. Either an ISO 8601 duration format or a jiff friendly duration format (see https://docs.rs/jiff/0.2.18/jiff/fmt/friendly/). e.g., 5 secs. e.g., PT5S. |
| anonymousResults.abs | object | `{"enabled":false,"endpoint":"az://my-storage-location/path/to/dir","options":[],"presignDuration":"8h"}` | Configure Azure Blob Storage as anonymous results location. |
| anonymousResults.abs.enabled | bool | `false` | Enable Azure Blob Storage for anonymous results. |
| anonymousResults.abs.endpoint | string | `"az://my-storage-location/path/to/dir"` | The entire Azure Blob Storage URI. If the storage location requires authentication, make sure to provide the credentials in the options field. |
| anonymousResults.abs.presignDuration | string | `"8h"` | The duration for which anonymous results should be presigned for. Either an ISO 8601 duration format or a jiff friendly duration format (see https://docs.rs/jiff/0.2.18/jiff/fmt/friendly/). e.g., 5 secs. e.g., PT5S. |
| anonymousResults.abs.options | list | `[]` | Storage options for the Azure Blob Storage location. These correspond to Object Store's `AzureConfigKey`. More info: https://docs.rs/object_store/latest/object_store/azure/enum.AzureConfigKey.html |
| anonymousResults.gcs | object | `{"enabled":false,"endpoint":"gs://my-storage-location/path/to/dir","options":[],"presignDuration":"8h"}` | Configure Google Cloud Storage as anonymous results location. |
| anonymousResults.gcs.enabled | bool | `false` | Enable Google Cloud storage for anonymous results. |
| anonymousResults.gcs.endpoint | string | `"gs://my-storage-location/path/to/dir"` | The entire Google Cloud Storage URI. If this storage location requires authentication, make sure to provide the credentials in the options field. |
| anonymousResults.gcs.presignDuration | string | `"8h"` | The duration for which anonymous results should be presigned for. Either an ISO 8601 duration format or a jiff friendly duration format (see https://docs.rs/jiff/0.2.18/jiff/fmt/friendly/). e.g., 5 secs. e.g., PT5S. |
| anonymousResults.gcs.options | list | `[]` | Storage options for the Google Cloud Storage location. These correspond to Object Store's `GoogleConfigKey`. More info: https://docs.rs/object_store/latest/object_store/gcp/enum.GoogleConfigKey.html |
| anonymousResults.sharedFilesystem | object | `{"enabled":false,"path":"/mnt/nfs/anonymous-results"}` | Configure a shared filesystem path for anonymous results (e.g. an NFS or CSI driver mount). You must mount the volume yourself on both the workers (which write the results) and the scheduler (which deletes them), using worker.deployment.volumes / worker.deployment.runtimeContainer.volumeMounts and the scheduler.deployment equivalents. The path must match the location mounted on the client, since the cluster returns the exact written paths back to the client. |
| anonymousResults.sharedFilesystem.enabled | bool | `false` | Enable shared filesystem for anonymous results. |
| anonymousResults.sharedFilesystem.path | string | `"/mnt/nfs/anonymous-results"` | The filesystem path where anonymous results will be stored. Must correspond to a mounted volume and match the path mounted on the client. |
| allowLocalSinks | bool | `true` | Disabling this option prevents the worker from writing to local disk. It is currently not possible to configure which sink locations are allowed. Users can alternatively configure sinks that write to S3. More info: https://docs.pola.rs/user-guide/io/cloud-storage/#writing-to-cloud-storage |
| allowLocalScans | bool | `false` | Disabling this option prevents the worker from reading from local disk. It is currently not possible to configure which scan locations are allowed. Users can alternatively configure scans that read from S3. More info: https://docs.pola.rs/user-guide/io/cloud-storage/#reading-from-cloud-storage |
| denyAnonymousUsers | bool | `false` | Enabling this option ensures that all queries must be sent with a set username. |
| workersPerQuery | object | `{"default":null,"max":null}` | How many workers each query gets. |
| workersPerQuery.default | string | `nil` | Number of workers a query uses when it does not request a count itself. This is also the number of workers the query is planned for, and the capacity requested from the autoscaler. Defaults to the worker replica count of this release for a fixed-size cluster; must be set when `scaling.enabled` is true. |
| workersPerQuery.max | string | `nil` | Upper bound on the number of workers a single query may use. A query asking for more is capped at this value with a warning. Leave unset for no explicit cap; an autoscaled pool is still bounded by `scaling.maxReplicas`. |
| scaling | object | `{"enabled":false,"maxReplicas":null,"minReplicas":0,"rbac":{"create":true}}` | Autoscale the worker pool between a minimum and maximum size, based on the summed worker demand of running queries. The scheduler scales this release's worker Deployment through its scale subresource. When disabled, the cluster is a fixed size (worker.deployment.replicaCount) and must be scaled externally if needed. |
| scaling.enabled | bool | `false` | Enable autoscaling of the worker pool. |
| scaling.minReplicas | int | `0` | Minimum number of worker replicas to scale down to. |
| scaling.maxReplicas | string | `nil` | Maximum number of worker replicas to scale up to. Leave unset for unbounded. |
| scaling.rbac.create | bool | `true` | Create the Role and RoleBinding that grant the scheduler access to the worker Deployment's scale subresource. Set to false to provision equivalent RBAC yourself. |
| shuffleData | object | `{"abs":{"enabled":false,"endpoint":"az://my-storage-location/path/to/dir","options":[]},"ephemeralVolumeClaim":{"enabled":false,"size":"125Gi","storageClassName":"hostpath"},"gcs":{"enabled":false,"endpoint":"gs://my-storage-location/path/to/dir","options":[]},"s3":{"enabled":false,"endpoint":"s3://my-storage-location/path/to/dir","options":[]},"sharedFilesystem":{"enabled":false,"path":"/mnt/nfs/shuffle-data"},"sharedPersistentVolumeClaim":{"create":true,"enabled":false,"existingClaimName":"","size":"125Gi","storageClassName":""}}` | Ephemeral storage for shuffle data. |
| shuffleData.ephemeralVolumeClaim | object | `{"enabled":false,"size":"125Gi","storageClassName":"hostpath"}` | Configure ephemeral storage for shuffle data. |
| shuffleData.ephemeralVolumeClaim.enabled | bool | `false` | Enable ephemeral volume claim for shuffle data. |
| shuffleData.ephemeralVolumeClaim.storageClassName | string | `"hostpath"` | storageClassName is the name of the StorageClass required by the claim. More info: https://kubernetes.io/docs/concepts/storage/persistent-volumes#class-1 |
| shuffleData.ephemeralVolumeClaim.size | string | `"125Gi"` | Size of the volume requested by the claim. More info: https://kubernetes.io/docs/concepts/storage/persistent-volumes#capacity |
| shuffleData.sharedPersistentVolumeClaim | object | `{"create":true,"enabled":false,"existingClaimName":"","size":"125Gi","storageClassName":""}` | Shared persistent storage for shuffle data. |
| shuffleData.sharedPersistentVolumeClaim.enabled | bool | `false` | Enable shared persistent volume claim for shuffle data. |
| shuffleData.sharedPersistentVolumeClaim.create | bool | `true` | Create the PVC resource. Set to false if you want to use an existing PVC. |
| shuffleData.sharedPersistentVolumeClaim.existingClaimName | string | `""` | Override the PVC name. Defaults to "{{ fullname }}-polars-shuffle-data". |
| shuffleData.sharedPersistentVolumeClaim.storageClassName | string | `""` | storageClassName is the name of the StorageClass required by the claim. More info: https://kubernetes.io/docs/concepts/storage/persistent-volumes#class-1 |
| shuffleData.sharedPersistentVolumeClaim.size | string | `"125Gi"` | Size of the volume requested by the claim. More info: https://kubernetes.io/docs/concepts/storage/persistent-volumes#capacity |
| shuffleData.s3 | object | `{"enabled":false,"endpoint":"s3://my-storage-location/path/to/dir","options":[]}` | Configure AWS S3 storage as shuffle data location. |
| shuffleData.s3.enabled | bool | `false` | Enable AWS S3 storage for shuffle data. |
| shuffleData.s3.endpoint | string | `"s3://my-storage-location/path/to/dir"` | The entire AWS S3 URI. If the storage location requires authentication, make sure to provide the credentials in the options field. |
| shuffleData.s3.options | list | `[]` | Storage options for the AWS S3 storage location. These correspond to Object Store's `AmazonS3ConfigKey`. More info: https://docs.rs/object_store/latest/object_store/aws/enum.AmazonS3ConfigKey.html |
| shuffleData.abs | object | `{"enabled":false,"endpoint":"az://my-storage-location/path/to/dir","options":[]}` | Configure Azure Blob Storage as shuffle data location. |
| shuffleData.abs.enabled | bool | `false` | Enable Azure Blob Storage for shuffle data. |
| shuffleData.abs.endpoint | string | `"az://my-storage-location/path/to/dir"` | The entire Azure Blob Storage URI. If the storage location requires authentication, make sure to provide the credentials in the options field. |
| shuffleData.abs.options | list | `[]` | Storage options for the Azure Blob Storage location. These correspond to Object Store's `AzureConfigKey`. More info: https://docs.rs/object_store/latest/object_store/azure/enum.AzureConfigKey.html |
| shuffleData.gcs | object | `{"enabled":false,"endpoint":"gs://my-storage-location/path/to/dir","options":[]}` | Configure Google Cloud Storage as shuffle data location. |
| shuffleData.gcs.enabled | bool | `false` | Enable Google Cloud storage for shuffle data. |
| shuffleData.gcs.endpoint | string | `"gs://my-storage-location/path/to/dir"` | The entire Google Cloud Storage URI. If this storage location requires authentication, make sure to provide the credentials in the options field. |
| shuffleData.gcs.options | list | `[]` | Storage options for the Google Cloud Storage location. These correspond to Object Store's `GoogleConfigKey`. More info: https://docs.rs/object_store/latest/object_store/gcp/enum.GoogleConfigKey.html |
| shuffleData.sharedFilesystem | object | `{"enabled":false,"path":"/mnt/nfs/shuffle-data"}` | Configure a shared filesystem path for shuffle data (e.g. an NFS or CSI driver mount). Intended for shared network filesystems where all workers access the same path. You must mount the volume yourself using worker.deployment.volumes and worker.deployment.runtimeContainer.volumeMounts. |
| shuffleData.sharedFilesystem.enabled | bool | `false` | Enable shared filesystem for shuffle data. |
| shuffleData.sharedFilesystem.path | string | `"/mnt/nfs/shuffle-data"` | The filesystem path where shuffle data will be stored. Must correspond to a mounted volume on a shared network filesystem. |
| checkpoint | object | `{"period":"20m"}` | Checkpointing for queries. Checkpointing is enabled automatically whenever a checkpointData location is configured below; the scheduler then periodically checkpoints completed stages so queries can resume after failures. |
| checkpoint.period | string | `"20m"` | Period at which checkpoints will be created. If the period has passed after a stage has completed, a checkpoint will be created. Accepts either a jiff friendly duration (e.g. `5s`, see https://docs.rs/jiff/latest/jiff/fmt/friendly/) or an ISO 8601 duration (e.g. `PT5S`). |
| checkpointData.sharedPersistentVolumeClaim | object | `{"create":true,"enabled":false,"existingClaimName":"","size":"125Gi","storageClassName":""}` | Shared persistent storage for checkpoint data. |
| checkpointData.sharedPersistentVolumeClaim.enabled | bool | `false` | Enable shared persistent volume claim for checkpoint data. |
| checkpointData.sharedPersistentVolumeClaim.create | bool | `true` | Create the PVC resource. Set to false if you want to use an existing PVC. |
| checkpointData.sharedPersistentVolumeClaim.existingClaimName | string | `""` | Override the PVC name. Defaults to "{{ fullname }}-polars-checkpoint-data". |
| checkpointData.sharedPersistentVolumeClaim.storageClassName | string | `""` | storageClassName is the name of the StorageClass required by the claim. More info: https://kubernetes.io/docs/concepts/storage/persistent-volumes#class-1 |
| checkpointData.sharedPersistentVolumeClaim.size | string | `"125Gi"` | Size of the volume requested by the claim. More info: https://kubernetes.io/docs/concepts/storage/persistent-volumes#capacity |
| checkpointData.s3 | object | `{"enabled":false,"endpoint":"s3://my-storage-location/path/to/dir","options":[]}` | Configure AWS S3 storage as checkpoint location. |
| checkpointData.s3.enabled | bool | `false` | Enable AWS S3 storage for checkpoint data. |
| checkpointData.s3.endpoint | string | `"s3://my-storage-location/path/to/dir"` | The entire AWS S3 URI. If the storage location requires authentication, make sure to provide the credentials in the options field. |
| checkpointData.s3.options | list | `[]` | Storage options for the AWS S3 storage location. These correspond to Object Store's `AmazonS3ConfigKey`. More info: https://docs.rs/object_store/latest/object_store/aws/enum.AmazonS3ConfigKey.html |
| checkpointData.abs | object | `{"enabled":false,"endpoint":"az://my-storage-location/path/to/dir","options":[]}` | Configure Azure Blob Storage as checkpoint location. |
| checkpointData.abs.enabled | bool | `false` | Enable Azure Blob Storage for checkpoint data. |
| checkpointData.abs.endpoint | string | `"az://my-storage-location/path/to/dir"` | The entire Azure Blob Storage URI. If the storage location requires authentication, make sure to provide the credentials in the options field. |
| checkpointData.abs.options | list | `[]` | Storage options for the Azure Blob Storage location. These correspond to Object Store's `AzureConfigKey`. More info: https://docs.rs/object_store/latest/object_store/azure/enum.AzureConfigKey.html |
| checkpointData.gcs | object | `{"enabled":false,"endpoint":"gs://my-storage-location/path/to/dir","options":[]}` | Configure Google Cloud Storage as checkpoint location. |
| checkpointData.gcs.enabled | bool | `false` | Enable Google Cloud storage for checkpoint data. |
| checkpointData.gcs.endpoint | string | `"gs://my-storage-location/path/to/dir"` | The entire Google Cloud Storage URI. If this storage location requires authentication, make sure to provide the credentials in the options field. |
| checkpointData.gcs.options | list | `[]` | Storage options for the Google Cloud Storage location. These correspond to Object Store's `GoogleConfigKey`. More info: https://docs.rs/object_store/latest/object_store/gcp/enum.GoogleConfigKey.html |
| checkpointData.sharedFilesystem | object | `{"enabled":false,"path":"/mnt/nfs/checkpoint-data"}` | Configure a shared filesystem path for checkpoint data (e.g. an NFS or CSI driver mount). Intended for shared network filesystems where all workers access the same path. You must mount the volume yourself using worker.deployment.volumes and worker.deployment.runtimeContainer.volumeMounts. |
| checkpointData.sharedFilesystem.enabled | bool | `false` | Enable shared filesystem for checkpoint data. |
| checkpointData.sharedFilesystem.path | string | `"/mnt/nfs/checkpoint-data"` | The filesystem path where checkpoint data will be stored. Must correspond to a mounted volume on a shared network filesystem. |
| temporaryData | object | `{"ephemeralVolumeClaim":{"enabled":false,"size":"125Gi","storageClassName":"hostpath"}}` | Ephemeral storage for temporary data used in polars, including out-of-core spill files (see `worker.outOfCore`). Recommended to use some host local SSD storage for better performance. |
| temporaryData.ephemeralVolumeClaim | object | `{"enabled":false,"size":"125Gi","storageClassName":"hostpath"}` | Configure ephemeral storage for temporary data. |
| temporaryData.ephemeralVolumeClaim.enabled | bool | `false` | Enable ephemeral volume claim for temporary data. |
| temporaryData.ephemeralVolumeClaim.storageClassName | string | `"hostpath"` | storageClassName is the name of the StorageClass required by the claim. More info: https://kubernetes.io/docs/concepts/storage/persistent-volumes#class-1 |
| temporaryData.ephemeralVolumeClaim.size | string | `"125Gi"` | Size of the volume requested by the claim. More info: https://kubernetes.io/docs/concepts/storage/persistent-volumes#capacity |
| observatory.maxMetricsBytesTotal | int | `104857600` | Maximum number of bytes for host metrics storage |
| observatory.persistentVolumeClaim.enabled | bool | `false` | Enable a persistent volume claim |
| observatory.persistentVolumeClaim.create | bool | `true` | Create the PVC resource. Set to false if you want to use an existing PVC. |
| observatory.persistentVolumeClaim.existingClaimName | string | `""` | Override the PVC name. Defaults to "{{ fullname }}-polars-observatory-data". |
| observatory.persistentVolumeClaim.storageClassName | string | `""` | storageClassName is the name of the StorageClass required by the claim. More info: https://kubernetes.io/docs/concepts/storage/persistent-volumes#class-1 |
| observatory.persistentVolumeClaim.size | string | `"1Gi"` | Size of the volume requested by the claim. More info: https://kubernetes.io/docs/concepts/storage/persistent-volumes#capacity |
| observatory.persistentVolumeClaim.retainOnUninstall | bool | `true` | Keep the created PVC (and so its data) when the release is uninstalled. More info: https://helm.sh/docs/howto/charts_tips_and_tricks/#tell-helm-not-to-uninstall-a-resource |
| lineage.enabled | bool | `false` | Enable support for lineage exporting to a specific endpoint |
| lineage.transport.http.endpoint | string | `"http://marquez.default.svc.cluster.local:5000"` | Transport protocol to use for lineage export |
| worker.extras.hdfs.enabled | bool | `false` | Whether to enable support for HDFS |
| worker.extras.pyiceberg.enabled | bool | `false` | Whether to enable support for pyiceberg. For metadata access, two python packages must be installed on the worker virtual environment, i.e. hdfs-native and pyiceberg. Use a prebuilt image or .Values.runtime.composed.requirements. |
| worker.gpu | object | `{"computeDomain":{"enabled":false,"releaseThreshold":null},"count":1,"enabled":false,"requirements":"--extra-index-url https://pypi.anaconda.org/rapidsai-wheels-nightly/simple\ncudf-polars-cu13>=26.12.0a0,<26.13\nnvidia-ml-py>=12\n","resourceName":"nvidia.com/gpu"}` | Run queries on NVIDIA GPUs with cudf-polars. A query runs on the GPUs when it passes `engine="gpu"` to `.remote()`. GPU support is unstable. The cluster needs the NVIDIA device plugin, which the NVIDIA GPU Operator installs. |
| worker.gpu.enabled | bool | `false` | Whether every worker requests GPUs and runs GPU queries. |
| worker.gpu.count | int | `1` | Number of GPUs per worker. The worker runs one cudf-polars process per GPU. |
| worker.gpu.resourceName | string | `"nvidia.com/gpu"` | Extended resource that the GPUs are requested as. Change it when the device plugin advertises GPUs under another name. |
| worker.gpu.requirements | string | `"--extra-index-url https://pypi.anaconda.org/rapidsai-wheels-nightly/simple\ncudf-polars-cu13>=26.12.0a0,<26.13\nnvidia-ml-py>=12\n"` | Python requirements that the workers install in the composed runtime, in addition to `runtime.composed.requirements`. Install `cudf-polars-cu13` for NVIDIA driver 580 or newer, or `cudf-polars-cu12` for older drivers, never both. cudf-polars needs Python 3.12 or later. The RAPIDS nightly index holds the cudf-polars 26.12 nightlies, and the 26.12 releases once they are out. With the prebuilt runtime, install these in the image instead. |
| worker.gpu.computeDomain | object | `{"enabled":false,"releaseThreshold":null}` | Exchange data between GPUs over NVLink, also between the nodes of a Multi-Node NVLink system such as GB200 NVL72. See [NVLink](#nvlink). |
| worker.gpu.computeDomain.enabled | bool | `false` | Whether to create a ComputeDomain, give every worker an IMEX channel from it, keep the workers in one NVLink clique, and have cudf-polars allocate GPU memory from a pool that UCX can share over NVLink. Needs the NVIDIA DRA driver for GPUs with ComputeDomains. Each node runs at most one worker, unless the driver's `ComputeDomainChannelReservations` feature gate is enabled. See [NVLink](#nvlink). |
| worker.gpu.computeDomain.releaseThreshold | string | `nil` | Size in bytes above which the memory pool of a GPU returns free memory to the GPU. cudf-polars' default pool uses 90% of the GPU's memory. Unset, the pool keeps all the memory it has taken. |
| worker.outOfCore | object | `{"diskBudgetMB":null,"memoryBudgetFraction":null,"memoryBudgetMB":null,"oomKillThresholdMB":null,"spillDir":"/app/temporary_data/spill"}` | Out-of-core execution: when memory runs low, workers spill data to disk instead of running out of memory. |
| worker.outOfCore.spillDir | string | `"/app/temporary_data/spill"` | Directory for spill files. The default is on the `temporaryData` volume. Sets `POLARS_OOC_SPILL_DIR`. |
| worker.outOfCore.memoryBudgetFraction | string | `nil` | Start spilling when memory use exceeds this fraction of the container memory limit, or of the node memory without a limit. Leave unset for the Polars default (0.8). Sets `POLARS_OOC_MEMORY_BUDGET_FRACTION`. |
| worker.outOfCore.memoryBudgetMB | string | `nil` | Start spilling when memory use exceeds this many MB (10^6 bytes). When both budgets are set, the lower one applies. Leave unset for no fixed cap. Sets `POLARS_OOC_MEMORY_BUDGET_MB`. |
| worker.outOfCore.diskBudgetMB | string | `nil` | Abort a query when its spill files exceed this many MB (10^6 bytes). Leave unset for the Polars default (64000). Sets `POLARS_OOC_DISK_BUDGET_MB`. |
| worker.outOfCore.oomKillThresholdMB | string | `nil` | Abort a task when its memory use exceeds this many MB (10^6 bytes), so the worker reports an out-of-memory error instead of the kernel killing the whole pod. Leave unset for about 95% of the container memory limit, or of the node allocatable memory without a limit. Sets `POLARS_OOMKILL_THRESHOLD_MB`. |
| worker.serviceAccount.create | bool | `false` | Whether to create a service account. |
| worker.serviceAccount.name | string | `""` | The name of the service account to bind the leader election role binding to when create is false. Ignored if create is true. Defaults to "default" if not set. |
| worker.serviceAccount.automount | bool | `true` | AutomountServiceAccountToken indicates whether pods running as this service account should have an API token automatically mounted. Can be overridden at the pod level. |
| worker.deployment.replicaCount | int | `2` | Number of polars worker replicas. |
| worker.deployment.podAnnotations | object | `{}` | Additional annotations to add to the scheduler pod. |
| worker.deployment.podLabels | object | `{}` | Additional labels to add to the scheduler pod. |
| scheduler.services.internal.type | string | `"ClusterIP"` | type determines how the Service is exposed. Defaults to ClusterIP. Valid options are ClusterIP, NodePort, and LoadBalancer. "ClusterIP" allocates a cluster-internal IP address for load-balancing to endpoints. Endpoints are determined by the selector or if that is not specified, by manual construction of an Endpoints object or EndpointSlice objects. If clusterIP is "None", no virtual IP is allocated and the endpoints are published as a set of endpoints rather than a virtual IP. "NodePort" builds on ClusterIP and allocates a port on every node which routes to the same endpoints as the clusterIP. "LoadBalancer" builds on NodePort and creates an external load-balancer (if supported in the current cloud) which routes to the same endpoints as the clusterIP. "ExternalName" aliases this service to the specified externalName. Several other fields do not apply to ExternalName services. More info: https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types |
| scheduler.services.internal.annotations | object | `{}` | Additional annotations on the service object. Used by some controllers to setup TLS termination or load balancers. |
| scheduler.services.scheduler.type | string | `"ClusterIP"` | type determines how the Service is exposed. Defaults to ClusterIP. Valid options are ClusterIP, NodePort, and LoadBalancer. "ClusterIP" allocates a cluster-internal IP address for load-balancing to endpoints. Endpoints are determined by the selector or if that is not specified, by manual construction of an Endpoints object or EndpointSlice objects. If clusterIP is "None", no virtual IP is allocated and the endpoints are published as a set of endpoints rather than a virtual IP. "NodePort" builds on ClusterIP and allocates a port on every node which routes to the same endpoints as the clusterIP. "LoadBalancer" builds on NodePort and creates an external load-balancer (if supported in the current cloud) which routes to the same endpoints as the clusterIP. "ExternalName" aliases this service to the specified externalName. Several other fields do not apply to ExternalName services. More info: https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types |
| scheduler.services.scheduler.annotations | object | `{}` | Additional annotations on the service object. Used by some controllers to setup TLS termination or load balancers. |
| scheduler.services.observatory.type | string | `"ClusterIP"` | type determines how the Service is exposed. Defaults to ClusterIP. Valid options are ClusterIP, NodePort, and LoadBalancer. "ClusterIP" allocates a cluster-internal IP address for load-balancing to endpoints. Endpoints are determined by the selector or if that is not specified, by manual construction of an Endpoints object or EndpointSlice objects. If clusterIP is "None", no virtual IP is allocated and the endpoints are published as a set of endpoints rather than a virtual IP. "NodePort" builds on ClusterIP and allocates a port on every node which routes to the same endpoints as the clusterIP. "LoadBalancer" builds on NodePort and creates an external load-balancer (if supported in the current cloud) which routes to the same endpoints as the clusterIP. "ExternalName" aliases this service to the specified externalName. Several other fields do not apply to ExternalName services. More info: https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types |
| scheduler.services.observatory.annotations | object | `{}` | Additional annotations on the service object. Used by some controllers to setup TLS termination or load balancers. |
| scheduler.serviceAccount.create | bool | `false` | Whether to create a service account for the scheduler. |
| scheduler.serviceAccount.name | string | `""` | The name of the service account to bind the leader election role binding to when create is false. Ignored if create is true. Defaults to "default" if not set. |
| scheduler.serviceAccount.automount | bool | `true` | AutomountServiceAccountToken indicates whether pods running as this service account should have an API token automatically mounted. Can be overridden at the pod level. |
| scheduler.deployment.podAnnotations | object | `{}` | Additional annotations to add to the scheduler pod. |
| scheduler.deployment.podLabels | object | `{}` | Additional labels to add to the scheduler pod. |
| tests.helmHookDeletePolicy | string | `"hook-succeeded"` | Helm hook delete policy: https://helm.sh/docs/topics/charts_hooks/#hook-deletion-policies |
| tests.serviceAccount.create | bool | `false` | Whether to create a service account. |
| tests.serviceAccount.name | string | `""` | The name of the service account to bind the leader election role binding to when create is false. Ignored if create is true. Defaults to "default" if not set. |
| tests.serviceAccount.automount | bool | `true` | AutomountServiceAccountToken indicates whether pods running as this service account should have an API token automatically mounted. Can be overridden at the pod level. |
| tests.pod.dnsPolicy | string | `""` | Set DNS policy for the pod. Defaults to "ClusterFirst". Valid values are 'ClusterFirstWithHostNet', 'ClusterFirst', 'Default' or 'None'. DNS parameters given in DNSConfig will be merged with the policy selected with DNSPolicy. To have DNS options set along with hostNetwork, you have to specify DNS policy explicitly to 'ClusterFirstWithHostNet'. More info: https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/#pod-s-dns-policy |
