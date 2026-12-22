# KCometen6 Standalone Portable 3D Screensaver (v1.0.7)
<br>
### The New KCometen6 Build & Deploy GUI
🚀 **Want a quick, command-line-free setup on CachyOS & Arch Linux?** 

[Click here to jump straight to the One-Click Build & Deploy GUI Method](#The-New-KCometen6-Build-And-Deploy-GUI)

Version 1.0.8

 * Added Media playing detection (MPRIS media playback detection).

Version 1.0.7

 * Added user selectable screenshot utility to the Configuration GUI to accommodate Hyprland and others.
   Modified main to allow a user selectable screenshot utility. 

Version 1.0.6
 * Added Window Mode to binaries and Configuration GUI on Tab 3.
   If you check Window Mode and Screensaver Mode then hit Preview and wait 1 minute (however long you have set), it’ll kill the window and start a new instance when the screensaver delay timer runs out. Without checking Screensaver mode and using only Window Mode, it’ll just run until you kill it or power management takes over.

<br>
## ✨ Information
KCometen6 is a high-performance C++ modern revival of a classic 3D cosmic particle simulation engine, re-engineered for modern rolling-release **Wayland** desktops such as Arch, CachyOS and openSUSE Tumbleweed.  It has also been tested on Mageia 10. It functions as a completely standalone, directory-isolated visual engine that operates independently of system power management or restrictive desktop screensaver frameworks.

## ✨ Core Engineering Features
* **Native Wayland Input Tracking:** Built directly on the native `ext-idle-notify-v1` specifications, monitoring system idle securely at 0% idle CPU overhead.
* **Smart Lock-Screen Intercept Gating:** Automatically queries native desktop session flags via fast, non-blocking D-Bus connections, silently skipping window spawning if the machine is locked to preserve privacy.

* **Systemd Hardware Sleep Protection Shield:** Syncs with systemd-logind power management (`PreparingForSleep`). Automatically sweeps and kills graphics memory *before* a system suspend state occurs, completely eliminating post-wake visual frame flashes.

* **100% Standalone Portability:** Run-directory aware architecture mimicking classic portable application design. Build it once with a single script, move the resulting deployment folder anywhere, and let'er rip! If you want to uninstall it, just delete the single folder—leaving zero configuration clutter behind.


## 📦 System Build Dependencies
**Live Screenshot Feature Requires Spectacle**
Before running the automated compilation script, ensure your Linux system has the foundational development utilities, OpenGL windowing toolkits, and Wayland client packages installed:

- **Arch Linux / CachyOS:**

`sudo pacman -S --needed --noconfirm base-devel cmake freeglut wayland wayland-protocols python-pyqt6 python-dbus spectacle`


- **openSUSE Tumbleweed:** 

`sudo zypper in patterns-devel-base-devel_basis cmake freeglut-devel wayland-devel wayland-protocols-devel python313-Pyqt6 python313-dbus-python spectacle`

- **Mageia 10:**

`sudo dnf install -y task-c++-devel cmake lib64glut-devel lib64wayland-client-devel wayland-protocols-devel python3-qt6 python3-dbus spectacle`

- **Fedora:**

`sudo dnf install -y gcc-c++ cmake freeglut-devel libwayland-client-devel wayland-protocols-devel python3-pyqt6 python3-dbus spectacle`


## 🛠️ Automated Compilation & Harvesting
To compile the entire 3D engine, link your custom input-idle daemon, and gather all high-performance assets into a single clean distribution folder, execute the central builder script from the root folder:

```bash
chmod +x build_and_deploy.sh
./build_and_deploy.sh
```

This will automatically assemble a standalone **`KCometen6`** deployment folder containing:
* `kcometen6_run` (Core 3D Engine Executable)
* `kcometen6_idle` (Native Wayland Input Tracker Daemon)
* `KCometen6_Configure_GUI` (PyQt6 Configuration Panel Dashboard)
* `integrate_kde_menu.sh` (Dynamic KDE Application Menu Installer)
*  Default Images and configuration.


## 🎨 Widescreen Texture Guidelines
KCometen6 uses a true 16:9 3D cube environment grid mapping array. To ensure custom images display with absolute distortion-free aspect ratio perfection without edge-to-edge stretching or compressing of images, follow these dimension recommendations:
* **Side Walls:** Use your native widescreen monitor aspect ratio (e.g., `1920x1080`, `3840x2160`).  The default is a live screenshot of your desktop.
* **Ceiling & Floor Caps:** Use GIMP or Krita to crop your chosen 4K wallpaper into a true **1:1 square canvas** (e.g., `1920x1920` cropped or centered out of a 4K widescreen file). This keeps circular logos, text layout lines, and emblem paths flawlessly round and sharp edge-to-edge with zero stretching or compressing!

## 🚀 Recommended Configuration In Screensaver Mode
Open your `KCometen6_Configure_GUI` panel on the `Core Features` tab and check `Enable Idle Screensaver Mode`, then set your idle activation delay. Next, optionally set your system power settings into a seamless automation staircase:
1. **At 1 Minute:** KCometen6 launches natively to display your cosmic particle storms.
2. **At 2 Minutes:** System display screen blanking engages smoothly.
3. **At 3 Minutes:** The kernel enters hardware suspend/sleep.


## 🎨 Creative Credits & Asset Attributions
The premium high-fidelity 3D theme assets provided in this release showcase community craftsmanship:
* **Core 3D Engine:** This project is based on work by Peter Müller, who created the initial version for KDE3 under the name KCometen3. It was later ported and updated for KDE4 as KCometen4 by John Stamp. Ported to KDE Plasma 6 & Wayland as KCometen6 by John Smith.

* **Images:** The images used in the distro packs are credited to the original artists who graciously shared their work with the open-source community.
<br><br>
<hr>

<div id="The-New-KCometen6-Build-And-Deploy-GUI" style="scroll-margin-top: 50px;">
    <h2>The New KCometen6 Build & Deploy GUI</h2>
</div>

<hr>

<p>
ℹ️ <h2> NOTICE: </h2> <br> 
INSTALL THE REQUIRED RUNTIME DEPENDENCIES

FOR THE NEW KCometen6 Build & Deploy GUI.

<p>
  Install <code>python-pyqt6</code> through your package manager or use: <br>
  <code>sudo pacman -S python-pyqt6</code>
</p>
<p>
  Once python-pyqt6 is installed, you can completely bypass the terminal command line!
  <br>
  Simply open the folder and run the graphical build GUI.<br>
<br>
<br>
  
  NOTICE: The KCometen6_Build_GUI is only available in the root folder.
  It is not included in the system-wide install so casual users can not build source trees etc.
</p>

<hr>
<br>
#### 📦 Button 1: Installs Build Dependancies for Compiling KCometen6 Using Pacman.
<br>
#### 🌱 Button 2: Creates a clean source tree using the new `stage_release_build.sh` script.

The GUI automatically increments the version to the next one up, v1.0.3 becomes v1.0.4 and it dynamically updates the .SRCINFO & PKGBUILD to 1.0.4.

Terminal options are still available:

Running `stage_release_build.sh 1.0.7` in a terminal creates version v1.0.7 and dynamically updates the .SRCINFO & PKGBUILD.

Running `stage_release_build.sh 1.0.4` in a terminal overwrites version v1.0.4 and dynamically updates the .SRCINFO & PKGBUILD.

It will always ask if you want to overwrite an existing source tree.

NOTE: Changing a folder name by omiting the 'v' from the name leaves that folder as a backup.<br>
Example: Changing kcometen6_v1.0.4 to kcometen6_1.0.4 will allow you to run:<br>

`stage_release_build.sh 1.0.4` in a terminal to make a new version (kcometen6_v1.0.4) and dynamically updates the .SRCINFO & PKGBUILD.<br>
kcometen6_1.0.4 without the 'v' is left behind as a backup of v1.0.4.
<br>
<br>
#### 🗜️ Button 3: Build Multi-Architecture Portable Folders (X86_64/V3/V4)

Builds portable folders for all architectures supported by your system and places them in `KCometen6` in your root folder.
They will be in sub-folderes named by architecture.<br>

KCometen6_x86_64<br>
KCometen6_x86_V3<br>
KCometen6_x86_V4<br>


#### 🌌 Button 4: Install System-Wide (arch_install.sh)

Runs `arch_release.sh` to generate a local tarball then uses makepkg and PKGBUILD to compile and install KCometen6 system-wide.
With AUR not accepting new registrations this is the best I can do to simplifiy installing KCometen6.<br>

### 🎨 The KCometen6 Build & Deploy GUI. Full Install Made Easy on CachyOS & Arch Linux
![The KCometen6 Build & Deploy GUI. Full Install Made Easy on CachyOS & Arch Linux](kcometen6_build_and_deploy_engine_gui.png)




* ## 📺 Video Demonstration & Installation Walkthrough
Click the preview image below to watch KCometen6 in 16:9 high-definition:

[![Watch KCometen6 Standalone Video Preview](https://img.youtube.com/vi/FCmL3ls5vI8/maxresdefault.jpg)](https://youtu.be/FCmL3ls5vI8)


* ## 📸 Live Desktop Simulation & Interface Overview
Here is the optimized, unchained 150-comet heavy particle storm running natively across modern standalone Wayland desktops:

### 🌌 Live Physics Engine Simulation (Full-Screen Pass)
![KCometen6 Live Desktop Screenshot Mode on CachyOS](KCometen6_on_CachyOS_1.png)

### 🎨 Configuration Dashboard Panels
![Tab 1 - Physics Density and Speed Control](kcometen6_configuration_panel_tab1.png)

![Tab 2 - Custom Image Selection and Dimension Guidelines](kcometen6_configuration_panel_tab2.png)

![Tab 3 - Core Features and Screensaver Idle Daemon Setup](kcometen6_configuration_panel_tab3.png)

![Tab 4 - User Selectable Screenshot Utility](kcometen6_configuration_panel_tab4.png)


