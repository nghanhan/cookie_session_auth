# cookie_session_auth
## Cách chạy
1. Install deps:
```bash
npm install
```

2. Khởi động MongoDB (local or docker).

3. Start servers:
```bash
node app.js 
```
## Endpoints & How to test (POSTMAN)
#### 1. register 
POST `http://localhost:3000/auth/register`

Expected: `User registered successfully!`

![register](public/results/register.png)

Fail: `User registration failed.`
![register](public/results/register-fail.png)

#### check database 
![db-sessions-regis](public/results/db-sessions-regis.png)

![db-user-regis](public/results/db-user-regis.png)
#### 2. Login
#### 2.1 Thành công
POST `http://localhost:3000/auth/login`
Body JSON:
```json
{ "username": "admin", "password": "12345" }
```
Expected: `Login successfully!`

![login](public/results/login.png)
#### check database
![db_sessions_login](public/results/db_sessions_login.png)

#### 2.2 Sai username hoặc pass 
Body JSON:
```json
{ "username": "admin12", "password": "12345" }
```
![login-fail](public/results/login-fail.png)

#### 3. Profile
GET `http://localhost:3000/auth/profile`

![profile](public/results/profile.png)

#### 4. logout 
GET `http://localhost:3000/auth/logout`

![logout](public/results/logout.png)

#### check database
![db_sessions_logout](public/results/db_sessions_logout.png)