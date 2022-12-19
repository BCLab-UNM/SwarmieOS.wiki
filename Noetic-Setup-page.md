```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt install curl # if you haven't already installed curl
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
sudo apt update
sudo apt upgrade 
sudo apt install ros-noetic-desktop-full
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
sudo apt install python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential
sudo rosdep init
rosdep update
sudo apt install ros-noetic-robot-localization ros-noetic-hector-gazebo-plugins git qtcreator libcap2-bin ros-noetic-grid-map ros-noetic-rosserial-python ros-noetic-rosserial-arduino ros-noetic-usb-cam ros-noetic-fkie-master-sync ros-noetic-fkie-master-discovery ros-noetic-joy ros-noetic-grid-map  ros-noetic-random-numbers ros-noetic-ublox ros-noetic-apriltag ros-noetic-apriltag-ros ros-noetic-ublox python3-colcon-common-extensions ipython3


# !!!!!!!!!!!!!! SKIP THIS IF ON DESKTOP !!!!!!!!!!!!!!
sudo systemctl set-default multi-user # disable starting the x server
# !!!!!!!!!!!!!! SKIP THIS IF ON DESKTOP !!!!!!!!!!!!!!

sudo apt install python-is-python3

wget https://downloads.arduino.cc/arduino-1.8.19-linux64.tar.xz
tar -xf arduino-1.8.19-linux64.tar.xz
sudo adduser $USER dialout
sudo adduser $USER video

ssh-keygen 
cat .ssh/id_rsa.pub #Add the output of this to https://github.com/settings/ssh/new and create the new key

git clone --recursive git@github.com:BCLab-UNM/SwarmieOS.git
cd SwarmieOS
colcon build --continue-on-error --symlink-install

```