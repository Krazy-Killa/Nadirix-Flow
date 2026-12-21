# Image generation and editing in Nadirix Flow

**Architecture proposal · 2026-12-20 · Pending review · No runtime or API changes**

Reviewed against [main at eb70988](https://github.com/Krazy-Killa/Nadirix-Flow/tree/eb70988eea1f31da9a05dca9b31142b7dd39d092). Intended location is `docs/architecture/image-runtime.md`. All routes, controls, thresholds and worker behaviors below are proposals.

## Decision requested

Flow should own image projects, conventional editing, access control, job state and GPU scheduling. Run neural inference in a replaceable process managed by Flow. Qualify one direct PyTorch and Diffusers model before claiming independent generation. Keep ComfyUI as an optional compatibility adapter and benchmark.

**Removal test.** On a disposable host with ComfyUI absent, start Flow, open a prior project, paint a mask, composite an edit and export a transparent PNG on CPU. With a qualified direct model installed, generate and edit offline. Preserve prior outputs and recipes even if their original provider disappears. Identify unavailable presets without substituting models or contacting a cloud service.

## Repository constraints

| Verified baseline | Design consequence |
|---|---|
| [Project context](../project-context.md) and [roadmap](../roadmap/README.md) defer image integration pending permission, workspace and recovery decisions. | Review the contract first. Default execution to disabled. Preserve current deployment and security priorities. |
| [Architecture](README.md) uses a static dashboard and modular FastAPI. [main.py](../../ai-backend/main.py) assembles routers. | Add an image mode to the AI Command Interface and a dedicated router. Keep GPU libraries out of the web process. |
| [Operations routes](../../ai-backend/api/routes/operations.py) and [API reference](../backend/api.md) expose vision stubs. | Preserve vision analysis semantics. Allocate a separate namespace for image jobs. |
| [Middleware](../../ai-backend/api/middleware.py) checks paths, roles, origin and CSRF. Unknown dashboard routes are denied. | Register exact method and path patterns, including ID segments. Test denied variants. A router alone will not enable access. |
| [Model manager](../../ai-backend/model_manager.py) and [GPU guide](../gpu/README.md) cover the existing LLM environment. Windows llama.cpp uses Vulkan. | Coordinate all model-changing entry points before sharing a GPU. Windows observations cannot establish Linux readiness. |

The existing [authentication](../security/authentication.md) and [frontend](../frontend/README.md) guides remain authoritative. This proposal does not resolve existing audit findings or authorize deployment.

## Dependency choices

| Option | Benefit | Maintenance and failure cost | Recommendation |
|---|---|---|---|
| ComfyUI as sole engine | Reuses working graphs quickly | Server, graph and node versions become mandatory for every inference job | Comparison baseline |
| Flow worker importing PyTorch and Diffusers | Direct lifecycle control and no separate user-managed application | Package and test each model, backend and dtype combination | Preferred execution path |
| Implement kernels and model architectures internally | Maximum implementation control | Own numerical parity, drivers, loaders and changes to each architecture | Defer until a measured limitation justifies a specific component |

A Flow-owned worker still depends on libraries, drivers and model weights. Pin these separately from the dashboard. Include the worker build, dependency lock, artifact hashes, provenance, license review and rollback target in each release manifest. Keep weight installation separate from application updates.

```mermaid
flowchart TD
    UI[Dashboard editor] --> API[Flow authenticated API]
    CS[Future Character Studio client] -.-> API
    API --> DB[(Private projects and durable jobs)]
    DB --> Q[Flow scheduler]
    Q --> CPU[CPU image operations]
    Q --> G[GPU lease manager]
    G --> L[Managed llama.cpp]
    G --> D[Direct image worker]
    G --> C[Optional ComfyUI adapter]
    D --> V[Validate and composite]
    C --> V
    CPU --> V
    V --> DB
```

The scheduler reads durable jobs. The browser supplies typed operations and asset IDs. Only trusted configuration selects provider addresses, model files, executable paths and workflow templates.

## Image operations and preservation

Store immutable originals. Each project revision records its parent, input IDs, ordered references, canvas transform, mask, instruction, effective recipe and output. Undo selects a previous revision. Editing an older result creates a branch. Keep approved Character Studio references unchanged unless the owner explicitly selects a result for import.

| Operation | Executor | Acceptance criterion |
|---|---|---|
| Crop, rotate, resize, masks, color and export | Bounded CPU worker | Documented geometry, color and alpha behavior |
| Generate or edit by instruction | Qualified image worker | Validated inputs and actual execution record. Assess visual fidelity separately. |
| Local correction | Worker proposes pixels, Flow composites | Exact canonical samples outside the effective mask for lossless same-size edits |
| Background removal or outpainting | Separately qualified segmentation or generation capability | New matte or expanded canvas only on explicit request |

### Transparency and masks

1. Normalize orientation once. Record dimensions and color conversion. Start with 8-bit sRGB RGBA. Preserve original bytes separately. Reject unsupported high-depth workflows explicitly.
2. Store the selection separately from source alpha. In canvas coordinates, 0 protects a pixel and 255 selects it fully. Preview the effective mask after feathering. Clip feathering to the approved region unless expansion is requested.
3. For a same-size color edit, let `m = mask / 255`. Blend linear-light RGB as `(1 − m) × original + m × candidate` and copy original alpha unchanged. At zero coverage copy all four original bytes directly. Reject unapproved geometry changes.
4. A changed silhouette needs a replacement matte or explicit opaque output. For varying alpha use premultiplied color during filtering and compositing, then export straight alpha to PNG. See [PNG][11] and [compositing][21].
5. Reopen exports and compare canonical samples. Test fine strands, translucent edges and fully transparent pixels on black, white and checkerboard backgrounds. Strip identifying metadata from shared exports. Offer a separate privacy export that clears hidden RGB and disclose the resulting sample changes.

A worker may receive a flattened conditioning preview. Keep the actual alpha plane in Flow. A text instruction cannot guarantee transparency. Distinguish native inpainting from compositing a whole-image candidate.

## Proposed application contract

Use the existing dashboard session and same-origin API conventions. Start with polling so reload and reconnect use the same durable state. Browser disconnection does not cancel execution.

| Method and path | Behavior |
|---|---|
| GET /api/images/capabilities | Local profiles, supported operations, dimensions, reference counts, mask modes and availability reasons |
| POST /api/images/assets | Validate bounded multipart upload and return opaque ID, canonical dimensions and alpha presence |
| GET /api/images/assets/{id} | Owner-authorized bytes, fixed media type and private no-store caching |
| POST /api/images/jobs | Persist immutable request and return 202 with job ID and status URL after commit |
| GET /api/images/jobs/{id} | State, stage, optional progress, update time, safe error code and result IDs |
| POST /api/images/jobs/{id}/cancel | Persist cancellation intent and return current state on retries |
| GET /api/images/projects/{id} | Owner's revision history and current selection |
| DELETE /api/images/projects/{id} | Tombstone project, block new work and schedule cleanup after active references drain |

Example request for a masked correction using an illustrative profile.

```json
{
  "schema_version": 1,
  "project_id": "prj_01",
  "parent_revision": "rev_07",
  "operation": "edit",
  "source_asset_id": "img_01",
  "reference_asset_ids": ["img_02"],
  "mask_asset_id": "mask_01",
  "edit_mode": "composite",
  "alpha_policy": "preserve",
  "instruction": "Change the jacket fabric to navy linen.",
  "profile_id": "local-edit-balanced-v1",
  "seed": 38472
}
```

- Bind `Idempotency-Key` to principal, operation and canonical request digest. Replay returns the existing job. Changed content under that key returns 409. Persist the binding with the job.
- Resolve the profile to an immutable manifest at submission. Include dimensions, ordered input hashes, effective seed, model and adapter hashes, scheduler, guidance semantics, steps, dtype, worker build and device profile. Preserve the portable request alongside provider-specific details.
- Reject unknown fields, incompatible controls and unsupported reference counts. Use 413 for excessive bytes, 415 for unsupported media, 422 for semantic incompatibility, 429 for quota and 503 for unavailable execution. HTTP 202 signals acceptance only [20].
- Create a project on initial import or generation. Subsequent jobs reference an existing parent. Commit concurrent outputs as siblings. Advance the selected revision only when the expected parent is still current.

## Durable execution and recovery

FastAPI's [background task guidance][14] discusses separate processing for heavy work. Use a supervised worker and persistent queue. For a single-host pilot, use local SQLite with short write transactions [15]. Keep decoding and inference outside transactions. Future remote workers communicate with an authenticated coordinator and never mount the live database.

```text
queued -> claimed -> running -> finalizing -> succeeded
queued -> cancelled
claimed / running -> cancel_requested -> cancelled
claimed / running / finalizing -> reconciling -> succeeded | failed | cancelled
```

Any active stage can fail with a recorded reason. Persist owner, job ID, attempt, state version, lease generation, heartbeat, provider handle, cancellation intent and output manifest. Claim by conditional update. Require the current attempt and lease generation for every worker write.

| Failure | Required response |
|---|---|
| Crash after dispatch before provider ID persistence | Reconcile by durable correlation if supported. Hold the device for an uncertain outcome. Never blindly resubmit. |
| Lost heartbeat | Fence stale writes. Confirm the old worker stopped or isolate it before reassigning the GPU. Lease expiry cannot stop GPU execution. |
| Cancel races with completion | Serialize cancellation and publication. Cancellation accepted before publication suppresses output. An already committed result remains successful. |
| Disk full, worker death or invalid output | Stage in a job-specific directory. Validate, hash and atomically rename on the same volume before committing the manifest. Reconcile orphan files after crashes. |
| Session expires | Continue authorized work under its recorded owner. Reauthorize reads. Recheck account eligibility before dispatch and publication. |
| Upgrade breaks compatibility | Disable affected profiles. Retain projects and known-good manifests. Roll back the worker and run fixtures before resuming. |

Report loading, encoding, sampling, decoding and saving separately. Provider completion still requires output validation and durable publication.

## Permissions, storage and isolation

Apply the existing role hierarchy with an additional ownership check [9]. Proposed pilot policy allows operators and admins to create and access their own projects. Viewers and bot credentials receive no image access. Administrative health and quota controls expose operational metadata only. A role increase alone grants no access to another person's pixels.

- Derive owner from a stable, issuer-qualified account identity. Reject ambiguous identities. Verify session revocation and local versus Proxmox identity separation before multi-user rollout. Require the session's `X-CSRF-Token` and allowed Origin on mutations. Recheck permission on every read, retry, download, thumbnail, cancellation and reference lookup. Return the same 404 for foreign and missing IDs.
- Use generated storage keys under a private root outside the web directory. Give workers read access only to staged job inputs and write access only to their attempt directory. Reject traversal, symlinks, junction escapes, remote URLs and user-selected output paths. Treat worker outputs as untrusted uploads.
- Suggested initial bounds are 16 MiB per file, 16 megapixels per image, 8192 pixels per side, three source/reference images combined, one same-size mask and one output. Enforce aggregate limits before decoding. Four 16 MP RGBA buffers alone require 256 MB before copies and intermediates. Set proxy and application limits consistently. Start with single-frame PNG and JPEG, grayscale PNG masks and lossless PNG outputs. Check signatures, decoded types, frame count, dimensions and actual bytes. Treat decompression warnings as errors [8], [10].
- Separate ingestion limits from inference limits. Advertise smaller per-profile working sizes. Permit one running GPU job per device and two waiting per owner initially. Enforce storage quotas before admission and again before publication. Clean abandoned staging files after 24 hours only after reconciling active attempts. Retain saved revisions until owner deletion. Document backup expiry separately.
- Keep prompts, pixels, paths, raw provider errors and credentials out of logs. Record opaque job IDs, stage durations, resource readings and error categories. Keep provider input/output directories, previews, temporary files and backups within the retention policy. If a provider cannot isolate users or purge residual data, restrict it to a single-owner pilot.
- Run offline with pre-provisioned artifacts and network restrictions. For Hub-based libraries use `HF_HUB_OFFLINE=1` [16] and local-only loading where available. The variable covers Hub calls only. Test with egress blocked. Disallow arbitrary uploaded weights, remote code, install-on-demand nodes and user-supplied workflow graphs.

## Provider contract and qualification

A provider implements `probe`, `validate`, `submit`, `status`, `cancel`, `collect` and `release`. Each reports supported capabilities and typed failure reasons. A worker can report cancellation unsupported or pending. Record the exact provider selected before dispatch. Never silently change resolution, guidance, references, precision or seed after an error.

### Direct worker

Install into a dedicated environment with a pinned runtime per OS and GPU. Start the web application without importing the worker libraries. Probe runtime, driver, target architecture, component availability and a small offline fixture before advertising a profile. PyTorch HIP reuses CUDA-facing interfaces [13]. Record HIP build metadata and device name alongside the device string.

| Candidate | Evidence and qualification gap |
|---|---|
| FLUX.2 Klein 4B | The publisher documents generation and editing through Flux2KleinPipeline [7]. First candidate because the local ComfyUI workflow completed quickly. Qualify an upstream-compatible artifact separately from the existing mixed-precision FP8 file. |
| Qwen Image 2512 | Text-to-image candidate [18]. Test one canonical size, memory peak and deterministic request capture before exposing additional sizes. |
| Qwen Image Edit 2511 | The model card demonstrates QwenImageEditPlusPipeline [6]. Test one and two ordered images, then mask compositing. Validate text encoder, vision projection, VAE and scheduler as a complete set against the [pipeline API][3]. |
| Qwen Edit Lightning | The installed four-step adapter corresponds by filename to a distilled LoRA [17]. Verify hash, base revision and recipe. Expose it as a distinct profile with its own quality tests. |

Diffusers documents GGUF loading for model components through `from_single_file`, with dynamic dequantization to a compute dtype [4]. That does not establish compatibility with the existing Q4_K_M transformer, separate GGUF vision encoder, projector or provider-specific FP8 metadata. Validate each loader and compare a known fixture. If incompatible, provision a supported artifact or mark the profile unavailable. Evaluate component and sequential CPU offloading independently [5]. Never extrapolate peak memory from checkpoint size.

### Optional ComfyUI adapter

1. Probe `/object_info`, `/models/{folder}` and `/system_stats` against the exact installed fork. Match a reviewed, versioned API-format template to the installed node schemas [1].
2. Stage inputs through `/upload/image` and, where supported by the template, `/upload/mask`. Bind only allowlisted typed fields. Submit to `/prompt` and persist the returned prompt ID.
3. Correlate `/ws` events by prompt ID. Progress is node-specific [2]. Reconcile disconnects using `/history/{prompt_id}` and `/queue`. Collect only expected output nodes via `/view`. Validate every returned asset before publication.
4. Treat `/interrupt` and `/free` as instance-wide operations unless the deployed version proves narrower scope. Permit them only on a Flow-controlled instance with verified exclusive ownership. On an externally shared server, disable unsafe controls and report cancellation pending. Prevent direct browser access.

## Single-GPU scheduling

All chat, model switches, bot-triggered changes and image jobs must consult one coordinator. If any path bypasses it, restrict the pilot to a dedicated worker or an explicitly isolated maintenance window. Start with exclusive GPU use. Concurrent Utility residency remains a separate test.

1. Admit a validated request with a storage reservation. Use fair owner rotation and expose queue position. Stop accepting conflicting GPU work while draining an existing request. Never terminate a conversation mid-stream to start an image job.
2. Remember the prior managed model and configuration revision. Unload only resources Flow owns. Verify device budget and measured headroom before loading the image worker. Defer if a foreign workload prevents admission.
3. Sample dedicated and shared usage, available budget, host commit, step duration and desktop responsiveness. Distinguish adapter-wide counters from process counters. Use local and nonlocal DXGI budget readings on Windows when available [12]. Calibrate Linux independently.
4. On sustained pressure, pause new admissions, request cancellation when appropriate and wait for confirmed release. Quarantine an unresponsive worker. Reject automatic retries with altered settings.
5. After publication or cleanup, release image allocations. Restore the prior LLM only if its configuration is still desired. Confirm health before reopening chat admission. A failed restore raises an operational incident without discarding a completed image.

### Evidence from the Windows development workstation

Owner-supplied console logs and Task Manager captures, 2026-12-20. These are external ComfyUI observations. No Flow integration, controlled driver trace or production benchmark was performed.

| Run | Observed outcome |
|---|---|
| RX 6800 XT, 16 GB VRAM, 32 GB RAM, gfx1030 | Windows ROCm fork c0294205b1, PyTorch 2.15.0+rocm10.2.0, HIP 7.17.26434, driver 32.0.21045.29003 |
| Standalone transfer and compute tests | Pinned transfers 16.76–17.05 GB/s. Mixed operations averaged 14.55 ms at 12 GiB test allocation. No reported stalls in this test. |
| Klein 4B, dynamic VRAM disabled | Four sampling steps in about 12 s. End-to-end observations 44.05 and 47.15 s. |
| Qwen Edit, two references, eight steps | 30.01–30.42 s/step. Total 267.31–283.35 s. Stable observations around 14.3 GB dedicated and 0.4 GB shared. |
| Qwen Edit, 20 steps, Lightning disabled, 2.5 GB reserve | Cancelled during desktop stalls. Sample showed 15.1 GB dedicated and 2.7 GB shared. |
| Same intended workload after restart with 4 GB reserve | 20/20 in 19m09s, 57.46 s/step, 20m15s total. Samples showed 15.6 GB dedicated and 0.4 GB shared. Idle later reached 2.0/0.3 GB. |

Reproduction baseline for this fork only, with pinned memory enabled.

```text
--disable-async-offload --disable-dynamic-vram --reserve-vram 4
--disable-partner-nodes --cache-lru 2 --enable-manager
--enable-manager-legacy-ui --disable-triton-backend --use-quad-cross-attention
```

The reserve argument did not impose a device-wide 12 GB ceiling. Reported loaded diffusion weights changed by only about 13 MB between the two 20-step attempts. A restart and cache state confound the comparison. Shared memory growth correlated with stalls. Proving eviction requires additional telemetry. The successful run spent about 66 seconds outside sampling. Show end-to-end and sampling time separately. A repeated visual defect with and without Lightning also argues for separate fidelity and performance gates.

## Verification and rollout

| Stage | Evidence required before enabling the next capability |
|---|---|
| 0. Contract review | Approve identity boundaries, storage root, retention, recovery, quotas and GPU ownership. Resolve relevant audit findings. Keep live execution disabled. |
| 1. CPU editor | Without a provider, import, reopen, undo and export. Assert exact decoded RGBA outside masks, exact preserved alpha and correct orientation. Test malformed files and disk exhaustion. |
| 2. Simulated worker | Exercise duplicate submissions, cross-owner IDs, expired sessions, cancellation races, worker crashes before and after dispatch, stale leases and orphan cleanup. Verify one published result at most per job. |
| 3. Direct pilot | Pass the removal test offline for generation and editing. Run three cold launches and ten consecutive warm jobs per supported profile. Include one cancellation, one model switch and chat restoration. Record every failure and peak. |
| 4. Optional compatibility | Replay the same portable requests through a private ComfyUI worker. Test missing nodes, disconnects, wrong output IDs and unavailable cancellation. Disable the adapter and reopen projects. |
| 5. Host acceptance | Repeat on physical Linux/Proxmox hardware with production service identity, device permissions, persistent storage, proxy limits, reboot and rollback. Nested-lab success alone is insufficient. |

Use Python unittest under `ai-backend/tests/` and Playwright under `tests/frontend/`. Include a two-account browser test, reload during sampling, keyboard-accessible mask controls, visible cancellation state and export verification. Never expose another user's queue contents. A future Character Studio handoff should require explicit asset selection and authenticated import. A character description or chat message alone cannot authorize a job.

For comparisons lock input hashes, reference order, dimensions, seed, model revision and sampling recipe. Vary one factor at a time. Report cold and warm totals, per-stage times, peak memory, UI stalls, failures and visual review separately. Seeds aid reproducibility but different hardware and implementations can differ [19]. Use exact equality for protected pixels and reference-based review for generated content.

**Rollback.** Disable new submissions, drain or reconcile active jobs, release managed workers, restore chat and verify health. Leave project reads and exports available. Retain the last compatible reader and backed-up manifests before any schema migration. Rehearse rollback with an in-flight job and an unavailable model.

**Repository handoff.** On adoption, link this proposal from the architecture index and roadmap. When implementing, update the API, frontend, authentication, GPU, operations and deployment guides with verified behavior and add a changelog entry. Keep new execution flags off until the corresponding evidence is recorded.

## Primary references

External documentation reviewed for this proposal. Recheck pinned versions at qualification time. Model cards establish intended interfaces, not measured compatibility with the development workstation.

1. [ComfyUI HTTP and WebSocket routes][1]
2. [ComfyUI execution messages][2]
3. [Diffusers QwenImage pipeline API][3]
4. [Diffusers GGUF loading][4]
5. [Diffusers memory optimization][5]
6. [Qwen Image Edit 2511 model card][6]
7. [Black Forest Labs FLUX.2 Klein 4B model card][7]
8. [OWASP File Upload Cheat Sheet][8]
9. [OWASP Broken Object Level Authorization][9]
10. [Pillow image decoding safeguards][10]
11. [W3C PNG specification][11]
12. [Microsoft DXGI video memory budget][12]
13. [PyTorch HIP semantics][13]
14. [FastAPI background tasks][14]
15. [SQLite transaction behavior][15]
16. [Hugging Face Hub offline configuration][16]
17. [LightX2V Qwen Edit 2511 Lightning][17]
18. [Qwen Image 2512 model card][18]
19. [Diffusers reproducibility][19]
20. [IETF RFC 9110 HTTP semantics][20]
21. [W3C Compositing and Blending][21]

[1]: https://docs.comfy.org/development/comfyui-server/comms_routes
[2]: https://docs.comfy.org/development/comfyui-server/comms_messages
[3]: https://huggingface.co/docs/diffusers/en/api/pipelines/qwenimage
[4]: https://huggingface.co/docs/diffusers/en/quantization/gguf
[5]: https://huggingface.co/docs/diffusers/en/optimization/memory
[6]: https://huggingface.co/Qwen/Qwen-Image-Edit-2511
[7]: https://huggingface.co/black-forest-labs/FLUX.2-klein-4B
[8]: https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
[9]: https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/
[10]: https://pillow.readthedocs.io/en/stable/reference/Image.html
[11]: https://www.w3.org/TR/png-3/
[12]: https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_4/ns-dxgi1_4-dxgi_query_video_memory_info
[13]: https://docs.pytorch.org/docs/2.16/notes/hip.html
[14]: https://fastapi.tiangolo.com/tutorial/background-tasks/
[15]: https://www.sqlite.org/lang_transaction.html
[16]: https://huggingface.co/docs/huggingface_hub/en/package_reference/environment_variables
[17]: https://huggingface.co/lightx2v/Qwen-Image-Edit-2511-Lightning
[18]: https://huggingface.co/Qwen/Qwen-Image-2512
[19]: https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds
[20]: https://www.rfc-editor.org/rfc/rfc9110.html
[21]: https://www.w3.org/TR/compositing-1/

