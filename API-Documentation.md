**Note: All of the endpoints documented below are prefixed with `/api/v1/`, which can be changed in the file `backend/pryde_backend/urls.py`**

## User Related Endpoints

### GET /users/
_Description:_ Returns a list of all users who have **verified** their emails.

_Permissions:_ None

_Parameters/Payload_: None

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
    "researchInterests": ["foo", "bar"],
    "location": "Ithaca, NY",
    "email": "test@gmail.com",
    "numProjects": 0,
    "date_joined": "2020-01-13T20:18:18.596428Z"
  },
  ...
]
```
**Notes:**
* `type` is either `"user"` or `"project"`, used to determine what kind of card style to display on the website
* `role` is either `"Practitioner"` or `"Researcher"`
* `locatedAtCornell` and `locatedAtCCE` are set during the signup process and are used to display the Cornell and CCE badges on user profiles
* `researchInterests` is simply an array of strings

### GET /user/
_Description:_ 

_Permissions:_ 

_Parameters/Payload:_ 

_Example response:_
```

```
**Notes:**
* 
### GET /user/:id/
_Description:_ 

_Permissions:_ 

_Parameters/Payload:_ 

_Example response:_
```

```
**Notes:**
* 
## Project Related Endpoints

## Collaborator Related Endpoints

## Search Related Endpoints

## API Endpoint Permissions

### CanEditCollaborators

Collaborators on a project have a property `editCollaboratorsPermission`. If this property is set to `True`, then the user making the request is allowed to access the following endpoints:
* `/project/:id/collaborator/add/`
* `/project/:id/collaborator/update/`
* `/project/:id/collaborator/delete/`

The owner of the project has all project related permissions by default.

### CanDeleteProject + CanEditProject

Similar to `CanEditCollaborators`, collaborators on a project have a property `deletePermission` and `editPermission`. If this property is set to `True`, then the user making the request can access the following endpoints respectively:
* `/project/:id/delete/`
* `/project/:id/update/`

The owner of the project has all project related permissions by default.

### IsCollaborator

This permission checks if the user making the request is listed as a collaborator for the specified project. If the user making the request is a collaborator, then they are allowed access to the `/project/<int:pk>/togglevisibility/` endpoint. Only collaborators can toggle the visibility of a project on their profile, the project owner will always have the project displayed on their profile.

### CanEditDeleteUser

This permission checks if the user making the request is the same as the user being edited. If true, then the user making the request is allowed to access the following endpoints:
* `/user/update/`
* `/user/:id/delete/`
* `/user/picture/`
* `/user/email/`
* `/user/preferences/`
* `/user/preferences/update/`
* `/user/preferences/delete/`

### isRealUser

This permission checks if the user signing up is a real user using the reCAPTCHA API. Using the reCAPTCHA token generated during signup, it makes a request to the reCAPTCHA API to verify the user. If the API response is true, the user making the request is allowed to access the `/rest-auth/registration/` endpoint.

**Important note:** Because `/rest-auth/registration/` is a built in endpoint from the [django-rest-auth](https://github.com/Tivix/django-rest-auth) library, the `isRealUser` permission was not able to be integrated the standard [standard django-reset-framework way](https://www.django-rest-framework.org/tutorial/4-authentication-and-permissions/). Instead, the line `REST_AUTH_REGISTER_PERMISSION_CLASSES = ('api.permissions.isRealUser', 'rest_framework.permissions.AllowAny')` had to be added to `settings.py` for the permission to be integrated into the endpoint. The existence of this setting to configure django-rest-auth was **not** in their documentation while we were developing PRYDE Connect, and we only discovered it by looking through django-rest-auth's source code.