# Ubuntu Setup:

## Windows Setup

1. **Download VirtualBox:** Visit the [VirtualBox site](https://www.virtualbox.org/), and click on **"Download"**. You should then be redirected to this page, where you can click **"Windows Hosts"** to begin the download of the VirtualBox Installer.

<img width="1010" height="283" alt="image" src="https://github.com/user-attachments/assets/543b5cde-520b-4122-88ce-0061529220dc" />

You should then be redirected to this page, where you can click "Windows Hosts" to begin the download of the VirtualBox Installer.
<img width="683" height="322" alt="image" src="https://github.com/user-attachments/assets/f346f1e1-84c0-4b2f-bcfd-4cc0e7c0928f" />

2. **Install VirtualBox:** Once the download is complete, launch the installer and follow the instructions provided by the wizard.
<img width="417" height="328" alt="image" src="https://github.com/user-attachments/assets/9c1eca2f-5264-49ae-bebe-f88a888d73b0" />

3. **Download Ubuntu ISO:** Download the [Ubuntu 22.04](https://releases.ubuntu.com/jammy) from the Ubuntu Site.
<img width="517" height="326" alt="image" src="https://github.com/user-attachments/assets/5de42dc8-6270-4b75-9247-852889744d68" />

4. **Create a New Virtual Machine (VM):** Once everything is done installing, open up VirtualBox and click on the **"New"** button to begin configuring your VM.
    
<img width="581" height="336" alt="image" src="https://github.com/user-attachments/assets/6e2633b3-4991-440a-a433-3b433fafd171" />

    We should then be sent to this menu, and select the following:
    * **OS:** Linux
    * **OS Distribution:** Ubuntu
    * **OS Version:** Ubuntu 22.04 Jammy Jellyfish
    
<img width="445" height="319" alt="image" src="https://github.com/user-attachments/assets/3f80af19-bef1-4a8a-8d9e-9e9cc0fa2bf2" />

5.  **Configure VM:**
    -   **Name and ISO:** Add an ISO File in the "ISO Image" input, and give your VM a name.
        <img width="501" height="357" alt="image" src="https://github.com/user-attachments/assets/d13ef1c3-dea5-4799-9194-2b9909e38d46" />


    -   **Credentials:** Change the default credentials, as if you don't Ubuntu will create a default account without **sudo** permissions.
        <img width="499" height="356" alt="image" src="https://github.com/user-attachments/assets/49a5b89f-7961-406e-9d3b-ea9a8de982d8" />


    -   **Hardware Allocation:** Allocate as much memory as possible, as well as some CPU cores for your VM.
        <img width="431" height="307" alt="image" src="https://github.com/user-attachments/assets/add488e9-0507-402d-9dde-28ab72c6ddbe" />


    -   **Storage:** Allocate approximately **35GB** of storage for your VM to use, then click **"Finish"**.
        <img width="446" height="317" alt="image" src="https://github.com/user-attachments/assets/6b1d77cf-5c1c-4260-a45d-d3cd647ac25b" />

6.  **Network Settings:** Go to **Settings > Network**, and change the adapter to **“Bridged Adapter”** to allow the VM to communicate with your local network.
<img width="594" height="371" alt="image" src="https://github.com/user-attachments/assets/844a174c-e4a2-4214-9547-16b671bf0748" />

7.  **Start the VM:** Now that everything is set up, you can select and start your VM. If everything's working as intended, then it should look like this!
<img width="558" height="392" alt="image" src="https://github.com/user-attachments/assets/2b1af3c5-e718-4c6d-a7ba-d92d7318e4de" />

8.  **Test Connectivity:** Click on the dotted-grid button in the bottom-left to open the "App Drawer". Search for the terminal and run `ping google.com` to test your connectivity. If you get a response, then it works!
    
<img width="495" height="319" alt="image" src="https://github.com/user-attachments/assets/2a59bfea-caa0-4ff1-b5b6-13963382fe88" />


***
