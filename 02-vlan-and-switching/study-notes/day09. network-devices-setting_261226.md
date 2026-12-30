# 주제: 네트워크 장비 세팅하기

## 🏢 학습 목표
- 8대의 vEOS 스위치에 대한 기본 설정(ZTP 취소, 호스트명, IP) 진행하기
- ping 테스트해서 연결 확인하기

---

## 🏢 학습 순서
### 1. 노드 켜기

- Core 및 Dist 계층에 대한 기본 설정 먼저 진행하였다.
- 해당하는 장비만 선택 - 마우스 우클릭 - `Start selected`
- 장비의 전원이 켜지면 아래 화면과 같이 파란색으로 장비 색깔이 바뀐다.

  <img width="1532" height="1014" alt="image" src="https://github.com/user-attachments/assets/c4b2f180-b33f-455b-88fb-af675454ca9b" />

---

### 2. 기본 설정하기(모든 장비에 적용)
1) 장비를 클릭해 cmd 창으로 들어간다.
2) `admin`으로 로그인 - `zerotouch cancel` - 장비 재부팅 - `admin` 로그인

- (복습) Zerotouch: 장비가 부팅될 때, 설정을 자동으로 받아오기 위해 시도하는 기능. 본 실습시에는 필요하지 않은 기능이므로 끔

---

### 3. Core-Dist 계층 장비 호스트 네임 및 IP 설정
-  각 장비의 cmd 창에 미리 정해둔 호스트 네임과 IP를 할당해준다.
  
**1) 호스트 네임 설정 코드**
  ```
  enable
  conf t
  hostname [호스트 네임]
  ```
**2) Core-Dist 간 IP 설정**
  - Core - Dist 간 연결을 위해 라우팅 링크(/30)를 구성함
  - 두 장비를 1:1로 연결하기 때문에 주소 4개짜리의 작은 네트워크인 `/30`을 할당
  - IP 설정 코드
    ```
    ip routing # 포트를 라우팅 포트로 바꾸고 IP 할당
    interface ethernet1
    no switchport # 특정 포트를 L2 스위치 포트 대신 L3 라우티드 포트로 전환하는 명령
    ip address 10.0.100.1/30
    no shutdown
    end
    write memory
    ```
    > 💡 `ip routing`이나, `no switchport`나 라우티드 포트로 바꾼다는 명령어인데, 둘 중 하나만 쓰면 안되나?
    >  - `ip routing`
    >    - 장비 **전체**의 라우팅 기능을 켜는 기능으로, 전역설정 모드에서 1번만 입력
    >    - 이 명령어가 없으면? 서로 다른 IP끼리 ping 통신은 되지만, 포트에서 포트로 패킷을 넘겨주는 라우팅은 불가
    >    
    >  - `no switchport`
    >    - **포트 하나**를 라우티드 포트로 바꾸는 기능(IP 할당을 위해)으로, interface 안에서 입력
    >    - 이 명령어가 없으면? 포트가 L2 상태라 IP를 줄 수 없음
    >      
    >  - 따라서 두 명령어 모두 사용해야함

**3) (예시) Core-A 스위치에 대한 명령어 코드 입력 결과**
  
  <img width="559" height="339" alt="스크린샷 2026-12-27 012231" src="https://github.com/user-attachments/assets/e4bb5112-a766-462b-95ab-a13176894d36" />

**4) ping 테스트 진행**
  
  <img width="910" height="262" alt="스크린샷 2026-12-27 013158" src="https://github.com/user-attachments/assets/6286f426-f976-43b0-8686-d5f61a1c0ca2" />

---

### 4. Access 계층 장비 호스트네임 설정
- 본 프로젝트는 Access 계층을 L2 스위치로 설계하는 프로젝트 A, L3 스위치로 설정하는 프로젝트 B로 진행된다.
- 이번 버전 A에서 Access는 L2 스위치이므로, MAC 주소를 기반으로 프레임을 전달할 수 있어 IP 없이도 서버 간 통신이 가능하다.
- 다만, SSH 접속을 위한 관리용 IP가 필요하기 때문에, 이는 Day10에서 진행할 예정이다.

1) 호스트 네임 설정 코드(3번과 동일)
  ```
  enable
  conf t
  hostname [호스트 네임]
  ```

---

### 5. 장비 연결 상태 확인하기
- 각 장비에 `show lldp neighbors`를 입력해 연결 확인
- (결과) Core A와 연결된 장비

  <img width="487" height="174" alt="스크린샷 2026-12-27 014834" src="https://github.com/user-attachments/assets/ff8f079a-a54f-4435-a248-59d9f6a52f15" />

- (결과) Dist A와 연결된 장비
  
  <img width="497" height="256" alt="스크린샷 2026-12-27 015043" src="https://github.com/user-attachments/assets/72b62fca-5239-4696-b84b-e49d4cfe40e4" />

- 모든 장비가 미리 정해둔 호스트네임, 포트 번호에 맞게 설정되었음을 확인할 수 있다.
