Content from the knowledge base is being harvested from various sources and stored in AWS S3 buckets for inspection and, if relevant, ingestion into the knowledge base [file system](file_system.md). We are currently focus is on OpenAPI, with AsyncAPI, gRPC, Websocket, GraphQL, and Postman Collections on the roadmap.

- [Workspace](https://postman.postman.co/workspace/5153d00c-5feb-4d2c-b184-a65479f14e6b/overview)

## GitHub Harvester
We are searching GitHub using a common vocabulary of works (ie. Products+OpenAPI), rotating through thousands of words and drip searching and pulling any potential OpenAPI we find.

**Collections:**

- [Search](https://postman.postman.co/workspace/5153d00c-5feb-4d2c-b184-a65479f14e6b/documentation/12959542-6204c4d2-0306-48f4-90f0-b6edaae13368?entity=&branch=&version=)
- [Harvest](https://postman.postman.co/workspace/5153d00c-5feb-4d2c-b184-a65479f14e6b/documentation/12959542-6f1777a5-4e62-4122-99de-037c518ab690?entity=&branch=&version=)
- [File](https://postman.postman.co/workspace/5153d00c-5feb-4d2c-b184-a65479f14e6b/documentation/12959542-8c35962b-8f62-4aa1-89e2-d2efe3a4179f?entity=&branch=&version=)
- [Meta](https://postman.postman.co/workspace/5153d00c-5feb-4d2c-b184-a65479f14e6b/documentation/12959542-28540d30-a3f2-4f8f-b531-836db89c3c40?entity=&branch=&version=)

## Web Harvester

There are a handful of collections in use to harvest OpenAPIs from the web using ScrapingBee as the platform for searching and harvesting, then we validate and publish OpenAPIs to S3.

**Collections:**

- [Search](https://postman.postman.co/workspace/5153d00c-5feb-4d2c-b184-a65479f14e6b/documentation/12959542-78d99e4e-a64b-43a3-a08a-5986f75277f2?entity=&branch=&version=)
- [Harvest](https://postman.postman.co/workspace/5153d00c-5feb-4d2c-b184-a65479f14e6b/documentation/12959542-3b5275c1-f981-4db8-bdbf-24559593ec8c?entity=&branch=&version=)
- [Pull URLs](https://postman.postman.co/workspace/5153d00c-5feb-4d2c-b184-a65479f14e6b/documentation/12959542-9d54e64b-327f-4343-8327-b369f262f877?entity=&branch=&version=)
- [File](https://postman.postman.co/workspace/5153d00c-5feb-4d2c-b184-a65479f14e6b/documentation/12959542-23a9e8e4-d433-4756-b2f7-7df7ef86a250?entity=&branch=&version=)
- [Meta](https://postman.postman.co/workspace/5153d00c-5feb-4d2c-b184-a65479f14e6b/documentation/12959542-e19a4020-9094-45e1-be61-41592ab2ae8e?entity=&branch=&version=)

## Postman Public Network

We are manually harvesting the OpenAPIs available via the Postman network, pulling any API defined as an OpenAPI and publishing as part of the knowledge base. This is not automated and will need re-runnning and overhauling at some point.


