DVIDSparkServices provides various workflows that interact with DVID on a compute cluster using Spark that are useful for working with DVID and Big Data and connectomics.  Information on DVIDSparkServices including installation instructions can be found at the [repo](https://github.com/janelia-flyem/DVIDSparkServices). _(TBD: tutorial for running services on the cloud)_.

### Relevant DVIDSparkServices Workflows

* IngestGrayscale: Takes a stack of images and loads data into DVID (i.e. satisfies DVID conventions).
* CreateSegmentation: Large-scale segmentation framework that allows for easily customized plugins for boundary prediction, watershed, agglomeration, etc.
* EvaluateSeg: Large-scale evaluation of segmentation quality, which can be useful for evaluating the large ground-truth datasets provided for this hackathon.