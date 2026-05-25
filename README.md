## **Problem**  
When using a secondary keyboard (e.g., a mini media keyboard), the **Tab** key was being triggered accidentally or was unwanted during use, interfering with workflow. Traditional Linux tools like `xmodmap` do not work out of the box on modern Ubuntu versions (22.04+ / 24.04) because they run the **Wayland** display server by default.

## **Solution**
We use `keyd`, a lightweight system-level key remapping daemon that works perfectly under Wayland. It allows us to target and disable the Tab key on **only** the secondary keyboard while leaving the primary keyboard completely untouched.

## Step By Step Solution
### **1. Installing keyed** 
    git clone https://github.com/rvaiya/keyd
    cd keyd
    make && sudo make install
    sudo systemctl enable --now keyd
### **2. Identifying the second keyboard's ID:** 

You need to find the unique hardware ID of the keyboard you want to modify so you don't accidentally disable the Tab key on your main keyboard.

  `lsusb` 

Outupt in my case:
    anshul@anshul-Ubuntu:~$ lsusb
    
    Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
    
    Bus 001 Device 002: ID 325d:6310          USB DISK 2.0
    
    Bus 001 Device 003: ID 0db0:0076 Micro Star International MYSTIC LIGHT 
    
    Bus 001 Device 004: ID 0e8d:0616 MediaTek Inc. Wireless_Device
    
    Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
    
    Bus 003 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
    
    Bus 003 Device 002: ID 174c:2074 ASMedia Technology Inc. ASM1074 High-Speed hub
    
    Bus 003 Device 003: ID 1532:0a24 Razer USA, Ltd Razer BlackWidow V3 Tenkeyless
    
    Bus 004 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
    
    Bus 004 Device 002: ID 174c:3074 ASMedia Technology Inc. ASM1074 SuperSpeed hub
    
    Bus 005 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
    
    Bus 006 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
    
    **Bus 006 Device 002: ID 1ea7:0066 SHARKOON Technologies GmbH [Mediatrack Edge Mini Keyboard]**
    
    Bus 007 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub

The keyboard with the problem: Bus 006 Device 002: ID 1ea7:0066 SHARKOON Technologies GmbH [Mediatrack Edge Mini Keyboard]

### **3. Create the Configuration File**
keyd relies on a configuration file to know which keys to change.
##### Creating a config file using nano:
    sudo nano /etc/keyd/default.conf
#####  Pasting the following configuration

    [ids]
     "Your Keyboard Name"    # In my case keyboard name was 1ea7:0066 

    [main]
    tab = noop
 Note: `noop` stands for "No Operation." This tells the system to do nothing when this specific key               is pressed.
##### Save and exit the editor
Press `Ctrl` + `O`, then hit `Enter` to save.
Press `Ctrl` + `X` to exit the text editor.

### 4. Start and enable the service(keyd)
 Now, tell the system to apply this configuration right now and ensure it runs automatically every time your computer boots up.
            
    sudo systemctl enable --now keyd
