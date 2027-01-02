# What is REST
Representational State Transfer
REST is an Arhitectural style for designing networked APIs organized around resources

- Resource: is a conceptual entity (report)
- Endpoint: is a address and operation through which a client interacts with the resource

REST-oriented
GET /api/reports
POST /api/reports
DELETE /api/reports/123

# Six architectural constrains of REST
1. client-server architecture
2. Statelessness
3. Cacheability
4. Layered system
5. Code on demand
6. Uniform interface

# client-server architecture
This constrain ensure proper separation of constrains
The client manages UI concerns vs The server manages data storage concerns

# Statelessness
No client context or information (state) can be stored on the server between requests

# Cacheability
All REST responses must be clearly marked as cacheable or not cacheable

# Layered system
The client can not know, and should not care, whether it is connected directly to the server or to an intermediary like a CDN or mirror

# Uniform interface
## Resource identification in request
URI requests must specify what resource it is looking for and what format the response should use

## Resource manipulation through representations
Once a client has a representation of a resource, it can delete or modify the resource
client with the permissions can delete resources form the database

## Self-descriptive messages


## Hypermedia as the engine of application state
return represnetation should contain its own use 

# RESTful API
send a request throught HTTP to a REST service that meets the six architectural constrains, the service is RESTful API

 

