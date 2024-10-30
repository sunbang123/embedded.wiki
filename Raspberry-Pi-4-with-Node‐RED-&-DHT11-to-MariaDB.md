# 🌟 DHT11-라즈베리파이 4 기반 Node-RED & MariaDB 연동 실습

<img width="535" alt="3" src="https://github.com/user-attachments/assets/bd68d7fc-1e17-460e-bf35-dd369836c007">
<img width="392" alt="7" src="https://github.com/user-attachments/assets/25931c51-cf35-468e-afa4-38037b3a7946">
<img width="597" alt="9" src="https://github.com/user-attachments/assets/c5f8519f-9ce7-4d9d-ac89-4936adf957b0">
<img width="596" alt="10" src="https://github.com/user-attachments/assets/0be277e5-1f4b-4ff8-95da-0baa26233c53">
<img width="472" alt="11" src="https://github.com/user-attachments/assets/0bee3081-1a59-4708-a34e-fde84efbed6d">
<img width="439" alt="12 - 복사본" src="https://github.com/user-attachments/assets/2808d267-c169-4e21-bdaf-d93500733d62">

---

## 📋 실습 개요

### 🎯 구현 목표
- DHT11 센서 데이터의 실시간 수집 및 저장
- Node-RED 기반 데이터 처리 파이프라인 구축
- MariaDB를 활용한 안정적인 데이터 관리 시스템 구현

## 🛠 구현 과정

### 1. 데이터베이스 환경 구축
#### 1.1 MariaDB 서버 설정
![MariaDB 설치](https://github.com/user-attachments/assets/1c3e9a4b-68b6-47fd-b9fc-2d116e08a920)
```bash
# MariaDB 서버 설치
$ sudo apt-get install mariadb-server
```

#### 1.2 서비스 활성화
![서비스 상태](https://github.com/user-attachments/assets/4c310b32-9777-4b53-b437-1926d6d643f9)
```bash
# 서비스 시작 및 상태 확인
$ sudo service mysql start
$ sudo service mysql status
```

### 2. 데이터베이스 초기 설정
#### 2.1 관리자 접속
![MySQL 로그인](https://github.com/user-attachments/assets/a9f21779-d55d-46b1-a8c6-2e5854a9eb60)
```sql
$ sudo mysql -u root -p
```

#### 2.2 데이터베이스 및 테이블 생성
![DB 생성](https://github.com/user-attachments/assets/2dc75c63-c41a-4b27-b0ec-e00fd8f68e9c)
```sql
-- 데이터베이스 생성
CREATE DATABASE raspi_dht11 
CHARACTER SET utf8 
COLLATE utf8_general_ci;

-- 테이블 생성
USE raspi_dht11;
CREATE TABLE collect_data (
    id INT AUTO_INCREMENT PRIMARY KEY,
    temp FLOAT,
    humi FLOAT,
    ftemp FLOAT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### 2.3 사용자 권한 관리
![사용자 생성](https://github.com/user-attachments/assets/9fdddf0b-328c-4d8d-ab21-d004e123f335)
```sql
-- 사용자 생성 및 권한 설정
CREATE USER 'sky'@'localhost' IDENTIFIED BY 'haneul';
GRANT ALL PRIVILEGES ON raspi_dht11.* TO 'sky'@'localhost';
FLUSH PRIVILEGES;
```

### 3. Node-RED 통합
#### 3.1 MySQL 노드 설치
![노드 설치](https://github.com/user-attachments/assets/d328a8c2-9edf-4e0f-a772-8eb6c833b0a8)
![노드 확인](https://github.com/user-attachments/assets/f3dd2a54-7d1a-4f74-9c36-ad6af11379c8)
```bash
$ npm install node-red-node-mysql
```

#### 3.2 데이터베이스 연결 구성
![DB 설정](https://github.com/user-attachments/assets/e7f33731-30e7-415a-84fa-c6c2dd1087cb)
```javascript
// 데이터베이스 연결 설정
{
    "database": "raspi_dht11",
    "user": "sky",
    "password": "haneul"
}
```

#### 3.3 데이터 처리 로직
![데이터 처리](https://github.com/user-attachments/assets/e84cd1ca-055d-4290-9622-966c309bc1c1)
```javascript
// SQL 쿼리 구성
msg.topic = "INSERT INTO collect_data (temp, humi, ftemp) VALUES (?, ?, ?)";
msg.payload = [msg.payload.temp, msg.payload.humi, msg.payload.ftemp];
return msg;
```

## 📊 구현 결과

### 1. 데이터 저장 확인
![저장 결과](https://github.com/user-attachments/assets/377240b9-7979-4d3a-90e2-7d02fedfc574)
- 센서 데이터 정상 저장
- 시간별 데이터 추적 가능

### 2. 시스템 통합 현황
![최종 구성](https://github.com/user-attachments/assets/8ce29be1-bcb8-4049-a43e-7fd1ef7d4fe1)
- Node-RED 플로우 정상 작동
- MariaDB 연결 상태 양호 (녹색 표시)

## 🌈 시스템 특징

### ⚡ 기술 스택
- **하드웨어**: 라즈베리파이 4, DHT11 센서
- **소프트웨어**: Node-RED, MariaDB
- **통신**: MySQL 프로토콜

### 🎨 주요 기능
1. 실시간 데이터 수집
2. 자동 데이터베이스 저장
3. 시각적 모니터링
4. 데이터 영구 보관

### 🔑 보안 특징
- 전용 데이터베이스 계정
- 제한된 권한 설정
- 로컬 접속 제한

## 🚀 향후 개선 계획

1. **데이터 분석 기능**
   - 통계 분석 추가
   - 그래프 시각화

2. **시스템 안정성**
   - 오류 처리 강화
   - 백업 시스템 구축

3. **사용자 인터페이스**
   - 웹 대시보드 개발
   - 모바일 앱 연동

---

<div align="center">
<h3>🔧 시스템 구성도</h3>
DHT11 센서 → 라즈베리파이 4 → Node-RED → MariaDB
</div>

---

> 💡 **Note**: 본 시스템은 IoT 센서 데이터의 효율적인 수집과 관리를 위한 통합 솔루션으로, 향후 확장성을 고려하여 설계되었습니다.

<div align="center">
📫 문의사항: [이메일]<br>
🌐 프로젝트 저장소: [GitHub 링크]
</div>