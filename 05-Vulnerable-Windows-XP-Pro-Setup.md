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

### 3.1 Boot from the ISO
Power on the VM and press any key to boot from the CD/DVD. Follow the Windows XP installation wizard.

![Windows XP Setup](screenshots/windows-xp/setup.png)

### 3.2 Language and Regional Settings
Select your preferred language and keyboard layout.

### 3.3 Disk Partitioning
Create a partition and format it using **NTFS**.

### 3.4 License and Product Key
Enter the product key if required by the installer.

### 3.5 Complete Installation
Wait for the files to copy and the system to reboot. After setup completes, set the computer name, time zone, and administrator password.

---

## Step 4: Configure Network Settings

### 4.1 Set Network Adapter to Host-only
Go to **VM → Settings → Network Adapter** and select **Host-only**. 
> ⚠️ **Never use Bridged mode** for vulnerable machines, as it exposes the VM directly to your physical network.

### 4.2 Verify Network Connectivity
After logging in, open **Command Prompt** (`cmd`) and check the IP address:

```cmd
ipconfig
