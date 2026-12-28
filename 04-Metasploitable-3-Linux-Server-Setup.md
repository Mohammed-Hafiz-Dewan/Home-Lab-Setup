![Banner](screenshots/metasploitable3/banner-metasploitable-3.png)

<h1 align="center">Metasploitable 3 Linux Server Setup in VMware Workstation</h1>

## Step 1: Download Metasploitable 3 (Ubuntu 14.04) OVA

Download the pre-built Metasploitable 3 (Ubuntu 14.04) `.ova` file from SourceForge.

### 1.1 Visit the SourceForge Page
Navigate to the SourceForge website page: (https://sourceforge.net/projects/metasploitable3-ub1404upgraded/)

![Home Page](screenshots/metasploitable3/step1-1-home-page.png)

### 1.2 Download the OVA File
Click on the **Files** tab and download `Metasploitable3-ub1404.ova` (or the latest available version).

![Download Page](screenshots/metasploitable3/step1-2-download-ova.png)

---

## Step 2: Import the OVA into VMware Workstation

### 2.1 Open the OVA File

In VMware Workstation Pro, click **Open a Virtual Machine** from the Home screen and select the downloaded `.ova` file. VMware will automatically import the virtual machine.

![Open Virtual Machine](screenshots/metasploitable3/step2-1-open-vm.png)

### 2.2 Import / Accept the Virtual Machine

In the import wizard, enter a name for the VM and select the destination folder for its files. Then click **Import** to complete the process.

![Name & Destination](screenshots/metasploitable3/step2-2-name-store-new-vm.png)

![Import OVA](screenshots/metasploitable3/step2-3-import-ova.png)

---

## Step 3: Configure Network Settings

### 3.1 Set Network Adapter to Host-only
Go to **VM → Settings → Network Adapter** and select **Host-only**. 
> ⚠️ **Never use Bridged mode** for vulnerable machines, as it exposes the VM directly to your physical network.

![Network Settings](screenshots/metasploitable3/step3-1-network-settings.png)

![Network Host Only](screenshots/metasploitable3/step3-2-network-host-only.png)

### 3.2 Save and Power On
Save the settings and power on the virtual machine. Wait for it to boot completely.

![Power On](screenshots/metasploitable3/step4-1-power-on.png)

---

## Step 4: Login to Metasploitable 3

### 4.1 Default Login Credentials
Use the following default credentials to log in:

- **Username:** `vagrant`
- **Password:** `vagrant`

> **Note:** These are the default credentials for this pre-built Metasploitable 3 OVA. This VM is intentionally vulnerable and should only be run in an isolated lab environment.

![Login Screen](screenshots/metasploitable3/step4-2-log-in.png)

### 4.2 Verify Network Connectivity
After logging in, check the IP address of the Metasploitable 3 VM:

```bash
ifconfig
```
![Check Connectivity](screenshots/metasploitable3/step4-3-check-connectivity.png)
<h2 align="center">Metasploitable 3 Linux Server is ready for practice! 💻🐧🚀</h2> ```
