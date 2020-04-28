# Adapting an open source api collection framework to support durable addition and publication of IoT sensor data using state of the art standards.
 
![alt text](./img/Questions.png "Questions")

* [What are the sensors used in IOT?](#IOTsensors)
* [What model supports the variety of IOT sensors](#model)
* [How to add your sensor to the registry](#add)
* [Which web service to use](#webservice)
* [How to link APIAPI - IOT registry](#maplink)

## Thesis goals

* Extend the apiapi framework to facilitate simple addition of external sensors.
* Set up an IoT sensor map which combines multiple open data endpoints
* Add my own sensor the sensor map
* Write recommendation about which specification to use for publication of iot-sensor data.

### Extend the apiapi framework to facilitate simple addition of external sensors.

First create a state of the art overview of the current used web service protocols and select one to use in this project. 

Further, to make the POC two steps have to be taken:
  * Alter the back end to facilitate these external addition requests

    Depending on the chosen protocol this implementation will vary. The core feature is that administrator is able to see and judge addition requests in an simple and straightforward manner.

  * Create a front end interface where the user can register the sensor

    I will create/adapt a front end interface where the user is able to map their sensor and data output to the required format for addition in the API collection.


### Set up an IoT sensor map which combines multiple open data endpoints

I will set up a server which hosts and apiapi and IoT map sensor. I will use this server to combine different available open API's into one endpoint. Users will be able to add their own sensors due to the above mentioned functionality.

### Add my own sensor the sensor map

### Write recommendation about which specification to use for publication of iot-sensor data.

I will make an overview and evaluation of the different standards/specifications that exist for representing sensor data. I will implement this specification in the hosted server as mentioned above.

From this two research questions can be defined

### Research Questions

* What web service is best fit to facilitate the addition of a sensor to the ApiApi platform?
* Which specification can be used to publish the sensor data on the ApiApi platform?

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

WS: Web Service
SS: Sensor Semantics
N: Not interesting

| Name | Topic | Link | Searchterm |
| ---- | ---- | ---- | --- |
| Comparison of SOAP and REST Based Web Services Using Software Evaluation Metrics | WS | https://ieeexplore.ieee.org/abstract/document/5429290 | google scholar, web service sensor
| SemSOS: Semantic Sensor Observation Service  | SS | https://www.researchgate.net/publication/224501992_SemSOS_Semantic_sensor_Observation_Service | google scholar, web service sensor
LDaaSWS: Toward Linked Data as a Semantic Web Service  | WS | https://www.researchgate.net/publication/277715707_LDaaSWS_Toward_Linked_Data_as_a_Semantic_Web_Service | google scholar, web service sensor
| Linked Sensor Data: RESTfully serving RDF and GML | WS | https://eprints.soton.ac.uk/271743/1/ssn09-krp-03.pdf | google scholar, web service sensor
| Distributed semantic sensor web architecture | N | https://www.researchgate.net/profile/Hoan_Suk_Choi/publication/261074491_Distributed_semantic_sensor_web_architecture/links/57c4e22f08ae9b0c824c29cc/Distributed-semantic-sensor-web-architecture.pdf | google scholar, web service sensor
| A distributed geospatial infrastructure for Sensor Web | WS | https://www.sciencedirect.com/science/article/pii/S0098300404001979 |  google scholar, web service sensor
| GraphQL­LD: Linked Data Querying with GraphQL || https://biblio.ugent.be/publication/8578324/file/8579408.pdf | google scholar, GraphQL
| Semantics and Complexity of GraphQL | N | https://dl.acm.org/doi/pdf/10.1145/3178876.3186014 | google scholar, GraphQL
| Bridges between GraphQL and RDF || https://www.w3.org/Data/events/data-ws-2019/assets/position/Ruben%20Taelman.pdf | google scholar, GraphQL
| A Review of Semantic Sensor Technologies in Internet of Things Architectures | SS | http://downloads.hindawi.com/journals/complexity/2019/6473160.pdf | google, semantic sensor description |

### Comparison of SOAP and REST Based Web Services Using Software Evaluation Metrics

The paper compares Rest and SOAP based web services based on several criteria of which the most intersting are execution speed, functionality, complexity and efficiency. REST excels in  execution speed (4 times faster), complexity and efficiency (uses caching, load balancing). SOAP is more functional since it supports asynchornous requests and is not bound to HTTP. The paper concludes by stating that REST is prefered in 'projects that require greater scalability, compatibility and performance'. SOAP is prefered in projects that require security and reliability.

### Linked Sensor Data: RESTfully serving RDF and GML

The paper describes the creation of a REST endpoint that serves both GML as RDF data. Sensor data from coastal sensors is used. The papers also describes some compatibility problems.

### LDaaSWS: Toward Linked Data as a Semantic Web Service

The paper proposes an extension of the OWL-S library to support SPARQL queries.

### SemSOS: Semantic Sensor Observation Service

The papers proposes an extension of the SOS onthology that allows for modelling more high level information

### A distributed geospatial infrastructure for Sensor Web

Outdated (2003) description of a pre rest web service that allows for geospatial retrieval of sensor data.

### GraphQL­LD: Linked Data Querying with GraphQL

Method to query linked data using GrapQL by convertering the graphql query to sparql, and in turn converting the sparql response to graphql, clientside.

## Documentation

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
