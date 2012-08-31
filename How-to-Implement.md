To implement your OAI Data Provider using XOAI you'll only need to provide a specific implementation for your data source, just that.

## Tutorial

The following tutorial will make use of a specific use case, that is, an **OAI Proxy**. 

> **What is an OAI Proxy?**
> 
> An OAI Proxy is a service that allows one to harvest repositories into a single data source, then exposing the harvested data throw an OAI Interface. 

OAI Proxy is a good example of XOAI application, as it uses the Data Provider and Service Provider features. Within this tutorial, we will only focus at the development of the Data Provider interface. So first, the description of the data source.

> **Data Source**
> 
> * SOLR index
> * It stores only Unqualified Dublin Core fields, as this proxy only harvest OAI interfaces using the [oai_dc](http://www.openarchives.org/OAI/2.0/oai_dc.xsd) schema.

So we first start by extending the following classes:

* [AbstractIdentify](http://www.lyncode.com/java/xoai/doc/com/lyncode/xoai/dataprovider/data/AbstractIdentify.html)
* [AbstractItem](http://www.lyncode.com/java/xoai/doc/com/lyncode/xoai/dataprovider/data/AbstractItem.html) (that extends [AbstractItemIdentifier](http://www.lyncode.com/java/xoai/doc/com/lyncode/xoai/dataprovider/data/AbstractItemIdentifier.html))
* [AbstractItemRepository](http://www.lyncode.com/java/xoai/doc/com/lyncode/xoai/dataprovider/data/AbstractItemRepository.html)
* [AbstractSetRepository](http://www.lyncode.com/java/xoai/doc/com/lyncode/xoai/dataprovider/data/AbstractSetRepository.html)