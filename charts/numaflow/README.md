# Numaflow helm chart
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

A Helm chart for installing Numaflow in Kubernetes

## Usage

### PreRequisites

- Install [helm3](https://helm.sh/docs/intro/install/)

### Installation Steps

The following steps will help you install numaflow via helm.

#### Step-1: Add the numaflow helm repository

```bash
helm repo add numaflow https://numaproj.io/helm-charts
```
```bash
helm repo ls

Output:

NAME         URL
numaflow     https://numaproj.io/helm-charts
```

#### Step-2: Install the Numaflow

```bash
helm install numaflow numaflow/numaflow --namespace numaflow-system --create-namespace
```

> **_NOTE:_** By default, numaflow will be installed in Cluster Scope, for namespace scope installation run below command.
> ```bash
> helm install numaflow numaflow/numaflow --namespace numaflow-system --set configs.namespacedScope=true --create-namespace
> ```

> **_NOTE:_** By default, numaflow will be installed latest version chart, to install a specific version, specify the chart version as parameter.
> ```bash
> helm install numaflow numaflow/numaflow --namespace numaflow-system --create-namespace --version 0.0.3
> ```

Output:

```bash
NAME: numaflow
LAST DEPLOYED: Wed Nov 27 10:20:41 2024
NAMESPACE: numaflow-system
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
1. Get the application URL by running these commands:
  kubectl --namespace numaflow-system port-forward svc/numaflow-server 8443
  echo "Visit https://127.0.0.1:8443 to use your application"
```

you have successfully installed Numaflow!!!

### Additional Steps (Verification)
You can run the following commands if you wish to verify if all desired components are installed successfully.

- Check if the numaflow components are running successfully
```bash
kubectl get po -n numaflow-system

Output:

NAME                                   READY   STATUS    RESTARTS   AGE
numaflow-controller-6f764f7958-mfvq7   1/1     Running   0          75s
numaflow-dex-server-c785467c7-c6hqj    1/1     Running   0          75s
numaflow-server-c58445b7b-lxjw4        1/1     Running   0          75s
numaflow-webhook-74477447cc-b255v      1/1     Running   0          75s
```

### Run a simple pipeline
1. Install the [Inter-Step Buffer Service](https://numaflow.numaproj.io/core-concepts/inter-step-buffer-service/) that handles communication between vertices.
    ```bash
    kubectl apply -f https://raw.githubusercontent.com/numaproj/numaflow/main/examples/0-isbsvc-jetstream.yaml
    ```
2. Follow the steps [here](https://numaflow.numaproj.io/quick-start/#creating-a-simple-pipeline) for a running pipeline.

### Uninstalling the Numaflow

```bash
helm uninstall numaflow --namespace numaflow-system
```

### PodDisruptionBudgets

PodDisruptionBudgets are disabled by default and can be enabled independently for the server, controller, Dex server, and validating webhook. For example:

```yaml
server:
  replicaCount: 2
  podDisruptionBudget:
    enabled: true
    minAvailable: 1
```

Set either `minAvailable` or `maxUnavailable`, but not both. To use `maxUnavailable`, set `minAvailable: null`.

### Metrics tab

The Metrics tab in the UI is hidden until the server knows which Prometheus-compatible service to query. Point it at your Prometheus:

```yaml
server:
  metricsProxy:
    url: http://prometheus-operated.monitoring.svc.cluster.local:9090
```

Changing the URL restarts `numaflow-server`, which reads this setting only at startup.

### Others values can be overridden using below configuration.
| Key                                               | Type   | Default                                 | Description                                                                                                              |
|---------------------------------------------------|--------|-----------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| controller.replicaCount                           | string | `1`                                     | The number of controller replicas to run.                                                                                |
| controller.podDisruptionBudget.enabled            | bool   | `false`                                 | Whether to create a PodDisruptionBudget for the controller.                                                              |
| controller.podDisruptionBudget.minAvailable       | int/string | `1`                                  | Minimum number or percentage of controller pods that must remain available.                                              |
| controller.podDisruptionBudget.maxUnavailable     | int/string | `null`                               | Maximum number or percentage of controller pods that may be unavailable.                                                 |
| controller.resources.limits.cpu                   | string | `"500m"`                                | The CPU limits for controller.                                                                                           |
| controller.resources.limits.memory                | string | `"1024Mi"`                              | The memory limits for controller.                                                                                        |
| controller.resources.requests.cpu                 | string | `"100m"`                                | The CPU requests for controller.                                                                                         |
| controller.resources.requests.memory              | string | `"200Mi"`                               | The memory requests for controller.                                                                                      |
| controller.configs.leaderElection.disabled        | bool   | `false`                                 | Whether to disable leader election for the controller, defaults to false                                                 |
| controller.configs.leaderElection.leaseDuration   | string | `15s`                                   | Set leaseDuration                                                                                                        |
| controller.configs.leaderElection.renewDuration   | string | `10s`                                   | Set renewDuration                                                                                                        |
| controller.configs.leaderElection.renewPeriod     | string | `2s`                                    | Set renewPeriod                                                                                                          |
| controller.configMap.name                         | string | `"numaflow-controller-config"`          | Name of the controller-config ConfigMap.                                                                                 |
| controller.configMap.key                          | string | `"controller-config.yaml"`              | Name of config file that will be mounted. Should not be changed.                                            |
| controller.configMap.data                         | object | See values.yaml                        | Full controller configuration to be put into the configmap, written as YAML. Helm templating applies.                   |
| dexServer.image.pullPolicy                        | string | `"Always"`                              | Image Pull policy of dex server for authentication.                                                                      |
| dexServer.image.repository                        | string | `"dexidp/dex"`                          | Image of dex server for authentication.                                                                                  |
| dexServer.image.tag                               | string | `"v2.37.0"`                             | Tag of dex server for authentication.                                                                                    |
| dexServer.replicaCount                            | string | `1`                                     | The number of dex server replicas to run.                                                                                |
| dexServer.podDisruptionBudget.enabled             | bool   | `false`                                 | Whether to create a PodDisruptionBudget for the Dex server.                                                              |
| dexServer.podDisruptionBudget.minAvailable        | int/string | `1`                                  | Minimum number or percentage of Dex server pods that must remain available.                                              |
| dexServer.podDisruptionBudget.maxUnavailable      | int/string | `null`                               | Maximum number or percentage of Dex server pods that may be unavailable.                                                 |
| dexServer.secret.data.GITHUB_CLIENT_ID            | string | `""`                                    | GitHub client ID for authentication.                                                                                     |
| dexServer.secret.data.GITHUB_CLIENT_SECRET        | string | `""`                                    | GitHub client secret for authentication.                                                                                 |
| dexServer.extraEnv                                | list   | `[]`                                     | Additional environment variables for the dex container.                                                                  |
| dexServer.extraVolumes                            | list   | `[]`                                     | Additional volumes to attach to the dex server pod.                                                                      |
| dexServer.extraVolumeMounts                       | list   | `[]`                                     | Additional volumeMounts for the dex container.                                                                           |
| numaflow.image.pullPolicy                         | string | `"Always"`                              | Image Pull policy of numaflow server.                                                                                    |
| numaflow.image.repository                         | string | `"quay.io/numaproj/numaflow"`           | Image of numaflow server.                                                                                                |
| numaflow.image.tag                                | string | `"v1.3.3"`                              | Tag of numaflow server.                                                                                                  |
| server.replicaCount                               | string | `1`                                     | The number of replicas of numaflow-server to run.                                                                        |
| server.podDisruptionBudget.enabled                | bool   | `false`                                 | Whether to create a PodDisruptionBudget for the Numaflow server.                                                         |
| server.podDisruptionBudget.minAvailable           | int/string | `1`                                  | Minimum number or percentage of server pods that must remain available.                                                  |
| server.podDisruptionBudget.maxUnavailable         | int/string | `null`                               | Maximum number or percentage of server pods that may be unavailable.                                                     |
| server.resources.limits.cpu                       | string | `500m`                                  | The CPU limits for numaflow-server.                                                                                      |
| server.resources.limits.memory                    | string | `1024Mi`                                | The memory limits for numaflow-server.                                                                                   |
| server.resources.requests.cpu                     | string | `100m`                                  | The CPU requests for numaflow-server.                                                                                    |
| server.resources.requests.memory                  | string | `200Mi`                                 | The memory requests for numaflow-server.                                                                                 |
| server.configs.insecure                           | bool   | `false`                                 | Whether to disable TLS for UX server.                                                                                    |
| server.configs.insecurePort                       | string | `8080`                                  | Insecure port for numaflow-server, in case insecure is enabled.                                                          |
| server.configs.port                               | string | `8443`                                  | Port to listen on for the numaflow server.                                                                               |
| server.configs.baseHref                           | string | `"/"`                                   | Base href for Numaflow UX server, defaults to '/'.                                                                       |
| server.configs.readOnly                           | bool   | `false`                                 | Whether to run the UX server in read-only mode, defaults to false.                                                       |
| server.configs.authDisable                        | bool   | `true`                                  | Whether to disable authentication and authorization for the UX server, defaults to false.                                |
| server.configs.dexServer                          | string | `"http://numaflow-dex-server:5556/dex"` | The address of the Dex server for authentication.                                                                        |
| server.configs.host                               | string | `"localhost"`                           | The external address of the Numaflow server, used by the default `server.configs.address` template.                    |
| server.configs.address                            | string | `` `{{ .Values.server.configs.host }}:{{ include "server.configs.port" . }}` `` | Template string (rendered with `tpl`) for the Dex redirect address (`server.address`). Override with any literal or template value to avoid the default "<host>:<port>" format. |
| server.configs.cors.allowedOrigins                | string | `""`                                    | The allowed origins for CORS, defaults to ''.                                                                            |
| server.metricsProxy.url                           | string | `""`                                    | URL of the Prometheus-compatible service that backs the Metrics tab in the UI; the tab is hidden when empty.             |
| configs.managedNamespace                          | string | `"numaflow-system"`                     | The namespace that the controller and the UX server watch when "namespaced" is true.                                     |
| configs.namespacedScope                           | bool   | `false`                                 | Whether to run the controller and the UX server in namespaced scope, defaults to false.                                  |
| configs.webhook.enabled                           | bool   | `true`                                  | Whether to deploy numaflow server validating webhook, default to true. Note: deploy only when namespacedScope is false.  |
| configs.webhook.podDisruptionBudget.enabled       | bool   | `false`                                 | Whether to create a PodDisruptionBudget for the validating webhook.                                                      |
| configs.webhook.podDisruptionBudget.minAvailable  | int/string | `1`                                  | Minimum number or percentage of webhook pods that must remain available.                                                 |
| configs.webhook.podDisruptionBudget.maxUnavailable| int/string | `null`                               | Maximum number or percentage of webhook pods that may be unavailable.                                                    |

----------------------------------------------


### SecurityContext

Each deployment can have it's own pod security context, and each container can have its own security context.
This can allow for running numaflow in Pod Security Admission controlled environments. Example:


```yaml
server:
  securityContext:
    runAsGroup: 9737
    runAsNonRoot: true
    runAsUser: 9737
    seccompProfile:
      type: RuntimeDefault
    allowPrivilegeEscalation: false
    capabilities:
      drop: ["ALL"]

  podSecurityContext:
    runAsGroup: 9737
    runAsNonRoot: true
    runAsUser: 9737
    seccompProfile:
      type: RuntimeDefault

  init:
    securityContext:
      runAsGroup: 9737
      runAsNonRoot: true
      runAsUser: 9737
      seccompProfile:
        type: RuntimeDefault
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
```



### Resources

Each container can also have its own resources to ensure compliance with cluster ResourceQuotas. Typically the default
resources are sufficient, but ResourceQuotas can also enforce requiring requests and/or limits on init containers as well

```
server:
  resources:
    limits:
      cpu: 500m
      memory: 1GMi
    requests:
      cpu: 250m
      memory: 256Mi
  init:  # much smaller resource size
    resources:
      limits:
        cpu: 100m
        memory: 128Mi
      requests:
        cpu: 10m
        memory: 64Mi

```


### Dex Configuration

The dex server provided can be configured to point to any OIDC provider, but is configured by default to point to gitlab.
A full dex configuration can be provided by setting `dexServer.configMap.data` as the full YAML configuration.
Helm references may be used within the YAML (being sure to quote to avoid syntax errors) and during template rendering,
the helm fields will be processed and the resulting yaml will be used as the dex configuration.

If your dex has its own SSL certificates or needs system proxies, dex server support mounting additional
volumes via secrets or configmaps  via `dexServer.extraVolumes` and `dexServer.extraVolumeMounts`. You can
then provide additional environment variables via `dexServer.extraEnv` to configure the pod.

```yaml
dexServer:
  extraVolumes:
    - name: ca-cert
      secret:
        defaultMode: 420
        secretName: custom-ca-cert
  # Mount directly into pod SSL Certs to get picked up
  extraVolumeMounts:
    - mountPath: /etc/ssl/certs
      name: ca-cert
  # Or provide direct variable to reference custom cert
  # or other env variables dex could use (ex proxies)
  extraEnv:
    - name: SSL_CERT_FILE
      value: /etc/ssl/certs/my-custom-ca-cert.pem
```

### RBAC
If using a custom OIDC configuration, it is highly probably to need a custom rbac policy to align with external identity provider.
In this scenario the [server RBAC](https://numaflow.numaproj.io/operations/ui/authz/rbac/) can be configured via `server.configs.rbac.policyConfig`
and `server.configs.rbac.policyRules`. Each of these are provided as YAML strings.

```yaml
server:
  configs:
    rbac:
      # See "Configuration" section in numaflow RBAC documentation 
      policyConfig: |
        policy.default: role:readonly
        policy.scopes: groups,email,username
      # See "Rules" section in numaflow RBAC documentation
      policyRules: |
        p, role:admin, *, *, *
        p, role:readonly, *, *, GET
```

### Controller Configuration

The full `numaflow-controller-config` ConfigMap can now be configured
entirely from `values.yaml` by setting `controller.configMap.data`. This can be critical
to set global ISB settings and to configure specific `isbsvc.jetstream.versions`.
Setting versions may be cruicial to working in environments that cannot reach public
docker repositories and rely on internal mirrors with different registry paths.

This is stored as YAML in values.yaml. This allows individual section may be overridden
without having to duplicate everything (ex just change `versions:` but not `settings:`).
Helm template values are allowed within strings and they will be rendered at deploy time.



```yaml
controller:
  configMap:
    data:
      instance: ""
      defaults:
        containerResources: |
          requests:
            memory: "128Mi"
            cpu: "100m"
      isbsvc:
        jetstream:
          settings: |
            max_payload: 68157440
            max_memory_store: -1
            max_file_store: 1TB
          bufferConfig: |
            stream:
              retention: 0
              maxMsgs: 100000
          versions:
            - version: latest
              natsImage: nats:2.12.7
              # Templating example if .Values.global.registry exist in parent charts to point to internal mirror
              metricsExporterImage: "{{ .Values.global.registry }}/natsio/prometheus-nats-exporter:0.19.2"
              configReloaderImage: "{{ .Values.global.registry }}/natsio/nats-server-config-reloader:0.22.4"
              startCommand: /nats-server
```

Overriding `controller.configMap.data` merges with the chart's defaults map-key by map-key (standard Helm
values merging), so you only need to specify the keys you want to change (e.g. just `instance`). Note that
list values (such as `isbsvc.jetstream.versions`) are replaced entirely rather than merged, so if you need to
change the supported NATS versions you must provide the full list.

### Server Address for Dex Redirect

`server.configs.address` produces the `server.address` cmd-params-config entry, which Dex uses to build
the OIDC redirect URI back to the Numaflow server. It is a Helm template string (rendered with `tpl`,
same approach used for `configs.managedNamespace` and the dex/controller configmap data), and defaults to:

```yaml
server:
  configs:
    address: '{{ .Values.server.configs.host }}:{{ include "server.configs.port" . }}'
```

i.e. `"<host>:<port>"`, which assumes the externally routable endpoint listens on the same port as the
in-cluster Service. This breaks down when that's not the case - for example, a VirtualService/ingress/
gateway host that's reachable on 443 while the in-cluster service listens on a different port.

Since `address` is rendered with `tpl`, you can override it with any literal string or a template
referencing other values/helpers, with no port forced onto it:

```yaml
server:
  configs:
    address: https://my-virtualservice-endpoint.{{ .Values.global.domain }}
```
