Endpoints::

Base URL for API http://api.matchame.co.za

Users
  Create user
  POST: /users
  ```json

args.string("fname", required=True)
        args.string("lname", required=True)
        args.email("email", required=True)
        args.string("password", required=True)
        args.string("username", required=True)
        "gender", string(["male", "female", "other"]), required
        "bio", required
        "dob" : date("2020-01-01"), required
        "longitude": string required
        "latitude" : decimal, required
  ```

Login