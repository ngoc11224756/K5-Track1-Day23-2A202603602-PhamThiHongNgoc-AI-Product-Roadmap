# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.
>
> **Việc chính được thiết kế 4 mức:** Việc số 1 (việc AI trực tiếp làm có hạng cao nhất — hạng 2, sau việc chìm số 2): gợi ý chấm điểm theo rubric nội bộ và trả phản hồi chi tiết bài viết tiếng Anh (mở rộng sang tự động trả bài luyện tập không tính điểm ở Mức 2–3; các bài thi lấy điểm chính thức luôn giữ giáo viên duyệt 100%).

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Soạn điểm gợi ý theo 4 tiêu chí rubric và nháp nhận xét chi tiết cho từng bài viết tiếng Anh | Giáo viên đọc toàn bộ bài viết, chỉnh sửa điểm và nhận xét, tự quyết định chốt và gửi trả học viên mọi bài | Không cần: điểm xuất phát | Dữ liệu: bộ rubric 4 tiêu chí nội bộ đã chuẩn hóa · Hạ tầng: ghi nhật ký lượt gợi ý và số phút giáo viên chỉnh sửa · Tuân thủ: thông báo rõ phản hồi nháp có AI hỗ trợ (Luật Trí tuệ nhân tạo Điều 11), ẩn danh tên học viên trước khi gọi API và xin đồng ý dữ liệu (NĐ 356/2025 Đ.4, Day 22) · Con người: giáo viên có quyền gạt hoàn toàn gợi ý AI | 100% | Giáo viên bộ môn phụ trách lớp |
| Mức 1 · Hỗ trợ có duyệt | Tự động gợi ý và phê duyệt sẵn phần nhận xét bài luyện tập độ tin cậy cao đã qua cổng; đánh dấu riêng các ca điểm lệch hoặc bài viết ngoài khung | Giáo viên duyệt mẫu ngẫu nhiên 20% bài đạt chuẩn và duyệt toàn bộ ~10% ca AI báo không chắc (tổng 30%); vẫn chấm duyệt 100% bài thi tính điểm | Tỷ lệ giáo viên phải sửa < 15% và tỷ lệ khớp điểm ±0,5 band ≥ 92% trên ≥ 500 bài; 0 lỗi chấm lệch nghiêm trọng (> 1,5 band) trên 500 bài (chứng minh lỗi thật < 0,6%); điểm đánh giá hữu ích của học viên ≥ 4,0/5. Trưởng nhóm sản phẩm và giáo viên trưởng xác nhận theo biên bản ngày và bộ đề | Dữ liệu: bộ đề chuẩn ≥ 200 bài viết có 2 giáo viên chấm chéo (đồng thuận ≥ 90%) · Hạ tầng: hàng chờ duyệt mẫu + ca không chắc, nút lùi về Mức 0 trong 1 giờ · Tuân thủ: hoàn tất bộ bằng chứng kiểm thử thiên lệch trình độ (chênh lệch ≤ 3%) · Con người: cài sẵn 5% bài có lỗi chủ ý để đo thiên lệch tự động của người duyệt | 30% | Giáo viên bộ môn (duyệt mẫu và ca không chắc) · Giáo viên trưởng (rà soát tuần) |
| Mức 2 · Tự động một phần | Tự động trả phản hồi chi tiết bài luyện tập không tính điểm trong 10 phút; tự chuyển ca khó hoặc điểm bất thường sang hàng chờ giáo viên | Giáo viên chỉ xử lý ~10% ca chuyển lên và kiểm tra ngẫu nhiên 5% bài đã trả (tổng 15%); toàn bộ bài thi chốt điểm chính thức vẫn do giáo viên duyệt | Tỷ lệ khớp điểm ±0,5 band ≥ 95% trên ≥ 500 bài của bộ đề chuẩn (độ tin cậy 95%); 0 lỗi phản hồi sai kiến thức nghiêm trọng hoặc thiên lệch trên 1.000 bài (chứng minh lỗi thật < 0,3%, tránh rủi ro báo sai 1% trên 75.000 bài = ~750 ca như Case 1 Day 22); tỷ lệ khiếu nại < 2%. Trưởng nhóm sản phẩm và đại diện tuân thủ xác nhận | Dữ liệu: mở rộng bộ đề chuẩn lên ≥ 500 bài đa dạng chủ đề và tập giữ kín · Hạ tầng: bộ định tuyến ca độ tin cậy thấp và bảng giám sát khiếu nại theo thời gian thực · Tuân thủ: hoàn tất hồ sơ phân loại rủi ro sản phẩm thuộc lĩnh vực Giáo dục rủi ro cao (QĐ 33/2026 Day 22, Điều 9 Luật Trí tuệ nhân tạo), khóa phạm vi chỉ tự động bài luyện tập · Con người: ca trực giáo viên phản hồi ca chuyển lên trong 24 giờ | 15% | Giáo viên trực hàng chờ ca khó và kiểm mẫu ngẫu nhiên |
| Mức 3 · Tự động có giám sát | Tự xử lý trọn quy trình phản hồi và đề xuất sửa câu cho bài luyện tập không tính điểm trong phạm vi rubric đã khóa | Giáo viên và vận hành theo dõi bảng chỉ số chất lượng hàng tuần, kiểm mẫu ngẫu nhiên 5% để giữ kỹ năng chấm và xử lý khiếu nại hoặc ngoại lệ | 0 lỗi nghiêm trọng trên 3.000 bài luyện tập (chứng minh lỗi thật < 0,1%); tỷ lệ khiếu nại < 1%; mức tăng điểm viết của học viên ngang bằng hoặc cao hơn nhóm đối chứng trên ≥ 500 học viên sau 8 tuần. Giám đốc học thuật và trưởng nhóm sản phẩm xác nhận | Dữ liệu: tập kiểm định 3.000 bài cập nhật hàng quý theo đề mới · Hạ tầng: cảnh báo tự động khi phân bố điểm lệch > 0,3 band hoặc khiếu nại > 1%/tuần, tự lùi về Mức 2 · Tuân thủ: kiểm định thiên lệch định kỳ hàng quý và lưu vết giải trình để học viên phúc khảo · Con người: duy trì kiểm mẫu 5% hàng tuần để tránh mất kỹ năng chấm của giáo viên | 5% | Giáo viên trưởng (kiểm mẫu 5%) và vận hành xử lý ngoại lệ |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 450
- Chi phí hạ tầng, công cụ khác mỗi việc: 550
- Số phút mỗi lần duyệt: 4
- Chi phí một giờ của người duyệt: 180.000
- Doanh thu hoặc giá trị mỗi việc: 10.000
- Nguồn các số trên: Ước lượng của tôi (chưa có file CS9 từ buổi trước) cho đơn vị 1 bài viết tiếng Anh 250–350 từ: mô hình ~450 đ (~3.700 token API LLM tầm trung), hạ tầng/lưu trữ/API ngữ pháp ~550 đ, giáo viên duyệt bài gợi ý mất 4 phút thay vì 12 phút chấm tay với mức lương 180.000 đ/giờ (tính cả chi phí duyệt vào giá thành dịch vụ trọn gói để đo hiệu quả cho trung tâm; nếu giáo viên thuộc biên chế khách hàng tự duyệt thì chi phí trực tiếp của bên cung cấp sẽ thấp hơn), và giá trị gói chấm bài ~10.000 đ/bài (tương đương gói 250.000 đ cho 25 bài luyện viết/khóa).

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 13.000 | -30% |
| Mức 1 | 30% | 4.600 | 54% |
| Mức 2 | 15% | 2.800 | 72% |
| Mức 3 | 5% | 1.600 | 84% |

- Kết luận từ bảng C: Biên lợi nhuận chỉ vượt ngưỡng 60% từ Mức 2 (biên 72%, chi phí 2.800 đ/bài), còn Mức 0 lỗ (-30%, chi phí 13.000 đ/bài) và Mức 1 mới đạt 54% (chi phí 4.600 đ/bài). Vì vậy Mức 0 và Mức 1 phải giữ quy mô thử nghiệm nhỏ và thời gian ngắn (trong 90 ngày đầu) để gom dữ liệu qua cổng; Mức 2 (chỉ áp dụng cho bài luyện tập không tính điểm) là đích kinh tế để mở rộng thương mại, còn bài thi lấy điểm chính thức luôn giữ người duyệt 100%.
