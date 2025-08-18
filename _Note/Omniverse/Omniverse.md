Maximum Path Length Limitation
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force

pip cache purge
conda clean --all

### Neus
- Python 3.8
- torch from 1.11.0 to 1.13.0 (cuda11.7)

in models/dataset.py (插入至 line 118 and 119)
```
    self.images = self.images.to(self.device)
    self.masks = self.masks.to(self.device)
```
127行移除.cpu()
```
return torch.cat([rays_o, rays_v, color, mask[:, :1]], dim=-1).cuda()
```
dtu_scan114為demo之佛像

### Omnirverse
- SphereLight
    - Shaping   # 控制光源
        ```
        cone:angle      180
        cone:softness   5
        ```

### Done List
- Isaac Lab 2.1:
    - Pip installation using Miniconda virtual environment. 
    - Using Isaac Lab to train a robot dog through reinforcement learning.
    - List available environments.
- Isaac Sim 4.5.0:
    - Physics, light and gravity control.
    - Installing ROS 2 Humble on Windows x WSL (Ubuntu 22.04).
    - Enabling the ROS bridge extension to control Turtlebot.
    - Driving TurtleBot via building action graph and ROS 2 messages.
    - Installing Nav2 for occupancy map generator extension.
    - Building Occupancy Map for navigation.
    - Using RViz2 + ROS2 to navigate a NOVA Carter robot.
    - Using RViz2 + ROS2 to navigate multiple NOVA Carter robot.
    - Navigate above robots in Warehouse, Hospital and Office Environment.
- Neus for 3D small object scanning:
    - Training a model for reconstruct 3D objects.