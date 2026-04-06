Enter epochs [40]: 40
Enter batch [16]: 16

[1/1] Launching local pretrain EXE with --epochs 40 --batch 16...
OpenCV bindings requires "numpy" package.
Install it via command:
    pip install numpy
Traceback (most recent call last):
  File "numpy\_core\__init__.py", line 24, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "numpy\_core\multiarray.py", line 11, in <module>
ModuleNotFoundError: No module named 'numpy._core._exceptions'

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "run_pretrain_local.py", line 19, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "src\training\compact_pretrain_pipeline.py", line 15, in <module>
  File "C:\Users\SDNUSE~1\AppData\Local\Temp\_MEI331002\cv2\__init__.py", line 11, in <module>
    import numpy
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "numpy\__init__.py", line 125, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "numpy\__config__.py", line 4, in <module>
  File "PyInstaller\loader\pyimod02_importers.py", line 378, in exec_module
  File "numpy\_core\__init__.py", line 85, in <module>
ImportError:

IMPORTANT: PLEASE READ THIS FOR ADVICE ON HOW TO SOLVE THIS ISSUE!

Importing the numpy C-extensions failed. This error can happen for
many reasons, often due to issues with your setup or how NumPy was
installed.

We have compiled some common reasons and troubleshooting tips at:

    https://numpy.org/devdocs/user/troubleshooting-importerror.html

Please note and check the following:

  * The Python version is: Python 3.11 from "\\107.100.74.74\public$\1. Minjoon01.kim [AssyInsp] AI Pro\connector-agent-pretrain\connector_pretrain.exe"
  * The NumPy version is: "2.4.3"

and make sure that they are the versions you expect.

Please carefully study the information and documentation linked above.
This is unlikely to be a NumPy issue but will be caused by a bad install
or environment on your machine.

Original error was: No module named 'numpy._core._exceptions'

[PYI-33628:ERROR] Failed to execute script 'run_pretrain_local' due to unhandled exception!

Pretrain finished. Press any key to close.