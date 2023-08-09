Follow these instructions to be able to recreate / reproduce the demos in this repository.

## Materials
### Computer
* MacBook Air M1 laptop (... was used, but modified instructions may work for your computer)
### Arm
* [Hiwonder xArm 1S](https://www.amazon.com/dp/B0793PFGCY)
* USB to Serial/TTL, with jumper wires - such as [this one](https://www.amazon.com/dp/B00LODGRV8)
### Perception
* [SparkFun VL53L5CX Time-of-Flight Imager](https://www.amazon.com/dp/B09YWSLVV9)
* [SparkFun Thing Plus ESP32 USB-C](https://www.amazon.com/dp/B0BC29D9QG)
### Cables
* [I2C Qwiic cable](https://www.amazon.com/dp/B08HQ1VSVL) (to attach SparkFun VL53L5CX to Thing Plus)
* USB-A to C adapter or hub (to plug "USB to Serial" into the computer) - such as [this one](https://www.amazon.com/AmazonBasics-Type-C-Gen1-Female-Adapter/dp/B01GGKYXVE)
* USB-C cord (to plug SparkFun Thing Plus into the computer) - such as [this one](https://www.amazon.com/Charging-Replacement-MacBook-Google-Charger/dp/B07RYWPCG8)

## Assembly Instructions
### Robot Arm
#### Preparation (Recommended)
I find it extremely helpful to have parts labeled and understood before assembly.
* The best/only list of xArm 1S parts that I've found, since writing this, is [here](https://m.media-amazon.com/images/S/aplus-media-library-service-media/95848152-2401-4879-9036-df7737391135.__CR0,0,970,300_PT0_SX970_V1___.jpg) - and this is a typed / text copy of some of the less obvious parts (with some notes):
  * Servos
    * Notice the “**ID**” numbers on the servos ("ID6" will be the bottom-most in the arm, ID1 / gripper / not-labeled will be top-most)
    * The "**assistant**" servo horn (wheel) should be ON the side WITH the “ID” label/sticker, and is free-spinning without much effort (or there is no horn at all) - and is safe to rotate
    * The "**main**" servo horn should be on the OPPOSITE side of the “ID” label, and would be harder to move - **but don’t rotate it!**
  * Servo wires\*5pcs - note:
    * 20 cm - longest
    * 15 cm - medium (3pcs)
    * 10 cm - shortest
  * Rivets and rivet connector\*4
  * M3\*8 nylon column\*4
  * M4\*32 copper column\*4
  * M2\*6 machine screw\*22
  * Mechanical claw installation package bag - includes:
    * M2\*10 round head mechanical screw\*2
    * M2.5\*36 machine screw\*6
    * M2.5\*26 machine screw\*6
    * M2.5 nut\*12
  * M3\*6 machine screw\*26
  * M4\*8 machine screw\*6
  * M4\*16 machine screw\*6
  * M4\*20 machine screw\*6
  * M2 nut\*6
  * M4 nut\*6
  * M2\*5 self-tapping screw\*6
  * M2\*6 self-tapping screw\*10
  * M2.6\*5 self-tapping screw\*3
* Review the above list, then identify / organize / mark parts to your liking, such as this...

<img src="https://github.com/allProgramming/ros2_xarm_1s_demos/assets/7375715/ea1a4edd-d17a-4d95-9985-7a6a04485d52" alt="Labeled bags of parts" width="800" />

#### Instructions
Essentially follow the manufacturer's videos:
* [Video 1 of 3](https://www.youtube.com/watch?v=68N5oQAYfEI) - Notes:
  * Suction cups (time: ~1:26)
    * Large washer goes under the plate
    * Small, “split lock” washer goes above the plate (under the nut)
    * I used an adjustable wrench to push down / compress a split lock washer (as-needed), and to finish tightening the nut
  * First servo wire (time: ~3:50)
    * Ensure that the excess wire / slack between servos 6 and 5 is placed in the most open layer between the two connector ports
* [Video 2 of 3](https://www.youtube.com/watch?v=BhTdgkRTBoE) - Notes:
  * **GENERAL PRINCIPLE:** Align holes in bracket with pilot holes in servo / horn before putting in screws (explained at time ~0:19)
  * Servo 5's screws (time: ~0:30)
    * The 2nd side, when installing screws, is called the "main servo horn side", but the voice misspoke, it's actually the "assistant" side (still, simply install the screws as shown in the video)
  * **TIP**: If bracket holes are too small for bolts, don't give up!
    * Holes on my 2nd small bracket (time: ~1:49) were too small for the bolts to slide in / fit effortlessly, so I had to screw them in using a screwdriver, first, before they where far enough through to put a nut on
* [Video 3 of 3](https://www.youtube.com/watch?v=ij0365iMALk) - Notes:
  * Remember to align bracket holes with pilot holes (see GENERAL PRINCIPLE, above)
    * For example, before screwing in to servo 5's assistant horn (time ~0:20) ensure that the bracket's holes align with the horn's pilot holes, even if the bracket isn't perfectly perpendicular to the base (as shown in the video) - after installing those screws appropriately, then straighten the bracket to match the video, and proceed to putting screws in on the "main" servo horn side (time: ~0:28)
  * Don’t push rivets in **all the way** (time: ~3:25) until after the rivet/wire connector is in place (on the other end), otherwise you’ll have to pull the rivets out and start again
 * **IMPORTANT** (Validation) Once assembled, test the arm using a phone app to validate proper assembly:
   * With the arm still powered off, and placed on a safe / stable surface, straighten the joints to appear as in the video (i.e. a straight line that is perpendicular to the base, with the gripper pointing towards the ceiling / sky)
   * Plug in the power adapter, and move the power switch into the "ON" position
   * Ensure that your phone has bluetooth enabled
   * Download, install, and open "xarm" from your phone's app store
   * Select "xArm" ("Easy to control xArm")
   * Click on the red bluetooth symbol to search for devices
   * Under "Decice List:" select "xArm"
   * To put the arm in its "neutral" or "centered" state, tap the red-dot icon
   * If the arm was assembled successfully, then it should not move much as all
     * If, after moving into the intended-"neutral" state, any joint is significantly misaligned, remove the appropriate screws from the offending servo horns, move the bracket to its proper place, and reinstall the screws - then, repeat this test to validate / confirm your changes

### Perception
#### Instructions
* On the "VL53L5CX ToF Imager" board, peal off the two (2) stickers that are covering:
  1. The port on the back of the sensor (where “qwiic” is labeled on the opposite side)
  2. The sensor imager (in between the "qwiic" and "SparkFun" labels)
* Connect the I2C Qwiic cable between the "VL53L5CX ToF Imager" board and the "SparkFun Thing Plus ESP32 USB-C" board (like [this image](https://m.media-amazon.com/images/I/31L7brwK8GL.jpg))
* Replicate what is shown in the following image, by: looking at servo 1, removing the upper-left and lower-right screws, wrapping the I2C Qwiic cable around the gripper-side, reinserting the lower-right screw while also going through a hole from the Thing Plus board, and reinserting the upper-left screw including some spacer (such as 2 twisty ties left-over from the xArm assembly) while also going through the lower-left hole on the Imager board - see this image...

> NOTE: The location and orientation of the Imager board is important, as it is modeled in software / ROS

<img src="https://github.com/allProgramming/ros2_xarm_1s_demos/assets/7375715/eed90973-64fc-4d7b-be52-5b2eebb7c2e5" alt="Imager and Thing Plus mounted onto servo 1 using existing screws" width="1024" />

## Software Setup

### Operating System + ROS

First, we need an environment that can run ROS (best supported by Ubuntu)...

* Setup Ubuntu 22 VM (Virtual Machine) in UTM, following [these instructions](https://medium.com/geekculture/virtualization-on-apple-mac-m1-4cbfb809bb89), specifically:
  * Downloading [Ubuntu Jammy 22.04 Server for ARM](https://cdimage.ubuntu.com/releases/22.04/release/ubuntu-22.04.2-live-server-arm64.iso?_ga=2.174404450.1910438372.1686692641-691915132.1684358619)
  * Downloading [UTM](https://github.com/utmapp/UTM/releases/latest/download/UTM.dmg), then installing and opening it
  * Configuring the Ubuntu VM with the following...
    * Memory: 4096 MB
    * Storage: 48 GB
    * 1 Shared Folder / Directory (ex. "~/Ubuntu VM Share")
  * Completing the instructions (from the link above) by: installing Ubuntu, restarting the VM, and installing the desktop GUI
* Within the Ubuntu VM, open the Terminal app, and run the following commands:
  * `sudo apt install spice-vdagent spice-webdavd`  # For copy/paste between host and VM
  * `sudo apt install gnome-shell-extension-ubuntu-dock`  # Adds the dock to the desktop
  * `gsettings set org.gnome.mutter overlay-key 'Super_R'`  # Replaces left meta key with right, for showing the global menu (since left-meta + tab is used on Mac to switch between apps)
  * `echo "share /media/share 9p trans=virtio,version=9p2000.L,rw,_netdev,nofail 0 0" | sudo tee -a /etc/fstab`  # Causes shared directory to always be mounted on start-up
  * sudo apt install python3-pip  # Required for installing Python dependencies
* Optionally, disable popup toast notifications in Ubuntu (I found them annoying):
  * Open Settings
  * Select Notifications
  * Enable “Do Not Disturb”
* Restart the Ubuntu VM, and continue the rest of the instructions in the VM
* Install ROS2 Humble by following [these instructions](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html)
* In the Terminal, enter the following command: `echo 'source /opt/ros/humble/setup.bash' >> ~/.bashrc`
* Install Colcon by following [these instructions](https://docs.ros.org/en/foxy/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html#install-colcon)
* Setup USB sharing by following [these instructions](https://docs.getutm.app/settings-qemu/input/#usb-sharing)

**...THE REST OF THE INSTRUCTIONS TO-COME, LATER.**
