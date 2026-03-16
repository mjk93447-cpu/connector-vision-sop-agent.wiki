================================================================
 Connector Vision SOP Agent v2.0.0  [Fully Offline]
 LLM  : phi4-mini-reasoning  (Microsoft, USA)
 YOLO : yolo26x embedded in EXE
================================================================

[1/3] Starting Ollama server...
The system cannot find the file serve.
[2/3] Verifying LLM model...
Error: could not locate ollama app

[3/3] Launching SOP Agent...
======================================================================
 Connector Vision SOP Agent v1.0  (YOLO26n + OCR + PyAutoGUI)
======================================================================

This EXE automates the 12-step OLED connector SOP:
- Login, recipe load, Mold Left/Right ROI, axis marking, pin checks, save/apply.

Usage (console):
  [1] Start SOP run (normal speed)
  [2] Start SOP run (fast)
  [3] Start SOP run (slow)
  [L] Analyze latest run with LLM (if wired)
  [Q] Quit

Note:
- You can always stop the program with CTRL+C.
- Speed presets only affect mouse move/drag timing, not detection thresholds.

Select command [1/2/3/L/Q]: 3

[RUN] Starting SOP at 'slow' speed...
   01:login:FAIL:click login_button failed: target 'login_button' not found (attempt 3/3)
   02:open_recipe:FAIL:click recipe_button failed: target 'recipe_button' not found (attempt 3/3)
   03:select_image_source:FAIL:click image_source failed: target 'image_source' not found (attempt 3/3)
   04:select_mold_left:FAIL:click mold_left_label failed: target 'mold_left_label' not found (attempt 3/3)
   05:mold_left_roi:OK:dragged mold_left_roi (100, 200)->(800, 350) in 0.967s
   06:select_mold_right:FAIL:click mold_right_label failed: target 'mold_right_label' not found (attempt 3/3)
   07:mold_right_roi:OK:dragged mold_right_roi (100, 200)->(800, 350) in 0.958s
   08:axis_marking:FAIL:click axis_mark failed: target 'axis_mark' not found (attempt 3/3)
   09:in_pin_up:OK:in_pin_up valid: 22 pins (min 20)
   10:in_pin_down:OK:in_pin_down valid: 22 pins (min 20)
   11:save:FAIL:click save_button failed: target 'save_button' not found (attempt 3/3)
   12:apply:FAIL:click apply_button failed: target 'apply_button' not found (attempt 3/3)

[OK] SOP run completed in 99.4s (run_id=20260316T103018Z_run-1773657018).

Select command [1/2/3/L/Q]: L

[LLM] Offline analysis result (config.json -> llm.* 기반):
      Note: LLM analysis failed: ProxyError(MaxRetryError("HTTPConnectionPool(host='107.100.6.30', port=8080): Max retries exceeded with url: http://107.100.72.56 (Caused by ProxyError('Unable to connect to proxy', ConnectionResetError(10054, 'An existing connection was forcibly closed by the remote host', None, 10054, None)))"))
      No config_patch suggested.
      No SOP recommendations.
      (config.json은 자동으로 변경되지 않습니다. assets/config.proposed.json 파일을 편집기로 열어 검토한 뒤, 허용할 변경만 수동으로 config.json에 반영하세요.)
