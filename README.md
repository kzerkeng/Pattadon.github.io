## 1. Keyword
- **Purging**

## 2. Definition
### ตาม CISSP Glossary
> **Purging:** The removal of sensitive data from a system or storage device with the intent that the data cannot be reconstructed by any known technique.
- **อ้างอิง:** ISC2 CISSP Student Glossary (https://www.isc2.org/certifications/cissp/cissp-student-glossary)

### จากแหล่งอื่น (NIST)
> **Purge:** Applies physical or logical techniques that render Target Data recovery infeasible using state of the art laboratory techniques.
- **อ้างอิง:** NIST Special Publication 800-88 Rev. 1 – Guidelines for Media Sanitization (https://csrc.nist.gov/pubs/sp/800/88/r1/final)

### คำแปลด้วย GenAI (2 เครื่องมือ)
- **เครื่องมือที่ 1: Google Gemini**
  - **Purging (CISSP):** การลบข้อมูลที่มีความอ่อนไหวออกจากระบบหรืออุปกรณ์จัดเก็บข้อมูล โดยมีจุดประสงค์เพื่อไม่ให้สามารถกู้คืนหรือสร้างข้อมูลนั้นขึ้นมาใหม่ได้อีกด้วยเทคนิคใดๆ ที่รู้จักในปัจจุบัน
  - **Purge (NIST):** การประยุกต์ใช้เทคนิคทางกายภาพหรือทางตรรกะเพื่อทำให้การกู้คืนข้อมูลเป้าหมายเป็นไปไม่ได้ แม้จะใช้เทคนิคขั้นสูงระดับห้องปฏิบัติการก็ตาม

- **เครื่องมือที่ 2: ChatGPT (OpenAI)**
  - **Purging (CISSP):** การกำจัดข้อมูลที่ละเอียดอ่อนออกจากระบบหรืออุปกรณ์จัดเก็บข้อมูล โดยมีเจตนาให้ไม่สามารถกู้คืนข้อมูลดังกล่าวกลับมาได้ด้วยวิธีการหรือเทคนิคใดๆ ที่มีอยู่ในปัจจุบัน
  - **Purge (NIST):** การใช้เทคนิคทางกายภาพหรือทางตรรกะที่ทำให้ไม่สามารถกู้คืนข้อมูลเป้าหมายได้อีก แม้จะใช้เทคโนโลยีขั้นสูงในห้องปฏิบัติการ

## 3. Examples (ตัวอย่างในโลกความเป็นจริง)
- **ในชีวิตประจำวัน (การขายต่อหรือส่งซ่อมสมาร์ทโฟนและคอมพิวเตอร์):** ก่อนนำโทรศัพท์มือถือเครื่องเก่าหรือโน้ตบุ๊กไปขายต่อให้ผู้อื่น การกดลบไฟล์ธรรมดาหรือสั่ง Format เพียงอย่างเดียวอาจทำให้ผู้ซื้อใช้โปรแกรมกู้ข้อมูล (Data Recovery Software) ดึงรูปภาพส่วนตัว รหัสผ่าน หรือข้อมูลแอปธนาคารกลับมาได้ จึงต้องใช้วิธี Purging เช่น การเข้ารหัสทั้งไดรฟ์ (Full-Disk Encryption) แล้วสั่ง Factory Reset / Cryptographic Erase เพื่อให้ข้อมูลเดิมกลายเป็นขยะที่ไม่สามารถถอดรหัสกู้คืนได้อีก
- **ในชีวิตการทำงาน (การปลดระวางเซิร์ฟเวอร์และอุปกรณ์จัดเก็บข้อมูลขององค์กร):** เมื่อบริษัทต้องการเปลี่ยนฮาร์ดดิสก์ของเซิร์ฟเวอร์ หรือส่งคืนเครื่องเช่า (Leased Equipment) ที่มีข้อมูลความลับทางธุรกิจ ข้อมูลลูกค้า หรือข้อมูลทางการเงิน ฝ่าย IT Security จะต้องทำ Purging ตามมาตรฐาน NIST SP 800-88 เช่น การใช้เครื่องล้างสนามแม่เหล็กกำลังสูง (Degaussing) สำหรับจานแม่เหล็ก HDD หรือการใช้คำสั่ง Secure Erase / Cryptographic Erase สำหรับ SSD เพื่อป้องกันข้อมูลองค์กรรั่วไหลสู่ภายนอก

---

## References
- **ISC2 CISSP Student Glossary:** https://www.isc2.org/certifications/cissp/cissp-student-glossary
- **NIST SP 800-88 Rev. 1 – Guidelines for Media Sanitization:** https://csrc.nist.gov/pubs/sp/800/88/r1/final
