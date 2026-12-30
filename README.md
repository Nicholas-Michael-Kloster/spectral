# spectral

**Deterministic AI and LLM artifact scanner for source trees, logs, environment files, git histories, and filesystems.**

Probabilistic text detectors return opaque confidence guesses. `spectral` enforces a deterministic invariant: every finding reports the exact signature ID, matched indicator pattern, file path, and 1-indexed line number from a single offline Rust binary with 206 bundled YAML signatures.

```text
+-------------------------------------------------------------------+
|  INPUT: files | directories | .env / stdin | git commit history   |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|  Bundled DB (33 YAML files, 206 signatures) + ~/.spectral/sigs    |
|  [code: 34] [agentic: 52] [infra: 61] [content: 12] [security: 47]|
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|  Matcher (regex | substring | file_path glob, rayon parallel)     |
|  Filter: --category | --min-confidence | --skip-tests             |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|  OUTPUT: structured JSON or text (id, model_family, file:line)    |
+-------------------------------------------------------------------+
```

## Quick Start

Requires Rust stable. The full signature database is embedded into the binary at compile time with zero runtime network calls.

```bash
git clone https://github.com/Nicholas-Michael-Kloster/spectral.git
cd spectral && cargo build --release --locked
./target/release/spectral scan ./repo/ --skip-tests --json
```

Common workflows:

```bash
# Scan a directory or proxy log with category and confidence filters
spectral scan /var/log/squid/access.log --category infrastructure --json
spectral scan ./src/ --category security --min-confidence high --json

# Audit git commit history for AI coding-tool attribution
spectral git ./repo/ --since 2025-01-01

# Scan environment variables or a .env file for AI API keys and config
printenv | spectral env
spectral env --file .env

# Inspect or validate signatures (exits non-zero on schema or regex errors)
spectral list --category agentic
spectral check
```

## Signature Coverage (206 Bundled Signatures, 5 Categories)

| Category | Count | What It Detects |
| :--- | ---: | :--- |
| `code/` | 34 | Co-author trailers, IDE configs, and session markers for Claude Code, Copilot, Codex, Cursor, Windsurf, Aider, Continue.dev, Tabnine, Amazon Q, Gemini Code Assist, JetBrains AI, Cody, and Zed AI |
| `agentic/` | 52 | Workspace artifacts, logs, and configs for AutoGPT, LangChain, CrewAI, LlamaIndex, Semantic Kernel, Pydantic AI, smolagents, OpenHands, SWE-agent, Haystack, Flowise, Dify, n8n, MCP, LoRA/PEFT, Axolotl, Unsloth, TRL, W&B, LangSmith, Promptfoo, and MLflow |
| `infrastructure/` | 61 | API headers, endpoints, and client traces for Anthropic, OpenAI, Gemini, Vertex AI, Azure OpenAI, Bedrock, Mistral, Groq, Cohere, DeepSeek, xAI, Together, Fireworks, Perplexity, Ollama, vLLM, TGI, LiteLLM, LM Studio, LocalAI, Pinecone, Weaviate, Qdrant, Chroma, Portkey, Helicone, Braintrust, and Langfuse |
| `content/` | 12 | C2PA provenance metadata, image generation metadata markers, and AI code scaffold remnants |
| `security/` | 47 | Prompt injection payloads, shadow AI egress, agentic risk configs, canary/honeytoken triggers, attacker staging IOCs, weak crypto patterns, privilege escalation recon, and process injection API sequences |

Drop custom `.yaml` files into `~/.spectral/signatures/` to extend the embedded database without recompiling, or pass `--sigs <dir>` to override it. See [CONTRIBUTING.md](CONTRIBUTING.md) for the YAML schema and false-positive rules, and [case-studies/INDEX.md](case-studies/INDEX.md) for live repository baselines.

## CLI Reference

```text
spectral scan  <target> [--category <prefix>] [--skip-tests] [--min-confidence high|medium|low] [--json] [-q]
spectral env            [--file <path>] [--category <prefix>] [--min-confidence high|medium|low] [--json] [-q]
spectral git   [repo]   [--since <date>] [--json] [-q]
spectral list           [--category <prefix>] [-q]
spectral check [path]
```

- `--skip-tests` excludes test and VCR cassette directories (`test`, `tests`, `__tests__`, `spec`, `fixtures`, `cassettes`, `vcr_cassettes`, `recordings`, `snapshots`, `testdata`) so recorded HTTP fixtures do not inflate production audits.
- `--sigs <dir>` replaces the bundled plus `~/.spectral/signatures/` set with a custom directory.

## Failure Boundaries (What Is Not Claimed)

- **Artifact detection, not authorship probability:** If an LLM assisted in producing text or code and left no structural, metadata, header, config, or commit artifact, `spectral` reports zero findings.
- **UTF-8 text and size limit:** `scan` reads UTF-8 text files up to 16 MiB (`MAX_FILE_BYTES`). Non-UTF-8 binary files (raw EXIF blobs, compiled binaries, compressed archives) are skipped silently.
- **Conjunctive scope:** `match_all: true` evaluates all content indicators together (`regex` and `string`), separate from `file_path` indicators.
- **Path matching:** `file_path` indicators match against the scanned path string as traversed; relative vs absolute invocation paths can affect substring globs.

## Verification

Run the deterministic Rust test, lint, and signature validation suite locally:

```bash
cargo test --locked
cargo clippy --locked --all-targets -- -D warnings
./target/release/spectral check
```

## Authorized Use & Scope

Intended for defensive incident response, forensic triage, shadow-AI governance, supply-chain audits, and authorized security assessments. Non-clinical computational security tooling only (`advisory_only=True`, `clinical_action_authorized=False`).

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).

---

*Nuclide Research |||*
