# Adapting an open source api collection framework to support durable addition and publication of IoT sensor data using state of the art standards.
 
Everyone has parked his car before, connected to a public wifi network or rented a bike from a bike sharing stall. Besides giving you a bike, parkingspot or wifi acces these services do something else, produce data. This data however is distributed and not compatible. Everyone hosts his own endpoint and uses his own standards. This work will focus on creating a durable and scalable framework to combine these endpoints and present a uniform and standardised interface to query this data.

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

The project works on comparing state of the art web service architectures to implement the best fit for the ApiApi needs. Web services will be compared feature wise based on 
To continue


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


SAREF4CITY

https://ec.europa.eu/digital-single-market/en/news/etsi-releases-three-new-saref-ontology-specifications-smart-cities-industry-40-and-smart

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



(Kind off) Restfull web service that users Odata protocol.
It uses json to respond
Real time sensor data can be published using the MQTT subsribtion model
it uses a predefined data model being a model that is based on the ISO 19156 
Supports linked data

|  | 	OGC SensorThings API | 	OGC Sensor Observation Service (SOS) | 
| ---- | ---- | ---- |
| Encoding | 	JSON | 	XML | 
| Architecture Style | 	Resource Oriented Architecture | 	Service Oriented Architecture | 
| Binding | 	REST | 	SOAP | 
| Inserting new sensors or observations | 	HTTP POST (e.g. CRUD) | 	using SOS specific interfaces |  e.g. RegisterSensor() InsertObservation() | 
| Deleting existing sensors | 	HTTP DELETE | 	using SOS specific interfaces |  i.e. |  DeleteSensor() | 
| Pagination | 	$top $skip $nextLink | 	Not Supported | 
| Pub/Sub Support | 	MQTT and SensorThings MQTT Extension | 	Not Supported | 
| Updating properties of existing sensors or observations | 	HTTP PATCH and JSON PATCH | 	Not Supported | 
| Deleting observations | 	HTTP DELETE | 	Not Supported | 
| Linked data support | 	JSON-LD | 	Not Supported | 
| Return only the properties selected by the client | 	$select | 	Not Supported | 
| Return multiple O&M entities (e.g. |  FeatureOfInterest and Observation) in one request/response | 	$expand | 	Not Supported | 


source: https://en.wikipedia.org/wiki/SensorThings_API#Comparison_between_OGC_SensorThings_API_and_OGC_Sensor_Observation_Services

### OGC Sensor Observation Service (SOS)

![alt text](./img/blocks/SOAP.png "SOAP")
[![alt text](./img/blocks/sensorml.png "sensorml")](#sensorml)
![alt text](./img/blocks/XML.png "XML")

https://en.wikipedia.org/wiki/Sensor_Observation_Service

Older deprecated OGC sensor api standard, uses soap and xml. Does not support real time data. does not support linke data.

### NGSI-LD API 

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

```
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

```json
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
