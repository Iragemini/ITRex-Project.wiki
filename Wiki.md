# Med Center wiki

**Med Center API** allows you to:
  - create token-based authentication using roles (**admin**, **doctor** and **patient**). Registration is available for patients only. A doctor can be created/updated/deleted by an administrator only.
  - create queues to different doctors and delete current patient from the specified queue (using *Redis*)
  - create multiple resolutions for patients and delete specified one (doctor's functionality)
  - return user's information (name, email, gender, birth date)
  - return user's resolutions (available for a doctor and for a patient)

## **Doctor accounts you can use:**
```
- email: 'doctor_1@clinic.com',
  password: '12345678'

- email: 'doctor_2@clinic.com',
  password: '12345678'

- email: 'doctor_3@clinic.com',
  password: '12345678'
```
## **Patient accounts you can use:**
```
- email: 'ivanov@gmail.com',
  password: 'qwerty1234'

- email: 'petrov@gmail.com',
  password: 'qwerty1234'

- email: 'sidorova@gmail.com',
  password: 'qwerty1234'
```
## **Administrator:**
```
- email: 'admin@clinic.com',
  password: 'admin12345678'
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
DB_USER=postgres
DB_PASSWORD==<your db password>
MYSQLDB_DATABASE=med_center
PG_LOCAL_PORT=5432
PG_DOCKER_PORT=5432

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

- tests start with `npm run test ./test/unit/postgres` command