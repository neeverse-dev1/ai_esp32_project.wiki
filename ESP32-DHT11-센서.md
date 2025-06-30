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

### 샘플코드 
```c++
#include "DHT.h" // DHT 센서 라이브러리 포함
#include "Adafruit_Sensor.h" // Adafruit 통합 센서 라이브러리 포함

// DHT11 센서가 연결된 ESP32 GPIO 핀 번호 정의
#define DHTPIN 4 

// DHT 센서의 타입 정의 (DHT11, DHT22, DHT21 중 선택)
#define DHTTYPE DHT11 // DHT 11

// DHT 객체 생성
// DHT dht(핀 번호, 센서 타입)
DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (보통 115200 bps 사용)
  Serial.println(F("DHT11 테스트!")); // 시작 메시지 출력

  dht.begin(); // DHT 센서 초기화
}

void loop() {
  // 측정 간 간격 (DHT11은 약 250ms가 필요하며, 2초 정도 권장)
  delay(2000); 

  // 습도 읽기
  float h = dht.readHumidity();
  // 온도 읽기 (섭씨)
  float t = dht.readTemperature();
  // 온도 읽기 (화씨) - 필요하다면 사용
  // float f = dht.readTemperature(true);

  // 센서 읽기 실패 여부 확인
  if (isnan(h) || isnan(t)) {
    Serial.println(F("DHT 센서에서 데이터를 읽는 데 실패했습니다!"));
    return;
  }

  // 시리얼 모니터에 값 출력
  Serial.print(F("습도: "));
  Serial.print(h);
  Serial.print(F("%  온도: "));
  Serial.print(t);
  Serial.println(F("°C"));

  // 필요하다면 화씨도 출력
  // Serial.print(F("  온도: "));
  // Serial.print(f);
  // Serial.println(F("°F"));
}
```

### 사용방법

1. 위 코드를 Arduino IDE에 복사하여 붙여넣습니다.

2. `DHTPIN` 정의를 실제 DHT11 센서의 데이터 핀이 연결된 ESP32 GPIO 핀 번호로 변경합니다.

3. `도구(Tools)` 메뉴에서 올바른 **ESP32 보드** (예: ESP32 Dev Module)를 선택합니다.

4. `도구(Tools)` 메뉴에서 ESP32가 연결된 **포트(Port)**를 선택합니다.

5. 업로드(Upload) 버튼을 클릭하여 코드를 ESP32에 업로드합니다.

6. 업로드가 완료되면 시리얼 모니터를 열고 (오른쪽 상단 돋보기 아이콘) 115200 보드 레이트로 설정합니다.

7. 시리얼 모니터에 DHT11 센서에서 읽은 온도와 습도 값이 주기적으로 표시되는 것을 확인할 수 있습니다.

이 코드를 통해 ESP32에서 DHT11 센서 데이터를 성공적으로 읽고 시리얼 모니터로 출력할 수 있습니다.