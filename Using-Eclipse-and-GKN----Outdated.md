# Using Eclipse and GKN

This page describes how to setup Eclipse as IDE for GKN. Note that GKN is based on [ant](http://ant.apache.org/) so you can always build it directly from the command line by typing `ant`.

We assume that you already cloned GKN to your local machine. If not please do so.

## Prerequisites 

### ANT
"Apache Ant is a Java library and command-line tool whose mission is to drive processes described in build files as targets and extension points dependent upon each other." (http://ant.apache.org/)
We use Ant as a build tool, especially to automate the creation of KNIME nodes out of your tool descriptions and command line tools.
In order to install Apache Ant, please follow the [installation instructions](http://ant.apache.org/manual/install.html). 

### KNIME SDK
In contrast to the normal [KNIME](http://knime.org/) distribution the KNIME SDK allows for the development of your own KNIME nodes.
GKN requires the KNIME SDK for the node generation as well.
Please [download](http://knime.org/downloads/overview) and extract it.
Remember the location as you will need to tell it to GKN.

## Configure your working copy

You need to tell GKN where the KNIME SDK was installed. So please open the `build.properties` file and set the `knimeSDKpath` variable to the path of your previously downloaded or already existing KNIME SDK. To prevent that git wants to add your changes to the `build.properties` file to the repository type 

`git update-index --assume-unchanged build.properties`

## Importing into Eclipse

Open an Eclipse instance and select File->New->Other. 

![Select File->Import->Other in Eclipse](https://github.com/roettig/GenericKnimeNodes/wiki/images/File-Import.png)

In the dialog that opened select `Java Project from Existing Ant Buildfile` and click on `Next`

![Select Java Project from Existing Ant Buildfile](https://github.com/roettig/GenericKnimeNodes/wiki/images/FromExisitingAntBuildFile.png)

In the next dialog select the path to your checked out `build.xml` file for `Ant build file`, make sure `"javac" task found in target "buildbaseclasses"` is selected and tick `Link to buildfile in the filesystem`.

![Add path to build.xml and select Link to buildfile in the filesystem](https://github.com/roettig/GenericKnimeNodes/wiki/images/NewDialog.png)

After clicking on finish GKN should be available as project in Eclipse.
