## Introduction

YASS relies on two neural networks (NNs) for detection and denoising.  The default config.yaml file relies on  NNs previously trained on a specific hexagonal layout containing 7 channels of data (centre channel + 6 neighbouring channels in a hexagonal layout) and an acquisition rate of 20,000Hz.  The default NNs can be found in the yass assets directories.

`yass/src/yass/assets/nn_models/detect.pt`

`yass/src/yass/assets/nn_models/denoise.pt`

## Retraining Neural Networks

We found that the default NNs can do relative well on most datasets that can be fit to this layout (e.g. have an approximately hexagonal pattern), in many cases the default NNs will not run on novel layouts.  Additionally, retraining the NNs on your data and neuron templates could yield and improvement in unit quality.  

For these cases we provide an automated method for retraining the NNs using novel data and geometries.  During retraining YASS will perform a number of basic clustering steps including: "threshold-based" event detection and clustering of the largest amplitude neurons in your dataset.  It will then use these neuron templates in a  model to generate sufficient data to train the NNs.  The YASS NNs can be retrained using the following command:

`yass train config.yaml`

YASS will generate new NN files and will automatically contine running the entire dataset using the updated NNs. The location of the retrained NNs is here:

`tmp/nn_train/`



