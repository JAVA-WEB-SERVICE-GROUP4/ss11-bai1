1. Lỗi ở phần tính phí theo cân nặng

Theo quy tắc nghiệp vụ:

Phí cơ bản cho 1kg đầu tiên là 50.000 VND.
Mỗi kg tiếp theo, hoặc phân số của kg, tính thêm 10.000 VND.

Nghĩa là nếu cân nặng là 1.5kg, phần vượt quá 1kg là 0.5kg, vẫn phải tính là 1kg tiếp theo.

Nhưng code hiện tại đang dùng:

Math.floor(weightKg - 1)

Math.floor() là làm tròn xuống.

Ví dụ:

Math.floor(1.5 - 1) = Math.floor(0.5) = 0

Vì vậy đơn hàng 1.5kg chỉ bị tính:

50.000 + 0 * 10.000 = 50.000

Trong khi đúng phải là:

50.000 + 1 * 10.000 = 60.000

Lỗi logic là: dùng Math.floor thay vì Math.ceil.

Cách đúng:

Math.ceil(weightKg - 1)

Ví dụ:

Math.ceil(1.5 - 1) = Math.ceil(0.5) = 1
Math.ceil(2.3 - 1) = Math.ceil(1.3) = 2
2. Phân tích phần tính phí theo khoảng cách

Quy tắc nghiệp vụ:

Khoảng cách	Phí
Dưới 10km	Không tính thêm
Từ 10km đến dưới 50km	5.000 VND/km
Từ 50km trở lên	4.000 VND/km

Với quy tắc này:

9km  → 0 VND
10km → 10 * 5.000 = 50.000 VND
49km → 49 * 5.000 = 245.000 VND
50km → 50 * 4.000 = 200.000 VND

Đoạn code hiện tại:

if (distanceKm < 10) {
distanceFee = 0;
} else if (distanceKm < 50) {
distanceFee = distanceKm * 5000;
} else {
distanceFee = distanceKm * 4000;
}

Về mặt điều kiện biên, đoạn này đang đúng với yêu cầu vì:

distanceKm < 10: dưới 10km.
distanceKm < 50: từ 10km đến dưới 50km.
else: từ 50km trở lên.

Tuy nhiên vẫn cần test kỹ các điểm biên như 10km, 49km, 50km để tránh sai sót nếu sau này sửa code nhầm thành <=.