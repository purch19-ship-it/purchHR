# purchHR — Live Heart Rate Monitor

หน้าเว็บแสดงชีพจรสดจากนาฬิกา Garmin แบบจอมอนิเตอร์ผู้ป่วย (กราฟ ECG + ตัวเลข BPM + เสียงบี๊บ) เปิดผ่าน GitHub Pages

## เวอร์ชันปัจจุบัน: Web Bluetooth (เชื่อมตรง ไม่ผ่าน server)

```
Garmin (เปิด Broadcast Heart Rate) ──Bluetooth──▶ Chrome/Edge บนคอม ──▶ index.html (กราฟ + BPM)
```

เวอร์ชันแรกส่งข้อมูลผ่าน Pulsoid → Cloudflare Worker (`pulsoid-proxy-v2`) แล้วเปลี่ยนเป็นเชื่อม Bluetooth ตรงจากเบราว์เซอร์
หน้านี้จึงไม่ต้องใช้ token และไม่ส่งข้อมูลออกนอกเครื่อง

## วิธีใช้
1. ที่นาฬิกา Garmin เปิด **Broadcast Heart Rate** (หรือ Broadcast During Activity)
2. เปิดหน้า GitHub Pages ของ repo นี้ด้วย **Chrome หรือ Edge** บนคอมที่มี Bluetooth (Firefox/Safari ยังไม่รองรับ Web Bluetooth)
3. กด **🔌 เชื่อมต่อนาฬิกา (Connect)** แล้วเลือกนาฬิกาจากรายการ
4. กดปุ่มเสียงเพื่อเปิดบี๊บ (เบราว์เซอร์ไม่ให้เล่นเสียงจนกว่าผู้ใช้จะกดอะไรสักอย่างก่อน)
5. เลิกใช้กด **❌ ตัดการเชื่อมต่อ**

## การทำงานแบบสั้น ๆ (`index.html` ไฟล์เดียว)
1. `connectBluetooth()` ขอเชื่อมอุปกรณ์ที่มีบริการมาตรฐาน `heart_rate` แล้วสมัครรับค่า `heart_rate_measurement`
2. `handleHeartRateData()` แปลงข้อมูลไบต์ที่นาฬิกาส่งมาเป็นตัวเลข BPM แล้วอัปเดตตัวเลขบนจอ
3. `drawECG()` วาดกราฟคลื่นแบบ ECG บน canvas วนทุกเฟรม ระยะห่างระหว่างยอดคลื่น = 60 / BPM วินาที
4. `playBeep()` สร้างเสียง 880 Hz ด้วย Web Audio ทุกครั้งที่ถึงจังหวะหัวใจ (เมื่อเปิดเสียง)
5. ถ้านาฬิกาหลุด (`gattserverdisconnected`) หน้าจอเปลี่ยนเป็นสีเทา (offline) จนกว่าจะกดเชื่อมต่อใหม่

## หมายเหตุ
- repo นี้เป็น **public** ห้าม commit token, key หรือ URL ส่วนตัวใด ๆ
- เป็นของเล่น/ใช้ดูเอง ไม่ใช่อุปกรณ์การแพทย์
