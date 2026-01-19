#include <WiFi.h>
#include <ESPAsyncWebServer.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// --- Configuration ---
const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";

// Motor A Pins (CW/CCW)
const int motor1Pin1 = 12;
const int motor1Pin2 = 13;
// Motor B Pin (CW only)
const int motor2Pin1 = 14;

// LCD Setup (Address 0x27 is common)
LiquidCrystal_I2C lcd(0x27, 16, 2);

AsyncWebServer server(80);

void setup() {
  Serial.begin(115200);

  // Initialize Pins
  pinMode(motor1Pin1, OUTPUT);
  pinMode(motor1Pin2, OUTPUT);
  pinMode(motor2Pin1, OUTPUT);
  
  // Stop motors initially
  digitalWrite(motor1Pin1, LOW);
  digitalWrite(motor1Pin2, LOW);
  digitalWrite(motor2Pin1, LOW);

  // Initialize LCD
  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("Welcome");

  // Connect to Wi-Fi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting to WiFi...");
  }
  Serial.println(WiFi.localIP());

  // Web Server Routes
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    String html = "<html><body><h1>ESP32 Motor Control</h1>";
    html += "<p>Motor 1: <a href='/m1cw'><button>Clockwise</button></a> ";
    html += "<a href='/m1ccw'><button>Anti-Clockwise</button></a></p>";
    html += "<p>Motor 2: <a href='/m2cw'><button>Clockwise</button></a></p>";
    html += "<p><a href='/stop'><button>STOP ALL</button></a></p></body></html>";
    request->send(200, "text/html", html);
  });

  server.on("/m1cw", HTTP_GET, [](AsyncWebServerRequest *request){
    digitalWrite(motor1Pin1, HIGH);
    digitalWrite(motor1Pin2, LOW);
    request->redirect("/");
  });

  server.on("/m1ccw", HTTP_GET, [](AsyncWebServerRequest *request){
    digitalWrite(motor1Pin1, LOW);
    digitalWrite(motor1Pin2, HIGH);
    request->redirect("/");
  });

  server.on("/m2cw", HTTP_GET, [](AsyncWebServerRequest *request){
    digitalWrite(motor2Pin1, HIGH);
    request->redirect("/");
  });

  server.on("/stop", HTTP_GET, [](AsyncWebServerRequest *request){
    digitalWrite(motor1Pin1, LOW);
    digitalWrite(motor1Pin2, LOW);
    digitalWrite(motor2Pin1, LOW);
    request->redirect("/");
  });

  server.begin();
}

void loop() {
  // The server runs in the background
}