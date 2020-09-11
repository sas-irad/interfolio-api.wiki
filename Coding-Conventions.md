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

# Parameter/Attribute Names - The Camel vs. the Underscore

The case battle rages on!  Since camel case is the generally excepted format for Javascript/Typescript
most parameter/attribute names are in camel case (e.g ```packetId``` instead of ```packet_id```).  However, 
many of the Interfolio API endpoints return and accept data elements using underscores.  The general rule used in
this library is if data is coming back directly from the api or being sent directly to the api the case will 
match the format required/returned by the Interfolio API (usually underscore).  Otherwise the parameter/attribute names
will be in camel case.

# Nested Interfolio Data Structures
In many cases, when Intefolio API endpoints return a nested data structure, the nested elements have an additional layer in the 
object that is returned.  As this creates extra steps and confusion when utilizing the returned data these extra levels
should generally be removed by your function after the data is retrieved from Interfolio.

For example: 
The following 
```js
{
  packetId: 99999,
  workflow_steps: [
    {
      workflow_step: {
        id: 1,
        name: "Step 1",
        ...
      }
    },
    {
      workflow_step: {
        id: 2,
        name: "Step 2",
        ...
      }
    }
  ]
}
```

is converted to
```js
{
  packetId: 99999,
  workflow_steps: [
    {
      id: 1,
      name: "Step 1",
      ...
    },
    {
      id: 2,
      name: "Step 2",
      ...
    }
  ]
}
```