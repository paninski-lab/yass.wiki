## YASS - GUI - Local Install

A basic GUI is available to guide in the setup and running of YASS. 

1. To access the GUI after installing YASS on a location machine (where xserver is available), simply type:

`yass gui`

to bring up the interface. 

2. Use the YASS GUI Menu to load a config.yaml file.  We recommend copying the default config.yaml file provided (see [config.yaml](https://github.com/paninski-lab/yass/blob/master/samples/10chan/config.yaml)) to your data directory and renaming your binary file "data.bin" and your 2-column geometry file "geom.txt". Alternatively, the default config.yaml file can be loaded and edited in the window.

[[images/yass_gui.png | width=30]]

3. The GUI allows for the modification of sampling rate, # of channels and neighbouring (local) channels during clustering steps. Once these values are correct, the **`Update config `** button should be pressed to reload the geometry and voltage windows.  Voltage traces in particular should appear correct once the metadata is correctly inserted.

4. YASS can be run from using the **`Run YASS`** button. 

5. The YASS neural networks (NNs) can also be retrained using the **`NN retrain`** button. 
