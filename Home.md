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

### Bike Sharing Stations

With more and more citys opting out of traffic in the centre and people being more ecological sentient, biking has become more prominent. Both private organisations as goverments work on facilitating this need by offering bikes for rent for a short period of time. Ideal for daily commuters and tourists alike, bike sharing is a common sight nowadays. 
Two sorts of bike sharing can be destuingished: using pre designated bike stalls and free parking. When using bikestalls, bikes can be rent from designated places, for example a train station or important square, and have to be deposited in another designated stall. Another option is that bikes are use and left wherever, and by using an app the next renter is able to locate the bike. Although some other types of shared transport use the free parking option, shared bikes use pre destignated spots almost always. 
Pracitcally, this means that bikes can be represente as hubs rather than as individual objects. No information about a single bike is needed, since most of the time all bikes are the same. The amount of bikes on a certain location hold enough information to inform consumers. Of course, individual bike information could be usefull for example for traffic flow identification, but most of the time this information is not available.

#### Example: Donkey Republic in Ghent

Donkey Republic, know for its orange bikes, is a private company that rents bikes all over Europe, and among others in Ghent. They use the bike hub model, where you can rent a bike in a hub, and return it to another. Donkey Republic offers two open endpoints, one that includes bike hub locations and one which includes statistics about the hubs. They are linked togehter via the station_id. Actual information includes the numbers of bikes rented, the number of bikes available and the number of bikes returning to the location. Station information includes a geographical location, both in coordinates as in address representation.

```JSON
    {
      "datasetid": "donkey-republic-beschikbaarheid-deelfietsen-per-station",
      "recordid": "1cde6c8aa7b60dff02a28fdb91c87d2e83a63a57",
      "fields": {
        "last_reported": "1594416586",
        "num_docks_available": 3,
        "is_renting": 1,
        "station_id": "16707",
        "is_installed": 1,
        "num_bikes_available": 1,
        "is_returning": 1
      },
      "record_timestamp": "2020-07-19T15:01:22.257000+00:00"
    },
```
A single record taken from the Donkey Republic availability endpoint

```JSON
    {
      "datasetid": "donkey-republic-deelfietsen-stations-locaties",
      "recordid": "85fcd042f7e0714b605361adf0f1f64416daf310",
      "fields": {
        "lat": 51.0414604,
        "geopunt": [
          51.0414604,
          3.739257
        ],
        "lon": 3.739257,
        "name": "Keizervest 8",
        "station_id": "16707"
      }
```
A single record taken from the Donkey Republic location endpoint

https://data.stad.gent/explore/dataset/donkey-republic-beschikbaarheid-deelfietsen-per-station/table/
https://data.stad.gent/explore/dataset/donkey-republic-deelfietsen-stations-locaties/table/

#### Example: Blue Bike in Ghent

Blue Bike is another bike sharing operator in Ghent. Blue bike also uses the hub concept, but takes a more centralized approach. Ghent has only 3 Blue Bike stations near it major trainstation: two near Ghent Sint Pieters and one near Ghent Dampoort. While the amount of hubs is only a fraction of Donkey Republic, each hub holds dozens of bikes. Bikes can be rented using a key machine and have to be returned to the same station as rented from.
Blue Bike offers 3 publicly available endpoints, one for each station. This means each endpoint only contains one entry with all the information of the hub. This includes the amount of bikes in use, the amount of bikes available, the amount of bikes in maintainance and the geographical loction given in coordinates.

```JSON
    {
      "datasetid": "blue-bike-deelfietsen-gent-dampoort",
      "recordid": "ea57a2c4ee7cebf604f6d15fe6e8c63ec41f931f",
      "fields": {
        "capacityinuse": 6,
        "geometry": [
          51.056083,
          3.740194
        ],
        "capacityavailable": 56,
        "capacitytotal": 64,
        "capacityinmaintenance": 4,
        "test": "Station Gent-Dampoort"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [
          3.740194,
          51.056083
        ]
      },
      "record_timestamp": "2020-07-19T15:25:00.793000+00:00"
    }
```
The only record from the Blue Bike Ghent Dampoort endpoint


https://data.stad.gent/explore/dataset/blue-bike-deelfietsen-gent-dampoort/table/
https://data.stad.gent/explore/dataset/blue-bike-deelfietsen-gent-sint-pieters-st-denijslaan/table/
https://data.stad.gent/explore/dataset/blue-bike-deelfietsen-gent-sint-pieters-m-hendrikaplein/table/



### Public Bike stalls

Although seemingly most bikes are litterel all over the sidewalk, public bike stalls are still a popular and secure way to secure your bike. Although in general a simple concept: a piece of metal secured to the ground, some more modern bike stalls are outfitted with sensor to get an idea of occupacy.

#### Example: Sheltered bike stalls in Ghent 

The city of Ghent has two big sheltered bike stalls, located under the Sint-Michielsbrug on the Korenmarkt and under the Emile Braunplein. Both of these bike stalls are underground and sheltered, which makes recording occupancy easier. A total of around 350 places are available. The city of Ghent provides an publicly available endpoint which holds realtime information about occupacy of these stalls. The amount of occupied and free places are given, together with the facility name. Note that there is no clear location given. While a human could deduct the location by the `facilityname`, this is not a machine clear indication at all. Besides, without an exact geogprahical location, it is hard for a machine to locate the facility. This shows already shows one of the biggest problems with publicy available data: its inconsitency

```JSON
    {
      "datasetid": "real-time-bezettingen-fietsenstallingen-gent",
      "recordid": "7bb687b9a8574afce64b23b91b124198cc9bd292",
      "fields": {
        "occupiedplaces": 141,
        "id": "48-1",
        "facilityname": "Korenmarkt",
        "time": "2020-07-19T16:10:00+00:00",
        "freeplaces": 94,
        "totalplaces": 235
      },
      "record_timestamp": "2020-07-19T16:10:01.232000+00:00"
    }
```

One of the two publicly available bike stall records.

https://data.stad.gent/explore/dataset/real-time-bezettingen-fietsenstallingen-gent/table/


### Parking Garages

Parking garages are one of the most efficient places to park your car in the city centre. Mostly hidden away under squares parking garages can hold hundreds of cars without being a nuance. Note that while an example of a parking garage is given, this model can be used for any form of clustered parking spots, as long as the places are viewed as one entity instead of individual (similar to bike hubs covered previously). For example fenced of squares with barriers can have a similar structure.  

#### Example: Parking garages in the city of Ghent

The city of Ghent provides an single publicly available endpoint with real time information about it major parking garages. A total of 6 records are available which covers the parkings in: Savaanstraat, Sint-Michiels, Sint-Pietersplein, Vrijdagmarkt, Ramen, Reep. A single record is hefty and contains a lot of information. This information includes the capacity, occupacy and location both in coordinates as address. Besides the essentials also opening times and contact information is available. Note that this information contains a lot of redundancy. For example the coordinates are given using three different notations: `latitude/longtitude` ,`geo_location` ,`geometry`. While `latitude/longtitude`  and `geo_location` are simply redundant, a parking garage is ofcourse not a geometrical point. This shows another challenge of publicly available data: everyone can give his own interpretation to keywords, wheter they are correct or not.


```JSON
    {
      "datasetid": "bezetting-parkeergarages-real-time",
      "recordid": "96ecf8e52ce0a558e72c7cb0514c38061387a40b",
      "fields": {
        "totalcapacity_test": 540,
        "lastmodifieddate": "2016-04-12T12:57:37+00:00",
        "open": "True",
        "id": "12687",
        "lastupdate": "2020-07-19T18:30:00+00:00",
        "from": "00:00",
        "daysopen": "[\"MONDAY\", \"TUESDAY\", \"WEDNESDAY\", \"THURSDAY\", \"FRIDAY\", \"SATURDAY\", \"SUNDAY\"]",
        "openingtimes": "[{\"to\": \"23:59\", \"from\": \"00:00\", \"days\": [\"MONDAY\", \"TUESDAY\", \"WEDNESDAY\", \"THURSDAY\", \"FRIDAY\", \"SATURDAY\", \"SUNDAY\"]}]",
        "suggestedfullthreshold": 2,
        "to": "23:59",
        "geo_location": [
          51.04862,
          3.72225
        ],
        "latitude": "51.04862",
        "parkingserver": "{\"id\": 1005, \"name\": \"ITG Gent\"}",
        "contactinfo": "Tel.: 09 266 29 40",
        "description": "Savaanstraat",
        "city": "{\"id\": 1004, \"name\": \"Gent\"}",
        "suggestedfreethreshold": 2,
        "capacityrounding": 1,
        "availablecapacity": 455,
        "address": "Savaanstraat 13\n9000 Gent",
        "newopeningtimes": "{\"to\": \"23:59\", \"from\": \"00:00\", \"days\": [\"MONDAY\", \"TUESDAY\", \"WEDNESDAY\", \"THURSDAY\", \"FRIDAY\", \"SATURDAY\", \"SUNDAY\"]}",
        "name": "P04 Savaanstraat",
        "longitude": 3.72225,
        "suggestedcapacity": "ACTUAL",
        "parkingstatus": "{\"activeRoute\": \"\", \"lastModifiedDate\": \"19/07/2020 18:30:00\", \"availableCapacity\": 455, \"suggestedCapacity\": \"ACTUAL\", \"open\": true, \"totalCapacity\": 540}",
        "totalcapacity": 540
      },
      "geometry": {
        "type": "Point",
        "coordinates": [
          3.72225,
          51.04862
        ]
      },
```

https://data.stad.gent/explore/dataset/bezetting-parkeergarages-real-time/table/


### Car sharing

Car sharing is a concept that becomes increasingly popular. Since cars are expensive and ecologically taxing car sharing is a budget friendly and  green alternative for people who do not need a car frequently. The city is a perfect place to implenent this concept. City centre car traffic is being activly reduced by the goverment, and bikes and other types of transport are becoming a more convienent method to get around. This together with the scarcity and price of parking spots makes the city an interesting ground for car sharing. Car sharing mostly follows the hub concept, where groups of parking spots are designated for car sharing initiatives or certain car sharing companies. After using the car, it should be returned to its original spot. Some car sharing companies also offer (exclusivly) electrical vechicles, which makes it even more ecological. These spots should then include a charging point for the car.

#### Example: Cambio

Cambio is the biggest and most known provider for car sharing in Flanders. Cambio cars can be found all over Flanders. Cambio provides an publicly avaible endpoint with information about its car sharing spots. At time of writing there are 641 entries. Each entry corresponds with a hub of cars, which means multiple cars can be present in one entry. An entry contains  information about which vehicleclasses are present in the hub and the location in both coordinate as address representation. It also contains some additional information about anomalities about the spot (for example road works in progress). Also note that the endpoint does not include real time information about the availability of the cars, only about the station.

```JSON
    {
      "datasetid": "cambio-standplaatsen",
      "recordid": "c6ae29f0f1e399c32e4415aaa4890ce13dc7e5d2",
      "fields": {
        "information": "{\"access\": \"Op deze standplaats kan je de wagen zowel met de kaart als via de app openen.\", \"description\": \"Mei 2016 - Opgepast, wegens werken (van langere duur) is de standplaats iets moeilijker bereikbaar met de auto. De standplaats bereik je met de auto best via de Nationalestraat - de Schoytestraat - Rosier.\", \"location\": \"De standplaats bevindt zich op het Vleminckveld (dwarsparkeerplaatsen nabij het Mechelseplein en vlakbij kruispunt met Rosier).\"}",
        "displayname": "Vleminckveld",
        "name": "Vleminckveld",
        "vehicleclasses": "[{\"displayName\": \"S Micro autom. 2+2pl\", \"id\": \"BEL-510\"}, {\"displayName\": \"S Mini\", \"id\": \"BEL-469\"}, {\"displayName\": \"XL Monovolume-5+2pl\", \"id\": \"BEL-368\"}]",
        "stationtype": "FIXED",
        "geoposition": "{\"latitude\": 51.21390538, \"googleZoom\": 18, \"longitude\": 4.40446347}",
        "address": "{\"postalCode\": \"2000\", \"addressCountry\": \"BE\", \"streetAddress\": \"Vleminckveld\", \"addressLocation\": \"Antwerpen\"}",
        "id": "22-2001"
      },
      "record_timestamp": "2020-06-30T22:01:29.568000+00:00"
    }
```

https://data.stad.gent/explore/dataset/cambio-standplaatsen/table/

#### Example: Partago

Partago is a civil coorperation that provides electrical car sharing. Partago is active in several Flemish cities one of which is Ghent. Partago provides a publicly available endpoint with the realtime informaton about their cars. As of time of writing the endpoint contains 72 entries, which is substantially less than Cambio. Unlike Cambio, each record holds information about a single car. Location information is redundandly provided in four different ways as coordinates. While there are some common namings such as geoposition and geometry, they use the term `geosplitst` to denote the latitude which is uncommen. Also note that there is no information about the availability of the car, only location and model information. 


```JSON
    {
      "datasetid": "real-time-locaties-deelwagen-partago",
      "recordid": "d9eca77178cd71ff37b27ca6a4aaf34f94d43f6b",
      "fields": {
        "displayname": "Partago Quark",
        "vehicleinformation": "{\"transmissionType\": \"automatic\", \"brand\": \"Nissan\", \"fuelType\": \"electric\", \"model\": \"e-NV200 2018\"}",
        "longitude": "3.7153185471220285",
        "geopoints": [
          51.0542280679,
          3.71531854712
        ],
        "geosplitst": "51.05422806794596",
        "stationtype": "free floating",
        "geoposition": "{\"latitude\": 51.05422806794596, \"longitude\": 3.7153185471220285}"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [
          3.71531854712,
          51.0542280679
        ]
      },
      "record_timestamp": "2020-07-19T17:15:04.766000+00:00"
    }
```
A single record fo the Partago endpoint

https://data.stad.gent/explore/dataset/real-time-locaties-deelwagen-partago/table/


### Public parking spots

The most common way of parking is still on public parking spaces for example next to roads. These parking spaces differ from parking garages in that most of the spots are not grouped and fenced off. Due to this and the scattered nature of street side parking it makes sense to use and individual approach, where each spot is seen as its own entity. This also makes it possible to include more information about for example the parking regulations of the spot. It is possible to group adjectent spots which share characteristics. Also note that since parking spots are abundant in cities, data sets will be generally very large compared to others.

#### Example: Public parking spaces in Ghent

The city of Ghent provides an publicly available endpoint where it describes all public parking spots. At the time of writing there are around 14 000 entries, and each entry can hold multiple (adjectant) spots.  A single entry holds information about the location of the spot and some meta data about parking regulation. The endpoint does not provide information about the availability of the parking spot. This makes sense since parking is Ghent is not spot based, but zone based. Parking payment machines serve areas rather than spots, so exact parking information is not available. The location entry deserves some extra attention, since unlike previous examples there are several coordinate entries but no redundant information. One record holds information about both the zone (as a geojson polygon) and a point in the zone (as geosjon point).



```JSON
    {
      "datasetid": "straatparkeerplaatsen-gent",
      "recordid": "41dc25a257b16b2c1b3fe19f4f2f2ff5f0494989",
      "fields": {
        "straatcode": 90002164,
        "pcapcode": 13693,
        "geometry": {
          "type": "Polygon",
          "coordinates": [
            [
              [
                3.70854505673813,
                51.05517245645771
              ],
              [
                3.708566106960181,
                51.05510704557592
              ],
              [
                3.708568942043221,
                51.05509823693506
              ],
              [
                3.708587413202072,
                51.05504084577563
              ],
              [
                3.708589259240007,
                51.055035108293254
              ],
              [
                3.708609931271314,
                51.05503775540655
              ],
              [
                3.708617158217764,
                51.05503868031513
              ],
              [
                3.708611787190684,
                51.055055132165684
              ],
              [
                3.708574750549853,
                51.05517110128421
              ],
              [
                3.708573168616632,
                51.05517605557245
              ],
              [
                3.708552823572068,
                51.05517345081625
              ],
              [
                3.70854505673813,
                51.05517245645771
              ]
            ]
          ]
        },
        "datum": "2019-10-15T22:00:00Z",
        "geo_point_2d": [
          51.0551056901,
          3.70858109791
        ],
        "pregime": "2",
        "ptype": 200,
        "capaciteit": 3
      },
      "geometry": {
        "type": "Point",
        "coordinates": [
          3.70858109791,
          51.0551056901
        ]
      }
```

A record from the public parking spot endpoint of the city of Ghent

https://data.stad.gent/explore/dataset/straatparkeerplaatsen-gent
https://geojson.io/

### Smart Waste

Smart Waste

### Smart Street Light

Smart Street Light

### Smart Crossing

Smart Crossing

### Traffic Passage

Traffic Passage

### Air pollution

Air pollution

### Camera

Camera

### Step sharing

Step sharing

### Wifi

Wifi

### Required sensor fields

In order to find a suitable candidate model for these sensors, a more in dept look at the precise requirements is nececairy. Several destictions have to be made. First it has to be noted that the main goal is to model a sensor, not its measurements. Of course, a model that is able to model both sensor as measurement is prefered. However this is not straightforward for all sensors. Some, for example the smart waste sensor, is pretty straightforward: is measures the fill rate of a trashcan. There is little variation on smart waste sensor, their goals are similar. However, some more sensors such as cameras have a much wider range of uses. Also note that for example a Traffic Passage sensor is probably implemented using a camera, but with a certain goal in mind, and that Smart Crossing could be seen as Traffic Passage but only measuring pedestrians over a zebra crossing. So these classes are not mutually exclusive, but some are more specified. Secondly note that the use of the word sensor has to be taken with a grain of salt. Of course a parking garage is more that a single sensor, but can be seen as single system in terms of measurement. I have constructed the table using 3 fields: location type,observation type,possible measurement fields. Location type describes which geometrical type the sensor has. As noted before, not all sensors are stricly sensors. For example Parking garages could be described as their actual location using a polygon while others, such as wifi sensors are located at a single point. Observation type is used to categorize the geometrical shape of the observed object. For example traffic passage sensor will do an observation about a street or part of a street while the sensor itself is simply a point. On the contrairy, a sensor in a bike stall will make an observation about itself rather than something else, which is denoted by Self. In the second case an aditional geometric description of the observed property is not required, since it is the same as the sensor itself. Under possible measurement fields i described some properties such a sensor could measure. Im some cases this is rather obvious: a bike stall sensor will probably measure occupacy. But in other cases uses can vary so much no statement can be made. 

| Sensor | location type | observation type | possible measurement fields | 
| ---- | ---- | ---- | ---- |
| Bike Sharing Stations (hub) | Point | Self | total slots - bikes available - bikes rented | 
| Bike Sharing Stations (bike) | Point | Self | availability | 
| Public Bike stalls | Point or Polygon | Self | total slots - slots available | 
| Parking Garages | Point or Polygon | Self | total slots - slots available | 
| Car sharing (hub) | Point or Polygon | Self | total cars - cars available - type of cars available | 
| Car sharing (car) | Point | Self | availability - type | 
| Public parking spots | Polygon | Self | occupation - regulation | 
| Smart Waste | Point | Self | volume - fill rate | 
| Smart Street Light | Point | Self | activations per time | 
| Smart Crossing | Point or Polygon | Self | passage per time | 
| Traffic Passage | Point | Polygon and direction |  passage per type per time | 
| Air pollution | Point | Self | air quality | 
| Camera | Point | Polygon | varying | 
| Step sharing(hub) | Point | Self | total slots - availability - rented | 
| Step sharing(step) | Point | Self | availability | 
| Wifi | Point | Circle | varying | 


### Sensor mapping

| Point of interest | mapped to | 
| ---- | ---- |
| Bike hiring station | NGSI BikeHireDockingStation | 
| Public bike stall |  | 
| Parking garage | NGSI OffStreetParking | 
| Public roadside parking spot | NGSI OnStreetParking | 
| Car sharing car |  NGSI Vehicle | 
| Smart Waste |  NGSI WasteContainer | 
| Smart Street Light |   | 
| Smart Crossing |   | 
| Traffic Passage |  NGSI TrafficFlowObserved | 
| Air pollution |  NGSI AirQualityObserved | 
| Camera |  | 
| Step |  | 
| Wifi | 
 | 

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

### Bike Sharing Stations

### Public Bike stalls

### Parking Garages

### Car sharing

### Public parking spots

### Smart Waste

### Smart Street Light

### Smart Crossing

### Traffic Passage

### Air pollution

### Camera

### Step sharing

### Wifi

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
