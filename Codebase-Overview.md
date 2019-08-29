## Authentication
Users are authenticated and identified through a token based system. Requests to the backend API that require authentication must have the user's authentication token attached to the request. The authentication token is stored in `localStorage`, under the key `pryde_key`.

