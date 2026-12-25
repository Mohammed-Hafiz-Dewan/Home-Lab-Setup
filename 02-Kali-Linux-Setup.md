![Kali Banner](screenshots/kali/banner-kali-offensive-security.png)

<h1 align="center">Kali Linux Setup in VMware Workstation</h1>

## Step 1: Download Kali Linux ISO

Download the official Kali Linux ISO from the official website.

### 1.1 Visit the Official Kali Website
Navigate to the official Kali Website page: (https://www.kali.org/get-kali/#kali-platforms)

![Kali Official Website](screenshots/kali/step1-1-homepage.png)

### 1.2 Choose the Installer Image
Select the **Installer** image (recommended for VMware) for your architecture (64-bit).

![Kali Installer Selection](screenshots/kali/step1-2-installer-image.png)

### 1.3 Download the ISO
Wait for the download to complete the ISO file.

![Kali ISO Download](screenshots/kali/step1-3-download-iso.png)

---

## Step 2: Create a New Virtual Machine in VMware

Open VMware Workstation Pro and create a new virtual machine.

### 2.1 Open New Virtual Machine Wizard
Click **Create a New Virtual Machine** from the Home screen.

![New VM Wizard](screenshots/kali/step2-1-create-new-vm.png)

### 2.2 Select Configuration Type
Choose **Typical (recommended)** and click Next.

![Configure Type](screenshots/kali/step2-2-configuration-type.png)

### 2.3 Select Installer Disc Image
Choose **Installer disc image file (iso)** and browse to the downloaded Kali Linux ISO.

![Select ISO](screenshots/kali/step2-3-select-installer-disc.png)

### 2.4 Select Guest Operating System
Select **Linux** as the guest operating system and **Debian 10.x 64-bit** (or the closest available version) from the dropdown.

![Select Guest OS](screenshots/kali/step2-4-guest-os-version.png)

### 2.5 Name the Virtual Machine
Give a meaningful name, e.g., `Kali-Linux-Attacker` and select the location for this virtual machine.

![Name & Location](screenshots/kali/step2-5-vm-name-location.png)

### 2.6 Specify Disk Capacity
Set disk size to at least **50 GB** and choose **Store virtual disk as a single file**.

![Disk Capacity](screenshots/kali/step2-6-disk-capacity.png)

### 2.7 Customize Hardware (Optional)
You may increase RAM (e.g., 4 GB) and CPU cores (e.g., 2) for better performance.

![Customize Ram & CPU](screenshots/kali/step2-7-ram-cpu.png)

### 2.8 Finish
Review the summary and click **Finish** to create the VM.

![Finish](screenshots/kali/step2-8-review-finish.png)

---

## Step 3: Install Kali Linux

Power on the virtual machine and follow the Kali Linux installer.

### 3.1 Boot the Installer
Select **Graphical Install** from the boot menu.

![Boot Menu](screenshots/kali/step3-1-boot-menu.png)

### 3.2 Language and Location
Choose your preferred language, location, and keyboard layout.

![Language](screenshots/kali/step3-2-select-language.png)

![Location](screenshots/kali/step3-3.1-select-location.png)

![Location](screenshots/kali/step3-3.2-select-location.png)

![Location](screenshots/kali/step3-3.3-select-location.png)

![Configure Locales](screenshots/kali/step3-3.4-configure-locales.png)

![Configure Keyboard](screenshots/kali/step3-3.5-keyboard-configure.png)

### 3.3 Network Configuration
Set hostname (e.g., `kali`) and domain name (optional).

![Host Name](screenshots/kali/step3-4-host-name.png)

![Domain Name](screenshots/kali/step3-5-domain-name.png)

### 3.4 User and Password
Set the root password and create a standard user account.

![User Name](screenshots/kali/step3-6-user-name.png)

![User Password](screenshots/kali/step3-7-password.png)

### 3.5 Disk Partitioning
Choose **Guided - use entire disk** and select the virtual disk.

![Disk Partitioning](screenshots/kali/step3-8-partition-disks.png)

![Disk Partitioning](screenshots/kali/step3-8-1-partition-disks.png)

![Disk Partitioning](screenshots/kali/step3-8-2-partition-disks.png)

![Disk Partitioning](screenshots/kali/step3-8-3-finish-partition.png)

![Disk Partitioning](screenshots/kali/step3-8-4-changes-disks.png)

### 3.6 Install the System
Wait for the installation to complete.

![Software Selection](screenshots/kali/step3-9-software-selection.png)

![Grub Boot Loader](screenshots/kali/step3-10-install-gurb-boot-loader.png)

![Grub Boot Loader](screenshots/kali/step3-10-1-install-grub-boot-loader.png)

### 3.7 Reboot
The installation is now complete. Click **Continue** to reboot the virtual machine. Once it reboots, you will be able to log into your new Kali Linux system.

![Installation Complete](screenshots/kali/step3-reboot.png)

![Login into Kali](screenshots/kali/step3-11-login-password.png)

## Step 4: Kali Linux Ready 🚀

Start your Kali Linux journey by updating the system:

```bash
sudo apt-get update && sudo apt-get upgrade -y
```

![Kali Linux Ready](screenshots/kali/step3-12-happy-ethical-testing.png)

<h2 align="center">Happy hacking and ethical testing! 💻🐉🚀</h2>
<p align="center"><i>Remember: Always test only in authorized and controlled environments.</i></p>
