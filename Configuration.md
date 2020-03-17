
Running Additional Datasets
---------------------------

1.  Make a directory that will hold your data:

.. code-block:: shell

   mkdir ../data

2.  Copy the config.yaml file to the new directory:

.. code-block:: shell

   cp config.yaml ../data
   
3.  Edit the config.yaml file (using any editor) and modify the file location parameters:

.. code-block:: shell

    data:
      root_folder: [insert folder location of install]
      
      # recordings filename (must be a binary file), details about the recordings
      # are specified in the recordings section
      recordings: [insert binary filename]
      
      # channel geometry filename , supports txt (one x, y pair per line,
      # separated by spaces) or a npy file with shape (n_channels, 2),
      # where every row contains a x, y pair. see yass.geometry.parse for details
      geometry: [insert name of geometry text file]

4.  Edit the config.yaml file (using any editor) and modify the recording parameters:

.. code-block:: shell

    recordings:
      # precision of the recording – must be a valid numpy dtype
      dtype: int16 [only int16 is supported currently]
      
      # recording rate (in Hz)
      sampling_rate: [sampling rate] 
      
      # number of channels
      n_channels: [number of channels]
      
      # channels spatial radius to consider them neighbors, see
      # yass.geometry.find_channel_neighbors for details
      spatial_radius: [distance between channels + 10]
      
      # temporal length of waveforms in ms. It must capture
      # the full shape of waveforms but longer means slower
      spike_size_ms: 3 [3ms is default]
      
      # chunks to run clustering on (in seconds)
      # leave blank to run clustering on entire dataset [not recommended]
      clustering_chunk: [0, 300]  # default clustering is run on first 5mins of data
      
      # chunks to run final deconv on (in seconds)
      # leave blank to run it on full
      final_deconv_chunk:         # default leave blank


5.  Modify GPU and CPU processing parameters as required (contact yass developers for additional assistance):

.. code-block:: shell

    resources:
      # CPU multi-processing flag: 1 = use multiple cores
      multi_processing: 1
      
      # Number of CPU cores to use; recommended to set to # of physical cores available on CPU
      n_processors: 16
      
      # Length of processing chunks; if memory issues arise, decrease value
      n_sec_chunk: 10
      
      # number of GPUs to use [multi-gpu options being currently implemented]
      n_gpu_processors: 1
      
      # n_sec_chunk for gpu detection; if memory issues arise, decrease value
      n_sec_chunk_gpu_detect: 0.5
      
      # n_sec_chunk for gpu deconvolution; if memory issues arise, decrease value
      n_sec_chunk_gpu_deconv: 5
