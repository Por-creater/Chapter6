# Arbitrary Image Style Transfer — Homework Chapter 6

## ชื่อ-นามสกุล และ รหัสนักศึกษา
- **ชื่อ:** นัฐวุฒิ สุนทโรวิทย์
- **รหัสนักศึกษา:** 6714951007

## ชื่อโมเดล AI ที่ใช้
**Arbitrary Image Stylization** (Style Prediction Network แบบ MobileNet-v2 + Transformer Network แบบ Separable Convolution) บน TensorFlow.js
- โค้ดและโมเดลต้นทาง: [reiinakano/arbitrary-image-stylization-tfjs](https://github.com/reiinakano/arbitrary-image-stylization-tfjs) (พอร์ตจากงานวิจัย Magenta "Exploring the structure of a real-time, arbitrary neural artistic stylization network")
- ไฟล์โมเดลที่โหลด: `https://reiinakano.com/arbitrary-image-stylization-tfjs/saved_model_style_js/model.json` และ `.../saved_model_transformer_separable_js/model.json`
- ไลบรารี: [TensorFlow.js 1.7.4](https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@1.7.4/dist/tf.min.js)

ต่อยอดจาก**แบบฝึกหัดที่ 2** (รันโมเดล AI บนเบราว์เซอร์ด้วย TensorFlow.js) โดยเปลี่ยนจาก MobileNet (จำแนกภาพ) เป็นโมเดลถ่ายทอดสไตล์ภาพ (Style Transfer)

## รายละเอียดการทำงานของแอปพลิเคชัน
ผู้ใช้อัปโหลด **รูปถ่าย** และ **รูปสไตล์** (เช่น ภาพวาดชื่อดัง) แล้วโมเดลสร้างภาพใหม่ที่มีเนื้อหาจากรูปถ่ายแต่ลายเส้นและสีแบบรูปสไตล์ ทั้งหมดประมวลผลบนเบราว์เซอร์ ไม่ใช้ API ภายนอก

ขั้นตอน:
1. โหลดโมเดล 2 ตัวเมื่อเปิดหน้าเว็บ
2. เลือกรูปถ่ายและรูปสไตล์ (ภาพถูกย่อไม่เกิน 400px เพื่อความเร็ว)
3. Style Network แปลงรูปสไตล์เป็นเวกเตอร์ 100 มิติ (style bottleneck)
4. ปรับ "ความแรงของสไตล์" ด้วยแถบเลื่อน (ผสมเวกเตอร์ของสไตล์กับของรูปถ่าย)
5. Transformer Network สร้างภาพผลลัพธ์ แสดงบน canvas และดาวน์โหลดเป็น PNG ได้

## วิธีติดตั้งและการรันโปรแกรม (Setup Instructions)
ไม่ต้องติดตั้ง Python package (ดู `requirements.txt`)

```bash
git clone <ลิงก์ repository ของคุณ>
cd Chapter6
python -m http.server 8000
```
(หรือ `npx http-server`) เปิดเบราว์เซอร์ไปที่ `http://localhost:8000` รอข้อความ "โหลดโมเดลสำเร็จ" เลือกรูปถ่ายกับรูปสไตล์ แล้วกด **สร้างภาพ (Stylize)** (ต้องต่ออินเทอร์เน็ตเพื่อโหลดไลบรารีและโมเดล)

## รูปภาพผลการทำงาน (Screenshots / Demo)
_แนบภาพหน้าจอผลลัพธ์ที่นี่_

<img width="1912" height="1079" alt="Screenshot 2026-12-18 130908" src="https://github.com/user-attachments/assets/11c32eba-c090-4cc6-aebd-f36c388550ae" />

