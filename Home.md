## Thesis goals
* Extend the apiapi framework to facilitate simple addition of external sensors.
* Set up an IoT sensor map which combines multiple open data endpoints
* Add my own sensor the sensor map
* Write recommendation about which specification to use for publication of iot-sensor data.

### Extend the apiapi framework to facilitate simple addition of external sensors.

To achieve this goal two different steps have to be taken:
  * Alter the back end to facilitate these external addition requests

    I will implement an API endpoint that will accept formatted post requests with information about the sensor to add. This endpoint will be open to the public so will have to be secure.

  * Create a front end interface where the user can register the sensor

    I will create/adapt a front end interface where the user is able to map their sensor and data output to the required format for addition in the API collection.


### Set up an IoT sensor map which combines multiple open data endpoints

I will set up a server which hosts and apiapi and IoT map sensor. I will use this server to combine different available open API's into one endpoint. Users will be able to add their own sensors due to the above mentioned functionality.

### Add my own sensor the sensor map

### Write recommendation about which specification to use for publication of iot-sensor data.

I will make an overview and evaluation of the different standards/specifications that exist for representing sensor data. I will implement this specification in the hosted server as mentioned above.


