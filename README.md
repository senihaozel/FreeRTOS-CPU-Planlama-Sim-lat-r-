#include <freertos/FreeRTOS.h>
#include <Arduino.h>

// 🧠 LED tanımları
#define LED1 16   // LED1 pini
#define LED2 15   // LED2 pini

// Görev fonksiyonları
void TaskLED1(void *pvParameters);
void TaskLED2(void *pvParameters);

void setup() {
  Serial.begin(115200);
  delay(1000);
  Serial.println("\n=== FreeRTOS Çoklu Görev LED Simülasyonu (Bağımsız LED'ler) ===\n");

  pinMode(LED1, OUTPUT);
  pinMode(LED2, OUTPUT);
  digitalWrite(LED1, LOW);
  digitalWrite(LED2, LOW);

  // 🔹 LED1 ve LED2 görevlerini oluştur
  // Her biri bağımsız olarak çalışacak
  xTaskCreate(TaskLED1, "TaskLED1", 1024, NULL, 1, NULL);
  xTaskCreate(TaskLED2, "TaskLED2", 1024, NULL, 1, NULL);
}

void loop() {
  // FreeRTOS görevleri yönetecek, burası boş
}

// 🔴 LED1 Görevi — Yavaş yanıp söner
void TaskLED1(void *pvParameters) {
  (void) pvParameters;
  for (;;) {
    digitalWrite(LED1, HIGH);
    Serial.println("[Task 1] 🔴 LED1 YANDI");
    vTaskDelay(pdMS_TO_TICKS(1500));  // 1.5 saniye açık

    digitalWrite(LED1, LOW);
    Serial.println("[Task 1] 🔴 LED1 SÖNDÜ");
    vTaskDelay(pdMS_TO_TICKS(1500));  // 1.5 saniye kapalı
  }
}

// 🟢 LED2 Görevi — Hızlı yanıp söner
void TaskLED2(void *pvParameters) {
  (void) pvParameters;
  for (;;) {
    digitalWrite(LED2, HIGH);
    Serial.println("[Task 2] 🟢 LED2 YANDI");
    vTaskDelay(pdMS_TO_TICKS(500));   // 0.5 saniye açık

    digitalWrite(LED2, LOW);
    Serial.println("[Task 2] 🟢 LED2 SÖNDÜ");
    vTaskDelay(pdMS_TO_TICKS(500));   // 0.5 saniye kapalı
  }
}
