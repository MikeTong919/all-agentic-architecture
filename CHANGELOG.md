# Changelog

All notable changes to this project will be documented in this file. From `0.2.0` onward this file is maintained automatically by [release-please](https://github.com/googleapis/release-please) from [Conventional Commit](https://www.conventionalcommits.org/) messages.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0](https://github.com/MikeTong919/all-agentic-architecture/compare/v1.0.0...v2.0.0) (2026-12-30)


### ⚠ BREAKING CHANGES

* **core:** passing an option an architecture does not take raises TypeError.
* **llm:** requires langchain-core, langchain and langgraph 1.x. The default vector store is the in-memory one, and LLM_MODEL no longer defaults to Llama 3.3 70B for every provider.

### Features

* 17 foundational architecture patterns ([55e3a8c](https://github.com/MikeTong919/all-agentic-architecture/commit/55e3a8cd3f5d7769829c5b82ea155894fb3e60dd))
* 18 advanced architecture patterns ([8ad985a](https://github.com/MikeTong919/all-agentic-architecture/commit/8ad985a4520c032f0263fc5bbc4fc539494d74cb))
* add DeepSeek provider + Mixture of Agents (MoA) architecture ([#18](https://github.com/MikeTong919/all-agentic-architecture/issues/18)) ([ddcd776](https://github.com/MikeTong919/all-agentic-architecture/commit/ddcd776e94d30703a0e5a1e320d75db33c0c0edb))
* **benchmarks:** 17-task suite + run_benchmark.py + leaderboard ([4fe4c89](https://github.com/MikeTong919/all-agentic-architecture/commit/4fe4c89920fc9856ac1bda582023eb46517884b0))
* **core:** Architecture ABC + factories + memory/tools/ui scaffolding ([f7cfc01](https://github.com/MikeTong919/all-agentic-architecture/commit/f7cfc014238850c05c3fd38b5c004e93d8e06e14))
* **data:** Stardust sample corpus for the RAG-family notebooks ([1757aba](https://github.com/MikeTong919/all-agentic-architecture/commit/1757aba88bf25fd95c9e45d12f9facba1c0b9c6a))
* **notebooks:** notebook 36, Mixture of Agents, built and executed ([e2016e3](https://github.com/MikeTong919/all-agentic-architecture/commit/e2016e31670fdff3eaaf78817e17b13871d8531d))
* **scripts:** execute_notebooks.py driver ([a2d0dc0](https://github.com/MikeTong919/all-agentic-architecture/commit/a2d0dc027267b0c38a7a8c10f15b306eb6ffbc98))
* **scripts:** notebook_builder helper for the canonical 11-section template ([1ad0b9a](https://github.com/MikeTong919/all-agentic-architecture/commit/1ad0b9a42d0158b580711a501a75af6a06c2c600))
* **tools:** SEARCH_BACKEND=mcp searches through a keyless MCP server ([c1f4911](https://github.com/MikeTong919/all-agentic-architecture/commit/c1f4911ccfb21e82badfd584c68519d05556ef92))
* **tools:** SEARCH_MCP_API_KEY for an MCP search server's key ([f707214](https://github.com/MikeTong919/all-agentic-architecture/commit/f707214452498e02e4d8dbd47eb04236f60e6f00))


### Bug Fixes

* **agents:** MemGPT and SWEAgent require the arguments of their actions ([87164a3](https://github.com/MikeTong919/all-agentic-architecture/commit/87164a3f38abe811f4d33a817b8479e83f0bb855))
* **agents:** SWEAgent and MemGPT tell the model what is missing instead of failing quietly ([ebfac54](https://github.com/MikeTong919/all-agentic-architecture/commit/ebfac5459b37dbf8477b3c2f4638716b1da773da))
* **ci:** relax over-strict ruff config and fix the few real lint hits ([da0c2e0](https://github.com/MikeTong919/all-agentic-architecture/commit/da0c2e0bc551fcacdcad0704d2eeab2c8f1b4c8f))
* **ci:** ruff-format whole tree, remove missing mkdocs custom_dir, give pytest dummy keys ([8952316](https://github.com/MikeTong919/all-agentic-architecture/commit/895231671f51f815d7b7bfaaef189edf563a7523))
* **config:** an empty value in .env means not set ([67da6d5](https://github.com/MikeTong919/all-agentic-architecture/commit/67da6d548a2b32d54b5e5306cfa89e11dc78607e))
* **core:** an unknown architecture option is an error, not ignored ([2bba10e](https://github.com/MikeTong919/all-agentic-architecture/commit/2bba10e7f8166c374285bc3d72e4e6b79ad31581))
* import the LLM factory lazily, which the settings' provider lookup needs ([46f28d0](https://github.com/MikeTong919/all-agentic-architecture/commit/46f28d072e8a6350df8debfb804801d18fadd9b1))
* **llm:** each provider gets its own default model, and Google, Ollama and embeddings work ([885d546](https://github.com/MikeTong919/all-agentic-architecture/commit/885d546c0c37c1240b86bafc20cb87fda692dafd))
* **llm:** give Ollama a 16k context window by default ([88abd24](https://github.com/MikeTong919/all-agentic-architecture/commit/88abd24134a05d6b645410934f2d9c715c2100b0))
* **llm:** Ollama supports structured output ([00b82cb](https://github.com/MikeTong919/all-agentic-architecture/commit/00b82cb20b98be54c58767ea5bd2d5507d63d77c))
* **llm:** replace the default models providers have retired ([ee4d625](https://github.com/MikeTong919/all-agentic-architecture/commit/ee4d625f3f40a95426e29860cb61c76cdb284449))
* **moa:** each layer reads only the layer before it, as in the paper ([38de243](https://github.com/MikeTong919/all-agentic-architecture/commit/38de243a702d292860492618bb63e3ed22c8980c))
* **notebooks:** stop hardcoding Nebius models that have been retired ([7c6be7b](https://github.com/MikeTong919/all-agentic-architecture/commit/7c6be7b89cd17a19dfb0f183be930198474e3c8c))
* **readme:** make architecture-family bento clickable end-to-end ([d00c42f](https://github.com/MikeTong919/all-agentic-architecture/commit/d00c42f45bb7387a0ead81fc6c4bf94dd788362b))
* **readme:** use relative MD paths so links work on GitHub immediately ([1fe3906](https://github.com/MikeTong919/all-agentic-architecture/commit/1fe3906bf4b046b160ee82e99266600082c7de68))
* **tests:** stub get_embeddings() so unit tests never call a real API ([7c4b0e0](https://github.com/MikeTong919/all-agentic-architecture/commit/7c4b0e027cad56123ac8ec3d25fcbe465716adaf))


### Documentation

* Mixture of Agents in the listings, keyless search and a free local path in the README ([4673710](https://github.com/MikeTong919/all-agentic-architecture/commit/4673710dc97745a879022186fedf53fe98f412d5))
* MkDocs Material site with bespoke dark-only aesthetic ([f1afd30](https://github.com/MikeTong919/all-agentic-architecture/commit/f1afd30e9d5eedd66adbb21f3dd5cc211d576509))
* **readme:** modern emoji-free README rewrite ([e4ae942](https://github.com/MikeTong919/all-agentic-architecture/commit/e4ae942c365ac2090b0c9fb13423dece3fdea947))
* **readme:** premium hero, badge row, stats block, star-history chart ([7b11086](https://github.com/MikeTong919/all-agentic-architecture/commit/7b11086afb0a36fefe9e7f7a204db6ac3dad58db))
* **scripts:** orient visitors who click into scripts/ ([0839ed3](https://github.com/MikeTong919/all-agentic-architecture/commit/0839ed3cfaced603890e842c2da3fd5490d5baf7))
* sync the site's notebook copies with notebooks/ ([1dcbbe3](https://github.com/MikeTong919/all-agentic-architecture/commit/1dcbbe3a225041337c1c391d0ca54c3933bb9313))
* the November 2026 models, keyless search, OpenRouter and OpenAI-compatible servers ([8c5f17c](https://github.com/MikeTong919/all-agentic-architecture/commit/8c5f17c55bebf31db735596f3372d1bcb4a83f05))
* the test numbers, and what the real-model sweep showed ([73dd41a](https://github.com/MikeTong919/all-agentic-architecture/commit/73dd41ab20eba356690af4071172b1023da4ae45))


### Tests

* 320 tests covering all 35 architectures + notebooks + helpers ([d8001b7](https://github.com/MikeTong919/all-agentic-architecture/commit/d8001b7f139143b956c2467dc71a02e754a8968f))
* **integration:** five tests that could not fail or could not pass ([09f6120](https://github.com/MikeTong919/all-agentic-architecture/commit/09f612021d7c3ac0ff65e375b16657671b06bd7e))
* **integration:** INTEGRATION_LLM_KWARGS passes extra model arguments to the sweep ([3339a56](https://github.com/MikeTong919/all-agentic-architecture/commit/3339a56dc65387fd4647b40c5f8d8d706d2d998a))
* **integration:** the CellularAutomata grid is one string literal ([84762b8](https://github.com/MikeTong919/all-agentic-architecture/commit/84762b8cd089d4c28fcc44bcb7c76b8cbbbda0c5))
* providers, embeddings fallback, the in-memory store, search backends and MCP tools ([1cb53a5](https://github.com/MikeTong919/all-agentic-architecture/commit/1cb53a54b44768eb8c30849138534845b575b960))
* the integration sweep retrieves with the real embeddings model ([4459e9f](https://github.com/MikeTong919/all-agentic-architecture/commit/4459e9f63f62d685da10eaf8b8c0f1b35468a5ec))


### Chores

* **main:** release 0.3.0 ([8bcf4d8](https://github.com/MikeTong919/all-agentic-architecture/commit/8bcf4d83d11c7f747889ebbeb26e1cf27b299818))
* **main:** release 0.3.0 ([a69e47e](https://github.com/MikeTong919/all-agentic-architecture/commit/a69e47ed0b6d3ab8973890522ad527a817252616))
* **main:** release 1.0.0 ([6dfcd7c](https://github.com/MikeTong919/all-agentic-architecture/commit/6dfcd7cb03f9b46951b335eb6e60c54eec3db077))
* **main:** release 1.0.0 ([02fad85](https://github.com/MikeTong919/all-agentic-architecture/commit/02fad85737364b2aca92bd52e147ee6ae7e00a85))
* pre-commit + community docs (CONTRIBUTING, COC, SECURITY, CHANGELOG) ([f67cf67](https://github.com/MikeTong919/all-agentic-architecture/commit/f67cf67d5fc2bdedd1021ee600710e63672c6493))
* remove pre-rebuild notebooks and obsolete requirements.txt ([1b0a767](https://github.com/MikeTong919/all-agentic-architecture/commit/1b0a767a666cbadea86e7d67cfcfcffd72622a39))

## [1.0.0](https://github.com/FareedKhan-dev/all-agentic-architectures/compare/v0.3.0...v1.0.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* **core:** passing an option an architecture does not take raises TypeError.
* **llm:** requires langchain-core, langchain and langgraph 1.x. The default vector store is the in-memory one, and LLM_MODEL no longer defaults to Llama 3.3 70B for every provider.

### Features

* add DeepSeek provider + Mixture of Agents (MoA) architecture ([#18](https://github.com/FareedKhan-dev/all-agentic-architectures/issues/18)) ([377f57e](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/377f57e29609565030836db2f20709944bb7c59c))
* **notebooks:** notebook 36, Mixture of Agents, built and executed ([14419ce](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/14419cefe3c92224d5f175626ef6ddd980cdbd5d))
* **tools:** SEARCH_BACKEND=mcp searches through a keyless MCP server ([db5721b](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/db5721baaeeb256032a65212a936bedf33fda7be))
* **tools:** SEARCH_MCP_API_KEY for an MCP search server's key ([53b887a](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/53b887a6083dd009aff7e93f8ca9d1f8f377af76))


### Bug Fixes

* **agents:** MemGPT and SWEAgent require the arguments of their actions ([5458d90](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/5458d9085704576801fead51ffaf3936e44747cd))
* **agents:** SWEAgent and MemGPT tell the model what is missing instead of failing quietly ([347cf6c](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/347cf6c131469a7eb3446a0dad54eab91272832c))
* **config:** an empty value in .env means not set ([f20e476](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/f20e476c8d90b72e2a76e4944c5d80305f26c9ab))
* **core:** an unknown architecture option is an error, not ignored ([85b37b9](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/85b37b9388b6e301d9d0cafaa9434645655d3ae4))
* import the LLM factory lazily, which the settings' provider lookup needs ([82979a7](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/82979a7621dcfc75b8472d74edcf8e1248c064d8))
* **llm:** each provider gets its own default model, and Google, Ollama and embeddings work ([401a423](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/401a423cec0a9eb0ef7ac8f2dfd5699655df25cd))
* **llm:** give Ollama a 16k context window by default ([9c807e0](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/9c807e0adefffd05921c41a930a8fa7e0df8824b))
* **llm:** Ollama supports structured output ([21ec15a](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/21ec15a340c23c732c2f92b0a5aee69f6f3c4bdc))
* **llm:** replace the default models providers have retired ([7ec1bf9](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/7ec1bf9ea225fc51df608f6f338998696de1f139))
* **moa:** each layer reads only the layer before it, as in the paper ([d970124](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/d970124702f5332aac790038733017637f8fcaf7))
* **notebooks:** stop hardcoding Nebius models that have been retired ([a7d7d14](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/a7d7d144dc30236f54aac160811665873edb8dc8))


### Documentation

* Mixture of Agents in the listings, keyless search and a free local path in the README ([f727f65](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/f727f65d52b0078981dc097cdc9fc52e5e789be9))
* sync the site's notebook copies with notebooks/ ([18586d9](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/18586d92b8ca782dd27aaadc11c1b3fa87d83e76))
* the November 2026 models, keyless search, OpenRouter and OpenAI-compatible servers ([126b127](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/126b127c19a4e14203badcb7ff6c8cb27a98c3a7))
* the test numbers, and what the real-model sweep showed ([7649699](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/7649699ada388a0c2ee471f4cd8265310280651c))


### Tests

* **integration:** five tests that could not fail or could not pass ([d1692ce](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/d1692ced00f9b7a1e3881793c381de450add17b7))
* **integration:** INTEGRATION_LLM_KWARGS passes extra model arguments to the sweep ([e936899](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/e936899038121cfa8868c93ca5542d461f9a535c))
* **integration:** the CellularAutomata grid is one string literal ([70b8230](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/70b82304d0c2b7ee4de561b8f2dbd0246a858432))
* providers, embeddings fallback, the in-memory store, search backends and MCP tools ([9b8c13f](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/9b8c13fc7997597bb010ac1ebc36e4b7d40f54e8))
* the integration sweep retrieves with the real embeddings model ([56b66b8](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/56b66b8848997d0e6353c0c477a22a0632328500))

## [0.3.0](https://github.com/FareedKhan-dev/all-agentic-architectures/compare/v0.2.0...v0.3.0) (2026-05-28)


### Features

* 17 foundational architecture patterns ([c09a801](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/c09a8012854069efe6a7d8f6b4a276be0056ca5d))
* 18 advanced architecture patterns ([af34630](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/af3463027095ea114aa30775e86d6f6a4e63e9f9))
* **benchmarks:** 17-task suite + run_benchmark.py + leaderboard ([ad3fd8d](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/ad3fd8d6a74e364dc4a6602e2f92e08da0165e9e))
* **core:** Architecture ABC + factories + memory/tools/ui scaffolding ([7626a5f](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/7626a5f7bcee31354fe836bbf1bbc095604fd550))
* **data:** Stardust sample corpus for the RAG-family notebooks ([79e27bf](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/79e27bf8ac2e9c7e1469b3b1d81785f1cb58d978))
* **scripts:** execute_notebooks.py driver ([bd54cbe](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/bd54cbefb51d6b8cf54ea8be29bfba6b210d1f17))
* **scripts:** notebook_builder helper for the canonical 11-section template ([5828d91](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/5828d91da5169ac6791031d64a25a30141056124))


### Bug Fixes

* **ci:** relax over-strict ruff config and fix the few real lint hits ([890913f](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/890913f0e7371c263496ad6f3924faba22c19f08))
* **ci:** ruff-format whole tree, remove missing mkdocs custom_dir, give pytest dummy keys ([15e6112](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/15e611237379844910ca41d7441ca426d9c95a23))
* **readme:** make architecture-family bento clickable end-to-end ([2f80758](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/2f80758f9d1d2871454249d2c4c942bd1e7767a9))
* **readme:** use relative MD paths so links work on GitHub immediately ([57e948b](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/57e948bab9dadbcdf86e2124197ef1c62a5dc034))
* **tests:** stub get_embeddings() so unit tests never call a real API ([fad1e23](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/fad1e23a858f9153ae7ec05b686863438790f4d1))


### Documentation

* MkDocs Material site with bespoke dark-only aesthetic ([f4bab7a](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/f4bab7aa92d2c69707b47f832d67f52b31d7b7f9))
* **readme:** modern emoji-free README rewrite ([576957b](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/576957b81080597e341346d05c5b1af4a7a4f189))
* **readme:** premium hero, badge row, stats block, star-history chart ([f50cae1](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/f50cae196ba4afc452c81e0286e4c48259f5e690))
* **scripts:** orient visitors who click into scripts/ ([e4b82fb](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/e4b82fb221680d626f5723f7f6eea79d6eb15cc1))


### Tests

* 320 tests covering all 35 architectures + notebooks + helpers ([35cfeff](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/35cfeff6b1ac5bde6e132d2cff7d1d76072d7a8b))


### Chores

* pre-commit + community docs (CONTRIBUTING, COC, SECURITY, CHANGELOG) ([0c94ba8](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/0c94ba84d32b35b8e4f2b3349b69eb7b83b10eb8))
* remove pre-rebuild notebooks and obsolete requirements.txt ([67dacf6](https://github.com/FareedKhan-dev/all-agentic-architectures/commit/67dacf689ec89bde2bc3b91d1e0dcda9657a2e88))

## [0.2.0] — 2026-05-28

### Features

- **18 new architectures** — Reflexion, Self-Discover, Chain-of-Verification, Self-Consistency, LATS, Agentic RAG, Corrective RAG, Self-RAG, Adaptive RAG, GraphRAG, Multi-Agent Debate, Voyager, STORM, MemGPT, Constitutional AI, SWE-Agent, BrowserAgent, Agent Workflow Memory.
- **The deterministic-picker pattern** documented and applied across every LLM-as-Scorer surface (13 architectures).
- **Real browser control** in `BrowserAgent` (notebook 34) via Playwright + headless Chromium, with a hard Python safety gate (`_check_safety()`).
- **Real subprocess execution** in `Voyager` (notebook 29) — skills run in fresh isolated Python processes with a 5-second timeout.
- **Real web research** in `STORM` (notebook 30) — all per-perspective questions are answered via live Tavily search.
- **Shared `STARDUST_CORPUS`** under `agentic_architectures.data` — fictional 12-document knowledge base used by all five RAG-family notebooks.
- **Benchmark suite** at `benchmarks/tasks.yaml` covering all 35 architectures across 17 task families; runner emits `docs/benchmarks.md` leaderboard.

### Tests

- `tests/unit/test_registry.py` — parametrized sweep over every registered architecture (106 test instances).
- `tests/notebooks/test_notebook_integrity.py` — static integrity checks for all 35 notebooks (141 instances).
- `tests/unit/test_pure_python.py` — deep coverage of pure-Python helpers (haiku checker, composite scorers, subprocess executor, safety gate, sandbox path resolver).
- `tests/integration/test_integration_all.py` — env-gated real-LLM happy paths for every architecture (37 instances).

### Documentation

- New MkDocs Material site (dark-mode aesthetic, gradient hero, bento family grid) covering: Getting Started, Architectures (35 embedded notebooks), Tutorials, Benchmarks, auto-generated API reference.
- Tutorials: `deterministic-picker.md`, `memory.md`, `adding-your-own.md`.

### CI / Tooling

- GitHub Actions: `ci.yml` (ruff + mypy + pytest matrix on 3.10/3.11/3.12), `docs.yml` (auto-deploy to GitHub Pages on push to main), `notebook-execute.yml` (manual-only re-execute via papermill — no cron), `release.yml` (release-please → PyPI).
- Dependabot grouped weekly updates for langchain/docs/test-and-lint deps + GitHub Actions.
- Issue templates (bug, feature, new-architecture) + PR template with deterministic-picker checklist.

## [0.1.0] — 2025-09 (initial)

- 17 foundational architectures (Reflection, Tool Use, ReAct, Planning, Multi-Agent, PEV, Blackboard, Episodic+Semantic, ToT, Mental Loop, Meta-Controller, Graph Memory, Ensemble, Dry-Run, RLHF Self-Improvement, Cellular Automata, Reflexive Metacognitive).
- Single-provider (Nebius) implementation.
