# 웹서비스설계 한국어 분반 · 13주차 Docker 실습

## 1. 프로젝트 개요와 파일

Nginx로 HTML 페이지를 제공하며 이미지와 컨테이너, 포트 연결,
컨테이너별 파일 격리, 재시작과 재생성, v1/v2 변경을 비교하는 실습이다.

- `Dockerfile`: nginx:1.28-alpine을 기반으로 index.html을 이미지에 복사한다.
- `.dockerignore`: 빌드에 필요한 Dockerfile과 index.html만 포함한다.
- `index.html`: 제공할 웹페이지. 현재 제출 소스는 v2이다.
- `README.md`: 실행 방법과 v1/v2 변경 기록.

## 2. 실행 환경과 포트

Docker Desktop 또는 Docker Engine을 실행하고 Linux 컨테이너를 사용한다.
모든 명령은 이 README와 Dockerfile이 있는 폴더에서 실행한다.
처음 기본 이미지를 받을 때는 인터넷 연결이 필요하다.

준비 확인:

```bash
docker version
ls -a
```

`docker version`에 Client와 Server가 모두 표시되어야 한다.

| 구분 | 컨테이너 이름 | 이미지 | 호스트 주소·포트 | 컨테이너 포트 |
| --- | --- | --- | --- | --- |
| A | `wsd13ko-a` | `wsd13ko:v1` | `127.0.0.1:18381` | 80 |
| B | `wsd13ko-b` | `wsd13ko:v1` | `127.0.0.1:18382` | 80 |
| v2 | `wsd13ko-v2` | `wsd13ko:v2` | `127.0.0.1:18383` | 80 |

18381~18383은 호스트 포트이고 80은 컨테이너 내부의 Nginx 포트이다.
볼륨이나 바인드 마운트는 사용하지 않는다.

## 3. 현재 제출 소스(v2) 실행 방법

```bash
docker pull nginx:1.28-alpine
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

브라우저 접속 주소: http://127.0.0.1:18383
표시 문구: Release v2 is online.

같은 이름의 컨테이너가 있으면 새로 만들 수 없으므로 먼저 다음으로 확인한다.

```bash
docker ps -a --filter name=wsd13ko-
```

포트가 사용 중이면 호스트 포트만 변경하고 접속 주소도 같이 바꾼다.
Dockerfile의 파일명에는 확장자를 붙이지 않는다.

## 4. v1/v2 변경 기록

- 변경 파일: index.html
- 변경 위치: main 요소 안의 h1 문구
- 변경 전(v1): `<h1>Release v1 is online.</h1>`
- 변경 후(v2): `<h1>Release v2 is online.</h1>`

Dockerfile과 포트 80을 사용하는 Nginx 구성은 동일하다.

실습에서 확인한 이미지 ID(축약):

- wsd13ko:v1: 088c4b8eb439
- wsd13ko:v2: b8e5c2146494

다른 환경에서 다시 빌드하면 이미지 ID가 달라질 수 있다.

## 5. v1부터 v2까지 재현하는 순서

아래 과정은 해당 실습 컨테이너 이름이 사용되지 않는 상태에서 시작한다.
기존 실습 증거가 있다면 보관한 뒤 필요한 실습 자원만 정리한다.

### 1. index.html의 h1 문구를 Release v1 is online.으로 바꾸고 저장한다.

```bash
docker build -t wsd13ko:v1 .
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
docker run -d --name wsd13ko-b -p 127.0.0.1:18382:80 wsd13ko:v1
```

A: http://127.0.0.1:18381
B: http://127.0.0.1:18382
두 주소에서 v1 문구를 확인한다.

### 2. index.html의 h1 문구를 Release v2 is online.으로 바꾸고 저장한다.

빌드하기 전에 A를 새로고침하여 여전히 v1인지 확인한다.

### 3. 새 이미지를 빌드하고 새 컨테이너를 실행한다.

```bash
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
docker image ls wsd13ko
docker ps --filter name=wsd13ko-
```

A의 18381에서는 v1, 새 컨테이너의 18383에서는 v2가 표시된다.
COPY는 빌드 시점의 파일을 이미지에 넣는다. 로컬 파일을 수정하거나
새 이미지를 빌드해도 기존 A의 이미지와 파일은 자동으로 교체되지 않는다.
현재 소스를 곧바로 v1 태그로 빌드하면 내용은 v2이므로,
v1을 재현하려면 반드시 (1)의 문구 변경을 먼저 해야 한다.

## 6. 요청 로그와 파일 격리 확인

브라우저에서 아래 두 주소를 열고 각각 새로고침한다.
http://127.0.0.1:18381/?visit=1
http://127.0.0.1:18381/?visit=2

```bash
docker logs --tail 30 wsd13ko-a
docker port wsd13ko-a
```

A와 B가 실행 중일 때 파일 격리를 확인한다.

```bash
docker inspect --format "{{.Name}} {{.Id}} {{.Image}}" wsd13ko-a wsd13ko-b
docker exec wsd13ko-a sh -c "echo made-in-A > /tmp/note.txt"
docker exec wsd13ko-a cat /tmp/note.txt
docker exec wsd13ko-b cat /tmp/note.txt
```

A에서는 made-in-A, B에서는 파일 없음 오류가 나오는 것이 정상이다.
각 컨테이너의 쓰기 계층은 독립적이다. 재시작하면 이 파일이 유지되지만,
해당 컨테이너를 삭제하고 이미지에서 새로 생성하면 이 파일은 없다.
이 설명은 별도 볼륨이나 바인드 마운트를 연결하지 않은 실습 조건에 해당한다.

## 7. 실습 자원 정리

필요한 명령 출력과 캡처를 저장한 뒤 실습 자원만 정리한다.
아래 명령은 세 컨테이너와 두 이미지 태그가 모두 있는 경우의 예시이다.
일부만 만들었다면 목록을 확인하여 실제로 만든 실습 자원만 지정한다.

```bash
docker stop wsd13ko-a wsd13ko-b wsd13ko-v2
docker rm wsd13ko-a wsd13ko-b wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
docker ps -a --filter name=wsd13ko-
docker image ls wsd13ko
```

정리 후에도 로컬 소스와 README, 보고서, 캡처 파일은 남는다.
기본 nginx:1.28-alpine 이미지도 위 정리 명령의 삭제 대상이 아니다.
