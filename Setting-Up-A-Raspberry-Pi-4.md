# Requirements
- Raspberry Pi Running Raspberry Pi OS (Raspbian) or Ubuntu 18.04 (using full 64 bit versions).

# Python Environment
The raspi system python is not always the most user friendly if any packages are not available pre-compiled, so using an alternative environment is recommended.
We recommend miniconda (https://docs.conda.io/en/latest/miniconda.html) or Miniforge (https://github.com/conda-forge/miniforge) as the base environment for minimal effort. However any modern python install (py>3.7) should work.

https://pythonspeed.com/articles/conda-vs-pip/

## Miniforge/Miniconda
Miniforge3 is great lightweight option to get a new python environment up and running that will not interfere with the system one. You can download this from here https://github.com/conda-forge/miniforge#download and then install follow instructions.
For the raspi install it should look something like:

```
wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh
```

## Install OpenHSI
### via conda
Create and new environment and install OpenHSI (including python dependancies and 6SV, except for cameras). You can change python version as required as well.

    conda create -n openhsi python=3.8 openhsi

or using environment.yml in the main repo

    conda env create -f environment.yml

### via pip (if using alternative enviroment)
Note if using raspi system python, some dependencies need to be installed using `apt install python-opencv` etc.

    pip install -e .

#### Install 6SV (only needed for pip install)

    git clone https://github.com/robintw/6S.git
    cd 6S
    cmake -D CMAKE_INSTALL_PREFIX=/usr/local .


## Install LUCIDVISION SDK (Sydney Photonics/Robonation OpenHSI)
The Robonation OpenHSI uses the detector from Lucid Vision systems. The full SDK is required to use the sensor with the OpenHSI libary. This can be acquired from https://thinklucid.com/downloads-hub/.

To ensure optimal performance you need to make sure your GigE link is setup for jumbo packets.

On Ubuntu system this can be done using (you may want to set this up to occur on startup):
    
    sudo ip link set eth0 mtu 9000

On a Pi4, using Raspberry Pi OS, some additional effort is required.

    https://support.thinklucid.com/knowledgebase/jumbo-frames-on-raspberry-pi/




