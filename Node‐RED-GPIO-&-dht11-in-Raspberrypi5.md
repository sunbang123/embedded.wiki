# 🍓 Raspberry Pi 5 DHT11 및 Node-RED 실습 보고서

## 📚 목차
***
1. [DHT11 센서 실습](#1-dht11-센서-실습)<br>
   1.1. [실습 환경](#11-실습-환경)<br>
   1.2. [라이브러리 설치 및 문제 해결](#12-라이브러리-설치-및-문제-해결)<br>
   1.3. [하드웨어 연결](#13-하드웨어-연결)<br>
   1.4. [코드](#14-코드)<br>
   1.5. [결과화면](#15-결과화면)<br>

2. [Node-RED 실습](#2-node-red-실습)<br>
   2.1. [Node-RED 설치](#21-node-red-설치)<br>
   2.2. [GPIO LED 실습](#22-gpio-led-실습)<br>
   2.3. [DHT11 센서 데이터 읽기](#23-dht11-센서-데이터-읽기)<br>

3. [참고 자료](#3-참고-자료)
---

## 1. DHT11 센서 실습

### 1.1. 실습 환경

먼저 운영체제를 최신 상태로 업그레이드합니다:

```bash
sudo apt-get update
sudo apt-get upgrade
```

### 1.2. 라이브러리 설치 및 문제 해결

#### 1) Adafruit DHT 라이브러리 설치

```bash
git clone https://github.com/adafruit/Adafruit_Python_DHT.git
cd Adafruit_Python_DHT
sudo python setup.py install
```

#### 2) libgpiod 설치

```bash
sudo apt-get install -y libgpiod-dev
```

> 📌 **주의**: libgpiod는 파이썬 패키지가 아닌 시스템 패키지입니다. apt를 사용하여 설치해야 합니다.

<details>
<summary><h4>🚨 오류 해결: DHT 센서 감지 실패</h4><span style="color:gray;">(DHT 센서 감지 오류 메세지가 궁금하다면 클릭하세요!)</span></summary>

```
raise RuntimeError("DHT sensor not found, check wiring")
RuntimeError: DHT sensor not found, check wiring
Lost access to message queue
```

- "DHT sensor not found, check wiring" 오류가 발생하는 것을 보면, 하드웨어, 소프트웨어, 설정상의 오류입니다.
- 본 실습환경에서 하드웨어는 문제 없었기 때문에 소프트웨어와 설정을 재정비했습니다.

libgpiod를 수동으로 설치하여 해결할 수 있습니다:

1. 필수 패키지 설치
   ```bash
   sudo apt-get update
   sudo apt-get install -y git build-essential autoconf automake libtool pkg-config
   ```

2. libgpiod 소스 코드 다운로드 및 설치
   ```bash
   git clone https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git
   cd libgpiod
   ./autogen.sh
   ./configure
   make
   sudo make install
   ```

3. 설치 확인
   ```bash
   gpiodetect
   ```

#### GPIO 접근 권한 설정

```bash
sudo usermod -aG gpio pi
sudo reboot
```

</details>

#### Adafruit CircuitPython DHT 라이브러리 설치

가상환경을 사용하여 라이브러리를 설치합니다:

```bash
python3 -m venv ~/dht11_env
source ~/dht11_env/bin/activate
pip3 install adafruit-circuitpython-dht
```

> 💡 **팁**: 가상환경을 사용하면 시스템 전체에 영향을 주지 않고 프로젝트별로 독립적인 환경을 구성할 수 있습니다.

### 1.3. 하드웨어 연결

![DHT11 연결 다이어그램](https://github.com/user-attachments/assets/71d295e0-9169-40e9-838a-1cabb5a5841c)

- 온습도 센서 VCC : 1번 핀 (3.3v)
- 온습도 센서 GND : 6번 핀 (Ground)
- 온습도 센서 DAT : GPIO 4 (7번핀)

### 1.4. 코드

```python
import time
import board
import adafruit_dht

dhtDevice = adafruit_dht.DHT11(board.D4)
temperature_c = dhtDevice.temperature        
temperature_f = temperature_c * (9 / 5) + 32    
humidity = dhtDevice.humidity
print(f"Temp: {temperature_f:.1f}°F / {temperature_c:.1f}°C    Humidity: {humidity}%")
time.sleep(2.0)
```

### 1.5. 결과화면

![DHT11 센서 결과](https://github.com/user-attachments/assets/edda7195-a5ea-4924-ac93-bc36ce0aef15)

## 2. Node-RED 실습

### 2.1. Node-RED 설치

<details>
<summary><h4>🚨 오류 해결: nrgpio python command not running</h4><span style="color:gray;">(gpio 연결 오류 메세지가 궁금하다면 클릭하세요!)</span></summary>

다음 오류 발생 시:

```
14 Oct 02:46:06 - [error] [rpi-gpio out:4f9480a235312ea2] nrgpio python command not running
```

> 최신 버전의 Node.js와 Node-RED를 설치하여 해결할 수 있었습니다. (관련은 없지만 이유없이 해결됬다.)

- 이후에도 다시 노드에 not running과 저 오류메세지가 떴었는데, 플로우를 재생성했더니 다시 작동하는것으로 봐서 재설치, 재설정 과정을 통해서 해결된듯싶다.
- nodejs와 node-red 재설치도 그 방법중 하나

</details>

최신 버전의 Node.js와 Node-RED 설치:

```bash
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
```

설치 완료 후 Node-RED 실행:

![Node-RED 설치 완료](https://github.com/user-attachments/assets/e79fa86f-0af2-4ad4-a2ee-040d0e6c8bdc)

> 💡 **팁**: `~/.node-red` 디렉토리에서 Node-RED 관련 파일을 확인할 수 있습니다.

![Node-RED 모듈 폴더](https://github.com/user-attachments/assets/f15ee0da-782e-46e1-8c46-d676d72a61fe)
![Node-RED 모듈 상세](https://github.com/user-attachments/assets/b64c251f-c515-4c71-9a51-07ad47973763)

### 2.2. GPIO LED 실습

1. `http://127.0.0.1:1880/`에 접속하여 Node-RED 플로우 페이지 열기
1-1. node-red pallete에서 iiot2k/node-red-gpiox를 설치함.

<img width="800" alt="05" src="https://github.com/user-attachments/assets/fb5291f1-3d0b-4257-825d-e3eb59e31eb4">

2. 다음과 같이 플로우 구성:

- 전체 플로우
<img width="800" alt="23" src="https://github.com/user-attachments/assets/624e0827-cb34-4c67-bbd9-c0bff3315135">

<br>

- rpi-gpio out node
<img width="700" alt="24" src="https://github.com/user-attachments/assets/7363c084-12f7-49f7-a12c-bc4f9754f43a">

<br>

- gpio digital output
<img width="700" alt="23" src="https://github.com/user-attachments/assets/855d53be-4992-4e19-aa18-d58909f0048b">
<br>

설정 방법:
- inject 노드의 payload를 boolean 타입으로 설정
- 0, 1 입력에 따라 LED on/off 제어

![GPIO LED 설정](https://github.com/user-attachments/assets/3da951f4-f9ff-4a3c-8153-ba3de2616ace)

https://github.com/user-attachments/assets/7929d5b2-b341-4cef-998f-b7ea0db7ee28

> 🎥 GPIO LED 제어 영상


### 2.3. DHT11 센서 데이터 읽기

> ⚠️ **주의**: Raspberry Pi 5에서는 `/dev/gpiomem` 호환성 문제로 직접적인 센서 정보 읽기가 어려울 수 있습니다.

대안으로 exec 노드를 사용하여 Python 가상환경에서 센서 데이터를 읽고 JSON으로 파싱합니다:

![Node-RED DHT11 데이터](https://github.com/user-attachments/assets/a29cd363-c162-43bd-802b-cd8d9917c81c)

debug 노드 출력:

![Node-RED Debug 출력](https://github.com/user-attachments/assets/c37ed8d9-1a59-4733-bd0c-dd6762e426da)

Python 코드:

```python
import time
import board
import adafruit_dht
import json

def read_sensor():
    try:
        dhtDevice = adafruit_dht.DHT11(board.D4)
        temperature_c = dhtDevice.temperature
        temperature_f = temperature_c * (9 / 5) + 32
        humidity = dhtDevice.humidity
        
        return json.dumps({
            "temperature_c": round(temperature_c, 1),
            "temperature_f": round(temperature_f, 1),
            "humidity": humidity
        })
    except RuntimeError as error:
        return json.dumps({"error": str(error)})
    except Exception as error:
        return json.dumps({"error": f"Unexpected error: {str(error)}"})
    finally:
        dhtDevice.exit()

print(read_sensor())
```

> 💡 **팁**: 브레드보드 없이 연결 시 내부 풀업 저항을 사용합니다.

## 3. 참고 자료

- [DHT11 센서 연결 가이드](https://intotherealworld.tistory.com/54)
- [Node-RED GPIO 오류 해결 방법](https://groups.google.com/g/node-red/c/EMkevIN_u08?pli=1)
- [Node.js와 Node-RED 설치 스크립트](https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
- [Node-RED 설치 가이드 1](https://blaxsior-repository.tistory.com/m/285)
- [Node-RED 설치 가이드 2](https://blaxsior-repository.tistory.com/m/283)

---

🎉 이것으로 Raspberry Pi 5에서 DHT11 센서를 사용한 온습도 측정과 Node-RED를 이용한 GPIO 제어 실습 보고서를 마칩니다.