The [Knowledge Base API](https://github.com/postman-open-technologies/knowledge-base/tree/main/api) lets you access the information that is available on the database. See [Postgres](Postgres) for more information on how information is structured and stored.

You can use the API to obtain information about any element present in an API definition. You can also use the API to interrogate the system and obtain answers. A list of the questions that we're currently working on is available at the [Knowledge Base repo](https://github.com/postman-open-technologies/knowledge-base/blob/main/README.md).

# Design

This section outlines the Design of the Knowledge Base API. The API Design follows the Strategy/Definition/Validation/Specification process.

```mermaid
flowchart LR
  style Ideation fill:#fdf2d1,stroke:#e8833a,stroke-width:2px,stroke-dasharray: 5 5
  style Strategy fill:#e8833a,color:#fff
  style Definition fill:#ac6363,color:#fff
  style v fill:#ac6363,color:#fff
  style Specification fill:#207868,color:#fff
  style Implementation fill:#cfeeeb,stroke:#207868,stroke-width:2px,stroke-dasharray: 5 5
  Ideation --> Strategy --> Definition --> v{Validation} --> Specification --> Implementation
  v -- not validated --> Definition
``` 

## Strategy

### Interviews

#### API Designer

This interview happened on January 30, 2023. These are the notes:

- When reviewing an API Design, the first thing he wants to see and understand is *context*.
- He wants to know about the use case and how the users would interact with the API.
- He also wants to know how the API would fit the bigger picture from a business perspective.
- Furthermore, he checks if the API follows a *generic* REST style, following all the known REST elements.
- He mentions that some of the elements are considered "standard."
- However, other elements can be controversial, e.g., pagination.
- He mentions again that *context* is the most important element. You need to understand the context around the API to understand the API Design patterns that matter and should be followed.
- He believes the most important thing about context is identifying how the API generates business value.
- He mentions regulations specific to certain contexts, and he would follow those regulations while reviewing an API Design.
- Furthermore, he would also go through internal company API Design Guidelines and "rules."
- Related to the data shape, he would go field by field and understand if the data model can be extended or if it's limiting the ability to grow its capabilities.
- He mentions that he would research and find what other people are doing. He would search for APIs that are similar to the one he's reviewing or designing.
- In his opinion, having a knowledge base would help him justify the reasons for his choice because it would help him provide valid references.

#### Researcher

This interview happened on January 31, 2023. These are the notes:

- He produces statistics related to large amounts of API-related data, e.g., "how many APIs are using certain OpenAPI elements."
- He looks for answers to questions related to API Design and common practices.
- He tries to find similarities between API Designs.
- He looks at particular API definitions that look interesting, so he can enrich the statistics that he's producing.
- He wants to understand how particular APIs follow certain API Designs.
- Sometimes, he looks at individual OpenAPI definition documents.
- Overall, it's good to have *overviews* of OpenAPI definitions.
- In particular, he would like to retrieve particular elements of several or a single OpenAPI document.
- He would use spreadsheets, e.g., Excel, Google Sheets, or Airtable, to retrieve and render the data from the Knowledge Base.
- He would use d3js to render the data. Observable could be a possible service to render the data.
- He would retrieve the data with Postman and create a visualization to show the results.
- If nothing else is available, he would use HTML + JavaScript to render the data.
- He might do some post-processing to massage the data.
- The presentation of results could be presented on existing Websites with a fair amount of traffic.
- He would like to be able to *replay* certain queries, so he could understand how the answers evolve over time.
- He wants to be able to understand the "trust level" of the answers being retrieved from the Knowledge Base.
- He expects to be doing many different queries in the beginning and less over time as the number of reports evolves.
- In the future, having a UI on top of the API would be a good idea.

### User Personas

This is a list of the Knowledge Base API personas. The goal of this list is to provide information on how to design the API, so it fulfills the use cases that users care about. By better understanding who the API potential users are, you'll be able to design the API around their specific use cases. The individual personas are built from an API-centric perspective and are to be refined by taking into account more accurate information retrieved from user interviews.

All pictures and names have been generated, and **do not represent** real people. Pictures have been generated by [thispersondoesnotexist](https://thispersondoesnotexist.com/), and names have been generated by the [fake name generator](https://www.fakenamegenerator.com/).

#### Researcher

![image](https://user-images.githubusercontent.com/56472/215051099-92012bbc-93c6-4723-ab76-11e28a063269.png)

- **Persona name**: Marianne Talbert
- **Persona role**: Technical Researcher
- **Archetype**: Explainer

##### Jobs to be done

- Analyze and interpret patterns and trends from existing technical data.
- Obtain summarized results from technical data to deliver in presentations.

##### Tools and services used

- The [R](https://www.r-project.org/) programming language.
- VS Code
- Jira
- Google Slides
- Zoom

##### Challenges

- Share technical data with business stakeholders.
- Prove hypothesis to business stakeholders based on existing technical data.

#### API Designer

![image](https://user-images.githubusercontent.com/56472/215052202-01dd83a7-90df-4782-9e2d-b465cb43509b.png)

- **Persona name**: Franklin Gregory
- **Persona role**: Staff API Designer
- **Archetype**: Designer

##### Jobs to be done

- Design APIs based on findings from user interviews.
- Incorporate industry best practices into API Design.

##### Tools and services used

- VS Code
- Postman
- GitHub
- Zoom

##### Challenges

- Validate API Design solutions with potential users and stakeholders.
- Identify API Design industry best practices.