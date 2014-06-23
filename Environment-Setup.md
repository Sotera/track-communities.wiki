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

_Note: xdata-vm-0.2.1.box release should also include Track Communities pre-installed._

###### Option A: Use Vagrant Provisioning
There is a folder called 'vagrant' within this project.  Copy the contents of the folder to the location of your vagrant initialization (above).

###### Option B: Use Manual Installation

SSH into the VM as bigdata/bigdata and execute the following series of commands:

Install Aggregate Micro Paths:

    $ cd /srv/software/
    $ git clone https://github.com/Sotera/aggregate-micro-paths.git
    
Install Distributed Louvain Modularity:

    $ cd /srv/software/
    $ wget https://github.com/Sotera/distributed-louvain-modularity/releases/download/v1.0_chd4.5.0_giraph1.0.0/distributed-louvain-modularity-cdh4.5.0-giraph1.0.0-bin.tar.gz
    $ tar -xvf distributed-louvain-modularity-cdh4.5.0-giraph1.0.0-bin.tar.gz

Install Track Communities:
    
    $ cd /srv/software/
    $ git clone https://github.com/Sotera/track-communities.git
    $ cd ~
    $ ln -s /srv/software/track-communities/tangelo_html tangelo_track_communities
    $ vi start_track_communities.sh
        > tangelo -nc --host 0.0.0.0 --port 8000 --logdir tmp/ --root tangelo_track_communities/ start
    $ chmod 777 start_track_communities.sh

Install python interface for Impala:

    $ pip install impyla==0.7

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

#### Testing the System ####

Start your virtual machine.
 
    $ vagrant up


SSH into the VM as _bigdata/bigdata_, then test the following commands to ensure system is appropriately configured: 

    $ hadoop fs -ls /
    $ hive -e "show tables"
    $ python
        > import impala
        > client = impala.ImpalaBeeswaxClient('localhost:21000')
        > client.connect()
        > print client.execute("show tables")

Stop your virtual machine.

    $ vagrant halt


#### Additional Resources
* [XDATA VM Wiki](https://github.com/Sotera/xdata-vm/wiki)