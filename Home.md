# Adapting an open source api collection framework to support durable addition and publication of IoT sensor data using state of the art standards.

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

* Which web service is best fit to facilitate the addition of a sensor to the ApiApi platform?
* Which specification used for publication of the sensor data is able to cope with the wide variety in IoT devices?

## Web services

WADL: https://www.w3.org/Submission/wadl/

WSDL: https://www.w3.org/TR/wsdl.html

OWL-S: https://www.w3.org/Submission/OWL-S/

### SOAP

see paper 1

does carry state

### REST

see paper 1
does not carry state (needs to be handles client side) (https://www.guru99.com/comparison-between-web-services.html)


## Papers

| Name | Topic | Links |
| ---- | ---- | ----
| Comparison of SOAP and REST Based Web Services Using Software Evaluation Metrics | WS | https://ieeexplore.ieee.org/abstract/document/5429290 |
| SemSOS: Semantic Sensor Observation Service  | SS | https://www.researchgate.net/publication/224501992_SemSOS_Semantic_sensor_Observation_Service | LDaaSWS: Toward Linked Data as a Semantic Web
Service  | WS | https://www.researchgate.net/publication/277715707_LDaaSWS_Toward_Linked_Data_as_a_Semantic_Web_Service
| Linked Sensor Data: RESTfully serving RDF and GML | WS | https://eprints.soton.ac.uk/271743/1/ssn09-krp-03.pdf

### Comparison of SOAP and REST Based Web Services Using Software Evaluation Metrics

The paper compares Rest and SOAP based web services based on several criteria of which the most intersting are execution speed, functionality, complexity and efficiency. REST excels in  execution speed (4 times fasater), complexity and efficiency (uses caching, load balancing). SOAP is more functional since it supports asynchornous requests and is not bound to HTTP. The paper concludes by stating that REST is prefered in 'projects that require greater scalability, compatibility and performance'. SOAP is prefered in projects that require security and reliability.

## Documentation

### APIAPI

An API description provid by Jef: https://apiapi-dev.herokuapp.com/api-docs/

### IoT Map

gihtub: https://github.com/lab9k/Internet-of-Things-Registry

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