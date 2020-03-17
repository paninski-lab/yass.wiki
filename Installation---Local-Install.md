## YASS - Installation Instructions For Linux (Ubuntu 18.04)

The instructions below are for installing YASS on Ubuntu.  We strongly recommend using anaconda environment manager. Windows and Mac installations should be possible in principle, please contact us if you are dependent on such operating systems and are running into installation issues.

### Installing NVIDIA driver and Toolkit:

YASS was tested with NVIDIA 410+ drivers and Toolkit 10.0+, but may work with other versions of the driver and toolkit.  If you have not previously installed NVIDIA video drivers, we strongly recommend getting assistance from your IT support as updating or upgrading your video driver as it may corrupt your Ubuntu installation.

1. Install NVIDIA 410+ from NVIDIA:  [https://www.nvidia.com/Download/index.aspx](https://www.nvidia.com/Download/index.aspx)

2. Install Toolkit:  [https://developer.nvidia.com/cuda-downloads](https://developer.nvidia.com/cuda-downloads)

3. [Optional]: some toolkit installations require additional referencing to the cuda-toolkit. These lines can be run at the command line with CUDA_TOOLKIT_NAME replaced by your cuda toolkit version (or if you have installed the toolkit somewhere else, e.g. /home/user/CUDA_TOOLKIT_NAME/):

    `export PATH=/usr/local/CUDA_TOOLKIT_NAME/bin:${PATH}`

    `export LD_LIBRARY_PATH=/usr/local/CUDA_TOOLKIT_NAME/lib64:$LD_LIBRARY_PATH`

    `export CUDA_HOME=/usr/local/CUDA_TOOLKIT_NAME`


### Installing Anaconda and creating YASS environment:

1. [Optional] Download anaconda environment manager (recommended): https://www.anaconda.com/distribution/


2. [Optional] Create a conda environment to run yass using python 3.7 (recommended):

    `    conda create -n yass python=3.7`


3. [Optional] Activate conda environment (recommended):

    `    source activate yass`


### Cloning and installing YASS python and cuda:

4. Clone YASS repository:

    git clone https://github.com/paninski-lab/yass


5. Install YASS dependencies:

    `    cd yass`
    
    `   pip install -e .`


5.  Install pytorch master branch from conda:

    `   conda install pytorch`

   
6.  Compile cuda code using default gcc [Note updated CUDA code in Mar/2020]:

    `   python src/gpu_bspline_interp/setup.py install --force`

    `   python src/gpu_rowshift/setup.py install --force`


Some installation issues may arise if different gcc versions were used for pytorch installation and for
cuda code.  

 
