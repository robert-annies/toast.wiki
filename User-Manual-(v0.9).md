_This manual covers Toast v0.9. For Toast v1.0 see the [current manual](https://robokopp.github.io/toast/index)._

**Table of Contents**

* [1. Introduction](#intro)
* [2. Installation](#install)
* [3. Configuration](#config)
  * [3.1 The `acts_as_resource` Definition](#acts-as-resource)
  * [3.2 Configuration Directives](#directives)
  * [3.3 Reading Attributes](#reading)
  * [3.4 Updating Attributes](#updating)
  * [3.5 Creating Records](#creating)
  * [3.6 Deleting Records](#deleting)
  * [3.7 Exposing Summary Representations in Collections](#summaries)
  * [3.8 Exposing Associations](#assocs)
  * [3.9 Virtual Attributes](#virtual)
  * [3.10 Single Finders](#singles)
  * [3.11 Collection Finders](#collections)
  * [3.12 Passing Query Parameters](#params)
  * [3.13 Namespaces](#namespaces)
  * [3.14 Defining Media Types](#media)
  * [3.15 Customizing representation with views](#views)
  * [3.16 Linking and unlinking existing resources](#linking)
  * [3.17 Pagination](#pagination)
* [4. Default JSON Schema](#schema)
* [5. Security](#security)

## <a name="intro"/> 1. Introduction

Toast is a generic Ruby on Rails controller that provides a REST
interface for ActiveRecord models. Each model class declares which of
its attributes are exposed, which are readable and/or writable using
white lists.

         Web Service Provider                    Web Service Consumer

           -----------------                      -----------------
           |ToastController|  <--HTTP/REST-->     | AJAX app,     |
           -----------------                      | mobile app,   |
           |         |     \                      | Java app, etc.|
    ----------- ----------- -----------           -----------------
    | Model A | | Model B | | Model C |
    ----------- ----------- ----------

Toast dispatches any request to the right model class by using naming
conventions. That way a model can be wrapped with a REST controller
by a simple declaration inside the model's class:

    class Coconut < ActiveRecord::Base
      acts_as_resource {
        readables :color, :weight
        collections :all
      }
    end

This wraps the model with a controller (the ToastController inside
the toast gem) which will respond to

    GET /coconuts
    --> 200 OK
    --> [{"self":"http://www.example.com/coconuts/1","color":...,"weight":...},
         {"self":"http://www.example.com/coconuts/2","color":...,"weight":...},
         {"self":"http://www.example.com/coconuts/3","color":...,"weight":...}]

given there are 3 rows in the table `coconuts`. Note that this request
translates to the ActiveRecord call `Coconut.all`, hence the exposition of the
`all` collection. Each of the URIs in the response will fetch the
respective Coconut instances:

    GET /coconut/2
    --> 200 OK
    --> {"self":   "http://www.example.com/coconuts/2",
         "color": "brown",
         "weight": 2.1}

`color` and `weight` were declared in the `readables` list. That
means these attributes are exposed via GET requests, but not
updatable by PUT requests. To allow that attributes must be
declared writable:

     class Coconut < ActiveRecord::Base
       acts_as_resource {
         readables :color
         writables :weight
       }

Of course there's also POST and DELETE, which must be allowed
explicitly, too:

    class Coconut < ActiveRecord::Base
      acts_as_resource {
        readables :color, :weight
        deletable
        postable
      }
    end

The above permits to POST a new record (== `Coconut.create(...)` and
to DELETE single instances (== `Coconnut.find(id).destroy`):

    POST /coconuts
    <-- {"color": "yellow",
         "weight": 42.0}
    --> 201 Created
    --> {"self":   "http://www.example.com/coconuts/4",
         "color": "yellow",
         "weight": 42.0}

    DELETE /coconut/3
    --> 200 OK

Nonetheless exposing associations will render your entire data
model (or parts of it) a complete web-service. Associations will be
represented as URIs via which the associated resource(s) can be fetched:

    class Coconut < ActiveRecord::Base
      belongs_to :tree
      has_many :consumers

      acts_as_resource {
        readables :color, :weight, :tree, :consumers
        deletable
        postable
      }
    end

    GET /coconut/2
    --> 200 OK
    --> {"self":       "http://www.example.com/coconuts/2",
         "tree":      "http://www.example.com/coconuts/2/tree",
         "consumers": "http://www.example.com/consumers",
         "color":     "brown",
         "weight":    2.1}


For more details see *3. Configuration* below.

## <a name="install"/> 2. Installation

  The Toast Gem is hosted on http://rubygems.org. Put the line

    gem toast

  into your Gemfile and run

    bundle install

## <a name="config"/> 3. Configuration


### <a name="acts-as-resource"/> 3.1 The `acts_as_resource` Definition

All the configuration is given inside a `acts_as_resource` block
inside a model class, which must be an *ActiveRecord* descendant.

The block can either have one argument, which will be the receiver of
the configuration statements or w/o an argument. In the latter case `self`
will be the receiver:

    acts_as_resource do |conf|
      conf.media_type = "application/vnd.xyz+json"
    end

is equivalent to

    acts_as_resource do
      media_type "application/vnd.xyz+json"
    end

Note that the latter - less verbose - definition is not working if you want to use local variables inside the block which were defined outside of it. (it's a rare case and would make the whole thing much less readable)

In general a configuration block can have following statements, which
are all optional:

    class Model < ActiveRecord::Base
      ...
      acts_as_resource do
        namespace        <NAME_SPACE>
        media_type       <MIME_TYPE>
        readables        <LIST OF ATTRIBUTE AND ASSOCIATION NAMES>
        writables        <LIST OF ATTRIBUTE AND ASSOCIATION NAMES>
        collections      <LIST OF CLASS METHODS RETURNING A COLLECTION OR A SCOPE>
        singles          <LIST OF CLASS METHODS RETURNING A SINGLE RECORD>
        pass_params_to   <LIST, A SUBSET OF collections, singles and has_many/hbtm association names>
        paginate         <PLURAL ASSOCIATION OR SCOPE NAME>, <OPTIONS>
        deletable
        postable
        in_collection do
           media_type       <MIME_TYPE>
           readables        <LIST OF ATTRIBUTE AND ASSOCIATION NAMES>
        end
      end
      ...
    end

where `LIST` is a comma separated list of symbols, everything else
are strings.

### <a name="directives"/> 3.2 Configuration Directives

* `namespace` The String argument is prepended to the route of this model. The
default is the empty String.
* `media_type` The Content-Type HTTP header is set to this value. Defaults to
"application/json".

  Toast will use the media type of the incoming request's accept header to determine which 'acts_as_resource' block is applied (there may be multiple). Secondly this media type is put into the Content-type header of responses.
* `readables` A list of symbols. Attribute and association names listed will be available for reading. The default is an empty list.
* `writables` A list of symbols. Attribute  names listed will be available for updating. Associations listed here allow POST to create associated records. The default is an empty list.
* `postable` POST requests to create new records are accepted and executed.
* `deletable` DELETE requests to remove records from the database are accepted and executed.
* `collections` The list of symbols should denote class methods of
the model that return arrays of model instances.
* `in_collection` Inside the block argument a different set of `readables` can be specified to be used when multiple model instances are submitted as arrays. If omitted the main contexts definition is applied.
* `pass_params_to` URI parameters are passed on to collection or association methods in order to customize a query based on parameters, See also [3.12 Passing Query Parameters](#params)
* `paginate` enables pagination on any exposed collection. See also [3.17 Pagination](#pagination)

### <a name="reading"/> 3.3 Reading Attributes

All attributes that are exposed with the `readables` or `writables` directives are included in the standard JSON response. This representation also contains always the `self` attribute, which links to the resource of this representation.

The attribute names in the representation are equal to the attribute names of the model, the same is true for associations. An attribute named `self` is not allowed for exposed models.

### <a name="updating"/> 3.4 Updating Attributes

Attributes in the `writables` list can be updated via PUT requests to the models URI. The request must contain a JSON representation (enclosed entity), which must follow toast's JSON default representation scheme.

Partial updates are accepted. There is no need to include all the attributes in the enclosed entity.

All associations and the `self` property and all undeclared properties found inside the enclosed entity are ignored, but accepted.

Toast uses the `attr_accessible` feature of ActiveModel to restrict mass-updates only to the attributes declared in `writables`.

### <a name="creating"/> 3.5 Creating Records

POST requests can be issued on the base URI of a model, if the `postable` directive is set.

POST requests can also be issued on collection associations (`has_many`/`has_and_belongs_to_many`) if the association is listed in the `writables` directive. In this case the the new record is automatically associated with the association owner.

Note, that if you set conditions in associations using the hash-variant (`:conditions => {ATTR => VALUE, ...}`), the value(s) are used for creating the record. This makes GET and POST on conditioned associations symmetric.

The rules for the enclosed entity described in [3.4 Updating Attributes](#updating) are also valid for creating new records.

### <a name="deleting"/> 3.6 Deleting Records

Records are removed from the database with `destroy` on DELETE requests if the `deletable` directive is given.

### <a name="summaries"/> 3.7 Exposing Summary Representations in Collections

It is often desirable for models with a big number of attributes -- or heavy attributes, like texts -- to have a leaner separate representation when delivering them as lists. Toast can define 2 representations in one `acts_as_resource` block: One for representing single records and optionally one for use within collections.

The `in_collection` directive opens another block, which is similar to the enclosing `acts_as_record` configuration. However, collections cannot be altered directly and have read-only character and inherit the main configuration. Supported directives in `in_collection` are: `readables` and `media_type`.

The purpose is to make the `readables` list only a subset of the main one and/or expose aggregated information, counters, teasers and such.

The collection representation appears in all collections made out of this model.

*Example:*

    class Article < ActiverRecord::Base
      acts_as_resource do

        readables :author, :year, :full_text, :references

        in_collection do
          readables :author, :year, :abstract, :references_count
        end
      end

      has_many :references

      def references_count
        references.count
      end
    end

### <a name="assocs"/> 3.8 Exposing Associations

Associations are exposed like attributes by including them in the `readables` or `writables` list. The meaning of reading an association is that a URI is provided under the association name, via which the associated record(s) can be requested with GET. To be `writable` means for associations that POST requests can be issued on the URI to created associated records (see also [3.5 Creating Records](#creating)).

### <a name="virtual"/> 3.9 Virtual Attributes

Attributes defined as instance methods can be exposed as normal data base attributes via `readables` and `writables` directives.

For a writable virtual attribute both a getter and a setter must be present in the model class.

### <a name="singles"/> 3.10 Single Finders

Single finders (similar to ActiveRecord's `#first` or `#find_by...`) can be defined as class methods or as scopes. The have to return an instance of the model or a ActiveRecord::Relation selecting one record.

Single finders must be exposed by the `singles` directive.

### <a name="collections"/> 3.11 Collection Finders

Collection finders can be defined as class methods or as scopes. The have to return an Array of instances of the model or a ActiveRecord::Relation selecting a set of record.

Collection finders must be exposed by the `collections` directive.

Note that the base URI of a model (e.g. `/users` for model User) invokes the `#all` finder, which must be exposed by `collections :all` explicitly (i.e. `/users` is equivalent to `/users/all`).

### <a name="params"/> 3.12 Passing Query Parameters

Not having control over the controller is a problem when you need to customize queries based on parameters in the URI. A common use of query parameters are filters.

The directive `pass_params_to` gives some control back to the programmer by passing on the `params`-hash to a model. There 2 different cases:

1. Passing parameters to customized collection or single finders

   The `collections` or `singles` directives expose class methods that return collections or      single records. Such finder methods can be listed in the `pass_params_to` directive. They need to accept one argument, which contains the `params`-hash.

2. Passing parameters to customized association finders

   Plural associations (`has_many`/`has_and_belongs_to_many`) can also receive parameters from the request URI. Here the 'Association Extension' feature of ActiveRecord is utilized. An association can be extended by passing a block or a module to the `has_many/hbtm` definition, which must define a method named `find_by_params` accepting one argument, which will contain the `params`-hash.

Push (`<<`) and `create!` on associations can also receive URI parameters. They need to be overwritten with `def <<(record, params)` or `def create!(attributes, params)` respectively. The `<<` method is called when a POST-Link request is issued with URI parameters (see  [3.16 Linking and unlinking existing resources](#linking) ). The `create!` method is called when a regular POST is issued on the association to create and link a new resource.

*Example:*

    class Coconut < ActiveRecord::Base

      acts_as_resource {
        readables :color, :weight, :cosumers
        collections :select_by_weight
      }

      has_many :consumers do
        def find_by_params params
          where(["'name' = ?", params[:name]])
        end
        def <<(consumer, params)
          …
        end
        def create!(attributes, params)
          …
        end
      end

      def self.select_by_weight params
        where('weight > ?', params[:weight].to_f)
      end
    end

Note: In order to keep the example focused the above code does not analyze the values in the parameters hash, which makes it vulnerable for injection attacks.

### <a name="namespaces"/> 3.13 Using Namespaces

Namespaces are prefixes in the path portions of the model URIs. A namespace can be defined per model and affects only the routing of URIs. A namespace may contain slashes to make sub-namespaces.

The purpose of namespaces is to prevent name clashes in the routes when you have (and want to keep) controllers by the name rails naming convention. This may happen if you are using toast to extend an existing rails application with a web service or you want to build a hybrid app.

### <a name="media"/> 3.14 Defining Media Types

The purpose of the `media_type` directive is to convey semantic information about the data sent and to enable content negotiation.

The default type is `application/json`. So one is not required to use media types at all and go with the generic approach.

However, using media types has two aspects a web service can benefit from:

1. Content negotiation and API versioning

   It is possible to define multiple `acts_as_resource` blocks for one model, when they define  different media types. Toast will pick the first one that fits the *Accept* header of the request. API versioning is possible using a version identifier in the media type. A client can request a specific version it understands, so that service upgrades don't break older clients.

2. Semantics

   The media type is returned with each representation with the *Content-type* header. Using different types for different representations convey the semantics of the data better to the client than just a `application/json`. A client could reject any representation that has an unknown media type an does not end up in unpredictable behavior when the representation changed the server sends. Or, a client can switch to legacy functions for an older API.

### <a name="views"/> 3.15 Customizing representation with views

GET request URIs can be suffixed with one of the format specifier `.xml` or `.html`. In that case a view is expected to be present in `app/views/resources` that has the appropriate format suffix like `.html.erb`, `.html.haml` or `.xml.builder` to be processed by a renderer you may have installed.

The view for single resource requests has access to the variable `@resource` which is the requested model instance. For collection resources a variable named as the plural of the model name (`balloons` for model `Balloon`) is available and contains an Array of model instances

(Note, that the variable naming is subject to change due to it's inconsistency. Also the usage of format suffixes instead of media types is not in line with other toast features yet. Planned is to support custom JSON representations, too)

### <a name="linking"/> 3.16 Linking and unlinking existing resources

POST, PUT and DELETE on associations have a second *overloaded* variant. These requests can be issued without a payload and carry instead the HTTP Link header with a URI of an existing resource as its value. This resource is then linked to the association. A POST-Link request is used to add a resource to a collection, a PUT-Link to update a single association and DELETE-Link is used to unlink a resource from a collection or single association.

### <a name="pagination"/> 3.17 Pagination

(>= 0.8.14)

Collections (plural associations and scopes)  can be configured for pagination using the `paginate` directive. Such collections will be served page-wise if the query parameter `page=N` is part of the request URL, where N is the page number.

*Example:*

    class Coconut < ActiveRecord::Base

      acts_as_resource {
        readables :color, :weight, :cosumers
        collections :select_by_weight

        paginate :consumers,        :page_size => 12
        paginate :select_by_weight  # page size defaults to 30
      }

      has_many :consumers
    end

The responses of `https://www.example.com/coconuts/76/consumers?page=3` and `https://www.example.com/coconuts/123/select_by_weight?page=3&weight=4` will contain max 12 or 30 items, respectively.

The page counting starts with 1.

In order to pass paging meta data back to the client the `Link` header of the response contains up to 4 links to the first, last, next and previous page:

    Link: <https://www.example.com/coconuts/76/consumers?page=4>; rel="next",
          <https://www.example.com/coconuts/76/consumers?page=22>; rel="last",
          <https://www.example.com/coconuts/76/consumers?page=1>; rel="first",
          <https://www.example.com/coconuts/76/consumers?page=2>; rel="prev"

#### Edge Cases

In some cases not all of above links are available:

* `rel="prev"` is omitted on the first page or if the result set is empty. The link points to the last page if the requested page number is larger than the total.
* `rel="next"` is omitted on page numbers equal or greater than the last page's number, or if the result set is empty.
* `rel="first"` is always `?page=1`
* `rel="last"` is `?page=1` if the result set is empty

The paging links may become out-dated on volatile data. The client can recognise special situations by analysing the Link headers and should issue another request based on more recent data.

## <a name="schema"/> 4. Default JSON schema

Toast response with and processes payloads encoded as JSON strings. The scheme is as follows:

    {
        "self":                <URI OF THIS RESOURCE>,
        "<ATTRIBUTE NAME>":    <ATTRIBUTE VALUE>, ...
        "<ASSOCIATION NAME>":  <ASSOCIATION URI>, ...
    }

Valid attribute and association names are those declared as `readables` or `writables`. Undeclared fields in incoming payloads are ignored.


## <a name="security"/> 5. Security

  Toast uses white-lists when exposing models through it's
  controller. Everything to be read, updated, deleted or created
  must be declared to prevent to open a model to the internet by
  mistake.

  This approach secures the application, however it is unspecific and
  not suitable to implement any access policy on the models (like user
  or role based authorization). Deliberately exposed elements are
  allowed to be read or updated by any user of the system if no other
  measures are taken.

  To implement authorization that is based on other data of the system,
  like user or role models, access policy configurations, session data
  etc. the application owner should implement it outside the scope of
  Toast, for instance through a "before-filter" in the
  ApplicationController and/or by model validations. How to do that
  strongly depends on the design of the authentication/authorization
  strategy and business logic constraints.

  If you want to do clean REST, you should refrain from using server
  sessions, but authenticate each request. However that doesn't matter
  to Toast. It may even not be feasible when extending an existing
  Rails application with a Toast web service, that relies on sessions.
