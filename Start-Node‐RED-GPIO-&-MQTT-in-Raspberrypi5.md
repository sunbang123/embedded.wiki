## raspberrypi 5 mqtt practice

### 하드웨어 연결

<img width="400" alt="07" src="https://github.com/user-attachments/assets/71d295e0-9169-40e9-838a-1cabb5a5841c">

### 결과화면

<img width="600" alt="07" src="https://github.com/user-attachments/assets/edda7195-a5ea-4924-ac93-bc36ce0aef15">


### 코드

```
import time
import board
import adafruit_dht

dhtDevice = adafruit_dht.DHT11(board.D4)
temperature_c = dhtDevice.temperature        
temperature_f = temperature_c * (9 / 5) + 32    
humidity = dhtDevice.humidity
print("Temp: {:.1f} F / {:.1f} C    Humidity: {}% ".format(temperature_f, temperature_c, humidity))
time.sleep(2.0)
```

***

## Node-RED GPIO led practice

<img width="800" alt="13" src="https://github.com/user-attachments/assets/624e0827-cb34-4c67-bbd9-c0bff3315135">

https://github.com/user-attachments/assets/7929d5b2-b341-4cef-998f-b7ea0db7ee28

## 오류

노드 conetcing 오류가 뜨면 빨간색 점이 찍히면서 0, 또는 1을 출력했을때 아래의 오류가 찍힌다.

```
14 Oct 02:46:06 - [error] [rpi-gpio out:4f9480a235312ea2] nrgpio python command not running
```
오류를 구글에 검색해서 해결법이 적힌 글을 발견!
[참고글](https://groups.google.com/g/node-red/c/EMkevIN_u08?pli=1)

<img width="800" alt="image" src="https://github.com/user-attachments/assets/a6ef4b20-3c0d-4bcf-ad4a-ffa2a90cec78">




> "sudo apt-get update -y" 또는 "sudo apt-get upgrade -y" 를 사용하지 않았고 (이렇게 설치한 기존에 설치한걸 지웠습니다.)

```
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
```
위 명령어로 최신버전의 node-js와 node-red를 설치했더니 gpio노드 정상작동했습니다

(reference1)[https://blaxsior-repository.tistory.com/m/285]
(reference2)[https://blaxsior-repository.tistory.com/m/283]