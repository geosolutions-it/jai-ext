[![Build Status](https://travis-ci.org/geosolutions-it/jai-ext.svg?branch=master)](https://travis-ci.org/geosolutions-it/jai-ext)
[ ![Codeship Status for geosolutions-it/jai-ext](https://codeship.com/projects/86e202f0-98df-0132-03ae-025e58d57d52/status?branch=master)](https://codeship.com/projects/63483) 
[![Build Status](https://travis-ci.org/geosolutions-it/jai-ext.svg)](https://travis-ci.org/geosolutions-it/jai-ext)
[![Build Status](http://build.geo-solutions.it/jenkins/buildStatus/icon?job=JAI-Ext-Master)](http://build.geo-solutions.it/jenkins/view/JAI/job/JAI-Ext-Master/)
[![Build Status](http://winbuild.geo-solutions.it/jenkins/buildStatus/icon?job=JAI-Ext-Master-JDK7)](http://winbuild.geo-solutions.it/jenkins/view/JAI-Ext/job/JAI-Ext-Master-JDK7/)
[![Build Status](http://build.geo-solutions.it/jenkins/buildStatus/icon?job=JAI-Ext-OpenJDK7)](http://build.geo-solutions.it/jenkins/view/JAI/job/JAI-Ext-OpenJDK7/)
[![Coverage Status](https://coveralls.io/repos/geosolutions-it/jai-ext/badge.svg?branch=master)](https://coveralls.io/github/geosolutions-it/jai-ext?branch=master)
[![Sputnik](https://sputnik.ci/conf/badge)](https://sputnik.ci/app#/builds/simboss/jai-ext)

JAI-EXT
=======

JAI-EXT is an open-source project which aims to extend the [JAI](http://en.wikipedia.org/wiki/Java_Advanced_Imaging) API. JAI is an API which provides a set of high level objects for the image processing. One feature of the JAI API is the ability to process the images in a multithreaded environment; this functionality can be reached by calculating each image tile separately. JAI-EXT improves this API in three different ways:
* adding more features to the existing operations, like the support for nodata
* improving the performances of the existing operations
* developing new operations

More informations can be found at the [JAI-EXT Wiki](https://github.com/geosolutions-it/jai-ext/wiki)

# License
The JAI-EXT project is licensed with the [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0.html).

# Releases

Current release is [**1.0.11**](http://demo.geo-solutions.it/share/github/jai-ext/releases/1.0.X/1.0.11/). More informations about the releases can be found [here](https://github.com/geosolutions-it/jai-ext/wiki/Releases).

## Maven repository
Releases are published on the OSGeo Maven repository, snapshots on its snapshot repository:

```xml
<repository>
  <id>osgeo</id>
  <url>https://repo.osgeo.org/repository/release/</url>
</repository>
<repository>
  <id>osgeo-snapshot</id>
  <url>https://repo.osgeo.org/repository/snapshot/</url>
  <releases><enabled>false</enabled></releases>
  <snapshots><enabled>true</enabled></snapshots>
</repository>
```

# Getting Started
Here the user can find a guide for executing a JAI-EXT operation and a brief description of the most important parameters to use:
* [Fifteen minutes guide](https://github.com/geosolutions-it/jai-ext/wiki/Fifteen-minutes-Guide)


# Getting Support
## Mailing List
We have created two public mailing lists for JAI-Ext one for Developers and one for Users, you can find their homepages here below:

* [**JAI-Ext Users Group**](https://groups.google.com/d/forum/jai-ext-users)
* [**JAI-Ext Developers Group**](https://groups.google.com/d/forum/jai-ext-developers)

# Contributing
We welcome contributions in any form:

* pull requests for new features
* pull requests for bug fixes
* pull requests for documentation
* funding for any combination of the above

For more information check [this](https://github.com/geosolutions-it/jai-ext/blob/master/CONTRIBUTING.md) page

## Professional Support
JAI-Ext has been developed by [**GeoSolutions**](http://www.geo-solutions.it) as an internal effort to replace Oracle JAI operations which are basically unsupported at the time of writing. 



