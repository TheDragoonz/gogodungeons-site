GO! GO! DUNGEONS! — เว็บไซต์ (วิธีที่ 3: หน้าเว็บอยู่บนโดเมนเรา, Apps Script เป็นหลังบ้าน)

ไฟล์ในโฟลเดอร์นี้
  index.html     หน้าแรก (เทรลเลอร์ / จุดเด่น / ฮีโร่ / ประวัติแพตช์)
  account.html   หน้าบัญชีผู้เล่น (คุยกับ Apps Script ผ่าน API_URL)
  config.js      ไฟล์เดียวที่ต้องแก้: API_URL และ YOUTUBE_ID
  CNAME          ชื่อโดเมน (ตอนนี้ใส่ไว้ play.thedragoonz.com)
  assets/        รูป ฟอนต์ และ trailer.mp4 (ใช้เมื่อยังไม่ใส่ YOUTUBE_ID)

1) Apps Script
   - Code.gs  = เนื้อหาจาก Code_copy.txt (เป็นโค้ด JavaScript ห้ามวาง HTML ลงไป)
   - index (ไฟล์ HTML) = เก็บไว้เหมือนเดิม (ลิงก์ /exec เดิมยังเปิดได้)
   - Deploy > Manage deployments > แก้ (รูปดินสอ) > Version: New version > Deploy
     Execute as: Me, Who has access: Anyone
   - ก๊อปลิงก์ Web app ที่ลงท้ายด้วย /exec

2) แก้ config.js
   API_URL: 'ลิงก์ /exec จากข้อ 1'
   YOUTUBE_ID: 'รหัสคลิป' (ส่วนหลัง v= เช่น youtube.com/watch?v=AbCdEf12345 -> 'AbCdEf12345')

3) GitHub Pages (ฟรี)
   - สร้าง repository ใหม่ เช่น gogodungeons-site (Public)
   - Add file > Upload files > ลากไฟล์ "ข้างใน" โฟลเดอร์นี้ทั้งหมดขึ้นไป (ไม่ใช่ตัวโฟลเดอร์) > Commit
   - Settings > Pages > Source: Deploy from a branch > main / (root) > Save
   - รอ 1-2 นาที จะได้ลิงก์ https://<ชื่อผู้ใช้>.github.io/gogodungeons-site/

4) โดเมนของเรา (เช่น play.thedragoonz.com)
   - ที่ผู้ให้บริการโดเมน (DNS) เพิ่ม record:
       Type: CNAME   Name: play   Value: <ชื่อผู้ใช้>.github.io
   - GitHub: Settings > Pages > Custom domain: play.thedragoonz.com > Save
   - รอ DNS (ไม่กี่นาทีถึงไม่กี่ชั่วโมง) แล้วติ๊ก Enforce HTTPS
   - ถ้าอยากใช้ชื่ออื่น แก้ไฟล์ CNAME ให้ตรงกันด้วย
