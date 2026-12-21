# Cross-Origin Storage usage on GitHub

Scanned 2026-12-21. 1720 files matched the search. After dropping vendored libraries, agent skills, 15 copies, and 8 repositories that only carry IDL generated from [webref](https://github.com/w3c/webref), 30 repositories use the new API, 5 only the old one, and 37 only link to the specification. 🆕 marks repositories not seen in the previous run, which also appear in the [RSS feed](usage-report.xml).

## `getFileHandle()`

### Code

- [DefinitelyTyped/DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) (★51535, pushed 2026-12-21): The repository for high quality TypeScript type definitions.
  - [types/wicg-cross-origin-storage/wicg-cross-origin-storage-tests.ts](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/90477c55f651b9d6320556e66d44c9fe752f154d/types/wicg-cross-origin-storage/wicg-cross-origin-storage-tests.ts) (code, also old API)
  - [types/wicg-cross-origin-storage/index.d.ts](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/90477c55f651b9d6320556e66d44c9fe752f154d/types/wicg-cross-origin-storage/index.d.ts) (code, also old API)
- [google-ai-edge/mediapipe](https://github.com/google-ai-edge/mediapipe) (★38262, pushed 2026-12-18): Cross-platform, customizable ML solutions for live and streaming media.
  - [mediapipe/web/graph_runner/cross_origin_storage_types.d.ts](https://github.com/google-ai-edge/mediapipe/blob/e9957c0b93ea2f98182e7d885eef74f4cd03fd91/mediapipe/web/graph_runner/cross_origin_storage_types.d.ts) (code)
  - [mediapipe/web/graph_runner/cross_origin_storage.ts](https://github.com/google-ai-edge/mediapipe/blob/e9957c0b93ea2f98182e7d885eef74f4cd03fd91/mediapipe/web/graph_runner/cross_origin_storage.ts) (code)
  - [mediapipe/tasks/web/decision/decision_maker/decision_maker_test.ts](https://github.com/google-ai-edge/mediapipe/blob/e9957c0b93ea2f98182e7d885eef74f4cd03fd91/mediapipe/tasks/web/decision/decision_maker/decision_maker_test.ts) (code)
- [emscripten-core/emscripten](https://github.com/emscripten-core/emscripten) (★27838, pushed 2026-12-20): Emscripten: An LLVM-to-WebAssembly Compiler
  - [src/preamble.js](https://github.com/emscripten-core/emscripten/blob/0d07342be57cc8ab21f68b89d99bc549c0807f70/src/preamble.js) (code)
  - [site/source/docs/compiling/CrossOriginStorage.rst](https://github.com/emscripten-core/emscripten/blob/0d07342be57cc8ab21f68b89d99bc549c0807f70/site/source/docs/compiling/CrossOriginStorage.rst) (docs or mention)
- [chromium/chromium](https://github.com/chromium/chromium) (★25621, pushed 2026-12-21): The official GitHub mirror of the Chromium source
  - [content/browser/cross_origin_storage/cross_origin_storage_browsertest.cc](https://github.com/chromium/chromium/blob/e4036ad4786451acac893186cceb42f6fd6d8959/content/browser/cross_origin_storage/cross_origin_storage_browsertest.cc) (code, also old API)
  - [content/browser/cross_origin_storage/cross_origin_storage_manager_impl.h](https://github.com/chromium/chromium/blob/e4036ad4786451acac893186cceb42f6fd6d8959/content/browser/cross_origin_storage/cross_origin_storage_manager_impl.h) (code)
- [huggingface/transformers.js](https://github.com/huggingface/transformers.js) (★16523, pushed 2026-12-21): State-of-the-art Machine Learning for the web. Run 🤗 Transformers directly in your browser, with no need for a server!
  - [packages/transformers/src/utils/cache/CrossOriginStorageCache.js](https://github.com/huggingface/transformers.js/blob/26ad3dd0b2da6736402454805e665d1c7b6af87a/packages/transformers/src/utils/cache/CrossOriginStorageCache.js) (code)
  - [packages/transformers/tests/utils/session_env_resources.test.js](https://github.com/huggingface/transformers.js/blob/26ad3dd0b2da6736402454805e665d1c7b6af87a/packages/transformers/tests/utils/session_env_resources.test.js) (test)
  - [packages/transformers/src/utils/cache/cross-origin-storage.d.ts](https://github.com/huggingface/transformers.js/blob/26ad3dd0b2da6736402454805e665d1c7b6af87a/packages/transformers/src/utils/cache/cross-origin-storage.d.ts) (code)
- [apache/tvm](https://github.com/apache/tvm) (★13972, pushed 2026-12-21): Open Machine Learning Compiler Framework
  - [web/src/artifact_cache.ts](https://github.com/apache/tvm/blob/b6db7ba1dc78e2ba934cc36d6db09396c2502d1c/web/src/artifact_cache.ts) (code)
- [ngxson/wllama](https://github.com/ngxson/wllama) (★1459, pushed 2026-12-20): WebAssembly binding for llama.cpp - Enabling on-browser LLM inference
  - [src/storage/cos.ts](https://github.com/ngxson/wllama/blob/334dd6b449006215d73f6597d35143a486aac088/src/storage/cos.ts) (code)
  - [src/testing/cos.test.ts](https://github.com/ngxson/wllama/blob/334dd6b449006215d73f6597d35143a486aac088/src/testing/cos.test.ts) (test)
- [software-mansion/popcorn](https://github.com/software-mansion/popcorn) (★806, pushed 2026-12-17): Running Elixir in the browser
  - [popcorn/js/src/assets.ts](https://github.com/software-mansion/popcorn/blob/6a0b7903ba548a1b0bbc3055629bb212b871b078/popcorn/js/src/assets.ts) (code)
  - [popcorn/js/e2e/runtime.spec.ts](https://github.com/software-mansion/popcorn/blob/6a0b7903ba548a1b0bbc3055629bb212b871b078/popcorn/js/e2e/runtime.spec.ts) (test)
- 🆕 [crane-casa/crane](https://github.com/crane-casa/crane) (★50, pushed 2026-12-21)
  - [src/webidl/dictionaries/root.zig](https://github.com/crane-casa/crane/blob/0a401c6d88deb398af56eed67b0c26a2de23cfa0/src/webidl/dictionaries/root.zig) (code)
- [danielroe/cross-origin-storage](https://github.com/danielroe/cross-origin-storage) (★35, pushed 2026-12-21): Load shared dependencies from Cross-Origin Storage (COS).
  - [packages/vite-plugin-cross-origin-storage/src/loader.ts](https://github.com/danielroe/cross-origin-storage/blob/3ae4b1d2c0a6fb9ccd3ecf70143c31b4300b75b3/packages/vite-plugin-cross-origin-storage/src/loader.ts) (code)
  - [packages/vite-plugin-cross-origin-storage/test/browser.test.ts](https://github.com/danielroe/cross-origin-storage/blob/3ae4b1d2c0a6fb9ccd3ecf70143c31b4300b75b3/packages/vite-plugin-cross-origin-storage/test/browser.test.ts) (test)
- [narcotic-sh/parakeet.wgsl](https://github.com/narcotic-sh/parakeet.wgsl) (★20, pushed 2026-11-04): Port of NVIDIA's Parakeet TDT 0.6B V2 model in raw WebGPU + SIMD WASM
  - [src/model-cache.ts](https://github.com/narcotic-sh/parakeet.wgsl/blob/3e1844ff18a3216bc29ad7077b759de9705559e6/src/model-cache.ts) (code)
  - [test/model-cache.test.ts](https://github.com/narcotic-sh/parakeet.wgsl/blob/3e1844ff18a3216bc29ad7077b759de9705559e6/test/model-cache.test.ts) (test)
  - [test/model-cache-invariants.test.ts](https://github.com/narcotic-sh/parakeet.wgsl/blob/3e1844ff18a3216bc29ad7077b759de9705559e6/test/model-cache-invariants.test.ts) (test)
- [FireTable/project-xiaochun](https://github.com/FireTable/project-xiaochun) (★11, pushed 2026-12-20): 100% browser-native anime VTuber — local LLM (WebLLM Qwen3) + EMAGE full-body motion + Edge-TTS. Real-time chat with VRM characters, no backend.
  - [packages/web-runtime/src/artifact_cache.ts](https://github.com/FireTable/project-xiaochun/blob/3fb992f2baae4658915c2167d233f4a52b9e34aa/packages/web-runtime/src/artifact_cache.ts) (code)
- [adelpro/quranlm](https://github.com/adelpro/quranlm) (★1, pushed 2026-11-18): QuranLM is a browser-side AI companion for the Quran, built on top of LiteRT-LM — Google's in-browser LLM runtime powered by WebGPU. A Gemma model runs entirely on your device: every prompt, every response, every Quran search happens locally. Nothing leaves your machine, nothing is logged.
  - [src/services/cross-origin-storage.ts](https://github.com/adelpro/quranlm/blob/961821772b047ef9511323463016ce1ad41c606e/src/services/cross-origin-storage.ts) (code, also old API)
  - [src/vite-env.d.ts](https://github.com/adelpro/quranlm/blob/961821772b047ef9511323463016ce1ad41c606e/src/vite-env.d.ts) (code, also old API)
- [frederico-kluser/som-webcore](https://github.com/frederico-kluser/som-webcore) (★0, pushed 2026-12-12): Infraestrutura open-source de inferência WebGPU/Wasm32 em passada única para Condicionais Abstratas (JEV) no navegador. RFC/blueprint + memória CoALA.
  - [docs/reports/armazenamento-compartilhado.md](https://github.com/frederico-kluser/som-webcore/blob/1618cd04adb55f903470c2bcbc283f2f03a87e8f/docs/reports/armazenamento-compartilhado.md) (docs or mention)
  - [docs/adr/0012-modelo-compartilhado-entre-sites.md](https://github.com/frederico-kluser/som-webcore/blob/1618cd04adb55f903470c2bcbc283f2f03a87e8f/docs/adr/0012-modelo-compartilhado-entre-sites.md) (docs or mention)
  - [packages/core/src/store.js](https://github.com/frederico-kluser/som-webcore/blob/1618cd04adb55f903470c2bcbc283f2f03a87e8f/packages/core/src/store.js) (code)
- 🆕 [salesbessa-svg/polymata](https://github.com/salesbessa-svg/polymata) (★0, pushed 2026-12-20)
  - [public/apps/volans/mobile/app/assets/esm-wSXZ95g4.js](https://github.com/salesbessa-svg/polymata/blob/8afe967f73f30455ac51b1b07093813cfe8378f0/public/apps/volans/mobile/app/assets/esm-wSXZ95g4.js) (code)
- [ykoh42/web-llm-adapters](https://github.com/ykoh42/web-llm-adapters) (★0, pushed 2026-11-13): WebLLM adapters for AI agent frameworks.
  - [examples/strands-web-llm/browser/src/engine/load.ts](https://github.com/ykoh42/web-llm-adapters/blob/a98dc93ab8c158a3dc632461c890e958ce313e91/examples/strands-web-llm/browser/src/engine/load.ts) (code)

### Test

- [PaulKinlan/web-ai-showcase](https://github.com/PaulKinlan/web-ai-showcase) (★8, pushed 2026-12-12): Every AI model you can run locally in a browser — interactive explainers, live controls, see-inside viz, and real use cases.
  - [architecture/index.html](https://github.com/PaulKinlan/web-ai-showcase/blob/ebed7492808cc99966ccc1bd304a1b1119f027e3/architecture/index.html) (docs or mention)
  - [test/cross-origin-storage.test.mjs](https://github.com/PaulKinlan/web-ai-showcase/blob/ebed7492808cc99966ccc1bd304a1b1119f027e3/test/cross-origin-storage.test.mjs) (test, also old API)

### Docs or mention

- [naver/fe-news](https://github.com/naver/fe-news) (★6287, pushed 2026-12-02): FE 기술 소식 큐레이션 뉴스레터
  - [issues/2026-12.md](https://github.com/naver/fe-news/blob/b7481c1ce1f0ad3eac498f5e1586f83a3866cabc/issues/2026-12.md) (docs or mention)
- [huggingface/blog](https://github.com/huggingface/blog) (★3610, pushed 2026-12-19): Public repo for HF blog posts
  - [cross-origin-storage.md](https://github.com/huggingface/blog/blob/cd63916631203ca50e410485108b05d42fe76fff/cross-origin-storage.md) (docs or mention)
- [cybozu/frontend-monthly](https://github.com/cybozu/frontend-monthly) (★15, pushed 2026-12-19)
  - [src/content/posts/2026/11.md](https://github.com/cybozu/frontend-monthly/blob/d486fc29f2be7b6661ff323a750c7a236c97aecf/src/content/posts/2026/11.md) (docs or mention)
- [kripken/emscripten-site](https://github.com/kripken/emscripten-site) (★14, pushed 2026-12-20): Emscripten website
  - [_sources/docs/compiling/CrossOriginStorage.rst.txt](https://github.com/kripken/emscripten-site/blob/615fd11062532b8902befd9c3a31d9d2ee69c9cd/_sources/docs/compiling/CrossOriginStorage.rst.txt) (docs or mention)
  - [docs/compiling/CrossOriginStorage.html](https://github.com/kripken/emscripten-site/blob/615fd11062532b8902befd9c3a31d9d2ee69c9cd/docs/compiling/CrossOriginStorage.html) (docs or mention)
- [speced/bikeshed-data](https://github.com/speced/bikeshed-data) (★11, pushed 2026-12-21): Bikeshed datafiles and scripts to update them.
  - [data/anchors/anchors-ha.data](https://github.com/speced/bikeshed-data/blob/df003bf44b44df8da199be30d3cf10340698b32e/data/anchors/anchors-ha.data) (docs or mention)
  - [data/anchors/anchors-cr.data](https://github.com/speced/bikeshed-data/blob/df003bf44b44df8da199be30d3cf10340698b32e/data/anchors/anchors-cr.data) (docs or mention)
  - [data/anchors/anchors-ge.data](https://github.com/speced/bikeshed-data/blob/df003bf44b44df8da199be30d3cf10340698b32e/data/anchors/anchors-ge.data) (docs or mention)
- [ahmadalfy/blog](https://github.com/ahmadalfy/blog) (★4, pushed 2026-12-02): Source code for alfy.me
  - [_posts/2026-08-31-cross-origin-storage.md](https://github.com/ahmadalfy/blog/blob/bd30ad54a0ac7095c23f4b021753aea9d1599237/_posts/2026-08-31-cross-origin-storage.md) (docs or mention)
- [urnetwork/sidecar](https://github.com/urnetwork/sidecar) (★2, pushed 2026-12-20): Infrastructure for agents
  - [research_notes/Local models in web browsers/storage_delivery_lifecycle.md](https://github.com/urnetwork/sidecar/blob/9bd2e439ad02d9d84bc5f5938f6475910331d65d/research_notes/Local models in web browsers/storage_delivery_lifecycle.md) (docs or mention, also old API)
- [aitobox/ATBInsight](https://github.com/aitobox/ATBInsight) (★0, pushed 2026-12-17): Decoding the future of AI, line by line.
  - [docs/blog/posts/2026-08-07-在 Transformers.js 中体验提议中的跨域存储 API.md](https://github.com/aitobox/ATBInsight/blob/fe14b721dce985a3cbc12b273e7f2cbb24bccdd0/docs/blog/posts/2026-08-07-在 Transformers.js 中体验提议中的跨域存储 API.md) (docs or mention)
- [foolip/spec-stats](https://github.com/foolip/spec-stats) (★0, pushed 2026-12-21)
  - [data/github/whatwg/html/issues/12770/index.json](https://github.com/foolip/spec-stats/blob/9d62376161028233f9204e571801c9f5da3bd79d/data/github/whatwg/html/issues/12770/index.json) (docs or mention)
  - [data/github/whatwg/html/issues/12771/index.json](https://github.com/foolip/spec-stats/blob/9d62376161028233f9204e571801c9f5da3bd79d/data/github/whatwg/html/issues/12771/index.json) (docs or mention)
  - [data/github/whatwg/fetch/issues/1954/index.json](https://github.com/foolip/spec-stats/blob/9d62376161028233f9204e571801c9f5da3bd79d/data/github/whatwg/fetch/issues/1954/index.json) (docs or mention)
- [klaaay/weekly-gen](https://github.com/klaaay/weekly-gen) (★0, pushed 2026-12-21)
  - [outputs/2026-11-19_frontendfoc_Frontend_Focus_Issue_767_summary.md](https://github.com/klaaay/weekly-gen/blob/659192b0bc76727c6cd99a8843ceead06296c3fe/outputs/2026-11-19_frontendfoc_Frontend_Focus_Issue_767_summary.md) (docs or mention)
  - [outputs/2026-11-18_javascriptweekly_JavaScript_Weekly_Issue_811_summary.md](https://github.com/klaaay/weekly-gen/blob/659192b0bc76727c6cd99a8843ceead06296c3fe/outputs/2026-11-18_javascriptweekly_JavaScript_Weekly_Issue_811_summary.md) (docs or mention)
- [sakupi01/csswg-llm-wiki-raw](https://github.com/sakupi01/csswg-llm-wiki-raw) (★0, pushed 2026-12-17): Raw-data mirror layer for csswg-llm-wiki (CSSWG primary sources)
  - [github/csswg-drafts/issues/14xxx/14056.md](https://github.com/sakupi01/csswg-llm-wiki-raw/blob/1cd5bd152d5cfed4dd8dc9824907519623dfeeec/github/csswg-drafts/issues/14xxx/14056.md) (docs or mention)
- [summerscar/my-skills](https://github.com/summerscar/my-skills) (★0, pushed 2026-12-19)
  - [workspace/output/rss-weekly-2026-12-13.md](https://github.com/summerscar/my-skills/blob/3c1ea6a5d152aeee94e0f21ce35e5b1b82789160/workspace/output/rss-weekly-2026-12-13.md) (docs or mention)
- [wuhy80/llm-news-tracker](https://github.com/wuhy80/llm-news-tracker) (★0, pushed 2026-12-21): 大模型行业落地、Agent 技术、模型发布与评测的日/周/月静态情报站
  - [data/articles/2026/06/23/2fa0e37477dd.json](https://github.com/wuhy80/llm-news-tracker/blob/cf2adb4b7450d8e4ccc8ef38cb7a0ddc30fe2a2b/data/articles/2026/06/23/2fa0e37477dd.json) (docs or mention)

## Old API (`requestFileHandle()`)

### Code

- [koneb71/vikado](https://github.com/koneb71/vikado) (★2, pushed 2026-12-21): Free, open-source, local-first web video editor with server-side MP4 export
  - [web/.pnpm-store/v11/files/1c/f6500752f827735d8f7ebb1372df9d1ecf84c9ab8527e9ce94235d1d8668973261c07392d3dbfd7482c771150657706dbd5c6ec98b39e09cca18896a8f6b6d](https://github.com/koneb71/vikado/blob/d339f6aea6adf7b0a85dd731f4c8b55d2585915e/web/.pnpm-store/v11/files/1c/f6500752f827735d8f7ebb1372df9d1ecf84c9ab8527e9ce94235d1d8668973261c07392d3dbfd7482c771150657706dbd5c6ec98b39e09cca18896a8f6b6d) (code)
  - [web/.pnpm-store/v11/files/94/874140900f4bc9e2a1182e5a8ece440fb6985623c133ea73f4958fdcc76e5a8b9f9891b5fa517151fb814e19cb74621635366342e47e23995d0aea1e34781c](https://github.com/koneb71/vikado/blob/d339f6aea6adf7b0a85dd731f4c8b55d2585915e/web/.pnpm-store/v11/files/94/874140900f4bc9e2a1182e5a8ece440fb6985623c133ea73f4958fdcc76e5a8b9f9891b5fa517151fb814e19cb74621635366342e47e23995d0aea1e34781c) (code)

### Docs or mention

- [rockbenben/free-llm-intel](https://github.com/rockbenben/free-llm-intel) (★81, pushed 2026-12-20): AI 厂商动态别挨家追：每天巡检 OpenAI、Claude、Gemini、DeepSeek、通义、Kimi 等的官方博客与更新页，生成可订阅的 RSS，英文原文逐段精译为中文，并附 70 家免费额度 / 限时活动总表（实时抓自官方页、带官方链接可复核）
  - [docs/articles/huggingface/2e297cf400e7.md](https://github.com/rockbenben/free-llm-intel/blob/08e40d89399703c80f76fa2e9151e771900a80ff/docs/articles/huggingface/2e297cf400e7.md) (docs or mention)
  - [docs/articles/huggingface/2e297cf400e7.en.md](https://github.com/rockbenben/free-llm-intel/blob/08e40d89399703c80f76fa2e9151e771900a80ff/docs/articles/huggingface/2e297cf400e7.en.md) (docs or mention)
- [Hugging-Face-KREW/hugging-face-krew.github.io](https://github.com/Hugging-Face-KREW/hugging-face-krew.github.io) (★6, pushed 2026-12-19): Hugging Face KREW Blog
  - [_posts/2026-06-23-cross-origin-storage.md](https://github.com/Hugging-Face-KREW/hugging-face-krew.github.io/blob/7f94f76ae1fd93a13b973a963852f94986b10a23/_posts/2026-06-23-cross-origin-storage.md) (docs or mention)
- [flutter-zl/web-triage](https://github.com/flutter-zl/web-triage) (★0, pushed 2026-12-01): weekly web-triage
  - [weekly-log/2026-08-05.md](https://github.com/flutter-zl/web-triage/blob/61e67175b4e51ae94bda5e9c853316ced1922234/weekly-log/2026-08-05.md) (docs or mention)
  - [weekly-log/2026-07-08.md](https://github.com/flutter-zl/web-triage/blob/61e67175b4e51ae94bda5e9c853316ced1922234/weekly-log/2026-07-08.md) (docs or mention)
  - [weekly-log/2026-07-22.md](https://github.com/flutter-zl/web-triage/blob/61e67175b4e51ae94bda5e9c853316ced1922234/weekly-log/2026-07-22.md) (docs or mention)
- [jasonrdsouza/gazette](https://github.com/jasonrdsouza/gazette) (★0, pushed 2026-12-21): Personal newspaper service
  - [editions/20260831.json](https://github.com/jasonrdsouza/gazette/blob/d92f809e1f60cfd20bbf7561938ee5c5a6426138/editions/20260831.json) (docs or mention)

## Links to the specification only

### Code

- [brilliantsole/BrilliantWear-JavaScript-SDK](https://github.com/brilliantsole/BrilliantWear-JavaScript-SDK) (★15, pushed 2026-12-21): Web SDK for Brilliant Wear
  - [examples/app-hub/src/utils/cross-origin-storage-utils.js](https://github.com/brilliantsole/BrilliantWear-JavaScript-SDK/blob/e970b3921a12891224b041b31e50368d9dba3736/examples/app-hub/src/utils/cross-origin-storage-utils.js) (code)
- [HTTPArchive/dataform](https://github.com/HTTPArchive/dataform) (★7, pushed 2026-12-15): The data pipeline for HTTP Archive orchestrated by Dataform
  - [definitions/output/performance/public_hash_list.js](https://github.com/HTTPArchive/dataform/blob/4e7f9530179f8d037ffad897a398e5cb1ff3257e/definitions/output/performance/public_hash_list.js) (code)
- [aih/uscode-redesign](https://github.com/aih/uscode-redesign) (★3, pushed 2026-12-19): Prototype to re-build and a new and redesigned uscode.house.gov
  - [frontend/src/pages/about.astro](https://github.com/aih/uscode-redesign/blob/7640202d0e73f15d353a933bcba6b943c06cd8e4/frontend/src/pages/about.astro) (code)

### Test

- [pmeenan/ai-skills](https://github.com/pmeenan/ai-skills) (★1, pushed 2026-12-07): Collection of skills I use for working with AI tools
  - [chromium-code-review/scripts/tests/test_phase_brief_and_profile.py](https://github.com/pmeenan/ai-skills/blob/ee1c70e50b831de0242b8019c7d622c359fed10e/chromium-code-review/scripts/tests/test_phase_brief_and_profile.py) (test)

### Docs or mention

- [mlc-ai/web-llm](https://github.com/mlc-ai/web-llm) (★19501, pushed 2026-12-12): High-performance In-browser LLM Inference Engine 
  - [examples/cache-usage/README.md](https://github.com/mlc-ai/web-llm/blob/1cb0d599d09b13b9af53cb2c5b30b26f83405773/examples/cache-usage/README.md) (docs or mention)
  - [examples/README.md](https://github.com/mlc-ai/web-llm/blob/1cb0d599d09b13b9af53cb2c5b30b26f83405773/examples/README.md) (docs or mention)
  - [README.md](https://github.com/mlc-ai/web-llm/blob/1cb0d599d09b13b9af53cb2c5b30b26f83405773/README.md) (docs or mention)
- [abpframework/abp](https://github.com/abpframework/abp) (★14481, pushed 2026-12-21): Open-source web application framework for ASP.NET Core! Offers an opinionated architecture to build enterprise software solutions with best practices on top of the .NET. Provides the fundamental infrastructure, cross-cutting-concern implementations, startup templates, application modules, UI themes, tooling and documentation.
  - [docs/en/Community-Articles/2026-06-01-DevDays-Conf-2026-From-a-Speakers-View/Post.md](https://github.com/abpframework/abp/blob/8228f6eac8f0515d0d7a6a4b07845b529b13ada8/docs/en/Community-Articles/2026-06-01-DevDays-Conf-2026-From-a-Speakers-View/Post.md) (docs or mention)
- [sqlite/sqlite-wasm](https://github.com/sqlite/sqlite-wasm) (★1087, pushed 2026-12-14): SQLite Wasm conveniently wrapped as an ES Module.
  - [demos/cos-demo/index.html](https://github.com/sqlite/sqlite-wasm/blob/9b0bc77e6f9f8bc432a44967cfad72c1a9ffe064/demos/cos-demo/index.html) (docs or mention)
- [w3c/browser-specs](https://github.com/w3c/browser-specs) (★341, pushed 2026-12-21): A machine-readable list of Web specifications
  - [specs.json](https://github.com/w3c/browser-specs/blob/beab704edc214e5edaaf0af372677fd3267ded68/specs.json) (docs or mention)
- [specinfra/specref](https://github.com/specinfra/specref) (★174, pushed 2026-12-20): An open-source, community-maintained database of Web standards & related references.
  - [refs/browser-specs.json](https://github.com/specinfra/specref/blob/7dcc4f3cfc6a0b03d8a6b859447156f19813b635/refs/browser-specs.json) (docs or mention)
- [miantiao-me/github-stars](https://github.com/miantiao-me/github-stars) (★120, pushed 2026-12-19): A Cloudflare-powered MCP (Model Context Protocol) Server that allows you to search and query your GitHub starred repositories using natural language.
  - [stars/mlc-ai/web-llm.md](https://github.com/miantiao-me/github-stars/blob/15244f13b2fdf00fa1c984f1b14979036b474d23/stars/mlc-ai/web-llm.md) (docs or mention)
- [prebid/prebid.github.io](https://github.com/prebid/prebid.github.io) (★85, pushed 2026-12-19): Repo that controls Prebid.org website
  - [download.md](https://github.com/prebid/prebid.github.io/blob/0ece6570dda29074ccc72837ccf233d41616aca5/download.md) (docs or mention)
- [explainers-by-googlers/decisions-api](https://github.com/explainers-by-googlers/decisions-api) (★40, pushed 2026-12-11): An explainer exploring fast, type-safe, on-device ML decisions, classification, scoring, and ranking
  - [README.md](https://github.com/explainers-by-googlers/decisions-api/blob/7c763711717c3b17998d9358753399c062af5a37/README.md) (docs or mention)
- [JinDX/htmlspecs.com](https://github.com/JinDX/htmlspecs.com) (★34, pushed 2026-12-21): HTML 及相关 API，CSS 标准系列，HTTP 标准系列 🌐📡
  - [README.md](https://github.com/JinDX/htmlspecs.com/blob/31f5db90e5a8c575506de333eae1d3fa80369764/README.md) (docs or mention)
- [webmachinelearning/meetings](https://github.com/webmachinelearning/meetings) (★32, pushed 2026-12-07): 🗒 Agendas, minutes and other meeting material
  - [telcons/2026-08-27-wg-agenda.md](https://github.com/webmachinelearning/meetings/blob/3b1a54f609524fea1b4e91da0cdd04f05f8b04ca/telcons/2026-08-27-wg-agenda.md) (docs or mention)
  - [telcons/2026-12-03-wg-agenda.md](https://github.com/webmachinelearning/meetings/blob/3b1a54f609524fea1b4e91da0cdd04f05f8b04ca/telcons/2026-12-03-wg-agenda.md) (docs or mention)
  - [2026-10-26-dublin/README.md](https://github.com/webmachinelearning/meetings/blob/3b1a54f609524fea1b4e91da0cdd04f05f8b04ca/2026-10-26-dublin/README.md) (docs or mention)
- [JinDX/jp.htmlspecs.com](https://github.com/JinDX/jp.htmlspecs.com) (★25, pushed 2026-12-21): HTML および関連 API、CSS 仕様シリーズ、HTTP 仕様シリーズ 🌐📡
  - [README.md](https://github.com/JinDX/jp.htmlspecs.com/blob/c2c845b64af4e4280a707f74c7cb16f109b05dc2/README.md) (docs or mention)
- [reclear-io/llmref](https://github.com/reclear-io/llmref) (★17, pushed 2026-12-21): Open, versioned documentation and semantic search for AI coding tools
  - [registry/web-llm/2026.07.02/llms-full.txt](https://github.com/reclear-io/llmref/blob/635666f86c93c8e995e590762677cabb6cf116c5/registry/web-llm/2026.07.02/llms-full.txt) (docs or mention)
- [WebPerformanceReport/wpr-perf-links](https://github.com/WebPerformanceReport/wpr-perf-links) (★17, pushed 2026-12-19): Curated links about Web Performance, used in the Perf Links section of WebPerformance Report.
  - [2026/perf-links.md](https://github.com/WebPerformanceReport/wpr-perf-links/blob/6e92e4e58cb3e6f84656caa19c6807c7e2c20481/2026/perf-links.md) (docs or mention)
  - [2026/perf-links.json](https://github.com/WebPerformanceReport/wpr-perf-links/blob/6e92e4e58cb3e6f84656caa19c6807c7e2c20481/2026/perf-links.json) (docs or mention)
- [WICG/wicg.github.io](https://github.com/WICG/wicg.github.io) (★14, pushed 2026-11-01)
  - [tracking.html](https://github.com/WICG/wicg.github.io/blob/942958c1509c6d879971656e13b14cc51bc8e835/tracking.html) (docs or mention)
  - [tracking.json](https://github.com/WICG/wicg.github.io/blob/942958c1509c6d879971656e13b14cc51bc8e835/tracking.json) (docs or mention)
- [w3c/groups](https://github.com/w3c/groups) (★12, pushed 2026-12-20): Complement to https://www.w3.org/groups/
  - [cg/wicg/repositories.json](https://github.com/w3c/groups/blob/ce7062641fafd9cccc8cdee0f6e0cd4763805df2/cg/wicg/repositories.json) (docs or mention)
- [jnjaeschke/webspec-index](https://github.com/jnjaeschke/webspec-index) (★10, pushed 2026-11-27): Indexes whatwg specs and provides access as mcp server
  - [data/w3c_specs.json](https://github.com/jnjaeschke/webspec-index/blob/7f2da6e0ae4b1a19c42afe40d41735226b36e2fc/data/w3c_specs.json) (docs or mention)
- [JinDX/ko.htmlspecs.com](https://github.com/JinDX/ko.htmlspecs.com) (★6, pushed 2026-12-21): HTML 및 관련 API, CSS 표준 시리즈, HTTP 표준 시리즈 🌐📡  
  - [README.md](https://github.com/JinDX/ko.htmlspecs.com/blob/a490bd7da53ccd3715b8a5a0d8edc139372c782e/README.md) (docs or mention)
- [w3c-cg/pm-kr](https://github.com/w3c-cg/pm-kr) (★6, pushed 2026-12-04): The same knowledge (a character, a formula, a concept) is duplicated dozens of times across the web — in fonts, embeddings, accessibility metadata, visual assets — maintained separately, drifting apart. PM-KR standardizes storing knowledge once as executable procedures, consumable by both humans and AI from a single source.
  - [glossary/README.md](https://github.com/w3c-cg/pm-kr/blob/d212be392b2b5824f26a9e546ce1fd4a7e57eaa8/glossary/README.md) (docs or mention)
- [bakkot/matrix-logs](https://github.com/bakkot/matrix-logs) (★4, pushed 2026-12-21): logs for tc39's matrix channels
  - [docs/WHATWG/plaintext/threads/2026-08-26-01.txt](https://github.com/bakkot/matrix-logs/blob/e7d241f96043cf3bc5a9051758735530dceb24dc/docs/WHATWG/plaintext/threads/2026-08-26-01.txt) (docs or mention)
  - [docs/WHATWG/threads/2026-08-26-01.html](https://github.com/bakkot/matrix-logs/blob/e7d241f96043cf3bc5a9051758735530dceb24dc/docs/WHATWG/threads/2026-08-26-01.html) (docs or mention)
  - [json/WHATWG/2026-08-26.json](https://github.com/bakkot/matrix-logs/blob/e7d241f96043cf3bc5a9051758735530dceb24dc/json/WHATWG/2026-08-26.json) (docs or mention)
- [edtechdev/notes](https://github.com/edtechdev/notes) (★3, pushed 2026-12-17): Logseq tagged links
  - [journals/2026_06_25.md](https://github.com/edtechdev/notes/blob/28243c01022dac4a7c5c3ceb0106be6ba91977b8/journals/2026_06_25.md) (docs or mention)
  - [journals/2026_07_03.md](https://github.com/edtechdev/notes/blob/28243c01022dac4a7c5c3ceb0106be6ba91977b8/journals/2026_07_03.md) (docs or mention)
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
- 🆕 [Daftscientist/DOMCore](https://github.com/Daftscientist/DOMCore) (★0, pushed 2026-12-20): Native HTML/CSS layout, document snapshots and raster rendering powered by WebCore
  - [docs/audit/interfaces.csv](https://github.com/Daftscientist/DOMCore/blob/583265d9f1842d3ab7a10be40efea28ffebd865f/docs/audit/interfaces.csv) (docs or mention)
- [guileen/mioa-core](https://github.com/guileen/mioa-core) (★0, pushed 2026-12-20): Shared Mioa runtime core and headless control service
  - [tests/standards/catalog.json](https://github.com/guileen/mioa-core/blob/dd3b8af05b9542659862bef82a0ff6157b4746a4/tests/standards/catalog.json) (docs or mention)
- [hazadus/bluesky-reader](https://github.com/hazadus/bluesky-reader) (★0, pushed 2026-12-21): Архив моей ленты Bluesky с посуточной разбивкой для удобного чтения с любого устройства.
  - [feeds/2026-06-17.md](https://github.com/hazadus/bluesky-reader/blob/f6e3b3809f5ccc2c7d7d1304e1b8a2533cc8c99d/feeds/2026-06-17.md) (docs or mention)
  - [feeds/2026-09-28.md](https://github.com/hazadus/bluesky-reader/blob/f6e3b3809f5ccc2c7d7d1304e1b8a2533cc8c99d/feeds/2026-09-28.md) (docs or mention)
  - [feeds/2026-06-27.md](https://github.com/hazadus/bluesky-reader/blob/f6e3b3809f5ccc2c7d7d1304e1b8a2533cc8c99d/feeds/2026-06-27.md) (docs or mention)
- [hazadus/mastodon-reader](https://github.com/hazadus/mastodon-reader) (★0, pushed 2026-12-21): Мои ежедневные ленты Mastodon в формате Markdown для удобного чтения
  - [feeds/2026-06-27.md](https://github.com/hazadus/mastodon-reader/blob/7b8cf764d74a126a1dcec253af393a61a5513519/feeds/2026-06-27.md) (docs or mention)
  - [feeds/2026-06-26.md](https://github.com/hazadus/mastodon-reader/blob/7b8cf764d74a126a1dcec253af393a61a5513519/feeds/2026-06-26.md) (docs or mention)
  - [feeds/2026-06-17.md](https://github.com/hazadus/mastodon-reader/blob/7b8cf764d74a126a1dcec253af393a61a5513519/feeds/2026-06-17.md) (docs or mention)
- [Puppo/guess-who](https://github.com/Puppo/guess-who) (★0, pushed 2026-11-14): 🕵️‍♀️ Tabletop Guess Who? powered by Chrome's Built-in AI Decisions API (with local WebGPU fallback) — single-pass yes/no reasoning over character dossiers, zero cloud calls.
  - [docs/reviews/decisions-api-explainer.md](https://github.com/Puppo/guess-who/blob/c2b5d1ad2f695b969ea8d8fac2a851d5be6e521f/docs/reviews/decisions-api-explainer.md) (docs or mention)
- 🆕 [rgds89/personal-finance-management](https://github.com/rgds89/personal-finance-management) (★0, pushed 2026-12-21)
  - [scripts/build-web-permitidos.txt](https://github.com/rgds89/personal-finance-management/blob/5fb762c7b86c8dbc2f33b1dcbf40d3687d8c3120/scripts/build-web-permitidos.txt) (docs or mention)
- [srivtx/deepforge](https://github.com/srivtx/deepforge) (★0, pushed 2026-09-27): build ml from scratch  and beyond 
  - [docs/research/wave-46-candidates-e-systems.md](https://github.com/srivtx/deepforge/blob/e2c067cea9ec7f46b92e741732a12d2b4e5ee035/docs/research/wave-46-candidates-e-systems.md) (docs or mention)
- [xiaoqianran/huggingface-docs](https://github.com/xiaoqianran/huggingface-docs) (★0, pushed 2026-12-20): Hugging Face documentation mirror (Hub, Transformers, Diffusers, Datasets…)
  - [docs/pages/transformers.js/api/env.md](https://github.com/xiaoqianran/huggingface-docs/blob/25d5b9b80deb8e614dab329f2802845a3a2cb900/docs/pages/transformers.js/api/env.md) (docs or mention)
