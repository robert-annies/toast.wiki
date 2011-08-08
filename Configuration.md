The configuration of models to be exposed as resources is done in the model class inside the block argument of the `resourceful_model` declaration: 

    class Tomato < ActiveRecord::Base
      ...
      resourceful_model do 
        namespace        <NAME_SPACE>
        media_type       <MIME_TYPE>
        fields           <LIST OF ATTRIBUTE AND ASSOCIATION NAMES>
        auto_fields      <LIST OF ATTRIBUTE NAMES>
        collections      <LIST OF CLASS METHOD NAMES>
        disallow_methods <LIST IF HTTP VERBS> 
  
        in_collection do
          fields      <LIST OF ATTRIBUTE AND ASSOCIATION NAMES>
          collections <LIST OF CLASS METHOD NAMES>
        end
      end
      ...
    end

Available configuration options:

* **namespace**: The String argument is prepended to the route of this model. The default is the empty String. 

* **media_type**: The Content-Type HTTP header is set to this value. Defaults to "application/json".

* **fields**: A list of symbols. Attribute and association names listed will be available for reading and writing. The default is an empty list.

* **auto_fields**: A list of symbols, a subset of **fields**. Server auto generated attributes are listed here. They are allowed, but not required to be included in POST or PUT payloads sent to the service. They will always be included in responses.

* **collections**: The list of symbols should denote class methods of the model that return arrays of model instances. 

* **in_collection**: Inside the block argument a different set of **fields** and **collections** can be specified to be used when multiple model instances are submitted as arrays. If omitted the main contexts definition is applied. 

* **disallow_methods**: To disable one or more of the 4 methods `:get`, `:post`, `:put` or `:delete` on this resource.

 