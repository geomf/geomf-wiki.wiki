> [Wiki Home](Home) ▸ **geOMF Overview**

# geOMF Overview
## What is the OMF?
The Open Modeling Framework (OMF) is a set of Python libraries for simulating power systems behavior with an emphasis on cost-benefit analysis of emerging technologies: distributed generation, storage, networked controls, etc.

Included is a web interface. For NRECA members, access to a production system is available at [https://www.omf.coop](https://www.omf.coop).

Full documentation of OMF is available on our [OMF wiki](https://github.com/dpinney/omf/wiki).

## What is the geOMF?
Geo-enhanced Open Modeling Framework (geOMF) bases on OMF and provides user with additional functionalities:
- Visualization of power system on a map
- Edition of power system on a map
- User-friendly editing tool basing on iD - [https://github.com/openstreetmap/iD](https://github.com/openstreetmap/iD)
- Distributed storage of non-geographical data - geOMF uses HDFS for storage
- PostGIS storage for geographical data
- Storage shared between geOMF instances

Additionally, whole solution is deployable on [TAP platform](http://trustedanalytics.github.io/). Instructions on how to deploy the whole stack can be found in Installation section.

## Example Screenshots
WYSIWYG Circuit Editor

![Screenshot 1](https://raw.github.com/wiki/dpinney/omf/images/screenshot1.jpg)

Output Example From a Solar Distributed Generation Model

![Screenshot 2](https://raw.github.com/wiki/dpinney/omf/images/screenshot2.JPG)
