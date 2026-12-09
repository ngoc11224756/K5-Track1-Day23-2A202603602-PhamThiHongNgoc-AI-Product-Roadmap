# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Chưa có file CS9 từ buổi trước | Ước lượng minh bạch chi phí mô hình, hạ tầng, giờ giáo viên duyệt và giá trị mỗi bài ở NV3 mục B (để mức tự tin thấp 0,5 ở NV2) và kiểm chứng bằng thử nghiệm thực tế ở tầng Bây giờ |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Chưa | Chưa có tài liệu PRD riêng | Liệt kê danh sách việc và giả thuyết từ quy trình chấm bài viết tiếng Anh tại trung tâm ngoại ngữ ở NV1; phỏng vấn giáo viên và học viên trong 30 ngày thử nghiệm đầu |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Chưa | Mới có phân tích rủi ro ngành ở Day 22, chưa có báo cáo chạy thử và bộ bằng chứng của sản phẩm riêng | Đưa việc "Lập bộ bằng chứng đánh giá độ chính xác, kiểm thử thiên lệch và nhật ký lỗi chạy thử" vào NV1 và tầng Bây giờ (hoàn thành trước khi lên Mức 1) |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | Chưa có bộ đề chuẩn và báo cáo đánh giá | Đưa việc "Xây bộ đề chuẩn 200 bài viết tiếng Anh có điểm mẫu do 2 giáo viên chấm chéo" vào NV1 và tầng Bây giờ (giữ Sẵn sàng đánh giá ≤ 0,3 ở NV2) |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Có | [Industry Risk Snapshot (Day 22)](https://github.com/ngoc11224756/K5-Track1-Day22-2A202603602-PhamThiHongNgoc-AI-Ethics-Safety-Responsible-AI-Law/blob/main/ngay-22/2-industry-snapshot.md) và [Case 1 Vanderbilt–Turnitin](https://github.com/ngoc11224756/K5-Track1-Day22-2A202603602-PhamThiHongNgoc-AI-Ethics-Safety-Responsible-AI-Law/blob/main/ngay-22/3-case-1.md): ngành Giáo dục thuộc 6 lĩnh vực AI rủi ro cao (QĐ 33/2026), dữ liệu nhạy cảm học sinh theo NĐ 356/2025 Đ.4, tỷ lệ báo sai 1% trên 75.000 bài tạo khoảng 750 ca nghi oan | Dùng để thiết kế điều kiện tuân thủ, quy tắc giáo viên duyệt bắt buộc trước khi chốt điểm và ngưỡng cổng lỗi nghiêm trọng ở NV3; bổ sung hồ sơ phân loại rủi ro riêng cho sản phẩm và xin đồng ý xử lý dữ liệu học viên trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Chưa có bảng theo dõi vận hành | Dùng lịch rà soát mẫu ngày 30/60/90 và 4 sự kiện tại NV4 (`4-ra-soat.md`), không cần tạo thêm việc riêng |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số bài viết tiếng Anh của học viên nhận được phản hồi chi tiết đạt chuẩn rubric trong vòng 24 giờ mỗi tuần (đơn vị: bài viết/tuần).
- Chỉ số đầu vào 1: Tỷ lệ bài viết AI gợi ý chấm và nhận xét mà giáo viên sửa dưới 15% nội dung trước khi trả bài (%).
- Chỉ số đầu vào 2: Tỷ lệ điểm gợi ý của AI lệch không quá ±0,5 band so với giáo viên chuẩn trên bộ đề kiểm thử (%).
- Chỉ số đầu vào 3: Thời gian trung bình giáo viên cần để duyệt và hoàn tất phản hồi một bài viết (phút/bài).
