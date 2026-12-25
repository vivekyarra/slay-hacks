# Verification log

> **SLAY HACKS 2026 · for judges.** Judging criterion: **AI Integration & Responsible Use**. This page holds the source log behind every platform and model claim we make. Each item is dated and marked as confirmed from docs or checked with an account, so nothing in the submission rests on a guess.
> Start at the [project README](../README.md)

Verification log for Clearance. Every row records what we found, where we found it, when we checked, and its status:

- **Confirmed from docs**: read in official documentation on the date shown.
- **Confirm with account**: not stated in public docs (or stated only by third parties). It is checked with a logged-in account, an API key or a `--dry-run`. Section 6 records the result of each account check.

All dates are 2026-10-27 unless noted and show when each item was checked.

---

## 1. Nebius Token Factory (public docs)

| # | Finding | Source | Checked | Status |
|---|---|---|---|---|
| 1.1 | Base URL is `https://api.tokenfactory.nebius.com/v1/` (OpenAI-compatible; the official Python/JS examples set this as `base_url`). | https://docs.tokenfactory.nebius.com/api-reference/introduction.md | 2026-10-27 | Confirmed from docs |
| 1.2 | Auth: `Authorization: Bearer <API key>`. Examples read the key from `NEBIUS_API_KEY`. Keys are created at https://tokenfactory.nebius.com/project/api-keys and shown once. | https://docs.tokenfactory.nebius.com/api-reference/introduction.md | 2026-10-27 | Confirmed from docs |
| 1.3 | Chat endpoint `POST /v1/chat/completions`. Model list `GET /v1/models`, optional query params `ai_project_id` and `verbose` (verbose objects add `context_length`, `pricing`, `supported_features`, `regions`, `quantization`). | https://docs.tokenfactory.nebius.com/api-reference/models/list-models.md | 2026-10-27 | Confirmed from docs |
| 1.4 | Public serverless endpoints show region "Global"; processing location can change. A region-pinned host such as `api.tokenfactory.us-central1.nebius.com` exists but can stop working if the region changes, so we use the global base URL. | https://docs.tokenfactory.nebius.com/public-serverless.md | 2026-10-27 | Confirmed from docs |
| 1.5 | Rate limits are dynamic, evaluated in rolling 15-minute windows: x1.2 when average usage is at least 80 % of the limit, /1.5 when at most 50 %, ceiling 20x the base allocation. The docs use 60 RPM / 400,000 TPM only as a worked example; the real base values are shown per project in the console. Exceeding returns HTTP 429 with `Retry-After`; headers `x-ratelimit-limit-requests`, `x-ratelimit-remaining-tokens`, `x-ratelimit-over-limit`, and others. A Batch API has higher limits. | https://docs.tokenfactory.nebius.com/ai-models-inference/rate-limits.md | 2026-10-27 | Confirmed from docs (base values: Confirm with account) |
| 1.6 | API accepts "the full set of vLLM parameters" and most OpenAI generation parameters. A "-fast" flavour exists by appending `-fast` to the model name. JSON-schema / tool-calling support per model is not stated on that page. | https://docs.tokenfactory.nebius.com/ai-models-inference/overview.md | 2026-10-27 | Confirmed from docs (per-model tool/JSON support: Confirm with account via `verbose=true` `supported_features`) |
| 1.7 | Vision requests use OpenAI-style `image_url` content parts (docs example uses `Qwen/Qwen2-VL-72B-Instruct`). | https://docs.tokenfactory.nebius.com/api-reference/examples/vision-capabilities.md | 2026-10-27 | Confirmed from docs |

### 1A. NVIDIA model IDs on Token Factory

| Model | Token Factory ID | Evidence | Status |
|---|---|---|---|
| Nemotron 3 Nano 30B | `nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B` | Listed in the Nov 2026 deprecation table with its catalog link. **Leaves Serverless 2026-11-09.** https://docs.tokenfactory.nebius.com/model-deprecations-november-2026.md | Confirmed from docs |
| Nemotron 3 Super 120B | `nvidia/nemotron-3-super-120b-a12b` (lower case) | Code sample on https://nebius.com/services/token-factory/nemotron and the Nov 2026 deprecation table. **Leaves Serverless 2026-11-09.** | Confirmed from docs |
| Nemotron 3.5 Lightning (Nano successor) | `nvidia/Nemotron-3_5-Lightning` (underscore in `3_5`) | Named as the replacement in the Aug and Nov 2026 deprecation tables (text2text catalog). | Confirmed from docs |
| Nemotron 3.5 Super VL (Super successor, vision) | `nvidia/Nemotron-3.5-Super-VL` (dot in `3.5`) | Named as replacement in the Nov 2026 table, catalog category `image2text`. | Confirmed from docs |
| Nemotron 3 Ultra 550B | `nvidia/Nemotron-3-Ultra-550b-a55b` | The Nebius Nemotron page names "Nemotron 3 Ultra 550b" without an ID; `GET /v1/models` lists `nvidia/Nemotron-3-Ultra-550b-a55b` (section "Token Factory" below). | Confirmed with account (2026-10-28) |
| Nemotron 3 Nano Omni | `nvidia/Nemotron-3-Nano-Omni` | **Removed 2026-08-31** (Aug 2026 deprecation table, replacement `nvidia/Nemotron-3_5-Lightning`). https://docs.tokenfactory.nebius.com/august-2026-deprecation-notice.md | Confirmed from docs |
| Cosmos 3 Super Reasoner | `nvidia/Cosmos3-Super-Reasoner` | **Removed 2026-08-31** (same table, replacement `MiniMaxAI/MiniMax-M3`). | Confirmed from docs |
| Cosmos Reason 2 | not listed on Token Factory in any page we found | Self-host on Nebius AI Cloud (Section 2C). | Confirmed from docs (absence: Confirm with account) |

Note: the Nov 2026 page also says "Update the `model` and `base_url` values in your API requests" when migrating; no new base URL is given, so we keep 1.1.

### 1B. Pricing

| Item | Finding | Source | Status |
|---|---|---|---|
| Per-model prices | The official pricing page (`https://nebius.com/token-factory/prices` redirects to `https://tokenfactory.nebius.com/organization/prices`) renders client-side and showed no prices to our fetcher. Third-party listings quote: Nano 30B $0.06 / $0.24, Super 120B $0.30 / $0.90, Ultra 550B $1.00 / $3.00 per 1M input / output tokens. | https://benchlm.ai/hosts/nebius (third party) | Confirm with account. Do not quote. The `verbose=true` model list returns a `pricing` object per model, which is the preferred source. |

## Token Factory

Checked 2026-10-28T05:09:38+00:00 by `scripts/verify_token_factory.py` against `https://api.tokenfactory.nebius.com/v1/`.

GET /v1/models returned 30 models; NVIDIA-related: `nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B`, `nvidia/Nemotron-3-Ultra-550b-a55b`, `nvidia/Nemotron-3.5-Super-VL`, `nvidia/Nemotron-3_5-Lightning`, `nvidia/nemotron-3-super-120b-a12b`

| Role | Candidate | Provider | Listed | Retires | Active | Hello-world |
|---|---|---|---|---|---|---|
| nano | `nvidia/Nemotron-3_5-Lightning` | token_factory | yes |  | yes | ok, 2.94 s, 23+2 tok |
| nano | `nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B` | token_factory | yes | 2026-11-09 |  |  |
| super | `nvidia/Nemotron-3.5-Super-VL` | token_factory | yes |  | yes | ok, 0.85 s, 23+26 tok |
| super | `nvidia/nemotron-3-super-120b-a12b` | token_factory | yes | 2026-11-09 |  |  |
| ultra | `nvidia/Nemotron-3-Ultra-550b-a55b` | token_factory | yes |  | yes | ok, 0.46 s, 23+16 tok |
| vision | `nvidia/Cosmos-Reason2-8B` | self_hosted_vllm | not checked |  |  |  |
| vision | `nvidia/Nemotron-3.5-Super-VL` | token_factory | yes |  | yes | ok, 0.79 s, 23+38 tok |

Retirement notices:
- nano: `nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B` retires 2026-11-09
- super: `nvidia/nemotron-3-super-120b-a12b` retires 2026-11-09

Self-hosted vision endpoint (CLEARANCE_VISION_BASE_URL): unset, not checked.
Prices in config/models.yaml are not checked by this script (no pricing API): confirm with account.

## 2. Nebius AI Cloud: Serverless AI (jobs and endpoints)

| # | Finding | Source | Checked | Status |
|---|---|---|---|---|
| 2.1 | Serverless AI has three deployment types: Devlab, **Job** (non-interactive, runs to completion or timeout, no public URL, container disk removed when it finishes) and **Endpoint** (serves requests at a managed URL until stopped/deleted). | https://docs.nebius.com/serverless/overview.md | 2026-10-27 | Confirmed from docs |
| 2.2 | Submit a job: `nebius ai job create --name --image --container-command --args --platform --preset --timeout --subnet-id` plus `--env KEY=VALUE`, `--env-secret`, `--volume`, `--disk-size`, `--inject-file`, `--restart-policy never|on-failure`, `--preemptible` (requires `--follows-spot-price` or `--spot-pricing-policy-id`), `--async`, `--dry-run`, `--format json`. Status: `nebius ai job get <id>` / `nebius ai job get-by-name --name`, field `status.state`; logs: `nebius ai job logs <id>`; delete: `nebius ai job delete <id>`. | https://docs.nebius.com/cli/reference/ai/job/create.md, https://docs.nebius.com/serverless/quickstart/jobs.md | 2026-10-27 | Confirmed from docs |
| 2.3 | REST API: `POST https://api.nebius.cloud/ai/v1/jobs`, `GET/DELETE https://api.nebius.cloud/ai/v1/jobs/<id>` with a Bearer IAM token. SDKs exist for Go, Python and JavaScript. | https://docs.nebius.com/serverless/quickstart/jobs.md | 2026-10-27 | Confirmed from docs |
| 2.4 | **Max runtime**: `--timeout` minimum `1h`, maximum `168h`, default `24h`. Jobs cannot be stopped (only cancelled/deleted). | https://docs.nebius.com/cli/reference/ai/job/create.md, https://docs.nebius.com/serverless/pricing-quotas.md | 2026-10-27 | Confirmed from docs |
| 2.5 | **CPU-only jobs are supported**: the docs give a 20 GiB minimum disk "for CPU-only workloads" and a vCPU quota "if you use non-GPU VMs". Non-GPU platforms: `cpu-d3` (AMD EPYC Genoa, all regions; presets `2vcpu-8gb` … `128vcpu-512gb`, larger outside eu-north1/eu-south1) and `cpu-e2` (Intel Ice Lake, eu-north1). | https://docs.nebius.com/serverless/jobs/manage.md, https://docs.nebius.com/serverless/pricing-quotas.md, https://docs.nebius.com/compute/virtual-machines/types.md | 2026-10-27 | Confirmed from docs (run one `--dry-run` with `--platform cpu-d3` to confirm with account) |
| 2.6 | **GPU platforms** (`--platform` / preset): `gpu-l40s-a` and `gpu-l40s-d` (L40S 48 GB, eu-north1; e.g. `1gpu-8vcpu-32gb`, `1gpu-16vcpu-96gb`), `gpu-h100-sxm` (H100 80 GB, eu-north1, `1gpu-16vcpu-200gb`), `gpu-h200-sxm` (H200 141 GB, `1gpu-16vcpu-200gb`), `gpu-rtx6000` / `gpu-rtx6000-a` (RTX PRO 6000 96 GB, `1gpu-24vcpu-218gb`), `gpu-b200-sxm(-a)`, `gpu-b300-sxm`. CLI default platform is `gpu-h100-sxm` in eu-north1 and `gpu-h200-sxm` elsewhere; default preset is the smallest for the platform. | https://docs.nebius.com/compute/virtual-machines/types.md, https://docs.nebius.com/cli/reference/ai/job/create.md | 2026-10-27 | Confirmed from docs |
| 2.7 | **Concurrency**: Serverless AI has no own quotas; each running job or endpoint is one Compute VM and counts against Compute quotas (VMs, GPUs per platform, vCPUs for non-GPU, disks, disk capacity, allocations). Exceeding fails with `QuotaExceeded`. So parallel sim shards = min(VM quota, vCPU quota / preset vCPUs). | https://docs.nebius.com/serverless/pricing-quotas.md | 2026-10-27 | Confirmed from docs (our quota numbers: Confirm with account) |
| 2.8 | **Container requirements**: any image reference `registry/path:tag` or `@digest`; public registries or Nebius Container Registry in the same project need no credentials; private registries use `--registry-username/--registry-password` or `--registry-secret`. Disk at least 50 GiB for GPU, 20 GiB for CPU-only (default 250Gi). `/dev/shm` defaults to 16Gi on GPU platforms and 0 on CPU (`--shm-size`). Injected files are read-only and at most 64 KiB each. Docs examples use `nvidia/cuda:13.1.1-runtime-ubuntu24.04`. Image CPU architecture is not stated; all listed platforms are x86-64, so we build `linux/amd64`. | https://docs.nebius.com/serverless/jobs/manage.md, https://docs.nebius.com/cli/reference/ai/job/create.md | 2026-10-27 | Confirmed from docs (architecture: Confirm with account) |
| 2.9 | **Buckets in jobs**: `--volume s3://BUCKET:/container_path[:rw|ro[:PROFILE]]` mounts Object Storage; also `storagebucket-…:/path` by ID. Volumes persist across maintenance re-creation. We mount the bucket at `/data` and set `CLEARANCE_DATA=/data`. | https://docs.nebius.com/serverless/jobs/manage.md | 2026-10-27 | Confirmed from docs |
| 2.10 | Job statuses: `PROVISIONING`, `STARTING`, `IMAGE_PULLING`, `RUNNING`, `COMPLETED`, `CANCELLING`, `CANCELLED`, `DELETING`, `FAILED` (includes exceeded timeout), `ERROR`. | https://docs.nebius.com/serverless/lifecycle.md | 2026-10-27 | Confirmed from docs |
| 2.11 | **Endpoints**: `nebius ai endpoint create` takes the same flags plus `--container-port HOST[:CONTAINER][/http|tcp|udp]`, `--auth none|token`, `--token` / `--token-secret`, `--public`. Each HTTP port gets a managed `https://` URL (gRPC on the same URL); TCP ports get `tls://HOST:443`. URL lookup: `nebius ai endpoint get-by-name --name X --format json | jq -r '.status.public_endpoints[] | select(startswith("https://"))'`. A stopped endpoint is not billed. | https://docs.nebius.com/cli/reference/ai/endpoint/create.md, https://docs.nebius.com/serverless/tutorials/deploy-model.md | 2026-10-27 | Confirmed from docs |
| 2.12 | WebSocket support through the managed HTTPS URL is not stated (our chaos-mode `WS /live/{session}` needs it). Fallback: expose a TCP port (`tls://HOST:443`) or `--public` IP. | https://docs.nebius.com/cli/reference/ai/endpoint/create.md | 2026-10-27 | Confirm with account |
| 2.13 | Billing is per second for compute and storage while running (Compute VM and disk prices). | https://docs.nebius.com/serverless/pricing-quotas.md | 2026-10-27 | Confirmed from docs |
| 2.14 | CLI install: `curl -sSL https://artifacts.nebius.cloud/cli/install.sh \| bash`; default subnet: `nebius vpc subnet list --format jsonpath='{.items[0].metadata.id}'`. | https://docs.nebius.com/object-storage/quickstart.md, https://docs.nebius.com/serverless/tutorials/deploy-model.md | 2026-10-27 | Confirmed from docs |
| 2.15 | Container Registry: `nebius registry create`, `nebius registry configure-helper`, push to `cr.<region>.nebius.cloud/<registry-path>/<image>:<tag>`. | https://docs.nebius.com/container-registry/quickstart.md, https://docs.nebius.com/container-registry/authentication.md | 2026-10-27 | Confirmed from docs |
| 2.16 | Managed Service for PostgreSQL exists in Nebius AI Cloud. Availability in our project and region not checked. | https://docs.nebius.com/postgresql/quickstart.md | 2026-10-27 | Confirm with account |

### 2C. Self-hosted vLLM endpoint (Cosmos Reason 2)

| # | Finding | Source | Status |
|---|---|---|---|
| 2C.1 | Nebius tutorial deploys `vllm/vllm-openai:v0.18.0-cu130` as an endpoint with `--container-command "python3 -m vllm.entrypoints.openai.api_server" --args "--model <HF id> --host 0.0.0.0 --port 8000" --platform gpu-l40s-a --preset 1gpu-8vcpu-32gb --container-port 8000 --auth token --token $AUTH_TOKEN --shm-size 16Gi`. | https://docs.nebius.com/serverless/tutorials/deploy-model.md | Confirmed from docs |
| 2C.2 | Cosmos Reason 2 recommends `vllm>=0.11.0`; serve with `vllm serve nvidia/Cosmos-Reason2-<size> --max-model-len 16384 --reasoning-parser qwen3 --media-io-kwargs '{"video": {"num_frames": -1}}'`. Minimum GPU memory 24 GB (2B), 32 GB (8B). Tested on H100, GB200, DGX Spark ("works on Hopper and Blackwell"; L40S is Ada and not listed as validated). | https://github.com/nvidia-cosmos/cosmos-reason2 (README) | Confirmed from docs |
| 2C.3 | Cosmos-Reason2-2B and -8B are gated on Hugging Face (auto-approval), so the endpoint needs an `HF_TOKEN` (pass with `--env-secret`). 32B is not gated. | https://huggingface.co/api/models/nvidia/Cosmos-Reason2-8B | Confirmed from docs |
| 2C.4 | Choice for Clearance: `nvidia/Cosmos-Reason2-8B` on `gpu-h100-sxm` preset `1gpu-16vcpu-200gb` (validated GPU family). Definition in `infra/nebius/endpoints/cosmos_reason2.env`. | (decision) | Confirm with account (first start and latency) |

## 3. Nebius Object Storage (S3-compatible)

| # | Finding | Source | Checked | Status |
|---|---|---|---|---|
| 3.1 | S3 endpoint is `https://storage.<region>.nebius.cloud`, e.g. `https://storage.eu-north1.nebius.cloud`; region id is the Nebius region (`eu-north1`). | https://docs.nebius.com/object-storage/quickstart.md | 2026-10-27 | Confirmed from docs |
| 3.2 | Credentials: service-account access key (`nebius iam access-key create …`, AWS-style key id + secret), used as `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`. HTTPS only by default. | https://docs.nebius.com/object-storage/quickstart.md, https://docs.nebius.com/object-storage/http-access.md | 2026-10-27 | Confirmed from docs |
| 3.3 | Supported: `GetObject`, `PutObject`, multipart upload, `ListObjectsV2`, `PutBucketCORS`. Not supported: object ACLs (use bucket policies), SSE-KMS/SSE-S3. ETag is not always MD5; use `X-Amz-Checksum-*`. | https://docs.nebius.com/object-storage/interfaces/s3-api-compatibility.md | 2026-10-27 | Confirmed from docs |
| 3.4 | **Presigned URLs**: no page on the current docs site (docs.nebius.com). The older docs site documents them (SigV4 query parameters, `aws s3 presign`, boto3 `generate_presigned_url` with `signature_version="s3v4"`), but against the older host `storage.ai.nebius.cloud`. Presigned URLs are computed on the client with SigV4, and `GetObject`/`PutObject` are supported, so they should work on the current endpoint. | https://nebius.ai/docs/storage/concepts/pre-signed-urls (older site) | 2026-10-27 | Confirm with account (one presigned PUT from a phone, one GET) |
| 3.5 | Browser/phone uploads with presigned PUT need a bucket CORS rule; `PutBucketCORS` is supported. | https://docs.nebius.com/object-storage/interfaces/s3-api-compatibility.md | 2026-10-27 | Confirmed from docs |

## 4. Tavily

| # | Finding | Source | Checked | Status |
|---|---|---|---|---|
| 4.1 | REST base `https://api.tavily.com/`; endpoints `POST /search`, `POST /extract`, `POST /crawl`, `POST /map`, `POST /research` (+ status and streaming). Auth: `Authorization: Bearer <key>`. Python SDK `tavily-python`, JS `@tavily/core`. | https://docs.tavily.com/documentation/api-reference/endpoint/search.md, https://docs.tavily.com/llms.txt | 2026-10-27 | Confirmed from docs |
| 4.2 | Rate limits: Development key 100 RPM, Production key 1,000 RPM; Crawl 100 RPM; Research create 20 RPM; Usage endpoint 10 per 10 min. 429 with `Retry-After`. Production keys need a paid plan or PAYGO. | https://docs.tavily.com/documentation/rate-limits.md | 2026-10-27 | Confirmed from docs |
| 4.3 | Free credits: 1,000 API credits per month, no credit card. Costs: basic search 1 credit, advanced search 2; extract 1 credit per 5 successful URLs (basic) or 2 per 5 (advanced); failed extractions are free. PAYGO $0.008 per credit. | https://docs.tavily.com/documentation/api-credits.md | 2026-10-27 | Confirmed from docs |
| 4.4 | Keyless Search/Extract exists (free, rate-limited). | https://docs.tavily.com/documentation/keyless.md (index entry) | 2026-10-27 | Confirmed from docs |
| 4.5 | Tavily describes itself as "part of the Nebius product portfolio". | https://docs.tavily.com/llms.txt | 2026-10-27 | Confirmed from docs |

## 5. NVIDIA models referenced by Clearance

| Model | Exists? | Where served | License | Model card | Status |
|---|---|---|---|---|---|
| Nemotron 3 Nano 30B-A3B | Yes | Token Factory until 2026-11-09 (1A) | NVIDIA Nemotron Open Model License | https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-BF16 | Confirmed from docs |
| Nemotron 3 Super 120B-A12B | Yes | Token Factory until 2026-11-09 | NVIDIA Nemotron Open Model License | https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-BF16 | Confirmed from docs |
| Nemotron 3 Ultra 550B-A55B | Yes | Token Factory as `nvidia/Nemotron-3-Ultra-550b-a55b` | OpenMDW-1.1 | https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-BF16 | Confirmed from docs (ID confirmed with account, 2026-10-28) |
| **Nemotron 3.5 Super VL** (120B-A12B) | Yes (HF repos created 2026-10-12: BF16, NVFP4, Base-BF16) | Token Factory as `nvidia/Nemotron-3.5-Super-VL` (image2text) | OpenMDW-1.1 | https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16 | Confirmed from docs |
| Nemotron 3.5 Lightning 30B-A3B | Yes | Token Factory as `nvidia/Nemotron-3_5-Lightning` | OpenMDW-1.1 | https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16 | Confirmed from docs |
| **Cosmos Reason 2** (2B, 8B, 32B) | Yes | Not on Token Factory; self-host with vLLM on Nebius AI Cloud (2C) | NVIDIA Open Model License; built on Qwen3-VL (Apache-2.0) | https://huggingface.co/nvidia/Cosmos-Reason2-8B | Confirmed from docs |
| **Cosmos 3** (Cosmos3-Nano, Cosmos3-Super, Edge, Image2Video, Text2Image, policy variants) | Yes | Self-host only; `nvidia/Cosmos3-Super-Reasoner` was on Token Factory but was removed 2026-08-31 | OpenMDW-1.1 (Cosmos3-Nano and Cosmos3-Super cards) | https://huggingface.co/nvidia/Cosmos3-Super, https://huggingface.co/nvidia/Cosmos3-Nano | Confirmed from docs |
| **GR00T N1.7** (3B; DROID, LIBERO, SimplerEnv fine-tunes) | Yes (`nvidia/GR00T-N1.7-3B`, created 2026-02-25) | Self-host only (robot policy, not a chat model) | NVIDIA Open Model License (card "License" section) | https://huggingface.co/nvidia/GR00T-N1.7-3B | Confirmed from docs |
| Nemotron 3 Nano Omni 30B-A3B | Yes on HF | Removed from Token Factory 2026-08-31 | NVIDIA Open Model Agreement | https://huggingface.co/nvidia/Nemotron-3-Nano-Omni-30B-A3B-Reasoning-BF16 | Confirmed from docs |

**Scene model decision:** primary = Cosmos Reason 2 (8B) self-hosted on a Nebius Serverless Endpoint via vLLM; alternative = `nvidia/Nemotron-3.5-Super-VL` on Token Factory (no GPU to manage, and it also serves as the Super successor).

## 6. Account checks

| Item | How to check | Status |
|---|---|---|
| Token Factory model IDs actually served, incl. Ultra and the 3.5 successors | `python scripts/verify_token_factory.py` with `NEBIUS_API_KEY` | Done 2026-10-28: every active ID is listed and answers (section "Token Factory") |
| Retiring IDs (`NVIDIA-Nemotron-3-Nano-30B-A3B`, `nemotron-3-super-120b-a12b`, leave 2026-11-09) | `config/models.yaml` `active` candidates | Done: `nano` and `super` run on `nvidia/Nemotron-3_5-Lightning` and `nvidia/Nemotron-3.5-Super-VL`; the retiring IDs are second candidates |
| Models removed 2026-08-31 (`Nemotron-3-Nano-Omni`, `Cosmos3-Super-Reasoner`) | `config/models.yaml` | Done: in no candidate list |
| Tool calling on the Super tier | live investigation loop | Done 2026-10-28: the live investigation loop called the Super tier with tool schemas; 39 Super calls in total, 0 failed (`docs/PROOF.md`) |
| Per-model price and context length | `GET /v1/models?verbose=true` | Prices in `config/models.yaml` are list-price estimates; the Token Factory billing page is the reference |
| Base rate limits for our project | Token Factory console, Rate Limits section | Live runs on 2026-10-28: 90 calls, 0 failed (`docs/PROOF.md`) |
| Serverless CPU job on `cpu-d3` | `bash infra/nebius/submit_sim_shards.sh --dry-run` | Open |
| Compute quotas (VMs, vCPUs, GPUs per platform) | console.nebius.com/quota | Open |
| Presigned PUT/GET on `storage.eu-north1.nebius.cloud` | `bash infra/nebius/create_bucket.sh` then one upload from a phone | Open |
| WebSocket through the endpoint's managed HTTPS URL | open `wss://<endpoint>/live/<session>` after `deploy_api_endpoint.sh` | Open |
