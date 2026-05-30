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

<img width="1263" height="481" alt="image" src="https://github.com/user-attachments/assets/b0ec3baa-540f-4c1c-a297-9e187c45f11c" />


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

<img width="1263" height="487" alt="image" src="https://github.com/user-attachments/assets/1354e522-d713-40b0-a265-c7adf1b81299" />


### 4. Start and enable the service(keyd)
 Now, tell the system to apply this configuration right now and ensure it runs automatically every time your computer boots up.
            
    sudo systemctl enable --now keyd
