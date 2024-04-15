## 1. CI CD 아키텍처
<img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/f5606201-1f2b-4324-9835-238caecea25c>

## 1.1.1 Docker를 선택한 이유

* 개발을 하다보면 개발 환경이 달라 문제가 생기는 경우가 있을 수 있다. 또한 한 사람이라도 노트북과 데스크탑 둘 다 사용하는 경우 컴퓨터 두 대가 모두 동일한 환경을 100% 가진다는 보장은 없다. 이런 문제를 먼저 방지하기 위해 도커 이미지를 올리고 다운로드하여 사용하면 개발 환경을 통일 할 수 있다.
* 도커 컨테이너는 호스트 시스템의 리소스를 공유하지만, 각 컨테이너는 격리된 프로세스로 실행되는데, 이는 한 컨테이너의 프로세스가 다른 컨테이너에 영향을 미치지 않도록 보장하여 문제 없이 프로그램이 실행할 수 있다.

## 1.1.2 Jenkins를 선택한 이유
* 프로젝트를 진행하면서 배포할 때는 대부분의 작업이 끝나고 마지막 시기에 하는 경우가 대부분 일 것입니다. 하지만 이 때 배포 뿐만 아니라 다른 곳에서 버그와 같은 문제가 발생할 경우 다시 배포 작업을 해야한다는 문제와 함께 시간이 많지 않을 때가 많았습니다. 이번 뿐만 아니라 앞으로의 배포에 드는 시간 등 트레이드 오프를 생각해봤을 때 자동화 환경을 구축하는게 더 좋다고 판단하였고, 자동화 환경을 구축하게 되었습니다.
* 대표적인 ci / cd 툴이 jenkins와 git action이 존재 했는데, git action에는 무료 범위의 제한이 존재한다는 단점이 있으며, jenkins는 유연하게 파이프라인을 구축할 수 있고, 참고 자료가 많다는 장점이 있다는 것을 알게 되었습니다. 이러한 장, 단점을 가지고 회의 결과 jenkins가 적합하다고 판단되어 사용하게 되었습니다.

## 1.1.3 Kubernetes를 선택한 이유
* 우리 프로젝트의 경우에는 모놀로식 아키텍처지만 백엔드 이미지 2개, 프론트 이미지 2개, DB 이미지 1개 이렇게 총 5개의 이미지를 관리했어야 했습니다. 이미지의 수가 증가하면서 한 번에 관리할 수 있는 툴의 필요성을 느끼게 되었으며, 오케스트레이션 툴인 k8s를 사용하게 되었습니다.

K8S의 장점은 다음과 같습니다.
1. 자동화된 관리: 도커 오케스트레이션 도구는 컨테이너의 배포, 관리 및 확장을 자동화하여, 수동 작업의 필요성을 크게 줄여주며, 이는 시간과 리소스를 절약할 수 있게 해줍니다.
2. 확장성: 오케스트레이션 도구를 사용하면 컨테이너를 쉽게 스케일 아웃할 수 있습니다. 예를 들어, 트래픽이 증가할 때 자동으로 컨테이너의 수를 늘릴 수 있으며, 필요하지 않을 때는 줄일 수 있다는 장점이 있습니다.
3. 부하 분산: 여러 컨테이너와 서버에 걸쳐 트래픽과 부하를 자동으로 분산시키는 기능을 제공함. 이는 서비스의 가용성과 성능을 향상시킬 수 있습니다.
4. 서비스 발견과 네트워킹: 오케스트레이션 도구는 컨테이너 간의 네트워킹과 서비스 발견을 관리함. 각 컨테이너가 필요한 리소스와 서비스를 찾아서 소통할 수 있도록 지원합니다.
5. 상태 관리와 자가 치유: 시스템이 정의한 상태를 유지하도록 설정할 수 있으며, 문제가 발생했을 때 오케스트레이션 도구가 자동으로 문제를 해결하려고 시도하려 사용자 없이도 재시작 할 수 있습니다.


1.2. CI/CD 기술 스택
- Jenkins : CI/CD 도구
- Junit5 : 백엔드 테스트 프레임워크
- Jest : 프론트엔드 테스트 프레임워크
- Slack : 모니터링 도구
- Docker : CD를 위한 이미지 생성 및 푸시 도구
- Kubernetes : 자동 배포, 오토 스케일링을 위한 도구

1.3 이번 프로젝트에서 선택한 배포 방식 - Rolling Update
* 무중단 배포의 종류로는 Rolling Update, Blue-Green, Canary 배포가 있다. 
* 3가지 방법 중에서 Rolling Update를 선택하였는데, 이 배포 방식에 대해 먼저 설명하자면 V1파드가 존재할 때 V2 파드를 하나 늘리고 V1 파드를 하나 줄이고 이를 반복하여 버전을 구버전에서 신버전으로 점진적으로 교체하는 방법이다.
*  Rolling Update는 서비스의 지속성을 보장하면서도 새로운 기능을 제공할 수 있다는 점과 다른 방법들에 비해 자원을 적게 소비하면서도 무중단으로 서비스를 제공할 수 있다는 장점으로 인해 선택하게 되었다. 

 <img src=https://github.com/beyond-sw-camp/be02-fin-BuildUp-KMS/assets/58664027/2d515d99-59a9-42eb-8b04-f56f1a8548fd>

* 하지만 다른 배포 방식인 Blue-Green 배포는 한 번에 버전을 교체하기 때문에 리소스를 많이 필요로 하여 우리에게 적합한 방식이 아니었다.
 * Canary 배포 역시 새로운 버전을 일부 사용자에게 테스트하면서 점진적으로 서비스를 업데이트하기 때문에 두 버전이 동시에 존재해야 하고 Blue-Green과 같이 많은 리소스를 필요로 하기에 우리에게 적합한 배포방식이 아니었습니다.
1.5 ReadinessProbe 사용 이유
* 우리 서비스는 안정적인 무중단 서비스를 제공하기 위한 검증이 필요했습니다. 만약 앞으로 배포될 Pod가 문제가 있다면 배포되더라도 서비스 장애를 일으킬 수 있기 때문입니다. 
* 이러한 잠재적 문제를 방지하기 위해 ReadinessProbe를 사용하기로 했습니다.
* ReadinessProbe는 다음에 배포될 Pod가 아직 요청받을 준비가 되지 않았다면 Kubernetes에게 다른 Pod로 요청을 보낼 수 있도록 도와주는 역할을 합니다. 
* 이를 통해 아직 요청을 처리할 준비가 되지 않은 Pod가 배포되는 것을 막을 수 있으며 우리 서비스는 안정적인 무중단 서비스 제공을 위하여 ReadinessProbe를 사용하게 되었습니다.


## 2. 프론트 엔드
### 2.1. 프론트 엔드 CI 과정
1) 코드 push 후 웹 훅 전송

<img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/d1d5684b-e644-4fa0-9424-a5f75c6b1b16> 

-	github에서 backend code를 push하여 젠킨스에 webhook이 전달되었을 경우 다음과 같이 신호에 체크 박스가 돌면서 신호가 가는 모습을 볼 수 있다.
2) github으로부터 git clone
 
<img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/9511d114-cbfc-4228-b653-5ccebba76f54>



3) 패키지 설치
<img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/7688e4b7-b90a-42d6-82d0-719f93ed2017>

4) 이전에 실행으로 생성된 파일 제거
<img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/d09ac7f7-76ac-497d-b99c-2f1d49d8dbf2> 

5) 테스트 실행
 <img src= https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/a0651fa5-baad-417a-808c-63ac62bb7c8d>

5-1) 테스트 실패
 <img src= https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/d2a74954-ff19-486c-b999-24d4751703b6>
- 테스트에 실패할 경우 실패했다는 알림이 slack을 통해 온다.

5-2) 테스트 성공
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/884b8bbc-54d9-4b94-982b-85274a5b259c>
-	테스트에 성공할 경우 slack을 통해 알림이 오게 된다.

5) 젠킨스에서 빌드 수행
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/159f090a-13ee-42ab-8c41-b3c7ba0a604b>
- web hook이 발생하면서 git으로부터 코드를 git clone을 한 뒤 test에 통과하게 된다면 frontend package로 빌드되는 모습이다.

5-1) 빌드 실패했을 때
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/e4467cc8-df0f-4af4-8b69-8289380db0be>
-	빌드에 실패할 경우 다음과 같이 빌드에 실패했다고 slack알림으로 오게 된다.

5-2) 빌드 성공했을 때
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/e0a1457b-a3d5-4e3f-a245-63d2abee8e46>
-	빌드에 성공할 경우 slack을 통해 알림이 오게 된다.

6) tar 아카이브 생성 및 상위 디렉토리로 이동
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/b53a5849-0e39-416d-96f0-76200e8fbae1>

### 2.2. 프론트 엔드 CD 과정
1) 도커 이미지 build 및 push
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/5ad5c047-aeab-4b35-9361-d473f4450f6d>
- 환경 변수로 도커 id, password를 받아와서 최신의 이미지를 빌드 후 푸시한다.
<img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/566de9c0-72d9-4b5a-808c-a8587d9219f8>
 
* 이미지가 빌드 될 때 다음과 같은 과정을 거친다.
1) FROM – nginx 최신 이미지가 베이스가 되도록한다.
2) ADD – 필요한 css, js, icon, img, html, conf 파일을 가져온다.
3) RUN – rm -rf 명령어를 실행하여 기본으로 주어지는 설정을 없앤다.
4) CMD – 컨테이너가 시작될 때 nginx가 백그라운드로 실행되도록 한다.

2) 새로운 이미지로 K8S에 배포 업데이트
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/d344f4ec-32f5-48f0-953a-a7bd7e2c4f09>
-	새로운 이미지를 동적으로 yml에 업데이트한 뒤 apply 명령어를 통해 k8s 클러스터에 적용한다. 

## 3. 백 엔드
### 3.1. 백 엔드 CI 과정
1) 코드 push 후 웹 훅 전송
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/7f96430d-5b3f-4a8a-ade3-4964e0132a7c>
- push를 통해 webhook이 전달되면서 체크박스가 돌고 있는 모습을 볼 수 있다.
2) github 로부터 git clone 
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/9360597b-3381-43b6-9d69-a306ba1c4b41>
- 해당 레포지토리의 dev브렌치의 코드를 jenkins로 가져온다.



3) 젠킨스에서 테스트 실행
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/6423465a-45e0-491c-9ff2-4818a549aefd>
테스트를 위 명령어로 수행할 수 있고, 아래와 같이 성공 또는 실패할 경우 slack을 통해 알림이 오게 된다.
3-1) 테스트 실패
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/fb875e79-ea6e-48aa-8587-a1c143befb0d>

3-2) 테스트 성공
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/e980e123-e0ff-4b50-b91d-2d46adc4b14e>

4) 젠킨스에서 빌드 수행
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/84c9edf1-f3b7-4c20-978e-74e095a7cf8b>
- build명령어를 통해 bulid가 되며 성공과 실패할 때 slack을 통해 알림이 오는 모습을 아래에서 확인할 수 있다.
4-1) 빌드 실패했을 때
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/75fe42ce-4d9a-4978-8dc3-0cadaffa87fd>

4-2) 빌드 성공했을 때
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/f408d350-a3e6-46fb-95f8-168d807ee672>

### 3.2. 백 엔드 CD 과정
1) 도커 이미지 생성
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/b1588ef8-2c14-42ea-ae39-b4c98578d175>
- docker id 및 password를 환경변수로 받아서 최신 이미지를 빌드 후 푸시한다.
 <img srchttps://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/7cf7289b-96de-4c53-aa01-51dd28b7bccb>
* 이미지가 빌드 될 때 다음과 같은 과정을 거친다.
- FROM – openjdk 11 버전을 기반으로 실행된다.
- ADD – target에 있는 jar파일을 추가한다.
- CMD – 컨테이너가 실행될 때 jar파일이 실행되도록한다.
2) 새로운 이미지로 K8S에 배포 업데이트
 <img src=https://github.com/beyond-sw-camp/be02-fin-CuStard-CRM/assets/58664027/50b150b1-b222-4df6-bd62-2f6455faec7e>
- 새로운 이미지를 동적으로 yml에 업데이트한 뒤 apply 명령어를 통해 k8s 클러스터에 적용한다. 


