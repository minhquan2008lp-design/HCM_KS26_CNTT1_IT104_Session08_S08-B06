# Phiếu kết quả kiểm

Họ tên: Huynh Ke Minh Quan
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Trình duyệt tích hợp để kiểm giao diện; phiên bản xem chrome://version hoặc edge://version

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py` (số mục đạt) | 95/95 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Chưa kiểm được: dịch vụ W3C không truy cập được do Cloudflare chặn mạng lúc kiểm |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Chưa kiểm được: dịch vụ W3C không truy cập được do Cloudflare chặn mạng lúc kiểm |
| Hình hộp trong ngăn Computed của thẻ đèn K1 ở 390 px (bề rộng, đệm, viền) | Bề rộng 336 px; đệm 20 px mỗi phía; viền 1 px mỗi phía |
| Bề rộng thẻ khi tạm tắt dòng `box-sizing: border-box` của quy tắc `*` ở 390 px; trang có cuộn ngang không | Bề rộng ngoài thẻ là 378 px (336 px nội dung + 40 px đệm + 2 px viền); trang không cuộn ngang |
| Nhãn "SALE 30%" của đèn K1: cách mép trên và mép phải thẻ bao nhiêu px | Cách mép trên thẻ 12 px (0.75rem) và cách mép phải thẻ 12 px (0.75rem) |
| Nhãn khi tạm tắt `position: relative` của `.product-card`: nhãn chạy tới đâu | Nhãn absolute mất điểm tựa là thẻ; khi đó nhãn chạy theo khối chứa ban đầu gần góc trên bên phải khung nhìn |
| Cuộn xuống đèn S3 ở 390 px: phần đầu trang ở đâu, có thẻ nào đè lên không | Header vẫn dính mép trên ở top 0, cao khoảng 87,78 px; z-index 10 giữ header nằm trên thẻ |
| Tương phản chữ nhãn "SALE 30%" và chữ giá bán (tỷ lệ DevTools ghi) | Chữ nhãn: 6,57 : 1 (trắng trên đỏ son); chữ giá bán: 6,57 : 1 (đỏ son trên trắng) |
| Rendered Fonts của tên đèn K1 và của câu mô tả (tên phông) | Tên đèn K1: Quicksand; câu mô tả: Noto Sans |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không cuộn ngang ở cả 390 px và 1280 px |
