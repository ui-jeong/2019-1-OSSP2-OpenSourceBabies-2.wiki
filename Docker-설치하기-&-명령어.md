### docker 설치를 위한 파일 설치
```
df -h                                 //메모리 용량 확인
sudo apt install apt-transport-https
sudo apt install ca-certificates
sudo apt install curl                 //crul에서 데이터 받기
sudo apt install software-properties-common
```
### docker 설치를 위한 경로 추가
apt 리스트에 도커를 다운받기 위한 경로가 추가한다.
```
1. ```gpg``` 다운받고 ```apt```리스트에 추가
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
2. 버전에 맞게 다운
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable" 
3.apt 리스트 업데이트
sudo apt update
```
### docker 설치하기
```
apt-cache policy docker-ce
sudo install docker-ce

```
### docker 명령어
- 이미지 ```docker hub```에서 가져오기
```
docker pull 'image'
```
- 서버에 존재하는 이미지 확인하기
```
docker images
```
- container 띄우기
```
docker run 'image'
```
- 컨테이너 run 상태 확인하기
```
docker ps -a
```
- 이미지 삭제하기
```
docker rm 'image'
```

### Dockerfile 만들기
- Dockerfile 생성하기
```
cd /home/ubuntu
mkdir 폴더명
cd 폴더명
sudo vi Dockerfile
```
- build로 이미지 만들기
```
docker build -t 태그이름 .
```
- server - container 간 포트 연결하기
```
docker run -p 80(우리서버):80(컨테이너 포트) 'image name'
```
- AWS EC2 보안그룹에서 포트 열어주기