# Concepts
Backend services: is a software component that exposes capabilities to other software components through a define interface

Example: 
- React frontend: Displays information and sends requests
- ASP.NET core service: receives requests and executes backend logic
- PostgreSQL: Persists information
- MCP server: exposes tools and other capabilities through MPC
- External API: receives information form our service

# Client server architecture

- Client - React/Browser
- HTTP request/response
- Backend - ASP.NET Core - routing, validation, business logic
- Database - stores information , External systems: MCP/APIs

# Separation of concerns
- Backend does not need to know how the client renders its interface
- Frontend does not need to know how the backedn implements the business logic

# Backend lifecycle
- Aplication sends:
    - GET /api/reports/123 HTTP/1.1
    - Host: localhost: 5000
    - Accept: application/json
- HTTP request lifecycle
    1. Client sends request
    2. HTTP server 
        receives it, ASP.NET uses Kestrel as its web server in the standard hosting group
    3. Middleware pipeline: 
        Requests passes through components that can handle logging, security, authentication and other cross-cutting concerns
    4. Routing:
        ASP.NET identifies which endopoint should handle /api/reports/123
    5. Endpoint executes: the app retrieves the report, applies business rules and prepare a result.
    6. HTTP response is return

# HTTP - Hypertext Transfer Protocol
It is a communication protocol that allows clients and servers to exchange information
Method
GET ... retrieve information ... GET A REPORT
POST ... submit/create information ... GENERATE A REPORT
PUT ... replace a resource ... REPLACE REPORT CONFIGURATION
PATCH ... partially update ... CHANGE REPORT STATUS
DELETE ... removes a resource ... DELETE A REPORT

- example:
GET /api/reports/123
Each HTTP method + route combination = endpoint

# HTTP Response
HTTP server accepts and processes HTTP connetions and requests
1. Status code
2. Headers

HTTP/1.1 200 OK
content-Type: application/json

3. Response body (if applicable)
{
    "id": "123",
    "status": "completed",
    "message": "Report generated successfully"
}

# HTTP STATUS CODE
200 OK successful request
201 Created Resource created
202 Accepted Work accepted for asynchonous procesing
204 No content Successful request with no reponse body
400 Bad request invalid request
401 Unauthorized missing or invalid authentication
403 Forbidden Authenticated but not allowed
404 Not found Resource does not exist
409 Conflict
500 Internal Server Error

# Why JSON
JSON provides a common representation that both can understand (back and front)

# What is MCP
Model Context Protocol
it is a protocol for AI applications to discover and interact with capabilities such as tools, resources and prompts
It standardizes how AI applications communicate with external tools, resources and prompts
1. MCP host: The AI application that manages the interaction
2. MCP client: The component that establishes communication with an MCP server
3. MCP server: Exposes capabilities such as tools, resources and pormpts

# Backend service
it is the application logic and capabilities exposed to clients
framework as ASP.NET Core runs our application on an HTTP server such as Kestrel
It is important for SECURITY, CONTROL, CENTRALIZED BUSINESS LOGIC, CREDENTIAL PROTECTION, VALIDATION and
the ability to CHANGE EXTERNAL INTEGRATIONS without coupling the frontend with them

# REST /GRAPHQL
- Rest: remains standard because of its easy implementation, broad support, and cacheability
- GraphQL: provides speed, efficiency and reduced data loads for data-heavy applications (mobile, dynamic web apps)

# URL/ URI
- URI - universal resource identifier: https/example.com/home#post, tel: +1-1999-2903, library:names:library
- URL - Universal resource locator: https/example.com/home (explicid method like https//, ftp//)
- URN - Universal resource name: example.com/home#post

# Browser:
Application used to access and navigate between HTML documents










