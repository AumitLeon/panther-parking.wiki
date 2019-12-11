# Filter API Endpoint
### Overview
The filtering endpoint returns two lists of parking lots that represent "parkable" and "nonparkable" lots based on the provided arguments as governed by College parking restrictions.

### Arguments
The structure of a call to the filter endpoint is this: `/api/map/filter/:userType/:timeIn/:timeOut`. Accessible via GET request, it takes three parameters: `userType`, `timeIn`, and `timeOut`.

**userType**

The `userType` parameter represents the type of permit/permissions that a user has with regards to parking at Middlebury College. Acceptable values include `Student-sPass`,`Student-ePass`,`Student-pPass`,`Student-tPass`,`Student-uPass`,`Visitor`,`Faculty`,`default`, with `default` causing `userType` to be excluded from the filtering.

**timeIn**

The `timeIn` parameter is a stringified, hyphen-delimited JavaScript date object. It represents the time that the user wishes to begin their stay and must be a valid date.

**timeOut**

The `timeOut` parameter is a stringified, hyphen-delimited JavaScript date object. It represents the time that the user wishes to end their stay and must be a valid date that is later or at the same time as `timeIn`.

### Return Value
This endpoint returns a Javascript Object with two fields, `parkable` and `nonparkable`. Each contains a list of GeoJSON objects that represent the lots in which the user can park and not park respectively. Sample output is below:
```
{
  parkable: {
    type: "FeatureCollection",
    features: [
      --LIST OF PARKABLE LOTS AS GEOJSON OBJECTS--
    ]
  },
  nonparkable: {
    type: "FeatureCollection",
    features: [
      ----LIST OF NONPARKABLE LOTS AS GEOJSON OBJECTS--
    ]
  }
}
```

# Sidebar API Endpoint
### Overview
The sidebar endpoint returns a list of information (`name` and `description` about parking lots based the arguments provided by the API call. These lots are all considered "parkable" for the user based on the criteria specified in the arguments, and may be narrowed down to 1 lot if the `lotSelected` argument is not `'false'`.

### Arguments
The structure of a call to the filter endpoint is this: `/api/sidebar/:userType/:timeIn/:timeOut/:lotSelected`. Accessible via GET request, it takes three parameters: `userType`, `timeIn`, and `timeOut`.

**userType**

The `userType` parameter represents the type of permit/permissions that a user has with regards to parking at Middlebury College. Acceptable values include `Student-sPass`,`Student-ePass`,`Student-pPass`,`Student-tPass`,`Student-uPass`,`Visitor`,`Faculty`,`default`, with `default` causing `userType` to be excluded from the filtering.

**timeIn**

The `timeIn` parameter is a stringified, hyphen-delimited JavaScript date object. It represents the time that the user wishes to begin their stay and must be a valid date.

**timeOut**

The `timeOut` parameter is a stringified, hyphen-delimited JavaScript date object. It represents the time that the user wishes to end their stay and must be a valid date that is later or at the same time as `timeIn`.

**lotSelected**

The `lotSelected` parameter is a hyphen-delimited String that holds either the name of a parking lot or `'false'` depending on if the user has selected a singular lot.

### Return Value
This endpoint returns a list of JavaScript objects with information on individual lots, each with a `name` and `description` field. Sample output is below:
```
[
  {
    name: 'LOT NAME HERE'
    description: 'LOT DESCRIPTION HERE'
  },
  ...more lot objects here if applicable
]
```