# Raspberry Pi 4 Node‐RED Dashboard and DHT11 Sensor


## 📑 목차
1. [개요](#1-개요)
2. [개발 환경 구성](#2-개발-환경-구성)
3. [Node-RED 구현](#3-node-red-구현)
4. [구현 결과](#4-구현-결과)
5. [후기 및 개선점](#5-후기-및-개선점)

## 1. 개요
### 1.1 실습 목표 🎯
- DHT11 센서를 통한 실시간 온습도 데이터 수집
- Node-RED 대시보드를 활용한 직관적 데이터 시각화
- IoT 시스템의 실제 구현 경험 습득

## 2. 개발 환경 구성

### 2.1 초기 환경 설정 ⚙️
#### 2.1.1 라즈베리파이 OS 설치

<img width="674" alt="image" src="https://github.com/user-attachments/assets/365514b7-d081-4af1-a9dd-4a33a9ff37aa">

- Raspberry Pi Imager를 통한 OS 설치
  - OS: Raspberry Pi OS (64-bit)
  - Hostname: raspberry.local
  - SSH 활성화

> [참고](https://github.com/sunbang123/embedded/wiki/Raspbian-&-environment-settings#ssh)


#### 2.1.2 필수 라이브러리 설치

```bash
# DHT 센서 라이브러리 설치
sudo npm install --unsafe-perm -g node-dht-sensor
sudo npm install --unsafe-perm -g node-red-contrib-dht-sensor

# 대시보드 노드 설치
node-red-dashboard
```

## 3. Node-RED 구현
### 3.1 기본 노드 구성 🔌
#### 3.1.1 DHT 노드 설정
<img src="https://github.com/user-attachments/assets/981b454e-cacd-4340-b30d-f2cbaf08be3f" width="500px">

```markdown
✨ DHT11 센서 설정
- GPIO 핀: 4번 사용
- 센서 타입: DHT11
- 갱신 주기: 2초
```

#### 3.1.2 메시지 페이로드 설정

```javascript
// Function Node 코드
msg.payload = {
    temp: msg.payload.temp,
    humi: msg.payload.humidity,
    ftemp: msg.payload.fahrenheit
};
return msg;
```

### 3.2 시스템 구조도 📊

<img width="709" alt="8" src="https://github.com/user-attachments/assets/db5bf374-9f8c-4347-8210-ad41bb813494">

### 3.3 게이지 노드 구현 🎛️

<img width="439" alt="12" src="https://github.com/user-attachments/assets/d17c9f92-afbb-4e3d-946f-fc4729f45cdd">

```markdown
✨ 게이지 노드 설정
- 범위: 0-100
- 단위: °C, %
- 색상: 파란색 계열
```

### 3.4 그룹 설정 🗂️
<img src="https://github.com/user-attachments/assets/ede11bc4-8242-403d-933f-19ad0cccac5d" width="300px">

## 4. 구현 결과
### 4.1 최종 대시보드 화면 📱
<img width="439" alt="12" src="https://github.com/user-attachments/assets/5e94c75c-63ef-418f-bfdd-4f38ab079150">

<img width="385" alt="13" src="https://github.com/user-attachments/assets/08176cda-1eca-4a4e-9ae9-491c897ac1b1">

### 4.2 주요 기능 ⭐
1. **실시간 데이터 모니터링**
   - 온도/습도 실시간 업데이트

2. **직관적 UI**
   - 게이지 형태의 시각화

## 5. 후기 및 개선점
### 5.1 구현 성과 📝
- Node-RED를 활용한 IoT 시스템 구현 경험 획득
- 시각적 프로그래밍의 장점 체험
- 실시간 데이터 처리 및 시각화 구현

### 5.2 개선 사항 🚀
1. **데이터 저장 기능**
   - 히스토리 데이터 저장 => 8주차에서 MariaDB를 통해 저장할예정~

---
<div align="center">
💡 Node-RED와 라즈베리파이를 활용한 IoT 시스템 구현 실습을 통해 라즈베리파이4와 대시보드 시각화를 경험할 수 있었습니다.
</div>