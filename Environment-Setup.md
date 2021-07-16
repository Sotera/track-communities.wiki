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


1. Add the XDATA VM box definition to Vagrant:`$ vagrant box add  xdata-vm-[version]  [path_to_file]/xdata-[version].box`.  Example:
```shell
(base) ~/vm/xdata-vm-0.2.1 % vagrant box add xdata-vm-0.2.1 xdata-0.2.1.box
==> box: Box file was not detected as metadata. Adding it directly...
==> box: Adding box 'xdata-vm-0.2.1' (v0) for provider: 
    box: Unpacking necessary files from: file:///Users/.../vm/xdata-vm-0.2.1/xdata-0.2.1.box
==> box: Successfully added box 'xdata-vm-0.2.1' (v0) for 'virtualbox'!
```

2. Create location for hosting your VM files.
```
    $ mkdir [path_to_virtual_machines_home]/xdata-vm-[version]
```
For example `mkdir ~/vm/xdata-vm-0.2.1`.

3. Initialize a new VM based on the XDATA VM box configuration.
```
    $ cd [path_to_virtual_machines_home]/xdata-vm-[version]
    $ vagrant init xdata-vm-[version]
```
## Install Project Components

No longer needed. For older versions, see [Old-Install-Components](https://github.com/Sotera/track-communities/wiki/Old-Install-Components)
* `xdata-vm-0.2.box` release has these components pre-loaded for you.
* `xdata-vm-0.2.1.box` release also includes Track Communities, pre-installed. 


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