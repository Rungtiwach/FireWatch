# Database Design (ER-Diagram)

## 1. ภาพรวมฐานข้อมูล

ฐานข้อมูลของระบบ **FireWatch** ออกแบบมาเพื่อรองรับการจัดเก็บข้อมูลผู้ใช้งาน ข้อมูลสถานีเกตเวย์ ข้อมูลโหนดเซนเซอร์ ค่าที่ตรวจวัดได้จากเซนเซอร์ ผลการวิเคราะห์ความเสี่ยงไฟป่า ข้อมูลเหตุการณ์ การแจ้งเตือน รวมถึงการจัดการและตรวจสอบการทำงานของระบบ

ฐานข้อมูลประกอบด้วยทั้งหมด **13 ตาราง** ดังนี้

| ลำดับ | ชื่อตาราง (Table Name) | รายละเอียด |
|:---:|---|---|
| 1 | `USERS` | ข้อมูลผู้ใช้งานและเจ้าหน้าที่ |
| 2 | `USER_SUBSCRIPTIONS` | การติดตามพื้นที่ของผู้ใช้ |
| 3 | `GATEWAYS` | ข้อมูลสถานีเกตเวย์ LoRa |
| 4 | `NODES` | ข้อมูลโหนดเซนเซอร์ภาคสนาม |
| 5 | `SENSOR_READINGS` | บันทึกค่าเซนเซอร์ |
| 6 | `RISK_ASSESSMENTS` | ผลการประเมินความเสี่ยง Fuzzy Logic |
| 7 | `INCIDENTS` | ข้อมูลเหตุการณ์ผิดปกติ |
| 8 | `NOTIFICATIONS` | ข้อความแจ้งเตือน |
| 9 | `ALERT_DELIVERY_LOGS` | ประวัติการส่งแจ้งเตือน |
| 10 | `FUZZY_SETTINGS` | เกณฑ์การคำนวณความเสี่ยง |
| 11 | `CONFIG_HISTORY` | ประวัติการแก้ไขการตั้งค่า |
| 12 | `MAINTENANCE_LOGS` | บันทึกการบำรุงรักษาอุปกรณ์ |
| 13 | `ARTICLES` | บทความคู่มือความปลอดภัย |

## 2. รายละเอียดโครงสร้างตาราง (Table Structure)

### 2.1 USERS — ข้อมูลผู้ใช้งานและเจ้าหน้าที่

จัดเก็บข้อมูลบัญชีผู้ใช้งานทั่วไปและเจ้าหน้าที่ รวมถึงข้อมูลสำหรับเข้าสู่ระบบ สิทธิ์การใช้งาน และสถานะบัญชี

| Field | Type | Size | Key | Null | Description |
|---|---|:---:|:---:|:---:|---|
| `user_id` | INT | 11 | PK | No | รหัสผู้ใช้งาน (Auto Increment) |
| `name` | VARCHAR | 100 | - | No | ชื่อ-นามสกุลผู้ใช้งานหรือเจ้าหน้าที่ |
| `email` | VARCHAR | 150 | UK | No | อีเมลสำหรับเข้าสู่ระบบและกู้คืนรหัสผ่าน |
| `password_hash` | VARCHAR | 255 | - | No | รหัสผ่านที่เข้ารหัสแล้ว (เช่น bcrypt) |
| `role` | ENUM | - | - | No | สิทธิ์การใช้งาน (user, admin, super_admin) |
| `fcm_token` | VARCHAR | 255 | - | Yes | Token สำหรับส่ง Online Push Notification (FCM) |
| `is_active` | BOOLEAN | 1 | - | No | สถานะบัญชี (1 = ใช้งานอยู่, 0 = ถูกระงับ) |
| `created_at` | DATETIME | - | - | No | วันและเวลาที่สร้างบัญชี |

### 2.2 USER_SUBSCRIPTIONS — การติดตามพื้นที่ของผู้ใช้

จัดเก็บรายการพื้นที่ที่ผู้ใช้งานเลือกติดตาม เพื่อรับการแจ้งเตือนเมื่อพื้นที่มีระดับความเสี่ยงตามเงื่อนไขที่กำหนด

| Field | Type | Size | Key | Null | Description |
|---|---|:---:|:---:|:---:|---|
| `sub_id` | INT | 11 | PK | No | รหัสรายการติดตาม (Auto Increment) |
| `user_id` | INT | 11 | FK | No | รหัสผู้ใช้ อ้างอิง USERS.user_id |
| `node_id` | VARCHAR | 20 | FK | No | รหัสโหนดที่ติดตาม อ้างอิง NODES.node_id |
| `min_risk_level` | ENUM | - | - | No | ระดับความเสี่ยงขั้นต่ำที่ต้องการรับแจ้งเตือน (MEDIUM, HIGH, CRITICAL) |

### 2.3 GATEWAYS — ข้อมูลสถานีเกตเวย์ LoRa

จัดเก็บข้อมูลสถานีเกตเวย์ที่ทำหน้าที่รับข้อมูลจากโหนดเซนเซอร์ผ่านเครือข่าย LoRa และส่งต่อข้อมูลเข้าสู่ระบบผ่าน MQTT

| Field | Type | Size | Key | Null | Description |
|---|---|:---:|:---:|:---:|---|
| `gateway_id` | VARCHAR | 20 | PK | No | รหัสสถานีเกตเวย์ (เช่น GW-01) |
| `model` | VARCHAR | 50 | - | No | รุ่นฮาร์ดแวร์ (เช่น RAK7268 (SX1302)) |
| `frequency_mhz` | FLOAT | - | - | No | ความถี่คลื่น LoRa (เช่น 923.2 MHz) |
| `spreading_factor` | INT | 2 | - | No | ค่า Spreading Factor (เช่น 7–12) |
| `mqtt_broker` | VARCHAR | 150 | - | No | ที่อยู่เซิร์ฟเวอร์ MQTT Broker |
| `status` | ENUM | - | - | No | สถานะการเชื่อมต่อ (online, offline) |
| `last_seen` | DATETIME | - | - | Yes | วันและเวลาที่เชื่อมต่อล่าสุด |

### 2.4 NODES — ข้อมูลโหนดเซนเซอร์ภาคสนาม

จัดเก็บข้อมูลโหนดเซนเซอร์ที่ติดตั้งตามพื้นที่ต่าง ๆ รวมถึงพิกัดตำแหน่ง สถานะการทำงาน และข้อมูลเกตเวย์ที่รับสัญญาณ

| Field | Type | Size | Key | Null | Description |
|---|---|:---:|:---:|:---:|---|
| `node_id` | VARCHAR | 20 | PK | No | รหัสโหนดเซนเซอร์ (เช่น FW-NODE-03) |
| `gateway_id` | VARCHAR | 20 | FK | No | รหัสเกตเวย์ที่รับสัญญาณ อ้างอิง GATEWAYS.gateway_id |
| `area_name` | VARCHAR | 100 | - | No | ชื่อพื้นที่ติดตั้ง (เช่น อ่างหลวง, คณะ ICT) |
| `latitude` | DECIMAL | 10,6 | - | No | พิกัดละติจูด |
| `longitude` | DECIMAL | 10,6 | - | No | พิกัดลองจิจูด |
| `battery_pct` | INT | 3 | - | No | ปริมาณแบตเตอรี่คงเหลือ (0–100%) |
| `status` | ENUM | - | - | No | สถานะการทำงาน (online, offline) |
| `last_seen` | DATETIME | - | - | Yes | วันและเวลาที่ส่งข้อมูลล่าสุด |

### 2.5 SENSOR_READINGS — บันทึกค่าเซนเซอร์

จัดเก็บข้อมูลที่ได้รับจากเซนเซอร์แต่ละโหนด เพื่อนำไปใช้ติดตามสภาพแวดล้อมและวิเคราะห์ความเสี่ยงไฟป่า

| Field | Type | Size | Key | Null | Description |
|---|---|:---:|:---:|:---:|---|
| `reading_id` | BIGINT | 20 | PK | No | รหัสบันทึกค่าเซนเซอร์ (Auto Increment) |
| `node_id` | VARCHAR | 20 | FK | No | รหัสโหนด อ้างอิง NODES.node_id |
| `temperature` | FLOAT | - | - | No | อุณหภูมิ (°C) |
| `humidity` | FLOAT | - | - | No | ความชื้นสัมพัทธ์ (%) |
| `gas_smoke_ppm` | FLOAT | - | - | No | ค่าก๊าซและควัน (ppm) |
| `co_ppm` | FLOAT | - | - | No | ค่าก๊าซคาร์บอนมอนอกไซด์ CO (ppm) |
| `pm25_ugm3` | FLOAT | - | - | No | ค่าฝุ่นละออง PM2.5 (µg/m³) |
| `wind_speed_ms` | FLOAT | - | - | No | ความเร็วลม (m/s) |
| `wind_direction_deg` | FLOAT | - | - | No | ทิศทางลม (0–360°) |
| `recorded_at` | DATETIME | - | - | No | วันและเวลาที่บันทึกข้อมูล |

### 2.6 RISK_ASSESSMENTS — ผลการประเมินความเสี่ยง Fuzzy Logic

จัดเก็บผลการประเมินความเสี่ยงไฟป่าที่ได้จากการประมวลผลด้วย Fuzzy Logic โดยบันทึกคะแนนความเสี่ยง ระดับความเสี่ยง และสาเหตุประกอบการประเมิน

| Field | Type | Size | Key | Null | Description |
|---|---|:---:|:---:|:---:|---|
| `assessment_id` | BIGINT | 20 | PK | No | รหัสผลการประเมิน (Auto Increment) |
| `node_id` | VARCHAR | 20 | FK | No | รหัสโหนด อ้างอิง NODES.node_id |
| `centroid_score` | FLOAT | - | - | No | คะแนนความเสี่ยงจากวิธี Centroid (0–100) |
| `risk_level` | ENUM | - | - | No | ระดับความเสี่ยง (LOW, MEDIUM, HIGH, CRITICAL) |
| `reason_summary` | TEXT | - | - | Yes | คำอธิบายสาเหตุที่ทำให้เกิดระดับความเสี่ยงนั้น |
| `evaluated_at` | DATETIME | - | - | No | วันและเวลาที่ประมวลผล |

### 2.7 INCIDENTS — ข้อมูลเหตุการณ์ผิดปกติ

จัดเก็บข้อมูลเหตุการณ์ผิดปกติที่ตรวจพบจากโหนดเซนเซอร์ รวมถึงสถานะการตรวจสอบและเจ้าหน้าที่ผู้รับผิดชอบในการยืนยันเหตุการณ์

| Field | Type | Size | Key | Null | Description |
|---|---|:---:|:---:|:---:|---|
| `incident_id` | VARCHAR | 20 | PK | No | รหัสเหตุการณ์ (เช่น INC-2026-089) |
| `node_id` | VARCHAR | 20 | FK | No | รหัสโหนดที่เกิดเหตุ อ้างอิง NODES.node_id |
| `verified_by` | INT | 11 | FK | Yes | รหัสเจ้าหน้าที่ผู้ตรวจสอบ อ้างอิง USERS.user_id |
| `title` | VARCHAR | 150 | - | No | หัวข้อเหตุการณ์ผิดปกติ |
| `risk_level` | ENUM | - | - | No | ระดับความเสี่ยง (MEDIUM, HIGH, CRITICAL) |
| `status` | ENUM | - | - | No | สถานะเหตุการณ์ (anomaly, verifying, confirmed, resolved) |
| `sensor_snapshot` | JSON | - | - | Yes | ค่าเซนเซอร์ทั้ง 7 ค่า ณ วินาทีที่เกิดเหตุ |
| `detected_at` | DATETIME | - | - | No | วันและเวลาที่ตรวจพบเหตุการณ์ |

### 2.8 NOTIFICATIONS — ข้อความแจ้งเตือน

จัดเก็บข้อความแจ้งเตือนที่ระบบสร้างขึ้นจากเหตุการณ์หรือระดับความเสี่ยง เพื่อใช้เป็นข้อมูลสำหรับการส่งการแจ้งเตือนไปยังผู้ใช้งาน

| Field | Type | Size | Key | Null | Description |
|---|---|:---:|:---:|:---:|---|
| `notification_id` | INT | 11 | PK | No | รหัสข้อความแจ้งเตือน (Auto Increment) |
| `incident_id` | VARCHAR | 20 | FK | Yes | รหัสเหตุการณ์ที่เกี่ยวข้อง อ้างอิง INCIDENTS.incident_id |
| `title` | VARCHAR | 150 | - | No | หัวข้อการแจ้งเตือน |
| `message` | TEXT | - | - | No | เนื้อหาข้อความแจ้งเตือน |
| `risk_level` | ENUM | - | - | No | ระดับความเสี่ยง (LOW, MEDIUM, HIGH, CRITICAL) |
| `created_at` | DATETIME | - | - | No | วันและเวลาที่สร้างการแจ้งเตือน |

### 2.9 ALERT_DELIVERY_LOGS — ประวัติการส่งแจ้งเตือน

จัดเก็บประวัติการส่งข้อความแจ้งเตือนไปยังผู้ใช้งานแต่ละราย เพื่อตรวจสอบสถานะและเวลาที่ระบบดำเนินการส่งข้อความ

| Field | Type | Size | Key | Null | Description |
|---|---|:---:|:---:|:---:|---|
| `log_id` | INT | 11 | PK | No | รหัสบันทึกการส่ง (Auto Increment) |
| `notification_id` | INT | 11 | FK | No | รหัสแจ้งเตือน อ้างอิง NOTIFICATIONS.notification_id |
| `user_id` | INT | 11 | FK | No | รหัสผู้รับ อ้างอิง USERS.user_id |
| `delivery_status` | ENUM | - | - | No | สถานะการส่ง (sent, pending, failed) |
| `sent_at` | DATETIME | - | - | No | วันและเวลาที่ระบบส่งข้อความ |

### 2.10 FUZZY_SETTINGS — เกณฑ์การคำนวณความเสี่ยง

จัดเก็บค่าการตั้งค่าและเกณฑ์ของตัวแปรเซนเซอร์ที่ใช้ในการประเมินระดับความเสี่ยงด้วย Fuzzy Logic เพื่อให้ผู้ดูแลระบบสามารถกำหนดค่าที่ใช้ในการวิเคราะห์ได้

| Field | Type | Size | Key | Null | Description |
|---|---|:---:|:---:|:---:|---|
| `setting_id` | INT | 11 | PK | No | รหัสการตั้งค่า (Auto Increment) |
| `param_name` | VARCHAR | 50 | UK | No | ชื่อตัวแปรเซนเซอร์ (เช่น CO, PM2.5, Temperature) |
| `low_max` | FLOAT | - | - | No | ค่าสูงสุดของช่วงระดับ Low |
| `med_min` | FLOAT | - | - | No | ค่าต่ำสุดของช่วงระดับ Medium |
| `med_max` | FLOAT | - | - | No | ค่าสูงสุดของช่วงระดับ Medium |
| `high_min` | FLOAT | - | - | No | ค่าต่ำสุดของช่วงระดับ High |
| `cooldown_minutes` | INT | 5 | - | No | ระยะเวลาป้องกันแจ้งเตือนซ้ำ (นาที) |

### 2.11 CONFIG_HISTORY — ประวัติการแก้ไขการตั้งค่า (Audit Log)

จัดเก็บประวัติการเปลี่ยนแปลงค่าการตั้งค่าของระบบ โดยบันทึกผู้ดูแลระบบที่ดำเนินการ ค่าเดิม ค่าใหม่ และวันเวลาที่แก้ไข เพื่อใช้ตรวจสอบย้อนหลัง

| Field | Type | Size | Key | Null | Description |
|---|---|:---:|:---:|:---:|---|
| `history_id` | INT | 11 | PK | No | รหัสประวัติการแก้ไข (Auto Increment) |
| `setting_id` | INT | 11 | FK | No | รหัสการตั้งค่าที่ถูกแก้ อ้างอิง FUZZY_SETTINGS.setting_id |
| `changed_by` | INT | 11 | FK | No | รหัสแอดมินผู้แก้ไข อ้างอิง USERS.user_id |
| `old_value` | VARCHAR | 100 | - | No | ค่าเดิมก่อนแก้ไข |
| `new_value` | VARCHAR | 100 | - | No | ค่าใหม่หลังแก้ไข |
| `changed_at` | DATETIME | - | - | No | วันและเวลาที่ทำการแก้ไข |

### 2.12 MAINTENANCE_LOGS — บันทึกการบำรุงรักษาอุปกรณ์

จัดเก็บข้อมูลการบำรุงรักษาโหนดเซนเซอร์ รวมถึงรายละเอียดงาน ผู้รับผิดชอบ สถานะงาน และวันที่กำหนดดำเนินการ

| Field | Type | Size | Key | Null | Description |
|---|---|:---:|:---:|:---:|---|
| `task_id` | INT | 11 | PK | No | รหัสงานบำรุงรักษา (Auto Increment) |
| `node_id` | VARCHAR | 20 | FK | No | รหัสโหนดที่ซ่อมบำรุง อ้างอิง NODES.node_id |
| `assigned_to` | INT | 11 | FK | No | รหัสเจ้าหน้าที่ผู้รับผิดชอบ อ้างอิง USERS.user_id |
| `task_title` | VARCHAR | 150 | - | No | หัวข้องาน (เช่น ทำความสะอาดเซนเซอร์, เช็กแบตเตอรี่) |
| `status` | ENUM | - | - | No | สถานะงาน (in_progress, completed) |
| `scheduled_date` | DATE | - | - | No | วันที่กำหนดดำเนินการ |

### 2.13 ARTICLES — บทความคู่มือความปลอดภัย

จัดเก็บบทความและเนื้อหาคู่มือความปลอดภัยสำหรับผู้ใช้งาน เช่น คำแนะนำในการป้องกันไฟป่า การปฏิบัติตนเมื่อพบเหตุการณ์ไฟป่า และการรับมือกับควันและฝุ่น PM2.5

| Field | Type | Size | Key | Null | Description |
|---|---|:---:|:---:|:---:|---|
| `article_id` | INT | 11 | PK | No | รหัสบทความ (Auto Increment) |
| `category` | VARCHAR | 100 | - | No | หมวดหมู่ (4 หมวดหมู่หลักของ Safety Guide) |
| `title` | VARCHAR | 200 | - | No | ชื่อบทความ |
| `content` | TEXT | - | - | No | เนื้อหาบทความฉบับเต็ม |
| `important_notice` | TEXT | - | - | Yes | ข้อความเน้นเตือนสำคัญ (Important Notice) |
| `updated_at` | DATETIME | - | - | No | วันและเวลาที่ปรับปรุงบทความล่าสุด |

---

## 3. ความสัมพันธ์ระหว่างตาราง (Table Relationships)

ตารางในฐานข้อมูล FireWatch เชื่อมโยงกันผ่าน Primary Key (PK) และ Foreign Key (FK) เพื่อให้สามารถจัดเก็บและเรียกใช้ข้อมูลที่เกี่ยวข้องกันได้อย่างเป็นระบบ

| ลำดับ | ตารางหลัก (Parent Table) | ตารางที่เกี่ยวข้อง (Child Table) | Foreign Key | ความสัมพันธ์ |
|:---:|---|---|---|---|
| 1 | USERS | USER_SUBSCRIPTIONS | user_id | 1:N |
| 2 | NODES | USER_SUBSCRIPTIONS | node_id | 1:N |
| 3 | GATEWAYS | NODES | gateway_id | 1:N |
| 4 | NODES | SENSOR_READINGS | node_id | 1:N |
| 5 | NODES | RISK_ASSESSMENTS | node_id | 1:N |
| 6 | NODES | INCIDENTS | node_id | 1:N |
| 7 | USERS | INCIDENTS | verified_by | 1:N (Optional) |
| 8 | INCIDENTS | NOTIFICATIONS | incident_id | 1:N (Optional) |
| 9 | NOTIFICATIONS | ALERT_DELIVERY_LOGS | notification_id | 1:N |
| 10 | USERS | ALERT_DELIVERY_LOGS | user_id | 1:N |
| 11 | FUZZY_SETTINGS | CONFIG_HISTORY | setting_id | 1:N |
| 12 | USERS | CONFIG_HISTORY | changed_by | 1:N |
| 13 | NODES | MAINTENANCE_LOGS | node_id | 1:N |
| 14 | USERS | MAINTENANCE_LOGS | assigned_to | 1:N |

**คำอธิบายความสัมพันธ์**

- **1:N (One-to-Many):** ข้อมูลหนึ่งรายการในตารางหลักสามารถเชื่อมโยงกับข้อมูลหลายรายการในตารางที่เกี่ยวข้องได้
- **Optional:** ความสัมพันธ์ที่สามารถไม่มีข้อมูลอ้างอิงได้ เนื่องจาก Foreign Key อนุญาตให้เป็น NULL

## 4. คำอธิบายสัญลักษณ์และคีย์ (Keys & Constraints)

| สัญลักษณ์ | ชื่อเต็ม | ความหมาย |
|:---:|---|---|
| PK | Primary Key | คีย์หลัก ใช้ระบุข้อมูลแต่ละรายการให้ไม่ซ้ำกัน |
| FK | Foreign Key | คีย์นอก ใช้เชื่อมโยงข้อมูลระหว่างตาราง |
| UK | Unique Key | คีย์ที่กำหนดให้ข้อมูลในฟิลด์ไม่ซ้ำกัน |
| - | None | ไม่มีการกำหนดคีย์เพิ่มเติม |
| No | NOT NULL | ฟิลด์ต้องมีข้อมูล ไม่สามารถเป็น NULL ได้ |
| Yes | NULL | ฟิลด์สามารถไม่มีข้อมูลได้ |

---

## 5. ER-Diagram

แผนภาพ Entity Relationship Diagram (ER-Diagram) แสดงโครงสร้างฐานข้อมูลของระบบ FireWatch โดยแสดงเอนทิตี (Entities) คุณลักษณะ (Attributes) และความสัมพันธ์ (Relationships) ระหว่างตารางทั้ง 13 ตาราง

**ER-Diagram:**

![FireWatch ER-Diagram](Documents/Diagrams/ER-Diagram.png)

---

*FireWatch — Forest Fire Monitoring and Risk Alert System.*
