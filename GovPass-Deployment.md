# GovPass Deployment

Deploying Colibri on GovTech's GovPass Northflank-based PaaS
(`app.paas.tech.gov.sg`, project `localllm`, tenant `gvt-build26-launch-safe`).

Strategy: validate the full pipeline on a small model (OLMoE-1B-7B, ~7GB)
before attempting the real target, GLM-5.2 (372GB, streams experts from disk).

**Status (2026-09-22): OLMoE validated end-to-end.** Service `colibri-olmoe`
serves an OpenAI-compatible API at a public GovPass URL, confirmed with a real
`/v1/chat/completions` call.

## Stack

- Image: `ghcr.io/jason-sia/colibri-olmoe:latest`, built from
  `docker/Dockerfile.olmoe.slim` (this repo).
- Volume: `olmoe-model-v2`, holds the converted merged-int8 model at `/model`.
- Env: `COLI_ALLOW_INSECURE_BIND=1`.
- CMD: `serve --host 0.0.0.0 --model-id olmoe --allowed-host *`.
- Public port: `8000` (must match where `coli serve` actually listens).

## Building a family-specific image

The stock `docker/Dockerfile.slim` sets `COLI_ENGINE` + `COLI_DOCKER_GLM_ONLY=1`,
which makes `c/coli`'s `engine_for()` refuse any non-GLM family. For any other
family (OLMoE, Qwen, DeepSeek, etc.), write a custom
`docker/Dockerfile.<family>.slim` that:

- Leaves `COLI_ENGINE` **unset** so the launcher resolves the binary by family
  name via `c/family_registry.py`'s `engine_artifact` field.
- Builds via `make -C c <family> ARCH=${ARCH}`.
- Copies the family's compiled binary plus the launcher/support files.

Build for GovPass's actual target with `--platform linux/amd64`, even from
Apple Silicon — `ARCH=x86-64-v3` in the Makefile is x86-only and fails on
arm64 hosts.

Host the built image on GHCR and make the package **public**. Northflank's own
"Image is accessible" pre-check on the deploy form is more reliable than
trying to verify anonymous pull access with `curl` — corporate
TLS-inspecting proxies can make `curl https://ghcr.io/token` fail even for
genuinely public images.

## Testing a deployed service

No auth header needed if `COLI_ALLOW_INSECURE_BIND=1` is set (open to anyone
with the URL — fine for internal validation, not for anything sensitive):

```bash
curl https://<public-url>/v1/models

curl https://<public-url>/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"<model-id>","messages":[{"role":"user","content":"hello"}],"max_tokens":20}'
```

Add `"stream": true` to the body and `curl -N` for streaming.

## Platform pitfalls

1. **Service crash-loops with zero log output, restart every ~20-90s** — check
   **Resources > Advanced > Ephemeral storage**. It defaults to **1GB**. Any
   CMD that `pip install`s large packages (torch, etc.) into the container's
   writable layer blows past this almost immediately. The kubelet evicts the
   pod from *outside* the container, so there is no app-level error to see —
   just `Process terminated.` with no exit code, and the pattern repeats with
   a fresh pod name every cycle. Fix: bump ephemeral storage to 10-20GB+
   before running any install/build/clone-heavy CMD.

2. **Public URL doesn't respond even though the pod shows "Running"** — check
   **Networking > Ports**. The declared port must match where the app
   *actually* listens (check startup logs — `coli serve` prints
   `OpenAI-compatible API listening on http://0.0.0.0:8000/v1`, note the
   port). Northflank does not detect or warn about a mismatch here.

3. **Volume won't attach to an existing Job** — Jobs can't attach existing
   volumes via any of the "Other volumes" row icons. Use a Service instead.
   Two flows reliably attach a volume:
   - Project-level "Create volume" with "From source: Blank volume" AND
     "Attach to resources: [service]" set together at creation time.
   - An existing volume's own detail page (`/volumes/<name>`) has a working
     "Attach volume" modal (a specific icon, not the "..." menu).
   AWS-backed projects don't support volume *cloning* ("From source: Existing
   volume" errors with `Provider 'aws' does not support volume cloning`) —
   reattach the same volume instead of cloning it.

4. **CMD override field looks right on screen but the deployed command is
   garbled** — typing into a non-empty textarea can append instead of
   replace, and plain keyboard Backspace/Delete/cmd+a sometimes doesn't sync
   back to the underlying React-controlled value. Before typing a new
   command: confirm the field is actually empty (or clear it via the native
   `HTMLTextAreaElement` value setter + an `input` event if keyboard clearing
   isn't working), THEN type, THEN re-check the value before saving. Always
   confirm the "Your runtime command will be:" preview matches intent.

5. **Restart loop that's more irregular / tied to load spikes** (different
   from the consistent ~1GB-ephemeral-storage pattern above) — likely the
   Istio sidecar's `:15021/healthz/ready` readiness probe failing under CPU
   contention during heavy work (pip installs, quantization). Mitigate by
   bumping the compute plan (e.g. to a 4-dedicated-vCPU plan like
   `nf-compute-400-16`).

6. **`coli serve` refuses to bind publicly** with
   `refusing to bind 0.0.0.0 beyond localhost without COLI_API_KEY set` —
   needs both `COLI_ALLOW_INSECURE_BIND=1` (env var) and `--allowed-host '*'`
   (CLI flag). This is a deliberate security guard against DNS-rebinding and
   unauthenticated public exposure, not a bug.

## Model conversion resumability

`c/tools/convert_olmoe_merged.py` (and similar per-family converters) write
`model-NNNNN.safetensors` shards and are resumable via `scan_existing_output()`,
which scans existing output files' headers to skip already-converted tensors.
It's safe to let a conversion run crash/restart under a low `--min-free-gb` —
it picks up where it left off on the next run rather than starting over.

Use `coli doctor --deep` (read-only, no crash-looping) to check completeness.
`[fail] model.required no tensor fills these core roles: final norm, output
head` means the last source shard's tensors (often `lm_head.weight` /
`model.norm.weight`) didn't make it into the output — rerun the converter
against the same `--out` directory to fill the gap.

## Next step

Apply this exact validated pattern to GLM-5.2: same fork, a Dockerfile closer
to stock (GLM is the default engine), the same volume-attach workflow, but
with much larger storage/compute and a much longer conversion run.