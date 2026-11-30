# Architecture

## Scope

Single OpenShift cluster (RHDP FSC) for trying:

| Product | Role |
|---|---|
| RHACS | Runtime, policy, vulnerability |
| RHTAS | Artifact signing / verification (Sigstore) |
| RHTPA | SBOM / OSS dependency risk |
| RHDH | Developer portal (Operator today; instance planned) |
| OpenShift Pipelines | CI helpers for demos |

Full **Red Hat Advanced Developer Suite - software supply chain** (formerly RHTAP) installer is out of scope; this repo composes selected components via GitOps.

## FSC expectation

Order the catalog item, point Argo CD / Field Content at this Git repo, and wait. FSC injects at least:

| Value | Use |
|---|---|
| `keycloak.consoleUrl` | OIDC issuer base (`…/realms/security-sandbox`) |
| `deployer.domain` | App / Route domains |
| `openshift.*` | Cluster admin context (not stored back into Git) |

This chart creates a dedicated Keycloak realm `security-sandbox` (does not modify FSC's `sso` realm).

## Cluster sizing

| Guidance | Source |
|---|---|
| Prefer **multinode**; avoid SNO when RHACS Central + Scanner + Sensor are co-located | RHACS resource requirements; RHDP treats ACS as a heavy SNO workload |
| OpenShift **4.17+** | RHTPA Operator prerequisites |
| Capacity floor similar to RHADS-SSC workers (about **5 CPU / 17 GiB per worker**, 3 nodes) when enabling the full set | RHADS-SSC Installing hardware requirements |
| OpenShift GitOps application-controller **≥ 4Gi** memory | Experience: multi-app sync OOMKilled at 2Gi |

RHACS demo values in this repo use reduced requests so Shared RHDP pools can schedule. For production, use the defaults in the RHACS Installing guide.

## RHACS zero-touch registration

```
RHACS Operator
  → Central CR
  → Job: generate Cluster Registration Secret (CRS) via roxctl in Central
  → SecuredCluster CR (central.stackrox.svc:443 on the same cluster)
```

Order is enforced with Argo CD sync-waves. CRS material stays in cluster Secrets only.

- Prefer **CRS** over init bundles (init bundles are deprecated in recent RHACS releases).
- RHACS 5 material may appear as `cluster-registration-secret` / `tls-cert-sensor` (not only `sensor-tls`).
- Do **not** use deprecated direct `central-services` / `secured-cluster-services` Helm charts for new installs; use the Operator.

## Other products

| Component | Notes |
|---|---|
| OIDC | FSC Keycloak + realm `security-sandbox` (RHTPA / RHTAS clients) |
| RHTAS Securesign | Fulcio `OIDCIssuers` → FSC issuer URL (official OLM install path) |
| ODF MCG standalone | S3 API without Ceph; **pv-pool** on RHDP (no root `aws-creds`) |
| CloudNativePG | PostgreSQL for RHTPA (EDB Certified `cloudnative-pg` / `stable-v1`) |
| ODF channel | Must match OCP minor (`stable-4.22` on OCP 4.22, etc.) |
| RHTPA | Bridge Sync hook maps CNPG+OBC Secrets and applies `TrustedProfileAnalyzer` when `manageCR: true` |
| RHDH instance | Still off — Operator only |
| Sample Pipelines | `security-sandbox-pipelines`: unsigned check + key-based sign/verify |
| Console plugins | Sync-hook Job enables `gitops-plugin`, `advanced-cluster-security`, `odf-console`, `pipelines-console-plugin` on `console.operator/cluster` without replacing existing plugins (KCS 7090709) |

RHACS Central keeps a **passthrough** Route for Sensor and adds a **reencrypt** Route for the UI. Edge termination is not supported for Central (KCS 7019861).

Do **not** ship MinIO in this repo (AIStor Free redistribution / OSS EOL concerns).

## Layout

```
helm/
├── templates/applications.yaml
├── values.yaml
└── components/
    ├── gitops-hardening/
    ├── oidc-keycloak/
    ├── rhacs-*/
    ├── rhtas-operator| / rhtas-instance
    ├── odf-operator| / odf-mcg
    ├── cnpg-operator|
    ├── rhtpa-operator| / rhtpa-instance
    ├── rhdh-operator| / rhdh-instance (off)
    ├── pipelines-operator|
    ├── sample-apps|
    └── sample-pipelines|
```

## References

- [RHACS Installing](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_security_for_kubernetes) (公式)
- [RHTAS OLM install / Securesign OIDC](https://docs.redhat.com/en/documentation/red_hat_trusted_artifact_signer) (公式)
- [RHTPA Deployment Guide 3.1](https://docs.redhat.com/en/documentation/red_hat_trusted_profile_analyzer) (公式)
- [RHDH documentation](https://docs.redhat.com/en/documentation/red_hat_developer_hub) (公式)
- KCS 7019861 — Central Edge Route unsupported
