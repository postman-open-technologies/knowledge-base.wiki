Content from the knowledge base is being harvested from various sources and stored in AWS S3 buckets for inspection and, if relevant, ingestion into the knowledge base [file system](file_system.md). The current focus is on OpenAPI, with AsyncAPI, gRPC, Websocket, GraphQL, Postman collections on the roadmap.

## GitHub Harvester

We are using a set of collections to harvest OpenAPI, Swagger, and other artifacts via the Github API.

The harvesting is managed by this Postman [workspace](https://postman.postman.co/workspace/5153d00c-5feb-4d2c-b184-a65479f14e6b/overview) This approach isn’t as stable as doing straight code, but it is interesting to use Postman at this capacity. It almost works. :wink: 

Collections Used:

- [Github - Capability - Search Code](https://postman.postman.co/workspace/5153d00c-5feb-4d2c-b184-a65479f14e6b/documentation/12959542-fb3d0358-7d9f-40aa-903f-deceba66fc5b?entity=&branch=&version=) - This searches code on Github for OpenAPI and Swagger.
- [Github - Capability - Pull File - OpenAPI - YAML](https://postman.postman.co/workspace/5153d00c-5feb-4d2c-b184-a65479f14e6b/documentation/12959542-409e8154-02da-4ad6-9274-e97651166541?entity=&branch=&version=) - Thisi pulls the files from GitHub and puts into S3 Bucket.
- [Github - Capability - DeDupe](https://postman.postman.co/workspace/5153d00c-5feb-4d2c-b184-a65479f14e6b/documentation/12959542-6c00ff9d-f022-418e-9e9a-1dc2c8c068f5?entity=&branch=&version=) - This dedupes the URLs that have been targeted and those have been pulled.

## Web Harvester

To harvest OpenAPI artifacts from across the web, we are using Bing search to find APIs, and then parsing the documentation page and turning them into OpenAPI artifacts.

The harvester logic is at follows:
ere is my current scrape logic -- I just have to make it smarter:

- Search for Domains (Bing)
- Harvest Domain Root
- Harvest Domain (Two Levels)
- Harvest OpenAPIs
- Identify Base URL
- Identity Paths
- Identify Operations
- Identity Path Parameter
- Identify Header Parameters
- Identify Media Types
- Identify Examples
- Identity Schema
- Identify Authentication

## Postman Public Network

*in progress*

The Postman network is naturally a prime source of information when it comes to APIs (across multiple specifications), collections, and JSON schemas. We are currently implementing various tools to retrieve list of public APIs for ingestion into the knowledge base.

@TODO: Update as work progresses



