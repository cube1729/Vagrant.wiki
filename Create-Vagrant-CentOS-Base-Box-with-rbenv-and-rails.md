# Create Vagrant CentOS Base Box

Created: 17.06.2015


##Host Tools Required
- VirtualBox
- Vagrant

##Create Centos VM
- Download the CentOS minimum instal ISO from http://isoredirect.centos.org/centos/7/isos/x86_64/
- Launch VirtualBox and create a new Centos VM. Give it a descriptive name such as "vagrant-centos7", select Linux as the type and RedHat as the version.
- You can keep the Memory amount to default.
- Accept the default to create a virtual hard drive, use the VirtualBox VDI, keep dynamic allocation and change the default size to 16Gb (More if required).
- Disable Audio and USB
- Ensure network adaptor is configured as NAT.
- Under storage, select the CD drive and add the CentOS ISO.
- Now start the new VM.

##Install Centos Operating System
- At the Centos splash screen select Install CentOS 7.
- At the GUI install select the correct language.
- Select the installation destination and then start installation.
- Configure networking to DHCP on.
- Set the root password to vagrant.
- Create vagrant user with password of vagrant make administrator.
- Reboot when install is complete.

##Configure CentOS

###Updates and Software
Update and Upgrade

    yum update -y && yum upgrade -y


Install required apps

    yum install -y openssh-server ntp git gcc kernel-devel make wget bzip2 net-tools zlib zlib-devel gcc-c++ patch readline readline-devel libyaml-devel libffi-devel openssl-devel autoconf automake libtool bison curl sqlite-devel
gdbm-devel ncurses-devel

Enable ntp and ssh

    systemctl enable sshd.service && systemctl enable ntpd.service


###Disable iptables and SElinux
I have removed this to make setup simpler for a local test machine. This is not recommended for production. 

Disable iptables

    systemctl disable iptables.service && systemctl disable ip6tables.service

Please note: After yum upgrade iptables have been depreciated and firewalld is now used. 

    systemctl disable firewalld.service

Change Selinux to Permissive

    sed -i "s/^SELINUX=.*/SELINUX=permissive/" /etc/selinux/config


###Vagrant permissions

Add vagrant to sudoers and remove requiretty

    sed -i "s/^\(Defaults.*requiretty\)/#\1/" /etc/sudoers
    echo "vagrant ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers


Creare SSH directory and place vagrant keys

    mkdir /home/vagrant.ssh
    curl https://raw.githubusercontent.com/mitchellh/vagrant/master/keys/vagrant.pub >> /home/vagrant/.ssh/authorized_keys


Change SSH directory owner and permissions

    chmod 700 -r /home/vagrant.ssh
    chmod 600 /home/vagrant/.ssh/autorized_keys
    chown -R vagrant:vagrant /home/vagrant/.ssh
    

###Virtualbox Addition Tools
This step is not required but can add additional functionality such as sharing host and guess directories.

First, reboot the system.

    shutdown -r now

Once restarted select devices from within the VirtualBox window and select "Insert Guest Additions CD Image" and then Mount the cdrom.

    mkdir /media/cdrom && mount /dev/cdrom /media/cdrom


Install the guest additions

    cd /media/cdrom && sudo ./VBoxLinuxAdditions.

###Install rbenv Ruby and Rails

    git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
    git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
    echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
    echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bash_profile
    echo 'eval "$(rbenv init -)"' >> ~/.bash_profile

    rbenv install 2.2.2
    rbenv global 2.2.2

    gem install bundler
    gem install sqlite3 --no-rdoc --no-ri
    gem install rails --no-rdoc --no-ri
    
    rbenv rehash

    sudo yum -y install epel-release
    sudo yum install -y nodejs

###Configure prompt for git

   curl https://raw.githubusercontent.com/git/git/8976500cbbb13270398d3b3e07a17b8cc7bff43f/contrib/completion/git-prompt.sh > .git_prompt.sh

    chmod 700 .git_prompt.sh
   
    echo -e "#git prompt\nsource ~/.git_prompt.sh\n#terminal appearence\nexport PS1='\[\033[01;32m\]\h\[\033[01;34m\]:\w\[\033[01;33m\]$(__git_ps1)\[\033[01;34m\] \$\[\033[00m\]' >> .bashrc


###Final Cleanup
Cleanup

    umount /media/cdrom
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
