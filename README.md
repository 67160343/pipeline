โครงสร้าง Star Schema

fact_sales (Grain: หนึ่งรายการขายสินค้าที่ตรวจสอบผ่าน ต่อ order_id)

dim_customer (Dimension ข้อมูลลูกค้า)

dim_product (Dimension ข้อมูลสินค้า)

dim_date (Dimension วันที่สกัดจาก order_datetime)

วิธีติดตั้งและรัน

ติดตั้งไลบรารี: pip install pandas openpyxl

วางไฟล์ Python_Data_Pipeline_Lab_Dataset (1).xlsx และไฟล์โค้ด pipeline.py ไว้ในโฟลเดอร์เดียวกัน

รันสคริปต์: python pipeline.py

เมื่อสำเร็จ จะได้ไฟล์ retail_dw.db , pipeline_run_log.csv และ quarantine.csv ปรากฏขึ้น

Reflection: เหตุใด Availability จึงมักสำคัญกว่า Strictness ใน Production Pipeline?
ในบริบทของ Data Engineering บนระบบโปรดักชั่น การรักษา "Availability" หรือความพร้อมใช้งานของข้อมูลนั้นสำคัญกว่า "Strictness" (ความเข้มงวดแบบที่ผิดพลาดเพียงนิดเดียวก็หยุดรันทั้งระบบ) เพราะหากข้อมูลผิดพลาดเพียง 1 แถวแล้วเราปล่อยให้ Pipeline พัง (Crash) แดชบอร์ดและรายงานของฝั่งธุรกิจจะหยุดชะงัก ข้อมูลโดยรวมจะไม่อัปเดต ซึ่งจะส่งผลเสียต่อการตัดสินใจเชิงธุรกิจทันที แนวทางที่ดีกว่าคือการกักกันข้อมูลที่ผิดปกติ (Quarantine) ไว้ในตารางแยก และปล่อยให้ข้อมูลที่ถูกต้อง (Valid) ไหลเข้าไปในระบบอย่างต่อเนื่อง เพื่อให้ธุรกิจยังคงดำเนินต่อไปได้ ส่วนข้อมูลที่โดนกักกัน วิศวกรข้อมูลสามารถเข้าไปแก้ไข (Reprocess) ในภายหลังได้อย่างปลอดภัยโดยไม่กระทบข้อมูลที่สำเร็จแล้ว