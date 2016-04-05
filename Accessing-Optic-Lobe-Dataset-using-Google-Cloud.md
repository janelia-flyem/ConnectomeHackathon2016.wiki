### _Status: ground-truth segmentation, test segmentation, synapse, and grayscale now publicly available_
### Data Provided

* Raw EM data for part of the fly optic lobe (including 7 medulla columns) (8x8x8 nm voxels)
* Ground truth segmentation for ~27,000 cubic microns
* Example un-corrected segmentation from our segmentation workflow
* Synapse annotations

### Accessing the Data

The data is accessible through a Google Storage Bucket that is publicly readable (flyemrepos-dvid).  The keys/objects stored in the bucket are accessible through the DVID API.  This bucket can be accessed directly or copied to another location using the Google transfer utility.

Instructions for Reading DVID

1. Create a google cloud account.
2. Create a google project.  A credit card will need to be associated with the account.  In general, exploration and downloading parts of the dataset should result in only minor charges.
3. Determine which port DVID should run on and ensure that the network for that project allows access to that port.
4. Launch DVID by using Docker and the Google VM by running the following command in the Google Cloud Shell and modifying the parts in bold:
    
    gcloud compute instances create **instancename** --image container-vm --zone **us-central1-b** --machine-type **n1-standard-4** --network "**default**" --maintenance-policy "MIGRATE" --scopes default="https://www.googleapis.com/auth/cloud-platform" --tags "http-server","https-server" --metadata "startup-script=docker pull flyem/dvid; docker run -p **8000**:8000 flyem/dvid flyemrepos-dvid"

    This command creates a VM with 4 cores (**n1-standard-4**) called **instancename** and runs DVID on port **8000** on the network **default** pointing to the data stored in the publicly readable bucket flyemrepos-dvid.

5.  If you are interested in pulling down the data associated with just the seven column roi, follow the DVID API documentation to download subvolumes from the grayscale and segmentation that correspond to the provided ROI.  The webpage console included in the docker build technically allows for interactive viewing.  The google cloud storage is not designed for low-latency interactive viewing, so use with caution.