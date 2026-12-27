# 주제: 네트워크 인터페이스 세팅하기

## 🏢 학습 목표
- 망별로 VLAN을 만들고 네트워크 범위에 따라 access/trunk 모드 설정하기
- 핑 테스트로 연결 확인 및 STP 확인하기
---

## 🏢 학습 순서
- Core-Dist 간 연결은 라우팅되므로 VLAN이 필요하지 않음
- 따라서 이번 실습에서는 Dist 계층과 Access 계층에만 VLAN을 생성함

### 1. VLAN 생성하기
- Dist-A, Dist-B, Access-A~D 총 6대 장비에 VLAN 10/20/30/40을 생성

**① VLAN 설정표**
  
  |VLAN|이름|망|
  |--|--|--|
  |10|MGMT|관리망|
  |20|DEV|개발망|
  |30|OPERATE|운영망|
  |40|STORAGE|스토리지망|

**② VLAN 설정 코드**
  ```
  conf t
  vlan 10
  name MGMT
  vlan 20
  name DEV
  vlan 30
  name OPERATE
  vlan 40
  name STORAGE
  end
  write memory
  ```
  
**③ 결과(Dist-B 설정 결과)**

  <img width="826" height="211" alt="스크린샷 2026-12-27 171005" src="https://github.com/user-attachments/assets/7aeb34d2-a030-4528-94b7-a04f54a70ecb" />

---

### 2. Access-서버 간 access 모드로 포트 설정하기
- Access의 ethernet 3, 4를 access 모드로 설정하고, 해당 망의 VLAN을 지정함(하단 구조도의 빨간 박스 부분에 해당)

  <img width="1134" height="614" alt="image" src="https://github.com/user-attachments/assets/e4d526ab-5562-45de-9a20-3b9f329a43d7" />

**① Access 장비별 VLAN 할당표**
  |장비|VLAN|망|
  |--|--|--|
  |Access-A|10|관리망|
  |Access-B|20|개발망|
  |Access-C|30|운영망|
  |Access-D|40|스토리지망|

**② access 모드 설정 코드**
  ```
  conf t
  interface ethernet3-4
  switchport mode access
  switchport access vlan [VLAN 번호]
  end
  write memory
  show vlan # vlan 할당 결과보기
  ```

**③ 결과(access 모드 적용 전(초록)/후(하늘))**
  - 전: 모든 포트가 기본망에 할당되어 있음
  - 후: Access-C 장비가 속한 운영망(OPERATE, VLAN30)에 Eth3, 4가 할당됨
  
  <img width="913" height="544" alt="image" src="https://github.com/user-attachments/assets/836ea407-01de-4c5b-b06f-4943effcc3ce" />

---

### 3. Dist-Access 간 trunk 모드로 포트 설정하기
- Dist 장비의 ethernet 5~8과 Access 장비의 ethernet 1~2를 Trunk 모드로 설정(하단 구조도의 빨간 박스 부분에 해당)
  
  <img width="1148" height="631" alt="image" src="https://github.com/user-attachments/assets/8f9af7f2-54c5-4d79-8361-6878590fea1e" />

- trunk는 하나의 링크로 여러 VLAN을 통과시키는 역할만 함. VLAN끼리 연결해주는 것은 L3스위치나 라우터가 필요함

**① Dist-Access 간 VLAN 할당표**
  |Dist 포트|Access 포트|허용 VLAN|
  |--|--|--|
  |Eth5|Access-A Eth1/Eth2|10|
  |Eth6|Access-B Eth1/Eth2|10, 20|
  |Eth7|Access-C Eth1/Eth2|10, 30|
  |Eth8|Access-D Eth1/Eth2|10, 40|
  
**②-1 Dist 장비의 eth 5~8 모드 설정 코드**
  ```
  conf t
  interface ethernet5
  switchport mode trunk
  switchport trunk allowed vlan 10
  interface ethernet6
  switchport mode trunk
  switchport trunk allowed vlan 10,20
  interface ethernet7
  switchport mode trunk
  switchport trunk allowed vlan 10,30
  interface ethernet8
  switchport mode trunk
  switchport trunk allowed vlan 10,40
  end
  write memory
  show interfaces trunk # trunk mode 설정 결과보기
  ```

**②-2 Dist 장비의 eth 5~8 모드 설정 코드**
  ```
  conf t
  interface ethernet1-2
  switchport mode trunk
  switchport trunk allowed vlan10
  end
  write memory
  show interfaces trunk # trunk mode 설정 결과보기
  ```

**③-1 결과(Dist-A eth5~8 설정 결과)**

  <img width="604" height="391" alt="image" src="https://github.com/user-attachments/assets/624ba710-3ba9-461d-9b62-0bf79d970616" />

**③-2 결과(Access-A eth1~2 설정 결과)**

  <img width="778" height="497" alt="스크린샷 2026-12-27 173648" src="https://github.com/user-attachments/assets/6649d2c9-b79c-43ad-8036-931c08006cbf" />

---

### 4. 관리용 IP 설정
- L2 스위치는 IP 없이 mac주소 기반으로 프레임을 전달할 수 있지만, SSH 접속 등 관리를 위해 관리용 VLAN10에만 IP를 설정함

**① Dist-Access 간 VLAN 할당표**
  |장비|관리IP|
  |--|--|
  |Dist-A|10.0.10.13/24|
  |Dist-B|10.0.10.14/24|
  |Access-A~D|10.0.10.21~24/24|

**② 관리 IP 설정 코드**
  ```
  interface vlan
  ip address 10.0.10.21/24
  no shutdown
  ```
  
**③ 결과(Dist-A에서 Dist-B, Access-A~D까지 핑 테스트)**

  <img width="944" height="1099" alt="스크린샷 2026-12-27 184013" src="https://github.com/user-attachments/assets/4dcd6f1b-904c-4dba-b2cd-47d924ca0f05" />
  
---

### 5. STP 확인

1) Dist-A가 루트브릿지로 잘 설정되어있는지 확인하기 위해 cmd 창에 `show spanning-tree`를 입력

- **결과**
  - `Root ID` - `Port`가 5번(Access-A 장비)로 되어있음
  - Access 장비가 루트가 되면 트래픽 경로가 비효율적이 됨
  
  <img width="777" height="444" alt="스크린샷 2026-12-27 184034" src="https://github.com/user-attachments/assets/df611b0c-5ba3-4fe0-927c-78347787f2d2" />

2) Dist-A를 루트 브릿지로 변경
   - Priority는 값이 낮을수록 우선. 4096의 배수만 설정 가능(기본값: 32768)
   - Dist-A를 1순위 루트(4096), Dist-B를 2순위 루트(8192)로 지정함
     - Dist-A에 장애가 발생하면 Dist-B가 루트를 이어받음
   - **(1) 결과(변경후, Dist-A)**

     <img width="779" height="508" alt="스크린샷 2026-12-27 184437" src="https://github.com/user-attachments/assets/3f9f08b3-64ed-4c55-ae0b-0d7830d705c2" />
     
   - **(2) 결과(변경후, Dist-B)**

     <img width="859" height="555" alt="스크린샷 2026-12-27 184516" src="https://github.com/user-attachments/assets/fe9c2305-e0da-450e-9193-5ef5beb2a0a6" />

---
## 🏢 배운점
### L2 기반 구조의 한계
- Access-A는 업링크가 2개인데, STP 때문에 1개만 사용하고 나머지는 대기상태임
- 문제점
  - 평소 대역폭의 절반이 사용되지 못함
  - 장애가 나면 STP가 다시 계산해서 경로를 열어주는데, 그 사이 전환하는데 시간이 걸림
- 이 문제를 해결하기 위해 추후 모든 링크를 동시에 쓰는 ECMP를 실습할 예정
