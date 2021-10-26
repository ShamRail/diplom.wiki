### 1. Clone app

```
git clone https://github.com/ShamRail/diplom.git && cd diplom
```
### 2. Pull necessary docker images

```
docker-compose pull
```

### 3. Set up enviroment variables

```bash
export DB_USER=postgres DB_PASSWORD=password ADMIN_LOGIN=admin ADMIN_PASSWORD='$2a$10$qq//P.sGWolwxMJ2gMGjFOpKRGLiZq9E42IOE0GzsQtBB3KicYtG2'
```
<b>Note: </b> ADMIN_PASSWORD is encrypted. So for login it is need to pass admin as login and password.
```bash
export DOCKER_USER=<YOUR_DOCKER_USER>
```
```bash    
export DOCKER_PASSWORD=<YOUR_DOCKER_PASSWORD>
```
```bash    
export HOST=<YOUR_HOST>
```
 - <b>DOCKER_USER and DOCKER_PASSWORD are your credionals from DockerHub</b>
 - <b>HOST is the domain binding to system. On local machine it can be localhost</b>

### 4. Build system

```
docker-compose build
```

### 5. Run system

```
docker-compose --compatibility up -d
```
<b>Note: </b> System is available to use after 45 seconds