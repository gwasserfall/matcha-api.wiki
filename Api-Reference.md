Endpoints::

Base URL for API http://api.matchame.co.za

Users
Create user
POST: /users
```json
{
  "fname": "string:required",
  "lname": "string:required",
  "email": "email:required",
  "username" : "string:required",
  "password" : "string:required",
  "gender": "enum['mail','female','other']:required",
  "bio" : "string:required",
  "dob" : "date('2020-01-01'):required",
  "longitude": "decimal:required",
  "latitude" : "decimal:required"
}
```

Login