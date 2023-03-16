# Backend
For the backend we use two authentication methods.

### Session authentication
This is only used for internal things such as the admin panel and the API docs. This should never be used from the frontend.

### [JWT](https://jwt.io/) Token authentication
This is the authentication for all API requests from the frontend.


# Frontend

As suggested by the official [NextJS documentation on authentication](https://nextjs.org/docs/authentication), we are using next-auth for authentication.

Next-auth is setup to use JWT.

# Postman

If you want to use postman with authentication go to your collection, press `Authorization` and select `Bearer token`, in the `Token` field add `{{BEARERTOKEN}}` like so:   
![image](https://user-images.githubusercontent.com/20816753/225471822-b49fe9bc-a3e1-45c0-b763-756b0988c3bd.png)

Then go to `Pre-request script` and enter the script below:

```js
pm.sendRequest({
    url: 'localhost:8000/api/user/auth/',
    method: 'POST',
    header: {
        'Content-Type': 'application/json; charset=UTF-8',
    },
    body: {
        mode: 'raw',
        raw: JSON.stringify({'email': 'admin@admin.com', 'password': 'admin'})
    }
},
    (err, res) => {
        console.log(res.json())
        // Set BEARERTOKEN
        pm.globals.set("BEARERTOKEN", res.json().access)
        // console.log(res.json());
});
```