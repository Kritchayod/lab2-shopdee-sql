# Lab 2: รายงานยอดขายผู้จัดการเขต (Shopdee)

## 1. วัตถุประสงค์
วิเคราะห์ยอดขาย ม.ค.–มี.ค. 2026 ด้วย SQL ตอบคำถามผู้จัดการเขต (สถานะออร์เดอร์, AOV, เทียบเป้า, ลูกค้าประจำ, Songkhla)

## 2. ข้อมูล
ไฟล์ `data/shopdee_w2.db` (SQLite) มี 3 ตาราง
- `orders` (1,907 แถว) order_id, order_date, customer_id, channel, category, amount, status
- `customers` (1,365 แถว) customer_id, signup_date, province, age_group
- `category_targets` (15 แถว) month, category, target_revenue

## 3. วิธีรันซ้ำ
1. เปิด `lab2_analysis.py` (หรือ Notebook) ใน Google Colab
2. ให้ไฟล์ `data/shopdee_w2.db` อยู่ในตำแหน่งเดิมของ repo (หรืออัปโหลด `week02_data.zip`)
3. กด Run all

## 4. นิยาม KPI
- **รายได้**: SUM(amount) เฉพาะ status = 'completed'
- **AOV**: รายได้ ÷ จำนวนออร์เดอร์ที่ completed
- **% เทียบเป้า**: รายได้จริง ÷ target_revenue × 100 (ต่ำกว่า 95% = below)
- **ลูกค้าประจำ**: ลูกค้าที่ซื้อ completed ตั้งแต่ 3 ครั้งขึ้นไป
- **อัตราการซื้อ (activation)**: ผู้สมัครปี 2026 ที่มีออร์เดอร์ completed ÷ ผู้สมัครทั้งหมด

## 5. ข้อค้นพบและข้อจำกัด
- สัดส่วนออร์เดอร์ที่ไม่สำเร็จลดจาก 10.0% (ม.ค.) เป็น 7.2% (มี.ค.)
- Electronics, Home, Grocery ต่ำกว่าเป้าเกิน 5% สองเดือนติด
- Songkhla มี.ค. ลด 5.6% สาเหตุหลักคือลูกค้าเดิมซื้อลดจาก 31 เป็น 21 คน
- ข้อจำกัด: ข้อมูลแค่ 3 เดือน และ Songkhla มีลูกค้าซื้อไม่ถึง 50 คนต่อเดือน
