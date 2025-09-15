Manual Testing DemoQA Practice Form

Overview
ผมเลือกทดสอบหน้า Practice Form จาก [DemoQA](https://demoqa.com/automation-practice-form)  
เพื่อฝึกการออกแบบ Test Case  ตั้งแต่ Positive, Negative, Boundary, ไปจนถึงหลายช่องผิดพร้อมกัน  

ทั้งหมดออกแบบไว้ 30 Test Case และรันจริงครบทุกเคส  


 Approach
- เขียน Test Case ลง Excel แยกชัดเจน (ID, Preconditions, Steps, Expected/Actual, Status)  
- เน้นให้ครอบคลุมทุก field: First Name, Last Name, Email, Gender, Mobile, DOB, Subjects, Hobbies, State/City, Address, Upload Picture  
- รันทดสอบจริงบน Brave และบันทึกผล  
- บั๊กที่เจอ (Fail) ทำการรายงานลง Jira พร้อม Screenshot  

 Results
- Total: 30 เคส  
- Pass: 15 เคส  
- Fail: 15 เคส  
- Blocked: 0  

Reflection
สิ่งที่ได้เรียนรู้จากการเทสเว็บนี้คือ  
- Validation ไม่ได้ถูก implement ครบทุกช่อง → หลายจุดไม่แจ้งผู้ใช้ว่าข้อมูลผิดพลาด  
- การออกแบบ Test Case ควรคิดทั้งมุม ใช้ทั่วไป และ Edge Cases ที่ Dev อาจมองข้าม  
- การบันทึกผลและรายงานบั๊กลง Jira ทำให้ traceability ชัดเจนขึ้น และต่อยอดไป Automation ได้ง่าย  

