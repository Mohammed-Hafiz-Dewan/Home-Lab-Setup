![Windows XP Pro](screenshots/windows-xp-pro/banner-windows-xp-pro.png)

<h1 align="center">Vulnerable Windows XP Pro Setup in VMware Workstation</h1>

## Step 1: Obtain the Windows XP ISO

Download the Windows XP ISO from a trusted source for lab use only.
Navigate to the Internet Archive website page: <h4 align="center">(https://archive.org/details/WinXPProSP3x86)</h4>

![Archive Home Page](screenshots/windows-xp-pro/step1-1-archive-home-page.png)

### 1.1 Download the ISO File
Download the Windows XP `.iso` image.

![Download ISO](screenshots/windows-xp-pro/step1-2-download-windows-xp.png)

---

## Step 2: Create a New Virtual Machine in VMware

### 2.1 Open New Virtual Machine Wizard
In VMware Workstation Pro, click **Create a New Virtual Machine** from the Home screen.

![New VM Wizard](screenshots/windows-xp-pro/step2-1-new-vm.png)

### 2.2 Select Configuration Type
Choose **Typical (recommended)** and click **Next**.

![New VM Wizard](screenshots/windows-xp-pro/step2-2-typical-click.png)

### 2.3 Select Installer Disc Image
Select **Installer disc image file (iso)** and browse to the downloaded Windows XP ISO.

![Select ISO](screenshots/windows-xp-pro/step2-3-select-iso-image.png)

### 2.4 Name the Virtual Machine
Give a meaningful name, e.g., `Windows-XP-Target`.

![VM Name](screenshots/windows-xp-pro/step2-4-vm-name-location.png)

### 2.5 Specify Disk Capacity
Set disk size to at least **10–20 GB** and choose **Store virtual disk as a single file**.

![Disk Capacity](screenshots/windows-xp-pro/step2-5-disk-capacity.png)

### 2.6 Customize Hardware (Optional)
Set RAM to **512 MB – 1 GB** and CPU cores to **1–2** for better performance.

![Customize Hardware](screenshots/windows-xp-pro/step2-6-hardware-capacity.png)

### 2.7 Finish
Review the summary and click **Finish** to create the VM.

---

## Step 3: Install Windows XP

### 3.1 Boot from the ISO and Start Setup
After booting from the Windows XP ISO, the **Windows XP Professional Setup** screen appears.

Press **ENTER** to continue with the Windows XP installation.

![Open VM](screenshots/windows-xp-pro/step3-1-open-vm.png)

![Windows Setup](screenshots/windows-xp-pro/step3-2-setup-windows.png)

![Setup Agreement](screenshots/windows-xp-pro/step3-3-setup-agree.png)

![Start Installation](screenshots/windows-xp-pro/step3-4-enter-install.png)

![Partition NTFS](screenshots/windows-xp-pro/step3-5-partition-ntfs.png)

### 3.2 Language and Regional Settings
Select your preferred language and keyboard layout.

![Language Regional Settings](screenshots/windows-xp-pro/step3-2-1-language-regional.png)

![Personalize Software](screenshots/windows-xp-pro/step3-2-2-personalize-software.png)

### 3.3 License and Product Key
Enter the product key (MRX3F-47B9T-2487J-KWKMF-RPWBY).

![License and Product Key](screenshots/windows-xp-pro/step3-2-3-product-key.png)

![Name & Password](screenshots/windows-xp-pro/step3-2-4-name-password.png)

![Date & Time](screenshots/windows-xp-pro/step3-2-5-date-time.png)

![Network Settings](screenshots/windows-xp-pro/step3-2-6-network-settings.png)

![Workgroup and Domain](screenshots/windows-xp-pro/step3-2-7-workgroup-domain.png)



### 3.4 Complete Installation
Complete the following steps to finish the Windows XP installation.

![Step1 Complete Installation](screenshots/windows-xp-pro/step3-2-8-complete-installation.png)

![Step2 Complete Installation](screenshots/windows-xp-pro/step3-2-9-complete-installation.png)

![Step3 Complete Installation](screenshots/windows-xp-pro/step3-2-10-complete-installation.png)

![Step4 Complete Installation](screenshots/windows-xp-pro/step3-2-11-complete-installation.png)

![Step5 Complete Installation](screenshots/windows-xp-pro/step3-2-12-complete-installation.png)

![Windows Ready](screenshots/windows-xp-pro/step4-1-windows-ready.png)

---

## Step 4: Configure Network Settings

### 4.1 Set Network Adapter to Host-only
Go to **VM → Settings → Network Adapter** and select **Host-only**. 
> ⚠️ **Never use Bridged mode** for vulnerable machines, as it exposes the VM directly to your physical network.

![Network Host-only](screenshots/windows-xp-pro/step4-2-network-hostonly.png)

### 4.2 Verify Network Connectivity
After logging in, open **Command Prompt** (`cmd`) and check the IP address:

```cmd
ipconfig
```
![Network Connectivity](screenshots/windows-xp-pro/step4-3-network-connectivity.png)

<h2 align="center">Vulnerable Windows XP is ready for practice! 💻🪟🚀</h2>
