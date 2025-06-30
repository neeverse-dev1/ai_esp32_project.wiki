## HC-SR04 초음파 센서 사용방법

> HC-SR04 초음파 센서는 거리를 측정하는 데 널리 사용되는 센서입니다. ESP32와 함께 HC-SR04를 사용하는 샘플 소스 코드는 주로 Arduino IDE 환경에서 작성됩니다.



### **준비물:**

* ESP32 개발 보드 (예: ESP32 DEVKIT V1)

* HC-SR04 초음파 센서

* 점퍼 와이어

* USB 케이블 (ESP32 프로그래밍용)

* Arduino IDE

### **HC-SR04와 ESP32 연결:**

HC-SR04는 4개의 핀을 가지고 있습니다: VCC, GND, Trig (트리거), Echo (에코).

* **VCC** -> ESP32의 5V 또는 3.3V (HC-SR04는 보통 5V 작동이지만, ESP32는 3.3V 로직이므로 전압 레벨 변환기가 필요할 수 있습니다. 간단한 테스트에는 ESP32의 3.3V 핀에 연결하여도 작동하는 경우가 많습니다.)

* **GND** -> ESP32의 GND

* **Trig** -> ESP32의 GPIO 핀 (예: D5)

* **Echo** -> ESP32의 GPIO 핀 (예: D18)

<img src="https://github.com/neeverse-dev1/ai_esp32_project/blob/main/images/esp32_hc_sr04_circuit.png" width="640" height="480"/>


### **샘플코드**

```c++
// ESP32 HC-SR04 초음파 센서 샘플 코드

// Trig 핀과 Echo 핀이 연결된 ESP32 GPIO 핀 번호 정의
const int trigPin = 23; // Trig 핀을 ESP32 GPIO 23에 연결
const int echoPin = 22; // Echo 핀을 ESP32 GPIO 22에 연결

// 거리 측정을 위한 변수
long duration; // 초음파가 돌아오는 데 걸린 시간
int distanceCm; // 센서에서 측정된 거리 (cm)
int distanceInch; // 센서에서 측정된 거리 (인치)

void setup() {
  // 시리얼 통신 초기화 (결과를 PC에서 확인하기 위함)
  Serial.begin(115200);

  // Trig 핀은 출력으로 설정 (초음파 발사)
  pinMode(trigPin, OUTPUT);
  // Echo 핀은 입력으로 설정 (초음파 수신)
  pinMode(echoPin, INPUT);
}

void loop() {
  // Trig 핀을 LOW로 2 마이크로초 동안 유지하여 깨끗한 펄스 생성 준비
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  // Trig 핀을 HIGH로 10 마이크로초 동안 유지하여 초음파 발사
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW); // 초음파 발사 완료

  // Echo 핀의 HIGH 상태 지속 시간을 측정 (초음파가 반사되어 돌아오는 시간)
  duration = pulseIn(echoPin, HIGH);

  // 시간(마이크로초)을 거리(센티미터)로 변환
  // 소리의 속도는 약 343m/s 또는 0.0343cm/microsecond
  // 거리는 (시간 * 소리의 속도) / 2 (왕복 거리이므로 2로 나눔)
  distanceCm = duration * 0.0343 / 2;
  
  // 센티미터를 인치로 변환 (1인치 = 2.54cm)
  distanceInch = distanceCm / 2.54;

  // 시리얼 모니터에 결과 출력
  Serial.print("Distance: ");
  Serial.print(distanceCm);
  Serial.print(" cm");
  Serial.print(" | ");
  Serial.print(distanceInch);
  Serial.println(" inch");

  // 다음 측정을 위해 잠시 대기
  delay(1000); // 1초마다 측정
}
```
