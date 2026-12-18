# 주제: Arista 스위치 연결하기

## 🏢 학습목표
- EVE-NG에 Arista vEOS 업로드하고 환경 구축하기
- 3-tier 구조 중 Core 계층의 스위치 2대에 대한 ip 설정하고 연결하기

---

## 🏢 학습순서

### 0. Arista 장비 선정이유

- 사전조사를 통해 많은 벤더사 중 데이터센터에서는 Arista를 많이 사용한다는 것을 확인했다.
- Cisco: 사내망 구성 시 많이 사용, 라우터, 보안장비, 무선통신에 강함(추가로, Cisco 이미지는 유료로 자료 확보에 제약이 있음. 무료 서비스가 있으나 EVE-NG에서 사용 불가)
- Arista: 데이터센터 스위칭에 특화됨(추가로, Arista는 계정 가입 후 바로 이미지 다운이 가능해 접근성이 좋다는 장점이 있음)
- 본 실습의 핵심은 특정 벤더 기능이 아니라 데이터센터 네트워크의 구조 차이를 분석하고 문제해결능력을 키우기 위함으로, 멀티벤더가 아닌 싱글벤더로 진행
- 이와 같은 이유로, 본 실습에서는 Arista의 스위치를 활용해 네트워크를 구성하기로 하였다.

---

### 1. Arista vEOS 다운받기
- Arista 로그인 → Support → Software Download
- Arista vEOS: Arista의 운영체제를 VM에서 실행할 수 있게 만든 가상 스위치/라우터 이미지
- 설치 파일명
  - vEOS-lab-4.36.3.2M.qcow2
  - Aboot-veos-serial-8.0.2.iso
 
  - 참고
    - Arista vEOS 페이지에 들어가면 파일 확장자가 다양하다. 각 확장자들을 살펴보면 다음과 같다.

      | 확장자 | 용도 | 설치여부 |
      | -- | -- | -- |
      | `.qcow2` | EVE-NG용 디스크 이미지 | O |
      | `.vmdk` | VMWare용 디스크 이미지(EVE-NG에서 사용하려면 변환 필요) | X |
      | `.iso` | 광학 디스크 이미지 | O |
      | `.swi` | 스위치 sw 업그레이드용 파일 | X |
      | `.md5sum`/ `.sha512sum` | 파일이 온전한지 확인하는 값 | X |
      | `.json` / `.cms.pem` | 메타데이터, 서명 | X |

    - 디스크 이미지 구분(.iso만 이미지 파일인 줄 알았는데, 더 다양한 확장자가 있었음)

      | 구분 | 가상 디스크 이미지 | 광학 디스크 이미지 |
      | -- | -- | -- |
      | 확장자 | `.qcow2`/ `.vmdk` | `.iso` |
      | 원본장치 | 하드디스크, SSD | CD, DVD, Blueray |
      | 기능 | 읽기, 쓰기 | 읽기 |
      | 역할 | 쓰고 지우는 컴퓨터의 저장 공간 | 고정된 설치, 부팅 매체 |
    
---

### 2. EVE-NG용 IP 설정하기
※ MovaXterm에서 원격으로 실습 진행

1. MobaXterm 상단 - Session - SSH
2. Remote host에 EVE-NG IP 입력
3. Specify username 입력
4. OK - 비밀번호 입력 후 접속

#### ⚠️ 트러블슈팅 기록

**[문제 상황]**
- 앞서 2.3. specify username에 eve-ng와 동일한 환경명인 root를 입력해야했는데, 다른 이름을 입력해버렸다.
- 그래서 아래와 같이 access denied라는 오류가 발생했다. 

<img width="473" height="95" alt="스크린샷 2026-12-12 014928" src="https://github.com/user-attachments/assets/a0ef3c03-204f-4977-9dfb-45bcc652724d" />

**[해결 방안]**
- Session - SSH - 작동중인 가상환경 - 오른쪽 마우스 - Rename session 클릭 후, Username을 root로 변경하면 된다.

<img width="382" height="276" alt="스크린샷 2026-12-12 015052" src="https://github.com/user-attachments/assets/4ef5b0be-4879-4095-9514-8372b5bdb67b" />

---

### 3. EVE-NG에 Arista vEOS 이미지 올리기
| 순서 | 명령어 | 설명 |
| -- | -- | -- |
| 1 | mkdir -p /opt/unetlab/addons/qemu/veos-4.36.3.2M | EVE-NG에 vEOS 전용 폴더를 만듦(veos라고 시작해야 인식 가능) |
| 2 | - | 왼쪽 SFTP  창에 1번 경로 입력 후 다운받은 파일 2개 드래그해서 업로드 |
| 3 | cd /opt/unetlab/addons/qemu/veos-4.36.3.2M | 해당 폴더로 이동
| 4 | mv vEOS-lab-4.36.3.2M.qcow2 hda.qcow2 | 디스크 이미지의 이름을 EVE-NG가 인식가능한 이름으로 변경(hda.qcow2: 본체 디스크로, 장비의 OS가 들어있음) |
| 5 | mv Aboot-veos-serial-8.0.2.iso cdrom.iso | 부팅용 파일이름 변경(cdrom.iso: 장비의 부팅 로더) |
| 6 | /opt/unetlab/wrappers/unl_wrapper -a fixpermissions | EVE-NG가 파일을 읽을 수 있도록 권한 설정 |
| 7 | ls -lh | 파일이 제대로 있는지 확인 |

---

### 4. EVE-NG 웹페이지에서 장비(Arista switch) 구성하기

1) EVE-NG 웹 접속
2) Add new lab에서 새 lab 만들기(이름: veos-test로 설정)
3) 빈 캔버스 우클릭 - Add an object - Node
4) 목록에서 Arista vEOS Switch 선택
5) 총 2대의 core 스위치가 필요하므로, 수량: 2개로 설정 후 Save 클릭 (▼ 노드 설정 화면)
   
    <img width="1424" height="1185" alt="스크린샷 2026-12-12 021023" src="https://github.com/user-attachments/assets/b315170f-51fd-4a5d-8b10-42803369e84a" />

7) 두 대의 스위치 연결하기
 
    |<img width="1237" height="710" alt="스크린샷 2026-12-12 021113" src="https://github.com/user-attachments/assets/587f2395-6a79-4d70-ae59-c2aa0aabd5bb" /> | <img width="689" height="397" alt="스크린샷 2026-12-12 021126" src="https://github.com/user-attachments/assets/f9c4f708-a3e4-4880-8478-847dd1309e23" /> |
    |--|--|

8) 각 스위치의 start 버튼을 눌러 실행시키기

   <img width="825" height="407" alt="스크린샷 2026-12-12 021152" src="https://github.com/user-attachments/assets/f741749f-c6ce-4e65-9b40-3f2068a78142" />

#### ⚠️ 트러블슈팅 기록
**[불편 사항]**
- 스위치 cmd 창에서 자꾸 몇초에 한번씩 아래 화면과 같이 로그가 떠서 명령어를 입력하는 데 불편함을 겪었다.
- 원인은 ZTP(Zero Touch Provisioning): 사람의 개입 없이 자동으로 OS 업데이트와 초기 설정을 완료하는 기술
- DHCP 서버를 찾아 필요한 파일을 내려받으려고 계속 시도하느라 해당 로그가 떴던 것이다.

<img width="1700" height="239" alt="스크린샷 2026-12-12 021705" src="https://github.com/user-attachments/assets/a8ae4017-8dba-4fa4-9f31-f1a4378b03e2" />

**[해결 방안]**
- localhost login 하기
- `enable` 입력해 관리자 권한 모드로 들어가기
- `zerotouch cancel` 입력해서 ZTP 로그 안나오게 설정하기(두 대 모두 설정!)

---

### 5. 스위치에 IP 할당하기

각 스위치에 day5에서 설정해두었던 IP를 참고해 IP를 할당한다.

#### 1) 노드 1
```
enable
conf t
hostname veos1
interface ethernet1
no switchport
ip address 10.0.100.1/30
no shutdown
end
```

#### 2) 노드 2
```
enable
conf t
hostname veos2
interface ethernet1
no switchport
ip address 10.0.100.2/30
no shutdown
end
```

### 6. ping 테스트하기

#### 1) 노드 1에서 노드 2와 통신되는지 확인하기
```
show ip interface brief
ping 10.0.100.2
```

▼ **결과(성공)**
<img width="1028" height="384" alt="스크린샷 2026-12-12 022517" src="https://github.com/user-attachments/assets/c0749821-8d81-49d9-8b6d-cf6d6f655a6f" />

#### 2) 노드 2에서 노드 1과 통신되는지 확인하기
위 명령어를 노드2의 cmd에다가 동일하게 입력하면 되는데, 이번엔 brief 없이 `show ip interface`도 입력해보았다.

▼ **결과(성공)**
<img width="981" height="485" alt="스크린샷 2026-12-12 022551" src="https://github.com/user-attachments/assets/3f6f26b1-88b6-4f52-8953-9d8c7523d033" />

<img width="839" height="252" alt="스크린샷 2026-12-12 022605" src="https://github.com/user-attachments/assets/aaa3f448-2ae5-4aa3-9e79-19612581ddcf" />

