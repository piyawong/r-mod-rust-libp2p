Goal : ต้องการให้ main eth node รับ update block ให้เร็วที่สุด

Implemented :  ตอนนี้ วาง relay หลายๆที่ ทั่วโลก แล้ว ส่ง data forward มาที้  gateway -> main node 

Implemented : relay แต่ละตัวมีการสั่งให้จับ peer กันเอง เพื่อให้ค่าเฉลี่ย block ของทัง้กลุ่ม เยอะขึ้น
สิ่งที่ต้องการ : อยากให้อ่าน logic peer scoring ปัจจุบันของ lib ว่าให้ยังไง และอยากให้ออกแบบ คะแนน peerscoring ให้เหมาะสมกับ use case,Goal ของผม พร้อมสรุป before -> after พร้อมเหตุผล ultrathink