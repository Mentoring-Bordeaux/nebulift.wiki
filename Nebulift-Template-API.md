# Nebulift Template API Documentation

This page provides details about the endpoints and data formats of the **Nebulift Template API**.

---
---

## Identity API

The Identity API retrieves the "identity" of one or multiple templates.

---

### Definition of an Identity

#### JSON Format

```json
{
  "name": "string",
  "technologies": ["string"]
}
```

#### JSON Schema

``` json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "name": {
      "type": "string"
    },
    "technologies": {
      "type": "array",
      "items": {
        "type": "string"
      }
    }
  },
  "required": ["name", "technologies"]
}
```

### Example of an identity

``` json
{
  "name": "static-hosting",
  "technologies": ["HTML", "GitHub", "Azure"]
}
```

### Endpoints

#### Retrieve all identities
``` http
GET "http://{ip_address}:{port}/api/templates"
```

#### Retrieve an identity by id
``` http
GET "http://{ip_address}:{port}/api/templates/{id}"
```
