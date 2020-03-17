## YASS - Installation Instructions For Linux (Ubuntu 18.04)
--------------------------------------------------

The instructions below are for installing YASS on Ubuntu.  We strongly recommend using anaconda environment manager. 

Installing the master branch:

1.1 [Optional] Download anaconda environment manager (recommended):

https://www.anaconda.com/distribution/


1.2 [Optional] Create a conda environment to run yass using python 3.7 (recommended):

.. code-block:: shell

    conda create -n yass python=3.7


1.3 [Optional] Activate conda environment (recommended):

.. code-block:: shell

    source activate yass


2.  Clone the master repository:

.. code-block:: shell

    git clone https://github.com/paninski-lab/yass


3.  Change directory:

.. code-block:: shell

    cd yass
    
4.  Pip install the python code with dependencies:

.. code-block:: shell

   pip install -e .


5.  Pip install pytorch master [Note conda is now used instead of pip]:

.. code-block:: shell

   conda install pytorch

   
6.  Compile cuda code using default gcc [Note updated CUDA code in Mar/2020]:
   
.. code-block:: shell

   /src/gpu_bspline_interp/python setup.py install --force
   /src/gpu_rowshift/python setup.py install --force


Common installation issues involve incompatible gcc versions for pytorch installation and for
cuda code.  We recommend using gcc 5 and pytorch 1.10 as they have been tested.

   
Running Default Test
-------------------

Yass comes with a small neurophysiology recording data file (60 second; 10 channels) for testing the install. To run
this test:

1.  Change directory to main directory of dataset:

.. code-block:: shell

   cd samples/10chan
   
2.  Run test using default configuration:

.. code-block:: shell

   yass sort config.yaml
      
If yass runs successfully, several files will be generated in your root directory.

.. code-block:: shell
   
    ├── data.bin
    ├── config.yaml
    ├── geom.txt
    ├── tmp
    │   ├── block_1
    │   ├── block_2
    │   ├── final_deconv
    │   ├── spike_train.npy
    │   ├── templates.npy
    │   └── yass.log

The spike_train.npy file is a 2-column python numpy array containing spiketimes (first column)
and cluster/neuron ids (second column)

The templates.npy file is a python numpy array containing the neuron templates shapes.

