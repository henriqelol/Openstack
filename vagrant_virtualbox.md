# Installing Vagrant and VirtualBox

The proposed environment uses [Vagrant](https://www.vagrantup.com/) and [VirtualBox](https://www.virtualbox.org/).
For each machine described in the [README](README.md), a VM was created, its network interfaces were configured, and the VM was exported as an **.ova file**.
To create another machine later, simply import the **.ova file**.

To use a VM's graphical interface, you only need SSH access with X11 forwarding: `ssh -X user@machine-ip`

> This guide covers the installation of Vagrant **2.2.1** and VirtualBox **5.2.22** on **Ubuntu Linux**.

## System update

1. Obtain root privileges to run the following commands: `sudo su`.
2. Update the system:

   ```bash
   apt-get update && apt-get dist-upgrade && apt-get autoremove
   ```

3. Check whether your system is 32-bit or 64-bit:

   ```bash
   uname -m
   ```

---

## Installing VirtualBox

### Remove older VirtualBox versions

```bash
apt-get remove virtualbox-\*
apt-get purge virtualbox-\*
rm ~/"VirtualBox VMs" -Rf
rm ~/.config/VirtualBox/ -Rf
```

### Add the VirtualBox repository signing keys

```bash
wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | apt-key add -
wget -q https://www.virtualbox.org/download/oracle_vbox.asc -O- | apt-key add -
```

### Add the VirtualBox repository and install

```bash
sh -c 'echo "deb http://download.virtualbox.org/virtualbox/debian $(lsb_release -sc) contrib" >> /etc/apt/sources.list'
apt-get update
apt-get install virtualbox-5.2
```

> If a newer version is available, change the `-5.2` suffix accordingly.

---

### Creating a VM from the command line

1. [Download the example operating system: Ubuntu Server 16.04](http://releases.ubuntu.com/16.04/)

   ```bash
   wget http://releases.ubuntu.com/16.04/ubuntu-16.04.4-server-amd64.iso
   ```

2. Create the VM:

   - Create a directory to store the VM:

     ```bash
     mkdir /media/vm/maquinas/
     ```

   - Create a VM named **TestMachine** with the **Ubuntu 64-bit** OS type inside the **/media/vm/maquinas/** directory:

     ```bash
     VBoxManage createvm --name TestMachine --ostype Ubuntu_64 --register --basefolder /media/vm/maquinas/
     ```

   - Change some parameters with the `modifyvm` command.
   - Set the number of CPUs to **2**, memory to **1024 MB**, video memory to **9 MB**, and one network adapter in **NAT** mode on eth0:

     ```bash
     VBoxManage modifyvm "TestMachine" --cpus 2 --memory 1024 --vram 9 --nic1 nat
     ```

   - Create a 10 GB disk in the file `TestMachine-10gb.vdi`:

     ```bash
     VBoxManage createhd --filename /media/vm/hds/TestMachine-10gb.vdi --size 10240 --format VDI --variant Standard
     ```

   - Attach the disk to the VM:

     ```bash
     VBoxManage storagectl TestMachine --name "TestMachine SATA" --add sata --bootable on
     VBoxManage storageattach TestMachine --storagectl "TestMachine SATA" --port 0 --device 0 --type hdd --medium /media/vm/hds/TestMachine-10gb.vdi
     ```

   - Add an IDE controller to the VM:

     ```bash
     VBoxManage storagectl TestMachine --name "IDE TestMachine" --add ide
     ```

   - Attach the installation ISO image:

     ```bash
     VBoxManage storageattach TestMachine --storagectl "IDE TestMachine" --port 0  --device 0 --type dvddrive --medium ~/ubuntu-16.04.4-server-amd64.iso
     ```

   - Start the VM:

     ```bash
     VBoxManage startvm TestMachine
     ```

   - After the operating system is installed, you can start the VM in headless mode:

     ```bash
     VBoxHeadless --startvm TestMachine
     ```

For more information, see the [VBoxManage documentation](https://www.virtualbox.org/manual/ch08.html).

---

### Environment networking and connectivity verification

The following steps are described in the [README](README.md), in the sections [Environment networking](https://docs.openstack.org/install-guide/environment-networking.html) and [Connectivity verification](https://docs.openstack.org/install-guide/environment-networking-verify.html).

The steps above are enough to build the proposed environment. However, developers who are not familiar with the VirtualBox command-line tools remain dependent on the graphical interface.

Another well-documented tool that simplifies creating VMs on VirtualBox is **Vagrant**.
**Vagrant** is a tool that simplifies the creation and configuration of virtual machine environments, on both VirtualBox and VMware.

---

## Installing Vagrant

### Remove older Vagrant versions

```bash
apt remove vagrant
apt purge vagrant
rm -rf /opt/vagrant
rm -f /usr/bin/vagrant
```

### Download and install Vagrant

Before installing, check the latest [Vagrant release](https://releases.hashicorp.com/vagrant/).

```bash
wget https://releases.hashicorp.com/vagrant/2.2.1/vagrant_2.2.1_x86_64.deb
dpkg -i vagrant_2.2.1_x86_64.deb
vagrant -v
which vagrant
```

Vagrant creates VMs from **boxes**. For more details, see the [documentation](https://www.vagrantup.com/docs/index.html).

---

## Basic Vagrant commands

### Box

- Add a new box to your local box list:
  - `vagrant box add name url`
- List the available boxes:
  - `vagrant box list`
- Remove a box from the list:
  - `vagrant box remove name`

### Init

- Create a `Vagrantfile` configured with the box given in `[box-name]`. If the box has not been added yet, you must also provide `[box-url]` so that it can be downloaded:
  - `vagrant init [box-name] [box-url]`

### Up

- Create and start the instance after running `vagrant init`:
  - `vagrant up`

### Reload

- Restart the active box instance:
  - `vagrant reload`

### Suspend

- Suspend the active instance, saving its current state:
  - `vagrant suspend`

### Resume

- Resume an instance previously suspended with `vagrant suspend`:
  - `vagrant resume`

### Halt

- Gracefully shut down the active instance, stopping all processes first:
  - `vagrant halt`
  - `vagrant halt name_vm`

### Destroy

- Destroy the active instance:
  - `vagrant destroy`

### SSH

- Connect to the active instance over SSH:
  - `vagrant ssh`

### Status

- Show the current status of the instance:
  - `vagrant status`
- Show the current status of all instances (stopped, running, suspended, etc.):
  - `vagrant global-status`

### Global-Status --Prune

- Remove stale VM entries:
  - `vagrant global-status --prune`

### Destroy all VMs

```bash
for i in `vagrant global-status | grep virtualbox | awk '{ print $1 }'` ; do vagrant destroy $i ; done
```

---

## Creating the OpenStack environment with Vagrant

### Import the box

```bash
vagrant box add ubuntu/xenial64
```

### List the imported boxes

```bash
vagrant box list
```

### Create the Vagrantfile (environment configuration file)

```bash
vagrant init
```

> The `Vagrantfile` describes the entire structure of the VMs.

### Edit the Vagrantfile

```bash
vim Vagrantfile
```

### Create the VMs

```bash
vagrant up
```

> If the `Vagrantfile` defines more than one machine and you only want to start one of them, pass the machine name to **up**:
>
> `vagrant up name_vm`
>
> To see debug output during **up**, add the `--debug` option:
>
> `vagrant up name_vm --debug`

### Access a VM

`vagrant ssh` or `vagrant ssh name_vm`

### Vagrantfile for the controller, compute and block machines

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

ENV["LC_ALL"] = "en_US.UTF-8"

Vagrant.configure("2") do |config|

  ############### start controller ###############
    config.vm.define "controller" do |controller|
      controller.vm.box = "ubuntu/xenial64"
      controller.vm.hostname = 'controller'
      controller.vm.network "private_network", ip: "10.0.0.11"
      controller.vm.network "public_network"

      controller.vm.provider "virtualbox" do |vb|
        vb.memory = "10240"
        vb.cpus = "4"
      end
    end
  ############### end controller ###############

  ############### start compute ###############
    config.vm.define "compute" do |compute|
      compute.vm.box = "ubuntu/xenial64"
      compute.vm.hostname = 'compute'
      compute.vm.network "private_network", ip: "10.0.0.31"
      compute.vm.network "public_network"

      compute.vm.provider "virtualbox" do |vb|
        vb.memory = "10240"
        vb.cpus = "4"
      end
    end
  ############### end compute ###############

  ############### start block ###############
    config.vm.define "block" do |block|
      block.vm.box = "ubuntu/xenial64"
      block.vm.hostname = 'block'
      block.vm.network "private_network", ip: "10.0.0.42"
      block.vm.network "public_network"

      block.vm.provider "virtualbox" do |vb|
        vb.memory = "10240"
        vb.cpus = "4"
      end
    end
  ############### end block ###############
end
```
