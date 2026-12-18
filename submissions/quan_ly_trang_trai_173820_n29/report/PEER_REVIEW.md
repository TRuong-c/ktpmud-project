# Review chéo
Nguồn kiểm tra trực tiếp ngày 18/12: [Nhận xét của nhóm 04 trên PR #59](https://github.com/fossbk-spec/ktpmud-project/pull/59#issuecomment-7706153466).
Nhóm 04 ghi nhận demo, xác thực có hash token/rate-limit/thu hồi phiên, log kiểm thử rõ giới hạn. Đây là nhận xét được nhận, không phải đánh giá do nhóm 29 gửi.

| Góp ý | Xử lý trong gói 18/12 | Trạng thái |
|---|---|---|
| CS-24 và cập nhật main | Đổi manifest; hướng dẫn đồng bộ upstream, PR #106 đã merge | Sửa local; chưa chạy CI sau push |
| JSON document và revision | ADR giải thích lợi/hại và lộ trình tách bảng | Đã tài liệu hóa |
| RPC hợp đồng action | API.md + openapi.json mô tả contract và nhóm action | Đã bổ sung; cần kiểm chứng bằng HTTP |
| Code nén và thư viện UI thừa | Giữ source nền, không xóa hàng loạt khi chưa build; ưu tiên patch an toàn | Một phần; cần lint/build |

Nhóm 29 chưa cung cấp hoặc xác minh comment review **gửi cho nhóm khác** theo phân công. Không tự nhận đã review. Cần thực hiện review thật và thêm URL comment + commit xử lý ý kiến nếu có.
