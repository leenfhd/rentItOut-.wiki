
## Authentication Documentation

### Authentication Method
**JWT (JSON Web Token)**

### Purpose
This authentication mechanism is used to securely verify user identities by issuing a token that can be validated with each subsequent request.
we have used it for confirming that the user is logged in. 

### Token Structure
A JWT token has the following structure:
```
header.payload.signature
```

#### 1. Header
The header typically consists of two parts:
- **alg**: Algorithm used to sign the token, typically `HS256` or `RS256`.
- **typ**: Token type, which is usually `JWT`.

#### 2. Payload
The payload contains the claims, which include information such as:
- **sub**: The subject, typically the user ID.
- **iat**: Issued at, which marks the timestamp when the token was created.
- **exp**: Expiry time, after which the token is no longer valid.
  
Example payload:
```json
{
  "sub": "1234567890",
  "name": "leen fahed",
  "iat": 1516239022,
  "exp": 1516242622
}
```
### we used jwt.io website to check the payload.
#### 3. Signature
The signature is created by encoding the header and payload, then signing it with a secret key using the specified algorithm, the secrect key is stored in .env file.

### Authentication Process

1. **Login**: Users provide credentials (e.g., username and password).
2. **Token Generation**: Upon successful authentication, a JWT is generated and returned to the user.
3. **Token Usage**: For accessing secured endpoints, the client includes the JWT in the `Authorization` header as:
   ```http
   Authorization: Bearer <token>
   ```
4. **Token Validation**: The server verifies the token's signature and expiry date on each request.

### Example

#### Login Request
```http
POST /auth/login
Content-Type: application/json

{
  "username": "leen",
  "password": "password123"
}
```

#### Response
```json
{
  "token": "<your-jwt-token>"
}
```

### Error Handling
Common JWT errors include:
- **401 Unauthorized**: Token is missing, invalid, or expired.




