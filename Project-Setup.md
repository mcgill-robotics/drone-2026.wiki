**STILL UNDER CONSTRUCTION (if any issues persist, edit the issue + fix under troubleshooting)**

## Ubuntu Setup:
### What is Ubuntu and why do we use it?
Ubuntu is a Linux distribution, a ready-to-use operating system that is built on top of the Linux kernel. For the project, we will be using Ubuntu 22.04.3 (Codenamed Jammy Jellyfish) as our main OS, for many reasons:
1. ROS2 is a library practically built to be compatible with Ubuntu.
2. Ubuntu is the most common choice when it comes to messing around with the flight stack.
3. Linux distros (distributions) are open source, meaning they can be used by anyone and are open to modifications, with excellent support.<br>

Most packages and applications we will be using for drones (such as ROS2) do not support macOS or Windows OS. Its compatibility matches with a Linux OS, which is why we decided on using Ubuntu (a specific version of Linux) as a workspace. Beforehand, an Ubuntu image was used for a virtual machine setup on each computer, but it was agreed that this is not optimal, as VMs would dedicate a specific space on a computer to run, and no one knows how much space they actually need, which requires nonstop configuration. We will be using a Docker image instead, which is much better due to it taking up space dedicated to your host operating system. This means it does not need partition reconfiguration, and everyone will share the same setups. The section below will explain how Docker works, and how prepare your own environment. Windows users will go for the ever so reliable WSL2.

## Docker (FOR MAC)
Docker is a platform that uses OS-level virtualization to deliver software in packages called containers. A container is a standard unit of software that bundles up code and all its dependencies (libraries, configuration files, specific versions of programming languages). Unlike a Virtual Machine (VM), which includes another operating system (Linux in our case), a Docker container shares the host's operating system kernel. Think of an Image as a read-only template or a "blueprint." It contains the instructions for creating a Docker container. If you want to run a web server, you download a "Web Server Image", which in our case would be an Ubuntu image. When you "run" that image, it becomes a Container (the active, running process). This makes containers much smaller, faster to start, and less "heavy" on your computer's memory. Everyone will have the same workspace installed on their laptop, which provides flexibility. Note: on the rare occasion a member uses Linux as their main OS already, this step is not needed.

### Docker installation
Start by installing Docker on your computer with [this link](https://www.docker.com/get-started/). It doesn't matter which OS you are running. Then, download [The docker file](https://drive.google.com/drive/folders/1EQ8nA4uetPNe0dPFiyfp237TbA_TUQLr?dmr=1&ec=wgc-drive-hero-goto) from the drive. This file acts as a blueprint for the virtual environment. I suggest creating a folder somewhere (Desktop, Documents, doesn't matter too much), and dropping the DockerFile in there. Next, open VScode, and navigate to that file (using cd <filenames> and ls <directory contents> if needed). <br>
<img width="1114" height="530" alt="Screenshot 2026-01-21 at 7 43 43 PM" src="https://github.com/user-attachments/assets/83b01c04-b39d-49c5-a4f3-a8147d6504e4" /><br>
````
docker build -t <name of image> .
````
Run the following line in your terminal. You HAVE to be in the directory with the Dockerfile to do this. After that, you are pretty much set. When building the image, docker will keep the blueprints, and you can literally run the container from any directory. This means you can go into your desktop folder for example and run the container. The name of the image, ie the tag, doesn't matter: it's just a label you give to your image. Once the container is built, you won't have to touch the dockerfile unless we want to add functionality to our environment (maybe gazebo). For now, in any directory, you can write this command: <br>
````
docker run -it --rm --name my_gazebo_container -v "$(pwd):/app" <name of image>
````
Remember that the main point of us doing this is to use ROS2 libraries. Once you run the container, you should see something like 
`root@1234:/app #`. You are now in your container, by typing ros2 in the command line, yo should see this:
<img width="762" height="477" alt="Screenshot 2026-01-21 at 7 51 51 PM" src="https://github.com/user-attachments/assets/a35c3adb-c603-47a5-b229-1e1238847d93" />

if you want to run another terminal of the container, use this command:
````
docker exec -it <container_name_or_id> bash
````
### For sims
As of now, for sims, using multiple applications such as gazebo or rviz2 can prove to be annoying. This is because they require direct access to your Mac's physical graphics hardware to render 3D windows, but the container is an isolated environment that lacks a built-in "bridge" to your display and GPU. so in the meantime we can work with an open source image provided by OSRF. Before, go to you docker desktop settings, and switch VirtioFS to gRPC FUSE in file sharing implementation. This prevents resource deadlocks, as VirtioFS gets confused when large files are shared. After that is set, run this command:
````
docker run -it --rm \
  -p 8080:80 \
  --shm-size=512m \-e LIBGL_ALWAYS_SOFTWARE=1 \
-e GALLIUM_DRIVER=llvmpipe \
  -v "$(pwd):/home/ubuntu/ros2_ws/src/my_project" \
  tiryoh/ros2-desktop-vnc:humble
````
The -v line is especially important, as it serves as the "bridge" between the image and your code. with this, you can access the session by typing *localhost:8080* in any web browser. 

<img width="1857" height="876" alt="Screenshot 2026-03-08 at 11 04 06 PM" src="https://github.com/user-attachments/assets/ad6423f3-dc6b-45af-99cb-8d9a15b3ea8a" />


### WSL2 (FOR WINDOWS)
In Windows, we need to install Ubuntu 22.04 (Jammy) under WSL 2. This is only possible on Windows 10 version 2004 and higher or Windows 11. To do so, open the Windows command prompt as administrator and run wsl --install. Once that's done, restart your computer and open the Terminal application (Use the search bar if you need to, I also recommend pinning it to your taskbar once it's open). Click on the "v" next to the "+" in the top bar, go to settings, and change "Default profile" to "Ubuntu" (If Ubuntu doesn't appear as a possible choice, it was not installed properly, try wsl --install again). Then, under the "Profiles" section, find your Ubuntu profile, and enable "Run this profile as Administrator". Finally, press the "+" to open your Ubuntu terminal.




# VM section (not important)
Once downloaded, we want to ideally virtualize the OS (virtualize because we will use the same architecture image), so download the live server ubuntu jammy arm64 [here](https://cdimage.ubuntu.com/releases/jammy/release/).

once the .iso file is downloaded, open UTM, and click on "Add virtual machine" -> "virtualization" -> "Linux".

<img width="450" height="510" alt="Screenshot 2025-09-16 at 2 51 32 PM" src="https://github.com/user-attachments/assets/b711ef46-fb0b-4515-9e0e-05ac4d5ab043" />

In the boot iso image section, search and insert the .iso file you just downloaded. Then, select an amount of memory and storage you want to allocate to the virtual machine. I have 8GB memory andd 64GiB storage. Then, click continue until you arrive at the summary section, where you can name your VM.

Once that is done, click save. The virtual machine should appear on your left. click on the start button, and wait. You will see what is called the GRUB boot menu. Select the "Try or install Ubuntu".

<img width="795" height="630" alt="Screenshot 2025-09-17 at 11 34 15 PM" src="https://github.com/user-attachments/assets/52f748e6-39ee-4492-8907-52c5ab217d0a" />

<img width="829" height="786" alt="Screenshot 2025-09-23 at 11 23 09 PM" src="https://github.com/user-attachments/assets/82b0f7a1-5faf-45b7-bc12-8c261b1307a9" />

You will be prompted through a bunch of settings. Do not update the installer, because we want to stay on 22.04, not 25.04. These are my settings:
- Ubuntu Server (NOT minimized), no third party drivers
- for mirror configurations, wait a bit until it fetches the ports, then continue
- use entire disk and set up this disk as an LVM group (this resizes partitions dynamically without reboot)
- no need to install openSSH (doable later)

After waiting, click on the option "reboot now".
<img width="1048" height="784" alt="Screenshot 2025-09-23 at 11 42 20 PM" src="https://github.com/user-attachments/assets/019e4642-b31e-4c97-bbd4-bcc9d9139466" />


Then, go back to UTM menu window, and go down to the CD/DVD option. Click on "clear". If we dont do this, rebooting the vm will just run the startup bootloader. Then, go back to the VM window and click on the restart vm button in the top left.

<img width="613" height="110" alt="Screenshot 2025-09-23 at 11 44 15 PM" src="https://github.com/user-attachments/assets/3da1a34c-1e81-4e06-8bc8-52b721ae5e63" />


You are now launching a live server image of Ubuntu 22.04!

<img width="777" height="459" alt="Screenshot 2025-09-23 at 11 45 09 PM" src="https://github.com/user-attachments/assets/4eb33414-ec15-4c70-942d-75948dac006e" />

However, working with CLI (Command Line Interface). So instead, we will download the GNOME desktop image. Write these commands in order.

`sudo apt install`

`sudo apt upgrade`

`sudo apt install ubuntu-gnome-desktop`

`sudo reboot`

Wait for a bit. You are now ready to work with your own Linux distro.

<img width="1452" height="794" alt="Screenshot 2025-09-24 at 12 09 52 AM" src="https://github.com/user-attachments/assets/96665181-87f6-43c6-8a6f-19b034eef6fa" />

### Windows

Download VirtualBox: Visit the [VirtualBox site](https://www.virtualbox.org/), and click on "Download". You should then be redirected to this page, where you can click "Windows Hosts" to begin the download of the VirtualBox Installer.

<img width="1010" height="283" alt="image" src="https://github.com/user-attachments/assets/c607ca4e-f32f-41b3-9446-7e57bb413ae6" />

<img width="683" height="322" alt="image" src="https://github.com/user-attachments/assets/1540b1e1-80d2-4dbb-9693-da093981e88f" />

Install VirtualBox: Once the download is complete, launch the installer and follow the instructions provided by the wizard.

<img width="417" height="328" alt="image" src="https://github.com/user-attachments/assets/56448ec7-5405-4457-bdb3-b68de177edfd" />

Download Ubuntu ISO: Download the [Ubuntu 22.04](https://releases.ubuntu.com/jammy) from the Ubuntu Site.

<img width="517" height="326" alt="image" src="https://github.com/user-attachments/assets/1f48ef9a-7f68-4936-85d7-1e34f2b3206e" />

Create a New Virtual Machine (VM): Once everything is done installing, open up VirtualBox and click on the "New" button to begin configuring your VM.

<img width="581" height="336" alt="image" src="https://github.com/user-attachments/assets/b3609b10-f641-4a4b-b51d-c5442ccb89c7" />

We should then be sent to this menu, and select the following:
* **OS:** Linux
* **OS Distribution:** Ubuntu
* **OS Version:** Ubuntu 22.04 Jammy Jellyfish

<img width="445" height="319" alt="image" src="https://github.com/user-attachments/assets/1889ea90-b46f-421c-a093-bd1a9d460bf5" />

Configure VM:

Name and ISO: Add an ISO File in the "ISO Image" input, and give your VM a name.

<img width="501" height="357" alt="image" src="https://github.com/user-attachments/assets/249c8c13-35fe-4d80-a260-1528abdfb42f" />

Credentials: Change the default credentials, as if you don't Ubuntu will create a default account without sudo permissions.

<img width="499" height="356" alt="image" src="https://github.com/user-attachments/assets/afaa4fd2-c217-41f2-8f9e-51d0eaec0a32" />

Hardware Allocation: Allocate as much memory as possible, as well as some CPU cores for your VM.

<img width="431" height="307" alt="image" src="https://github.com/user-attachments/assets/5a7616e6-f01a-46d4-b870-f97e561bbb6e" />

Storage: Allocate approximately 35GB of storage for your VM to use, then click "Finish".

<img width="446" height="317" alt="image" src="https://github.com/user-attachments/assets/beb5e824-12f6-4725-8d98-34cd9c00ce44" />

Network Settings: Go to Settings > Network, and change the adapter to “Bridged Adapter” to allow the VM to communicate with your local network.

<img width="594" height="371" alt="image" src="https://github.com/user-attachments/assets/21836476-e00a-4916-ad4a-324921d2fb49" />

Start the VM: Now that everything is set up, you can select and start your VM. If everything's working as intended, then it should look like this!

<img width="558" height="392" alt="image" src="https://github.com/user-attachments/assets/01d082b3-48ff-4a13-a391-1e89eceea209" />

Test Connectivity: Click on the dotted-grid button in the bottom-left to open the "App Drawer". Search for the terminal and run ping google.com to test your connectivity. If you get a response, then it works!

<img width="495" height="319" alt="image" src="https://github.com/user-attachments/assets/457500f4-a140-42cb-ba7b-10837c77d998" />



# ROS2 installation
Next would be the ros2 installation. For that, its just easier to go through the installation guide here:
https://docs.ros.org/en/humble/index.html

We are using ros2 Humble Hawksbill because its the most stable version of ros2, without many dependency issues as newer versions, all while still providing LTS (Long Term Support).

# troubleshooting