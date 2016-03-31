![DVID ecosystem schematic](https://www.dropbox.com/s/4xq4jvvs87mvoeq/DVID%20schematic.png?dl=0?raw=1)
A general overview and documentation for DVID can be [found in the github wiki](https://github.com/janelia-flyem/dvid/wiki).

### DVID API

* Native API: DVID REST API
* [libdvid-cpp](https://github.com/janelia-flyem/libdvid-cpp) C++/python library (implements large portion of native API and provides other helper functions)
* [dvidjs](https://github.com/janelia-flyem/dvidjs) JavaScript library (implements small portion of native API)

### Backend Storage

DVID allows plugins for customizable backend data storage.  The current plugins best supported and most relevant for the hackathon are for embedded LevelDB and the Google Storage object store.  The hackathon datasets are in Google Storage.  When accessing this dataset or when running cluster jobs on the cloud that require massive bandwidth, DVID will need to be configured to work with this backend.  The Google Storage plugin was designed for high-bandwidth applications and easy geo-distribution but not for low-latency applications.  For experimenting with interactive clients and evaluating the API on one's personal computer, the leveldb plugin should be used.