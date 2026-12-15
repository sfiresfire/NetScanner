# 📡 NetworkScanner

### GEEKLANDR Network Scanner

A lightweight network scanning tool with a futuristic graphical interface. NetworkScanner uses **Nmap** to discover devices on a local network and display information about them.

![NetworkScanner](logo4.png)

---

# 🔍 Features

* 📡 Local network discovery
* 🔎 Nmap-powered scanning
* 🖥️ Graphical user interface
* 🌐 IP address information
* 🔧 MAC address information
* 🏭 Device/manufacturer information
* 🟢 Futuristic green and pink interface
* 🖥️ Standalone Linux executable
* 🚫 No terminal required when launched from the desktop

---

# ⚙️ How It Works

NetworkScanner uses Nmap's ping scan:

```bash
nmap -sn 192.168.0.0/24
```

The scan looks for devices that are active on the local network.

The program then displays the discovered devices through the graphical interface.

---

# 👨‍💻 Run From Source

If you want to modify the source code, you will need Python 3 and the required packages.

## Install Nmap

On Debian/Kali-based Linux:

```bash
sudo apt install nmap
```

## Install CustomTkinter

```bash
pip install customtkinter
```

## Running NetworkScanner from the Terminal

If you prefer to run NetworkScanner directly from the terminal instead of using the desktop launcher, you must first create and activate a Python virtual environment.

### 1. Open the project directory

```bash
cd ~/NetworkScanner
```

### 2. Create a virtual environment

```bash
python3 -m venv venv
```

### 3. Activate the environment

```bash
source venv/bin/activate
```

### 4. Launch NetworkScanner

```bash
python network_monitor2.py
```

### 6. Exit the environment

When you are finished, deactivate the virtual environment:

```bash
deactivate
```

**Important:** The virtual environment must be activated before running NetworkScanner from the terminal. The desktop launcher handles environment activation automatically.



---


# 🖥️ Desktop Icon

You can create a clickable desktop launcher so you don't have to use the terminal.

Create the launcher:

```bash
nano ~/Desktop/NetworkScanner.desktop
```

Paste:

```ini
mkdir -p ~/Desktop
cat > ~/Desktop/NetworkScanner.desktop <<'EOF'
[Desktop Entry]
Version=1.0
Type=Application
Name=NetworkScanner
Comment=Launch Network Scanner
Exec=bash -c 'source /home/YOUR-USERNAME/NetworkScanner/venv/bin/activate && python /home/YOUR-USERNAME/NetworkScanner/network_monitor2.py'
Path=/home/YOUR-USERNAME/NetworkScanner
Icon=/home/YOUR-USERNAME/NetworkScanner/logo4.png
Terminal=false
Categories=Network;Utility;
StartupNotify=true
EOF
chmod +x ~/Desktop/NetworkScanner.desktop
gio set ~/Desktop/NetworkScanner.desktop metadata::trusted true
```

Replace:

```text
YOUR-USERNAME
```

with your Linux username.

To find your USERNAME type:

```bash
whoami
```
Manually insert your USERNAME into the script above.

---

# 🔐 Responsible Use

NetworkScanner is intended for **authorized network administration, cybersecurity education, and testing**.

Only scan networks and devices that you own or have explicit permission to test.

Do not use NetworkScanner to scan networks without authorization.

---

# 👤 GEEKLANDR

Created as a Linux and cybersecurity learning project.

**NetworkScanner — See what's connected to your network.**
