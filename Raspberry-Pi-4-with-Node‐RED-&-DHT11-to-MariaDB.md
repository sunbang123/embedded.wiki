# 🌟 DHT11-라즈베리파이 4 기반 Node-RED & MariaDB 연동 실습


---

## 📋 실습 개요

- DHT11 센서 데이터의 실시간 수집 및 저장
- Node-RED 기반 데이터 처리 파이프라인 구축
- MariaDB를 활용한 안정적인 데이터 관리 시스템 구현

## 🛠 구현 과정

### 1. 데이터베이스 환경 구축
#### 1.1 MariaDB 서버 설정

```bash
# MariaDB 서버 설치
$ sudo apt-get install mariadb-server
```

#### 1.2 서비스 활성화

<img width="597" alt="9" src="https://github.com/user-attachments/assets/c5f8519f-9ce7-4d9d-ac89-4936adf957b0">

```bash
# 서비스 시작 및 상태 확인
$ sudo service mysql start
$ sudo service mysql status
```

### 2. 데이터베이스 초기 설정
#### 2.1 관리자 접속

<img width="596" alt="10" src="https://github.com/user-attachments/assets/0be277e5-1f4b-4ff8-95da-0baa26233c53">

```sql
$ sudo mysql -u root -p
```

#### 2.2 데이터베이스 및 테이블 생성


```sql
-- 데이터베이스 생성
create database raspi_dht11 
character set utf8 collate utf8_general_ci;

-- 테이블 생성
create table collect_data_red2(
sensor varchar(30) not null,
collect_time datetime not null,
temp_c float,
temp_f float,
humidity float);
CREATE DATABASE raspi_dht11 
CHARACTER SET utf8 
COLLATE utf8_general_ci;

```

#### 2.3 사용자 권한 관리

```sql
-- 사용자 생성 및 권한 설정
CREATE USER 'sun'@'localhost' IDENTIFIED BY 'sunyoung';
GRANT ALL PRIVILEGES ON raspi_dht11.* TO 'sun'@'localhost';
FLUSH PRIVILEGES;
```

### 3. Node-RED 통합
#### 3.1 MySQL 노드 설치

<img width="535" alt="3" src="https://github.com/user-attachments/assets/bd68d7fc-1e17-460e-bf35-dd369836c007">

#### 3.2 데이터베이스 연결 구성

<img width="392" alt="7" src="https://github.com/user-attachments/assets/25931c51-cf35-468e-afa4-38037b3a7946">

// 데이터베이스 연결 설정
- "database": "raspi_dht11",
- "user": "sun",
- "password": "sunyoung"

#### 3.3 데이터 처리 로직

```javascript
// SQL 쿼리 구성
msg.topic = "INSERT INTO collect_data_red2 (sensor, collect_time, temp_c, temp_f, humidity) VALUES ('DHT11', NOW(), ?, ?, ?)";
msg.payload = [
    parseFloat(msg.payload),   // temp_c
    (parseFloat(msg.payload) * 9/5 + 32),   // temp_f
    parseFloat(msg.humidity)   // humidity
];
return msg;
```

## 📊 구현 결과

### 1. 데이터 저장 확인

```sql
$ sudo mysql -u sun -p
```
- 생성했던 사용자 계정으로 로그인!

<img width="472" alt="11" src="https://github.com/user-attachments/assets/0bee3081-1a59-4708-a34e-fde84efbed6d">

- collect_data_red2에 센서데이터가 저장된것을 볼수있다.

### 2. 전체 구조도

<img width="439" alt="12 - 복사본" src="https://github.com/user-attachments/assets/2808d267-c169-4e21-bdaf-d93500733d62">

- Node-RED 플로우 정상 작동
- MariaDB 연결 상태 양호 (녹색 표시)

---

<div align="center">
<h3>🔧 시스템 구성도</h3>
DHT11 센서 → 라즈베리파이 4 → Node-RED → MariaDB
</div>

---

> 💡 읽어주셔서 감사합니다 :)