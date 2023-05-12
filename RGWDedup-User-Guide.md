# 1. RGWDedup이란 무엇인가?
RGWDedup은 RadosGateway (RGW) 계층에서 접근 가능한 데이터에 대해 중복된 데이터를 선택적으로 제거함으로써 디스크 사용량을 줄일 수 있도록 도와주는 RGW 내부 기능이다.

RGWDedup은 RGW가 저장한 RGW object를 탐색/분석한 후, RADOS layer에 object dedup op를 요청한다.

또한, Scrub과 Visualization 같은 기능들을 지원하여 편리하게 Dedup 기능을 이용할 수 있다.

# 2. 빌드 및 실행
RGWDedup 기능이 포함된 코드는 https://github.com/samsungceph/ceph/tree/release 에서 제공한다. 현재 이 브랜치는 v17.2 Quincy 버전을 base로 하고 있고, 필요가 있을 시 Ceph main 브랜치 코드를 rebase한다.

추가된 RGWDedup 기능을 이용하기 위해서는 Github으로부터 받아 온 Ceph 프로젝트를 빌드하여 컨테이너 이미지를 만든 후, Cephadm을 이용하여 Ceph를 실행하여야 한다.

그러기 위해서는 배포할 Docker 이미지를 저장할 Private Registry(Docker registry v2, harbor, ...)가 필요하고, Ceph가 올라갈 모든 노드에서 해당 Registry로 자유로운 접근이 가능해야 한다.

*notice: samsungceph 공식 이미지 배포에 대한 내용은 아니다. 실제 환경에서는 Ceph upstream에서 빌드된 debian package는 그대로 사용하되, samsungceph 레포지토리로 부터 빌드한 radosgw package만 변경한 컨테이너 이미지를 사용하여야 한다.

## 2.1. Ceph 커스텀 컨테이너 이미지 빌드
