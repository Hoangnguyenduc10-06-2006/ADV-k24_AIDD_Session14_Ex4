# Bài 4: Ghi chú test bao quanh src/pricing.js

- Họ tên: Hoàng Nguyễn Đức
- Lớp: ADV-k24

Mức AI: AI-0 (tự hỏi mã bằng `node -e`, tự viết test, không hỏi agent).

## Điều README nói và điều mã làm

Mỗi dòng một điều của bảng giá trong `README.md` em đã thử. Cột "Lệnh" ghi lệnh `node -e` đã chạy (trong dấu backtick). Cột cuối ghi `Khớp` hoặc `Chỗ lạ`.

| Điều trong README | Lệnh | Mã trả về | Khớp hay Chỗ lạ |
|---|---|---|---|
| Giặt sấy 15.000đ/kg, làm tròn lên 0,5 kg | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:3.5}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `53000 Giặt sấy 3,5 kg x 15.000đ = 53.000đ` | Khớp |
| Mức tối thiểu giặt sấy 3 kg, giặt ủi 3 kg, ủi 2 kg | `node -e "const p=require('./src/pricing'); console.log(p.calculatePrice({service:'wash_dry',kg:2}), p.calculatePrice({service:'wash_iron',kg:1}), p.calculatePrice({service:'iron',kg:1}))"` | `45000 75000 24000` | Khớp |
| Giặt khô 60.000đ/món | `node -e "const p=require('./src/pricing'); console.log(p.calculatePrice({service:'dry_clean',item_count:2}))"` | `120000` | Khớp |
| Gấp trong ngày: cộng 50% (ủi cộng 30%) | `node -e "const p=require('./src/pricing'); console.log(p.calculatePrice({service:'wash_iron',kg:4,rush:true}), p.calculatePrice({service:'iron',kg:3,rush:true}))"` | `150000 47000` | Khớp |
| Thành viên giảm 10% cho đơn từ 5 kg (thử đúng 5 kg) | `node -e "const p=require('./src/pricing'); const d={service:'wash_dry',kg:5,member:true}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `75000 Giặt sấy 5 kg x 15.000đ = 75.000đ` | Chỗ lạ |
| Thành viên trên 5 kg (5,5 kg) | `node -e "const p=require('./src/pricing'); console.log(p.calculatePrice({service:'wash_dry',kg:5.5,member:true}))"` | `74000` | Khớp |
| Dịch vụ không có trong bảng giá | `node -e "const p=require('./src/pricing'); const d={service:'steam',kg:3}; console.log(p.calculatePrice(d), p.invoiceLine(d))"` | `-1 Dịch vụ không rõ: steam` | Chỗ lạ |

## Kết quả

- Tệp test bao quanh, số test: `test/pricing-characterization.test.js`, 6 test (tổng bộ test `npm test`: 15/15 qua).
- Chỗ lạ đã ghi lại (chưa sửa), test nào ghi: (1) Thành viên đúng 5 kg không được giảm 10% (`bao quanh: thành viên đúng 5 kg không được giảm 10% (chỗ lạ, ghi lại, chưa sửa)`); (2) Dịch vụ không có trong bảng giá trả `-1` (`bao quanh: dịch vụ không có trong bảng giá trả -1 (chỗ lạ, ghi lại, chưa sửa)`).
- Kết quả lệnh broken (bản sai nào đỏ, bản nào xanh): Bắt được 3/3 bản sai (`broken_1_member_from_5.js`: đỏ, fail 1; `broken_2_round_up.js`: đỏ, fail 1; `broken_3_iron_rush_50.js`: đỏ, fail 1).
