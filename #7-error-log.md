Microsoft Windows [Version 10.0.26100.5074]
(c) Microsoft Corporation. All rights reserved.

C:\Users\sdnuser03>cd ..

C:\Users>cd ..

C:\>cd C:\tools\connector_agent

C:\tools\connector_agent>connector_pretrain.exe --epochs=40 --batch=16
[run_pretrain] profile device=0 gpu=NVIDIA RTX 4000 Ada Generation vram=19.99462890625GB ram=127.25018310546875GB cores=24 epochs=40 batch=16 imgsz=640 workers=8 data=C:\tools\connector_agent\pretrain_data images=2844

A module that was compiled using NumPy 1.x cannot be run in
NumPy 2.4.3 as it may crash. To support both 1.x and 2.x
versions of NumPy, modules must be compiled with NumPy 2.0.
Some module may need to rebuild instead e.g. with 'pybind11>=2.12'.

If you are a user of the module, the easiest solution will be to
downgrade to 'numpy<2' or try to upgrade the affected module.
We expect that some modules will need time to support NumPy 2.

Traceback (most recent call last):  File "run_pretrain_local.py", line 159, in <module>
  File "run_pretrain_local.py", line 148, in main
  File "src\training\compact_pretrain_pipeline.py", line 317, in train_and_save
  File "ultralytics\__init__.py", line 38, in __getattr__
    return getattr(importlib.import_module("ultralytics.models"), name)
  File "importlib\__init__.py", line 126, in import_module
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\models\__init__.py", line 3, in <module>
    from .fastsam import FastSAM
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\models\fastsam\__init__.py", line 3, in <module>
    from .model import FastSAM
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\models\fastsam\model.py", line 8, in <module>
    from ultralytics.engine.model import Model
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\engine\model.py", line 14, in <module>
    from ultralytics.engine.results import Results
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\engine\results.py", line 18, in <module>
    from ultralytics.data.augment import LetterBox
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\data\__init__.py", line 3, in <module>
    from .base import BaseDataset
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\data\base.py", line 18, in <module>
    from ultralytics.data.utils import FORMATS_HELP_MSG, HELP_URL, IMG_FORMATS, check_file_speeds
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\data\utils.py", line 20, in <module>
    from ultralytics.nn.autobackend import check_class_names
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\nn\__init__.py", line 3, in <module>
    from .tasks import (
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\nn\tasks.py", line 13, in <module>
    from ultralytics.nn.autobackend import check_class_names
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\nn\autobackend.py", line 85, in <module>
    class AutoBackend(nn.Module):
  File "ultralytics\nn\autobackend.py", line 162, in AutoBackend
    device: torch.device = torch.device("cpu"),
ultralytics\nn\autobackend.py:162: UserWarning: Failed to initialize NumPy: _ARRAY_API not found (Triggered internally at ..\torch\csrc\utils\tensor_numpy.cpp:84.)
  device: torch.device = torch.device("cpu"),
Traceback (most recent call last):
  File "run_pretrain_local.py", line 159, in <module>
  File "run_pretrain_local.py", line 148, in main
  File "src\training\compact_pretrain_pipeline.py", line 317, in train_and_save
  File "ultralytics\__init__.py", line 38, in __getattr__
  File "importlib\__init__.py", line 126, in import_module
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\models\__init__.py", line 6, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\models\sam\__init__.py", line 3, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\models\sam\model.py", line 24, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\models\sam\predict.py", line 40, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "ultralytics\models\sam\sam3\geometry_encoders.py", line 7, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "torchvision\__init__.py", line 6, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "torchvision\models\__init__.py", line 2, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "torchvision\models\convnext.py", line 8, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "torchvision\ops\__init__.py", line 23, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "torchvision\ops\poolers.py", line 10, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "torchvision\ops\roi_align.py", line 4, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "torch\_dynamo\__init__.py", line 2, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "torch\_dynamo\convert_frame.py", line 40, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "torch\_dynamo\trace_rules.py", line 50, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "torch\_dynamo\variables\__init__.py", line 4, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "torch\_dynamo\variables\builtin.py", line 25, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "torch\_dynamo\guards.py", line 57, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "torch\_dynamo\eval_frame.py", line 32, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "torch\utils\checkpoint.py", line 25, in <module>
ModuleNotFoundError: No module named 'torch.testing._internal'
[PYI-36348:ERROR] Failed to execute script 'run_pretrain_local' due to unhandled exception!
