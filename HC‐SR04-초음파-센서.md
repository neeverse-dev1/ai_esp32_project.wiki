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

