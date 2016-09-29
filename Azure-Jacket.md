# Architecture Design

## Layer 0
![](https://github.com/yanheven/hybrid_cloud/blob/master/doc/source/jacket/images/lay1-azure.PNG)
### Modules Description
- Azure-compute-driver:
 - Abstracts the Azure provider cloud APIs and services through Apache libcloud, providing nova driver computing APIs.
 - Plug_vif and unplug_vif for instance running in the Azure.
- Azure-volume-driver:
 - Abstracts the Azure provider cloud APIs and services through Apache libcloud, providing cinder volume APIs.

### Interfaces Description
**ITF-NCI :** Fully compatible with standard openstack nova compute driver south plugin APIs

**ITF-CBI :** Fully compatible with standard openstack cinder volume driver south plugin APIs

**ITF-HAI :** Plug vif, unplug vif and get vifs for instance

**ITF-AZI :** Use Apache Libcloud unified interface call standard Azure provider APIs

## Layer 1
![](https://github.com/yanheven/hybrid_cloud/blob/master/doc/source/jacket/images/Azure-jacket.PNG)
### Modules Description
- Nova-driver:
 - Nova compute driver implements for Azure.
 - Plug_vif and unplug_vif for instance running in the Azure.
- Cinder volume-driver:
 - Cinder volume driver implements for Azure.
- Hyper API:
 - Provide vm interface info query for hyper agent.
 - Plug_vif and unplug_vif for instance.
 - Create/Start/Stop/Delete/Config container for instance.
- Apache libcloud:
 - Apache Libcloud is a Python library which can allows to manage different cloud resources through a unified and easy to use API.

### Interfaces Description

#### ITF-NAI : Compute APIs

|Azure API|Describe|
|:--|:--
|list_nodes|List all nodes
|create_node|Create a new node
|destroy_node|Destroy a new node
|reboot_node|Reboot a node
|list images|Lists all images
|list sizes|Lists all sizes
|attach_volume|Attach a volume to a node
|list_volumes|Query volumes
|detach_volume|Detach a volume from a node
|get_task_info|Query a task info
|ex_delete_network_interface|Delete a network interface
|ex_stop_node|Stop a node
|ex_start_node|Start a node


#### ITF-BAI : Volume APIs

|Azure API|Describe|
|:--|:--
|get_location|Query Azure location info
|create_volume|Create a new volume
|list_volumes|List all volumes
|destroy_volume|Destroy a volume
|create_volume_snapshot|Create snapshot from volume
|list_volume_snapshots|List snapshots for a storage volume.
|destroy_volume_snapshot|destroy snapshot from volume


#### ITF-NHI : Nova Compute RPC APIs

|API Name|Describe|
|:--|:--
|get_vifs_for_instance|Query virtural interface for vm
|plug|Plug virtual interface to vm
|unplug|Unplug virtual interface from vm

# Key Feature Design(COPY from aws jacket, very similar)

## Spawn VM from image

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/key-feature2.PNG)

Main process:
- Find the associated image in EC2.
- Prepare server metadata and create ec2 instance with proper network interface.
- When the instance started, with the metadata info, it will be configured to connect to hyper-api and neutron server.
- Hyper-agent will get the tenant vm info(image, port...),  then fetch the images from the image Repo, create and config the container.
- Start neutron openvswitch agent, security group and tunnel will be configured. 
- Start the container.

## Spawn VM from volume

![](https://github.com/Hybrid-Cloud/hybrid_cloud/blob/wiki-img/doc/source/jacket/images/key-feature3.PNG)

Main process:
- Find the associated image in EC2.
- Prepare server metadata and create ec2 instance with proper network interface.
- Create and attach volume to ec2 instance.
- When the instance started, with the metadata info, it will be configured to connect to hyper-api and neutron server.
- Hyper-agent will get the tenant vm info(image, port...),  then fetch the images from the image Repo, create and config the container.
- Config the container rootfs to the path of the volume.
- Start neutron openvswitch agent, security group and tunnel will be configured. 
- Start the container.

# Feature Specifications

## Function
|OpenStack API|Sub API|Support|
|:--|:--|:--|:--
|Create Server|from Image|Y
||with multi-volume|Y
||with multi-port|Y
||with fixed IP|Y
||DHCP|Y
||Security Group|Y
|Delete Server|Terminate Volumes|Y
||Not Terminate Volumes|Y
|Start Server||Y
|Stop Server||Y
|Restart Server||Y
|Attach Volume||Y
|Detach Volume||Y
|Attach Port||Y
|Detach Port||Y
|MetaData||Y
|Keypair||Y

## Performance
In accordance with supporting at least 1000 vms, the installation and deployment of virtual machine specification as follows:

|Resource|Specification|
|:--|:--
|vCpu|4|
|Memory|8G|
|Disk|250G|
