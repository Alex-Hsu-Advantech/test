# WSL 開發筆記
```
wsl -l -v                   # 查看自己安裝的版本
wsl --list --online
wsl --install Ubuntu-22.04  # 安裝 22.04 LTS
wsl -d Ubuntu 22.04 LTS     # 執行 22.04 LTS
wsl --set-default Ubuntu-22.04
wsl --unregister Ubuntu
```
# ROS 2 + NAV 2 開發
```
source /opt/ros/humble/setup.bash   # 每次執行ros2之前都要先跑一次source

sudo apt install ros-humble-navigation2
sudo apt install ros-humble-nav2-bringup

source /home/user/IsaacSim-ros_workspaces/humble_ws/install/setup.bash  # source到workspace
```
- 記得要clear cache，不然可能會打不開

# VIM
- 跳到 2203 行: ```2203gg```
- 切換到右視窗，Ctrl+W+右箭頭
- 切換到左視窗，Ctrl+W+左箭頭
- 搜尋 ABC 字串，/ABC