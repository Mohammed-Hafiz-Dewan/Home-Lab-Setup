![Banner OWASP BWA](screenshots/owasp-bwa/banner-owasp-bwa.png)

<h1 align="center">OWASP Broken Web Apps (BWA) Setup in VMware Workstation</h1>

## Step 1: Download OWASP BWA OVA

Download the pre-built OWASP Broken Web Apps virtual machine from SourceForge.

### 1.1 Visit the SourceForge Page
Navigate to the official OWASP BWA page: (https://sourceforge.net/projects/owaspbwa/)

![SOURCEFORGE MAIN PAGE](screenshots/owasp-bwa/step1-1-sourceforge-main-page.png)

### 1.2 Download the OVA File
Click **Download** and download the `OWASP_Broken_Web_Apps_VM_1.2.zip` archive. Extract the ZIP file to get the `.ova` file inside.

![Download Page](screenshots/owasp-bwa/step1-2-download-ova.png)

![Extract Zip Archive](screenshots/owasp-bwa/step1-3-unzip-ova.png)
---

## Step 2: Import the OVA into VMware Workstation

### 2.1 Open the OVA File
In VMware Workstation Pro, click **Open a Virtual Machine** from the Home screen (or go to **File → Open**) and select the downloaded `.ova` file.

### 2.2 Complete the Import
Follow the import wizard, set a name (e.g., `OWASP-BWA`) and destination path, then click **Import**.

![Import OVA](screenshots/owasp-bwa/import-ova.png)

---

## Step 3: Configure Network Settings

### 3.1 Set Network Adapter to Host-only
Go to **VM → Settings → Network Adapter** and select **Host-only**.

> ⚠️ **Never use Bridged mode** for vulnerable machines, as it exposes the VM directly to your physical network.

### 3.2 Power On the VM
Save the settings and power on the virtual machine. Wait for it to boot completely.

![Network Settings](screenshots/owasp-bwa/network-settings.png)

---

## Step 4: Login to OWASP BWA

### 4.1 Default Login Credentials
Log in using the default credentials:

- **Username:** `root`
- **Password:** `owaspbwa`

> **Note:** This VM is intentionally vulnerable and should only be run in an isolated lab environment.

![Login Screen](screenshots/owasp-bwa/login-screen.png)

### 4.2 Verify the IP Address
After logging in, check the IP address of the VM:

```bash
ifconfig
