# 주제: 서버 IP 설정 및 서버 간 연결 확인하기

## 🏢 학습목표
- 서버(VPCS) 8대에 IP를 설정하고 같은 VLAN 안에서 통신 확인하기
- Dist 장비에 VLAN별 SVI(게이트웨이 IP)를 만들어 VLAN 간 통신 확인하기
- 연결 확인 및 패킷이 지나가는 경로 확인하기

---
##  🏢학습순서

### 0. 기본설정
- 원래 게이트웨이는 VIP(.1)인데, 이를 위해서는 게이트웨이 이중화(VRRP)를 설정해야함
- 우선 임시로 Dist-A의 SVI IP(.2)를 사용함
- 관리망은 다른 망과 통신하지 않으므로, 게이트웨이를 설정하지 않음

---

### 1. 서버(VPCS) IP 설정하기
- 미리 정해둔 IP 주소를 각 서버에 할당

(1) 명령어(각 서버의 CLI에 입력)

    ```
    ip [ip 주소]/[서브넷] [게이트웨이]
    set pcname Dev-Server1   # 쉽게 알아보기 위해 호스트네임을 서버명으로 변경
    show ip                  # IP가 잘 할당됐는지 확인
    save                     # 저장(저장하지 않고 서버를 껐다켜면 변경사항이 적용되지X)
    ```

(2) ping 테스트하기
  - 같은 망 서버끼리 ping 테스트
  - 결과, 모두 통신 성공
  - (예시) MGMT-Server1에서 2로 ping
  <img width="674" height="206" alt="스크린샷 2026-12-30 002237" src="https://github.com/user-attachments/assets/0edd99ee-b44f-4bca-b5fe-d7acfcdee411" />

---

### 2. Dist SVI 설정
- SVI: VLAN을 대표하는 가상의 L3 인터페이스. 현재 실습에서 서버가 게이트웨이르 쓰는 IP가 여기에 해당
- 서로 다른 망과 통신을 위해 설정하는 라우팅은 day9에서 설정 완료. 오늘 진행할 필요X

(1) 명령어(Dist A, B의 CLI에 입력)

    ```
    en
    conf t
    int vlan [번호]
    ip add [SVI 주소]/[서브넷]  # 필요한 VLAN 수만큼 반복
    no shutdown
    end
    write memory
    ```

(2) ping 테스트하기
- 서로 다른 망 서버끼리 ping 테스트
- 결과, 모두 성공
- (예시) 개발망에서 게이트웨이/운영망/스토리지망 서버까지 ping

  <img width="849" height="589" alt="스크린샷 2026-12-30 003156" src="https://github.com/user-attachments/assets/a7080fbe-6016-4ac3-b4be-e8a59f47cdd4" />

  - 첫 번째(개발망 to 게이트웨이)는 ttl이 64인데, 두 번째(개발망 to 운영망)와 세 번째(개발망 to 스토리지망)은 ttl이 63이다.
  - 이는 망에서 다른 망까지 가는데 게이트웨이를 한 번 더 거치기 때문에 카운트가 줄어든 것이다.

  - 마지막 trace 부분을 보면 access 장비가 기록되지 않았는데, 그 이유는 access(L2 Switch)는 IP가 아닌 MAC 주소 기반으로 패킷을 전달하기 때문이다.

- (예시2) MGMT-Server에서 Dev-Server로 ping
  - 관리망은 다른 망과 통신하지 않아 게이트웨이를 설정하지 않았기 때문에 당연히 통신이 되지 않음
  
  <img width="344" height="115" alt="스크린샷 2026-12-30 003157" src="https://github.com/user-attachments/assets/dec058a1-b715-4df2-8c36-480c3bbb255f" />

---
### 3. (정리) 패킷이 이동하는 과정
- Dev-Server1에서 Operate-Server1로 패킷이 이동하는 과정을 살펴보자(하단 그림의 빨간선 참고)

<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/7b55cb0f-4b41-4103-99c6-03935956d376" />

1) Dev-Server1(VLAN20)은 다른 네트워크에 있는 서버(VLAN30)로 프레임을 보내야하기 때문에 먼저 게이트웨이로 프레임을 전달
2) 게이트웨이의 MAC 주소를 알기위해 ARP 요청을 브로드캐스트함(속해있는 VLAN 안에서)
3) 운영망 쪽의 Access Switch가 프레임을 그대로 trunk로 Dist Switch에 전달
4) Dist의 VLAN20 SVI가 응답하면 서버가 그 MAC 주소로 프레임을 보냄
5) Dist가 목적지 IP를 확인하고 VLAN30으로 라우팅해서 Operate-Server1에 전달


---

### 4. MAC 주소 테이블 확인
- IP 주소로 통신하기 전, Access 계층에 있는 L2 스위치는 출발지와 도착지 인터페이스의 MAC 주소를 기록하게 됨

1) 확인 명령어
  ```
  show mac address-table
  ```

2) 결과(Access-B가 기록한 mac 주소)
   
  - CLI 출력 결과
    - Et3: Dev-Server1의 MAC 주소
    - Et1: Dist-A의 MAC 주소
    
    <img width="771" height="340" alt="스크린샷 2026-12-30 003607" src="https://github.com/user-attachments/assets/6b34816d-7b98-4fbc-9c27-c12ade193879" />

  - 아래 구조도의 빨간 부분에 해당
  
    <img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/9103ed4f-08be-4415-a231-02d1c2418154" />

---

## 🏢 현재 구조의 한계
- 현재 게이트웨이 이중화가 되어있지 않음
- 게이트웨이를 Dist-A꺼 SVI 1개로 쓰고있어서, Dist-A에 장애가 나면 서버들이 외부로 나갈 수 없음
- 이를 추후 VRRP로 해결할 예정
