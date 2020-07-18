# Adapting an open source api collection framework to support durable addition and publication of IoT sensor data using state of the art standards.

Everyone has parked his car before, connected to a public wifi network or rented a bike from a bike sharing stall. Besides giving you a bike, parkingspot or wifi acces these services do something else, produce data. This data however is distributed and not compatible. Everyone hosts his own endpoint and uses his own standards. This work will focus on creating a durable and scalable framework to combine these endpoints and present a uniform and standardised interface to query this data.

## Table of Contents

* [Introduction](#introduction)
* [IOT sensors](#what-are-the-sensors-used-in-iot)
* [Sensor Descriptions](#sensor-description)
* [Web services](#web-services)
* [Documentation](#documentation)

## Introduction


## ApiApi



This work will build upon an already existing project, ApiApi. Cities produce a massive amount of data. From parking to using Wi-Fi, people constantly interact with their environment. However, this data is fragmented over may different sources, which each use their own endpoints and standards. This makes using and querying this data difficult. This has not gone unnoticed, and the city of Ghent commissioned the creation of ApiApi. An Api which aims to bundle several endpoints into one. 

![alt text](./img/ApiApigeneral.png "apiapi general")
Visualisation of the ApiApi intent.

### Current state

ApiApi is still under development. However, the base of the project is already operational, and a live demo can be found [here](https://iot.lab9k.gent/).

Currently ApiApi functions as follows

#### Workflow

![alt text](./img/ApiApiflow.png "apiapi general flow")
The current ApiApi workflow.

Firstly an admin has to create a [Collection](#apiapiCurrent_Collection). A Collection is as the word says a collection of Api's he wishes to bundle. Every collection also has one corresponding [Model](#apiapiCurrent_Model). The admin registers these Api's to a Collection by providing the endpoint URL and manually [mapping](#apiapiCurrent_Mapping) them to the Collection Model. These endpoint can then be queried by users on a single endpoint. This endpoint will respond with a datadump which contains all data of the combined endpoints. This all is handled by a [Restfull webservice](#apiapiCurrent_Documentation).

<a name="apiapiCurrent_Terms"/>

#### Terms and screens
An overview of the terms and corresponding screens of the current ApiApi state

<a name="apiapiCurrent_Model"/>

##### Model

Apiapi lets you specify models. These data models can be either defined by using a JSON formatted example or by defining each field individually. Each field can also have a tip and default value. A tip is used to describe what the field means. A model can have a name and a description.

![alt text](./img/apiapi/apiapi1.png "apiapi model")
The model creation screen.

<a name="apiapiCurrent_Collection"/>

##### Collection

A collection 
to a collection of API's which you want to combine into a single endpoint. An example collection could be all IOT sensors in Ghent. A collection can carry a name, a description and a Model. Note that one collection carries one model, being the model to which each API will be mapped, and the model in which the endpoint will return the data.

![alt text](./img/apiapi/apiapi2.png "collection")
The collection creation screen
![alt text](./img/apiapi/apiapi3.png "collection2")
The collection overview screen (with currently 1 registered API)

<a name="apiapiCurrent_Mapping"/>

##### Adding an API to a collection

Adding an API to a collection happens by mapping the API to the collection model. The API is passed on using the endpoint URL. A base path can be set if the required data is not present in the root (for example, the endpoint returns {data: [all the data]}). Each field of the model can be mapped to either a path or a constant. When selecting path, the corresponding entity can be easily selected using the first entry of the list as an example. API's can only be added if they return their data in the JSON data format.

![alt text](./img/apiapi/apiapi4.png "Adding an API")
The api mapping and adding screen

<a name="apiapiCurrent_Documentation"/>

#### Documentation

[ApiApi docs](#apiapidocs)

## Additions of this work

Building on the current ApiApi state, this project aims to provide several additions that make it more scalable and durable. The aim is to put an extra 'layer' on the current state that makes ApiApi more accesable and usable by both citizens as researchers. The additions made are based upon finding the answers on several questions.

![alt text](./img/Questions.png "Questions")

Current work on these questions can be found here:

* [What are the sensors used in IOT?](#IOTsensors)
* [What model supports the variety of IOT sensors](#model)
* [How to add your sensor to the registry](#add)
* [Which web service to use](#webservice)
* [How to link APIAPI - IOT registry](#maplink)

From these questions, several improvements spanning the entire ApiApi workflow can be identified.

![alt text](./img/improvedApiApiflow.png "improvedApiApiflow")
The 'layer' on top proposed by this work.

#### Allowing easy contribution to a Collection

In the current ApiApi workflow the admin is solely responsible for collecting, adding and mapping all endpoint. External additions have to be requested by a third channel, for example email. This is a cumbersome process and limits the scalability of the project. Firstly because there is no streamlined way to propse additions, which limits participation and secondly because all work is put onto the admin, who has to process and map all requests. This work propes a streamlined interface where participants (ranging for civilians who happen to have a sensor installed, to companies who would like to add their endpoint) can register their endpoint. This interface will allow the participant himself to map their endpoint to the required specification. This reliefs the burden from the admins shoulders, and gives the participant (who has knowledge of his endpoint) to make the mapping.

#### Implement a standardized specification

On the durability side this project will use a standardized specification for IOT sensors. This will allow this project to be integrated into others more easily. To do this, an overview of the current state of the art sensor specifications will be provided and compared on two points, compatibily and support. Compatibility refers to the ability of the specification to represent the wide variety of iot sensors currently being used accuratly. The support criteria aims to select a specification based on which one is used and can be used by the field. Many specifications exits, but which one is the current market standard and research prefered is a key factor.

![alt text](./img/specslide.png "specslide")
An overview of the specification goal

#### X based web service

The project will work on a state of the art overview of web services in the context of an IOT sensor registry. Different approaches will be looked at and compared based on features, complexity and ease of use. One of these will be implemented in ApiApi.

#### Advanced querying

In the current ApiApi base users can only query for data dumps. The project will improve the querying capabilities by allowing for queries based on charecteristics. For example location or type of sensor. 

## Proof of concept

The project will provide a  proof of concept to visualise the capabilities of the improved ApiApi. This proof of conept exists of several steps.

![alt text](./img/improvedApiApiflowwpoc.png "apiapi poc")

### ApiApi server

An ApiApi server will be created and populated with a openly available data sources. These sources will be sampled from a variety of differnt IOT sensors. The server will support all improved feature: user addition, standarized mapping and advanced querying.

### User sensor

I will connect my own sensor to the above mentioned ApiApi server to demonstrate civil participation. This sensor will be a simple (propabily raspberry pi based) system.

### IOT registry

As visualisation of the ApiApi server i will set up an IOT registry which displays the sensors on a map. This will be an IOT registry based the lab9k implementation: https://github.com/lab9k/Internet-of-Things-Registry

<a name="IOTsensors"/>

## what are the sensors used in IOT?


<a name="deelfietsrek"/>

| sensor | 
| ---- |
| [deelfietsrek](#deelfietsrek) | 
| [fietsrek](#fietsrek) | 
| [wifi](#wifi) | 
| [smart lighting](#smartlighting) | 
| [camera](#camera) | 
| [safe crossing](#safecrossing) | 
| [parkeergarage](#parkeergarage) | 
| [deelwagens](#deelwagens) | 
| [parkeerplaatsen](#parkeerplaatsen)
 | 

### deelfietsrek

https://data.stad.gent/explore/dataset/donkey-republic-beschikbaarheid-deelfietsen-per-station/table/
https://data.stad.gent/explore/dataset/blue-bike-deelfietsen-gent-dampoort/table/
https://data.stad.gent/explore/dataset/blue-bike-deelfietsen-gent-sint-pieters-st-denijslaan/table/
https://data.stad.gent/explore/dataset/blue-bike-deelfietsen-gent-sint-pieters-m-hendrikaplein/table/
https://data.stad.gent/explore/dataset/donkey-republic-deelfietsen-stations-locaties/table/

### fietsrek

https://data.stad.gent/explore/dataset/real-time-bezettingen-fietsenstallingen-gent/table/

<a name="wifi"/>
<a name="smartlighting"/>
<a name="camera"/>
<a name="safecrossing"/>


<a name="parkeergarage"/>

### parkeergarage

https://data.stad.gent/explore/dataset/bezetting-parkeergarages-real-time/table/

<a name="deelwagens"/>

### deelwagens

https://data.stad.gent/explore/dataset/real-time-locaties-deelwagen-partago/table/
https://data.stad.gent/explore/dataset/cambio-standplaatsen/table/

<a name="parkeerplaatsen"/>

### parkeerplaatsen

https://data.stad.gent/explore/dataset/straatparkeerplaatsen-gent

<a name="deelwagens"/>

### deelwagens

https://data.stad.gent/explore/dataset/real-time-locaties-deelwagen-partago/table/


<a name="model"/>

## Sensor Description

| metric |  explenation | 
| ---- | ---- |
| universality |  To which extend is the model able to discribe the different kinds of iot sensors | 
| support |  What is the support of the model | 

<a name="ngsi"/>

### Simple NGSI model


The simple NGSI data model used for the Orion context broker uses three elements: Entities, Attributes and Metadata. Entities can have multiple Attributes, and Attributes can have multiples Metadata. An example of an Entity is a bike stall, room or parking spot. An example of an Attribute is the amount of bikes left, the temperature or the air pressure. Metadata can be the accuracy or timestamp.
All entities must have an id, and may have a type. Entities are uniquely identified by the combinations of id and type.
All attributes must have a name, type and value ([type?](https://stackoverflow.com/questions/48670901/primitive-types-supported-by-fiware-orion-context-broker)).
All metadata must have a name, type and value.

![alt text](./img/Ngsi-data-model.png "NGSI_API_data_model") 

### NGSI


https://fiware-datamodels.readthedocs.io/en/latest/Device/DeviceModel/doc/spec/index.html

<a name="ssnsosa"/>

### SOSA
https://www.w3.org/TR/vocab-ssn/

<a name="sensorthings"/>

### SensorThings_API_data_model

![alt text](./img/SensorThings_API_data_model.svg.png "SensorThings_API_data_model") 

https://en.wikipedia.org/wiki/SensorThings_API

<a name="saref4city"/>

### ETSI SAREF

![alt text](./img/smartM2M.png "SAREF4CITY") 

<a name="sensorml"/>

### SensorML


https://en.wikipedia.org/wiki/SensorML


### SAREF4CITY

https://ec.europa.eu/digital-single-market/en/news/etsi-releases-three-new-saref-ontology-specifications-smart-cities-industry-40-and-smart

### Web of Things WoT

https://www.w3.org/TR/wot-thing-description/

![alt text](./img/wotscheme.png "Web of Things scheme") 

### Applicatieprofiel 

Geen voor sensoren beschikbaar

### Input validation

One way to detect invalid sensor addition requests is to validate the format of the input.

#### SHACL

SHACL (Shapes Constraint Language) is a language for validating RDF graphs against a set of constraints. SHACL uses a concept of 'shape graphs' which it compares to the data (represented in a 'data graph').

https://www.w3.org/TR/shacl/

<a name="webservice"/>

## Web services

WADL: https://www.w3.org/Submission/wadl/

WSDL: https://www.w3.org/TR/wsdl.html

OWL-S: https://www.w3.org/Submission/OWL-S/

GML: https://www.w3.org/Mobile/posdep/GMLIntroduction.html

### Evaluation metrics

| Metric | 
| ---- |
| Performance | 
| Complexity | 
| Ease of use | 

### SOAP

'Other frameworks including CORBA, DCOM, and Java RMI provide similar functionality to SOAP, but SOAP messages are written entirely in XML and are therefore uniquely platform- and language-independent.'
https://www.tutorialspoint.com/soap/what_is_soap.htm

### REST

does not carry state (needs to be handles client side) (https://www.guru99.com/comparison-between-web-services.html)

###  GraphQL

https://graphql.org/

### Falcor

https://netflix.github.io/falcor/

### RPC

### Json API

https://jsonapi.org/

### Odata

https://www.odata.org/

### SPARQL 

### Sensorsthings

https://en.wikipedia.org/wiki/SensorThings_API

![alt text](./img/blocks/REST.png "REST")
![alt text](./img/blocks/MQTT.png "MQTT")
[![alt text](./img/blocks/sensorthingsModel.png "sensorthings model")](#sensorthings)
![alt text](./img/blocks/jsonld.png "JSON-LD")

SensorThings API is an OGC (Open Geospatial Consortium) approved standard for an IOT API. It defines among others a data model and a REST/MQQT specification. Several implementations of this standard are under development.
The SensorThings API description is split up into 2 parts, sensing and tasking core. The sensing defines API interactions for sensors and their observations, while the tasking core part works around sensor actions. Since sensor actions are not relevant for this subject, only the sensing core will be described.

#### REST

##### Creating and updating

Entity creating can be done by HTTP POST request to the collection URL. The entity is represented in the body usign JSON format, so the content-type should  be set to application/json. An entity can be of one of many types as represented in the data model. Some of those entities have additional contraints when creating.

| Create a Datastream entity | SHALL link to a Thing entity. SHALL link to a Sensor entity. SHALL link to an ObservedProperty entity. | 
| ---- | ---- |
| Create an Observation entity | SHALL link to a Datastream entity. SHALL link to a FeatureOfInterest entity. If no link specified the service SHALL create a FeatureOfInterest entity from the content of the Location entities. | 
[source](http://docs.opengeospatial.org/is/15-078r6/15-078r6.html#60)

An example entity payload is: [source](http://docs.opengeospatial.org/is/15-078r6/15-078r6.html#60)

```JSON
  {
     "name":
  "thermostat",

     "description":"This is a smart thermostat with WiFi communication capabilities."
  }
```
While creating an entity, it is also possible to link existing entetities or create related entities at the same time.

Updating an entity can be done using a HTTP PATCH request to the URL of the individual entity. Implementations may support PUT request or JSON PATCH, but are not required to. The body simply contains the updated attribute in json encoding.

##### Querying

Querying entities happens by simply sending a HTTP GET request to the correct collection. Sensorthings describes a very broad range of query options. Many of these options are adapted from Odata. Query options are:

| $expand | Indicates which of the related entities to represent inline | 
| ---- | ---- |
| $select | Used to request only a subset of properties | 
| $count | A boolean used to indicate if the total count of collection entities is returned | 
| $orderby | Specify a property to order by | 
| $skip | Skips the first x results | 
| $top | Returns only the top x results | 
| $filter | This is a very broad option which supports comparison |  arithmetic and grouping operations. It allows for very complex structured queries. Ranging from string comparisons to geographical intersections etc. | 


#### MQTT

Sensorthings also provides a description for an MQTT interface. Note that, since it is written as a may, implementation are not required to support this

Sensorthings describes 4 MQTT subscription use cases:

Receiving updates of an entity set
Receiving updates of an entity
Receiving updates of an entity's property
Receiving updates of newly created entitys or updated entitys properties

#### Linked data



#### Implementations

* [FROST](https://github.com/FraunhoferIOSB/FROST-Server)

FROST (FRaunhofer Opensource SensorThings-Server) is an open source implementation of the first part of the SensorThings API written in Java. There is a working version available. It is being actively developed by Fraunhofer. 

https://www.geonovum.nl/uploads/documents/SensorThingsAPI%2BFROST_v01.pdf

* [GOST](https://github.com/gost/server)

GOST is a framework which implements the sensing part of the SensorThings API (Parts 2 and 3 are still under development, although the latest blogpost on the project is from Februari 2018). GOST is written in the GO programming language and developed by Geodan. It uses a PostgreSQL database.

*  [Whiskers](https://github.com/bmule/whiskers)

Whiskers is a framwork consisting of a Javascript client and a light weight server for IOT devices. Is it created by SensorUp and the GeoSensorWeb Lab, which also propsed the SensorThings API specification. At the moment the project is still under early development and there is no IOT device server

* [Mozilla STA](https://github.com/mozilla-sensorweb/sensorthings)

Mozilla STA is a Node impelementation of the SensorThings API developped by Mozilla. It uses PostgreSQL as database. It is no longer being actively developed and is replaced by Mozilla WOT? 


(Kind off) Restfull web service that users Odata protocol.
It uses json to respond
Real time sensor data can be published using the MQTT subsribtion model
it uses a predefined data model being a model that is based on the ISO 19156 
Supports linked data


#### Additional tools

##### [sensorthings-hcdt](http://sdk.sensorup.com/sensorthings-hcdt/examples/)

SensorThings Highchart and DataTable (HcDT) is a tool to easily visualize data from a SensorThings API written in Javascript

#### Sources

source: https://en.wikipedia.org/wiki/SensorThings_API#Comparison_between_OGC_SensorThings_API_and_OGC_Sensor_Observation_Servicesahttp://docs.opengeospatial.org/is/15-078r6/15-078r6.html#85


### OGC Sensor Observation Service (SOS)

![alt text](./img/blocks/SOAP.png "SOAP")
[![alt text](./img/blocks/sensorml.png "sensorml")](#sensorml)
![alt text](./img/blocks/XML.png "XML")

https://en.wikipedia.org/wiki/Sensor_Observation_Service

Older deprecated OGC sensor api standard, uses soap and xml. Does not support real time data. does not support linke data.

### NGSI-LD API

### FIWARE NGSI APIV2

![alt text](./img/blocks/REST.png "REST")
![alt text](./img/blocks/NGSIModel.png "NGSI")
![alt text](./img/blocks/jsonld.png "JSON-LD")

Orion context broker is a C++ implementation of the NGSIv2 REST API. It manages an the entire context lifecycle: Registration, updates, subscription and queries.

#### Data model

The Orion context broker uses the simple [NGSI data model](#simple-ngsi-model)

#### REST

##### Creation and updates

Creating entities can be done by HTTP POSt request to `v2/entities`. The entity is described using JSON format, so the content type should be set to application/json. The body contains the entity discription, which consists of an id, type and attributes. No type checking is done on the values

An example payload to `v2/entities` [source](https://fiware-orion.readthedocs.io/en/master/user/walkthrough_apiv2/index.html)

```JSON
{
  "id": "Room1",
  "type": "Room",
  "temperature": {
    "value": 23,
    "type": "Float"
  },
  "pressure": {
    "value": 720,
    "type": "Integer"
  }
} 
```

Entity attributes can be updated by HTTP PATCH request to `/v2/entities/{id}/attrs` with as payload the updated attributes. Single attributes can be updated by HTTP PUT request to `/v2/entities/{id}/attrs/{attrName}`. Note that metadata cannot be created independently from the attribute. 

An example payload to `/v2/entities/{id}/attrs` [source](https://fiware-orion.readthedocs.io/en/master/user/walkthrough_apiv2/index.html)

```JSON
{
  "temperature": {
    "value": 26.5,
    "type": "Float"
  },
  "pressure": {
    "value": 763,
    "type": "Float"
  }
}
```

##### Querying

Querying can be done by HTTP GET request `/v2/entities/{id}`. Filtering can be done by type (type parameter), id (idPattern parameter, which takes a regular expression) or attributes (q parameter). The attribute filter is described by [Simple Query Language](http://telefonicaid.github.io/fiware-orion/api/v2/stable) (specification -> Simple Query Langauge). This allows for value filtering (f.e. bike stalls with less than 5 free spaces) or geospatial filtering (all bike stalls in a 5 km radius)

Pagination is available for Queries to listing operations. Pagination is controlled by 3 URI parameters: limit, offset and options=count. Limit represents the maximum amount of returned entities, offset the number of elements to skip (counting from 0). Options=count enables the addition of a `Fiware-Total-Count` header which give the total amount of entities.

#### Linked data

The LD variant of the Orion context broker is Orion-LD. Orion-LD is an expansion of the standard Orion context broker so it inherits all the functionality of the standard broker, but adds support for linked data. The data is handled in JSON-LD format. 

Orion-LD uses a default context. This context can be found [here]( https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context.jsonld). The default context is unoverwritable, and will always be handled last (meaning there is no way to redefine core context terms, and trying to overwrite them with custom context wont work)

Data is stored fully expanded, and thus queries are internally expanded, matched and compacted again for the response.

It is possible to query the data as regular json. To do this, simply add `application/json` to the accepted response. `application/ld+json` is the default.

Some more anomalities are:

* As stated in the docs *NGSI-LD is not 100% JSON-LD*. It differs in that it does not return all context, only the custom context. The NGSI core context is excluded in responses.

* Unlike its non linked data counterpart, `GET /ngsi-ld/v1/entities` requests without restrictions are not allowed. Meaning you cannot just get all the entities. A restriction like `?type`, `?id` or similar has to be added

https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context.jsonld

#### Implementation

Together with the specification, FIWARE created the [Orion context broker](https://github.com/telefonicaid/fiware-orion). The Orion context broker is written in C++ and uses MongoDB for data storage. As noted before, there is also a linked data variant [Orion-LD](https://github.com/FIWARE/context.Orion-LD).

#### Sources

* https://fiware-orion.readthedocs.io/en/master/index.html
* http://telefonicaid.github.io/fiware-orion/api/v2/stable/
* https://github.com/FIWARE/context.Orion-LD
* https://github.com/telefonicaid/fiware-orion
* https://github.com/ScorpioBroker/ScorpioBroker
* https://github.com/sensinov/djane/



### Mozilla Web Thing API

![alt text](./img/blocks/REST.png "REST")
![alt text](./img/blocks/Websocket.png "Websocket")
[![alt text](./img/blocks/WoTModel.png "Web of Things model")](#web-of-things-wot)
![alt text](./img/blocks/jsonld.png "JSON-LD")

#### Data model

Mozilla Web Thing API

#### REST

##### Creation and updates

There is no described API method for Thing creation. Creation can be done code wise on the server side. This does make it possible to implement is RESTful, but that is up to the user.
There is however a documented way to set and update Thing properties. This can be done by issuing a PUT request to `http://mythingserver.com/things/pi/properties/led`. The PUT request should have a json body and corresponding application/json accept type. The body should countain the relevant properties and their values.

```JSON
{
  "led": true
}
```
A simple example PUT body taken from https://iot.mozilla.org/wot

##### Querying

RESTfull querying is documeted and supported on mulitple levels. All responses are given in JSON, and Accept types should be set to application/json.

All information (this includes all properties, actions, events and links) can be queried by issuing a GET request to `http://mythingserver.com/things/pi`.
Each individual piece of information can be requested by adapting the query url accordingly. For example, the temperature action can be queried individually by sending a GET request to `http://mythingserver.com/things/pi/properties/temperature` and all actions can be obtained by querying `http://mythingserver.com/things/pi/actions/`.
A full list of queryable resources are: all things, all properties or inidividual properties, all actions or individual actions, all events or individual events, individual actionrequests. Note that the specification does not include pagination or custom queries.

#### Web Socket

The Mozilla Web Thing API also allows for creation of a web socket. This is usefull since it allows for efficient updates in quick succesion and for even subscriptions. Using a web socket it is also possible to get information about multiple individual properties in a single request.

(setup)

Communicating via the websocket happpens by using POST requests. The POST request body should have a `messagetype` and `data` field. Supported `messagetypes` are: setProperty, requestAction, addEventSubscription, propertyStatus, actionStatus, event.

##### Creation and updates

The `messagetype` `setProperty` is used to set the property of a Thing. The data field should contain the to set property(ies).
The `messagetype` `requestAction` is used to request and action. The data field should hold the action.

##### Querying

Direct querying via websocket is not possible. Data can be retrieved from the websocket by subscribing to events. The Web Thing will then send a status message when there is a chance. `propertyStatus` `actionStatus` `event` are `messagetypes` for Web Thing to client communication. Subscribing to an event can be done with the `addEventSubscription` `messagetype`. The data field is used to specify the event to subscribe to.

#### Linked Data

Linked data is supported since the used Mozilla WebThing data model is defined using Json-LD. Since there is no standarized API documented way of creating Things, the method for using linked data depends on the implementation.

#### Implementations

There is a WebThing API in every major language. A list of WebThing API's:

| programming language |  creator |  status |  url | 
| ---- | ---- | ---- | ---- |
| Node.js | Mozilla |  | https://github.com/mozilla-iot/webthing-node | 
| Python | Mozilla |  | https://github.com/mozilla-iot/webthing-python | 
| Java | Mozilla |  | https://github.com/mozilla-iot/webthing-java | 
| Rust | Mozilla |  | https://github.com/mozilla-iot/webthing-rust | 
| Arduino | Mozilla |  | https://github.com/mozilla-iot/webthing-arduino | 
| MicroPython | Mozilla |  | https://github.com/mozilla-iot/webthing-upy | 
| Moddable | Moddable | deprecated | https://github.com/Moddable-OpenSource/moddable/blob/public/documentation/network/webthings.md | 
| Atmosphere IoT | Atmosphere IoT |  | https://developer.atmosphereiot.com/documents/guides/gettingstartedwebthings.html | 
| Javascript | rzr |  | https://github.com/rzr/webthing-iotjs | 
| C# | lillo42 |  | https://github.com/lillo42/webthing-csharp | 
| Go | rzr |  | https://github.com/rzr/webthing-go | 
| Go | dravenk |  | https://github.com/dravenk/webthing-go | 
| ESP-IDF | akshayvernekar |  | https://github.com/akshayvernekar/esp-webthing | 
| PHP | maliknaik16 |  | https://github.com/maliknaik16/webthing-php | 
| Python | hidaris |  | https://github.com/hidaris/aiowebthing | 

#### Sources

https://iot.mozilla.org/wot/


### others

'Messaging is the major alternative to REST & SOAP that's still in use - so things like JMS, RabbitMQ and so on. You can create some highly complex, distributed systems using message passing.
Distributed object services like COM, Corba, EJBs. They're not really as popular today as they used to be but you certainly can find them knocking around.
There's also Java RMI, in fact most languages have a language specific mechanism for remote procedure calls. In a homogeneous environment they can be used as the basis of a distributed architecture.'
https://stackoverflow.com/questions/36101446/alternatives-to-rest-api-pattern/40208024


https://www.rabbitmq.com/

https://kafka.apache.org/

### Other sources

https://www.tutorialspoint.com/soap/what_is_soap.htm
https://www.guru99.com/comparison-between-web-services.html
https://leapgraph.com/rest-api-alternatives

check dit: https://www.etsi.org/deliver/etsi_ts/118100_118199/118109/02.13.01_60/ts_118109v021301p.pdf

|  | OGC SensorThings API | OGC Sensor Observation Service (SOS) | FIWARENGSIAPIV2 | MozillaWOT | 
| ---- | ---- | ---- | ---- | ---- |
| Encoding | JSON | XML | JSON | JSON | 
| Architecture Style | Resource Oriented Architecture | Service Oriented Architecture |  |  | 
| Binding | REST | SOAP | REST | REST | 
| Inserting new sensors or observations | HTTP POST (e.g. CRUD) | using SOS specific interfaces e.g. RegisterSensor() InsertObservation() |  HTTP POST | Code | 
| Deleting existing sensors | HTTP DELETE | using SOS specific interfaces i.e. DeleteSensor() |  HTTP DELETE |  Code | 
| Pagination | $top $skip $nextLink | Not Supported | limit offset count | Not Supported | 
| Pub/Sub Support | MQTT and SensorThings MQTT Extension | Not Supported | HTTP subscription and accumulator service | Web Socket | 
| Updating properties of existing sensors or observations | HTTP PATCH and JSON PATCH | Not Supported | HTTP PATCH and HTTP PUT | HTTP PATCH and HTTP PUT | 
| Deleting observations | HTTP DELETE | Not Supported | HTTP DELETE |  | 
| Linked data support | JSON-LD | Not Supported | JSON-LD in the Orion-LD extension |  | 
| Return only the properties selected by the client | $select | Not Supported | attrs | Not Supported | 
| Return multiple O&M entities (e.g. FeatureOfInterest and Observation) in one request/response | $expand | Not Supported |  | 
| Security |  |  | HTTPS and acces control via PEP Proxy GE |  | 
| Conditional Querying | yes | Not Supported | yes | Not Supported | 
| Support for external vocabularies |  |  | yes |  | 

## Papers

(Placeholder for a list of relevant papers)

## Documentation

<a name="apiapidoc"/>

### APIAPI

An API description provid by Jef: https://apiapi-dev.herokuapp.com/api-docs/

<a name="maplink"/>

### IoT Map

github: https://github.com/lab9k/Internet-of-Things-Registry

To run, use following environment variables (in a .env file in the root dir)

```JSON
LANGUAGES=da,en,nl

DEFAULT_LOCALE=nl

 
CITY_NAME="Gent"

CITY_HEADER_THUMBNAIL="https://stad.gent/themes/contrib/gent_base/build/styleguide/img/svg/build/logo--cyan.svg"

## URLS

ACC_URL=https://festive-kalam-ee8ea6.netlify.com/

PROD_URL=https://festive-kalam-ee8ea6.netlify.com/

API_ROOT= ---The root adress of your api---
ROOT= ---The root adress of your server---

AUTH_ROOT=https://acc.api.data.amsterdam.nl/

 

## Map configuration

MAP_ROOT=http://geo.gent.be/geoserver/gwc/service/wmts

MAP_MAX_ZOOM=19

MAP_DEFAULT_ZOOM=15

MAP_CENTER_LATITUDE=51.0507

MAP_CENTER_LONGITUDE=3.70557

 
NODE_ENV=production
```

| Variable        | Description   
| ------------- |:-------------:| 
| LANGUAGES ||
| DEFAULT_LOCALE ||
| CITY_NAME ||
| CITY_HEADER_THUMBNAIL ||
| ACC_URL | ? |
| PROD_URL | ? |
| API_ROOT | The root adress of the api with the sensor data. (see below)|
| ROOT | The root adress of the server where the api is hosted |
| AUTH_ROOT | ? |
| MAP_ROOT | The endpoint of the map |
| MAP_MAX_ZOOM ||
| MAP_DEFAULT_ZOOM ||
| MAP_CENTER_LATITUDE ||
| MAP_CENTER_LONGITUDE ||
| NODE_ENV ||

Datapoints should be formatted in an json array.
This is an example of a working datapoint:

```JSON
  {
    "id": "12117",
    "reference": "Nieuwpoort 31",
    "application": "IOT-registry",
    "types": [
      {
        "name": "location sensor",
        "application": "IOT-registry",
        "description": "This is the location of one of the Donkey Republic Bike sharing stations. (owned by the City of Ghent)"
      }
    ],
    "categories": [
      "Location"
    ],
    "longitude": 3.7300175,
    "latitude": 51.0561403,
    "organisation": "Digipolis Ghent",
    "undefined": ""
  }
```
