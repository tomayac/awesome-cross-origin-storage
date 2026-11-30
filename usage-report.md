# Cross-Origin Storage usage on GitHub

Scanned 2026-11-30. 1718 files matched the search. After dropping vendored libraries, agent skills, 11 copies, and 5 repositories that only carry IDL generated from [webref](https://github.com/w3c/webref), 22 repositories use the new API, 7 only the old one, and 33 only link to the specification. 🆕 marks repositories not seen in the previous run, which also appear in the [RSS feed](usage-report.xml).

## `getFileHandle()`

### Code

- [DefinitelyTyped/DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) (★51493, pushed 2026-11-30): The repository for high quality TypeScript type definitions.
  - [types/wicg-cross-origin-storage/wicg-cross-origin-storage-tests.ts](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/9b06ed7f0e7353db5b851944e56ce2c3dfeb3ce8/types/wicg-cross-origin-storage/wicg-cross-origin-storage-tests.ts) (code, also old API)
  - [types/wicg-cross-origin-storage/index.d.ts](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/9b06ed7f0e7353db5b851944e56ce2c3dfeb3ce8/types/wicg-cross-origin-storage/index.d.ts) (code, also old API)
- [emscripten-core/emscripten](https://github.com/emscripten-core/emscripten) (★27798, pushed 2026-11-30): Emscripten: An LLVM-to-WebAssembly Compiler
  - [src/preamble.js](https://github.com/emscripten-core/emscripten/blob/38394162a759a7a7660cdbee5e38edb3d1fb64f7/src/preamble.js) (code)
  - [site/source/docs/compiling/CrossOriginStorage.rst](https://github.com/emscripten-core/emscripten/blob/38394162a759a7a7660cdbee5e38edb3d1fb64f7/site/source/docs/compiling/CrossOriginStorage.rst) (docs or mention)
- [chromium/chromium](https://github.com/chromium/chromium) (★25476, pushed 2026-11-30): The official GitHub mirror of the Chromium source
  - [content/browser/cross_origin_storage/cross_origin_storage_browsertest.cc](https://github.com/chromium/chromium/blob/571e0e3e479a88e84d5d5392aeddc1a06787ddc2/content/browser/cross_origin_storage/cross_origin_storage_browsertest.cc) (code, also old API)
  - [content/browser/cross_origin_storage/cross_origin_storage_manager_impl.h](https://github.com/chromium/chromium/blob/571e0e3e479a88e84d5d5392aeddc1a06787ddc2/content/browser/cross_origin_storage/cross_origin_storage_manager_impl.h) (code)
  - [content/browser/cross_origin_storage/cross_origin_storage_manager_impl.cc](https://github.com/chromium/chromium/blob/571e0e3e479a88e84d5d5392aeddc1a06787ddc2/content/browser/cross_origin_storage/cross_origin_storage_manager_impl.cc) (code)
- 🆕 [huggingface/transformers.js](https://github.com/huggingface/transformers.js) (★16459, pushed 2026-11-30): State-of-the-art Machine Learning for the web. Run 🤗 Transformers directly in your browser, with no need for a server!
  - [packages/transformers/src/utils/cache/CrossOriginStorageCache.js](https://github.com/huggingface/transformers.js/blob/9f35cd630ec6ffd407aaa3db2841467bee93727d/packages/transformers/src/utils/cache/CrossOriginStorageCache.js) (code)
  - [packages/transformers/src/utils/cache/cross-origin-storage.d.ts](https://github.com/huggingface/transformers.js/blob/9f35cd630ec6ffd407aaa3db2841467bee93727d/packages/transformers/src/utils/cache/cross-origin-storage.d.ts) (code)
  - [packages/transformers/tests/utils/session_env_resources.test.js](https://github.com/huggingface/transformers.js/blob/9f35cd630ec6ffd407aaa3db2841467bee93727d/packages/transformers/tests/utils/session_env_resources.test.js) (test)
- [apache/tvm](https://github.com/apache/tvm) (★13932, pushed 2026-11-24): Open Machine Learning Compiler Framework
  - [web/src/artifact_cache.ts](https://github.com/apache/tvm/blob/1091f2fc97187bdef99272cb2c598dc3dd572d7c/web/src/artifact_cache.ts) (code)
- [ngxson/wllama](https://github.com/ngxson/wllama) (★1429, pushed 2026-11-30): WebAssembly binding for llama.cpp - Enabling on-browser LLM inference
  - [src/storage/cos.ts](https://github.com/ngxson/wllama/blob/eab61b0383f6d1995d4948e4f66e9059bc184af7/src/storage/cos.ts) (code)
  - [src/testing/cos.test.ts](https://github.com/ngxson/wllama/blob/eab61b0383f6d1995d4948e4f66e9059bc184af7/src/testing/cos.test.ts) (test)
- [software-mansion/popcorn](https://github.com/software-mansion/popcorn) (★791, pushed 2026-11-30): Running Elixir in the browser
  - [popcorn/js/src/assets.ts](https://github.com/software-mansion/popcorn/blob/86b8f4e1fac35a8cb46c7d48c1323dbda99acd3a/popcorn/js/src/assets.ts) (code)
  - [popcorn/js/e2e/runtime.spec.ts](https://github.com/software-mansion/popcorn/blob/86b8f4e1fac35a8cb46c7d48c1323dbda99acd3a/popcorn/js/e2e/runtime.spec.ts) (test)
- [danielroe/cross-origin-storage](https://github.com/danielroe/cross-origin-storage) (★35, pushed 2026-11-30): Load shared dependencies from Cross-Origin Storage (COS).
  - [packages/vite-plugin-cross-origin-storage/src/loader.ts](https://github.com/danielroe/cross-origin-storage/blob/3ae4b1d2c0a6fb9ccd3ecf70143c31b4300b75b3/packages/vite-plugin-cross-origin-storage/src/loader.ts) (code)
  - [packages/vite-plugin-cross-origin-storage/test/browser.test.ts](https://github.com/danielroe/cross-origin-storage/blob/3ae4b1d2c0a6fb9ccd3ecf70143c31b4300b75b3/packages/vite-plugin-cross-origin-storage/test/browser.test.ts) (test)
- [narcotic-sh/parakeet.wgsl](https://github.com/narcotic-sh/parakeet.wgsl) (★20, pushed 2026-11-04): Port of NVIDIA's Parakeet TDT 0.6B V2 model in raw WebGPU + SIMD WASM
  - [src/model-cache.ts](https://github.com/narcotic-sh/parakeet.wgsl/blob/3e1844ff18a3216bc29ad7077b759de9705559e6/src/model-cache.ts) (code)
  - [test/model-cache.test.ts](https://github.com/narcotic-sh/parakeet.wgsl/blob/3e1844ff18a3216bc29ad7077b759de9705559e6/test/model-cache.test.ts) (test)
  - [test/model-cache-invariants.test.ts](https://github.com/narcotic-sh/parakeet.wgsl/blob/3e1844ff18a3216bc29ad7077b759de9705559e6/test/model-cache-invariants.test.ts) (test)
- [FireTable/project-xiaochun](https://github.com/FireTable/project-xiaochun) (★8, pushed 2026-11-22): 100% browser-native anime VTuber — local LLM (WebLLM Qwen3) + EMAGE full-body motion + Edge-TTS. Real-time chat with VRM characters, no backend.
  - [packages/web-runtime/src/artifact_cache.ts](https://github.com/FireTable/project-xiaochun/blob/0cabca463744f3833c59c70fe6febdbf9906fba3/packages/web-runtime/src/artifact_cache.ts) (code)
- [adelpro/quranlm](https://github.com/adelpro/quranlm) (★1, pushed 2026-11-18): QuranLM is a browser-side AI companion for the Quran, built on top of LiteRT-LM — Google's in-browser LLM runtime powered by WebGPU. A Gemma model runs entirely on your device: every prompt, every response, every Quran search happens locally. Nothing leaves your machine, nothing is logged.
  - [src/services/cross-origin-storage.ts](https://github.com/adelpro/quranlm/blob/961821772b047ef9511323463016ce1ad41c606e/src/services/cross-origin-storage.ts) (code, also old API)
  - [src/vite-env.d.ts](https://github.com/adelpro/quranlm/blob/961821772b047ef9511323463016ce1ad41c606e/src/vite-env.d.ts) (code, also old API)
- [ykoh42/web-llm-adapters](https://github.com/ykoh42/web-llm-adapters) (★0, pushed 2026-11-13): WebLLM adapters for AI agent frameworks.
  - [examples/strands-web-llm/browser/src/engine/load.ts](https://github.com/ykoh42/web-llm-adapters/blob/a98dc93ab8c158a3dc632461c890e958ce313e91/examples/strands-web-llm/browser/src/engine/load.ts) (code)

### Docs or mention

- [huggingface/blog](https://github.com/huggingface/blog) (★3583, pushed 2026-11-30): Public repo for HF blog posts
  - [cross-origin-storage.md](https://github.com/huggingface/blog/blob/22c0b0e901b124640dde7d1a76b086cc3a11210c/cross-origin-storage.md) (docs or mention)
- [cybozu/frontend-monthly](https://github.com/cybozu/frontend-monthly) (★15, pushed 2026-11-20)
  - [src/content/posts/2026/11.md](https://github.com/cybozu/frontend-monthly/blob/062509a7a4c52763ddd227bfce0508b9cdc7885d/src/content/posts/2026/11.md) (docs or mention)
- [kripken/emscripten-site](https://github.com/kripken/emscripten-site) (★14, pushed 2026-11-30): Emscripten website
  - [_sources/docs/compiling/CrossOriginStorage.rst.txt](https://github.com/kripken/emscripten-site/blob/c3dd693bb589bc4f26929f8e430aa4298975c787/_sources/docs/compiling/CrossOriginStorage.rst.txt) (docs or mention)
  - [docs/compiling/CrossOriginStorage.html](https://github.com/kripken/emscripten-site/blob/c3dd693bb589bc4f26929f8e430aa4298975c787/docs/compiling/CrossOriginStorage.html) (docs or mention)
- [speced/bikeshed-data](https://github.com/speced/bikeshed-data) (★11, pushed 2026-11-30): Bikeshed datafiles and scripts to update them.
  - [data/anchors/anchors-cr.data](https://github.com/speced/bikeshed-data/blob/3c9561e139f65d54c4512b1e5bec98f63f2a4234/data/anchors/anchors-cr.data) (docs or mention)
  - [data/anchors/anchors-ha.data](https://github.com/speced/bikeshed-data/blob/3c9561e139f65d54c4512b1e5bec98f63f2a4234/data/anchors/anchors-ha.data) (docs or mention)
  - [data/anchors/anchors-ge.data](https://github.com/speced/bikeshed-data/blob/3c9561e139f65d54c4512b1e5bec98f63f2a4234/data/anchors/anchors-ge.data) (docs or mention)
- [ahmadalfy/blog](https://github.com/ahmadalfy/blog) (★4, pushed 2026-11-17): Source code for alfy.me
  - [_posts/2026-08-31-cross-origin-storage.md](https://github.com/ahmadalfy/blog/blob/14cd0e1f92a5ddb0cc1b798e8889eda01cc28ded/_posts/2026-08-31-cross-origin-storage.md) (docs or mention)
- 🆕 [urnetwork/sidecar](https://github.com/urnetwork/sidecar) (★1, pushed 2026-11-30): Infrastructure for agents
  - [research_notes/Local models in web browsers/storage_delivery_lifecycle.md](https://github.com/urnetwork/sidecar/blob/c5a14e7fb3a1c2d3d3d786b3444cd6f2e0fc9148/research_notes/Local models in web browsers/storage_delivery_lifecycle.md) (docs or mention, also old API)
- [foolip/spec-stats](https://github.com/foolip/spec-stats) (★0, pushed 2026-11-30)
  - [data/github/whatwg/html/issues/12770/index.json](https://github.com/foolip/spec-stats/blob/235a46fa4c3fd2028e17006aed69a834a2207cce/data/github/whatwg/html/issues/12770/index.json) (docs or mention)
  - [data/github/whatwg/html/issues/12771/index.json](https://github.com/foolip/spec-stats/blob/235a46fa4c3fd2028e17006aed69a834a2207cce/data/github/whatwg/html/issues/12771/index.json) (docs or mention)
  - [data/github/whatwg/fetch/issues/1954/index.json](https://github.com/foolip/spec-stats/blob/235a46fa4c3fd2028e17006aed69a834a2207cce/data/github/whatwg/fetch/issues/1954/index.json) (docs or mention)
- [klaaay/weekly-gen](https://github.com/klaaay/weekly-gen) (★0, pushed 2026-11-30)
  - [outputs/2026-11-19_frontendfoc_Frontend_Focus_Issue_767_summary.md](https://github.com/klaaay/weekly-gen/blob/0bf89055c18d9df2a99c55c681cbabc1a1854a35/outputs/2026-11-19_frontendfoc_Frontend_Focus_Issue_767_summary.md) (docs or mention)
  - [outputs/2026-11-18_javascriptweekly_JavaScript_Weekly_Issue_811_summary.md](https://github.com/klaaay/weekly-gen/blob/0bf89055c18d9df2a99c55c681cbabc1a1854a35/outputs/2026-11-18_javascriptweekly_JavaScript_Weekly_Issue_811_summary.md) (docs or mention)
- [sakupi01/csswg-llm-wiki-raw](https://github.com/sakupi01/csswg-llm-wiki-raw) (★0, pushed 2026-11-26): Raw-data mirror layer for csswg-llm-wiki (CSSWG primary sources)
  - [github/csswg-drafts/issues/14xxx/14056.md](https://github.com/sakupi01/csswg-llm-wiki-raw/blob/3c7979c534d854b70bb716399b9328a0768c5e29/github/csswg-drafts/issues/14xxx/14056.md) (docs or mention)
- [wuhy80/llm-news-tracker](https://github.com/wuhy80/llm-news-tracker) (★0, pushed 2026-11-30): 大模型行业落地、Agent 技术、模型发布与评测的日/周/月静态情报站
  - [data/articles/2026/06/23/2fa0e37477dd.json](https://github.com/wuhy80/llm-news-tracker/blob/c51d7d504b2a8657718e99b703323f244a97291e/data/articles/2026/06/23/2fa0e37477dd.json) (docs or mention)

## Old API (`requestFileHandle()`)

### Code

- [koneb71/vikado](https://github.com/koneb71/vikado) (★2, pushed 2026-11-30): Free, open-source, local-first web video editor with server-side MP4 export
  - [web/.pnpm-store/v11/files/1c/f6500752f827735d8f7ebb1372df9d1ecf84c9ab8527e9ce94235d1d8668973261c07392d3dbfd7482c771150657706dbd5c6ec98b39e09cca18896a8f6b6d](https://github.com/koneb71/vikado/blob/d339f6aea6adf7b0a85dd731f4c8b55d2585915e/web/.pnpm-store/v11/files/1c/f6500752f827735d8f7ebb1372df9d1ecf84c9ab8527e9ce94235d1d8668973261c07392d3dbfd7482c771150657706dbd5c6ec98b39e09cca18896a8f6b6d) (code)
  - [web/.pnpm-store/v11/files/94/874140900f4bc9e2a1182e5a8ece440fb6985623c133ea73f4958fdcc76e5a8b9f9891b5fa517151fb814e19cb74621635366342e47e23995d0aea1e34781c](https://github.com/koneb71/vikado/blob/d339f6aea6adf7b0a85dd731f4c8b55d2585915e/web/.pnpm-store/v11/files/94/874140900f4bc9e2a1182e5a8ece440fb6985623c133ea73f4958fdcc76e5a8b9f9891b5fa517151fb814e19cb74621635366342e47e23995d0aea1e34781c) (code)

### Docs or mention

- [rockbenben/free-llm-intel](https://github.com/rockbenben/free-llm-intel) (★70, pushed 2026-11-30): AI 厂商动态别挨家追：每天巡检 OpenAI、Claude、Gemini、DeepSeek、通义、Kimi 等的官方博客与更新页，生成可订阅的 RSS，英文原文逐段精译为中文，并附 70 家免费额度 / 限时活动总表（实时抓自官方页、带官方链接可复核）
  - [docs/articles/huggingface/2e297cf400e7.md](https://github.com/rockbenben/free-llm-intel/blob/69e42decb57b0c8bfaf07e897b4f955c88d59768/docs/articles/huggingface/2e297cf400e7.md) (docs or mention)
  - [docs/articles/huggingface/2e297cf400e7.en.md](https://github.com/rockbenben/free-llm-intel/blob/69e42decb57b0c8bfaf07e897b4f955c88d59768/docs/articles/huggingface/2e297cf400e7.en.md) (docs or mention)
- [Hugging-Face-KREW/hugging-face-krew.github.io](https://github.com/Hugging-Face-KREW/hugging-face-krew.github.io) (★6, pushed 2026-11-29): Hugging Face KREW Blog
  - [_posts/2026-06-23-cross-origin-storage.md](https://github.com/Hugging-Face-KREW/hugging-face-krew.github.io/blob/7f94f76ae1fd93a13b973a963852f94986b10a23/_posts/2026-06-23-cross-origin-storage.md) (docs or mention)
- [aitobox/ATBInsight](https://github.com/aitobox/ATBInsight) (★0, pushed 2026-11-29): Decoding the future of AI, line by line.
  - [docs/blog/posts/2026-08-07-在 Transformers.js 中体验提议中的跨域存储 API.md](https://github.com/aitobox/ATBInsight/blob/19dfad11a44ec99e5ee41b8c70cfb2dfd5d9b370/docs/blog/posts/2026-08-07-在 Transformers.js 中体验提议中的跨域存储 API.md) (docs or mention)
- [flutter-zl/web-triage](https://github.com/flutter-zl/web-triage) (★0, pushed 2026-11-18): weekly web-triage
  - [weekly-log/2026-08-05.md](https://github.com/flutter-zl/web-triage/blob/f6311fbac4b5a44d08c1d73542db4481abe62292/weekly-log/2026-08-05.md) (docs or mention)
  - [weekly-log/2026-07-08.md](https://github.com/flutter-zl/web-triage/blob/f6311fbac4b5a44d08c1d73542db4481abe62292/weekly-log/2026-07-08.md) (docs or mention)
  - [weekly-log/2026-07-22.md](https://github.com/flutter-zl/web-triage/blob/f6311fbac4b5a44d08c1d73542db4481abe62292/weekly-log/2026-07-22.md) (docs or mention)
- [gtcode-dot-com/l](https://github.com/gtcode-dot-com/l) (★0, pushed 2026-11-30): gtcode-dot-com.github.io
  - [hugo-site/content/news/ai-research/experimenting-with-the-proposed-cross-origin-storage-api-in-transformers-js/index.md](https://github.com/gtcode-dot-com/l/blob/c6eb564249731f8583316f84bd361c29e3e86043/hugo-site/content/news/ai-research/experimenting-with-the-proposed-cross-origin-storage-api-in-transformers-js/index.md) (docs or mention)
- [jasonrdsouza/gazette](https://github.com/jasonrdsouza/gazette) (★0, pushed 2026-11-30): Personal newspaper service
  - [editions/20260831.json](https://github.com/jasonrdsouza/gazette/blob/7203cb48b70dac661c48b8f19c8889f74db938c7/editions/20260831.json) (docs or mention)

## Links to the specification only

### Code

- [aih/uscode-redesign](https://github.com/aih/uscode-redesign) (★2, pushed 2026-11-25): Prototype to re-build and a new and redesigned uscode.house.gov
  - [frontend/src/pages/about.astro](https://github.com/aih/uscode-redesign/blob/1f8666dee621f6375eda79e068f5fc9a66d75851/frontend/src/pages/about.astro) (code)

### Test

- [pmeenan/ai-skills](https://github.com/pmeenan/ai-skills) (★1, pushed 2026-11-14): Collection of skills I use for working with AI tools
  - [chromium-code-review/scripts/tests/test_phase_brief_and_profile.py](https://github.com/pmeenan/ai-skills/blob/9c94e0e42f036bfbfa26d90ebf47cab96d264c4e/chromium-code-review/scripts/tests/test_phase_brief_and_profile.py) (test)

### Docs or mention

- [mlc-ai/web-llm](https://github.com/mlc-ai/web-llm) (★19419, pushed 2026-11-20): High-performance In-browser LLM Inference Engine 
  - [examples/cache-usage/README.md](https://github.com/mlc-ai/web-llm/blob/df83db6cb05bd78daf0cb1afd8c5da550c4a7c6e/examples/cache-usage/README.md) (docs or mention)
  - [examples/README.md](https://github.com/mlc-ai/web-llm/blob/df83db6cb05bd78daf0cb1afd8c5da550c4a7c6e/examples/README.md) (docs or mention)
  - [README.md](https://github.com/mlc-ai/web-llm/blob/df83db6cb05bd78daf0cb1afd8c5da550c4a7c6e/README.md) (docs or mention)
- [abpframework/abp](https://github.com/abpframework/abp) (★14474, pushed 2026-11-30): Open-source web application framework for ASP.NET Core! Offers an opinionated architecture to build enterprise software solutions with best practices on top of the .NET. Provides the fundamental infrastructure, cross-cutting-concern implementations, startup templates, application modules, UI themes, tooling and documentation.
  - [docs/en/Community-Articles/2026-06-01-DevDays-Conf-2026-From-a-Speakers-View/Post.md](https://github.com/abpframework/abp/blob/3ae401575fb706f9fb703f0b20b4203f78dd38cf/docs/en/Community-Articles/2026-06-01-DevDays-Conf-2026-From-a-Speakers-View/Post.md) (docs or mention)
- [w3c/browser-specs](https://github.com/w3c/browser-specs) (★339, pushed 2026-11-30): A machine-readable list of Web specifications
  - [specs.json](https://github.com/w3c/browser-specs/blob/193c0b97c9f4186de66135531eb8cad93886cd76/specs.json) (docs or mention)
- [specinfra/specref](https://github.com/specinfra/specref) (★173, pushed 2026-11-30): An open-source, community-maintained database of Web standards & related references.
  - [refs/browser-specs.json](https://github.com/specinfra/specref/blob/9bf923f3d1cadc201da5fd9988793ed04ddc0c49/refs/browser-specs.json) (docs or mention)
- [miantiao-me/github-stars](https://github.com/miantiao-me/github-stars) (★120, pushed 2026-11-28): A Cloudflare-powered MCP (Model Context Protocol) Server that allows you to search and query your GitHub starred repositories using natural language.
  - [stars/mlc-ai/web-llm.md](https://github.com/miantiao-me/github-stars/blob/6e9559126071e63f14a612271640a7c51d1c65e4/stars/mlc-ai/web-llm.md) (docs or mention)
- [prebid/prebid.github.io](https://github.com/prebid/prebid.github.io) (★86, pushed 2026-11-29): Repo that controls Prebid.org website
  - [download.md](https://github.com/prebid/prebid.github.io/blob/b20c83d5f4a623854b540d6907c97b40ec065e27/download.md) (docs or mention)
- [JinDX/htmlspecs.com](https://github.com/JinDX/htmlspecs.com) (★34, pushed 2026-11-30): HTML 及相关 API，CSS 标准系列，HTTP 标准系列 🌐📡
  - [README.md](https://github.com/JinDX/htmlspecs.com/blob/4bb8bd402b2aea52ae8e276a68927823dee9b736/README.md) (docs or mention)
- [explainers-by-googlers/decisions-api](https://github.com/explainers-by-googlers/decisions-api) (★32, pushed 2026-11-26): An explainer exploring fast, type-safe, on-device ML decisions, classification, scoring, and ranking
  - [README.md](https://github.com/explainers-by-googlers/decisions-api/blob/78816abdc66594a00e4d03ae942a36faa0f24c2a/README.md) (docs or mention)
- [webmachinelearning/meetings](https://github.com/webmachinelearning/meetings) (★32, pushed 2026-11-30): 🗒 Agendas, minutes and other meeting material
  - [telcons/2026-08-27-wg-agenda.md](https://github.com/webmachinelearning/meetings/blob/9daef15eb42e444fe7b60dce919e1fe529455bae/telcons/2026-08-27-wg-agenda.md) (docs or mention)
  - [telcons/2026-12-03-wg-agenda.md](https://github.com/webmachinelearning/meetings/blob/9daef15eb42e444fe7b60dce919e1fe529455bae/telcons/2026-12-03-wg-agenda.md) (docs or mention)
  - [2026-10-26-dublin/README.md](https://github.com/webmachinelearning/meetings/blob/9daef15eb42e444fe7b60dce919e1fe529455bae/2026-10-26-dublin/README.md) (docs or mention)
- [JinDX/jp.htmlspecs.com](https://github.com/JinDX/jp.htmlspecs.com) (★25, pushed 2026-11-30): HTML および関連 API、CSS 仕様シリーズ、HTTP 仕様シリーズ 🌐📡
  - [README.md](https://github.com/JinDX/jp.htmlspecs.com/blob/185039677bb389dc7e6c0840118b59eaac8da2d1/README.md) (docs or mention)
- [WebPerformanceReport/wpr-perf-links](https://github.com/WebPerformanceReport/wpr-perf-links) (★17, pushed 2026-11-28): Curated links about Web Performance, used in the Perf Links section of WebPerformance Report.
  - [2026/perf-links.md](https://github.com/WebPerformanceReport/wpr-perf-links/blob/118f1946b9602ab308993ed073ce7bacb447ceed/2026/perf-links.md) (docs or mention)
  - [2026/perf-links.json](https://github.com/WebPerformanceReport/wpr-perf-links/blob/118f1946b9602ab308993ed073ce7bacb447ceed/2026/perf-links.json) (docs or mention)
- [reclear-io/llmref](https://github.com/reclear-io/llmref) (★14, pushed 2026-11-21): Open, versioned documentation and semantic search for AI coding tools
  - [registry/web-llm/2026.07.02/llms-full.txt](https://github.com/reclear-io/llmref/blob/89c4b44d2b614054693460e2fcbf02d2df6fee4c/registry/web-llm/2026.07.02/llms-full.txt) (docs or mention)
- [WICG/wicg.github.io](https://github.com/WICG/wicg.github.io) (★14, pushed 2026-11-01)
  - [tracking.html](https://github.com/WICG/wicg.github.io/blob/942958c1509c6d879971656e13b14cc51bc8e835/tracking.html) (docs or mention)
  - [tracking.json](https://github.com/WICG/wicg.github.io/blob/942958c1509c6d879971656e13b14cc51bc8e835/tracking.json) (docs or mention)
- [w3c/groups](https://github.com/w3c/groups) (★12, pushed 2026-11-29): Complement to https://www.w3.org/groups/
  - [cg/wicg/repositories.json](https://github.com/w3c/groups/blob/3533e7e068f71bd854e712f2181c68d2469bb719/cg/wicg/repositories.json) (docs or mention)
- [jnjaeschke/webspec-index](https://github.com/jnjaeschke/webspec-index) (★10, pushed 2026-11-27): Indexes whatwg specs and provides access as mcp server
  - [data/w3c_specs.json](https://github.com/jnjaeschke/webspec-index/blob/7f2da6e0ae4b1a19c42afe40d41735226b36e2fc/data/w3c_specs.json) (docs or mention)
- [JinDX/ko.htmlspecs.com](https://github.com/JinDX/ko.htmlspecs.com) (★6, pushed 2026-11-30): HTML 및 관련 API, CSS 표준 시리즈, HTTP 표준 시리즈 🌐📡  
  - [README.md](https://github.com/JinDX/ko.htmlspecs.com/blob/205329c478f068ba8a369d699de602e2db806da3/README.md) (docs or mention)
- [w3c-cg/pm-kr](https://github.com/w3c-cg/pm-kr) (★5, pushed 2026-11-27): The same knowledge (a character, a formula, a concept) is duplicated dozens of times across the web — in fonts, embeddings, accessibility metadata, visual assets — maintained separately, drifting apart. PM-KR standardizes storing knowledge once as executable procedures, consumable by both humans and AI from a single source.
  - [glossary/README.md](https://github.com/w3c-cg/pm-kr/blob/cd290942780b158d1cf03a0b161e921fcfb6c336/glossary/README.md) (docs or mention)
- [bakkot/matrix-logs](https://github.com/bakkot/matrix-logs) (★4, pushed 2026-11-30): logs for tc39's matrix channels
  - [docs/WHATWG/2026-08-26.html](https://github.com/bakkot/matrix-logs/blob/01df4c5eff73138e5a2dd4dcffb9d33bf9f2efd0/docs/WHATWG/2026-08-26.html) (docs or mention)
  - [docs/WHATWG/plaintext/2026-08.txt](https://github.com/bakkot/matrix-logs/blob/01df4c5eff73138e5a2dd4dcffb9d33bf9f2efd0/docs/WHATWG/plaintext/2026-08.txt) (docs or mention)
  - [json/WHATWG/2026-08-26.json](https://github.com/bakkot/matrix-logs/blob/01df4c5eff73138e5a2dd4dcffb9d33bf9f2efd0/json/WHATWG/2026-08-26.json) (docs or mention)
- [edtechdev/notes](https://github.com/edtechdev/notes) (★3, pushed 2026-11-28): Logseq tagged links
  - [journals/2026_06_25.md](https://github.com/edtechdev/notes/blob/5282da50af4cfdb5683d15f2ccd165f609515e55/journals/2026_06_25.md) (docs or mention)
  - [journals/2026_07_03.md](https://github.com/edtechdev/notes/blob/5282da50af4cfdb5683d15f2ccd165f609515e55/journals/2026_07_03.md) (docs or mention)
- [eduardoworrel/state-of-the-art-webai](https://github.com/eduardoworrel/state-of-the-art-webai) (★2, pushed 2026-11-27): A community map and awesome list of the WebAI stack: from choosing a model to running it in the browser. EN/PT.
  - [README.md](https://github.com/eduardoworrel/state-of-the-art-webai/blob/64b58953f237bc6645647ac65cabcb78376ce15e/README.md) (docs or mention)
  - [README.pt.md](https://github.com/eduardoworrel/state-of-the-art-webai/blob/64b58953f237bc6645647ac65cabcb78376ce15e/README.pt.md) (docs or mention)
  - [data/layers.yml](https://github.com/eduardoworrel/state-of-the-art-webai/blob/64b58953f237bc6645647ac65cabcb78376ce15e/data/layers.yml) (docs or mention)
- [francisreubenr-rvu/sih26171-dhristi](https://github.com/francisreubenr-rvu/sih26171-dhristi) (★2, pushed 2026-09-23): SIH26171 DHRISTI. Current project master plus the local Warden branch. Not submission ready.
  - [Raw/domain/webllm-readme.txt](https://github.com/francisreubenr-rvu/sih26171-dhristi/blob/8b2298e4c28f3c730509439a9464f2c0706206c7/Raw/domain/webllm-readme.txt) (docs or mention)
- 🆕 [explainers-by-googlers/vector-store-api](https://github.com/explainers-by-googlers/vector-store-api) (★1, pushed 2026-08-24)
  - [README.md](https://github.com/explainers-by-googlers/vector-store-api/blob/bf18e85af924a166a27c0d8c94e15cea981ad1cd/README.md) (docs or mention)
- [farre/webspec-tracer](https://github.com/farre/webspec-tracer) (★1, pushed 2026-08-12): Firefox extension for creating traces from web specifications
  - [assets/w3c_specs.json](https://github.com/farre/webspec-tracer/blob/f5d333db93dfb08cd36bb9d1f0ea7e0cb0e83dea/assets/w3c_specs.json) (docs or mention)
- [az9713/transformer.js-tutorial](https://github.com/az9713/transformer.js-tutorial) (★0, pushed 2026-06-08): A zero-to-hero deep-dive tutorial for Hugging Face Transformers.js, with an interactive WebGPU explainer
  - [docs/reference/env-settings.md](https://github.com/az9713/transformer.js-tutorial/blob/c5a83b786fc860a4e2e77ac1f717644e5e749e89/docs/reference/env-settings.md) (docs or mention)
- [frederico-kluser/som-webcore](https://github.com/frederico-kluser/som-webcore) (★0, pushed 2026-11-24): Infraestrutura open-source de inferência WebGPU/Wasm32 em passada única para Condicionais Abstratas (JEV) no navegador. RFC/blueprint + memória CoALA.
  - [docs/standards/prior-art.md](https://github.com/frederico-kluser/som-webcore/blob/fd15709a4ca9a6bad25942e958ac82da67e331eb/docs/standards/prior-art.md) (docs or mention)
- [guileen/mioa-core](https://github.com/guileen/mioa-core) (★0, pushed 2026-11-12): Shared Mioa runtime core and headless control service
  - [tests/standards/catalog.json](https://github.com/guileen/mioa-core/blob/dc714a844652684d9e29a4676d91fc1dd745f784/tests/standards/catalog.json) (docs or mention)
- [hazadus/bluesky-reader](https://github.com/hazadus/bluesky-reader) (★0, pushed 2026-11-30): Архив моей ленты Bluesky с посуточной разбивкой для удобного чтения с любого устройства.
  - [feeds/2026-06-17.md](https://github.com/hazadus/bluesky-reader/blob/e3c41cb6845e573f03c67516258edee861722bb4/feeds/2026-06-17.md) (docs or mention)
  - [feeds/2026-09-28.md](https://github.com/hazadus/bluesky-reader/blob/e3c41cb6845e573f03c67516258edee861722bb4/feeds/2026-09-28.md) (docs or mention)
  - [feeds/2026-06-27.md](https://github.com/hazadus/bluesky-reader/blob/e3c41cb6845e573f03c67516258edee861722bb4/feeds/2026-06-27.md) (docs or mention)
- [hazadus/mastodon-reader](https://github.com/hazadus/mastodon-reader) (★0, pushed 2026-11-30): Мои ежедневные ленты Mastodon в формате Markdown для удобного чтения
  - [feeds/2026-06-27.md](https://github.com/hazadus/mastodon-reader/blob/9a9b90e369fbc51db062f43c33e7bf9ad18a9965/feeds/2026-06-27.md) (docs or mention)
  - [feeds/2026-06-26.md](https://github.com/hazadus/mastodon-reader/blob/9a9b90e369fbc51db062f43c33e7bf9ad18a9965/feeds/2026-06-26.md) (docs or mention)
  - [feeds/2026-06-17.md](https://github.com/hazadus/mastodon-reader/blob/9a9b90e369fbc51db062f43c33e7bf9ad18a9965/feeds/2026-06-17.md) (docs or mention)
- [Puppo/guess-who](https://github.com/Puppo/guess-who) (★0, pushed 2026-11-14): 🕵️‍♀️ Tabletop Guess Who? powered by Chrome's Built-in AI Decisions API (with local WebGPU fallback) — single-pass yes/no reasoning over character dossiers, zero cloud calls.
  - [docs/reviews/decisions-api-explainer.md](https://github.com/Puppo/guess-who/blob/c2b5d1ad2f695b969ea8d8fac2a851d5be6e521f/docs/reviews/decisions-api-explainer.md) (docs or mention)
- [srivtx/deepforge](https://github.com/srivtx/deepforge) (★0, pushed 2026-09-27): build ml from scratch  and beyond 
  - [docs/research/wave-46-candidates-e-systems.md](https://github.com/srivtx/deepforge/blob/e2c067cea9ec7f46b92e741732a12d2b4e5ee035/docs/research/wave-46-candidates-e-systems.md) (docs or mention)
- [xiaoqianran/huggingface-docs](https://github.com/xiaoqianran/huggingface-docs) (★0, pushed 2026-11-29): Hugging Face documentation mirror (Hub, Transformers, Diffusers, Datasets…)
  - [docs/pages/transformers.js/api/env.md](https://github.com/xiaoqianran/huggingface-docs/blob/72e3dde3837418921393ef81aff625ba3b9a27df/docs/pages/transformers.js/api/env.md) (docs or mention)
