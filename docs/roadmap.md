# Roadmap

## Done

- RHACS Operator, Central, CRS bootstrap Job, SecuredCluster (same cluster)
- RHACS Central reencrypt Route for UI (passthrough kept for Sensor)
- CRS Job idempotent for RHACS 5 (`cluster-registration-secret` / `tls-cert-sensor`) + BeforeHookCreation
- Operator Subscriptions for RHTAS, RHTPA, RHDH, OpenShift Pipelines
- Sample Deployments for ACS demos
- Sample Pipelines (`sample-sign-verify`: unsigned check + key-based sign/verify)
- RHTPA deps via **ODF MCG standalone + CloudNativePG** (MinIO removed)
- FSC Keycloak realm `security-sandbox` + clients (GitOps); bridge applies TrustedProfileAnalyzer (`manageCR`)
- RHTAS Securesign instance wired to FSC Keycloak issuer
- OpenShift GitOps controller memory hardening (4Gi) via Sync hook Job

## Planned

- RHDH Backstage instance (Operator only today; auth + dynamic plugins next)
- Optional lighter profile without RHACS
- Publish measured provision times after a full RHDP order
- Replace demo OIDC client secret with Job-generated secret (no secret in Git)

## Contributions

Issues and PRs are welcome. Do not commit production secrets, tokens, or cluster credentials.
