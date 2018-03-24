JSON - JavaScript Object Notation
represents data as nested "lists" and "dictionaries"

### SOA (Service Oriented Architecture)
* Most non-trivial web applications use services
* They use services from other applications
  * Credit card charge
  * Hotel Reservation systems
* Services publish the "rules" applications must follow to make use of the service (API)
* Application Program Interfaces (API), which are ways to use web protocols to access data on systems, using well-defined and structured approaches. 

You apply a service layer to the applications you wish to connect up, data is offered up in a common format for reuse elsewhere. The SOA works with existing software systems and does not require you to remove the monolithic application. Replacement applications reuse the links already made and can plug into the service layer without affecting other users of the data.
New applications can be added to grow overall system architectures in the same way. The **data in each application** is offered up as a service which any other application can consume.
When the service-oriented approach is evolved into a system-wide architecture, it allows **connections and service sharing opportunities between organizations nationally and globally.**

#### APIs
* [GeoJSON API](https://github.com/PragathiNS/online-courses/blob/master/Python/geojson_api.py)
* [Twitter API]

#### API Security and Rate Limiting
* OAuth authentication
* The compute resources to run these APIs are not "free"
* The data provided by these APIs is usually valuable
* The data providers might limit the number of requests per day, demand an API "key", or even charge for usage