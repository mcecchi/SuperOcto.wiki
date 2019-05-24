```
#
# Setup OctoPrint
#
cd ~
sudo apt-get update
sudo apt-get install git python python-pip python-dev python-setuptools python-virtualenv git libyaml-dev build-essential
git clone https://github.com/foosel/OctoPrint.git
cd OctoPrint
virtualenv venv
source venv/bin/activate
pip install --upgrade pip
pip install -e .[develop,plugins]
#
# Virtual printer fix for ambient temp
# I'm waiting Gina Häußge official implementation
# (see https://github.com/foosel/OctoPrint/pull/2087)
#
cd ~
git clone https://github.com/mcecchi/SuperOcto.git
cp ~/SuperOcto/virtual_printer/* ~/OctoPrint/src/octoprint/plugins/virtual_printer
#
# Setup Kivy
#
sudo apt-get install libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev libsdl2-ttf-dev \
   pkg-config libgl1-mesa-dev libgles2-mesa-dev \
   python-setuptools libgstreamer1.0-dev git-core \
   gstreamer1.0-plugins-{bad,base,good,ugly} \
   gstreamer1.0-{omx,alsa} python-dev libmtdev-dev \
   xclip
sudo pip install -U Cython==0.25.2
sudo pip install git+https://github.com/kivy/kivy.git@master
# Do extensive test for examples in /usr/local/share/kivy-examples
#
# Setup SuperOcto
#
cd ~
git clone https://github.com/mcecchi/SuperOcto.git
cd ~/SuperOcto
git checkout devel
#
# Setup Meta-Reader
#
cd ~/SuperOcto/Meta-Reader
octoprint dev plugin:install
# Test Meta-Reader
#
# Setup OctoPrint-FirmwareUpdater
#
cd ~/SuperOcto/OctoPrint-FirmwareUpdater
octoprint dev plugin:install
# Test OctoPrint-FirmwareUpdater
#
# Setup OctoPrint-Netconnectd
#
cd ~/SuperOcto/OctoPrint-Netconnectd
octoprint dev plugin:install
# Test OctoPrint-Netconnectd
#
# Setup RoboLCD
#
pip install Image
cd ~/SuperOcto/RoboLCD
octoprint dev plugin:install
# Test RoboLCD
```