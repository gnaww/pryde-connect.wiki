**Note: All of the endpoints described below are prefixed with `api/v1/`, which can be changed in the file `backend/pryde_backend/urls.py`

## User Related Endpoints

## Project Related Endpoints

## Collaborator Related Endpoints

## API Endpoint Permissions

### CanEditCollaborators

Collaborators on a project have a property `editCollaboratorsPermission`. If this property is set to `True`, then the user making the request is allowed to access the following endpoints:
* `project/<int:pk>/collaborator/add/`
* `project/<int:pk>/collaborator/update/`
* `project/<int:pk>/collaborator/delete/`

The owner of the project has all project related permissions by default.

### CanDeleteProject/CanEditProject

Similar to `CanEditCollaborators`, collaborators on a project have a property `deletePermission` and `editPermission`. If this property is set to `True`, then the user making the request can access the following endpoints respectively:
* `project/<int:pk>/delete/`
* `project/<int:pk>/update/`

The owner of the project has all project related permissions by default.

### IsCollaborator

This permission checks if the user making the request is listed as a collaborator for the specified project. If the user making the request is a collaborator, then they are allowed access to the `project/<int:pk>/togglevisibility/` endpoint. Only collaborators can toggle the visibility of a project on their profile, the project owner will always have the project displayed on their profile.

### CanEditDeleteUser

This permission checks if the user making the request is the same as the user being edited. If true, then the user making the request is allowed to access the following endpoints:
* `user/update/`
* `user/<int:pk/delete/`
* `user/picture/`
* `user/email/`
* `user/preferences/`
* `user/preferences/update/`
* `user/preferences/delete/`