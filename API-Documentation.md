## User Related Endpoints

## Project Related Endpoints

## Collaborator Related Endpoints

## API Endpoint Permissions

### **CanEditCollaborators**

Collaborators on a project have a property `editCollaboratorsPermission`. If this property is set to `True`, then this user is allowed to make requests to the following endpoints:
* `project/<int:pk>/collaborator/add/`
* `project/<int:pk>/collaborator/update/`
* `project/<int:pk>/collaborator/delete/`
The owner of the project has all permissions by default.