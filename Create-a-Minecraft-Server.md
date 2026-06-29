# Ubuntu Minecraft Server Setup Wiki


## Prerequisites & Firewall Setup

Run these commands to update your system repository listings, upgrade existing packages, and install `screen` (which keeps the server running after you close your SSH session).

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install wget screen software-properties-common -y

```

### Configure the Firewall

Minecraft uses port `25565` by default. Open this port to allow incoming connections:

```bash
sudo ufw allow 25565/tcp
sudo ufw reload

```

---

## 1. Select and Install the Right Java Version

Minecraft's transition over the years requires matching the server version to the correct Java Runtime Environment (JRE). **Choose and run only the command blocks that correspond to your target Minecraft version:**

| Minecraft Version | Required Java Version | Ubuntu Package |
| --- | --- | --- |
| **1.20.5+** | Java 21 | `openjdk-21-jre-headless` |
| **1.17 to 1.20.4** | Java 17 | `openjdk-17-jre-headless` |
| **1.12-1.16.5** | Java 8 | `openjdk-8-jre-headless` |
| **1.0-1.11.1** | Java 7 | `openjdk-7-jre-headless` |
| **Tekkit 1.6.4** | Java 7 | `openjdk-7-jre-headless` |

### Option 1: For Data-Driven Modern Minecraft 1.20.5 to Current Release

```bash
sudo apt install openjdk-21-jre-headless -y

```

### Option 2: For Caves, Cliffs and Controversy Age Minecraft 1.17 to 1.20.4

```bash
sudo apt install openjdk-17-jre-headless -y

```

### Option 3: For Renaissance and Dark Age Minecraft 1.12-1.16.5

```bash
sudo apt install openjdk-8-jre-headless -y

```

### Option 4: For Release and Silver Age Minecraft 1.0-1.11.1

```bash
sudo apt install openjdk-8-jre-headless -y

```

### Option 5: For Tekkit Minecraft 

```bash
sudo apt install openjdk-8-jre-headless -y

```

> **Verify your installation:** Run `java -version` to ensure the correct environment is active before proceeding.

---

## 2. User Configuration

To follow security best practices, do not run the server as ROOT. Create a dedicated service user and build the directory tree.


### Option A. Create a Dedicated Minecraft User

```bash
# Best for running multiple Minecraft Versions and Security

# Create a Minecraft user
sudo adduser --system --group --home /opt/minecraft minecraft

# Create separate directory tracks for versions
sudo mkdir -p /opt/minecraft/server
sudo chown -R minecraft:minecraft /opt/minecraft

```

### Option B. Use current USER profile
```bash

# Best for running one Minecraft Version
# Do not use ROOT user

```
## 3. Server Deployment

### Download the Server Binary

Navigate into the server directory as the `minecraft` user and pull the desired build:

```bash
sudo -u minecraft -i
cd /opt/minecraft/server

```

**For the Latest Version:**

```bash
# Fetches the official latest vanilla server jar
wget https://piston-data.mojang.com/v1/objects/841ad501b1da3deb4dae301e0056d34aec330209/server.jar -O server.jar

```

*(Note: If tracking a specific historic variant or a mod engine like Forge/Fabric, replace the URL above with the target version download link from trusted mirrors like mcversions.net or the respective modding frameworks).*

---

## 4. Accept the EULA & Initial Launch

The first initialization will deliberately fail in order to generate the configuration files.

```bash
# Initial execution to generate files
java -Xmx1024M -Xms1024M -jar server.jar nogui

# Accept the EULA via sed string replacement
sed -i 's/eula=false/eula=true/g' eula.txt

```

---

## 5. Operational Scripts & Maintenance

Create a start script to easily manage allocation strings and headless run parameters.

```bash
nano start.sh

```

Paste the following configuration block into `start.sh`. Adjust `-Xmx` (Maximum RAM allocation) and `-Xms` (Initial RAM allocation) to reflect your physical host limitations:

```bash
#!/bin/bash
# Adjust memory allocation (e.g., 4G for 4 Gigabytes) as required by world scope
java -Xmx4G -Xms4G -jar server.jar nogui

```

Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`), then make the shell script executable:

```bash
chmod +x start.sh

```

---

## 6. Running the Server Interactively

To maintain persistence while allowing terminal disconnects, execute the instance inside a named `screen` wrapper:

```bash
# Launch the server in a detachable terminal screen session named "mc-server"
screen -S mc-server ./start.sh

```

### Screen Console Commands

* **To Detach (leave server running in background):** Press `Ctrl + A`, followed by `D`.
* **To Re-attach (return to live console output):** Run `screen -r mc-server`.
* **To Gracefully Stop Server:** From within the active screen session, type `stop` and press `Enter`.