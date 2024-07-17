# Docker란?
1. 개념
+ 컨테이너: 애플리케이션과 그 종속성을 하나의 패키지로 묶어 어디서든 일관되게 실행할 수 있게 해주는 가상 환경.
+ 도커: 컨테이너를 생성, 배포, 관리할 수 있는 플랫폼.
2. 주요 용어
+ 이미지: 실행할 애플리케이션과 그 환경을 포함하는 읽기 전용 템플릿.
+ 컨테이너: 이미지를 기반으로 생성된 실행 가능한 인스턴스.
+ 도커 허브: 도커 이미지를 저장하고 공유할 수 있는 중앙 저장소.
+ 도커 파일: 도커 이미지를 생성하기 위한 설정 파일.

# 도커 설치
+ Windows 및 macOS
   + 도커 데스크톱 다운로드 및 설치 | [설치페이지](https://www.docker.com/products/docker-desktop/)
   + 설치 후, 도커 데스크톱을 실행

# Linux 환경에서의 설치

```bash
sudo apt-get update
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

# Linux 도커 기본 명령어

+ 도커 버전 확인
```bash
docker -version
```

+ 도커 이미지 검색 및 다운로드
```bash
docker search ubuntu
docker pull ubuntu
```

+ 도커 이미지 목록 확인
```bash
docker images
```

+ 컨테이너 실행
```bash
docker run -it ubuntu /bin/bash
```

+ 실행 중인 컨테이너 목록 확인
```bash
docker ps
```

+ 모든 컨테이너 목록 확인
```bash
docker ps -a
```

+ 컨테이너 중지 및 삭제
```bash
docker stop <container_id>
docker rm <container_id>
```

# 도커 파일 사용
> Dockerfile은 사용자 정의 이미지를 만들기 위한 설정 파일입니다.<br>
> Dockerfile에는 이미지 생성에 필요한 명령어가 포함되어 있습니다.<br>
> <br>
> 도커 파일 작성<br>
> Dockerfile 파일을 생성하고 다음과 같은 내용을 추가합니다.<br>

```Dockerfile
# 베이스 이미지
FROM ubuntu:latest

# 작성자 정보
LABEL maintainer="you@example.com"

# 패키지 업데이트 및 설치
RUN apt-get update && apt-get install -y \
    python3 \
    python3-pip

# 작업 디렉토리 설정
WORKDIR /app

# 필요한 파일 복사
COPY . /app

# 파이썬 종속성 설치
RUN pip3 install -r requirements.txt

# 컨테이너 시작 시 실행할 명령어
CMD ["python3", "app.py"]
```