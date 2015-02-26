# Create Vagrant CentOS Base Box

Created: 23.02.2015
This step by step was created on a Windows 8.1 box using Vagrant 1.7.2, Virtual Box 4.3.22 and CentOS 7.0.1406 Minimum Install.

##Tools Required
- VirtualBox
- Vagrant
- GIT and GIT Bash

##Create Centos VM
- Download the CentOS minimum instal ISO from http://isoredirect.centos.org/centos/7/isos/x86_64/
- Launch VirtualBox and create a new Centos VM. Give it a descriptive name such as "vagrant-centos7", select Linux as the type and RedHat as the version.
- You can keep the Memory amount to default but I like to increase to 1024Mb.
- Accept the default to create a virtual hard drive, use the VirtualBox VDI, keep dynamic allocation and keep the default size of 8Gb.
- Disable Audio and USB
- Ensure network adaptor is configured as NAT.
- Under storage, select the CD drive and add the CentOS ISO.
- Now start the new VM.

##Install Centos Operating System
- At the Centos splash screen select Install CentOS 7.
- At the GUI install select the correct language.
- Select the installation destination and then start installation.
- Set the root password to vagrant but do not create any users.
- Reboot when install is complete.

##Configure CentOS
###Configure Networking
Identify the network interface - This code captures the NIC as a variable that is used later.

    ifc=`ls /etc/sysconfig/network-scripts/ifcfg-* | grep -v '\ifcfg-lo'`


Backup network config - Not essential just good practice. 

    cp $ifc $ifc.bak


Edit network config to remove the hardware address and ensure the interface is up on boot.

    sed -i "s/ONBOOT=no/ONBOOT=yes/" "$ifc"
    sed -i "/^HARDW/d" "$ifc"


Restart networking

    systemctl restart network.service


###Updates and Software
Update and Upgrade

    yum update -y && yum upgrade -y


Install required apps

    yum install -y openssh-server ntp git gcc kernel-devel make wget bzip2 net-tools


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
