Hi, I'm Aryan. I work across full stack engineering and machine learning (Python, PyTorch, TypeScript), with a focus on debugging and improving ML training, data, and inference libraries.

I run [MONOGUILD](https://monoguild.com), a studio for financial software, web platforms, and online stores.

### Projects

* **[prefixlock](https://github.com/Smartkamel/prefixlock)**: Zero dependency MCP tool schema lockfile (`prefixlock.json`), semantic JSON Schema breaking change gate, GitHub Action (`Smartkamel/prefixlock@v0`), bundled `SKILL.md`, stdio MCP server, and `$0.00` offline cassette recorder, replayer, and deterministic stdio mock server for CI (`npx prefixlock demo`, `npx prefixlock lock`, `npx prefixlock check`, `npx prefixlock mock`). Includes an empirical 9 package cross version npm MCP drift benchmark (`19,540` -> `49,013` tokens/turn, 6 of 9 upgrades shipping 102 breaking schema changes), an [interactive client side contract diff lab](https://smartkamel.github.io/prefixlock/), a [Hugging Face Space](https://huggingface.co/spaces/smartkamel/prefixlock), and a [Glama verified MCP listing](https://glama.ai/mcp/servers/Smartkamel/prefixlock) (`claude mcp add prefixlock -- npx -y prefixlock mcp`).
* **[agentshunt](https://github.com/Smartkamel/agentshunt)**: Local Chrome DevTools, runtime firewall, offline transcript auditor and scrubber, MCP server token tax and schema stability auditor (`npx agentshunt mcp-audit`), Git pre push secret guard, GitHub Action (`Smartkamel/agentshunt@v0`), bundled `SKILL.md`, and stdio MCP server for AI coding agents (`npx agentshunt demo`, `npx agentshunt report`, `npx agentshunt scrub`, `npx agentshunt hook install`). Splits head vs tail prompt cache breaks, flags MCP tool schema reordering, deduplicates distinct leaked credentials with offline JWT `exp` rotation triage and per file SHA256 plus rules digest manifests, and stops runaway tool loops with zero production dependencies. Try the [interactive HTML audit report demo](https://smartkamel.github.io/agentshunt/), the [prompt cache cost and secret triage lab](https://smartkamel.github.io/agentshunt/benchmark.html), the [browser auditor and scrubber on Hugging Face Spaces](https://huggingface.co/spaces/smartkamel/agentshunt), the [Glama A rated MCP listing](https://glama.ai/mcp/servers/Smartkamel/agentshunt), or install via the Official MCP Registry (`claude mcp add agentshunt -- npx -y agentshunt mcp`).
* **[lorascope](https://github.com/Smartkamel/lorascope)**: Fast CPU diagnostics, exact low rank SVD analysis, fp16/bf16 precision auditing, and checkpoint diffing for LoRA and PEFT adapters. Includes a 30 adapter real Hugging Face SVD study across 2,940 layers ([MIT benchmark dataset](https://huggingface.co/datasets/smartkamel/lora-svd-benchmark)), a [Hugging Face Space](https://huggingface.co/spaces/smartkamel/lorascope), and a [GitHub Action on Marketplace](https://github.com/marketplace/actions/lorascope-lora-adapter-svd-audit).
* **[chunkdiff](https://github.com/Smartkamel/chunkdiff)**: Zero dependency RAG chunking and retrieval debugger with CLI evaluation, CI regression gates, an interactive [Hugging Face Space](https://huggingface.co/spaces/smartkamel/chunkdiff), and a [GitHub Action on Marketplace](https://github.com/marketplace/actions/chunkdiff-rag-chunking-regression-gate).
* **[dev-archive-2026](https://github.com/Smartkamel/dev-archive-2026)**: Client side verifiable 2026 engineering shipping ledger with WebCrypto SHA256 digest, Solana Mainnet Memo proof, and PNG certificate export ([live app](https://smartkamel.github.io/dev-archive-2026/)).
* **[pytorch-agent-skills](https://github.com/Smartkamel/pytorch-agent-skills)**: Modular AI coding agent skills (`SKILL.md` plus helper scripts) for PyTorch mixed precision, LoRA/PEFT debugging, RAG evaluation, and Hugging Face dataset audits.
* **[slate-ui-kit](https://github.com/Smartkamel/slate-ui-kit)**: Three layer CSS design token system and accessible vanilla JavaScript developer UI kit with dark/light mode and command palette.
* **[solrisk-terminal](https://github.com/Smartkamel/solrisk-terminal)**: Trading risk terminal for Solana with a backtester and a practice desk that blocks orders above your own limits.

### Selected Open Source Contributions

* **punkpeye/fastmcp** ([#819](https://github.com/punkpeye/fastmcp/pull/819)): Prevent startup crash when scanning session tracking headers across Zod and Standard Schema tool schemas (shipped in `fastmcp v4.33.3`).
* **huggingface/pytorch-image-models** ([#2946](https://github.com/huggingface/pytorch-image-models/pull/2946)): Support rectangular and odd resolutions and resize relative and absolute positional embeddings in the MViTv2 checkpoint filter.
* **huggingface/pytorch-image-models** ([#2953](https://github.com/huggingface/pytorch-image-models/pull/2953)): Prevent upscaling and padding in `CenterCropToSequence` via `max_ratio=1.0`.
* **kornia/kornia** ([#7075](https://github.com/kornia/kornia/pull/7075)): Prevent half precision overflow and preserve duplicate augmentations in profiler.
* **huggingface/trl** ([#9136](https://github.com/huggingface/trl/pull/9136)): Copy `ParameterDict` adapter weights into reference adapters in DPO, GRPO, KTO, and RLOO trainers.
* **huggingface/datasets** ([#9365](https://github.com/huggingface/datasets/pull/9365)): Fix `SharedBlockCacheFileSystem` negative offsets in `cat_file` and `CachedBlockFile.readline`.
* **huggingface/sentence-transformers** ([#4654](https://github.com/huggingface/sentence-transformers/pull/4654)): Restore PEFT adapter checkpoints in place in `BaseTrainer._load_from_checkpoint`.
* **huggingface/sentence-transformers** ([#4631](https://github.com/huggingface/sentence-transformers/pull/4631)): Preserve unnormalized embeddings for non cosine models in `mine_hard_negatives`.
* **huggingface/sentence-transformers** ([#4617](https://github.com/huggingface/sentence-transformers/pull/4617)): Expose `similarity` and `similarity_pairwise` on wrapped models in losses.
* **huggingface/sentence-transformers** ([#4609](https://github.com/huggingface/sentence-transformers/pull/4609)): Fix `learning_rate_mapping` leaking frozen parameters into the optimizer.

### Contact

* Website: [monoguild.com](https://monoguild.com)
* Hugging Face: [huggingface.co/smartkamel](https://huggingface.co/smartkamel)
* Dev.to: [dev.to/smartkamel](https://dev.to/smartkamel)
* Email: monoguildteam@gmail.com
