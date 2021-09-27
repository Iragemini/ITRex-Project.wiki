# Med Center wiki

**Med Center API** allows you to:
  - create token-based authentication using roles (**doctor** and **patient**). Registration is available for patients only.
  - create queues to different doctors and delete current patient from the specified queue (using *Redis*)
  - create multiple resolutions for patients and delete specified one (doctor's functionality)
  - return user's information (name, email, gender, birth date)
  - return user's resolutions (available for a doctor and for a patient)

## **Doctor accounts you can use:**
```
- email: 'doctor1@gmail.com',
  password: '12345678'

- email: 'doctor2@gmail.com',
  password: '12345678'

- email: 'doctor3@gmail.com',
  password: '12345678'
```
## **Local run**

- Git clone this repo
- You need to run two _docker containers_ (or standalone Redis and MySQL installation on default ports):
  - **REDIS**: `docker run -d --name itrex-redis -p 6379:6379 redis`
  - **MySQL**: `docker run -p 3306:3306 --name itrex-mysql -e MYSQL_ROOT_PASSWORD=<your db password> mysql:latest`
- npm install && npm start

## **Docker-compose**

- Create a `.env` file at the root of application
- Specify environment variables in the created file:

```
MYSQLDB_USER=root
MYSQLDB_ROOT_PASSWORD=<your db password>
MYSQLDB_DATABASE=itrex-mysql
MYSQLDB_LOCAL_PORT=3306
MYSQLDB_DOCKER_PORT=3306

NODE_LOCAL_PORT=3000
NODE_DOCKER_PORT=3000
JWT_SECRET=<your secret key>
```

- Start application

  - `docker-compose up -d`

- Stop application

  - `docker-compose down`

- Application is available on **`http://localhost:3000`**

## **Tests**

- tests start with `npm run test` command