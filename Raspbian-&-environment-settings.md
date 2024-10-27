# Raspbian & environment settings(Putty, VNC)

# SSH

SSH(Secure Shell)는 원격 접속 보안 프로토콜입니다.

- 라즈베리파이 등 다양한 시스템에 안전하게 접속
- 암호화된 통신 채널로 데이터 기밀성과 무결성 보장
- 원격 제어, 파일 전송, 원격 명령 실행에 활용
- 강력한 인증과 암호화를 통해 중간 탈취와 변조 방지

<img width="535" alt="1" src="https://github.com/user-attachments/assets/bac5ea48-1c78-48cc-9fdc-0881a0a90b6a">
<img width="533" alt="2" src="https://github.com/user-attachments/assets/6c440f60-2a87-4830-b4c9-b5bec74b0d9a">

- imager의 Raspberry Pi OS 설정 화면에서 SSH를 활성화하여 원격 접속 가능
  - 설정 화면에서 비밀번호 인증 방식 선택 가능
  - 이를 통해 원격에서 Raspberry Pi에 접속하고 제어 가능

# Putty와 VNC 간단 설명

## Putty

Putty는 원격 접속 도구입니다.

- Windows용 무료 오픈소스 프로그램
- SSH, Telnet 등 다양한 프로토콜 지원
- 명령줄 인터페이스로 원격 시스템 제어
- 네트워크 관리자와 개발자들이 주로 사용

## VNC (Virtual Network Computing)

VNC는 원격 데스크톱 제어 시스템입니다.

- 그래픽 화면을 원격으로 공유 및 제어
- 다양한 운영 체제 간 호환 가능
- 실시간 화면 공유로 원격 작업 수행
- 기술 지원, 원격 교육 등에 널리 활용


두 도구 모두 원격 접속을 위해 사용되지만, Putty는 텍스트 기반, VNC는 그래픽 기반이라는 점에서 차이가 있다.

***

Raspbian
실습전, 라즈비안 설치가 된 sd카드를 라즈베리파이에 꽂아서 사용함.

[라즈비안 설치 참고 영상](https://www.youtube.com/watch?v=rFtrC11zcsc)

Putty
- X11 선택
- VNC enable
- 화면비

vnc 뷰어
- 라즈베리파이 원격환경 세팅

[참고 영상](https://www.youtube.com/watch?v=a6xaDd4ikbA)
***

#### 라즈베리파이 연결 및 PuTTY 접속

1. 네트워크 인터넷 > 모바일 핫스팟의 네트워크 속성의 이름을 라즈베리파이 ID로 바꿈.

<img src="https://github.com/user-attachments/assets/971e1f61-9d6d-4ebc-b78f-54446ea84a59" width=700px>

2. 라즈베리파이의 전원을 연결합니다.

<img src="https://github.com/user-attachments/assets/f8810a0c-a38f-426b-bfc3-3c26e5c9b25b" width=500px>

3. PuTTY에 접속하여 Host Name 에 연결된 라즈베리파이 장치의 IP주소를 입력함.
<img src="https://github.com/user-attachments/assets/f3d6a4d6-11a4-412a-b4fe-95bb561a82cc" width=700px>

4. login as: pi, password: raspberry를 입력한 뒤 환경설정창을 들어가기 위해 sudo raspi-config 명령어를 입력.
<img src="https://github.com/user-attachments/assets/1ff08b25-43f9-41fe-867e-b75e71fea98e" width=700px>

***
#### PuTTY 환경설정

5. Advanced Options, <Select>를 선택하고 엔터.

<img src="https://github.com/user-attachments/assets/84ba58df-b1b2-441b-ba00-ea64284b81c1" width=500px>

6. Wayland 설정에 들어가서 Xll 옵션을 활성화.

<img src="https://github.com/user-attachments/assets/66fea3d4-1632-4a7e-a67f-e62ee69d8873" width=500px>
<img src="https://github.com/user-attachments/assets/ec069471-efc9-41b9-b248-abf24e0fa95d" width=500px>
<img src="https://github.com/user-attachments/assets/9175073d-c698-40db-a9d6-5642d41f6f67" width=500px>

7. <Finish>를 선택해서 재부팅.

<img src="https://github.com/user-attachments/assets/5c07e86b-bf63-4ce3-8758-3688e83dafd2" width=500px>
<img src="https://github.com/user-attachments/assets/08312d0b-746a-4b42-96ae-2f547cce938a" width=500px>

8. Interface Options에 들어가서 VNC를 활성화.

<img src="https://github.com/user-attachments/assets/438bc723-1fe2-4485-8ecd-09b46df26d6f" width=500px>
<img src="https://github.com/user-attachments/assets/d1b73b0e-fb5e-48e9-8997-22b1c994861d" width=500px>
<img src="https://github.com/user-attachments/assets/071c5d09-d753-4cba-9aaf-be6d1c5a0860" width=500px>
<img src="https://github.com/user-attachments/assets/34118356-204a-40eb-859a-f6a40afb8f23" width=500px>

9. Display Options > VNC Resolution에 들어가서 해상도를 1600x1200(추천)으로 설정함.

<img src="https://github.com/user-attachments/assets/9af5de58-a29e-4a06-b99b-e9ef787ea4ce" width=500px>
<img src="https://github.com/user-attachments/assets/ec42da4e-6adf-454c-8413-df60081632d8" width=500px>
<img src="https://github.com/user-attachments/assets/b593ad7e-85eb-40a3-ad0c-fadee04dbe17" width=500px>

* * *

#### VNC 접속 및 초기 설정

10. VNC 뷰어를 켜고 File > New connection에 들어감. 라즈베리파이 IP주소 입력, 사용자 지정 Name을 적음.
<img width=700px alt="image" src="https://github.com/user-attachments/assets/4fee6563-2d3b-4450-98fc-d3ad9e0b35c3">

11. continue로 계속 진행함.
<img width=600px alt="image" src="https://github.com/user-attachments/assets/323d850e-b715-4ebb-8cc0-2d48ef504028">

12. Username은 pi, Password는 raspberry를 입력하고 Remember Password 체크박스를 클릭해줌.
<img width=500px alt="image" src="https://github.com/user-attachments/assets/928a5b07-efdb-47a9-86c4-8f509f155386">


***

#### 라즈베리파이 OS 원격 접속

13. 라즈베리파이 OS 접속 성공!

<img width=800px alt="image" src="https://github.com/user-attachments/assets/ae8ef719-6681-4d59-a85f-b82db79b5631">
