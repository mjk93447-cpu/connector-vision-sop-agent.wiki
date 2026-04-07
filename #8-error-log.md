[1/1] Launching local pretrain EXE with --epochs 40 --batch 16 --skip-bundle-prep...
[run_pretrain] profile device=0 gpu=NVIDIA RTX 4000 Ada Generation vram=19.99462890625GB ram=127.25018310546875GB cores=24 epochs=40 batch=16 imgsz=640 workers=8 data=C:\tools\connector_agent\pretrain_data images=2844
Traceback (most recent call last):
  File "run_pretrain_local.py", line 165, in <module>
  File "run_pretrain_local.py", line 154, in main
  File "src\training\compact_pretrain_pipeline.py", line 337, in train_and_save
NameError: name 'yaml_path' is not defined
[PYI-7928:ERROR] Failed to execute script 'run_pretrain_local' due to unhandled exception!
