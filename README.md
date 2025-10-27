# 📚 SML AI Cloud - คู่มือการใช้งานฉบับสมบูรณ์

<div align="center">

![SML AI Cloud](https://img.shields.io/badge/SML%20AI%20Cloud-v2.0.0-6a1b9a?style=for-the-badge&labelColor=1565c0)
![Flutter](https://img.shields.io/badge/Flutter-3.x-00838f?style=for-the-badge&logo=flutter&logoColor=white)
![License](https://img.shields.io/badge/License-Proprietary-455a64?style=for-the-badge)

![Screens](https://img.shields.io/badge/Screens-88+-1565c0?style=for-the-badge&labelColor=283593)
![BLoCs](https://img.shields.io/badge/BLoCs-87-00838f?style=for-the-badge&labelColor=00695c)
![Languages](https://img.shields.io/badge/Languages-6-6a1b9a?style=for-the-badge&labelColor=4a148c)

**เวอร์ชัน:** 2.0.0
**วันที่อัพเดทล่าสุด:** 26 ตุลาคม 2025
**ระบบ:** SML AI Cloud ERP/POS System

[🚀 เริ่มต้นใช้งาน](#-เริ่มต้นใช้งาน) • [📖 คู่มือทั้งหมด](#-สารบัญคู่มือ) • [❓ FAQ](appendix/faq.md) • [🐛 Troubleshooting](appendix/troubleshooting.md)

</div>

---

## 🌟 เกี่ยวกับระบบ SML AI Cloud

**SML AI Cloud** เป็นระบบบริหารจัดการธุรกิจแบบครบวงจร (Enterprise Resource Planning / Point of Sale) ที่ถูกพัฒนาด้วย **Flutter Framework** รองรับการทำงานบน:

- 📱 **Mobile** (Android/iOS)
- 💻 **Desktop** (Windows/macOS/Linux)
- 🌐 **Web Browser** (Chrome, Edge, Safari, Firefox)

### ✨ คุณสมบัติหลัก

<table>
<thead>
<tr>
<th align="center">ระบบ</th>
<th>คุณสมบัติ</th>
<th align="center">จำนวนหน้าจอ</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">🛒<br><strong>Cart System</strong></td>
<td>ค้นหาและเลือกสินค้าด้วย AI Search</td>
<td align="center"><strong>3</strong></td>
</tr>
<tr>
<td align="center">📦<br><strong>Product Management</strong></td>
<td>จัดการสินค้า บาร์โค้ด BOM</td>
<td align="center"><strong>15+</strong></td>
</tr>
<tr>
<td align="center">💰<br><strong>Transaction</strong></td>
<td>ซื้อ/ขาย/สต็อก/การเงิน 14 ประเภท</td>
<td align="center"><strong>25+</strong></td>
</tr>
<tr>
<td align="center">📊<br><strong>Reports</strong></td>
<td>รายงาน Real-time ด้วย ClickHouse</td>
<td align="center"><strong>20+</strong></td>
</tr>
<tr>
<td align="center">⚙️<br><strong>Configuration</strong></td>
<td>ตั้งค่าระบบครบวงจร</td>
<td align="center"><strong>25+</strong></td>
</tr>
<tr>
<td align="center">👥<br><strong>Customer Management</strong></td>
<td>จัดการลูกค้า/ผู้จำหน่าย</td>
<td align="center"><strong>4</strong></td>
</tr>
</tbody>
</table>

### 🏗️ สถาปัตยกรรมระบบ

```
Frontend: Flutter 3.x (Dart 3.x) + BLoC Pattern (87 BLoCs)

Backend & Database:
├── ClickHouse - Product Search & Analytics
├── MongoDB Atlas - Cart Management & Real-time Sync
├── ObjectBox - Local Storage & Offline Mode
└── Firebase - Authentication & Cloud Functions
```

---

## 🚀 เริ่มต้นใช้งาน

### ขั้นตอนที่ 1: การเข้าสู่ระบบ

1. เปิดแอพพลิเคชัน SML AI Cloud
2. เลือกวิธีการเข้าสู่ระบบ:
   - 🔐 Google Account (แนะนำ)
   - 📧 Email & Password
   - 📱 OTP ผ่านโทรศัพท์
3. เลือกร้านค้าและสาขาที่ต้องการ

📖 **คู่มือละเอียด:** [การเข้าสู่ระบบ](docs/01-getting-started/02-login.md)

### ขั้นตอนที่ 2: ทำความรู้จักหน้าจอหลัก

ระบบประกอบด้วย **4 Tab หลัก**:

```
┌──────────────────────────────────────┐
│ Master │ Transaction │ Report │ Config│
│  (84)  │     (35)    │  (12)  │  (48) │
└──────────────────────────────────────┘
```

📖 **คู่มือละเอียด:** [หน้าจอหลักและการนำทาง](docs/01-getting-started/03-navigation.md)

### ขั้นตอนที่ 3: เริ่มใช้งานตามบทบาท

เลือกคู่มือตามบทบาทของคุณ:

- 👔 [คู่มือสำหรับพนักงานขาย](docs/07-user-guides/sales-staff.md)
- 📦 [คู่มือสำหรับเจ้าหน้าที่คลัง](docs/07-user-guides/warehouse-staff.md)
- 📊 [คู่มือสำหรับผู้จัดการ](docs/07-user-guides/manager.md)
- ⚙️ [คู่มือสำหรับผู้ดูแลระบบ](docs/07-user-guides/admin.md)

---

## 📑 สารบัญคู่มือ

### 📘 ส่วนที่ 1: เริ่มต้นใช้งาน

1. [ภาพรวมระบบ](docs/01-getting-started/01-overview.md)
2. [การเข้าสู่ระบบ](docs/01-getting-started/02-login.md)
3. [หน้าจอหลักและการนำทาง](docs/01-getting-started/03-navigation.md)
4. [Dashboard และข้อมูลเบื้องต้น](docs/01-getting-started/04-dashboard.md)

### 📗 ส่วนที่ 2: Tab Master - ข้อมูลหลัก (84 เมนู)

#### A. ข้อมูลสินค้า (Product Data)
1. [สินค้า (Product)](docs/02-master-tab/01-product.md)
2. [บาร์โค้ด (Barcode)](docs/02-master-tab/02-barcode.md)
3. [หน่วยนับ (Unit)](docs/02-master-tab/03-unit.md)
4. [พิมพ์ Label สินค้า](docs/02-master-tab/04-print-label.md)
5. [ขนาด/มิติสินค้า (Dimension)](docs/02-master-tab/05-dimension.md)
6. [BOM - Bill of Materials](docs/02-master-tab/06-bom.md)
7. [ชั้นวางสินค้า (Shelf)](docs/02-master-tab/07-shelf.md)
8. [ประวัติราคา (Price History)](docs/02-master-tab/08-price-history.md)

#### B. จัดหมวดหมู่สินค้า (Categorization)
9. [กลุ่มสินค้า (Product Group)](docs/02-master-tab/09-product-group.md)
10. [กลุ่มย่อย 1 (Sub Group 1)](docs/02-master-tab/10-sub-group-1.md)
11. [กลุ่มย่อย 2 (Sub Group 2)](docs/02-master-tab/11-sub-group-2.md)
12. [หมวดหมู่ (Category)](docs/02-master-tab/12-category.md)
13. [ยี่ห้อ (Brand)](docs/02-master-tab/13-brand.md)
14. [คลาส (Class)](docs/02-master-tab/14-class.md)
15. [เกรด (Grade)](docs/02-master-tab/15-grade.md)
16. [รุ่น (Model)](docs/02-master-tab/16-model.md)
17. [ลาย (Pattern)](docs/02-master-tab/17-pattern.md)
18. [ดีไซน์ (Design)](docs/02-master-tab/18-design.md)
19. [ประเภทสินค้า (Product Type)](docs/02-master-tab/19-product-type.md)

#### C. ลูกค้าและผู้จำหน่าย
20. [ลูกหนี้/ลูกค้า (Debtor)](docs/02-master-tab/20-debtor.md)
21. [กลุ่มลูกหนี้ (Debtor Group)](docs/02-master-tab/21-debtor-group.md)
22. [เจ้าหนี้/ผู้จำหน่าย (Creditor)](docs/02-master-tab/22-creditor.md)
23. [กลุ่มเจ้าหนี้ (Creditor Group)](docs/02-master-tab/23-creditor-group.md)

#### D. อื่นๆ (Others)
24. [พนักงาน (Employee)](docs/02-master-tab/24-employee.md)
25. [คลังสินค้า (Warehouse)](docs/02-master-tab/25-warehouse.md)
26. [สถานที่จัดเก็บ (Location)](docs/02-master-tab/26-location.md)
27. [และอื่นๆ...](docs/02-master-tab/README.md)

### 📙 ส่วนที่ 3: Tab Transaction - ธุรกรรม (35 เมนู)

#### A. การซื้อ (Purchase)
1. [ซื้อสินค้า (Purchase)](docs/03-transaction-tab/01-purchase.md)
2. [ใบสั่งซื้อ (Purchase Order)](docs/03-transaction-tab/02-purchase-order.md)
3. [คืนซื้อ (Purchase Return)](docs/03-transaction-tab/03-purchase-return.md)
4. [ทยอยรับ (Purchase Partial)](docs/03-transaction-tab/04-purchase-partial.md)

#### B. การขาย (Sale)
5. [ขายสินค้า (Sale)](docs/03-transaction-tab/05-sale.md)
6. [ใบสั่งขาย (Sale Order)](docs/03-transaction-tab/06-sale-order.md)
7. [ใบเสนอราคา (Quotation)](docs/03-transaction-tab/07-quotation.md)
8. [คืนขาย (Sale Return)](docs/03-transaction-tab/08-sale-return.md)

#### C. คลังสินค้า (Stock)
9. [โอนย้ายสินค้า (Stock Transfer)](docs/03-transaction-tab/09-stock-transfer.md)
10. [รับสินค้า (Stock Receive)](docs/03-transaction-tab/10-stock-receive.md)
11. [เบิกสินค้า (Stock Pickup)](docs/03-transaction-tab/11-stock-pickup.md)
12. [คืนสินค้า (Stock Return)](docs/03-transaction-tab/12-stock-return.md)
13. [ปรับปรุงสต็อก (Adjustment)](docs/03-transaction-tab/13-adjustment.md)

#### D. การเงิน (Finance)
14. [รับเงิน (Paid)](docs/03-transaction-tab/14-paid.md)
15. [จ่ายเงิน (Pay)](docs/03-transaction-tab/15-pay.md)
16. [เงินมัดจำ (Advance Payment)](docs/03-transaction-tab/16-advance-payment.md)
17. [เงินประกัน (Deposit)](docs/03-transaction-tab/17-deposit.md)
18. [และอื่นๆ...](docs/03-transaction-tab/README.md)

### 📕 ส่วนที่ 4: Tab Report - รายงาน (12 กลุ่ม)

#### A. รายงาน DedeBi (BI Reports)
1. [รายงานการขาย (Sales Report)](docs/04-report-tab/01-sales-report.md)
2. [ขายรายวัน (Daily Sales)](docs/04-report-tab/02-daily-sales.md)
3. [คืนสินค้า (Sales Return)](docs/04-report-tab/03-sales-return.md)
4. [เคลื่อนไหวสินค้า (Stock Movement)](docs/04-report-tab/04-stock-movement.md)
5. [ยอดคงเหลือ (Stock Balance)](docs/04-report-tab/05-stock-balance.md)
6. [ชำระเงินรายวัน (Daily Payment)](docs/04-report-tab/06-daily-payment.md)

#### B. รายงานสต็อก (Stock Reports)
7. [ยอดคงเหลือ Item-Warehouse-Location](docs/04-report-tab/07-iwl-balance.md)
8. [ยอดคงเหลือ Warehouse-Barcode](docs/04-report-tab/08-wb-balance.md)
9. [ยอดคงเหลือ Location-Barcode](docs/04-report-tab/09-lb-balance.md)
10. [เคลื่อนไหวพร้อมต้นทุน](docs/04-report-tab/10-movement-with-cost.md)
11. [และอื่นๆ...](docs/04-report-tab/README.md)

### 📓 ส่วนที่ 5: Tab Configuration - การตั้งค่า (48 เมนู)

#### A. ข้อมูลบริษัท
1. [บริษัท (Company)](docs/05-configuration-tab/01-company.md)
2. [สาขา (Branch)](docs/05-configuration-tab/02-branch.md)
3. [แผนก (Department)](docs/05-configuration-tab/03-department.md)
4. [ประเภทธุรกิจ (Business Type)](docs/05-configuration-tab/04-business-type.md)

#### B. พนักงานและผู้ใช้
5. [พนักงาน (Employee)](docs/05-configuration-tab/05-employee.md)
6. [ผู้ใช้ระบบ (User)](docs/05-configuration-tab/06-user.md)
7. [สิทธิ์การใช้งาน (Permission)](docs/05-configuration-tab/07-permission.md)

#### C. การเงินและธนาคาร
8. [ธนาคาร (Bank)](docs/05-configuration-tab/08-bank.md)
9. [บัญชีธนาคาร (Book Bank)](docs/05-configuration-tab/09-book-bank.md)
10. [QR Payment Provider](docs/05-configuration-tab/10-qr-payment.md)

#### D. การตั้งค่า POS
11. [ตั้งค่า POS (POS Setting)](docs/05-configuration-tab/11-pos-setting.md)
12. [ตั้งค่าแต้มสะสม (Point Setting)](docs/05-configuration-tab/12-point-setting.md)
13. [กำหนดคูปอง (Coupon Setting)](docs/05-configuration-tab/13-coupon-setting.md)
14. [ออกแบบบิล (Bill Design)](docs/05-configuration-tab/14-bill-design.md)
15. [และอื่นๆ...](docs/05-configuration-tab/README.md)

### 📔 ส่วนที่ 6: ระบบพิเศษ

1. [ระบบตะกร้าสินค้า (Cart System)](docs/06-special-systems/01-cart-system.md)
2. [ระบบรายงาน DedeBi](docs/06-special-systems/02-dedebi-reports.md)
3. [การนำเข้า/ส่งออกข้อมูล](docs/06-special-systems/03-import-export.md)
4. [ระบบ GL และบัญชี](docs/06-special-systems/04-gl-accounting.md)
5. [ระบบออฟไลน์ (Offline Mode)](docs/06-special-systems/05-offline-mode.md)
6. [การซิงค์ข้อมูล (Data Sync)](docs/06-special-systems/06-data-sync.md)

### 📖 ส่วนที่ 7: คู่มือเฉพาะทาง

1. [สำหรับพนักงานขาย](docs/07-user-guides/sales-staff.md)
2. [สำหรับเจ้าหน้าที่คลังสินค้า](docs/07-user-guides/warehouse-staff.md)
3. [สำหรับผู้จัดการ](docs/07-user-guides/manager.md)
4. [สำหรับผู้ดูแลระบบ](docs/07-user-guides/admin.md)
5. [สำหรับฝ่ายบัญชี](docs/07-user-guides/accountant.md)

### 📚 ภาคผนวก

1. [คำถามที่พบบ่อย (FAQ)](appendix/faq.md)
2. [Glossary - อภิธานศัพท์](appendix/glossary.md)
3. [Troubleshooting](appendix/troubleshooting.md)
4. [Keyboard Shortcuts](appendix/keyboard-shortcuts.md)
5. [API Documentation](appendix/api-documentation.md)
6. [เอกสารอ้างอิง (References)](appendix/references.md)

---

## 🎯 Quick Links

### 🔥 หน้าที่ใช้บ่อย

- [🛒 Cart System - ระบบตะกร้าสินค้า](docs/06-special-systems/01-cart-system.md)
- [💰 ขายสินค้า (Sale)](docs/03-transaction-tab/05-sale.md)
- [🛒 ซื้อสินค้า (Purchase)](docs/03-transaction-tab/01-purchase.md)
- [📦 จัดการสินค้า (Product)](docs/02-master-tab/01-product.md)
- [📊 รายงานการขาย](docs/04-report-tab/01-sales-report.md)
- [📋 Dashboard](docs/01-getting-started/04-dashboard.md)

### 🆘 ช่วยเหลือ

- [❓ คำถามที่พบบ่อย](appendix/faq.md)
- [🐛 แก้ไขปัญหา](appendix/troubleshooting.md)
- [⌨️ Keyboard Shortcuts](appendix/keyboard-shortcuts.md)
- [📞 ติดต่อฝ่ายสนับสนุน](#-การติดต่อ)

### 🎬 วิดีโอสอน

- [YouTube Playlist - SML AI Cloud Tutorials](https://youtube.com/playlist?list=...)
- [การเข้าสู่ระบบ (Video)](https://youtube.com/watch?v=...)
- [การใช้งาน Cart System (Video)](https://youtube.com/watch?v=...)
- [การออกบิลขาย (Video)](https://youtube.com/watch?v=...)

---

## 💡 เทคนิคการใช้งาน

### 🔍 การค้นหาที่มีประสิทธิภาพ

**Cart System** ใช้ **AI-Powered Search** จาก ClickHouse:

```
ค้นหาแบบ Fuzzy:
- "น้ำดื่ม" → ค้นเจอ "น้ำดื่ม, น้ำดื่มแร่, น้ำดืมแข็ง"
- "iphone" → ค้นเจอ "iPhone, IPHONE, i-Phone"

ค้นหาแบบ Partial:
- "เคร" → ค้นเจอ "เครื่องดื่ม, เครื่องใช้, เครื่องสำอาง"

ค้นหาด้วย Barcode:
- สแกนหรือพิมพ์บาร์โค้ดโดยตรง
```

### ⌨️ Keyboard Shortcuts ที่ควรรู้

| Shortcut | คำอธิบาย |
|----------|---------|
| `Ctrl + 1-4` | เปลี่ยน Tab (Master/Transaction/Report/Config) |
| `Ctrl + F` | ค้นหา |
| `Ctrl + N` | เพิ่มรายการใหม่ |
| `Ctrl + S` | บันทึก |
| `Ctrl + P` | พิมพ์ |
| `F1` | เปิดคู่มือ |
| `F5` | Refresh |
| `Esc` | ยกเลิก/ปิดหน้าต่าง |

📖 **คู่มือเต็ม:** [Keyboard Shortcuts](appendix/keyboard-shortcuts.md)

---

## 🔧 ข้อกำหนดระบบ

### ฮาร์ดแวร์ขั้นต่ำ

<table>
<thead>
<tr>
<th>Component</th>
<th align="center">Minimum</th>
<th align="center">Recommended</th>
</tr>
</thead>
<tbody>
<tr>
<td>🖥️ <strong>CPU</strong></td>
<td align="center">Dual-Core 2.0 GHz</td>
<td align="center">Quad-Core 3.0 GHz+</td>
</tr>
<tr>
<td>💾 <strong>RAM</strong></td>
<td align="center">4 GB</td>
<td align="center">8 GB+</td>
</tr>
<tr>
<td>💿 <strong>Storage</strong></td>
<td align="center">2 GB available</td>
<td align="center">5 GB+ SSD</td>
</tr>
<tr>
<td>🖥️ <strong>Display</strong></td>
<td align="center">1366x768</td>
<td align="center">1920x1080+</td>
</tr>
<tr>
<td>🌐 <strong>Internet</strong></td>
<td align="center">2 Mbps</td>
<td align="center">10 Mbps+</td>
</tr>
</tbody>
</table>

### ซอฟต์แวร์

#### Desktop
- **Windows:** 10/11 (64-bit)
- **macOS:** 10.15 Catalina หรือใหม่กว่า
- **Linux:** Ubuntu 20.04 LTS หรือเทียบเท่า

#### Mobile
- **Android:** 8.0 (Oreo) หรือใหม่กว่า
- **iOS:** 12.0 หรือใหม่กว่า

#### Web Browser
- Google Chrome 90+
- Microsoft Edge 90+
- Safari 14+
- Firefox 88+

---

## 📊 สถิติระบบ

```
จำนวนเมนูทั้งหมด: 179 เมนู
├── Master Tab: 84 เมนู
├── Transaction Tab: 35 เมนู
├── Report Tab: 12 กลุ่ม
└── Configuration Tab: 48 เมนู

จำนวน BLoC: 87 BLoCs
จำนวน Screen: 88+ หน้าจอ
จำนวนภาษาที่รองรับ: 6 ภาษา (ไทย, อังกฤษ, ลาว, จีน, ญี่ปุ่น, เกาหลี)
```

---

## 🔄 การอัพเดท

### Version 2.0.0 (26 ตุลาคม 2025)
- ✨ เพิ่มระบบ Cart ใหม่พร้อม AI Search
- 🚀 ปรับปรุงประสิทธิภาพการค้นหาด้วย ClickHouse
- 📊 เพิ่มรายงาน DedeBi 7 รายงาน
- 🎨 ปรับปรุง UI/UX ทั้งระบบ
- 🔐 เพิ่มระบบรักษาความปลอดภัย

### Version 1.5.0 (1 กันยายน 2025)
- 📱 รองรับ Offline Mode
- 🔄 ระบบ Sync ข้อมูลอัตโนมัติ
- 📋 เพิ่มฟอร์มออกแบบเอง

### [ดูประวัติเต็ม](CHANGELOG.md)

---

## 📞 การติดต่อ

### ฝ่ายสนับสนุนลูกค้า

- 📧 **Email:** support@smlaicloud.com
- 📱 **Tel:** 02-XXX-XXXX
- 💬 **LINE:** @smlaicloud
- 🌐 **Website:** https://smlaicloud.com
- 📚 **Documentation:** https://docs.smlaicloud.com

### เวลาทำการ
- **จันทร์-ศุกร์:** 09:00 - 18:00
- **เสาร์:** 09:00 - 12:00
- **อาทิตย์/วันหยุดนักขัตฤกษ์:** ปิด

---

## 📜 License

Copyright © 2025 SML AI Cloud. All rights reserved.

คู่มือนี้เป็นทรัพย์สินของ SML AI Cloud ห้ามทำซ้ำ แจกจ่าย หรือเผยแพร่โดยไม่ได้รับอนุญาต

---

## 🙏 คำขอบคุณ

ขอบคุณทีมพัฒนา SML AI Cloud และผู้ใช้งานทุกท่านที่ช่วยทำให้ระบบดีขึ้นอย่างต่อเนื่อง

---

<div align="center">

**สร้างด้วย ❤️ โดยทีม SML AI Cloud**

[⬆️ กลับไปด้านบน](#-sml-ai-cloud---คู่มือการใช้งานฉบับสมบูรณ์)

</div>
