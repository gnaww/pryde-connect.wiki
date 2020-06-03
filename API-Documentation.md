**Note: All of the endpoints described below are prefixed with `api/v1/`, which can be changed in the file `backend/pryde_backend/urls.py`

## User Related Endpoints

### GET /users/

_Description:_ Returns a list of all users who have verified their emails.

_Permissions:_ None

_Arguments/Payload_: None

_Example response:_
```
[
  {
    "pk": 1,
    "type": "user",
    "profile_picture": "https://prydeconnect.bctr.cornell.edu/api/media/profile_pictures/pic.jpg",
    "first_name": "John",
    "last_name": "Smith",
    "role": "Practitioner",
    "affiliation": "Cornell University",
    "locatedAtCornell": true,
    "locatedAtCCE": false,
    "researchInterests": ["foo", 'bar"],
    "location": "Ithaca, NY",
    "email": "test@gmail.com",
    "numProjects": 0,
    "date_joined": "2020-01-13T20:18:18.596428Z"
  },
  ...
]
```
### GET /user/

### GET /user/<int:pk/
## Project Related Endpoints

## Collaborator Related Endpoints

## API Endpoint Permissions

### CanEditCollaborators

Collaborators on a project have a property `editCollaboratorsPermission`. If this property is set to `True`, then the user making the request is allowed to access the following endpoints:
* `/project/<int:pk>/collaborator/add/`
* `/project/<int:pk>/collaborator/update/`
* `/project/<int:pk>/collaborator/delete/`

The owner of the project has all project related permissions by default.

### CanDeleteProject/CanEditProject

Similar to `CanEditCollaborators`, collaborators on a project have a property `deletePermission` and `editPermission`. If this property is set to `True`, then the user making the request can access the following endpoints respectively:
* `/project/<int:pk>/delete/`
* `/project/<int:pk>/update/`

The owner of the project has all project related permissions by default.

### IsCollaborator

This permission checks if the user making the request is listed as a collaborator for the specified project. If the user making the request is a collaborator, then they are allowed access to the `/project/<int:pk>/togglevisibility/` endpoint. Only collaborators can toggle the visibility of a project on their profile, the project owner will always have the project displayed on their profile.

### CanEditDeleteUser

This permission checks if the user making the request is the same as the user being edited. If true, then the user making the request is allowed to access the following endpoints:
* `/user/update/`
* `/user/<int:pk/delete/`
* `/user/picture/`
* `/user/email/`
* `/user/preferences/`
* `/user/preferences/update/`
* `/user/preferences/delete/`

### isRealUser

This permission checks if the user signing up is a real user using the reCAPTCHA API. Using the reCAPTCHA token generated during signup, it makes a request to the reCAPTCHA API to verify the user. If the API response is true, the user making the request is allowed to access the `/rest-auth/registration/` endpoint.

**Important note**: Because `/rest-auth/registration/` is a built in endpoint from the [django-rest-auth](https://github.com/Tivix/django-rest-auth) library, the `isRealUser` permission was not able to be integrated the standard [standard django-reset-framework way](https://www.django-rest-framework.org/tutorial/4-authentication-and-permissions/). Instead, the line `REST_AUTH_REGISTER_PERMISSION_CLASSES = ('api.permissions.isRealUser', 'rest_framework.permissions.AllowAny')` had to be added to `settings.py` for the permission to be integrated into the endpoint. The existence of this setting to configure django-rest-auth was **not** in their documentation while we were developing PRYDE Connect, and we only discovered it by looking through django-rest-auth's source code.