# TIP

## postgresql

### db 내역 로컬에 저장하기
```
$ docker volume create pgdb # 데이터를 저장할 볼륨을 생성한다. 
pgdb

$ docker run -p 5432:5432 --name postgres -e POSTGRES_PASSWORD=1q2w3e4r -d -v pgdb:/var/lib/postgresql/data postgres
```

### 아디, 비번 DB가 다를 경우
```
docker run -it -d -e POSTGRES_DB=db이름 -e POSTGRES_USER=유저또는 아이디 -e POSTGRES_PASSWORD=비번
```
