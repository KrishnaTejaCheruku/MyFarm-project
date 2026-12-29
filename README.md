# MyFarm platform lab

A local platform engineering lab: a three-node k3s cluster with Cilium and the Gateway API, a five-server Terraform setup on an AWS emulator, a MariaDB Galera cluster, and Spring Boot services to run on top of them. Everything runs on one laptop with Docker, so nothing needs a cloud account.

## What is in here

| Part | What it does | Start here |
|---|---|---|
| Kubernetes platform | One script builds a three-node k3s cluster (k3d) with Cilium, Hubble and Traefik as a Gateway API controller, then deploys a demo app behind an `HTTPRoute` | [`infra/kubernetes`](infra/kubernetes/README.md) |
| Terraform on an AWS emulator | Five EC2 instances (Nginx, Tomcat, MariaDB, Memcached, RabbitMQ) and a security group on [Floci](https://floci.io), connected through SSM Run Command | [`infra/floci-liftandshift`](infra/floci-liftandshift/README.md) |
| Database cluster | Three MariaDB Galera nodes in Docker Compose, with commands to check replication and the loss of one node | [`infra/data`](infra/data/docker-compose.yml) |
| Identity | Keycloak on PostgreSQL, with the realm stored as code | [`infra/identity`](infra/identity/docker-compose.yml) |
| Services | Spring Boot API and worker (Java 21), with integration tests on Testcontainers | [`services`](services) |
| Storefront | React and TypeScript front end | [`apps/storefront`](apps/storefront) |

## Try the Kubernetes platform

You need Docker, `k3d`, `helm` and `kubectl`.

```bash
cd infra/kubernetes
./scripts/bootstrap.sh

kubectl port-forward -n default svc/traefik 8000:80 &
curl -H "Host: nginx-demo.localhost" http://localhost:8000/

k3d cluster delete myfarm   # remove everything
```

The order in the script matters. The cluster starts without a network plugin, so Cilium has to be ready before Traefik or any other pod can work.

## Try the Terraform setup

You need Docker, Terraform and the AWS CLI. No AWS account is used, and the credentials are dummy values.

```bash
cd legacy/vprofile
docker compose --profile stack up -d floci

cd ../../infra/floci-liftandshift
terraform init
terraform apply
```

## Problems worth reading about

- **Commands that vanished without an error.** `aws ssm send-command` returns when a command is queued, not when it has run. Tomcat and Nginx sometimes never started, and nothing was logged. [`wire.sh`](infra/floci-liftandshift/scripts/wire.sh) now waits for the result of each command and retries once.
- **Cluster DNS timing out under Cilium.** Replacing kube-proxy with Cilium did not work with k3s nodes running inside Docker Desktop. The cluster keeps the k3s kube-proxy and uses Cilium for pod networking. The reasoning is in [`bootstrap.sh`](infra/kubernetes/scripts/bootstrap.sh).
- **Servers that need each other's addresses.** No instance knows the others' IP addresses when it boots. Terraform creates all five first, and a second step then writes the host entries and starts the services.

## Current limits

- The MyFarm services do not run on the Kubernetes cluster yet. It serves a demo app.
- If the Maven build on the app server is slow, Tomcat can still start too early. The manual fix is in the [Terraform README](infra/floci-liftandshift/README.md).
- There is no CI pipeline or Argo CD setup in this repository yet.
- The setup is for local use only. The passwords in it are throwaway values, and the security group is open so that the emulator publishes its ports.

## Where the code comes from

This repository started from [vprofile-project](https://github.com/devopshydclub/vprofile-project), a training application by Imran Teli and contributors. Their code is kept in [`legacy/vprofile`](legacy/vprofile), and their commits are in the history. The Terraform setup follows the design of their `aws-LiftAndShift` branch. The folders `infra`, `services` and `apps` were added here from August 2026.
