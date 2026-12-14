# Cross-Origin Storage usage on GitHub

Scanned 2026-12-14. 1638 files matched the search. After dropping vendored libraries, agent skills, 12 copies, and 7 repositories that only carry IDL generated from [webref](https://github.com/w3c/webref), 30 repositories use the new API, 5 only the old one, and 35 only link to the specification. 🆕 marks repositories not seen in the previous run, which also appear in the [RSS feed](usage-report.xml).

## `getFileHandle()`

### Code

- [DefinitelyTyped/DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) (★51527, pushed 2026-12-14): The repository for high quality TypeScript type definitions.
  - [types/wicg-cross-origin-storage/wicg-cross-origin-storage-tests.ts](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/08e6867b99808cb8730702aa549eac3796a0544e/types/wicg-cross-origin-storage/wicg-cross-origin-storage-tests.ts) (code, also old API)
  - [types/wicg-cross-origin-storage/index.d.ts](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/08e6867b99808cb8730702aa549eac3796a0544e/types/wicg-cross-origin-storage/index.d.ts) (code, also old API)
- 🆕 [google-ai-edge/mediapipe](https://github.com/google-ai-edge/mediapipe) (★38158, pushed 2026-12-14): Cross-platform, customizable ML solutions for live and streaming media.
  - [mediapipe/web/graph_runner/cross_origin_storage_types.d.ts](https://github.com/google-ai-edge/mediapipe/blob/603571cb6334a0aa3ca13fdda35f35f2b6941d17/mediapipe/web/graph_runner/cross_origin_storage_types.d.ts) (code)
  - [mediapipe/web/graph_runner/cross_origin_storage.ts](https://github.com/google-ai-edge/mediapipe/blob/603571cb6334a0aa3ca13fdda35f35f2b6941d17/mediapipe/web/graph_runner/cross_origin_storage.ts) (code)
  - [mediapipe/tasks/web/decision/decision_maker/decision_maker_test.ts](https://github.com/google-ai-edge/mediapipe/blob/603571cb6334a0aa3ca13fdda35f35f2b6941d17/mediapipe/tasks/web/decision/decision_maker/decision_maker_test.ts) (code)
- [emscripten-core/emscripten](https://github.com/emscripten-core/emscripten) (★27816, pushed 2026-12-14): Emscripten: An LLVM-to-WebAssembly Compiler
  - [src/preamble.js](https://github.com/emscripten-core/emscripten/blob/8019f5e95806dee5bb1addd0e252db9555a993c2/src/preamble.js) (code)
  - [site/source/docs/compiling/CrossOriginStorage.rst](https://github.com/emscripten-core/emscripten/blob/8019f5e95806dee5bb1addd0e252db9555a993c2/site/source/docs/compiling/CrossOriginStorage.rst) (docs or mention)
- [chromium/chromium](https://github.com/chromium/chromium) (★25570, pushed 2026-12-14): The official GitHub mirror of the Chromium source
  - [content/browser/cross_origin_storage/cross_origin_storage_browsertest.cc](https://github.com/chromium/chromium/blob/16a99df367698c1a7698fbcd56785d41e8785efd/content/browser/cross_origin_storage/cross_origin_storage_browsertest.cc) (code, also old API)
- [huggingface/transformers.js](https://github.com/huggingface/transformers.js) (★16501, pushed 2026-12-14): State-of-the-art Machine Learning for the web. Run 🤗 Transformers directly in your browser, with no need for a server!
  - [packages/transformers/src/utils/cache/CrossOriginStorageCache.js](https://github.com/huggingface/transformers.js/blob/4cd04a94db5957c688fcb6455d71614608e1aceb/packages/transformers/src/utils/cache/CrossOriginStorageCache.js) (code)
  - [packages/transformers/src/utils/cache/cross-origin-storage.d.ts](https://github.com/huggingface/transformers.js/blob/4cd04a94db5957c688fcb6455d71614608e1aceb/packages/transformers/src/utils/cache/cross-origin-storage.d.ts) (code)
  - [packages/transformers/tests/utils/session_env_resources.test.js](https://github.com/huggingface/transformers.js/blob/4cd04a94db5957c688fcb6455d71614608e1aceb/packages/transformers/tests/utils/session_env_resources.test.js) (test)
- [apache/tvm](https://github.com/apache/tvm) (★13959, pushed 2026-12-13): Open Machine Learning Compiler Framework
  - [web/src/artifact_cache.ts](https://github.com/apache/tvm/blob/3102b6a2c33725669c0b13e76ea5cc926a10d287/web/src/artifact_cache.ts) (code)
- [ngxson/wllama](https://github.com/ngxson/wllama) (★1449, pushed 2026-12-14): WebAssembly binding for llama.cpp - Enabling on-browser LLM inference
  - [src/storage/cos.ts](https://github.com/ngxson/wllama/blob/2a188bcb40e115973c119605589a3f97c6048220/src/storage/cos.ts) (code)
  - [src/testing/cos.test.ts](https://github.com/ngxson/wllama/blob/2a188bcb40e115973c119605589a3f97c6048220/src/testing/cos.test.ts) (test)
- [software-mansion/popcorn](https://github.com/software-mansion/popcorn) (★802, pushed 2026-12-14): Running Elixir in the browser
  - [popcorn/js/src/assets.ts](https://github.com/software-mansion/popcorn/blob/6a54c9708ce1440bd2b24191abdaf8418302d6cf/popcorn/js/src/assets.ts) (code)
  - [popcorn/js/e2e/runtime.spec.ts](https://github.com/software-mansion/popcorn/blob/6a54c9708ce1440bd2b24191abdaf8418302d6cf/popcorn/js/e2e/runtime.spec.ts) (test)
- 🆕 [shuttle-browser/shuttle](https://github.com/shuttle-browser/shuttle) (★87, pushed 2026-12-14): A Chromium fork built for AI agents: built-in MCP server, per-agent logged-in identities, sessions as tab groups
  - [content/browser/cross_origin_storage/cross_origin_storage_manager_impl.h](https://github.com/shuttle-browser/shuttle/blob/5a6172217c9b2f3c05c49cb3c202322dfab8845b/content/browser/cross_origin_storage/cross_origin_storage_manager_impl.h) (code)
- [danielroe/cross-origin-storage](https://github.com/danielroe/cross-origin-storage) (★35, pushed 2026-12-13): Load shared dependencies from Cross-Origin Storage (COS).
  - [packages/vite-plugin-cross-origin-storage/src/loader.ts](https://github.com/danielroe/cross-origin-storage/blob/3ae4b1d2c0a6fb9ccd3ecf70143c31b4300b75b3/packages/vite-plugin-cross-origin-storage/src/loader.ts) (code)
  - [packages/vite-plugin-cross-origin-storage/test/browser.test.ts](https://github.com/danielroe/cross-origin-storage/blob/3ae4b1d2c0a6fb9ccd3ecf70143c31b4300b75b3/packages/vite-plugin-cross-origin-storage/test/browser.test.ts) (test)
- [narcotic-sh/parakeet.wgsl](https://github.com/narcotic-sh/parakeet.wgsl) (★20, pushed 2026-11-04): Port of NVIDIA's Parakeet TDT 0.6B V2 model in raw WebGPU + SIMD WASM
  - [src/model-cache.ts](https://github.com/narcotic-sh/parakeet.wgsl/blob/3e1844ff18a3216bc29ad7077b759de9705559e6/src/model-cache.ts) (code)
  - [test/model-cache.test.ts](https://github.com/narcotic-sh/parakeet.wgsl/blob/3e1844ff18a3216bc29ad7077b759de9705559e6/test/model-cache.test.ts) (test)
  - [test/model-cache-invariants.test.ts](https://github.com/narcotic-sh/parakeet.wgsl/blob/3e1844ff18a3216bc29ad7077b759de9705559e6/test/model-cache-invariants.test.ts) (test)
- [zig-whatwg/crane](https://github.com/zig-whatwg/crane) (★18, pushed 2026-12-14)
  - [src/webidl/dictionaries/root.zig](https://github.com/zig-whatwg/crane/blob/89f9d62b43ce5f72c6b442d530cf414302f055bf/src/webidl/dictionaries/root.zig) (code)
- [FireTable/project-xiaochun](https://github.com/FireTable/project-xiaochun) (★11, pushed 2026-11-22): 100% browser-native anime VTuber — local LLM (WebLLM Qwen3) + EMAGE full-body motion + Edge-TTS. Real-time chat with VRM characters, no backend.
  - [packages/web-runtime/src/artifact_cache.ts](https://github.com/FireTable/project-xiaochun/blob/0cabca463744f3833c59c70fe6febdbf9906fba3/packages/web-runtime/src/artifact_cache.ts) (code)
- [adelpro/quranlm](https://github.com/adelpro/quranlm) (★1, pushed 2026-11-18): QuranLM is a browser-side AI companion for the Quran, built on top of LiteRT-LM — Google's in-browser LLM runtime powered by WebGPU. A Gemma model runs entirely on your device: every prompt, every response, every Quran search happens locally. Nothing leaves your machine, nothing is logged.
  - [src/services/cross-origin-storage.ts](https://github.com/adelpro/quranlm/blob/961821772b047ef9511323463016ce1ad41c606e/src/services/cross-origin-storage.ts) (code, also old API)
  - [src/vite-env.d.ts](https://github.com/adelpro/quranlm/blob/961821772b047ef9511323463016ce1ad41c606e/src/vite-env.d.ts) (code, also old API)
- [frederico-kluser/som-webcore](https://github.com/frederico-kluser/som-webcore) (★0, pushed 2026-12-12): Infraestrutura open-source de inferência WebGPU/Wasm32 em passada única para Condicionais Abstratas (JEV) no navegador. RFC/blueprint + memória CoALA.
  - [docs/reports/armazenamento-compartilhado.md](https://github.com/frederico-kluser/som-webcore/blob/1618cd04adb55f903470c2bcbc283f2f03a87e8f/docs/reports/armazenamento-compartilhado.md) (docs or mention)
  - [docs/adr/0012-modelo-compartilhado-entre-sites.md](https://github.com/frederico-kluser/som-webcore/blob/1618cd04adb55f903470c2bcbc283f2f03a87e8f/docs/adr/0012-modelo-compartilhado-entre-sites.md) (docs or mention)
  - [packages/core/src/store.js](https://github.com/frederico-kluser/som-webcore/blob/1618cd04adb55f903470c2bcbc283f2f03a87e8f/packages/core/src/store.js) (code)
- [ykoh42/web-llm-adapters](https://github.com/ykoh42/web-llm-adapters) (★0, pushed 2026-11-13): WebLLM adapters for AI agent frameworks.
  - [examples/strands-web-llm/browser/src/engine/load.ts](https://github.com/ykoh42/web-llm-adapters/blob/a98dc93ab8c158a3dc632461c890e958ce313e91/examples/strands-web-llm/browser/src/engine/load.ts) (code)

### Test

- 🆕 [PaulKinlan/web-ai-showcase](https://github.com/PaulKinlan/web-ai-showcase) (★8, pushed 2026-12-12): Every AI model you can run locally in a browser — interactive explainers, live controls, see-inside viz, and real use cases.
  - [architecture/index.html](https://github.com/PaulKinlan/web-ai-showcase/blob/ebed7492808cc99966ccc1bd304a1b1119f027e3/architecture/index.html) (docs or mention)
  - [test/cross-origin-storage.test.mjs](https://github.com/PaulKinlan/web-ai-showcase/blob/ebed7492808cc99966ccc1bd304a1b1119f027e3/test/cross-origin-storage.test.mjs) (test, also old API)

### Docs or mention

- [naver/fe-news](https://github.com/naver/fe-news) (★6290, pushed 2026-12-02): FE 기술 소식 큐레이션 뉴스레터
  - [issues/2026-12.md](https://github.com/naver/fe-news/blob/b7481c1ce1f0ad3eac498f5e1586f83a3866cabc/issues/2026-12.md) (docs or mention)
- [huggingface/blog](https://github.com/huggingface/blog) (★3599, pushed 2026-12-14): Public repo for HF blog posts
  - [cross-origin-storage.md](https://github.com/huggingface/blog/blob/3882e82b1041fba092fd9f0e7e461e05cd114f0c/cross-origin-storage.md) (docs or mention)
- [cybozu/frontend-monthly](https://github.com/cybozu/frontend-monthly) (★15, pushed 2026-12-11)
  - [src/content/posts/2026/11.md](https://github.com/cybozu/frontend-monthly/blob/d486fc29f2be7b6661ff323a750c7a236c97aecf/src/content/posts/2026/11.md) (docs or mention)
- [kripken/emscripten-site](https://github.com/kripken/emscripten-site) (★14, pushed 2026-12-11): Emscripten website
  - [_sources/docs/compiling/CrossOriginStorage.rst.txt](https://github.com/kripken/emscripten-site/blob/fb96d5cb54ce562a8d8b9a5057a40f44ac948adf/_sources/docs/compiling/CrossOriginStorage.rst.txt) (docs or mention)
  - [docs/compiling/CrossOriginStorage.html](https://github.com/kripken/emscripten-site/blob/fb96d5cb54ce562a8d8b9a5057a40f44ac948adf/docs/compiling/CrossOriginStorage.html) (docs or mention)
- [speced/bikeshed-data](https://github.com/speced/bikeshed-data) (★11, pushed 2026-12-14): Bikeshed datafiles and scripts to update them.
  - [data/anchors/anchors-ha.data](https://github.com/speced/bikeshed-data/blob/aad08ea5981c4e1ae5761334f6875475c49de214/data/anchors/anchors-ha.data) (docs or mention)
  - [data/anchors/anchors-ge.data](https://github.com/speced/bikeshed-data/blob/aad08ea5981c4e1ae5761334f6875475c49de214/data/anchors/anchors-ge.data) (docs or mention)
  - [data/anchors/anchors-cr.data](https://github.com/speced/bikeshed-data/blob/aad08ea5981c4e1ae5761334f6875475c49de214/data/anchors/anchors-cr.data) (docs or mention)
- [ahmadalfy/blog](https://github.com/ahmadalfy/blog) (★4, pushed 2026-12-02): Source code for alfy.me
  - [_posts/2026-08-31-cross-origin-storage.md](https://github.com/ahmadalfy/blog/blob/bd30ad54a0ac7095c23f4b021753aea9d1599237/_posts/2026-08-31-cross-origin-storage.md) (docs or mention)
- [urnetwork/sidecar](https://github.com/urnetwork/sidecar) (★2, pushed 2026-12-14): Infrastructure for agents
  - [research_notes/Local models in web browsers/storage_delivery_lifecycle.md](https://github.com/urnetwork/sidecar/blob/c51aac7ad76f2cad26464dd08866e9e1f243f126/research_notes/Local models in web browsers/storage_delivery_lifecycle.md) (docs or mention, also old API)
- [aitobox/ATBInsight](https://github.com/aitobox/ATBInsight) (★0, pushed 2026-12-14): Decoding the future of AI, line by line.
  - [docs/blog/posts/2026-08-07-在 Transformers.js 中体验提议中的跨域存储 API.md](https://github.com/aitobox/ATBInsight/blob/5e01c8aa688579e2e4923bf05d03a8960f550432/docs/blog/posts/2026-08-07-在 Transformers.js 中体验提议中的跨域存储 API.md) (docs or mention)
- [foolip/spec-stats](https://github.com/foolip/spec-stats) (★0, pushed 2026-12-14)
  - [data/github/whatwg/html/issues/12770/index.json](https://github.com/foolip/spec-stats/blob/f50a564cc8efec4f0137282d0f1a9b8e67d700e7/data/github/whatwg/html/issues/12770/index.json) (docs or mention)
  - [data/github/whatwg/html/issues/12771/index.json](https://github.com/foolip/spec-stats/blob/f50a564cc8efec4f0137282d0f1a9b8e67d700e7/data/github/whatwg/html/issues/12771/index.json) (docs or mention)
  - [data/github/whatwg/fetch/issues/1954/index.json](https://github.com/foolip/spec-stats/blob/f50a564cc8efec4f0137282d0f1a9b8e67d700e7/data/github/whatwg/fetch/issues/1954/index.json) (docs or mention)
- [klaaay/weekly-gen](https://github.com/klaaay/weekly-gen) (★0, pushed 2026-12-14)
  - [outputs/2026-11-19_frontendfoc_Frontend_Focus_Issue_767_summary.md](https://github.com/klaaay/weekly-gen/blob/f899ceff29f65754bceb9a89e7c11340f43aec1a/outputs/2026-11-19_frontendfoc_Frontend_Focus_Issue_767_summary.md) (docs or mention)
  - [outputs/2026-11-18_javascriptweekly_JavaScript_Weekly_Issue_811_summary.md](https://github.com/klaaay/weekly-gen/blob/f899ceff29f65754bceb9a89e7c11340f43aec1a/outputs/2026-11-18_javascriptweekly_JavaScript_Weekly_Issue_811_summary.md) (docs or mention)
- [sakupi01/csswg-llm-wiki-raw](https://github.com/sakupi01/csswg-llm-wiki-raw) (★0, pushed 2026-12-10): Raw-data mirror layer for csswg-llm-wiki (CSSWG primary sources)
  - [github/csswg-drafts/issues/14xxx/14056.md](https://github.com/sakupi01/csswg-llm-wiki-raw/blob/409a81eb1d5833915ad2088d56967f88b246f840/github/csswg-drafts/issues/14xxx/14056.md) (docs or mention)
- 🆕 [summerscar/my-skills](https://github.com/summerscar/my-skills) (★0, pushed 2026-12-12)
  - [workspace/output/rss-weekly-2026-12-13.md](https://github.com/summerscar/my-skills/blob/9d3a7f3e0f70846b2a7c0f5839b986ba12b4855f/workspace/output/rss-weekly-2026-12-13.md) (docs or mention)
- [wuhy80/llm-news-tracker](https://github.com/wuhy80/llm-news-tracker) (★0, pushed 2026-12-14): 大模型行业落地、Agent 技术、模型发布与评测的日/周/月静态情报站
  - [data/articles/2026/06/23/2fa0e37477dd.json](https://github.com/wuhy80/llm-news-tracker/blob/8a336c3e38fc0328626557a3b3074ed488c45b2b/data/articles/2026/06/23/2fa0e37477dd.json) (docs or mention)

## Old API (`requestFileHandle()`)

### Code

- [koneb71/vikado](https://github.com/koneb71/vikado) (★2, pushed 2026-12-14): Free, open-source, local-first web video editor with server-side MP4 export
  - [web/.pnpm-store/v11/files/1c/f6500752f827735d8f7ebb1372df9d1ecf84c9ab8527e9ce94235d1d8668973261c07392d3dbfd7482c771150657706dbd5c6ec98b39e09cca18896a8f6b6d](https://github.com/koneb71/vikado/blob/d339f6aea6adf7b0a85dd731f4c8b55d2585915e/web/.pnpm-store/v11/files/1c/f6500752f827735d8f7ebb1372df9d1ecf84c9ab8527e9ce94235d1d8668973261c07392d3dbfd7482c771150657706dbd5c6ec98b39e09cca18896a8f6b6d) (code)
  - [web/.pnpm-store/v11/files/94/874140900f4bc9e2a1182e5a8ece440fb6985623c133ea73f4958fdcc76e5a8b9f9891b5fa517151fb814e19cb74621635366342e47e23995d0aea1e34781c](https://github.com/koneb71/vikado/blob/d339f6aea6adf7b0a85dd731f4c8b55d2585915e/web/.pnpm-store/v11/files/94/874140900f4bc9e2a1182e5a8ece440fb6985623c133ea73f4958fdcc76e5a8b9f9891b5fa517151fb814e19cb74621635366342e47e23995d0aea1e34781c) (code)

### Docs or mention

- [rockbenben/free-llm-intel](https://github.com/rockbenben/free-llm-intel) (★77, pushed 2026-12-14): AI 厂商动态别挨家追：每天巡检 OpenAI、Claude、Gemini、DeepSeek、通义、Kimi 等的官方博客与更新页，生成可订阅的 RSS，英文原文逐段精译为中文，并附 70 家免费额度 / 限时活动总表（实时抓自官方页、带官方链接可复核）
  - [docs/articles/huggingface/2e297cf400e7.md](https://github.com/rockbenben/free-llm-intel/blob/bced6570a2408e5d3cf19b56142bf8ff89b69f64/docs/articles/huggingface/2e297cf400e7.md) (docs or mention)
  - [docs/articles/huggingface/2e297cf400e7.en.md](https://github.com/rockbenben/free-llm-intel/blob/bced6570a2408e5d3cf19b56142bf8ff89b69f64/docs/articles/huggingface/2e297cf400e7.en.md) (docs or mention)
- [Hugging-Face-KREW/hugging-face-krew.github.io](https://github.com/Hugging-Face-KREW/hugging-face-krew.github.io) (★6, pushed 2026-12-12): Hugging Face KREW Blog
  - [_posts/2026-06-23-cross-origin-storage.md](https://github.com/Hugging-Face-KREW/hugging-face-krew.github.io/blob/7f94f76ae1fd93a13b973a963852f94986b10a23/_posts/2026-06-23-cross-origin-storage.md) (docs or mention)
- [flutter-zl/web-triage](https://github.com/flutter-zl/web-triage) (★0, pushed 2026-12-01): weekly web-triage
  - [weekly-log/2026-08-05.md](https://github.com/flutter-zl/web-triage/blob/61e67175b4e51ae94bda5e9c853316ced1922234/weekly-log/2026-08-05.md) (docs or mention)
  - [weekly-log/2026-07-08.md](https://github.com/flutter-zl/web-triage/blob/61e67175b4e51ae94bda5e9c853316ced1922234/weekly-log/2026-07-08.md) (docs or mention)
  - [weekly-log/2026-07-22.md](https://github.com/flutter-zl/web-triage/blob/61e67175b4e51ae94bda5e9c853316ced1922234/weekly-log/2026-07-22.md) (docs or mention)
- [jasonrdsouza/gazette](https://github.com/jasonrdsouza/gazette) (★0, pushed 2026-12-14): Personal newspaper service
  - [editions/20260831.json](https://github.com/jasonrdsouza/gazette/blob/6aed9f9217639bc42b5278f683313378af524f9d/editions/20260831.json) (docs or mention)

## Links to the specification only

### Code

- 🆕 [brilliantsole/BrilliantWear-JavaScript-SDK](https://github.com/brilliantsole/BrilliantWear-JavaScript-SDK) (★15, pushed 2026-12-14): Web SDK for Brilliant Wear
  - [examples/app-hub/src/utils/cross-origin-storage-utils.js](https://github.com/brilliantsole/BrilliantWear-JavaScript-SDK/blob/e970b3921a12891224b041b31e50368d9dba3736/examples/app-hub/src/utils/cross-origin-storage-utils.js) (code)
- 🆕 [HTTPArchive/dataform](https://github.com/HTTPArchive/dataform) (★7, pushed 2026-12-14): The data pipeline for HTTP Archive orchestrated by Dataform
  - [definitions/output/performance/public_hash_list.js](https://github.com/HTTPArchive/dataform/blob/5c83762fdd06d28db53550fbe626d93c514cd6e7/definitions/output/performance/public_hash_list.js) (code)
- [aih/uscode-redesign](https://github.com/aih/uscode-redesign) (★3, pushed 2026-12-13): Prototype to re-build and a new and redesigned uscode.house.gov
  - [frontend/src/pages/about.astro](https://github.com/aih/uscode-redesign/blob/d8ef25751df0411fa258630c42085a2506802859/frontend/src/pages/about.astro) (code)

### Test

- [pmeenan/ai-skills](https://github.com/pmeenan/ai-skills) (★1, pushed 2026-12-07): Collection of skills I use for working with AI tools
  - [chromium-code-review/scripts/tests/test_phase_brief_and_profile.py](https://github.com/pmeenan/ai-skills/blob/ee1c70e50b831de0242b8019c7d622c359fed10e/chromium-code-review/scripts/tests/test_phase_brief_and_profile.py) (test)

### Docs or mention

- [mlc-ai/web-llm](https://github.com/mlc-ai/web-llm) (★19463, pushed 2026-12-12): High-performance In-browser LLM Inference Engine 
  - [examples/cache-usage/README.md](https://github.com/mlc-ai/web-llm/blob/1cb0d599d09b13b9af53cb2c5b30b26f83405773/examples/cache-usage/README.md) (docs or mention)
  - [examples/README.md](https://github.com/mlc-ai/web-llm/blob/1cb0d599d09b13b9af53cb2c5b30b26f83405773/examples/README.md) (docs or mention)
  - [README.md](https://github.com/mlc-ai/web-llm/blob/1cb0d599d09b13b9af53cb2c5b30b26f83405773/README.md) (docs or mention)
- [abpframework/abp](https://github.com/abpframework/abp) (★14477, pushed 2026-12-14): Open-source web application framework for ASP.NET Core! Offers an opinionated architecture to build enterprise software solutions with best practices on top of the .NET. Provides the fundamental infrastructure, cross-cutting-concern implementations, startup templates, application modules, UI themes, tooling and documentation.
  - [docs/en/Community-Articles/2026-06-01-DevDays-Conf-2026-From-a-Speakers-View/Post.md](https://github.com/abpframework/abp/blob/1fd9d50aaa3acc21d25845f8c998f2bc9a9659fe/docs/en/Community-Articles/2026-06-01-DevDays-Conf-2026-From-a-Speakers-View/Post.md) (docs or mention)
- 🆕 [sqlite/sqlite-wasm](https://github.com/sqlite/sqlite-wasm) (★1086, pushed 2026-12-14): SQLite Wasm conveniently wrapped as an ES Module.
  - [demos/cos-demo/index.html](https://github.com/sqlite/sqlite-wasm/blob/9b0bc77e6f9f8bc432a44967cfad72c1a9ffe064/demos/cos-demo/index.html) (docs or mention)
- [w3c/browser-specs](https://github.com/w3c/browser-specs) (★340, pushed 2026-12-14): A machine-readable list of Web specifications
  - [specs.json](https://github.com/w3c/browser-specs/blob/430cea44336da0dece76bae5c39e08f187fb607e/specs.json) (docs or mention)
- [specinfra/specref](https://github.com/specinfra/specref) (★174, pushed 2026-12-14): An open-source, community-maintained database of Web standards & related references.
  - [refs/browser-specs.json](https://github.com/specinfra/specref/blob/381c60ba890b961ea25f7daf1a04bd22930e9859/refs/browser-specs.json) (docs or mention)
- [miantiao-me/github-stars](https://github.com/miantiao-me/github-stars) (★120, pushed 2026-12-12): A Cloudflare-powered MCP (Model Context Protocol) Server that allows you to search and query your GitHub starred repositories using natural language.
  - [stars/mlc-ai/web-llm.md](https://github.com/miantiao-me/github-stars/blob/2279f8aeba06467188010e45d4b7d449d66c99b5/stars/mlc-ai/web-llm.md) (docs or mention)
- [prebid/prebid.github.io](https://github.com/prebid/prebid.github.io) (★85, pushed 2026-12-14): Repo that controls Prebid.org website
  - [download.md](https://github.com/prebid/prebid.github.io/blob/108a9b19548b0f69817c265ba0f951bb9acb5cc5/download.md) (docs or mention)
- [explainers-by-googlers/decisions-api](https://github.com/explainers-by-googlers/decisions-api) (★39, pushed 2026-12-11): An explainer exploring fast, type-safe, on-device ML decisions, classification, scoring, and ranking
  - [README.md](https://github.com/explainers-by-googlers/decisions-api/blob/7c763711717c3b17998d9358753399c062af5a37/README.md) (docs or mention)
- [JinDX/htmlspecs.com](https://github.com/JinDX/htmlspecs.com) (★34, pushed 2026-12-14): HTML 及相关 API，CSS 标准系列，HTTP 标准系列 🌐📡
  - [README.md](https://github.com/JinDX/htmlspecs.com/blob/c9a959a3d75b5ebcf9ac066058f0fcdd8ddbdb9a/README.md) (docs or mention)
- [webmachinelearning/meetings](https://github.com/webmachinelearning/meetings) (★32, pushed 2026-12-07): 🗒 Agendas, minutes and other meeting material
  - [telcons/2026-08-27-wg-agenda.md](https://github.com/webmachinelearning/meetings/blob/3b1a54f609524fea1b4e91da0cdd04f05f8b04ca/telcons/2026-08-27-wg-agenda.md) (docs or mention)
  - [telcons/2026-12-03-wg-agenda.md](https://github.com/webmachinelearning/meetings/blob/3b1a54f609524fea1b4e91da0cdd04f05f8b04ca/telcons/2026-12-03-wg-agenda.md) (docs or mention)
  - [2026-10-26-dublin/README.md](https://github.com/webmachinelearning/meetings/blob/3b1a54f609524fea1b4e91da0cdd04f05f8b04ca/2026-10-26-dublin/README.md) (docs or mention)
- [JinDX/jp.htmlspecs.com](https://github.com/JinDX/jp.htmlspecs.com) (★25, pushed 2026-12-14): HTML および関連 API、CSS 仕様シリーズ、HTTP 仕様シリーズ 🌐📡
  - [README.md](https://github.com/JinDX/jp.htmlspecs.com/blob/e4970cef3463f9ec25ca6be6fa12cd990efddf68/README.md) (docs or mention)
- [WebPerformanceReport/wpr-perf-links](https://github.com/WebPerformanceReport/wpr-perf-links) (★17, pushed 2026-12-11): Curated links about Web Performance, used in the Perf Links section of WebPerformance Report.
  - [2026/perf-links.md](https://github.com/WebPerformanceReport/wpr-perf-links/blob/8415252dc053ecc4870d54805f57d45892f4a998/2026/perf-links.md) (docs or mention)
  - [2026/perf-links.json](https://github.com/WebPerformanceReport/wpr-perf-links/blob/8415252dc053ecc4870d54805f57d45892f4a998/2026/perf-links.json) (docs or mention)
- [reclear-io/llmref](https://github.com/reclear-io/llmref) (★15, pushed 2026-12-14): Open, versioned documentation and semantic search for AI coding tools
  - [registry/web-llm/2026.07.02/llms-full.txt](https://github.com/reclear-io/llmref/blob/4c23527f1075b1d355ab311556cec72a3748875d/registry/web-llm/2026.07.02/llms-full.txt) (docs or mention)
- [WICG/wicg.github.io](https://github.com/WICG/wicg.github.io) (★14, pushed 2026-11-01)
  - [tracking.html](https://github.com/WICG/wicg.github.io/blob/942958c1509c6d879971656e13b14cc51bc8e835/tracking.html) (docs or mention)
  - [tracking.json](https://github.com/WICG/wicg.github.io/blob/942958c1509c6d879971656e13b14cc51bc8e835/tracking.json) (docs or mention)
- [w3c/groups](https://github.com/w3c/groups) (★12, pushed 2026-12-14): Complement to https://www.w3.org/groups/
  - [cg/wicg/repositories.json](https://github.com/w3c/groups/blob/f9bcd139cfa0182c8b5d255cd28481aa3f74f0c7/cg/wicg/repositories.json) (docs or mention)
- [jnjaeschke/webspec-index](https://github.com/jnjaeschke/webspec-index) (★10, pushed 2026-11-27): Indexes whatwg specs and provides access as mcp server
  - [data/w3c_specs.json](https://github.com/jnjaeschke/webspec-index/blob/7f2da6e0ae4b1a19c42afe40d41735226b36e2fc/data/w3c_specs.json) (docs or mention)
- [JinDX/ko.htmlspecs.com](https://github.com/JinDX/ko.htmlspecs.com) (★6, pushed 2026-12-14): HTML 및 관련 API, CSS 표준 시리즈, HTTP 표준 시리즈 🌐📡  
  - [README.md](https://github.com/JinDX/ko.htmlspecs.com/blob/a7c2135fd952ee73e9432b3cd628f3383c538d2c/README.md) (docs or mention)
- [w3c-cg/pm-kr](https://github.com/w3c-cg/pm-kr) (★6, pushed 2026-12-04): The same knowledge (a character, a formula, a concept) is duplicated dozens of times across the web — in fonts, embeddings, accessibility metadata, visual assets — maintained separately, drifting apart. PM-KR standardizes storing knowledge once as executable procedures, consumable by both humans and AI from a single source.
  - [glossary/README.md](https://github.com/w3c-cg/pm-kr/blob/d212be392b2b5824f26a9e546ce1fd4a7e57eaa8/glossary/README.md) (docs or mention)
- [bakkot/matrix-logs](https://github.com/bakkot/matrix-logs) (★4, pushed 2026-12-14): logs for tc39's matrix channels
  - [docs/WHATWG/2026-08-26.html](https://github.com/bakkot/matrix-logs/blob/c7b93d30600e0263dab93d3ecdf50f69610138f8/docs/WHATWG/2026-08-26.html) (docs or mention)
  - [docs/WHATWG/plaintext/2026-08.txt](https://github.com/bakkot/matrix-logs/blob/c7b93d30600e0263dab93d3ecdf50f69610138f8/docs/WHATWG/plaintext/2026-08.txt) (docs or mention)
  - [json/WHATWG/2026-08-26.json](https://github.com/bakkot/matrix-logs/blob/c7b93d30600e0263dab93d3ecdf50f69610138f8/json/WHATWG/2026-08-26.json) (docs or mention)
- [edtechdev/notes](https://github.com/edtechdev/notes) (★3, pushed 2026-12-11): Logseq tagged links
  - [journals/2026_06_25.md](https://github.com/edtechdev/notes/blob/2bf7628f053886f3e4330b6350e55eb7840ee39b/journals/2026_06_25.md) (docs or mention)
  - [journals/2026_07_03.md](https://github.com/edtechdev/notes/blob/2bf7628f053886f3e4330b6350e55eb7840ee39b/journals/2026_07_03.md) (docs or mention)
- [eduardoworrel/state-of-the-art-webai](https://github.com/eduardoworrel/state-of-the-art-webai) (★2, pushed 2026-11-27): A community map and awesome list of the WebAI stack: from choosing a model to running it in the browser. EN/PT.
  - [README.md](https://github.com/eduardoworrel/state-of-the-art-webai/blob/64b58953f237bc6645647ac65cabcb78376ce15e/README.md) (docs or mention)
  - [README.pt.md](https://github.com/eduardoworrel/state-of-the-art-webai/blob/64b58953f237bc6645647ac65cabcb78376ce15e/README.pt.md) (docs or mention)
  - [data/layers.yml](https://github.com/eduardoworrel/state-of-the-art-webai/blob/64b58953f237bc6645647ac65cabcb78376ce15e/data/layers.yml) (docs or mention)
- [francisreubenr-rvu/sih26171-dhristi](https://github.com/francisreubenr-rvu/sih26171-dhristi) (★2, pushed 2026-09-23): SIH26171 DHRISTI. Current project master plus the local Warden branch. Not submission ready.
  - [Raw/domain/webllm-readme.txt](https://github.com/francisreubenr-rvu/sih26171-dhristi/blob/8b2298e4c28f3c730509439a9464f2c0706206c7/Raw/domain/webllm-readme.txt) (docs or mention)
- [explainers-by-googlers/vector-store-api](https://github.com/explainers-by-googlers/vector-store-api) (★1, pushed 2026-08-24)
  - [README.md](https://github.com/explainers-by-googlers/vector-store-api/blob/bf18e85af924a166a27c0d8c94e15cea981ad1cd/README.md) (docs or mention)
- [farre/webspec-tracer](https://github.com/farre/webspec-tracer) (★1, pushed 2026-08-12): Firefox extension for creating traces from web specifications
  - [assets/w3c_specs.json](https://github.com/farre/webspec-tracer/blob/f5d333db93dfb08cd36bb9d1f0ea7e0cb0e83dea/assets/w3c_specs.json) (docs or mention)
- [az9713/transformer.js-tutorial](https://github.com/az9713/transformer.js-tutorial) (★0, pushed 2026-06-08): A zero-to-hero deep-dive tutorial for Hugging Face Transformers.js, with an interactive WebGPU explainer
  - [docs/reference/env-settings.md](https://github.com/az9713/transformer.js-tutorial/blob/c5a83b786fc860a4e2e77ac1f717644e5e749e89/docs/reference/env-settings.md) (docs or mention)
- [guileen/mioa-core](https://github.com/guileen/mioa-core) (★0, pushed 2026-11-12): Shared Mioa runtime core and headless control service
  - [tests/standards/catalog.json](https://github.com/guileen/mioa-core/blob/dc714a844652684d9e29a4676d91fc1dd745f784/tests/standards/catalog.json) (docs or mention)
- [hazadus/bluesky-reader](https://github.com/hazadus/bluesky-reader) (★0, pushed 2026-12-14): Архив моей ленты Bluesky с посуточной разбивкой для удобного чтения с любого устройства.
  - [feeds/2026-06-17.md](https://github.com/hazadus/bluesky-reader/blob/0f529851e78f500af06e8d781e9128f34834dbb8/feeds/2026-06-17.md) (docs or mention)
  - [feeds/2026-09-28.md](https://github.com/hazadus/bluesky-reader/blob/0f529851e78f500af06e8d781e9128f34834dbb8/feeds/2026-09-28.md) (docs or mention)
  - [feeds/2026-06-27.md](https://github.com/hazadus/bluesky-reader/blob/0f529851e78f500af06e8d781e9128f34834dbb8/feeds/2026-06-27.md) (docs or mention)
- [hazadus/mastodon-reader](https://github.com/hazadus/mastodon-reader) (★0, pushed 2026-12-14): Мои ежедневные ленты Mastodon в формате Markdown для удобного чтения
  - [feeds/2026-06-27.md](https://github.com/hazadus/mastodon-reader/blob/d0457a2e06a03a5d09b34aa334ff3cb10cff0974/feeds/2026-06-27.md) (docs or mention)
  - [feeds/2026-06-26.md](https://github.com/hazadus/mastodon-reader/blob/d0457a2e06a03a5d09b34aa334ff3cb10cff0974/feeds/2026-06-26.md) (docs or mention)
  - [feeds/2026-06-17.md](https://github.com/hazadus/mastodon-reader/blob/d0457a2e06a03a5d09b34aa334ff3cb10cff0974/feeds/2026-06-17.md) (docs or mention)
- [Puppo/guess-who](https://github.com/Puppo/guess-who) (★0, pushed 2026-11-14): 🕵️‍♀️ Tabletop Guess Who? powered by Chrome's Built-in AI Decisions API (with local WebGPU fallback) — single-pass yes/no reasoning over character dossiers, zero cloud calls.
  - [docs/reviews/decisions-api-explainer.md](https://github.com/Puppo/guess-who/blob/c2b5d1ad2f695b969ea8d8fac2a851d5be6e521f/docs/reviews/decisions-api-explainer.md) (docs or mention)
- [srivtx/deepforge](https://github.com/srivtx/deepforge) (★0, pushed 2026-09-27): build ml from scratch  and beyond 
  - [docs/research/wave-46-candidates-e-systems.md](https://github.com/srivtx/deepforge/blob/e2c067cea9ec7f46b92e741732a12d2b4e5ee035/docs/research/wave-46-candidates-e-systems.md) (docs or mention)
- [xiaoqianran/huggingface-docs](https://github.com/xiaoqianran/huggingface-docs) (★0, pushed 2026-12-13): Hugging Face documentation mirror (Hub, Transformers, Diffusers, Datasets…)
  - [docs/pages/transformers.js/api/env.md](https://github.com/xiaoqianran/huggingface-docs/blob/1655d11ca52c3531a42a7c9ba8e44e9b0d31a87f/docs/pages/transformers.js/api/env.md) (docs or mention)
