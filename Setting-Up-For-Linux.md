# Requirements
- Raspberry Pi Running Raspberry Pi OS (Raspbian) or Ubuntu 18.04 (using full 64 bit versions).
- Ubuntu system

# 1. Python Environment
The system python (on raspi in particular) is not always the most user friendly if any packages are not available pre-compiled, so using an alternative environment is recommended.
A good way to get a independent python environment is using `pyenv`. Of course any modern python install (py>3.7) should work.

To install pyenv you can use the following commands:

```bash
sudo apt-get update; sudo apt-get install make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev

curl https://pyenv.run | bash

echo 'export PATH="$HOME/.pyenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(pyenv init -)"' >> ~/.bashrc
echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bashrc
echo "export PYENV_VIRTUALENV_DISABLE_PROMPT=1" >>~/.bashrc

source ~/.bashrc
```

With pyenv ready, you can easily install essential any version of python, from a vanilla cpython too miniforge oy pypy.
For open OpenHSI, Miniforge is a good option as the base environment for minimal effort. You can also get it without pyenv if you prefer at https://github.com/conda-forge/miniforge. 

https://pythonspeed.com/articles/conda-vs-pip/ - some notes on conda vs pip.

## Miniforge with pyenv

```bash
pyenv install miniforge3
```
And then use conda later.

## cpython with pyenv
```bash
pyenv install 3.8.12
```
And the use pip later. 

### Miniforge - Manual
Miniforge3 is great lightweight option to get a new python environment up and running that will not interfere with the system one. You can download this from here https://github.com/conda-forge/miniforge#download and then install follow instructions.

```bash
wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh
```

# 2. Install OpenHSI
### via conda
Create and new environment and install OpenHSI (including python dependancies and 6SV, except for cameras). You can change python version as required as well.
```bash
pyenv activate miniforge3
conda create -n openhsi python=3.8 openhsi
conda activate openhsi
```

or using environment.yml in the main repo
```bash
conda env create -f environment.yml
```

### via pip
Note if using raspi system python, some dependencies need to be installed using `apt install python-opencv` etc.
```bash
pyenv virtualenv 3.8.12 openhsi
pyenv activate openhsi
pip install openhsi
```

#### Install 6SV (only needed for pip install)
```bash
git clone https://github.com/robintw/6S.git
cd 6S
cmake -D CMAKE_INSTALL_PREFIX=/usr/local .
```

# 3. Install Camera SDK
## Install LUCIDVISION SDK (Sydney Photonics/Robonation OpenHSI)

The Robonation OpenHSI uses the detector from Lucid Vision systems. The full SDK is required to use the sensor with the OpenHSI libary. This can be acquired from https://thinklucid.com/downloads-hub/.

To install, unzip installer, i.e:
```bash
tar -xf  ArenaSDK_<version>_Linux_<platform>.tar.gz
```

And run this installer.
```bash
cd ArenaSDK_Linux_<platform>
sudo sh Arena_SDK_<platform>.conf
```

> Note you must keep the SDK files in the same location you ran this command, or re-run the conf script. No files are copied or moved.

And install the python library (this is the same on conda based or pip based python env):
```bash
pip install arena_api-<version>-py3-none-any.whl --no-dependencies
```

### Enable Jumbo Packets
To ensure optimal performance you need to make sure your GigE link is setup for jumbo packets.

On Ubuntu system this can be done using (you may want to set this up to occur on startup):
    
    sudo ip link set eth0 mtu 9000

Note `eth0` should be the adapter name the camera is connected to.

#### On a Pi4
Using Raspberry Pi OS, some additional effort is required.
[ https://support.thinklucid.com/knowledgebase/jumbo-frames-on-raspberry-pi/]( https://support.thinklucid.com/knowledgebase/jumbo-frames-on-raspberry-pi/)

## Install Spinnaker SDK (FLIR based OpenHSI)
Download and install the Spinnaker SDK and python wheel. - https://www.flir.com.au/products/spinnaker-sdk/

> On an Intel/Amd, you want amd64/x86_64 version on raspi you want aarch64 or arm64.

The 20.04 version has the follow dependancies:
```bash
sudo apt install libusb-1.0-0 libavcodec58 libavformat58 libswscale5 libswresample3 libavutil56 qt5-default
```

and then installing via and following prompts.
```bash
sudo sh install_spinnaker.sh
pip install --no-deps spinnaker_python-<your needed version>.whl
```
### On Raspi
You will need to install Spinnaker however you'll find that spinview-qt will not install because it is missing a dependency which we actually don't ned (unless you want to use the GUI called SpinView, you probably do). 
```bash
sudo apt install qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools
``` 
If you don't want qt, follow the hacks found in https://askubuntu.com/questions/1335184/qt5-default-not-in-ubuntu-21-04. You extract the offending package, changed a line stating the dependency, then repackaged the files.

More information on getting the FLIR SDK on a Raspberry Pi and Jetson is here https://www.flir.com.au/support-center/iis/machine-vision/application-note/using-spinnaker-on-arm-and-embedded-systems/

## Install Ximea SDK (Ximea based OpenHSI)




