## Prerequisites
* Install Vagrant:                   http://www.vagrantup.com
* Install Virtual Box:               https://www.virtualbox.org/wiki/Downloads
* Download XDATA VM 
   * (xdata-0.2.1.box): http://sotera.github.io/xdata-vm/ 
   * _Note: **huge** 4GB file - see if we can slim that down._
   * _Note: Use IE / Firefox. Chrome may fail at the end of the download._
   * Tested 2021-07-16.

_See the XDATA VM wiki for baseline software if installing or setting up on your own machine._

## Load VM into Vagrant
This is three steps:

1. Go to the folder with the data-[version].box file.
 
2. Add the XDATA VM box definition to Vagrant:
```zsh
% vagrant box add  xdata-vm-[version]  [path_to_file]/xdata-[version].box
```

3. Initialize a new VM based on the XDATA VM box configuration.
```zsh
% vagrant init xdata-vm-[version]
```

## Example
```zsh
(base) ~/vm/xdata-vm-0.2.1 % vagrant box add xdata-vm-0.2.1 xdata-0.2.1.box
==> box: Box file was not detected as metadata. Adding it directly...
==> box: Adding box 'xdata-vm-0.2.1' (v0) for provider: 
    box: Unpacking necessary files from: file:///Users/.../vm/xdata-vm-0.2.1/xdata-0.2.1.box
==> box: Successfully added box 'xdata-vm-0.2.1' (v0) for 'virtualbox'!
```

```zsh
(base) ~/vm/xdata-vm-0.2.1 % vagrant init xdata-vm-0.2.1
A `Vagrantfile` has been placed in this directory. You are now
ready to `vagrant up` your first virtual environment! Please read
the comments in the Vagrantfile as well as documentation on
`vagrantup.com` for more information on using Vagrant.
```

```zsh
(base) ~/vm/xdata-vm-0.2.1 % vagrant up
Bringing machine 'default' up with 'virtualbox' provider...
==> default: Importing base box 'xdata-vm-0.2.1'...
Progress: 90%      ⬅︎⬅︎⬅︎ This step can take a minute or so ⬅︎⬅︎⬅︎
==> default: Matching MAC address for NAT networking...
==> default: Setting the name of the VM: xdata-vm-021_default_1626462962175_24688
==> default: Clearing any previously set network interfaces...
==> default: Preparing network interfaces based on configuration...
    default: Adapter 1: nat
==> default: Forwarding ports...
    default: 22 (guest) => 2222 (host) (adapter 1)
==> default: Booting VM...
==> default: Waiting for machine to boot. This may take a few minutes...
    default: SSH address: 127.0.0.1:2222
    default: SSH username: vagrant
    default: SSH auth method: private key
    default: 
    default: Vagrant insecure key detected. Vagrant will automatically replace
    default: this with a newly generated keypair for better security.
    default: 
    default: Inserting generated public key within guest...
    default: Removing insecure key from the guest if it's present...
    default: Key inserted! Disconnecting and reconnecting using new SSH key...
==> default: Machine booted and ready!
==> default: Checking for guest additions in VM...
    default: The guest additions on this VM do not match the installed version of
    default: VirtualBox! In most cases this is fine, but in rare cases it can
    default: prevent things such as shared folders from working properly. If you see
    default: shared folder errors, please make sure the guest additions within the
    default: virtual machine match the version of VirtualBox you have installed on
    default: your host and reload your VM.
    default: 
    default: Guest Additions Version: 4.1.12
    default: VirtualBox Version: 6.1
==> default: Mounting shared folders...
    default: /vagrant => /Users/.../vm/xdata-vm-0.2.1
```



## Install Project Components

As of 0.2, the Sotera components are included. For older versions, see [Old-Install-Components](https://github.com/Sotera/track-communities/wiki/Old-Install-Components).

However, **you need to get the Python interface for Impala**:

1. Fix the apt-get package manager. The config files are now out of date. 

```bash
$ sudo sed -i -e 's/archive.ubuntu.com\|security.ubuntu.com/old-releases.ubuntu.com/g' /etc/apt/sources.list

$ ls /etc/apt/sources.list.d
cloudera-impala.list  cloudera.list  docker.list  java.list   r.list

$ sudo sed -i -e 's/impala1/impala1.4.0' /etc/apt/sources.list.d/
cloudera-impala.list  cloudera.list         docker.list           java.list             r.list
$ sudo sed -i -e 's/impala1/impala1.4.0/g' /etc/apt/sources.list.d/cloudera-impala.list 
$ sudo sed -i -e 's/cdh4/cdh4.7.0/g' /etc/apt/sources.list.d/cloudera.list
$ sudo rm /etc/apt/sources.list.d/docker.list 

$ sudo apt-get update
$ sudo apt-get update --fix-missing
```

2. Get pip and install Python interface to Impala:
```bash
$ sudo apt-get install python-pip
$ pip install impyla==0.7
```


## Additional Configurations

Start your virtual machine.
```    
    $ vagrant up
```
SSH into the VM as _bigdata/bigdata_, then edit the following configuration file to add additional properties.  These configuration changes should allow you to protect your single VM machine from memory and node processing issues that may crop up in later steps.
```shell
    $ sudo vi /etc/hadoop/conf/mapred-site.xml
    
    <property>
      <name>mapred.child.java.opts</name>
      <value>-Xmx1024m</value>
    </property>

    <property>
        <name>mapred.tasktracker.map.tasks.maximum</name>
        <value>3</value>
    </property>
    
    <property>
        <name>mapred.tasktracker.reducer.tasks.maximum</name>
        <value>3</value>
    </property>

```
Stop your virtual machine.

    $ vagrant halt

## Testing the System 

Start your virtual machine.
 
    $ vagrant up


SSH into the VM as _bigdata/bigdata_, then test the following commands to ensure system is appropriately configured: 
```shell
    $ hadoop fs -ls /
    $ hive -e "show tables"
    $ python
        > import impala
        > client = impala.ImpalaBeeswaxClient('localhost:21000')
        > client.connect()
        > print client.execute("show tables")
```
Stop your virtual machine.

    $ vagrant halt


## Additional Resources
* [XDATA VM Wiki](https://github.com/Sotera/xdata-vm/wiki)