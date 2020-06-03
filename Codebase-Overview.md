Knowledge of how Django/Django Rest Framework/ReactJS work at a basic level is assumed.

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