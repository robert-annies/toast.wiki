_This manual is valid for toast-v1.0.0.beta (manual in development)_

**Table of Contents**

* [1. Introduction](#intro)


## <a name="intro"/> 1. Introduction

Toast is a generic Ruby on Rails controller that provides a REST
interface for ActiveRecord models. For each model a HTTP interface can
be configured. The configuration declares which of its attributes are
exposed, which are readable and/or writable using white lists.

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
by a simple configuration file under `config/toast-api/coconut.rb`:

    expose(Coconut) {
      readables   :color, :weight
      collections :all
    }

This wraps the model Coconut with a controller (the ToastController inside
the toast gem) which will respond to

    GET /coconuts
    --> 200 OK
    --> [{"self":"https://www.example.com/coconuts/1","color":...,"weight":...},
         {"self":"https://www.example.com/coconuts/2","color":...,"weight":...},
         {"self":"https://www.example.com/coconuts/3","color":...,"weight":...}]

given there are 3 rows in the table `coconuts`. Note that this request
translates to the ActiveRecord call `Coconut.all`, hence the exposition of the
`all` collection. Each of the URIs in the response will fetch the
respective Coconut instances:

    GET /coconut/2
    --> 200 OK
    --> {"self":   "https://www.example.com/coconuts/2",
         "color": "brown",
         "weight": 2.1}

`color` and `weight` were declared in the `readables` list. That
means these attributes are exposed via GET requests, but not
updatable by PUT requests. To allow that attributes must be
declared writable:

     expose(Coconut) {
       readables :color
       writables :weight
     }

POST and DELETE operations must be allowed explicitly:

    expose(Coconut) {
      readables :color, :weight
      deletable
      postable
    }

The above permits to POST a new record (== `Coconut.create(...)` and
to DELETE single instances (== `Coconnut.find(id).destroy`):

    POST /coconuts
    <-- {"color": "yellow",
         "weight": 42.0}
    --> 201 Created
    --> {"self":   "https://www.example.com/coconuts/4",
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
    end

together with `config/toast-api/coconut.rb`:

expose Coconut's association :tree via get. Allow do...end, Intercept do...end

    expose(Coconut) {
      readables :color, :weight
      deletable
      postable

      association(:tree) {
        via_get {
          allow do |user, options|
            true
          end
        }
      }

      association(:consumers) {
        via_get {
          allow do |user, options|
            user.role == 'chief'
          end
        }

        via_post {
          allow do |user, options|
            user.role == 'chief'
          end
          intercept do |coconut, new_consumer, relation, options|
             ...
          end
        }
      }
    }


    GET /coconut/2
    --> 200 OK
    --> {"self":       "https://www.example.com/coconuts/2",
         "tree":      "https://www.example.com/coconuts/2/tree",
         "consumers": "https://www.example.com/consumers",
         "color":     "brown",
         "weight":    2.1}


## <a name="install"/> 2. Installation

  The Toast Gem is hosted on https://rubygems.org. Put the line

    gem toast

  into your Gemfile and run

    bundle install
