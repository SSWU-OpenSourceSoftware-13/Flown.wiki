# **도커 실행 방법**

### 1. 깃허브 pull
- 깃허브 저장소에서 원하는 위치에 내용을 pull 혹은 clone
<br/> <br/> 
# 

### 2. .env 파일 존재 여부 확인
- .env 파일이 없다면 카톡방에 공유된 내용을 기반으로 생성

    이때, DB_HOST와 DB_USER의 내용 변경이 필요함

    `DB_HOST='flown-mysql-1'`

    `DB_USER='root'`
<br/> <br/> 
# 

### 3. 저장 후 docker 실행
- 도커 컴포즈 실행 | `docker-compose up`

- 도커 컴포즈 수정 후 재실행 | `docker-compose up --build --force-recreate -d`
<br/> <br/> 
#

### 4. 확인된 오류와 해결 방안
> [포트 오류](docker: Error response from daemon: Ports are not available: exposing port TCP 0.0.0.0:3306 -> 0.0.0.0:0: listen tcp 0.0.0.0:3306: bind: Only one usage of each socket address (protocol/network address/port) is normally permitted.)

- 기존에 다운 받은 mysql이 3306 포트를 차지하고 있기에 발생하는 오류

- 3306 포트를 차지하고 있는 것을 종료해서 해당 포트를 비워줘야 함
<br/> <br/> 
> Error: Table 'FLOWN.sessions' doesn't exist

- 세션 테이블이 데이터베이스에 존재하지 않아 발생하는 오류
<br/> <br/> 