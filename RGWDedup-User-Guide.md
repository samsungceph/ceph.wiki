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
해당 내용은 Ubuntu 22.04를 기준으로 작성되었다. 다른 버전의 Ubuntu(20, 18)도 크게 다르지 않으며, 만약 CentOS에서 컨테이너 이미지를 빌드한다면 [ceph-container](https://github.com/ceph/)를 사용하여야 한다.

### 2.1.1. 빌드 준비
```
git clone https://github.com/samsungceph/ceph
cd ceph
git checkout release
./install-deps.sh
apt install docker.io
```

### 2.1.2. 빌드할 git 디렉토리에서 tag 생성
```
git tag -a v17.2.99
```

### 2.1.3. deb 패키지 빌드
```
./make-debs.sh
```

### 2.1.4. 디렉터리에 빌드 결과물 복사
```
cp -r /tmp/release/Ubuntu/pool/main/c/ceph .
```

### 2.1.5. 디렉터리에 Dockerfile 생성
공식 Ceph image와 다르게 컨테이너 base image를 ubuntu로 사용한다.
Dockerfile
```
# CEPH DAEMON BASE IMAGE
 
FROM ubuntu:jammy
 
ADD ./ceph/ /root/debs
 
ENV I_AM_IN_A_CONTAINER 1
 
# Who is the maintainer ?
LABEL maintainer=""
 
# Is a ceph container ?
LABEL ceph="True"
 
# What is the actual release ? If not defined, this equals the git branch name
LABEL RELEASE="main"
 
# What was the url of the git repository
LABEL GIT_REPO="https://github.com/canonical/ceph-container.git"
 
# What was the git branch used to build this container
LABEL GIT_BRANCH="main"
 
# What was the commit ID of the current HEAD
ARG GIT_COMMIT=unspecified
LABEL git_commit=$GIT_COMMIT
 
# Was the repository clean when building ?
LABEL GIT_CLEAN="True"
 
# What CEPH_POINT_RELEASE has been used ?
LABEL CEPH_POINT_RELEASE="-17.2.0"
 
ENV CEPH_VERSION quincy
ENV CEPH_POINT_RELEASE "-17.2.0"
ENV CEPH_DEVEL false
ENV CEPH_REF quincy
ENV OSD_FLAVOR default
 
# Additional custom .deb repo
ARG CUSTOM_APT_REPO=""
 
 
#======================================================
# Install ceph and dependencies, and clean up
#======================================================
 
RUN DEBIAN_FRONTEND=noninteractive apt-get update && \
DEBIAN_FRONTEND=noninteractive apt-get install -yy --force-yes --no-install-recommends \
gnupg curl apt-transport-https ca-certificates
 
# Optionally inject custom apt repo
RUN if [ -n "${CUSTOM_APT_REPO}" ] ; then \
      DEBIAN_FRONTEND=noninteractive apt-get install -yy --no-install-recommends gpg-agent software-properties-common ; \
      DEBIAN_FRONTEND=noninteractive add-apt-repository -y "${CUSTOM_APT_REPO}" ; \
    fi
 
# Escape char after immediately after RUN allows comment in first line
RUN \
    # Install all components for the image, whether from packages or web downloads.
    # Typical workflow: add new repos; refresh repos; install packages; package-manager clean;
    #   download and install packages from web, cleaning any files as you go.
    # Installs should support install of ganesha for luminous
    # add the necessary repos
    echo "" > /etc/apt/sources.list && \
    echo "deb http://archive.ubuntu.com/ubuntu/ jammy-backports main" \
      >> /etc/apt/sources.list.d/erp.list && \
    echo "deb http://archive.ubuntu.com/ubuntu/ jammy main universe multiverse" \
      >> /etc/apt/sources.list.d/jammy.list && \
    echo "deb http://archive.ubuntu.com/ubuntu/ jammy-updates main universe multiverse" \
      >> /etc/apt/sources.list.d/jammy.list && \
    DEBIAN_FRONTEND=noninteractive apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -yy --force-yes /root/debs/*.deb && \
    DEBIAN_FRONTEND=noninteractive apt-get install -yy --force-yes --no-install-recommends \
       \
        vim bash-completion wget curl nmap \
        ca-certificates \
        e2fsprogs \
        ceph-common  \
        ceph-mon  \
        ceph-osd \
        ceph-mds \
        rbd-mirror  \
        ceph-mgr \
ceph-mgr-cephadm \
ceph-mgr-dashboard \
ceph-mgr-diskprediction-local \
ceph-mgr-k8sevents \
ceph-mgr-rook\
        ceph-grafana-dashboards \
        kmod \
        lvm2 \
        gdisk \
        smartmontools \
        nvme-cli \
        radosgw \
        nfs-ganesha nfs-ganesha-ceph \
        ceph-iscsi targetcli-fb \
        attr \
ceph-fuse \
rbd-nbd \
cephfs-mirror \
         && \
    # Clean container, starting with record of current size (strip / from end)
    INITIAL_SIZE="$(bash -c 'sz="$(du -sm --exclude=/proc /)" ; echo "${sz%*/}"')" && \
    #
    #
    # Perform any final cleanup actions like package manager cleaning, etc.
    echo 'Postinstall cleanup' && \
    #  ( echo "apt clean" && DEBIAN_FRONTEND=noninteractive apt-get clean && \
    #   echo "apt autoclean" && DEBIAN_FRONTEND=noninteractive apt-get autoclean ) || \
    #   ( retval=$? && cat /var/log/apt/history.log && exit $retval ) && \
    # echo 'remove unneeded apt, deb, dpkg data' && \
    #   rm -rf /var/lib/apt/lists/* \
    #          /var/cache/debconf/* \
    #          /var/log/apt/ \
    #          /var/log/dpkg.log \
    #          /tmp/* && \
    # /bin/true && \
    # Tweak some configuration files on the container system
    # disable sync with udev since the container can not contact udev
sed -i -e 's/udev_rules = 1/udev_rules = 0/' -e 's/udev_sync = 1/udev_sync = 0/' -e 's/obtain_device_list_from_udev = 1/obtain_device_list_from_udev = 0/' /etc/lvm/lvm.conf && \
# validate the sed command worked as expected
grep -sqo "udev_sync = 0" /etc/lvm/lvm.conf && \
grep -sqo "udev_rules = 0" /etc/lvm/lvm.conf && \
grep -sqo "obtain_device_list_from_udev = 0" /etc/lvm/lvm.conf && \
mkdir -p /var/run/ceph /var/run/ganesha && \
    # Clean common files like /tmp, /var/lib, etc.
    rm -rf \
        /etc/{selinux,systemd,udev} \
        /lib/{lsb,udev} \
        /tmp/* \
        /usr/lib{,64}/{locale,systemd,udev,dracut} \
        /usr/share/{doc,info,locale,man} \
        /var/log/* \
        /var/tmp/* && \
    find  / -xdev -name "*.pyc" -o -name "*.pyo" -exec rm -f {} \; && \
    # ceph-dencoder is only used for debugging, compressing it saves 10MB
    # If needed it will be decompressed
    # TODO: Is ceph-dencoder safe to remove as rook was trying to do?
    # rm -f /usr/bin/ceph-dencoder && \
    if [ -f /usr/bin/ceph-dencoder ]; then gzip -9 /usr/bin/ceph-dencoder; fi && \
    # TODO: What other ceph stuff needs removed/stripped/zipped here?
    # Photoshop files inside a container ?
    rm -f /usr/lib/ceph/mgr/dashboard/static/AdminLTE-*/plugins/datatables/extensions/TableTools/images/psd/* && \
    # Some logfiles are not empty, there is no need to keep them
    find /var/log/ -type f -exec truncate -s 0 {} \; && \
    #
    #
    # Report size savings (strip / from end)
    FINAL_SIZE="$(bash -c 'sz="$(du -sm --exclude=/proc /)" ; echo "${sz%*/}"')" && \
    REMOVED_SIZE=$((INITIAL_SIZE - FINAL_SIZE)) && \
    echo "Cleaning process removed ${REMOVED_SIZE}MB" && \
    echo "Dropped container size from ${INITIAL_SIZE}MB to ${FINAL_SIZE}MB" && \
    #
    # Verify that the packages installed haven't been accidentally cleaned
    apt-cache show \
        ca-certificates \
        e2fsprogs \
        ceph-common  \
        ceph-mon  \
        ceph-osd \
        ceph-mds \
        rbd-mirror  \
        ceph-mgr \
ceph-mgr-cephadm \
ceph-mgr-dashboard \
ceph-mgr-diskprediction-local \
ceph-mgr-k8sevents \
ceph-mgr-rook\
        ceph-grafana-dashboards \
        kmod \
        lvm2 \
        gdisk \
        smartmontools \
        nvme-cli \
        radosgw \
        nfs-ganesha nfs-ganesha-ceph \
        ceph-iscsi targetcli-fb \
        attr \
ceph-fuse \
rbd-nbd \
         && echo 'Packages verified successfully'
 
#======================================================
# Install ceph and dependencies, and clean up
#======================================================
 
 
# Escape char after immediately after RUN allows comment in first line
RUN \
    # Install all components for the image, whether from packages or web downloads.
    # Typical workflow: add new repos; refresh repos; install packages; package-manager clean;
    #   download and install packages from web, cleaning any files as you go.
    echo 'Install packages' && \
      DEBIAN_FRONTEND=noninteractive apt-get update && \
      DEBIAN_FRONTEND=noninteractive apt-get install -y \
        wget unzip uuid-runtime python-setuptools udev dmsetup ceph-volume python3-asyncssh python3-natsort && \
      apt-get install -y  --no-install-recommends --force-yes \
          sharutils \
          lsof \
           \
           \
          etcd-client \
          s3cmd
```