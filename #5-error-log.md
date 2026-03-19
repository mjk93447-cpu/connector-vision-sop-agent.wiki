You: say hi
AI: 
AI: ❌ Error: Ollama server not running at http://127.0.0.1:11434. Run 'ollama serve' first, or start start_agent.bat.
Tip: Check that Ollama is running (start_agent.bat) and LLM settings are correct in Tab 5 Config.

start_agent.bat log is in below

================================================================
 Connector Vision SOP Agent v3.0.0  [Fully Offline]
 GUI  : PyQt6 6-tab MainWindow (Vision, LLM Chat, Audit...)
 LLM  : phi4-mini-reasoning  (Microsoft, USA)
 YOLO : yolo26x embedded in EXE
================================================================

[1/3] Starting Ollama server...
time=2026-03-19T11:23:56.303+05:30 level=INFO source=routes.go:1727 msg="server config" env="map[CUDA_VISIBLE_DEVICES: GGML_VK_VISIBLE_DEVICES: GPU_DEVICE_ORDINAL: HIP_VISIBLE_DEVICES: HSA_OVERRIDE_GFX_VERSION: HTTPS_PROXY: HTTP_PROXY: NO_PROXY: OLLAMA_CONTEXT_LENGTH:0 OLLAMA_DEBUG:INFO OLLAMA_EDITOR: OLLAMA_FLASH_ATTENTION:false OLLAMA_GPU_OVERHEAD:0 OLLAMA_HOST:http://127.0.0.1:11434 OLLAMA_KEEP_ALIVE:5m0s OLLAMA_KV_CACHE_TYPE: OLLAMA_LLM_LIBRARY: OLLAMA_LOAD_TIMEOUT:5m0s OLLAMA_MAX_LOADED_MODELS:0 OLLAMA_MAX_QUEUE:512 OLLAMA_MODELS:Z:\\MJ\\3.2.5_agent\\tools\\connector_agent\\ollama_models OLLAMA_MULTIUSER_CACHE:false OLLAMA_NEW_ENGINE:false OLLAMA_NOHISTORY:false OLLAMA_NOPRUNE:false OLLAMA_NO_CLOUD:false OLLAMA_NUM_PARALLEL:1 OLLAMA_ORIGINS:[* http://localhost https://localhost http://localhost:* https://localhost:* http://127.0.0.1 https://127.0.0.1 http://127.0.0.1:* https://127.0.0.1:* http://0.0.0.0 https://0.0.0.0 http://0.0.0.0:* https://0.0.0.0:* app://* file://* tauri://* vscode-webview://* vscode-file://*] OLLAMA_REMOTES:[ollama.com] OLLAMA_SCHED_SPREAD:false OLLAMA_VULKAN:false ROCR_VISIBLE_DEVICES:]"
time=2026-03-19T11:23:56.303+05:30 level=INFO source=routes.go:1729 msg="Ollama cloud disabled: false"
time=2026-03-19T11:23:56.334+05:30 level=INFO source=images.go:477 msg="total blobs: 5"
time=2026-03-19T11:23:56.344+05:30 level=INFO source=images.go:484 msg="total unused blobs removed: 0"
time=2026-03-19T11:23:56.361+05:30 level=INFO source=routes.go:1782 msg="Listening on 127.0.0.1:11434 (version 0.18.2)"
time=2026-03-19T11:23:56.391+05:30 level=INFO source=runner.go:67 msg="discovering available GPUs..."
time=2026-03-19T11:23:56.411+05:30 level=INFO source=server.go:430 msg="starting runner" cmd="Z:\\MJ\\3.2.5_agent\\tools\\connector_agent\\ollama.exe runner --ollama-engine --port 52726"
time=2026-03-19T11:23:56.609+05:30 level=INFO source=types.go:60 msg="inference compute" id=cpu library=cpu compute="" name=cpu description=cpu libdirs=ollama driver="" pci_id="" type="" total="7.7 GiB" available="2.2 GiB"
time=2026-03-19T11:23:56.609+05:30 level=INFO source=routes.go:1832 msg="vram-based default context" total_vram="0 B" default_num_ctx=4096
Ollama startup wait complete.
[2/3] Verifying LLM model (OLLAMA_MODELS=Z:\MJ\3.2.5_agent\tools\connector_agent\ollama_models)...
[GIN] 2026/03/19 - 11:24:17 | 200 |     15.2041ms |       127.0.0.1 | HEAD     "/"
[GIN] 2026/03/19 - 11:24:17 | 200 |     41.3056ms |       127.0.0.1 | GET      "/api/tags"
NAME                          ID              SIZE      MODIFIED
phi4-mini-reasoning:latest    3ca8c2865ce9    3.2 GB    26 hours ago

[3/3] Launching SOP Agent (GUI mode)...
