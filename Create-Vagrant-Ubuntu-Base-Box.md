# Create Vagrant Ubuntu Base Box

Created: 14.06.2015
This step by step was created on a Windows 8.1 box using Vagrant 1.7.2, Virtual Box 4.3.28 and Ubuntu server 15.04.

##Tools Required
- VirtualBox https://www.virtualbox.org/wiki/Downloads
- Vagrant http://www.vagrantup.com/downloads.html
- GIT and GIT Bash https://git-scm.com/downloads
- Cmder http://gooseberrycreative.com/cmder/

##Create Ubuntu VM
- Download the Ubuntu Server 15.04 from http://www.ubuntu.com/server
- Launch VirtualBox and create a new Ubuntu VM. Give it a descriptive name such as "vagrant_ubuntu", select Linux as the type and Ubuntu as the version.
- You can keep the Memory amount to default.
- Accept the default to create a virtual hard drive, use the VirtualBox VDI, keep dynamic allocation and set the size to 12Gb.
- Disable Audio and USB
- Ensure network adapter is configured as NAT.
- Under storage, select the CD drive and add the Ubuntu ISO.
- Now start the new VM.

##Install Centos Operating System
- Follow the installation GUI to configure regional and language setting as required.
- Set Hostname.
- Create user vagrant with password of vagrant (Required!) as this is a dev box don't encrypt the home directory.  
- Use default disk partition settings.
- Leave proxy blank.
- Leave as no automatic updates.
- Install OpenSSH server.
- Reboot when install is complete.

##Configure Ubuntu
###Updates and Software

    sudo su

Update and Upgrade

    apt-get update -y && apt-get upgrade -y


Install required apps

    apt-get install linux-headers-generic build-essential dkms -y

















-------Needs rewriting-------




Enable ntp and ssh

    systemctl enable sshd.service && systemctl enable ntpd.service


###Disable iptables and SElinux
I have removed this to make setup simpler for a local test machine. This is not recommended for production. 

Disable iptables

    systemctl disable iptables.service && systemctl disable ip6tables.service


Change Selinux to Permissive

    sed -i "s/^SELINUX=.*/SELINUX=permissive/" /etc/selinux/config


###Create Vagrant User and permissions
Create vagrant user and set password

    useradd -m vagrant && echo vagrant | passwd vagrant --stdin


Add vagrant to sudoers and remove requiretty

    sed -i "s/^\(Defaults.*requiretty\)/#\1/" /etc/sudoers && echo "vagrant ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers


Creare SSH directory and place vagrant keys

    mkdir /home/vagrant.ssh && curl https://raw.githubusercontent.com/mitchellh/vagrant/master/keys/vagrant.pub >> /home/vagrant/.ssh/authorized_keys


Change SSH directory owner and permissions

    chmod 600 /home/vagrant/.ssh/autorized_keys && chown -R vagrant:vagrant /home/vagrant/.ssh

###Virtualbox Addition Tools
This step is not required but can add additional functionality such as sharing host and guess directories.

First, reboot the system.

    shutdown -r now

Once restarted select devices from within the VirtualBox window and select "Insert Guest Additions CD Image" and then Mount the cdrom.

    mkdir /media/cdrom && mount /dev/cdrom /media/cdrom


Install the guest additions

    cd /media/cdrom && sudo ./VBoxLinuxAdditions.run




###Final Cleanup
Cleanup

    rm -rf /tmp/*
    yum clean all && history -c


Shutdown the VM

    shutdown -h now


## Package Image and Create First Vagrant Box
Open GIT bash and change to the directory where the .vbox file of the VM exists.

    cd ~/VirtualBox\ VMs/vagrant-centos7/

Package the new VM as a Vagrant box

    vagrant package --base vagrant-centos7 --output centos7.box

Add the new package to Vagrant


    vagrant box add centos7 centos7.box

Create a new directory to for the first vagrant machine

    mkdir -p ~/Vagrant/Test1

Change to this location

    cd ~/Vagrant/Test1

Initiate Vagrant to use the new CentOS image

    vagrant init centos7

Start new machine - You will get an error message relating to Vbox guest additions you can ignore this.

    vagrant up

SSH to new machine

    vagrant ssh