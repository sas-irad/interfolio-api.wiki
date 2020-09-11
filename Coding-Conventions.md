# API/Folder Hierarchy
The API and Folder hierarchy of the code attempts to follow a similar system as the url resource path provided by interfolio as much as possible. For example:
* Interfolio Resource Url: /byc-tenure/[tenant_id]/packets/[packet_id]/workflow_steps/[workflow_step_id]/committees
* API call: api.Packets.WorkflowSteps.Committees.addCommitteeForm()
* Script: /src/packets/workflow-steps/committees/workflow-step-committee-api.ts

This doesn't always work out exactly, especially as more GraphQL resources are implemented, but as much as possible it should follow that general structure.
# Commenting Code
This project uses [Type Doc](https://typedoc.org) to generate the API documentation available at (https://sas-irad.github.io/interfolio-api/).  All classes, methods and parameters should be annotated appropriately.  Each function should also have an example of the function call tagged with the @example tag.

# Linting/Formatting code
The linter is defined in the system and can be checked by running: ```npm run lint```.
There is also a function to automatically update your code to conform to standards which can be executed by running: ```npm run format```

# Parameter/Attribute Names

# Testing

# Nested Interfolio Data Structures