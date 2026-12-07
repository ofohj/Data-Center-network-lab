# 주제: EVE-NG 실습환경 구축 및 테스트

## 🏢 학습목표
- EVE-NG 설치 후 장비 ping 테스트 성공시키기

---

## 🏢 1. 도구 선정
```
- 이전에 진행한 네트워크 실습은 Cisco packet tracer로 진행했다.
- 시스코 장비로 스위칭, 라우팅 등 개별 기술에 대한 실습 위주로 진행했어서, packet tracer로 충분했다.
- 하지만 이번 데이터센터 구축의 경우에, 계층마다 다른 장비를 사용해야하고 장비 관리를 위한 자동화 실습을 수행하기 위해 EVE-NG라는 에뮬레이터를 사용하기로 했다.
```

### [도구 비교]
| 구분 | Cisco Packet Tracer | EVE-NG |
| -- | -- | -- |
| 방식 | 시뮬레이터(주요 동작이나 결과를 흉내내는 방식) | 에뮬레이터(하드웨어 구조와 OS 환경을 똑같이 흉내내 실제처럼 구현. 그래서 실제 장비 이미지를 다운받아서 설치해야 함) |
| 지원 기술 | Cisco에서 제공하는 기능 중심 | 실제 장비가 지원하는 기술 전부 |
| 지원 벤더 | Cisco | Arista, Juniper 등 다양함 |
| 패킷분석 | 시뮬레이션 모드 | Wireshark를 활용해 분석 |
| 자동화 | 불가 | Ansible, Python 등 활용 가능 |
| 장단점 | 가볍지만 기능이 제한적 | 더 높은 PC 사양이 필요하지만 실제 환경과 거의 똑같이 실습 가능 |

### [추가 정보]
- EVE-NG Community 버전을 다운받음(가장 최신 버전은 노드 제한이 있음)
- 가상화 도구는 VMWare Workstation Pro
- 패킷 분석은 Wireshark
- (필요시) 원격접속은 MovaxTerm 활용

---

## 🏢 2. 설치 과정 中 트러블슈팅

### [메모리 무결성 설정 관련]

| <img width="338" height="158" alt="스크린샷 2026-12-07 224344" src="https://github.com/user-attachments/assets/73e41dd4-6401-4de2-aa8a-742aa1edb762" /> | <img width="423" height="214" alt="스크린샷 2026-12-07 224714" src="https://github.com/user-attachments/assets/2da6f4da-7d46-498e-8c3a-96a03ed5b3a4" /> |
|--|--|

- 보안을 위해 '메모리 무결성'을 켜두었는데, 가상화시에 이 보안 기능이 하이퍼바이저를 먼저 점유해서 VMware가 가상머신을 실행시키지 못함
  - 하이퍼바이저: 물리적 서버의 하드웨어 자원을 가상화하여 여러 개의 가상머신을 생성할 수 있도록 도와주는 소프트웨어
- 메모리 무결성을 끄고 재부팅해서 문제 해결

---

## 🏢 3. EVE-NG에서 장비 연결 테스트하기
1) VM에 EVE-NG 설치가 완료되면 콘솔창에 `Use http://[IP주소]`라고 웹 접속 주소가 뜬다.
2) 주소창에 이걸 입력해서 접속한다.
3) EVE-NG 관리화면이 뜨면 로그인을 진행한다.
4) `Add new lab`을 클릭하면 다음과 같은 빈 페이지가 뜬다.

   <img width="1454" height="701" alt="스크린샷 2026-12-07 233523" src="https://github.com/user-attachments/assets/29473f9c-b3b3-4761-9397-eea014c251bd" />

5) 이제 장비설정! 간단하게 PC 2대를 띄워보자. packet tracer처럼 하나하나 입력하지않고, 아래와같이 창에 장비 대수를 입력하면 된다.

  <img width="627" height="695" alt="스크린샷 2026-12-07 233550" src="https://github.com/user-attachments/assets/e706479d-bcb4-426e-a357-5db3069a1429" />

6) 장비가 왼쪽처럼 뜨면, 둘을 연결한다.
   
  |<img width="964" height="661" alt="스크린샷 2026-12-07 233555" src="https://github.com/user-attachments/assets/0c134ce3-cbe6-4ae9-868a-759b96aea5be" />|<img width="861" height="738" alt="스크린샷 2026-12-07 233620" src="https://github.com/user-attachments/assets/5e0b00d8-4013-4cbc-b3a7-518734a82b0b" />|
  |--|--|

7) 각 장비를 더블클릭하면 콘솔창이 나오는데, 여기에 `ip [day5에서 할당한 주소][서브넷마스크] [게이트웨이]`를 입력해서 ip를 설정한다.
8) PC1에서 2로 ping 테스트를 수행한다.

   <img width="574" height="176" alt="스크린샷 2026-12-07 234003" src="https://github.com/user-attachments/assets/b91361d2-0317-4a09-886a-18e7a66bef2d" />

★완료★
