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
# 베이스 이미지로 OpenJDK 사용
FROM openjdk:8-jdk-alpine

# 작업 디렉토리 설정
WORKDIR /app

# JAR 파일을 컨테이너에 복사
COPY build/libs/*.jar app.jar

# 애플리케이션 실행
ENTRYPOINT ["java", "-jar", "app.jar"]
```

# Gradle을 사용하여 JAR 파일 빌드
```bash
./gradlew build
```

# Docker 이미지 빌드
```bash
docker build -t my-java-app .
```

# Docker 컨테이너 실행
```bash
docker run -it --rm my-java-app
```

# Docker Compose
> Docker Compose는 여러 컨테이너를 정의하고 한 번에 실행할 수 있게 해주는 도구입니다. <br>
> Compose 파일은 docker-compose.yml이라는 이름의 YAML 파일로 정의됩니다.

```yaml
version: '3'
services:
  web:
    image: nginx
    ports:
      - "80:80"
  db:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: example
```

+ Docker Compose 명령어
   + docker-compose up: 모든 서비스 시작
   + docker-compose down: 모든 서비스 중지 및 네트워크 제거

# 네트워킹
> Docker는 컨테이너 간의 통신을 위해 네트워크를 설정할 수 있습니다. <br>
> 기본적으로 Docker는 브리지 네트워크를 사용합니다.

+ 사용자 정의 네트워크 생성
```bash
docker network create my-network
```

+ 네트워크에 컨테이너 연결
```bash
docker run -d --name my-container --network my-network nginx
```

# 데이터 관리

### 볼륨 사용
> 볼륨은 컨테이너가 종료되더라도 데이터를 유지할 수 있게 합니다.

```bash
docker volume create my-volume
docker run -d --name my-container -v my-volume:/data nginx
```

### 바인드 마운트 사용
> 호스트 시스템의 디렉토리를 컨테이너에 마운트합니다.

```bash
docker run -d --name my-container -v /host/data:/data nginx
```

# Docker Swarm
> Docker Swarm은 Docker 컨테이너의 클러스터링과 오케스트레이션을 위한 도구입니다. <br>
> Swarm 모드는 여러 Docker 엔진을 하나의 클러스터로 결합하여 서비스로 관리할 수 있게 합니다.

+ Swarm 초기화
```bash
docker swarm init
```

+ 서비스 생성
```bash
docker service create --name my-service -p 80:80 nginx
```

+ 서비스 목록 보기
```bash
docker service ls
```

# Kubernetes
> Kubernetes는 컨테이너화된 애플리케이션의 배포, 확장 및 운영을 자동화하는 오픈소스 시스템입니다. <br>
> Docker는 Kubernetes와 함께 사용할 수 있습니다.

### Minikube 설치 및 시작
> Minikube는 로컬 Kubernetes 클러스터를 시작할 수 있게 해주는 도구입니다.

```bash
minikube start
```

### Kubernetes 매니페스트 파일
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
  - name: my-container
    image: nginx
```

### Kubernetes 명령어
+ kubectl apply -f pod.yaml: Pod 생성
+ kubectl get pods: Pod 목록 보기

# 모니터링 및 로깅

+ Docker 로그 보기
```bash
docker logs [컨테이너 ID]
```

+ 외부 모니터링 도구
   + Prometheus, Grafana 등의 도구를 사용하여 컨테이너의 성능을 모니터링하고, 로그를 수집할 수 있습니다.

# 지속적인 학습을 위한 참고 사이트

+ Docker 공식 문서 | [Docker Docs](https://docs.docker.com/)
+ Docker Labs: Docker 실습 환경 제공 | [Docker Labs](https://www.docker.com/play-with-docker/)

---
+ 작성자 : 주순태
