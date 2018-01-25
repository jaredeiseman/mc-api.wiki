## Strategy
App uses JWT token based authentication. It combines djangorest-jwt and djoser to populate necessary auth endpoints.

## Endpoints
All details for necessary params for the following endpoints are accessible from swagger.

| Endpoint | Method | Description |
| --- | --- | --- |
| /auth/jwt/create | POST | API View that receives a POST with a user's username and password. |
| /auth/jwt/refresh/ | POST | API View that returns a refreshed token (with new expiration) based on existing token |
| /auth/jwt/verify/ | POST | API View that checks the veracity of a token, returning the token if it is valid. |
| /auth/me/ | GET* | Use this endpoint to retrieve/update user. |
| /auth/me/ | PATCH* | Use this endpoint to retrieve/update user. |
| /auth/me/ | PUT* | Use this endpoint to retrieve/update user. |
| /auth/password/ | POST* | Use this endpoint to change user password. |
| /auth/password/reset/ | POST | Use this endpoint to send email to user with password reset link. |
| /auth/password/reset/confirm/ | POST | Use this endpoint to finish reset password process. |
| /auth/username/ | POST* | Use this endpoint to change user username. |
| /auth/users/activate/ | POST | Use this endpoint to activate user account. |
| /auth/users/create/ | POST | Use this endpoint to register new user. |
| /auth/users/delete/ | POST* | Use this endpoint to remove actually authenticated user |

`*` Denotes that authentication is required to access this endpoint