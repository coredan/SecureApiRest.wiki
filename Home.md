#Prerequisites

This is a Maven Project created with [Spring Initializr](https://start.spring.io/) tool. Then it was converted to Eclipse project using the Eclipse Maven Import in order to convert this project in a valid Eclipse project.

1. Maven
2. JDK 1.7 or higher
2. Spring Framework 3
3. Spring Tool Suit (recommended)

#How to use this API
##GET METHOD:
There are three resources to consume in this simple API:

1. [host]/_**api/v1/countries**_

   `api/v1/countries` _(will return the country list page 0)

2. [host]/_**ApiRest/countries/{page}[&size=s]**_

    You can get a paginated list of countries and specify the size of the page (the number of results which will be returned in each call). For example:

    `api/v1/countries/1`

    `api/v1/countries/1&size=20`_(the size attribute is optional)_

3. [host]/_**api/v1/country/{id}**_

    Returns a unique country as result. The country will be selected based on the provided ID (must exist). For example:

    `ApiRest/country/1` _(returns the country whose id is 1)_

##POST METHOD: