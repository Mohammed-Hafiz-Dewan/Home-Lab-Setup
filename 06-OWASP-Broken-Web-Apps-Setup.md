![Banner OWASP BWA](screenshots/owasp-bwa/banner-owasp-bwa.png)

<h1 align="center">OWASP Broken Web Apps (BWA) Setup in VMware Workstation</h1>

## Step 1: Download OWASP BWA VMX

Download the pre-built OWASP Broken Web Apps virtual machine from SourceForge.

### 1.1 Visit the SourceForge Page
Navigate to the official OWASP BWA page: (https://sourceforge.net/projects/owaspbwa/)

![SOURCEFORGE MAIN PAGE](screenshots/owasp-bwa/step1-1-sourceforge-main-page.png)

### 1.2 Download the VMX File
Click **Download** and download the `OWASP_Broken_Web_Apps_VM_1.2.zip` archive. Extract the ZIP file to get the `.vmx` file inside.

![Download Page](screenshots/owasp-bwa/step1-2-download-vmx.png)

![Extract Zip Archive](screenshots/owasp-bwa/step1-3-unzip-vmx.png)
---

## Step 2: Import the VMX into VMware Workstation

### 2.1 Open the VMX File
In VMware Workstation Pro, click **Open a Virtual Machine** from the Home screen (or go to **File → Open**) and select the downloaded `.vmx` file.

![Open VM](screenshots/owasp-bwa/step2-1-open-vm.png)

![Open VMX](screenshots/owasp-bwa/step2-2-open-vmx.png)

![Power On VM](screenshots/owasp-bwa/step2-3-power-on.png)

![Follow Wizard](screenshots/owasp-bwa/step2-4-select-copiedit.png)

![Complete Setup](screenshots/owasp-bwa/step2-5-setup-complete.png)

---

## Step 3: Configure Network Settings

### 3.1 Set Network Adapter to Host-only
Go to **VM → Settings → Network Adapter** and select **Host-only**.

> ⚠️ **Never use Bridged mode** for vulnerable machines, as it exposes the VM directly to your physical network.

![Network Settings](screenshots/owasp-bwa/step3-1-network-settings.png)

### 3.2 Power On the VM
Save the settings and power on the virtual machine. Wait for it to boot completely.

![Power On](screenshots/owasp-bwa/step3-2-power-on.png)

---

## Step 4: Login to OWASP BWA

### 4.1 Default Login Credentials
Log in using the default credentials:

- **Username:** `root`
- **Password:** `owaspbwa`

> **Note:** This VM is intentionally vulnerable and should only be run in an isolated lab environment.

![Login Screen](screenshots/owasp-bwa/step4-1-login-page.png)

### 4.2 Verify the IP Address
After logging in, check the IP address of the VM:

```bash
ifconfig
```
![Verify IP Address](screenshots/owasp-bwa/step4-2-verify-ip-address.png)

## Step 5: Access OWASP BWA from Kali Linux

After confirming the OWASP BWA IP address, open the web applications from your Kali Linux machine using a browser.

> **Important:** Both the **Kali Linux** VM and the **OWASP BWA** VM must be powered on and connected to the same **Host-only** network before proceeding.

![Both VM Powered on](screenshots/owasp-bwa/step5-0-both-vm-opened.png)

### 5.1 Open Firefox in Kali Linux

From the Kali Linux desktop, open the **Firefox** browser (or Chromium) from the application menu or dock.

![Firefox in Kali](screenshots/owasp-bwa/step5-1-firefox-browser.png)

![Firefox Home Page](screenshots/owasp-bwa/step5-2-firefox-home-page.png)

### 5.2 Enter the OWASP BWA IP Address

In the Firefox address bar, type the IP address of the OWASP BWA virtual machine and press **Enter**:

```text
http://<OWASP BWA IP Address>
```
![OWASP BWA Home Page](screenshots/owasp-bwa/step5-3-owasp-bwa-home-page.png)

> **Note:** If the page does not load, verify that both VMs are powered on, using the same **Host-only** network, and that the IP address is correct.

### 5.3 Access a Vulnerable Web Application

Click on any application from the list--for example, DVWA `(Damn Vulnerable Web Application)`--to begin web application security testing.

![Access Vuln Web App](screenshots/owasp-bwa/step5-4-select-dvwa.png)

![DVWA Home Page](screenshots/owasp-bwa/step5-5-dvwa-home-page.png)

<h2 align="center">OWASP Broken Web Apps is ready for practice! 💻🕸️🚀</h2>
