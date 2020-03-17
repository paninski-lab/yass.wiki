## YASS Introduction

Yass is an open source, automated spike sorting software developed as a platform for sorting high-firing rate, high-collision, large-spatial extent spikes. It requires NVIDIA GPUs and SSDs and has been extensively tested in the linux operating system.  

The YASS manuscript is available on Biorxiv (and is currently in submission):  [https://www.biorxiv.org/](https://www.biorxiv.org/)

Please feel free to send feedback or bug reports.

## YASS Resources

Yass depends on GPU-based algorithms at multiple stages of processing.  Accordingly, we currently do not support CPU-only hardware configurations (please see the list of hardware recommendations below).

We recommend using either the AWS services ([Installation AWS](https://github.com/paninski-lab/yass/wiki/Installation---AWS)) or using a workstation with a minimum of 32GB of CPU-RAM, and a GPU with at least 8GB of GPU-RAM. Workstations with several CPU-cores can speed up processing at several stages ~linearly with the # of cores (see config.yaml file).  In addition, yass undergoes many IO operations and we strongly recommend using solid-state-drives (SSDs) with at least 5-6 times of free space compared to the size of the dataset.  

## YASS Installation

YASS can be run on AWS services (see [Installation AWS](https://github.com/paninski-lab/yass/wiki/Installation---AWS)) or installed and run on a local workstation (see [Installation Local](https://github.com/paninski-lab/yass/wiki/Installation-Local)).

## YASS Config file parameters

There are several user configurable parameters in the config.yaml file that must be changed for each run.  

## YASS GUI




