(rough instructions, check back for more details)

### Create base image for launching spark cluster

Use the server_vm_setup script in DVIDServicesServer/sparklaunch/google to install DVID and related libraries (run script under /usr/local).  Modify the config.json file to the number of spark VMs that you want to spawn.  Modify the dvid.toml to point to a google bucket that you have read/write privilege.  Delete the instance but persist the disk. Create an image named dvidservicesimage using this disk.

### Create dvid services server

Create a VM instance that uses the dvidservicesimage.  Launch the dvidservicesserver web interface by navigating to the IP address (on port 80)

### Launch spark job

Fill out configuration file.  Note that the dvid server will usually be 127.0.0.1 (for the local DVID pointing to the google bucket).  Launch the job.  It usually takes a few minutes to actually spawn the cluster.

  
