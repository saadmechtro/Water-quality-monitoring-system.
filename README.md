# Water-quality-monitoring-system.
#include <WiFi.h>
#include <HTTPClient.h>

// ===== YAHAN APNI DETAILS LIKHO =====
const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";
String firebaseURL = "https://YOUR-PROJECT-default-rtdb.firebaseio.com/water.json";
// ====================================

#define TDS_PIN 34
#define TURBIDITY_PIN 35

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);
  Serial.print("Connecting to WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi Connected!");
  Serial.println(WiFi.localIP());
}

float readTDS() {
  int raw = analogRead(TDS_PIN);
  float voltage = raw * 3.3 / 4095.0;
  float tds = (133.42 * voltage * voltage * voltage
              - 255.86 * voltage * voltage
              + 857.39 * voltage) * 0.5;
  if (tds < 0) tds = 0;
  return tds;
}

float readTurbidity() {
  int raw = analogRead(TURBIDITY_PIN);
  float voltage = raw * 3.3 / 4095.0;
  float ntu = -1120.4 * voltage * voltage + 5742.3 * voltage - 4352.9;
  if (ntu < 0) ntu = 0;
  if (ntu > 3000) ntu = 3000;
  return ntu;
}

void loop() {
  float tds = readTDS();
  float turbidity = readTurbidity();
  String status = (tds < 500 && turbidity < 5) ? "Safe" : "Unsafe";

  Serial.print("TDS: "); Serial.print(tds); Serial.print(" ppm  ");
  Serial.print("Turbidity: "); Serial.print(turbidity); Serial.print(" NTU  ");
  Serial.println(status);

  if (WiFi.status() == WL_CONNECTED) {
    HTTPClient http;
    http.begin(firebaseURL);
    http.addHeader("Content-Type", "application/json");
    String json = "{\"tds\":" + String(tds) +
                  ",\"turbidity\":" + String(turbidity) +
                  ",\"status\":\"" + status + "\"}";
    int code = http.PUT(json);
    Serial.println("Firebase Response: " + String(code));
    http.end();
  }
  delay(5000); // har 5 second baad reading
}