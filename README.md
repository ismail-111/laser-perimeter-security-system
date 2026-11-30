# laser-perimeter-security-system
Built an Arduino-based intrusion detection system using laser and LDR sensors with real-time alert mechanisms.
// Laser-Based Perimeter Intrusion Detection System (Arduino / Embedded C)

const int LDR_PIN       = A0; // voltage divider node between LDR and 10k resistor
const int LASER_EN_PIN  = 4;  // digital control pin for laser diode module
const int BUZZER_PIN    = 8;  // active alarm buzzer
const int STATUS_LED    = 13; // onboard intrusion indicator
const int RESET_BTN_PIN = 2;  // manual alarm reset button (active LOW)

int baselineAdc = 0;
int tripThreshold = 0;
bool alarmLatched = false;

int calibrateBaseline() {
  long total = 0;
  for (int i = 0; i < 50; i++) {
    total += analogRead(LDR_PIN);
    delay(10);
  }
  return (int)(total / 50);
}

void setup() {
  Serial.begin(115200);

  pinMode(LASER_EN_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(STATUS_LED, OUTPUT);
  pinMode(RESET_BTN_PIN, INPUT_PULLUP);

  // turn on laser emitter and wait for LDR stabilization
  digitalWrite(LASER_EN_PIN, HIGH);
  delay(500);

  // auto-calibrate ambient + laser ADC baseline on startup
  baselineAdc = calibrateBaseline();
  tripThreshold = (int)(baselineAdc * 0.65f); // 35% drop triggers intrusion

  Serial.print("Calibrated Baseline ADC: ");
  Serial.print(baselineAdc);
  Serial.print(" | Trip Threshold: ");
  Serial.println(tripThreshold);
}

void loop() {
  int currentAdc = analogRead(LDR_PIN);

  // detect laser beam interruption
  if (currentAdc < tripThreshold && !alarmLatched) {
    alarmLatched = true;
    Serial.print("ALERT: Beam broken! ADC=");
    Serial.println(currentAdc);
  }

  // drive buzzer and LED while alarm is latched
  if (alarmLatched) {
    digitalWrite(STATUS_LED, HIGH);
    tone(BUZZER_PIN, 2400);
  } else {
    digitalWrite(STATUS_LED, LOW);
    noTone(BUZZER_PIN);
  }

  // check manual reset button once beam is restored
  if (digitalRead(RESET_BTN_PIN) == LOW && currentAdc >= tripThreshold) {
    alarmLatched = false;
    noTone(BUZZER_PIN);
    digitalWrite(STATUS_LED, LOW);
    Serial.println("System re-armed.");
    delay(300); // simple debounce
  }

  delay(5); // 200 Hz fast polling loop
}
