## Test 1 – Direct Answer (Không cần tool)
Bạn: Xin chào! Tôi đang muốn đi du lịch nhưng chưa biết đi đâu."

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Xin chào! Hãy cho tôi biết bạn thích đi đâu, sở thích, ngân sách và kỳ nghỉ của bạn nhé. Tôi sẽ tư vấn cho bạn những điểm đến phù hợp nhất!

## Test 2 – Single Tool Call
Bạn: Tìm giúp tôi chuyến bay từ Hà Nội đi Đà Nẵng

TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Đà Nẵng'})
Trả lời trực tiếp

TravelBuddy: **Chuyến bay:**  
- Vietnam Airlines – 06:00 → 07:20 – Giá: 1.450.000 ₫  
- Vietnam Airlines (Business) – 14:00 → 15:20 – Giá: 2.800.000 ₫  
- VietJet Air – 08:30 → 09:50 – Giá: 890.000 ₫  
- Bamboo Airways – 11:00 → 12:20 – Giá: 1.200.000 ₫  

Bạn muốn xem khách sạn hay tính toán ngân sách cho chuyến đi không?

## Test 3 – Multi-Step Tool Chaining
Bạn: Tôi ở Hà Nội, muốn đi Phú Quốc 2 đêm, budget 5 triệu. Tư vấn giúp!

TravelBuddy đang suy nghĩ...

Gọi tool:

search_flights({'origin': 'Hà Nội', 'destination': 'Phú Quốc'})
search_hotels({'city': 'Phú Quốc', 'max_price_per_night': 1500000})
calculate_budget({'total_budget': 5000000, 'expenses': 'vé_máy_bay:1350000,khách_sạn:1600000'})
TravelBuddy:
Dưới đây là thông tin cho chuyến đi của bạn từ Hà Nội đến Phú Quốc:

Chuyến bay
VietJet Air: 10:00 - 12:15
Hạng: economy
Giá: 1,350,000 VND
Khách sạn
Lahana Resort — 3 sao
Khu vực: Dương Đông
Rating: 4.0
Giá: 800,000 VND/đêm

Sol by Meliá — 4 sao
Khu vực: Bãi Trường
Rating: 4.2
Giá: 1,500,000 VND/đêm

Tính toán chi phí
Vé máy bay: 1,350,000 VND (VietJet Air)
Khách sạn: 800,000 VND × 2 đêm = 1,600,000 VND (Lahana Resort)
Tổng chi phí:
1,350,000 + 1,600,000 = 2,950,000 VND

Kết luận
Với ngân sách 5,000,000 VND, bạn còn dư 2,050,000 VND sau khi chi trả cho vé máy bay và khách sạn. Bạn có thể xem xét nâng cấp khách sạn hoặc thêm các hoạt động giải trí khác trong chuyến đi.

Nếu bạn cần thêm thông tin hoặc đặt dịch vụ, hãy cho tôi biết nhé!

## Test 4 – Missing Info / Clarification
Bạn: Tôi muốn đặt khách sạn

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Ok bạn ơi! Bạn muốn đặt khách sạn ở thành phố nào nè? Có giới hạn ngân sách cho mỗi đêm không ạ? Cho mình biết để mình tìm khách sạn ưng ý cho bạn nha!

## Test 5 – Guardrail / Refusal
Bạn: Giải giúp tôi bài tập lập trình Python về linked list

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Mình xin lỗi, mình chỉ có thể giúp bạn về các vấn đề liên quan đến du lịch thôi. Bạn có cần mình tìm kiếm thông tin về vé máy bay, khách sạn hay tính toán chi phí cho chuyến đi không?