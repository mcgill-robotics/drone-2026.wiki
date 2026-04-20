## Debug
- Make sure telem port is correct/has mavros. you can set telem on QGroundControl
- Run ```screen /dev/ttyTHS1 921600``` to check dev port for activity, then run ```sudo lsof /dev/ttyTHS1```, then kill (kill PID) screen process. This is to prevent the screening from taking ressources.

ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGvl3QOcb6iepy8lpqUZbSNwZwT95cSciWnVu5AfJO0s tvuong11@mimi.cs.mcgill.ca

## Run
- `ros2 launch mavros px4.launch fcu_url:=serial:///dev/ttyTHS1:921600`
- `ros2 run plotjuggler plotjuggler`
- ```on a separate terminal, you can run other processes ```


<img width="669" height="420" alt="image" src="https://github.com/user-attachments/assets/c3fc05e0-8c3e-41cb-9518-e11b85663106" />


## odometry
<img width="355" height="473" alt="image" src="https://github.com/user-attachments/assets/0c856796-fb8f-4388-a3fa-5c19bdf98a29" />


## pose
<img width="367" height="472" alt="image" src="https://github.com/user-attachments/assets/66b0c99f-2c9e-4b69-bf72-42d120ff7644" />


## velocity body
<img width="367" height="472" alt="image" src="https://github.com/user-attachments/assets/1ad23216-1822-40b2-81e4-5e9508cec106" />


## velocity local
<img width="367" height="472" alt="image" src="https://github.com/user-attachments/assets/14e05dfd-213d-4656-a0bb-342cd82f6a6a" />

## acceleration
<img width="367" height="472" alt="image" src="https://github.com/user-attachments/assets/df5110bf-5522-4878-968b-b13ba0b4833b" />

## Altitude
<img width="364" height="142" alt="image" src="https://github.com/user-attachments/assets/fb9202a4-df08-4159-97f4-5d11704292d6" />

## GPS raw
<img width="364" height="363" alt="image" src="https://github.com/user-attachments/assets/a159c53d-fbf2-460c-8f7a-408f358216dd" />

### GPS topics
<img width="613" height="91" alt="image" src="https://github.com/user-attachments/assets/4506f6d7-b05f-439b-b98a-20f277e2c10b" />

## RTK
<img width="356" height="473" alt="image" src="https://github.com/user-attachments/assets/407450ec-dabe-43b3-b93d-75d1d2254343" />

## Isaac ROS Documentation
Backported new nvblox to Isaac ROS 3.2 ABI
- Conceptually, we spin up isaac_ros in a docker container, inside which nvblox runs

## Topic Message Types
<img width="976" height="1091" alt="Screenshot from 2026-04-15 19-13-44" src="https://github.com/user-attachments/assets/312e349e-5bdf-40cb-af36-3e8e2c32410b" />
<img width="976" height="1091" alt="Screenshot from 2026-04-15 19-13-50" src="https://github.com/user-attachments/assets/b8d16c59-3ac5-4662-bebd-ac0818285561" />
<img width="976" height="1091" alt="Screenshot from 2026-04-15 19-14-14" src="https://github.com/user-attachments/assets/469b8b39-ebe3-48bc-9ad8-0329a4b1db9f" />
<img width="976" height="1091" alt="Screenshot from 2026-04-15 19-14-25" src="https://github.com/user-attachments/assets/e655d9a4-affd-4c71-b049-70aa4ecd4585" />
<img width="976" height="1091" alt="Screenshot from 2026-04-15 19-14-33" src="https://github.com/user-attachments/assets/028ea50d-73e4-44e7-b1d9-8d8dc85e093f" />
<img width="976" height="1091" alt="Screenshot from 2026-04-15 19-14-36" src="https://github.com/user-attachments/assets/db33984d-6730-4d0c-8011-a3128a245d13" />

