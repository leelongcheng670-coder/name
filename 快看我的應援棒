
const int buttonPin = 2;
const int outputD5 = 5;
const int outputD6 = 6;
const int inputD8 = 8;

// 燈光模式
int mode = 1;

// 按鈕狀態
int lastButtonState = HIGH;
int currentButtonState = HIGH;

unsigned long lastDebounceTime = 0;
unsigned long lastBlinkTime = 0;
unsigned long lastSerialTime = 0;

const unsigned long debounceDelay = 40;

bool blinkState = false;
int blinkStep = 0;

void setup() {
  Serial.begin(9600);

  pinMode(buttonPin, INPUT_PULLUP);
  pinMode(inputD8, INPUT_PULLUP);

  pinMode(outputD5, OUTPUT);
  pinMode(outputD6, OUTPUT);

  digitalWrite(outputD5, LOW);
  digitalWrite(outputD6, LOW);
}

void loop() {

  // ===== 按鈕控制 =====

  int reading = digitalRead(buttonPin);

  if (reading != lastButtonState) {
    lastDebounceTime = millis();
  }

  if (millis() - lastDebounceTime > debounceDelay) {

    if (reading != currentButtonState) {
      currentButtonState = reading;

      if (currentButtonState == LOW) {

        mode++;

        if (mode > 5) {
          mode = 1;
        }

        blinkState = false;
        blinkStep = 0;
        lastBlinkTime = millis();

        Serial.print("Mode = ");
        Serial.println(mode);
      }
    }
  }

  lastButtonState = reading;

  // ===== LED 燈光模式 =====

  switch (mode) {

    // Mode 1：左右交替閃爍
    case 1:

      if (millis() - lastBlinkTime >= 300) {

        lastBlinkTime = millis();
        blinkState = !blinkState;

        digitalWrite(outputD5, blinkState);
        digitalWrite(outputD6, !blinkState);
      }

      break;

    // Mode 2：同步閃爍
    case 2:

      if (millis() - lastBlinkTime >= 300) {

        lastBlinkTime = millis();
        blinkState = !blinkState;

        digitalWrite(outputD5, blinkState);
        digitalWrite(outputD6, blinkState);
      }

      break;

    // Mode 3：快速交替閃爍
    case 3:

      if (millis() - lastBlinkTime >= 100) {

        lastBlinkTime = millis();

        blinkStep++;

        if (blinkStep > 3) {
          blinkStep = 0;
        }

        digitalWrite(outputD5, blinkStep == 0);
        digitalWrite(outputD6, blinkStep == 2);
      }

      break;

    // Mode 4：兩顆 LED 常亮
    case 4:

      digitalWrite(outputD5, HIGH);
      digitalWrite(outputD6, HIGH);

      break;

    // Mode 5：全部熄滅
    case 5:

      digitalWrite(outputD5, LOW);
      digitalWrite(outputD6, LOW);

      break;
  }

  // ===== D8 輸入讀取 =====

  if (millis() - lastSerialTime >= 500) {

    lastSerialTime = millis();

    int stateD8 = digitalRead(inputD8);

    Serial.print("D8 = ");
    Serial.println(stateD8);
  }
}
