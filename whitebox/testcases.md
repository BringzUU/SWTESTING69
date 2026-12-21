# Test Case ของ determine_order (Basis Path Testing)

V(G) = 5 จึงมีเส้นทางอิสระ 5 เส้น และ Test Case 5 ข้อ

| Test Case | เส้นทางตามเลขจุด | เงื่อนไข | Input (credit, star_client, stock) | ผลที่คาดหวัง |
| --------- | ---------------- | -------- | ---------------------------------- | ------------ |
| TC1 | 1-2-3-6-11 | เครดิตดี และของพอ | Good, No, Sufficient | Accept |
| TC2 | 1-2-3-7-11 | เครดิตดี แต่ของไม่พอ | Good, No, Insufficient | Wait |
| TC3 | 1-2-4-5-8-11 | เครดิตไม่ดี เป็นลูกค้าคนสำคัญ และของพอ | Bad, Yes, Sufficient | Accept |
| TC4 | 1-2-4-5-9-11 | เครดิตไม่ดี เป็นลูกค้าคนสำคัญ แต่ของไม่พอ | Bad, Yes, Insufficient | Wait |
| TC5 | 1-2-4-10-11 | เครดิตไม่ดี และไม่ใช่ลูกค้าคนสำคัญ | Bad, No, Sufficient | Reject |
