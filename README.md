## Jetson nano (limo)

### MQTT 라이브러리 설치

```bash
pip3 install paho-mqtt
```

## Raspberrypi (donkey car)

### MQTT 라이브러리 설치

- MQTT install에 앞서 pip3 설치

```bash
sudo apt update
sudo apt install python3-pip
```

- MQTT install에 앞서 가상환경 설치

```bash
sudo apt update
sudo apt install python3-venv python3-pip
python3 -m venv myenv
source myenv/bin/activate
```

- MQTT 라이브러리 설치

```bash
pip3 install paho-mqtt
```

### vim 설치

```bash
sudo apt update
sudo apt install vim
```

### Jetson nano에서 MQTT 설치

- 우분투 업데이트

```bash
sudo apt update
```

- 저장소 추가

```bash
sudo add-apt-repository ppa:mosquitto-dev/mosquitto-ppa
```

- 다운로드 및 설치

```bash
sudo apt install mosquitto mosquitto-clients
```

- mosquitto 버전 확인

```bash
mosquitto -v
```

```bash
1752219188: mosquitto version 2.0.21 starting
1752219188: Using default config.
1752219188: Starting in local only mode. Connections will only be possible from clients running on this machine.
1752219188: Create a configuration file which defines a listener to allow remote access.
1752219188: For more details see https://mosquitto.org/documentation/authentication-methods/
1752219188: Opening ipv4 listen socket on port 1883.
1752219188: Error: Address already in use
1752219188: Opening ipv6 listen socket on port 1883.
1752219188: Error: Address already in use
```

- 테스트

```bash
mosquitto_sub -h localhost -t myTopic
```

```bash
mosquitto_pub -h localhost -t myTopic -m "First Message"
mosquitto_pub -h localhost -t myTopic -m "Second Message"
```

- 결과출력 (Jetson nano → 동일 Jetson nano의 다른 창에서 확인)

<img width="934" height="84" alt="image" src="https://github.com/user-attachments/assets/a64b8d69-830e-4708-bb3c-276f081719ad" />

<img width="934" height="69" alt="image" src="https://github.com/user-attachments/assets/56b5d837-8008-459d-9885-f6c1e7ca5fe1" />


### RaspberryPi에서 MQTT 설치

- 패키지 목록 업데이트

```bash
sudo apt-get update
```

- Mosquitto 및 관련 클라이언트 유틸리티 설치

```bash
sudo apt-get install -y mosquitto mosquitto-clients
```

- Mosquitto 서비스 활성화 및 시작

```bash
sudo systemctl enable mosquitto
sudo systemctl start mosquitto
```

### Jetson nano → RaspberryPi ping 테스트 (네트워크 연결 확인)

- Jetson 터미널

```bash
ping 192.168.40.34 # 라즈베리파이 ip 주소 입력
```

```bash
jdy@nano:~/Desktop$ ping 192.168.40.34
PING 192.168.40.34 (192.168.40.34) 56(84) bytes of data.
64 bytes from 192.168.40.34: icmp_seq=1 ttl=64 time=4.34 ms
64 bytes from 192.168.40.34: icmp_seq=2 ttl=64 time=4.47 ms
...
```

- 젯슨 나노 → 라즈베리파이 네트워크 연결 정상 확인

### 라즈베리파이에서 mosquitto 브로커가 외부 접속 허용하도록 설정

- RaspberryPi 터미널

```bash
sudo nano /etc/mosquitto/conf.d/listener.conf
```

- 다음 내용 입력

```bash
listener 1883
allow_anonymous true
```

- 외부에서 포트 1883으로 접속 가능하게 함.
- 익명 사용자(테스트용)도 접속 가능하게 함.

- 저장 후 mosquitto 재시작

```bash
sudo systemctl restart mosquitto
```

### Jetson nano → RaspberryPi MQTT 연결 테스트

① 라즈베리파이에서 subscriber 실행

```bash
mosquitto_sub -h localhost -t v2v/hazard
```

② 젯슨 나노에서 publisher 실행

```bash
mosquitto_pub -h 192.168.2.252 -t v2v/hazard -m "First message"
```

- Jetson nano → RaspberryPi 확인

<img width="729" height="864" alt="image" src="https://github.com/user-attachments/assets/fa9678ec-4714-4b68-a037-3389415120e1" />

### JSON 메시지 구조 설계

```json
{
  "id": "limo_0001",
  "timestamp": 1721373825,
  "sender": "limo",
  "type": "obstacle",
  "action": "stop",
  "confidence": 0.87,
  "priority": "high"
}
```

| 필드명 | 설명 | 유형 |
| --- | --- | --- |
| id | 메시지 고유 식별자 | 문자열 (예: hazard_0001) |
| timestamp | 메시지 발행 시각 (유닉스 타임) | 정수형 |
| sender | 메시지 보낸 주체 | limo, donkey |
| type | 위험 종류 | obstacle, signal_light, sign, … |
| action | 뒷차의 반응 요구 | stop, bypass |
| confidence | YOLO가 인식한 신뢰도 | 0.0 ~ 1.0 |
| priority | 위험 우선도 | low, medium, high |

### 동키카 (Subscriber)

- 메시지를 수신해서 JSON을 json.loads()로 파싱
- action이나 priority에 따라 모터를 제어하도록 구현

- subscriber_json.py

```python
# -*- coding: utf-8 -*-
import paho.mqtt.client as mqtt
import json

def on_message(client, userdata, msg):
    data = json.loads(msg.payload.decode())
    print("[수신]", data)

    # action에 따라 제어
    if data["action"] == "stop":
        print(">>> 차량 정지")
        # motor.stop() 같은 함수 호출
    elif data["action"] == "bypass":
        print(">>> 차량 회피")

client = mqtt.Client()
client.connect("localhost", 1883, 60)  # 라즈베리파이에서 실행 시
client.subscribe("v2v/hazard")
client.on_message = on_message
client.loop_forever()
```

### LIMO (Publisher)

- YOLO로 얻은 type과 confidence 등을 포함
- JSON으로 메시지를 만들어 publish()로 보내기

- publisher_json.py

```python
# -*- coding: utf-8 -*- 
import paho.mqtt.client as mqtt
import json, time

client = mqtt.Client()
client.connect("**localhost 또는 라즈베리파이_IP**", 1883, 60)

msg = {
    "id": "limo_0001",
    "timestamp": 1721373825,
    "sender": "limo",
    "type": "construction",
    "action": "stop",
    "confidence": 0.87,
    "priority": "high"
}

client.publish("v2v/hazard", json.dumps(msg))
print("[송신] ", msg)
client.disconnect()

```

### paho-mqtt 설치

- 설치 명령어

```bash
pip3 install paho-mqtt
```

- 설치 확인

```bash
pip3 show paho-mqtt
```

### publisher, subscriber 코드 실행

```bash
python3 subscriber_json.py
```

```bash
python3 publisher_json.py
```

### 출력 결과물

<img width="809" height="864" alt="image" src="https://github.com/user-attachments/assets/5200fdaf-6b0c-4775-85bc-d0f999c60f26" />


- MQTT 송수신 성공!
