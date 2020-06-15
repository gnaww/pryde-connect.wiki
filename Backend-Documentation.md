## Overview

This section is for explaining any miscellaneous things in the backend that may not be immediately clear why they exist. It is not organized in any particular way, recommended to just read through this section if any questions come up.

`backend/api/custom_adapter` and `backend/api/custom_register` are files needed to add more fields to the `User` model. This is required by `django-allauth`, which is what `django-rest-auth` is built on top of. `ACCOUNT_ADAPTER` and `REST_AUTH_REGISTER_SERIALIZERS` in `settings.py` refer to these files respectively. `researchInterests`/`ageRanges`/`deliveryModes` are treated differently in the custom adapter because they are separate models in the database, defined with a one-to-many relationship to user models. The custom serializer is for serializing the data and validating it to make sure it matches the types/constraints we set for the field.

`admin.py` is where we define configuration options for the automatically generated Django admin dashboard. More documentation here: https://docs.djangoproject.com/en/3.0/ref/contrib/admin/

`validators.py` is also not really used in the backend, it was the start of an attempt at validating file uploads such as profile pictures and project files.

## Authentication
Users are authenticated and identified through a token based system. Requests to the backend API that require authentication as part of its permissions must have the user's authentication token attached to the request. Here is an example of how to attach the authentication token is attached in an frontend API request:
```
const USER_KEY = localStorage.getItem("pryde_key");

const config = {
  headers: {
    Authorization: `Token ${USER_KEY}`
  }
};

let response = await axios.post(url, data, config);
```
The authentication token is stored in `localStorage`, under the key `pryde_key`. On the backend when an authentication token is passed along with the request, the `id` of the user that is logged in and making the request can be accessed via `request.user.pk`.

## Tables + Models

The `Project` model has a field `isApproved` that is currently unused. By default, we allow only approved projects to be shown and interacted with on PRYDE Connect. However, when a new project is submitted it by default `isApproved` is set to true. `isApproved` was meant to be part of a feature where an admin of the website would review a project before approving it and letting it be shown on PRYDE Connect. Due to lack of time and other more important features taking priority this was never implemented. The admin however can still log into the admin dashboard and set a project's `isApproved` to be false, effectively removing it from PRYDE Connect while not deleting it.

The `User` model also uses the `public_objects` user manager. The `public_objects` user manager filters out any users that do not have a confirmed email (and are non-staff), so users that haven't done that yet won't show up on PRYDE Connect.

Projects and users models can both have age ranges/delivery modes/research topics associated with them, which is why what seems like duplicates of these models are defined.