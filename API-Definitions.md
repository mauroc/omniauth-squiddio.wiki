
## Unique identifiers

When requesting a sQuiddio object, the following id constructs are available:


### Vessel object 
Either of the following:

`squiddio:vesselId:[squiddio vessel id]`

`imo:mmsi:[mmsi]`
 
Special values:
 
`SELF`: the sQuidd.io vessel associated with the request's access_tok1en. 

Examples:

Request Vessel profile for S/V Bella Vita:

`https://squidd.io/apps/v1/api/vessels/squiddio:vesselId:1`

or

`https://squidd.io/apps/v1/api/vessels/imo:mmsi:338197303`

### Point of Interest (POI)

squiddio:poiID:[squiddio place id]

Note: you can find the squiddio place ID in the squiddio URL of the place, e.g. https://squidd.io/places/1492
### User
squiddio:userId:1

Special Values:

`ME`: the sQuidd.io user who owns the SELF vessel 






