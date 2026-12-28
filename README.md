# OpenStack Queens and Ironic: Manual Installation

> [!IMPORTANT]
> This repository is archived. Its content is maintained as legacy material in [OpenStack-Tutorial](https://github.com/henriqelol/OpenStack-Tutorial/tree/main/legacy/openstack-queens-ironic).
>
> Legacy content from 2018–2019 (OpenStack Queens, Ubuntu 16.04), kept for historical reference. Versions, commands and package repositories may no longer work.

This document follows, step by step and with links to the upstream documentation, the manual installation of OpenStack Queens and the [**Ironic**](https://docs.openstack.org/ironic/latest/) bare metal service, as it was carried out.

Every occurrence of `CHANGE_ME` in this guide and in the scripts must be replaced with a password of your choice before running the commands. Upstream-style placeholders such as `RABBIT_PASS`, `NEUTRON_PASS`, `IRONIC_PASSWORD` and `METADATA_SECRET` must be replaced as well.

## OpenStack Installation Guide

All documentation is based on the [OpenStack Installation Guide](https://docs.openstack.org/install-guide/), using the [**Queens**](https://www.openstack.org/software/queens/) release.

---

### Host server

The OpenStack installation used a server with the following configuration:

**Hardware:** CPU: 8 cores; memory: 16 GB; disk: 1 TB.
**Software:** operating system: Ubuntu 16.04.
**Tools used:**

- VirtualBox — *version 5.2.22 r126460 (Qt5.6.1)*.
- Vagrant — *version 2.2.1*.

> *The entire environment was installed over SSH with X11 forwarding (`ssh -X`).*

---

### [Environments created with VirtualBox/Vagrant](vagrant_virtualbox.md)

The VMs were created with [**Vagrant**](vagrant_virtualbox.md) or [**VirtualBox**](vagrant_virtualbox.md). To learn how to install and configure them, follow the steps in the linked document.

**VM configuration (controller/compute/block):**
CPU: 4 cores; memory: 10 GB; disk: 40 GB; network adapter 1: host-only (vboxnet0); bridged adapter: enp10f0.

---

### [Environment networking](https://docs.openstack.org/install-guide/environment-networking.html)

Host network layout, with interfaces and IP addresses.

![Network layout](https://docs.openstack.org/install-guide/_images/networklayout.png)

---

### [Controller](https://docs.openstack.org/install-guide/environment-networking-controller.html)

**Configure network interfaces**

1. Configure the first interface as the management interface:

```text
IP address: 10.0.0.11
Network mask: 255.255.255.0 (or /24)
Default gateway: 10.0.0.1
```

2. Configure the network interfaces by editing `/etc/network/interfaces`:

```text
auto enp0s3
iface enp0s3 inet manual
	up ifconfig $IFACE 10.0.0.11 up
        up ip link set $IFACE promisc on
        down ip link set $IFACE promisc off
        down ifconfig $IFACE down

auto enp0s8
iface enp0s8 inet dhcp
```

3. Reboot the system to apply the changes:

```bash
reboot
```

**Configure name resolution**

1. Set the hostname of the node to **controller**.

2. Edit `/etc/hosts`:

```text
127.0.0.1       localhost
#127.0.1.1       controller

#controller
10.0.0.11       controller
#compute
10.0.0.31       compute
#block
10.0.0.41       block
```

---

### [Compute](https://docs.openstack.org/install-guide/environment-networking-compute.html)

**Configure network interfaces**

1. Configure the first interface as the management interface:

```text
IP address: 10.0.0.31
Network mask: 255.255.255.0 (or /24)
Default gateway: 10.0.0.1
```

2. Configure the network interfaces by editing `/etc/network/interfaces`:

```text
auto enp0s3
iface enp0s3 inet manual
	up ifconfig $IFACE 10.0.0.31 up
        up ip link set $IFACE promisc on
        down ip link set $IFACE promisc off
        down ifconfig $IFACE down

auto enp0s8
iface enp0s8 inet dhcp
```

3. Reboot the system to apply the changes:

```bash
reboot
```

**Configure name resolution**

1. Set the hostname of the node to **compute**.

2. Edit `/etc/hosts`:

```text
127.0.0.1       localhost
#127.0.1.1       compute

#controller
10.0.0.11       controller
#compute
10.0.0.31       compute
#block
10.0.0.41       block
```

---

### [Block](https://docs.openstack.org/install-guide/environment-networking-storage-cinder.html)

**Configure network interfaces**

> Interface configuration for the **block** node: *follow the same steps as above, changing only the last octet of the IP address to 41*.

---

### [Verify connectivity](https://docs.openstack.org/install-guide/environment-networking-verify.html)

1. Test network access between the nodes by running the following commands on every node:

```bash
ping -c 4 controller
ping -c 4 compute
ping -c 4 block
```

---

### [Network Time Protocol (NTP)](https://docs.openstack.org/install-guide/environment-ntp.html)

To synchronize services correctly between nodes, install Chrony, an NTP implementation.

#### [Controller](https://docs.openstack.org/install-guide/environment-ntp-controller.html)

1. Install the package:

```bash
apt install chrony
```

2. Edit `/etc/chrony/chrony.conf`:

```text
server NTP_SERVER iburst
allow 10.0.0.0/24
```

> *Replace `NTP_SERVER` with a valid NTP server address.*

3. Restart the NTP service:

```bash
service chrony restart
```

#### [Other nodes](https://docs.openstack.org/install-guide/environment-ntp-other.html)

1. Install the package:

```bash
apt install chrony
```

2. Edit `/etc/chrony/chrony.conf`:

```text
server controller iburst
```

> *Comment out the line `pool 2.debian.pool.ntp.org offline iburst`.*

3. Restart the NTP service:

```bash
service chrony restart
```

#### [Verify operation](https://docs.openstack.org/install-guide/environment-ntp-verify.html)

1. Run the following command on every node:

```bash
chronyc sources
```

---

## [OpenStack packages for Ubuntu (Queens)](https://docs.openstack.org/install-guide/environment-packages-ubuntu.html)

**OpenStack Queens for Ubuntu 16.04 LTS:**

```bash
apt install software-properties-common
add-apt-repository cloud-archive:queens
```

#### Finalize the installation

1. Upgrade the packages on all nodes:

```bash
apt update && apt dist-upgrade
```

> If the upgrade process includes a new kernel, reboot the host to activate it.

2. Install the OpenStack client:

```bash
apt install python-openstackclient
```

---

### [SQL database](https://docs.openstack.org/install-guide/environment-sql-database-ubuntu.html)

The **OpenStack Queens** documentation uses MariaDB; this study used MySQL instead.
Instructions for both databases are provided below.

> *Run the commands for the database of your choice (MariaDB or MySQL) on the* **controller**.

#### MariaDB

1. Install the packages:

```bash
apt install mariadb-server python-pymysql
```

2. Create and edit `/etc/mysql/mariadb.conf.d/99-openstack.cnf`:

```ini
[mysqld]
bind-address = 10.0.0.11

default-storage-engine = innodb
innodb_file_per_table = on
max_connections = 4096
collation-server = utf8_general_ci
character-set-server = utf8
```

3. Restart the database service and choose a strong password:

```bash
service mysql restart
mysql_secure_installation
```

#### MySQL

1. Install the packages:

```bash
apt-get install mysql-server python-pymysql
```

2. Restart the database service:

```bash
service mysql restart
```

---

### [Message queue](https://docs.openstack.org/install-guide/environment-messaging-ubuntu.html)

> *Run the commands on the* **controller**.

1. Install the package:

```bash
apt install rabbitmq-server
```

2. Add the **openstack** user and grant it configure, write and read permissions:

```bash
rabbitmqctl add_user openstack CHANGE_ME
rabbitmqctl set_permissions openstack ".*" ".*" ".*"
```

3. Enable and start the RabbitMQ service:

```bash
systemctl enable rabbitmq-server.service
systemctl start rabbitmq-server.service
```

---

### [Memcached](https://docs.openstack.org/install-guide/environment-memcached.html)

> *Run the commands on the* **controller**.

1. Install the packages:

```bash
apt install memcached python-memcache
```

2. Edit `/etc/memcached.conf`:

```text
-l 10.0.0.11
```

> Replace the existing `-l 127.0.0.1` line.

3. Restart the service:

```bash
service memcached restart
```

---

### [etcd](https://docs.openstack.org/install-guide/environment-etcd-ubuntu.html)

> *Run the commands on the* **controller**.

1. Install the package:

```bash
apt install etcd
```

2. Edit `/etc/default/etcd`:

```ini
ETCD_NAME="controller"
ETCD_DATA_DIR="/var/lib/etcd"
ETCD_INITIAL_CLUSTER_STATE="new"
ETCD_INITIAL_CLUSTER_TOKEN="etcd-cluster-01"
ETCD_INITIAL_CLUSTER="controller=http://10.0.0.11:2380"
ETCD_INITIAL_ADVERTISE_PEER_URLS="http://10.0.0.11:2380"
ETCD_ADVERTISE_CLIENT_URLS="http://10.0.0.11:2379"
ETCD_LISTEN_PEER_URLS="http://0.0.0.0:2380"
ETCD_LISTEN_CLIENT_URLS="http://10.0.0.11:2379"
```

3. Enable and start the etcd service:

```bash
systemctl enable etcd
systemctl start etcd
```

---

## [Installing OpenStack services](https://docs.openstack.org/install-guide/openstack-services.html)

At a minimum, you need to install the following services, in the order listed below:

- Identity service — **Keystone**
- Image service — **Glance**
- Compute service — **Nova**
- Networking service — **Neutron**

After installing the minimal deployment services, it is also recommended to install the following components:

- Dashboard — **Horizon**
- Block Storage service — **Cinder**

---

### [Identity service — Keystone](https://docs.openstack.org/keystone/queens/install/)

> *Run the commands on the* **controller**.

#### Prerequisites

1. Connect to the database server and create the **keystone** database:

```bash
mysql -u root -pCHANGE_ME
```

```sql
CREATE DATABASE keystone;
GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'localhost' IDENTIFIED BY 'CHANGE_ME';
GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'%' IDENTIFIED BY 'CHANGE_ME';
exit;
```

#### Install and configure components

1. Install the packages:

```bash
apt install keystone  apache2 libapache2-mod-wsgi
```

2. Edit `/etc/keystone/keystone.conf`:

```ini
[database]
connection = mysql+pymysql://keystone:CHANGE_ME@controller/keystone

[token]
provider = fernet
```

> *Comment out or remove any other options in the `[database]` section.*

3. Populate the Identity service database:

```bash
su -s /bin/sh -c "keystone-manage db_sync" keystone
```

4. Initialize the Fernet key repositories:

```bash
keystone-manage fernet_setup --keystone-user keystone --keystone-group keystone
keystone-manage credential_setup --keystone-user keystone --keystone-group keystone
```

5. Bootstrap the Identity service:

```bash
keystone-manage bootstrap --bootstrap-password CHANGE_ME \
  --bootstrap-admin-url http://controller:5000/v3/ \
  --bootstrap-internal-url http://controller:5000/v3/ \
  --bootstrap-public-url http://controller:5000/v3/ \
  --bootstrap-region-id RegionOne
```

#### Configure the Apache HTTP server

1. Edit `/etc/apache2/apache2.conf`:

```text
ServerName controller
```

2. Restart the Apache service:

```bash
service apache2 restart
```

3. Configure the administrative account:

```bash
export OS_USERNAME=admin
export OS_PASSWORD=CHANGE_ME
export OS_PROJECT_NAME=admin
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_DOMAIN_NAME=Default
export OS_AUTH_URL=http://controller:5000/v3
export OS_IDENTITY_API_VERSION=3
```

### [Create a domain, projects, users and roles](https://docs.openstack.org/keystone/queens/install/keystone-users-ubuntu.html)

> Run the commands below on the **controller**.

1. Create a domain, a service project, a demo project and a user:

```bash
openstack domain create --description "An Example Domain" example
openstack project create --domain default --description "Service Project" service
openstack project create --domain default --description "Demo Project" demo
openstack user create --domain default --password CHANGE_ME demo
openstack role create user
openstack role add --project demo --user demo user
```

> *You can repeat this procedure to create additional projects and users.*

#### [Verify operation](https://docs.openstack.org/keystone/queens/install/keystone-verify-ubuntu.html)

1. Unset the temporary environment variables:

```bash
unset OS_AUTH_URL OS_PASSWORD
```

2. Run the following commands:

```bash
openstack --os-auth-url http://controller:5000/v3 \
  --os-project-domain-name Default --os-user-domain-name Default \
  --os-project-name admin --os-username admin token issue
```

```bash
openstack --os-auth-url http://controller:5000/v3 \
  --os-project-domain-name Default --os-user-domain-name Default \
  --os-project-name demo --os-username demo token issue
```

#### [Create OpenStack client environment scripts](https://docs.openstack.org/keystone/queens/install/keystone-openrc-ubuntu.html)

1. Create the `admin-openrc` and `demo-openrc` files.

2. Create and edit `admin-openrc`:

```bash
vim admin-openrc
```

```bash
export OS_PROJECT_DOMAIN_NAME=Default
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_NAME=admin
export OS_USERNAME=admin
export OS_PASSWORD=CHANGE_ME
export OS_AUTH_URL=http://controller:5000/v3
export OS_IDENTITY_API_VERSION=3
export OS_IMAGE_API_VERSION=2
```

3. Create and edit `demo-openrc`:

```bash
vim demo-openrc
```

```bash
export OS_PROJECT_DOMAIN_NAME=Default
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_NAME=demo
export OS_USERNAME=demo
export OS_PASSWORD=CHANGE_ME
export OS_AUTH_URL=http://controller:5000/v3
export OS_IDENTITY_API_VERSION=3
export OS_IMAGE_API_VERSION=2
```

#### Using the scripts

1. Load the scripts:

```bash
. admin-openrc
. demo-openrc
```

2. Request an authentication token:

```bash
openstack token issue
```

---

### [Image service — Glance](https://docs.openstack.org/glance/queens/install/)

#### [Install and configure](https://docs.openstack.org/glance/queens/install/install-ubuntu.html)

> Run the commands below on the **controller**.

1. To create the database, complete these steps:

```bash
mysql -u root -pCHANGE_ME
```

```sql
CREATE DATABASE glance;
GRANT ALL PRIVILEGES ON glance.* TO 'glance'@'localhost' IDENTIFIED BY 'CHANGE_ME';
GRANT ALL PRIVILEGES ON glance.* TO 'glance'@'%' IDENTIFIED BY 'CHANGE_ME';
exit;
```

2. Create the Glance service credentials with the commands below:

```bash
openstack user create --domain default --password CHANGE_ME glance
openstack role add --project service --user glance admin
openstack service create --name glance --description "OpenStack Image" image
openstack endpoint create --region RegionOne image public http://localhost:9292
openstack endpoint create --region RegionOne image internal http://localhost:9292
openstack endpoint create --region RegionOne image admin http://localhost:9292
```

> **Note:** the upstream guide (and `Ironic/Controller/glance.sh` in this folder) registers these endpoints as `http://controller:9292`. Endpoints registered with `localhost` are only reachable from the controller itself.

#### Install and configure components

1. Install the package:

```bash
apt install glance
```

2. Edit `/etc/glance/glance-api.conf`:

```ini
[database]
connection = mysql+pymysql://glance:CHANGE_ME@controller/glance

[keystone_authtoken]
auth_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = glance
password = CHANGE_ME

[paste_deploy]
flavor = keystone

[glance_store]
stores = file,http
default_store = file
filesystem_store_datadir = /var/lib/glance/images/
```

> *Comment out or remove any other options in the* `[keystone_authtoken]` *section.*

3. Edit `/etc/glance/glance-registry.conf`:

```ini
[database]
connection = mysql+pymysql://glance:CHANGE_ME@controller/glance

[keystone_authtoken]
auth_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = glance
password = CHANGE_ME

[paste_deploy]
flavor = keystone
```

4. Populate the Image service database:

```bash
su -s /bin/sh -c "glance-manage db_sync" glance
```

> *Ignore any deprecation messages in this output.*

#### Finalize the installation

1. Restart the Image services:

```bash
service glance-registry restart
service glance-api restart
```

#### [Verify operation](https://docs.openstack.org/glance/queens/install/verify.html)

1. Download the [CirrOS](http://launchpad.net/cirros) image:

```bash
wget http://download.cirros-cloud.net/0.4.0/cirros-0.4.0-x86_64-disk.img
```

2. Upload the image:

```bash
openstack image create "cirros" \
--file cirros-0.4.0-x86_64-disk.img \
--disk-format qcow2 --container-format bare \
--public
```

3. Confirm that the image was uploaded:

```bash
openstack image list
```

---

### [Compute service — Nova](https://docs.openstack.org/nova/queens/install/)

#### [Install and configure the controller node](https://docs.openstack.org/nova/queens/install/controller-install-ubuntu.html)

> Run the commands below on the **controller**.

1. To create the databases, complete these steps:

```bash
mysql -u root -pCHANGE_ME
```

```sql
CREATE DATABASE nova_api;
CREATE DATABASE nova;
CREATE DATABASE nova_cell0;

GRANT ALL PRIVILEGES ON nova_api.* TO 'nova'@'localhost' IDENTIFIED BY 'CHANGE_ME';
GRANT ALL PRIVILEGES ON nova_api.* TO 'nova'@'%' IDENTIFIED BY 'CHANGE_ME';
GRANT ALL PRIVILEGES ON nova.* TO 'nova'@'localhost' IDENTIFIED BY 'CHANGE_ME';
GRANT ALL PRIVILEGES ON nova.* TO 'nova'@'%' IDENTIFIED BY 'CHANGE_ME';
GRANT ALL PRIVILEGES ON nova_cell0.* TO 'nova'@'localhost' IDENTIFIED BY 'CHANGE_ME';
GRANT ALL PRIVILEGES ON nova_cell0.* TO 'nova'@'%' IDENTIFIED BY 'CHANGE_ME';
exit;
```

2. Create the Compute service credentials:

```bash
openstack user create --domain default --password CHANGE_ME nova
openstack role add --project service --user nova admin
openstack service create --name nova --description "OpenStack Compute" compute
openstack endpoint create --region RegionOne compute public http://localhost:8774/v2.1
openstack endpoint create --region RegionOne compute internal http://localhost:8774/v2.1
openstack endpoint create --region RegionOne compute admin http://localhost:8774/v2.1
openstack user create --domain default --password CHANGE_ME placement
openstack role add --project service --user placement admin
openstack service create --name placement --description "Placement API" placement
openstack endpoint create --region RegionOne placement public http://localhost:8778
openstack endpoint create --region RegionOne placement internal http://localhost:8778
openstack endpoint create --region RegionOne placement admin http://localhost:8778
```

> **Note:** the upstream guide (and `Ironic/Controller/nova.sh` in this folder) registers these endpoints with `controller` instead of `localhost` (for example, `http://controller:8774/v2.1` and `http://controller:8778`).

#### Install and configure components

1. Install the packages:

```bash
apt -y install nova-api nova-conductor nova-consoleauth nova-novncproxy nova-scheduler nova-placement-api
```

2. Edit `/etc/nova/nova.conf`:

```ini
[api_database]
connection = mysql+pymysql://nova:CHANGE_ME@controller/nova_api

[database]
connection = mysql+pymysql://nova:CHANGE_ME@controller/nova

[DEFAULT]
transport_url = rabbit://openstack:CHANGE_ME@controller
my_ip = 10.0.0.11
use_neutron = True
firewall_driver = nova.virt.firewall.NoopFirewallDriver

[api]
auth_strategy = keystone

[keystone_authtoken]
auth_url = http://controller:5000/v3
memcached_servers = controller:11211
auth_type = password
project_domain_name = default
user_domain_name = default
project_name = service
username = nova
password = CHANGE_ME

[vnc]
enabled = true
server_listen = $my_ip
server_proxyclient_address = $my_ip

[glance]
api_servers = http://controller:9292

[oslo_concurrency]
lock_path = /var/lib/nova/tmp

[placement]
os_region_name = RegionOne
project_domain_name = Default
project_name = service
auth_type = password
user_domain_name = Default
auth_url = http://controller:5000/v3
username = placement
password = CHANGE_ME
```

> *Comment out or remove any other options in the* `[keystone_authtoken]` *section.*

3. Run the following commands:

```bash
su -s /bin/sh -c "nova-manage api_db sync" nova
su -s /bin/sh -c "nova-manage cell_v2 map_cell0" nova
su -s /bin/sh -c "nova-manage cell_v2 create_cell --name=cell1 --verbose" nova
su -s /bin/sh -c "nova-manage db sync" nova
nova-manage cell_v2 list_cells
```

> **Note:** the original version of this guide showed the UUID `109e1d4b-536a-40d0-83c6-5f121b82b650` appended to the `create_cell` command. That value is the cell UUID printed by the command in the original environment, not an argument, so it has been removed from the command line.

4. Finalize the installation by restarting the services:

```bash
service nova-api restart
service nova-consoleauth restart
service nova-scheduler restart
service nova-conductor restart
service nova-novncproxy restart
```

#### [Install and configure the compute node](https://docs.openstack.org/nova/queens/install/compute-install.html)

> Run the commands below on the **compute** node.

1. Install the package:

```bash
apt install nova-compute
```

2. Edit `/etc/nova/nova.conf`:

```ini
[DEFAULT]
transport_url = rabbit://openstack:CHANGE_ME@controller
my_ip = MANAGEMENT_INTERFACE_IP_ADDRESS
use_neutron = True
firewall_driver = nova.virt.firewall.NoopFirewallDriver

[api]
auth_strategy = keystone

[keystone_authtoken]
auth_url = http://controller:5000/v3
memcached_servers = controller:11211
auth_type = password
project_domain_name = default
user_domain_name = default
project_name = service
username = nova
password = CHANGE_ME

[vnc]
enabled = True
server_listen = 0.0.0.0
server_proxyclient_address = $my_ip
novncproxy_base_url = http://controller:6080/vnc_auto.html

[glance]
api_servers = http://controller:9292

[oslo_concurrency]
lock_path = /var/lib/nova/tmp

[placement]
os_region_name = RegionOne
project_domain_name = Default
project_name = service
auth_type = password
user_domain_name = Default
auth_url = http://controller:5000/v3
username = placement
password = CHANGE_ME
```

> *Comment out or remove any other options in the* `[keystone_authtoken]` *section.*
> *Remove the* `log_dir` *option from the* `[DEFAULT]` *section.*

3. Finalize the installation by checking whether the node supports hardware acceleration:

```bash
egrep -c '(vmx|svm)' /proc/cpuinfo
```

4. If the command returns `0`, edit `/etc/nova/nova-compute.conf`:

```ini
[libvirt]
virt_type = qemu
```

5. Restart the service:

```bash
service nova-compute restart
```

#### Add the compute node to the cell database

> Run the commands below on the **controller**.

```bash
openstack compute service list --service nova-compute
su -s /bin/sh -c "nova-manage cell_v2 discover_hosts --verbose" nova
```

> Alternatively, you can set an appropriate discovery interval in `/etc/nova/nova.conf`:

```ini
[scheduler]
discover_hosts_in_cells_interval = 300
```

#### Verify operation

1. Run the commands below to list the services, catalog and images:

```bash
openstack compute service list
openstack catalog list
openstack image list
nova-status upgrade check
```

---

### [Networking service — Neutron](https://docs.openstack.org/neutron/queens/install/)

#### [Install and configure the controller node](https://docs.openstack.org/neutron/queens/install/controller-install-obs.html)

1. To create the database, complete these steps:

```bash
mysql -u root -pCHANGE_ME
```

```sql
CREATE DATABASE neutron;
GRANT ALL PRIVILEGES ON neutron.* TO 'neutron'@'localhost' IDENTIFIED BY 'CHANGE_ME';
GRANT ALL PRIVILEGES ON neutron.* TO 'neutron'@'%' IDENTIFIED BY 'CHANGE_ME';
exit;
```

2. To create the service credentials, complete these steps:

```bash
openstack user create --domain default --password-prompt neutron
openstack role add --project service --user neutron admin
openstack service create --name neutron --description "OpenStack Networking" network
openstack endpoint create --region RegionOne network public http://controller:9696
openstack endpoint create --region RegionOne network internal http://controller:9696
openstack endpoint create --region RegionOne network admin http://controller:9696
```

#### Configure networking options — controller

There are two networking options to choose from:

- [Networking option 1: Provider networks](https://docs.openstack.org/neutron/queens/install/controller-install-option1-ubuntu.html)
- [Networking option 2: Self-service networks](https://docs.openstack.org/neutron/queens/install/controller-install-option2-ubuntu.html)

---

### [Networking option 1: Provider networks](https://docs.openstack.org/neutron/queens/install/controller-install-option1-ubuntu.html)

#### Install the components

> Run the commands below on the **controller**.

1. Install the packages:

```bash
apt install neutron-server neutron-plugin-ml2 \
neutron-linuxbridge-agent neutron-dhcp-agent \
neutron-metadata-agent
```

2. Edit `/etc/neutron/neutron.conf`:

```ini
[database]
connection = mysql+pymysql://neutron:CHANGE_ME@controller/neutron

[DEFAULT]
core_plugin = ml2
service_plugins =
transport_url = rabbit://openstack:CHANGE_ME@controller
auth_strategy = keystone
notify_nova_on_port_status_changes = true
notify_nova_on_port_data_changes = true

[keystone_authtoken]
auth_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = default
user_domain_name = default
project_name = service
username = neutron
password = CHANGE_ME

[nova]
auth_url = http://controller:5000
auth_type = password
project_domain_name = default
user_domain_name = default
region_name = RegionOne
project_name = service
username = nova
password = CHANGE_ME
```

> *Comment out or remove any other options in the* `[keystone_authtoken]` *section.*

#### Configure the Modular Layer 2 (ML2) plug-in

1. Edit `/etc/neutron/plugins/ml2/ml2_conf.ini`:

```ini
[ml2]
type_drivers = flat,vlan
tenant_network_types =
mechanism_drivers = linuxbridge
extension_drivers = port_security

[securitygroup]
enable_ipset = true
```

#### Configure the Linux bridge agent

1. Edit `/etc/neutron/plugins/ml2/linuxbridge_agent.ini`:

```ini
[linux_bridge]
physical_interface_mappings = provider:PROVIDER_INTERFACE_NAME

[vxlan]
enable_vxlan = false

[securitygroup]
enable_security_group = true
firewall_driver = neutron.agent.linux.iptables_firewall.IptablesFirewallDriver
```

2. Ensure that your Linux kernel supports network bridge filters by verifying that both of the following `sysctl` values are set to 1:

```text
net.bridge.bridge-nf-call-iptables
net.bridge.bridge-nf-call-ip6tables
```

#### Configure the DHCP agent

1. Edit `/etc/neutron/dhcp_agent.ini`:

```ini
[DEFAULT]
interface_driver = linuxbridge
dhcp_driver = neutron.agent.linux.dhcp.Dnsmasq
enable_isolated_metadata = true
```

> Return to the networking controller node configuration.

---

### [Networking option 2: Self-service networks](https://docs.openstack.org/neutron/queens/install/controller-install-option2-ubuntu.html)

#### Install the components

> Run the commands below on the **controller**.

1. Install the packages:

```bash
apt install neutron-server neutron-plugin-ml2 \
neutron-linuxbridge-agent neutron-l3-agent neutron-dhcp-agent \
neutron-metadata-agent
```

2. Edit `/etc/neutron/neutron.conf`:

```ini
[database]
connection = mysql+pymysql://neutron:CHANGE_ME@controller/neutron

[DEFAULT]
core_plugin = ml2
service_plugins = router
allow_overlapping_ips = true
transport_url = rabbit://openstack:CHANGE_ME@controller
auth_strategy = keystone
notify_nova_on_port_status_changes = true
notify_nova_on_port_data_changes = true

[keystone_authtoken]
auth_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = default
user_domain_name = default
project_name = service
username = neutron
password = CHANGE_ME

[nova]
auth_url = http://controller:5000
auth_type = password
project_domain_name = default
user_domain_name = default
region_name = RegionOne
project_name = service
username = nova
password = CHANGE_ME
```

> *Comment out or remove any other options in the* `[keystone_authtoken]` *section.*

#### Configure the Modular Layer 2 (ML2) plug-in

1. Edit `/etc/neutron/plugins/ml2/ml2_conf.ini`:

```ini
[ml2]
type_drivers = flat,vlan,vxlan
tenant_network_types = vxlan
mechanism_drivers = linuxbridge,l2population
extension_drivers = port_security

[ml2_type_flat]
flat_networks = provider

[ml2_type_vxlan]
vni_ranges = 1:1000

[securitygroup]
enable_ipset = true
```

#### Configure the Linux bridge agent

1. Edit `/etc/neutron/plugins/ml2/linuxbridge_agent.ini`:

```ini
[linux_bridge]
physical_interface_mappings = provider:PROVIDER_INTERFACE_NAME

[vxlan]
enable_vxlan = true
local_ip = OVERLAY_INTERFACE_IP_ADDRESS
l2_population = true

[securitygroup]
enable_security_group = true
firewall_driver = neutron.agent.linux.iptables_firewall.IptablesFirewallDriver
```

2. Ensure that your Linux kernel supports network bridge filters by verifying that both of the following `sysctl` values are set to 1:

```text
net.bridge.bridge-nf-call-iptables
net.bridge.bridge-nf-call-ip6tables
```

#### Configure the layer-3 agent

1. Edit `/etc/neutron/l3_agent.ini`:

```ini
[DEFAULT]
interface_driver = linuxbridge
```

#### Configure the DHCP agent

1. Edit `/etc/neutron/dhcp_agent.ini`:

```ini
[DEFAULT]
interface_driver = linuxbridge
dhcp_driver = neutron.agent.linux.dhcp.Dnsmasq
enable_isolated_metadata = true
```

> Return to the networking controller node configuration.

---

#### Configure the metadata agent

1. Edit `/etc/neutron/metadata_agent.ini`:

```ini
[DEFAULT]
nova_metadata_host = controller
metadata_proxy_shared_secret = METADATA_SECRET
```

#### Configure the Compute service to use the Networking service

1. Edit `/etc/nova/nova.conf`:

```ini
[neutron]
url = http://controller:9696
auth_url = http://controller:5000
auth_type = password
project_domain_name = default
user_domain_name = default
region_name = RegionOne
project_name = service
username = neutron
password = CHANGE_ME
service_metadata_proxy = true
metadata_proxy_shared_secret = METADATA_SECRET
```

#### Finalize the installation

1. Populate the database:

```bash
su -s /bin/sh -c "neutron-db-manage --config-file /etc/neutron/neutron.conf \
--config-file /etc/neutron/plugins/ml2/ml2_conf.ini upgrade head" neutron
```

2. Restart the Compute API service:

```bash
service nova-api restart
```

3. Restart the Networking services (for both networking options):

```bash
service neutron-server restart
service neutron-linuxbridge-agent restart
service neutron-dhcp-agent restart
service neutron-metadata-agent restart
```

4. For **networking option 2**, also restart the layer-3 service:

```bash
service neutron-l3-agent restart
```

---

#### [Install and configure the compute node](https://docs.openstack.org/neutron/queens/install/compute-install-ubuntu.html)

> Run the commands below on the **compute** node.

1. Install the package:

```bash
apt install neutron-linuxbridge-agent
```

2. Edit `/etc/neutron/neutron.conf`:

```ini
[DEFAULT]
transport_url = rabbit://openstack:RABBIT_PASS@controller
auth_strategy = keystone

[keystone_authtoken]
auth_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = default
user_domain_name = default
project_name = service
username = neutron
password = NEUTRON_PASS
```

> Comment out or remove any other options in the `[keystone_authtoken]` section.

#### Configure networking options — compute

Choose the same networking option that you chose for the controller node:

- [Networking option 1: Provider networks](https://docs.openstack.org/neutron/queens/install/compute-install-option1-ubuntu.html)
- [Networking option 2: Self-service networks](https://docs.openstack.org/neutron/queens/install/compute-install-option2-ubuntu.html)

---

### [Networking option 1: Provider networks](https://docs.openstack.org/neutron/queens/install/compute-install-option1-ubuntu.html)

#### Configure the Linux bridge agent

1. Edit `/etc/neutron/plugins/ml2/linuxbridge_agent.ini`:

```ini
[linux_bridge]
physical_interface_mappings = provider:PROVIDER_INTERFACE_NAME

[vxlan]
enable_vxlan = true
local_ip = OVERLAY_INTERFACE_IP_ADDRESS
l2_population = true

[securitygroup]
enable_security_group = true
firewall_driver = neutron.agent.linux.iptables_firewall.IptablesFirewallDriver
```

> **Note:** for provider networks (option 1), the upstream guide sets `enable_vxlan = false` in the `[vxlan]` section and does not use `local_ip` or `l2_population`. The settings above match option 2.

2. Ensure that your Linux kernel supports network bridge filters by verifying that both of the following `sysctl` values are set to 1:

```text
net.bridge.bridge-nf-call-iptables
net.bridge.bridge-nf-call-ip6tables
```

> Return to the networking compute node configuration.

---

### [Networking option 2: Self-service networks](https://docs.openstack.org/neutron/queens/install/compute-install-option2-ubuntu.html)

#### Configure the Linux bridge agent

1. Edit `/etc/neutron/plugins/ml2/linuxbridge_agent.ini`:

```ini
[linux_bridge]
physical_interface_mappings = provider:PROVIDER_INTERFACE_NAME

[vxlan]
enable_vxlan = true
local_ip = OVERLAY_INTERFACE_IP_ADDRESS
l2_population = true

[securitygroup]
enable_security_group = true
firewall_driver = neutron.agent.linux.iptables_firewall.IptablesFirewallDriver
```

2. Ensure that your Linux kernel supports network bridge filters by verifying that both of the following `sysctl` values are set to 1:

```text
net.bridge.bridge-nf-call-iptables
net.bridge.bridge-nf-call-ip6tables
```

> Return to the networking compute node configuration.

---

#### Configure the Compute service to use the Networking service

3. Edit `/etc/nova/nova.conf`:

```ini
[neutron]
url = http://controller:9696
auth_url = http://controller:5000
auth_type = password
project_domain_name = default
user_domain_name = default
region_name = RegionOne
project_name = service
username = neutron
password = CHANGE_ME
```

4. Finalize the installation:

```bash
service nova-compute restart
service neutron-linuxbridge-agent restart
```

### Verify operation

1. Run the following command:

```bash
openstack extension list --network
```

2. For **networking option 1**, run:

```bash
openstack network agent list
```

> The output should show three agents on the controller node and one agent on each compute node.

3. For **networking option 2**, run:

```bash
openstack network agent list
```

> The output should show four agents on the controller node and one agent on each compute node.

---

### [Dashboard — Horizon](https://docs.openstack.org/horizon/queens/install/)

#### [Install and configure](https://docs.openstack.org/horizon/queens/install/install-ubuntu.html)

> Run the commands below on the **controller**.

1. Install the package:

```bash
apt install openstack-dashboard
```

2. Edit `/etc/openstack-dashboard/local_settings.py`:

```python
OPENSTACK_HOST = "controller"
ALLOWED_HOSTS = ['one.example.com', 'two.example.com']

SESSION_ENGINE = 'django.contrib.sessions.backends.cache'

CACHES = {
    'default': {
         'BACKEND': 'django.core.cache.backends.memcached.MemcachedCache',
         'LOCATION': 'controller:11211',
    }
}

OPENSTACK_KEYSTONE_URL = "http://%s:5000/v3" % OPENSTACK_HOST

OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True

OPENSTACK_API_VERSIONS = {
    "identity": 3,
    "image": 2,
    "volume": 2,
}

OPENSTACK_KEYSTONE_DEFAULT_DOMAIN = "Default"

OPENSTACK_KEYSTONE_DEFAULT_ROLE = "user"
```

- Do not edit the **ALLOWED_HOSTS** parameter under the Ubuntu configuration section.
- **ALLOWED_HOSTS** can also be `['*']` to accept all hosts. This may be useful for development work, but it is potentially insecure and must not be used in production.

> Comment out any other session storage configuration.

- If you chose networking option 1, disable support for layer-3 networking services:

```python
OPENSTACK_NEUTRON_NETWORK = {
    ...
    'enable_router': False,
    'enable_quotas': False,
    'enable_ipv6': False,
    'enable_distributed_router': False,
    'enable_ha_router': False,
    'enable_lb': False,
    'enable_firewall': False,
    'enable_vpn': False,
    'enable_fip_topology_check': False,
}
```

```python
TIME_ZONE = "TIME_ZONE"
```

> Replace [TIME_ZONE](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) with an appropriate time zone identifier.

3. Edit `/etc/apache2/conf-available/openstack-dashboard.conf`:

```text
WSGIApplicationGroup %{GLOBAL}
```

#### Finalize the installation

1. Reload the web server configuration:

```bash
service apache2 reload
```

### [Verify operation](https://docs.openstack.org/horizon/queens/install/verify-ubuntu.html)

Access the dashboard with a web browser at `http://controller/horizon`.
Authenticate as the **admin** or **demo** user with the **default** domain credentials.

---

### [Block Storage service — Cinder](https://docs.openstack.org/cinder/queens/install/)

#### [Install and configure the storage node](https://docs.openstack.org/cinder/queens/install/cinder-storage-install-ubuntu.html)

> Perform these steps on the **block** node.

1. Install the supporting utility packages:

```bash
apt install lvm2 thin-provisioning-tools
```

2. Create the LVM physical volume and volume group on `/dev/sdb`:

```bash
pvcreate /dev/sdb
vgcreate cinder-volumes /dev/sdb
```

3. Edit `/etc/lvm/lvm.conf`:

```text
devices {
filter = [ "a/sdb/", "r/.*/"]
```

### Install and configure components

1. Install the package:

```bash
apt install cinder-volume
```

2. Edit `/etc/cinder/cinder.conf`:

```ini
[database]
connection = mysql+pymysql://cinder:CHANGE_ME@controller/cinder

[DEFAULT]
transport_url = rabbit://openstack:CHANGE_ME@controller
auth_strategy = keystone
my_ip = 10.0.0.41
enabled_backends = lvm
glance_api_servers = http://controller:9292

[keystone_authtoken]
auth_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_id = default
user_domain_id = default
project_name = service
username = cinder
password = CHANGE_ME

[lvm]
volume_driver = cinder.volume.drivers.lvm.LVMVolumeDriver
volume_group = cinder-volumes
iscsi_protocol = iscsi
iscsi_helper = tgtadm

[oslo_concurrency]
lock_path = /var/lib/cinder/tmp
```

> *Comment out or remove any other options in the* `[keystone_authtoken]` *section.*

#### Finalize the installation

1. Restart the services:

```bash
service tgt restart
service cinder-volume restart
```

### [Install and configure the controller node](https://docs.openstack.org/cinder/queens/install/cinder-controller-install-ubuntu.html)

> Perform these steps on the **controller**.

1. To create the database, complete these steps:

```bash
mysql -u root -pCHANGE_ME
```

```sql
CREATE DATABASE cinder;
GRANT ALL PRIVILEGES ON cinder.* TO 'cinder'@'localhost' IDENTIFIED BY 'CHANGE_ME';
GRANT ALL PRIVILEGES ON cinder.* TO 'cinder'@'%' IDENTIFIED BY 'CHANGE_ME';
exit;
```

2. To create the service credentials, complete these steps:

```bash
openstack user create --domain default --password-prompt cinder
openstack role add --project service --user cinder admin
openstack service create --name cinderv2 --description "OpenStack Block Storage" volumev2
openstack service create --name cinderv3 --description "OpenStack Block Storage" volumev3
openstack endpoint create --region RegionOne volumev2 public http://controller:8776/v2/%\(project_id\)s
openstack endpoint create --region RegionOne volumev2 internal http://controller:8776/v2/%\(project_id\)s
openstack endpoint create --region RegionOne volumev2 admin http://controller:8776/v2/%\(project_id\)s
openstack endpoint create --region RegionOne volumev3 public http://controller:8776/v3/%\(project_id\)s
openstack endpoint create --region RegionOne volumev3 internal http://controller:8776/v3/%\(project_id\)s
openstack endpoint create --region RegionOne volumev3 admin http://controller:8776/v3/%\(project_id\)s
```

#### Install and configure components

1. Install the packages:

```bash
apt install cinder-api cinder-scheduler
```

2. Edit `/etc/cinder/cinder.conf`:

```ini
[database]
connection = mysql+pymysql://cinder:CHANGE_ME@controller/cinder

[DEFAULT]
transport_url = rabbit://openstack:CHANGE_ME@controller
auth_strategy = keystone
my_ip = 10.0.0.11

[keystone_authtoken]
auth_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_id = default
user_domain_id = default
project_name = service
username = cinder
password = CHANGE_ME

[oslo_concurrency]
lock_path = /var/lib/cinder/tmp
```

3. Populate the Block Storage database:

```bash
su -s /bin/sh -c "cinder-manage db sync" cinder
```

4. Edit `/etc/nova/nova.conf`:

```ini
[cinder]
os_region_name = RegionOne
```

#### Finalize the installation

1. Restart the services:

```bash
service nova-api restart
service cinder-scheduler restart
service apache2 restart
```

### [Install and configure the backup service (optional)](https://docs.openstack.org/cinder/queens/install/cinder-backup-install-ubuntu.html)

> Perform these steps on the **block** node.

1. Install the package:

```bash
apt install cinder-backup
```

2. Edit `/etc/cinder/cinder.conf`:

```ini
[DEFAULT]
backup_driver = cinder.backup.drivers.swift
backup_swift_url = SWIFT_URL
```

3. Run the following command to obtain the value for `SWIFT_URL`:

```bash
openstack catalog show object-store
```

#### Finalize the installation

1. Restart the Block Storage backup service:

```bash
service cinder-backup restart
```

### [Verify Cinder operation](https://docs.openstack.org/cinder/queens/install/cinder-verify.html)

1. Verify the operation of the Block Storage service:

```bash
openstack volume service list
```

---

## [Completing the Ironic installation](https://docs.openstack.org/ironic/queens/install/install-ubuntu.html)

1. Configure the database:

```bash
mysql -u root -pCHANGE_ME
```

```sql
CREATE DATABASE ironic CHARACTER SET utf8;
GRANT ALL PRIVILEGES ON ironic.* TO 'ironic'@'localhost' \
       IDENTIFIED BY 'CHANGE_ME';
GRANT ALL PRIVILEGES ON ironic.* TO 'ironic'@'%' \
       IDENTIFIED BY 'CHANGE_ME';
exit;
```

2. Install the packages:

```bash
apt-get install ironic-api ironic-conductor python-ironicclient
```

3. Edit `/etc/ironic/ironic.conf`:

```ini
[database]
connection=mysql+pymysql://ironic:CHANGE_ME@DB_IP/ironic?charset=utf8

[DEFAULT]
transport_url = rabbit://RPC_USER:RPC_PASSWORD@RPC_HOST:RPC_PORT/
auth_strategy=keystone

[keystone_authtoken]
auth_type=password
www_authenticate_uri=http://PUBLIC_IDENTITY_IP:5000
auth_url=http://PRIVATE_IDENTITY_IP:35357
username=ironic
password=IRONIC_PASSWORD
project_name=service
project_domain_name=Default
user_domain_name=Default
```

> Replace **PUBLIC_IDENTITY_IP** with the public IP address of the Identity server and
> **PRIVATE_IDENTITY_IP** with the private IP address of the Identity server.

4. Create the Bare Metal service database tables:

```bash
ironic-dbsync --config-file /etc/ironic/ironic.conf create_schema
```

5. Restart the ironic-api service:

```bash
sudo service ironic-api restart
```

### Configuring ironic-api behind mod_wsgi

1. Install the Apache service:

```bash
apt-get install apache2
```

2. Copy the `etc/apache2/ironic` file (from the Ironic source tree):

```bash
cp etc/apache2/ironic /etc/apache2/sites-available/ironic.conf
```

3. Edit the copied file `<apache-configuration-dir>/ironic.conf`:

- Modify the **WSGIDaemonProcess**, **APACHE_RUN_USER** and **APACHE_RUN_GROUP** directives to set the user and group to an appropriate user on your server.
- Modify the **WSGIScriptAlias** directive to point to the automatically generated `ironic-api-wsgi` script located in the `IRONIC_BIN` directory.
- Modify the **Directory** directive to set the path to the Ironic API code.
- Modify **ErrorLog** and **CustomLog** to point to the correct log directory.

> The `ironic-api-wsgi` file is generated automatically by pbr and is available in the `IRONIC_BIN` directory. It must not be modified.

4. Enable the Apache ironic site and reload:

```bash
sudo a2ensite ironic
sudo service apache2 reload
```

#### Configuring the ironic-conductor service

1. Replace `HOST_IP` with the IP address of the conductor host:

```ini
[DEFAULT]
my_ip=HOST_IP
```

2. Configure the database location:

```ini
[database]
connection=mysql+pymysql://ironic:CHANGE_ME@DB_IP/ironic?charset=utf8
```

3. Configure the ironic-conductor service to use the RabbitMQ message broker by setting the following option:

```ini
[DEFAULT]
transport_url = rabbit://RPC_USER:RPC_PASSWORD@RPC_HOST:RPC_PORT/
```

4. Configure credentials for accessing other OpenStack services:

- `[neutron]` — to access the OpenStack Networking service
- `[glance]` — to access the OpenStack Image service
- `[swift]` — to access the OpenStack Object Storage service
- `[inspector]` — to access the OpenStack Bare Metal Introspection service
- `[service_catalog]` — a special section holding the credentials that the Bare Metal service uses to discover its own API URL endpoint, as registered in the OpenStack Identity service catalog

> The configuration is not included here because it depends on your requirements. For details, see the [upstream documentation](https://docs.openstack.org/ironic/queens/install/install-ubuntu.html).

5. Restart the ironic-conductor service:

```bash
sudo service ironic-conductor restart
```
