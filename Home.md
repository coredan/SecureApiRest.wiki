#How to use this API
There are three resources to consume in this simple API:

1. [host]/_**ApiRest/countries**_

   `ApiRest/countries` _(will return the entire country list)

2. [host]/_**ApiRest/countries/{page}[&size=s]**_

    You can get a paginated list of countries and specify the size of the page (the number of results which will be returned in each call). For example:

    `ApiRest/countries/1`

    `ApiRest/countries/1&size=20`_(the size attribute is optional)_

3. [host]/_**ApiRest/country/{id}**_

    Returns a unique country as result. The country will be selected based on the provided ID (must exist). For example:

    `ApiRest/country/1` _(returns the country whose id is 1)_
