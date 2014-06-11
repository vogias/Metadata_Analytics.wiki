Welcome to the Metadata_Analytics wiki!

***
## What is it?

Metadata_Analytics is a java based statistical analyzer for metadata repositories/federations.

***

## Requirements
The latest jdk should be installed from [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

Download the most current implementation from [here](https://pithos.okeanos.grnet.gr/public/jzXhgSNj2di6NG1xxXvCH2)
***

## Features

Metadata_Analytics can be used for statistical analysis over XML records.
It can analyze records residing either on **filesystem** or through **oai-pmh** target.It is schema indepedent, meaning that it can analyze all kinds of metadata in XML format.Furthermore, you can filter the XML records before analyzing by using XPath expressions.

The analysis results are stored in CSV formatted files residing in a folder located at the path where the metadata analytics jar is located named **Analysis_Results** .

For filesystem located XML records analysis there is a specific folder structure followed:

![no image](https://pithos.okeanos.grnet.gr/public/Adtg6hPmE4DevwPsgfGFr)

It supports statistical analysis over:

**Repository**:

* All/Selected Record elements.
* Record element attributes.
* Specific element vocabulary analysis.
* General repository analysis.

**Federation**:

* All/Selected Record elements.
* Record element attributes.
* Specific element vocabulary analysis.
* General federation analysis.

**Statistical metrics** calculated:
* For element based analysis:
   1. Frequency.
   2. Completeness.
   3. Dimensions.
   4. Importance 
   5. Entropy.
* For attribute based analysis:
  1. Frequency.
* For specific element vocabulary analysis:
  1. Frequency.
* For general statistical analysis(repository,federation):
   1. Number of records analyzed.
   2. Average file size.
   3. Informativess.
   4. Approximate Storage requirements(bytes).
   5. Schema

***

## Configuration

The configure.properties file contains all the configuration paremeters of the Metadata_Analytics.

The properties contained are the following:

Input parameters:

For filesystem based analysis:

>analytics.input.data

This parameter is used to define the class that handles the various inputs.The possible values are:
* analytics.input.FSInput(for FS based analysis)
* analytics.input.OAITargetInput(for OAI-PMH based analysis)

>analytics.mdstore.path

This parameter is used only for filesystem input and it defines the path where the metadata are located

_**Tip**_ : for Windows use \\\ instead of \

>repositories.analyze=*

This parameter can be used for analyzing specific repositories contained in a federation folder. For analyzing all the contained repositories just the * charecter.

_**example:** repositories.analyze=REPOSITORY1,REPOSITORY2_

>analytics.xmlHandler.input.class

Possible values are the following:

* xmlHandling.FS2XMLInput(for FS based analysis)
* xmlHandling.OAI2XMLInput(for OAI-PMH based analysis)

>analytics.initializer.class

Possible values are the following:
* initializers.FSInitializer(for FS based analysis)
* initializers.OAIInitializer(for OAI-PMH based analysis)

>analytics.repositories.list

This property is used only for OAI-PMH based analysis, and it contains the URL/s of the repositories to be analyzed.

_**example**: analytics.repositories.list=http://vegas.univ-tlse3.fr:8080/oaitarget/OAIHandler, http://www.rural-observatory.eu/RIHandler_

>analytics.repositories.metadataFormat

This property is used only for OAI-PMH based analysis.If there is only one value as input, then this value will be used as a prefix for all the repositories defined in the analytics.repositories.list property.If the input number is equal to the number of repositories defined on the analytics.repositories.list then the first repo is coupled with the first prefix value etc.

_**example**: analytics.repositories.metadataFormat=lom,dc_

>analytics.storage

This propertu is used for defining the class that will handler the results output.Currently the only option supported is:

* analytics.storage.store2csv

>analytics.mdstore.data.handler

This property is used for defining the way that the metadata will be parsed. Currently the only option supported is for XML parsing the following:

* analytics.analyzer.handlers.XMLHandler

>analytics.element.values

This property is used for defining the elements for which you want specific analysis.The values should be expressed on XPath separated with comma.If an all elements analysis is needed use the * instead.

_**example:**_ _analytics.element.values=lom.educational.context.value,lom.educational.intendedenduserrole.value_

*No namespace declaration is needed here although it might be used in the respective records.
>vocabulary.element.values

This property is used for defining the elements for which you want vocabulary analysis.The values should be expressed on XPath separated with comma.
*No namespace declaration is needed here although it might be used in the respective records.

_**example:**_

vocabulary.element.values =lom.educational.interactivityType.value

>repositories.federated.analysis=false

This property is used to toggle on/off federation based analysis.The possible values are:

* true
* false

>analytics.filtering=true

Toggle filtering on or off.

>analytics.filtering.xpath.expression= xpath expression

Input the XPath expression for the filtering mechanism if enabled.

_**example:**_

vocabulary.element.values =/lom/classification/purpose/value[text()='discipline']

**_Info_**: you dont need to define namespace here.

Configuration samples for:
* [Filesystem based analysis](https://pithos.okeanos.grnet.gr/public/c8P6K1sNKwVqWEl78JXol2)
* [OAI-PMH based analysis](https://pithos.okeanos.grnet.gr/public/DHYYj74I7wqT2YyYDEuRU)

***

## Run it

Depending on the operating system of your machine open cmd (for Windows) a bash command program(for linux),change to directory where Metadata_Analytics.jar is located and enter the following:

> java -jar Metadata_Analytics.jar

**_Tip_**: For large numbers of XML files on the command above you should add the argument Xmx and define the maximum size of heap size that should be used by the java virtual machine like this:
> java -Xmx4096m -jar Metadata_Analytics.jar
***

## Results

Some results samples for:

* Repository based analysis:

  1. [Attribute based analysis](https://pithos.okeanos.grnet.gr/public/gMnCe3El2ZW5OrPbtnrDe5)
  2. [Element analysis](https://pithos.okeanos.grnet.gr/public/f8ZakV6vhk7MU7b42W6Rk5)
  3. [Element Vocabulary analysis](https://pithos.okeanos.grnet.gr/public/5c8xziKQwDthXHwWT4fMz3)
  4. [General repository info](https://pithos.okeanos.grnet.gr/public/1A6R4AnslNMB6FeAiD6fY1)

* Federation based analysis:

  1. [Attribute based analysis](https://pithos.okeanos.grnet.gr/public/I1XJN0P8KvrIpeMqTnPqD)
  2. [Element analysis](https://pithos.okeanos.grnet.gr/public/ry7ZZ7QKcU76mw2Z4pOYQ1)
  3. [Element Vocabulary analysis](https://pithos.okeanos.grnet.gr/public/5c8xziKQwDthXHwWT4fMz3)
  4. [General Federation info](https://pithos.okeanos.grnet.gr/public/GmPX6mackOxT2wGaLL3WF4)

## References
[Globe Metadata Analysis](https://sites.google.com/site/globemetadata/home)