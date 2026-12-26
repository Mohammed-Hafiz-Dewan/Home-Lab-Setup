![Banner Metasploitalbe2](screenshots/metasploitable-2/banner-metasploitable-2.png)

<h1 align="center">Metasploitable 2 Linux Setup in VMware Workstation</h1>

## Step 1: Download Metasploitable 2

Download the official Metasploitable 2 virtual machine from Rapid7 or SourceForge.

### 1.1 Visit the Official Download Page

Navigate to the RAPID7 Website page: (https://docs.rapid7.com/metasploit/metasploitable-2/)

![Rapid7 Homepage](screenshots/metasploitable-2/step1-1-home-page-rapid7.png)

### 1.2 Download the ZIP File
Download the `Metasploitable2-Linux.zip` archive.

![Download Metasploitable2](screenshots/metasploitable-2/step1-2-download-metasploitable.png)

![Save Download File](screenshots/metasploitable-2/step1-3-save-download-file.png)

---

## Step 2: Extract and Open in VMware

### 2.1 Extract the ZIP File
Extract the downloaded archive to a folder.

![Extract Zip File](screenshots/metasploitable-2/step2-1-extract-zip.png)

### 2.2 Open the VMX File
In VMware Workstation Pro, go to **File → Open** and select `Metasploitable.vmx`.

![Select VMX](screenshots/metasploitable-2/step2-2-select-vmx.png)

---

## Step 3: Configure Network Settings

### 3.1 Set Network Adapter
Go to **VM → Settings → Network Adapter** and select **Host-only** or **NAT**. Never use **Bridged**.

![VM Settings](screenshots/metasploitable-2/step3-1-vm-settings.png)

![Network Settings](screenshots/metasploitable-2/step3-2-network-settings.png)

---

## Step 4: Boot and Login

### 4.1 Power On the VM
Start the virtual machine from VMware Workstation Pro and wait for it to boot.

![Power on VM](screenshots/metasploitable-2/step4-1-power-on-vm.png)

### 4.2 Login Credentials
Use the following default credentials to log in to Metasploitable 2:

- **Username:** `msfadmin`
- **Password:** `msfadmin`

> **Note:** These are the default credentials for Metasploitable 2. This VM is intentionally vulnerable and should only be run in an isolated lab environment.

![Login Credentials](screenshots/metasploitable-2/step4-2-log-in.png)

### 4.3 Verify the IP Address
Run `ifconfig` to check the VM's IP address.

![Verify IP](screenshots/metasploitable-2/step4-3-verify-ip.png)

<h2 align="center">Metasploitable 2 is ready for practice! 💻🐉🚀</h2>
