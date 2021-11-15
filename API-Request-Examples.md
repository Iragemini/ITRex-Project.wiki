## API Request Examples

**Endpoint descriptions** (see Swagger doc (outdated)):

## Sing up
To use the application patients need to register. Example:
```js
const signUp = async user => {
  const response = await fetch('http://<project_name>/api/signup', {
    method: 'POST',
    headers: {
      'Accept': 'application/json',
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(user),
  });
  const result = await response.json();
}
signUp({
  name: 'Jolene',
  email: 'user@example.com',
  gender: 'female',
  birthDate: '22-01-1995',
  password: '12345678',
  confirmPassword: '12345678',
});
```

## Log in
To use endpoints requiring authorization, you need to log into the system and get a JWT token. In the current implementation, the token expires in 24 hours from the moment it was received. Example:
```js
const logIn = async user => {
  const response = await fetch('http://<project_name>/api/login', {
    method: 'POST',
    headers: {
      'Accept': 'application/json',
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(user),
  });
  const result = await response.json();

  console.log(result);
}
logIn({
  email: 'user@example.com',
  password: '12345678'
});

Console:
{
  message: "Authenticated",
  token: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlYzk5MTU5MDI2OTE1OCwiZXhwIjoxNTkwMjgzNTU4fQ.XHKmdY_jk1R7PUbgCZfqH8TxH6XQ0USwPBSKNHMdF6I",
  data: {email, name, gender, birthDate}
}
```

The token received upon successful login must be used for each request to endpoints requiring authorization. Example:

```js
const token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlYzk5MTU5MDI2OTE1OCwiZXhwIjoxNTkwMjgzNTU4fQ.XHKmdY_jk1R7PUbgCZfqH8TxH6XQ0USwPBSKNHMdF6I"

const createResolution = async data => {
  const response = await fetch('http://<project_name>/api/resolutions', {
    method: 'POST',
    withCredentials: true,
    headers: {
      'Authorization': `Bearer ${token}`,
      'Accept': 'application/json',
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(data),
  });
  const result = await response.json();
}
createResolution({
  patientId: 1,
  resolution: 'resolution_text',
  ttl: 15
});
```




