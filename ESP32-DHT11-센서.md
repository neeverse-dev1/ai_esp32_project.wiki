# ESP32 DHT11 센서 사용법

> ESP32에서 DHT11 센서를 사용하는 샘플 코드는 Arduino IDE 환경에서 가장 일반적으로 사용됩니다.

### **준비물:**

1. **ESP32 개발 보드:** (예: ESP32-DevKitC)

2. **DHT11 온도/습도 센서:**

3. **점퍼 와이어:**

4. **브레드보드 (선택 사항):**

5. **10kΩ 저항 (선택 사항):** DHT11 데이터 핀과 VCC 사이에 풀업 저항을 연결하면 안정성이 향상될 수 있습니다. (일부 DHT11 모듈에는 이미 내장되어 있습니다.)

### **회로 연결:**

  * **DHT11 VCC (또는 +):** ESP32 3.3V 또는 5V 핀 (DHT11 모듈에 따라 다름. 데이터 시트 확인)

  * **DHT11 GND (또는 -):** ESP32 GND 핀

  * **DHT11 Data (또는 Out):** ESP32의 아무 GPIO 핀 (예: GPIO 4)

  * **10kΩ 저항 (선택 사항):** DHT11 Data 핀과 VCC 핀 사이에 연결 (풀업 저항)

<img src="https://github.com/neeverse-dev1/ai_esp32_project/blob/main/images/esp32_dht11_circuit.png" width="640" height="480"/>

### **Arduino IDE 설정:**

1. **ESP32 Board Manager 설치:**

* Arduino IDE에서 `파일(File)` > `환경설정(Preferences)`으로 이동합니다.

* 추가적인 `보드 매니저 URLs(Additional Board Manager URLs)`에 다음 URL을 추가합니다:
* https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
  또는 https://dl.espressif.com/dl/package_esp32_index.json

* `도구(Tools)` > `보드(Board)` > `보드 매니저(Board Manager)`로 이동합니다.

* "esp32"를 검색하여 설치합니다.

2. **DHT 센서 라이브러리 설치:**

* `스케치(Sketch)` > `라이브러리 포함(Include Library)` > `라이브러리 관리(Manage Libraries...)`로 이동합니다.

* "DHT sensor"를 검색하여 Adafruit에서 제공하는 **"DHT sensor library"**를 설치합니다. (또는 `DHT`로 검색해서 `DHT sensor library by Adafruit` 설치)

* "Adafruit Unified Sensor" 라이브러리도 함께 설치해야 합니다. `"Adafruit Unified Sensor"`를 검색하여 설치합니다.

<img src="https://github.com/neeverse-dev1/ai_esp32_project/blob/main/images/esp32_dht11_lib.png" width="320" height="240"/>
<img src="https://github.com/neeverse-dev1/ai_esp32_project/blob/main/images/esp32_dht11_lib2.png" width="320" height="240"/>
