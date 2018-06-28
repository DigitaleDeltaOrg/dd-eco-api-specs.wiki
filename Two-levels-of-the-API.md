The API is split into two levels:

## Measurements Level
<a name="Measurements"></a>
The [Measurements level](Measurements-level) contains one end-point: Measurements.
This end-point is used to retrieve measurements.
No discovery end-points exist in this level: it is assumed that all knowledge concerning query parameters is known by the requester.
This level is required. 

## Discovery Level
<a name="Discovery"></a>
The [Discovery level](Discovery-level) is build on top of the Measurements level. Its purpose is to allow discovery of query parameters.
All end-points are optional, except for the Endpoints end-point, as is the whole level.


