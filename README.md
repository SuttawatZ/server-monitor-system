# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- ชื่อ-นามสกุล นายสุทธวัฒน์ ยะสุนทร (รหัสนักศึกษา 6814952016)

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   cd src
   docker-compose up -d
<img src="docs/screenshots/lab1-server1.png" width="700">
<img src="docs/screenshots/lab1-server2.png" width="700">  
<img src="docs/screenshots/dashboard-offline.png" width="700">
<img src="docs/screenshots/dashboard-online.png" width="700">