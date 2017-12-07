# Message Structure

## Get Message
* Input parameter: id:String
* Output parameter: Message Object

## Get Segment
* Input parameter: id:String
* Output parameter: Segment Object

## Get Datatype
* Input parameter: id:String
* Output parameter: Datatype Object

## Get ValueSet
* Input parameter: id:String
* Output parameter: ValueSet Object

## Save Message
* Input parameter: Message Object
* Output Parameter: boolean

## Get SegmentLib Map
* Input parameter: NA
* Output parameter: SegmentLib Map

`
     

     {

    "588f2d3e84ae56b0b8a3f540" : {
        "id": "588f2d3e84ae56b0b8a3f540",
        "name": "MSH",
        "label": "MSH",
        "scope" : "HL7STANDARD",
        "hl7Version" : "2.6"
    },

    "588f2d3e84ae56b0b8a3f52a" : {
        "id": "588f2d3e84ae56b0b8a3f52a",
        "name": "MSH",
        "ext": "01",
        "label": "MSH_01",
        "scope" : "USER",
        "hl7Version" : "2.6"
    }}


`
## Get ValueSetLib Map
* Input parameter: NA
* Output parameter: ValueSetLib Map

`
     

     {

    "588f2d3f84ae56b0b8a40907" : {
        "id": "588f2d3f84ae56b0b8a40907",
        "bindingIdentifier": "0125_01",
        "name" : "Value Type",
        "scope" : "USER",
        "hl7Version" : "2.6",
        "numberOfCodes" : 10
    }}


`

# Segment Structure

## Get Segment
* Input parameter: id:String
* Output parameter: Segment Object

## Get Datatype
* Input parameter: id:String
* Output parameter: Datatype Object

## Get ValueSet
* Input parameter: id:String
* Output parameter: ValueSet Object

## Save Segment
* Input parameter: Segment Object
* Output Parameter: boolean

## Get DatatypeLib Map
* Input parameter: NA
* Output parameter: DatatypeLib Map

`
     

     {

    "588f2d3e84ae56b0b8a3f540" : {
        "id": "588f2d3e84ae56b0b8a3f540",
        "name": "ID",
        "label": "ID",
        "scope" : "HL7STANDARD",
        "hl7Version" : "2.6",
        "numberOfComponents" : 0
    },

    "588f2d3e84ae56b0b8a3f52a" : {
        "id": "588f2d3e84ae56b0b8a3f52a",
        "name": "CWE",
        "ext": "01",
        "label": "CWE_01",
        "scope" : "USER",
        "hl7Version" : "2.6",
        "numberOfComponents" : 9
    }}


`
## Get ValueSetLib Map
* Input parameter: NA
* Output parameter: ValueSetLib Map

`
     

     {

    "588f2d3f84ae56b0b8a40907" : {
        "id": "588f2d3f84ae56b0b8a40907",
        "bindingIdentifier": "0125_01",
        "name" : "Value Type",
        "scope" : "USER",
        "hl7Version" : "2.6",
        "numberOfCodes" : 10
    }}


`

# Datatype Structure

## Get Datatype
* Input parameter: id:String
* Output parameter: Datatype Object

## Get ValueSet
* Input parameter: id:String
* Output parameter: ValueSet Object

## Save Datatype
* Input parameter: Datatype Object
* Output Parameter: boolean

## Get ValueSetLib Map
* Input parameter: NA
* Output parameter: ValueSetLib Map

`
     

     {

    "588f2d3f84ae56b0b8a40907" : {
        "id": "588f2d3f84ae56b0b8a40907",
        "bindingIdentifier": "0125_01",
        "name" : "Value Type",
        "scope" : "USER",
        "hl7Version" : "2.6",
        "numberOfCodes" : 10
    }}


`

# Profile File Component
# Section
# TOC Tree
# Composite Profiles