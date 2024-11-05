## 하드웨어 연결

<img width="500" alt="0" src="https://github.com/user-attachments/assets/57318810-eb7b-468a-a672-e0db4ab3972f">

## usb 카메라 실습

<img width="380" alt="1" src="https://github.com/user-attachments/assets/3d5e98a9-3320-470e-82a8-4338e13db08f">

> fswebcam 설치

```
sudo apt-get install fswebcam
```

<img width="314" alt="2" src="https://github.com/user-attachments/assets/29a13792-eba5-4251-851e-271207c829a8">

> usb 카메라 연결 확인

```
v4l2-ctl --list-devices
```
- 이 명령어로 현재 연결된 usb 카메라의 번호를 알수있음

<img width="395" alt="3" src="https://github.com/user-attachments/assets/28f4c25a-497a-4b05-9ada-618e1903b000">

```
fwsebcam -d /dev/video0 test_image.jpg
```
카메라 테스트

## 노드 구성 방법

### node 설치

<img width="381" alt="+" src="https://github.com/user-attachments/assets/6beedb33-6561-4e9b-8042-642fe8776ee6">

- node-red 팔레트에서 usb카메라, 이미지프리뷰 기능을 제공하는 노드 설치

### 전체 노드 구성

<img width="634" alt="10" src="https://github.com/user-attachments/assets/623ea1c5-c1ee-4ee3-82ac-12cb618a9c0a">

### 온습도

#### 대시보드
<img width="344" alt="14" src="https://github.com/user-attachments/assets/82d13f37-901b-4344-b601-f4aeff74febc">

> 온습도 차트 대시보드 구성

### usb 카메라

<img width="339" alt="6" src="https://github.com/user-attachments/assets/a1513c06-58b7-48c0-a0ad-a09281d32813">

> usb 카메라 노드 구성

<img width="340" alt="7" src="https://github.com/user-attachments/assets/724b8e63-b178-40bd-8e45-ca1969c08735">

> image preview 노드 구성

#### 대시보드

<img width="343" alt="13" src="https://github.com/user-attachments/assets/702011fd-b4f5-46b1-9145-c123bce20705">

> base64 노드 action을 Buffer <-> base64로 설정하기

<img width="341" alt="12" src="https://github.com/user-attachments/assets/306841a0-82ae-4a35-99f6-14da525d6857">

> 템플릿 노드 HTML구문으로 수정한 뒤 해당 내용삽입

```
<img src="data:image/jpeg;base64{{payload}}"
```

## 결과화면

- pc뷰

<img width="507" alt="9" src="https://github.com/user-attachments/assets/6c768189-7bc4-413a-8b05-ca6c2212198b">

- 모바일 뷰

<img width="340" alt="11" src="https://github.com/user-attachments/assets/f2cdc1e9-6273-4ee6-ac4f-a37e9244302e">

반응형으로 작동하는 것을 알수있다.
