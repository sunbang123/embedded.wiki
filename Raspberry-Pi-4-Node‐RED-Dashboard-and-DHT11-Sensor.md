# 🌡️ 라즈베리파이 4를 활용한 DHT11 온습도 모니터링 시스템 구현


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
### 2.1 하드웨어 구성 🔧
| 구성 요소 | 상세 내용 | 용도 |
|----------|-----------|------|
| 메인보드 | 라즈베리파이 4 Model B | 중앙 처리 장치 |
| 센서 | DHT11 온습도 센서 | 온습도 데이터 수집 |
| 기타 | 브레드보드, 점퍼 와이어 | 회로 구성 |

### 2.2 소프트웨어 구성 💻
| 구분 | 내용 | 버전 |
|-----|------|------|
| OS | Raspberry Pi OS (64-bit) | Latest |
| 플랫폼 | Node-RED | 3.1.0 |
| 라이브러리 | node-dht-sensor | 0.4.3 |
| UI | node-red-dashboard | 3.6.0 |

### 2.3 초기 환경 설정 ⚙️

#### 2.3.1 라즈베리파이 OS 설치

- Raspberry Pi Imager를 통한 OS 설치
  - OS: Raspberry Pi OS (64-bit)
  - Hostname: raspberry.local
  - SSH 활성화

> [참고](https://github.com/sunbang123/embedded/wiki/Raspbian-&-environment-settings#ssh)

#### 2.3.2 필수 라이브러리 설치

```bash
# DHT 센서 라이브러리 설치
sudo npm install --unsafe-perm -g node-dht-sensor
sudo npm install --unsafe-perm -g node-red-contrib-dht-sensor

# 대시보드 노드 설치
node-red-dashboard
```
<img width="395" alt="0" src="https://github.com/user-attachments/assets/2eae3853-ae42-48a7-a912-83fe9a0073e1">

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
<img src="https://github.com/user-attachments/assets/45c1f876-5c90-4fce-8765-4d30e30538ed" width="700px">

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
<img width="383" alt="5" src="https://github.com/user-attachments/assets/f34cb083-9e98-44ad-abe8-c7473bbbb9a0">
<img width="709" alt="8" src="https://github.com/user-attachments/assets/db5bf374-9f8c-4347-8210-ad41bb813494">
<img width="439" alt="12" src="https://github.com/user-attachments/assets/5e94c75c-63ef-418f-bfdd-4f38ab079150">

<img src="https://github.com/user-attachments/assets/bd68c9ee-aa04-4bb3-b12d-30a6fc2fb5d1" width="700px">

### 3.3 게이지 노드 구현 🎛️
<img src="https://github.com/user-attachments/assets/a6969a1a-c5d5-4c56-acce-51a835feee71" width="700px">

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
<img src="https://github.com/user-attachments/assets/3504c232-f28d-4802-9e8d-b6b5ce582b38" width="500px">

### 4.2 주요 기능 ⭐
1. **실시간 데이터 모니터링**
   - 온도/습도 실시간 업데이트
   - 섭씨/화씨 온도 동시 표시

2. **직관적 UI**
   - 게이지 형태의 시각화
   - 반응형 대시보드 레이아웃

3. **안정적 데이터 처리**
   - 2초 간격 데이터 갱신
   - 에러 처리 및 로깅

## 5. 후기 및 개선점
### 5.1 구현 성과 📝
- Node-RED를 활용한 IoT 시스템 구현 경험 획득
- 시각적 프로그래밍의 장점 체험
- 실시간 데이터 처리 및 시각화 구현

### 5.2 개선 사항 🚀
1. **데이터 저장 기능**
   - 히스토리 데이터 저장
   - 데이터 분석 기능 추가

2. **알림 시스템**
   - 임계값 기반 알림
   - 모바일 알림 연동

---
<div align="center">
💡 Node-RED와 라즈베리파이를 활용한 IoT 시스템 구현 실습을 통해 
실제 산업 현장에서 활용되는 기술을 경험할 수 있었습니다.
</div>