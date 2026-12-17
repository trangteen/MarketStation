[README.md](https://github.com/user-attachments/files/36485519/README.md)
# MarketStation# MarketStation สำหรับ ES3C28P

เวอร์ชันแรก ยังไม่เคยคอมไพล์หรือทดสอบบนบอร์ดจริง

## A. ทำไฟล์ .bin (ทำบนคอม)
1. แตกไฟล์ zip
2. github.com > New repository > ตั้งชื่อ `MarketStation` > Create
3. กด **uploading an existing file** แล้วลาก `platformio.ini` และโฟลเดอร์ `src` ขึ้นไป > Commit changes
4. **Add file > Create new file** ช่องชื่อไฟล์พิมพ์ `.github/workflows/build.yml`
   เปิด `build.yml` ด้วย Notepad / TextEdit ก๊อปทั้งหมดมาวาง > Commit changes
5. แท็บ **Actions** รอประมาณ 5–10 นาที
   - เครื่องหมายเขียว: เข้าไปในงานนั้น โหลด **MarketStation-firmware** ด้านล่าง แตก zip
   - กากบาทแดง: กดเข้าไป ก๊อปข้อความ error ส่งมาในแชท

## B. Backup ของเดิม
ติดตั้ง esptool (`pip install esptool`) แล้วรัน
- Windows: `python -m esptool --chip esp32s3 -p COM5 read_flash 0 0x1000000 backup.bin` (เปลี่ยน COM5 ให้ตรง)
- Mac: `python3 -m esptool --chip esp32s3 -p /dev/cu.usbmodem101 read_flash 0 0x1000000 backup.bin`

เก็บ backup.bin ไว้ ถ้าอยากกลับของเดิม แฟลชไฟล์นี้ที่ 0x0

## C. แฟลช
1. เสียบ USB-C ถ้าไม่เจอพอร์ต: กด BOOT ค้าง > กด RESET แล้วปล่อย > ปล่อย BOOT
2. เปิด https://espressif.github.io/esptool-js/ ใน Chrome หรือ Edge > Connect
3. Flash Address `0x0` > เลือก `MarketStation-merged.bin` > Program
4. เสร็จแล้วกด RESET

## D. ตั้งค่าครั้งแรก
1. มือถือต่อ WiFi `MarketStation` รหัส `12345678`
2. เปิด `http://192.168.4.1` ใส่ PIN ที่ขึ้นบนจอ
3. ใส่ WiFi บ้าน (2.4GHz) > บันทึก เครื่องจะรีสตาร์ต
4. ครั้งต่อไป ปัดไปหน้า Settings บนจอ จะเห็น IP และ PIN

## E. วิธีใช้
| ทำ | ผล |
|---|---|
| ปัดซ้าย/ขวา | เปลี่ยนหน้า: Home, Market, Clock, Weather, Calendar, Timer, Music, Settings |
| ปัดขึ้น/ลง ในหน้า Market | เปลี่ยนตัวหุ้น |
| แตะมุมซ้ายบน ในหน้า Market | ดูเป็นรายการ (แตะตัวไหน = ดูตัวนั้นตัวเดียว) |
| แตะมุมขวาบน หรือกดค้าง | ล็อกตัวนี้ / กลับไปสลับอัตโนมัติ |
| ปัดขึ้น/ลง ในปฏิทิน | เปลี่ยนเดือน |

- เพลง: สร้างโฟลเดอร์ `music` ใน microSD (FAT32) ใส่ไฟล์ .mp3 ชื่อภาษาอังกฤษ แล้วรีสตาร์ต
- วิทยุ: ลิงก์ `http://` เท่านั้น
- อัปเดตครั้งต่อไป: อัป `firmware.bin` จากหน้าตั้งค่าในมือถือ ไม่ต้องเสียบสาย

## ข้อจำกัดของเวอร์ชันนี้
- จอแสดงภาษาอังกฤษ ชื่อนัดและโน้ตให้พิมพ์อังกฤษ (ฟอนต์ไทยทำรอบหน้า)
- XAU, THAIGOLD และ Custom API ไม่มี % เปลี่ยนแปลง กราฟเริ่มสะสมหลังเปิดเครื่อง
- กำไร/ขาดทุน: หุ้น `.BK` คิดเป็นบาทตรงๆ ตัวอื่นถือว่าเป็น USD แล้วคูณ USD/THB
- สถานะ SET/US ดูจากเวลา ไม่รู้วันหยุดตลาด
- Yahoo ไม่ใช่ API ทางการ อาจดีเลย์หรือใช้ไม่ได้เป็นบางช่วง
- การเชื่อมต่อ HTTPS ไม่ได้ตรวจใบรับรอง และหน้าตั้งค่าเป็น HTTP ใช้ใน WiFi บ้านเท่านั้น
- ยังไม่มี Gemini (ไว้รอบหลัง)
