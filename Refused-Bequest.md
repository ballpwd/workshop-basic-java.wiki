## ปัญหา 
การมี subclass ที่สิบทอดมาจาก parent class แต่ว่า subclass ไม่ต้องการ methods และ properties ทั้งหมดจาก parent class
ด้วยเหตุนี้ทำให้ subclass ปฏิเสธ methods และ properties บางอย่างของ parent class

## การแก้ไข
* ถ้า subclass นั้นไม่สมเหตุุผลและไม่มีอะไรเหมือน parent class ให้นำการสืบทอดออก และแทนที่ด้วยการ Delegation



* ถ้าการสืบทอดเหมาะสม ให้กำจัด fields และ method ที่ไม่จำเป็นใน subclass ออก 
จากนั้นให้แยก fields และ method ที่จำเป็นจาก parent class ไปใส่ไป subclass ใหม่
และตั้งค่าให้ทั้งสอง class สืบทอดจาก class นั้น

