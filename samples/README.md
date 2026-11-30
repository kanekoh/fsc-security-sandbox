# samples/

Optional sample manifests for demos (also deployed via Helm).

| Item | Purpose | Where |
|---|---|---|
| Vulnerable / older UBI image | RHACS vulnerability views | `helm/components/sample-apps` |
| Privileged / `:latest` style workload | RHACS policy demos | `helm/components/sample-apps` |
| Unsigned image Deployment | RHTAS / verify demos | `helm/components/sample-apps` |
| `sample-sign-verify` Pipeline | Unsigned check → copy → key-sign → verify | `helm/components/sample-pipelines` |
| `sample-sbom-to-tpa` Pipeline | **image param → Syft SBOM → RHTPA upload** | `helm/components/sample-pipelines` |

## Pipeline: sign/verify shape

```bash
tkn -n security-sandbox-pipelines pipeline start sample-sign-verify --showlog
```

Note: `ghcr.io/sigstore/cosign` is distroless (no `/bin/sh`). Sample Tasks use `command`/`args` for cosign steps; using `script:` on that image yields `fork/exec /tekton/scripts/...: no such file or directory`.

Key-based signing is a **shape demo** only. Product path after RHTAS Securesign + OIDC:

```bash
export TUF_URL=$(oc get tuf -n trusted-artifact-signer -o jsonpath='{.items[0].status.url}')
cosign initialize --mirror "$TUF_URL" --root "$TUF_URL/1.root.json"
cosign sign --oidc-client-id trusted-artifact-signer <image>
```

(Official: Red Hat Trusted Artifact Signer — Sign and verify containers.)

## Pipeline: image → SBOM → TPA

```bash
tkn -n security-sandbox-pipelines pipeline start sample-sbom-to-tpa \
  -p image=registry.access.redhat.com/ubi9/ubi-minimal:latest \
  --workspace name=sbom,emptyDir= \
  --showlog
```

Uses OIDC client `trusted-profile-analyzer-cli` → `POST /api/v3/sbom`. Then open the TPA UI **SBOMs** page.

### Manual upload (no Pipeline)

1. Generate with Syft: `syft scan IMAGE -o cyclonedx-json@1.5=sbom.json`
2. TPA UI → **Upload**, or curl with client_credentials token to `/api/v3/sbom`

### Red Hat–published SBOMs（遊ぶ）

TPA UI → **Importers** → enable **Red Hat SBOMs** (and optionally Red Hat CSAFs). Disabled by default; first run can take a long time. (公式: RHTPA 3.1 Administration Guide — Importers)

## RHACS で SBOM を作る

公式 (RHACS Operating — Generating SBOMs from scanned images):

| 方法 | 例 |
|---|---|
| Portal | Vulnerability Management → Images → overflow → **Generate SBOM** (SPDX 2.3 JSON) |
| CLI | `roxctl image sbom --image=<image_name>` |
| API | `POST /api/v1/images/sbom` with `ROX_API_TOKEN` |

生成物は SPDX 2.3。TPA は SPDX 2.2/2.3 を受け付けるので、そのまま TPA UI Upload か、上記 Pipeline の代わりに手動 upload すればよい。

Use public images only. Do not add production credentials.
