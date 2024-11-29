This page details the endpoints and formats of Nebulift Template API.

# Idendity API

Retrieves the "identity" of one/multiple template(s).

## Definition of an identity

`JSON Format
{
"name" : string
"technologies" : [string]
}
`
`JSON Schema
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "name": {
      "type": "string"
    },
    "technologies": {
      "type": "array",
      "items": [
        {
          "type": "string"
        },
        {
          "type": "string"
        },
        {
          "type": "string"
        }
      ]
    }
  },
  "required": [
    "name",
    "technologies"
  ]
}
`
## Example of an identity

`
{
"name": "static-hosting",
"technologies": ["HTML","GitHub","Azure"]
}
`

## Endpoints

To get all identities : 
`http://{ip_address}:{port}/api/templates`

To get an identity by id : 
`http://{ip_address}:{port}/api/templates/{id}`