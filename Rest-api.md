## Resource identifiers 

All models that are declared as resource will be available under specific URIs. The URI scheme contains following placeholders:

* {resource_name}: The name of the model class in lower case and plural
* {id}: A positive integer
* {subresource_name}: The name of a ActiveRecord attribute or association

There are 4 forms:

1. `{resource_name}`: 
    
    The collection of all records, if the collection named **all** is exposed. (`collections :all,...`), otherwise "404 not found" is the response. 
1. `{resource_name}/{id}`

    A single record with the identifier {id}.  
1. `{resource_name}/{id}/{subresource_name}`

    If _{subresource_name}_ is an attribute name this URI addresses the attribute value of the attribute _{subresource_name}_ of record _{resource_name}/{id}_. 

    If _{subresource_name}_ is an association name of this record, the URI is the address of the collection of records associated with _{resource_name}/{id}_ by this association
1.  `{resource_name}/{collection}`

    A collection of records that was declared with **collections**. 

## The HTTP Verbs 

GET, PUT, POST and DELETE can be applied to the above resource identifiers, with following restrictions: 

* POST is only available for collection URI's, where it creates a new record. 
* PUT and DELETE are only available for single records/resources (for updates and deletions)
* The payload of single attribute URI is the value encoded as String (at the moment the content type must be "application/json" though)


## Default JSON format

Toast processes payloads encoded as JSON strings. The scheme is as follows

    {
        "uri":                <URI OF THIS RESOURCE>,
        "<ATTRIBUTE NAME>":   <ATTRIBUTE VALUE>, ...
        "<ASSOCIATION NAME>": <ASSOCIATION URI>, ...
    }

The *uri* field is optional for incoming payloads (POST/PUT), but will always be included in outgoing payloads (POST/PUT/GET). 

The attributes must be the same set that was declared as **fields** in the `resourcful_model` configuration. Not more, not less. If a field is missing or not declared the incoming payload is rejected with "422 unprocessable entity". 

Associations appear in outgoing payloads only. The values are the subresource URIs under which they can be read and manipulated. Only those that have been declared with **collections** are included. 

