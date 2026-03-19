Training error: 'NoneType' object has no attribute 'write'
Traceback (most recent call last):
  File "ultralytics\data\dataset.py", line 168, in get_labels
    cache, exists = load_dataset_cache_file(cache_path), True  # attempt to load a *.cache file
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "ultralytics\data\utils.py", line 798, in load_dataset_cache_file
    cache = np.load(str(path), allow_pickle=True).item()  # load dict
            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "numpy\lib\npyio.py", line 427, in load
FileNotFoundError: [Errno 2] No such file or directory: 'C:\\tools\\connector_agent\\training_data\\labels\\image_source.cache'