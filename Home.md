#Prerequisites

This is a Maven Project created with [Spring Initializr](https://start.spring.io/) tool. Then it was converted to Eclipse project using the Eclipse Maven Import in order to convert this project in a valid Eclipse project.

1. Maven
2. JDK 1.7 or higher
2. Spring Framework 3
3. Install (move) the SQLite database to a specific location with read and write permissions. This location must be defined in the project application.properties. By default: "C:/api/apidb.sqlite3".

:arrow_forward: **You can download the current SQLite Db from [here](https://drive.google.com/file/d/0B8YizmSgDWrhbWpUX3ZyWXNScTQ/view?usp=sharing)**

#How to use this API
##GET METHOD:
The HTTP GET method returns a paged list of countries or a single one (depending on how it's called). None of the GET request requires authentication.

:one: **GET:_**[host]/api/v1/country**_

Gives the first page of the countries list (first 20 results). Same that `/api/v1/country?page=0`

:o2: **api/v1/country** __(returns the country list, page 0)_
    
Example of valid request headers:

    GET /api/v1/country HTTP/1.1
    HOST: localhost:8080
    content-type: application/json 

:two: **GET:**[host]/_**api/v1/country?page={N}**_

    You can get a paginated list of countries and specify the page number with the **"page"** parameter.

For example:

:o2: **api/v1/country?page=1** (returns the page 1 with its 20 results)`

Example of valid request headers:

    GET /api/v1/country?page=1 HTTP/1.1
    HOST: localhost:8080
    content-type: application/json
 
:three: **GET:**[host]/_**api/v1/country/{id}**_

    Returns a unique country as result. The country will be selected based on the provided ID (must exist). For example:

:o2: **ApiRest/country/1** _(returns the country whose id is 1)_

Example of valid request headers:

    GET /api/v1/country/1 HTTP/1.1
    HOST: localhost:8080
    content-type: application/json

##POST METHOD:
The POST method Indicates that we want to insert a new record (new Country in the countries list). **Needs Basic Athentication**.

:one: **POST:**[host]/_**api/v1/country**_

:triangular_flag_on_post: **Requires header params:**

* BasicAuthentication (username/password).
* Country Object (jSON)

Example of valid request headers:

    POST /api/v1/country HTTP/1.1
    HOST: localhost:8080
    content-type: application/json
    authorization: Basic YWRtaW46MDg5MWRh
    content-length: 48
    {	
        "name":"Eritrea", 
        "abbr":"ER"
    }

##PUT METHOD:
The PUT method Indicates that we want to **update** a new record with another one. **Needs Basic Athentication**

:one: **PUT:**[host]/_**api/v1/country/{id}**_

:triangular_flag_on_post: **Requires header params:**

* BasicAuthentication (username/password).
* Country Object (jSON)

Example of valid request headers:

    PUT /api/v1/country/200 HTTP/1.1
    HOST: localhost:8080
    content-type: application/json
    authorization: Basic YWRtaW46MDg5MWRh
    content-length: 51
    {	
        "name":"Spain", 
        "abbr":"ES"
    }

##DELETE METHOD:
The DELETE HTTP method this method is called when we want to remove a country from the list.

:one: **DELETE:**[host]/_**api/v1/country/{id}**_

Example of valid request headers:

    DELETE /api/v1/country/199 HTTP/1.1
    HOST: localhost:8080
    content-type: application/json
    authorization: Basic YWRtaW46MDg5MWRh
    content-length: 51 
    {	
        "name":"NuevoPais22", 
        "abbr":"NP2"
    }

##Country Object - jSON representation:

The Country object is very simple POJO with 3 properties: and **id (auto-generated)**, a country name and a country abbreviation (country code). In jSON representation, it looks like:

    {"name":"Spain", "abbr":"ES"}

_In the above example we have the jSON structure of the Spain Country object._

##Basic Authentication

The POST and PUT HTTP methods require an authorization param with a Basic Authentication value. This value can be easily obtained encoding (base64) our credentials in _username:password_ format.

#Advanced Rest Client

I usually use the ARC to test my services. ARC is a powerful highly configurable tool for Rest services testing. And it's free.

Features:
- Integrated with Google Drive
- Requests made on sockets which gives you more control over HTTP headers
- Convenient HTTP headers and payload editor
- WebSockets!
- help with filling HTTP headers (hint + code completion)
- add headers list as raw data or via form
- construct POST or PUT body via raw input, form or send file(s) with request
- set custom form encoding
- remember latest request (save current form state and restore on load)
- save (Ctrl+S) and open (Ctrl+O) saved request forms
- history of requests
- data import/export

To use it you must install [this extension](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo) for Google Chrome.

