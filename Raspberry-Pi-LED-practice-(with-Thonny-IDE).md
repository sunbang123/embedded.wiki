# Raspberry Pi LED practice (with Thonny IDE)

* * *

목차

* * *

## 실습 부품 정보

### PIN MAP

<img width="600" alt="Untitled (20)" src="https://github.com/user-attachments/assets/f10ab12a-7dd3-48b0-956c-8dd75f0510cc">

## 기타 부품(브래드보드, LED, 저항)

<img width="600" alt="Untitled (23)" src="https://github.com/user-attachments/assets/98ef947d-4987-4721-917f-0dbedb36d891">

* * *

## 전기/전자 이론

* * *

## LED 실습 1 : GPIO 라이브러리 사용

<details>
<summary><h2>Python in Raspberry Pi 5</h2><span style="color:gray;">(OS에서 파이썬 에디터 사용을 알아보려면 클릭하세요!)</span></summary>

라즈베리파이5는 최신 os를 설치하면 자체적으로 파이썬이 설치되어있음!

> Thonny IDE 편집기

- 사용방법 참고 [Raspberry Pi OS - Get Started with Thonny IDE (in 7 steps)](https://www.youtube.com/watch?v=GssM7hkwJrc)

<img width="400" alt="thonny" src="https://github.com/user-attachments/assets/971af7e6-729d-493e-a5a7-66b56bfa2c0f">

좌측 상단 메뉴에 개발탭 살펴보면 Thonny 편집기는 자체적으로 설치되어 있음.

> Nano 편집기
- 사용방법 참고 [Raspberry Pi - Use Nano to Edit Files on the Terminal](https://www.youtube.com/watch?v=CWmWowTfZds)

```
sudo nano [파일이름].py
```
Nano 편집기 사용방법은 위 명령어로 파일 생성 후, 편집기에 내용을 추가하면 됩니다.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/4780da7b-a4fc-413f-8c38-3b8ef8060a1a">


</details>

### 코드

<img width=400px src="https://github.com/user-attachments/assets/8f9ffc82-90a6-4625-9775-edb75551cb41">

### 연결 구조

<img width=400px src="https://github.com/user-attachments/assets/40c96cd0-f928-4b5c-9979-9906a7363799">


- 연결방법

| 라즈베리파이 | LED |
|:---:|:---:|
| GPIO 12 | VCC |
| GND | GND |

### 실습 결과

<img width=500px src="https://github.com/user-attachments/assets/670edd16-9cf5-4dfb-837b-518e3d252609">

* * *

## LED 실습 2 : Pull-up 저항 예시

<img width="500" alt="embedded-led (1)" src="https://github.com/user-attachments/assets/1c6ce506-f49a-47c4-aa94-b8bca9537abb">

### 코드

<img width=500px src="https://github.com/user-attachments/assets/489ebf48-df98-46ee-912e-ff14241341e0">
<br>

### 연결 구조

<img width=400px src="https://github.com/user-attachments/assets/465502c2-551d-413f-927d-7b58e8220904">

- 연결방법

| 라즈베리파이 | LED |
|:---------:|:---------:|
| GPIO 16 (PULL DOWN) | SWITCH 1 |
| GPIO 20 (IN) | SWITCH 1 |
| GPIO 11 (OUT) | LED VCC |
| GND | SWITCH 2 |
| GND | LED GND |

### 실습 결과

<img width=500px src="https://github.com/user-attachments/assets/d35d8566-2992-4602-b3e1-d7a5a1df2084">

* * *

## LED 실습 3 : Pull-down 저항 예시

<img width="500" alt="embedded-led (2)" src="https://github.com/user-attachments/assets/27b96bb7-0c5b-4b0b-bcec-37020211d589">

### 코드

<img width=500px src="https://github.com/user-attachments/assets/cd6a9826-c95a-4298-901f-927d2796d2fd">

### 연결 구조

<img width=400px src="https://github.com/user-attachments/assets/bf93c8b6-7554-44f1-af9b-85d62ae9c0b8">

- 연결방법

| 라즈베리파이 | LED |
|:---------:|:---------:|
| GPIO 16 (PULL DOWN) | SWITCH 1 |
| GPIO 20 (IN) | SWITCH 1 |
| 5V | SWITCH 2 |
| GPIO 21 (OUT) | LED + |
| GND | LED - |

### 실습 결과

<img width=500px src="https://github.com/user-attachments/assets/a45e9959-e234-496c-85c7-0719c8e6327d">


