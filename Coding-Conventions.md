# API/Folder Hierarchy
The API and Folder hierarchy of the code attempts to follow a similar system as the url resource path provided by interfolio as much as possible. For example:
* Interfolio Resource Url: /byc-tenure/[tenant_id]/packets/[packet_id]/workflow_steps/[workflow_step_id]/committees
* API call: api.Packets.WorkflowSteps.Committees.addCommitteeForm()
* Script: /src/packets/workflow-steps/committees/workflow-step-committee-api.ts

This doesn't always work out exactly, especially as more GraphQL resources are implemented, but as much as possible it should follow that general structure.
# Commenting Code

# Linting code

# Parameter/Attribute Names

# Testing

# Nested Interfolio Data Structures