# Deploy Aqua Server using manifests

## Overview
Aqua Enterprise self-hosted product deployment in a Kubernetes cluster begins with deployment of the server, by using multiple manifest yaml files. Server includes the following components:

Console (Aqua UI)
Gateway
Database (DB). 

You can optionally deploy one or multiple other Aqua components later, as required.

This repository shows all the directories and manifest yaml files required to deploy the Aqua server component on the following Kubernetes platforms:
* Kubernetes 
* OpenShift 
* Kubernetes engines: EKS, GKE, ICP, AKS, TKG, and TKGI

Before you follow the deployment steps explained below, Aqua strongly recommends you refer the product documentation, [Deploy Server Components](https://docs.aquasec.com/docs/deploy-k8s-server-components).

## Specific OpenShift notes
The deployment commands shown below use the **kubectl** cli, however they can be easily replaced with the **oc** cli commands, to work on all platforms including OpenShift.

## Prerequisites
* Your Aqua credentials: username and password
* Your Aqua Enterprise License Token
* Access to the target Kubernetes cluster with RBAC authorization
* The cluster should have a default storage and load-balancer controller. If your cluster does not have these, you should edit the YAML files to configure them as required.

It is recommended that you complete the sizing and capacity assessment for the deployment. Refer to [Sizing Guide](https://docs.aquasec.com/docs/sizing-guide).
## Considerations
Before you start deploying Aqua server, you may perform the following configurations, as required.
### Packaged or external managed database
Aqua Enterprise offers packaged PostgreSQL database container. For large environments and enterprise companies with advanced requirements, Aqua recommends to use an external managed PostgreSQL database by following the deployment steps below.
### HTTPS for the Aqua Server
To configure an HTTPS (secure) channel, refer to [Configure HTTPS for the Aqua Server](https://docs.aquasec.com/docs/deploy-k8s-configure-https-for-the-aqua-server).
### Active-active Server mode
To configure Active-active Server mode for high availability of Aqua Enterprise, refer to the product documentation, [Deploy Aqua in Active-Active Server Mode](https://docs.aquasec.com/docs/deploy-k8s-aqua-in-active-active-server-mode).
### mTLS
To configure mTLS (mutual TLS) instead of the default TLS between server and other Aqua components, refer to the product documentation, [Configure mTLS](https://docs.aquasec.com/docs/configure-mtls).
### Run the Server behind a reverse proxy
The Aqua Server container (deployed from the image registry.aquasec.com/console) can be run behind a reverse proxy server such as Apache, NGINX, or HAProxy. To configure this, refer to the product documentation, [Run the Server behind a reverse proxy](https://docs.aquasec.com/docs/aqua-server-recommendations#section-run-the-server-behind-a-reverse-proxy).
### Ingress resource
For large environments with more than 500 nodes, you should define a gRPC-supported Ingress to act as a load balancer for multiple Aqua Gateways. To configure this, refer to the product documentation, [Advanced Deployment Architecture](https://docs.aquasec.com/docs/advanced-deployment-architecture).
## Supported platforms
| < PLATFORM >              | Description                                                  |
| ---------------------- | ------------------------------------------------------------ |
| aks | Microsoft Azure Kubernetes Service (AKS)    |
| eks | Amazon Elastic Kubernetes Service (EKS) |
| gke | Google Kubernetes Engine (GKE) |
| ibm | IBM Cloud Private (ICP) |
| k3s | fully CNCF certified Kubernetes |
| native_k8s | Kubernetes |
| openshift | OpenShift (Red Hat) |
| rancher | Rancher / Kubernetes |
| tkg | VMware Tanzu Kubernetes Grid (TKG) |
| tkgi | VMware Tanzu Kubernetes Grid Integrated Edition (TKGI) |

## Pre-deployment
You can skip any of the steps if you have already performed.

**Step 1. Create a namespace (or an OpenShift  project) by name aqua (if not already done).**

   ```SHELL
   kubectl create namespace aqua
   ```

**Step 2. Create a docker-registry secret (if not already done).**

   ```SHELL
   kubectl create secret docker-registry aqua-registry \
--docker-server=registry.aquasec.com \
--docker-username=<your-name> \
--docker-password=<your-pword> \
--docker-email=<your-email> \
-n aqua
   ```

**Step 3. Create a service account and RBAC for your deployment platform (if not already done).** Replace the platform name from [Supported platforms](#supported-platforms).

   ```SHELL
   kubectl apply -f https://raw.githubusercontent.com/aquasecurity/deployments/2022.4/server/kubernetes_and_openshift/manifests/aqua_csp_002_RBAC/< PLATFORM >/aqua_sa.yaml
   ```

## Deploy Aqua server using manifests
   
**Step 1. Create the secrets manually or download, edit, and apply the secrets.** It is strongly recommended to change the database password (aqua-db).

   ```SHELL
   kubectl apply -f https://raw.githubusercontent.com/aquasecurity/deployments/2022.4/server/kubernetes_and_openshift/manifests/aqua_csp_003_secrets/aqua_secrets.yaml
   ```

**Step 2. Deploy directly or download, edit, and run the deployment configMaps**

   ```SHELL
   kubectl apply -f https://raw.githubusercontent.com/aquasecurity/deployments/2022.4/server/kubernetes_and_openshift/manifests/aqua_csp_004_configMaps/aqua_server.yaml
   ```

**Step 3. *(Optional)* Configure the packaged database** (If you use Aqua’s packaged PostgreSQL DB container). 

   ```SHELL
   kubectl apply -f https://raw.githubusercontent.com/aquasecurity/deployments/2022.4/server/kubernetes_and_openshift/manifests/aqua_csp_004_configMaps/aqua_db.yaml

   kubectl apply -f https://raw.githubusercontent.com/aquasecurity/deployments/2022.4/server/kubernetes_and_openshift/manifests/aqua_csp_005_storage/aqua_db_pvc.yaml
   ```

For large and complex deployments, refer to the product documentation, [Sizing Guide](https://docs.aquasec.com/docs/sizing-guide) and [Aqua Packaged DB Operational Guide](https://docs.aquasec.com/docs/aqua-packaged-db-operational-guide#section-configure-the-db-environment-size-recommended).

**Step 4. Deploy Aqua server.**

- With Aqua’s packaged DB

   ```SHELL
   kubectl apply -f https://raw.githubusercontent.com/aquasecurity/deployments/2022.4/server/kubernetes_and_openshift/manifests/aqua_csp_006_server_deployment/aqua_server_deployment_packaged_db.yaml
   ```

- With external managed DB

   ```SHELL
   kubectl apply -f https://raw.githubusercontent.com/aquasecurity/deployments/2022.4/server/kubernetes_and_openshift/manifests/aqua_csp_006_server_deployment/aqua_server_deployment_managed_db.yaml
   ```

## Expose the Server and Gateway services

You can expose Server and Gateway through one of the three following use cases:

- [Kubernetes LoadBalancer service type](#kubernetes-loadbalancer-service-type-default)
- [Use an Ingress (Envoy) to route traffic to your Gateway farm](#use-an-ingress-envoy)
- [Use an OpenShift route](#use-an-openshift-route)

### Kubernetes LoadBalancer service type

It is a default option. It uses single Gateway service and supports upto 500 hosts. 

```SHELL
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/deployments/2022.4/server/kubernetes_and_openshift/manifests/aqua_csp_007_networking/loadbalancer/aqua_server_gateway_service-lb.yaml
```      

### Use an Ingress (Envoy)

**Step 1. Generate certificates for the Envoy service.**

```SHELL
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/deployments/2022.4/server/kubernetes_and_openshift/manifests/aqua_csp_007_networking/envoy/002_envoy-secrets.yaml
```        
   
**Step 2. Scale the number of Gateways.** Replace *N* with the number of Gateways required.

```SHELL
kubectl -n aqua scale --replicas=<N> deployment.apps/aqua-gateway
```

**Step 3. Load the TLS keys and certs as secrets.**

```SHELL
kubectl create secret tls aqua-lb-certs --key <<tls-key.key>> --cert <<tls.crt>> -n aqua
```      

**Step 4. Deploy Envoy service.**

```SHELL
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/deployments/2022.4/server/kubernetes_and_openshift/manifests/aqua_csp_007_networking/envoy/001_server_gateway_service-envoy.yaml
```  

**Step 5. Deploy Envoy Configmap.**

```SHELL
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/deployments/2022.4/server/kubernetes_and_openshift/manifests/aqua_csp_007_networking/envoy/003_envoy-configmap.yaml
``` 

**Step 6. Deploy Envoy.**

```SHELL
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/deployments/2022.4/server/kubernetes_and_openshift/manifests/aqua_csp_007_networking/envoy/004_envoy-deployment.yaml
```

### Use an OpenShift route

```SHELL
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/deployments/2022.4/server/kubernetes_and_openshift/manifests/aqua_csp_007_networking/openshift_route/aqua-gateway-route.yaml

kubectl apply -f https://raw.githubusercontent.com/aquasecurity/deployments/2022.4/server/kubernetes_and_openshift/manifests/aqua_csp_007_networking/openshift_route/aqua-web-route.yaml
```

## Forensic artifact storage

Malware files and selective memory dumps can be kept in a bucket you own - AWS S3 or an
S3-compatible store such as MinIO. The bucket, its credentials and the network opening to reach it
are yours; Aqua never stores a credential value in its database, and there is nothing to configure
in the console. These manifest values **are** the configuration, and the console shows them
read-only under **Administration -> Settings -> Enforcers -> Forensic Artifacts**, with a Test
Connection button.

**Step 1. Set the storage values on the Console and the Gateway.**

Uncomment and fill the forensic-storage block at the end of
`aqua_csp_004_configMaps/aqua_server.yaml`. The Console and the Gateway both read that ConfigMap, so
one edit covers both.

The minimum, on AWS with a pod role (IRSA or an instance role) carrying the bucket permissions:

```yaml
  AQUA_CENTRAL_BUCKET_NAME: "acme-forensics"
  AQUA_PLATFORM_REGION: "us-west-2"
```

For an S3-compatible store:

```yaml
  AQUA_CENTRAL_BUCKET_NAME: "acme-forensics"
  AQUA_PLATFORM_REGION: "us-east-1"
  AQUA_S3_ENDPOINT_URL: "https://s3.storage.corp.local:9000"
  AQUA_S3_FORCE_PATH_STYLE: "true"
```

Set a region even when the store ignores it - most S3-compatible stores accept any value, and the
Console and the Gateway refuse to start without one as soon as an endpoint is set.

**Step 2. Create the credentials secret.**

Skip this only on AWS with a pod role. An S3-compatible store has no pod role, so this step is
required there.

```shell
cat > credentials <<'EOF'
[default]
aws_access_key_id = ...
aws_secret_access_key = ...
EOF

kubectl create secret generic aqua-forensic-credentials -n aqua --from-file=credentials
```

Add to the ConfigMap:

```yaml
  AWS_SHARED_CREDENTIALS_FILE: "/etc/aqua/forensic-credentials/credentials"
```

and mount the secret on **both** the `aqua-web` and the `aqua-gateway` containers in
`aqua_csp_006_server_deployment/`:

```yaml
        volumeMounts:
        - name: aqua-forensic-credentials
          mountPath: /etc/aqua/forensic-credentials
          readOnly: true
      volumes:
      - name: aqua-forensic-credentials
        secret:
          secretName: aqua-forensic-credentials
          defaultMode: 0400
```

> Mount the credentials as a **file**, as above. An access key set as `AWS_ACCESS_KEY_ID` /
> `AWS_SECRET_ACCESS_KEY` also works, but it is read once when the AWS session is built, so rotating
> the secret has no effect until the Console and the Gateway are restarted. A mounted file is re-read
> within five minutes, with no restart.

**Step 2b. If the store presents a certificate from an internal authority.**

Set `AQUA_S3_CA_BUNDLE` in the ConfigMap and mount the authority's PEM on **all three** containers -
`aqua-web`, `aqua-gateway` and `envoy`. The Console and the Gateway verify the store when they sign
and when they run the connection test; Envoy verifies it again on the upload hop. If
`AQUA_S3_CA_BUNDLE` is set on Envoy but names a file it cannot read or parse, the route generator
refuses rather than writing that path through, and Envoy starts on its original configuration - the
gateway ingress stays up and only forensic uploads are dark. It says so on stderr, so check the
Envoy pod log if collection stops after a certificate change.

```shell
kubectl create secret generic aqua-forensic-ca -n aqua --from-file=ca.pem
```

```yaml
        volumeMounts:
        - name: aqua-forensic-ca
          mountPath: /etc/aqua/forensic-ca
          readOnly: true
      volumes:
      - name: aqua-forensic-ca
        secret:
          secretName: aqua-forensic-ca
```

**Step 3. What the bucket policy needs.**

Write, read and tag. `s3:ListBucket` is **not** required and the connection test does not use it - a
least-privilege bucket answers 403 rather than 404 for a missing object, which the console handles.
Delete is not required either; the connection test's test object is left behind if the policy forbids
removing it.

**Step 4. The upload path needs Envoy, configured and pointed at.**

Enforcers do not write to the bucket. The Gateway hands an enforcer a presigned URL stripped of its
scheme and host, so what the enforcer receives is a path it resolves against the Aqua endpoint it
already talks to, and no worker node needs a route to object storage. That endpoint is whatever
`AQUA_SERVER` on the enforcer points at. The Gateway serves gRPC on 8443 and does not terminate an
HTTP PUT, so three things all have to be true:

1. **Deploy the Envoy ingress** - see [Use an Ingress (Envoy)](#use-an-ingress-envoy).

2. **Give the Envoy container the routing values.** Uncomment the forensic block in
   `aqua_csp_007_networking/envoy/004_envoy-deployment.yaml`, or in `004b_envoy-deployment.yaml` if
   you deploy Envoy in Gateway API mode, and set the same values you set in Step 1. Envoy's
   entrypoint generates the upload routes from those variables; with no bucket name it generates
   nothing and the PUT falls through to the catch-all route, which forwards it to the Gateway's gRPC
   port where nothing serves it. Give Envoy no credentials - it forwards a PUT that is already
   signed. The container also writes the generated configuration to `/tmp`, so do not give it a
   read-only root filesystem without mounting a writable `/tmp`.

3. **Point the enforcers at Envoy, not at the Gateway.** The shipped enforcer ConfigMap
   (`enforcers/aqua_enforcer/kubernetes_and_openshift/manifests/002_aqua_enforcer_configMap.yaml`)
   defaults to `AQUA_SERVER: "aqua-gateway:8443"`, which is the Gateway's gRPC port. With
   `004_envoy-deployment.yaml` that must become `aqua-lb:443`, the LoadBalancer Service that file
   creates in front of Envoy. In Gateway API mode (`004b_`) there is no bundled Service, so point it
   at the address the Gateway serves. `aqua-web` is the Console Service and is **not** the right
   target. Get this wrong and uploads never reach a listener that can terminate them.

Downloads are unaffected by all of this: the console presigns a GET and the analyst's browser
fetches it directly from the store, so an installation that skips Envoy can still read whatever
collection managed to upload.

**Network.** The Console pod, the Gateway pod, the Envoy pod and the analyst's browser each need to
reach the bucket endpoint. The Console and the Gateway honour `HTTPS_PROXY` and `NO_PROXY`, because
their signing and the connection test run in Go - set `NO_PROXY` for in-cluster addresses if you use
a proxy, or the connection test will route cluster traffic through it. **Envoy does not.** It dials
the store directly and has no support for proxy environment variables at all, so on a proxy-only
egress network the connection test passes and every upload fails. The Envoy pod needs a route to the
store that does not depend on a proxy. Worker nodes do not need the route. Envoy is deliberately given no credentials in any mode; it verifies the
store's certificate and forwards a PUT the Gateway already signed.

## Automate Server deployment using Aquactl
Aquactl is the command-line utility to automate the deployment steps mentioned in the section, [Deploy Aqua server using Manifests](#deploy-aqua-server-using-manifests). Command shown in this section creates (downloads) manifests (yaml files) quickly and prepares them for the Aqua Server deployment.

### Command Syntax

```SHELL
aquactl download server [flags]
```

### Flags
You should pass the following deployment options through flags, as required.

#### Aquactl operation

Flag and parameter type              | Values                                                |
| ---------------------- | ------------------------------------------------------------ |
| -p or --platform, (string) (mandatory flag) | Orchestration platform to deploy Aqua Enterprise on. you should pass one of the following as required: **kubernetes, aks, eks, gke, icp, openshift, tkg, tkgi**    |
| * -v or --version
(string) (mandatory flag) | Major version of Aqua Enterprise to deploy. For example: **2022.4** |
| -r or --registry (string) | Docker registry containing the Aqua Enterprise product images, it defaults to **registry.aquasec.com** |
| --pull-policy (string) | The Docker image pull policy that should be used in deployment for the Aqua product images, it defaults to **IfNotPresent** |
| --service-account (string) | Kubernetes service account name, it defaults to **aqua-sa** |
| -n, --namespace (string) | Kubernetes namespace name, it defaults to **aqua** |
| --output-dir (string) | Output directory for the manifests (YAML files), it defaults to **aqua-deploy**, the directory aquactl was launched in |

#### Aqua database configuration

Flag and type              | Values                                                |
| ---------------------- | ------------------------------------------------------------ |
| --external-db (Boolean) | Include this flag if you want to use external managed database, instead of the Aqua packaged database, it defaults to **false**|
| --internal-db-size (string) | Size of the Aqua packaged database, it must be **S** (default), **M**, or **L**|
| --external-db-host (string) | External database IP or DNS, it does not have a default value|
| --external-db-port (int) | External database port, it defaults to **5432** |
| --external-db-username (string) | Username of the external database, it does not have a default value |
| --external-db-password (string)| Password for the user of the external database, it does not have a default value |

#### Aqua Gateway configuration

Flag and type              | Values                                                |
| ---------------------- | ------------------------------------------------------------ |
| --ingress-gw (string) | Route for Aqua Gateway connectivity, example: **envoy**, it does not have a default value|

After the manifests are created, follow the instructions that appear on the console to perform the actual deployment.

### Usage example 

```SHELL
aquactl download server --platform eks --version 2022.4
```