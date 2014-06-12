##### Prerequisites
*	Install Vagrant:                   http://www.vagrantup.com
*	Install Virtual Box:               https://www.virtualbox.org/wiki/Downloads
*	Download XDATA VM (xdata-0.1.box): http://sotera.github.io/xdata-vm/ <br/>
  _Note: Use IE / Firefox. Chrome fails at the end of the download._ <br/>

  _See the XDATA VM wiki for baseline software if installing or setting up on your own machine._

##### Load VM into Vagrant
_Note: Version is currently === 0.1_


Add the XDATA VM box definition to Vagrant.
```
    $ vagrant box add  xdata-vm-[version]  [path_to_file]\xdata-0.1.box
```
Create a location for hosting your VM files.
```
    $ mkdir [path_to_virtual_machines_home]\xdata-vm-[version]
```
Initialize a new VM based on the XDATA VM box configuration.
```
    $ cd [path_to_virtual_machines_home]\xdata-vm-[version]
    $ vagrant init xdata-vm-[version]
```
##### Install Project Components

_Note: xdata-vm-0.2.box release should have these pre-loaded for you._

###### Option A: Use Vagrant Provisioning
There is a folder called 'vagrant' within this project.  Copy the contents of the folder to the location of your vagrant initialization (above).

###### Option B: Use Manual Installation
See the XDATA Installation .docx AND/OR .txt file included within project for details on manual installation of required components.

##### Additional Configurations

Start your virtual machine.
```    
    $ vagrant up
```
SSH into the VM as _bigdata/bigdata_, then edit the following configuration file to add additional properties.  These configuration changes should allow you to protect your single VM machine from memory and node processing issues that may crop up in later steps.
```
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
```
    $ vagrant halt
```

#### Additional Resources
* [XDATA VM Wiki](https://github.com/Sotera/xdata-vm/wiki)