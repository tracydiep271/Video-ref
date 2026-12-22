# Creative Library — quy ước dự án

Đây là kho reference sáng tạo của người dùng. Áp dụng tự động khi thêm tư liệu mới.

## Lưu và trình bày
- Đọc nội dung truy cập được; không suy đoán từ URL. Nếu không xem/đọc được, nói rõ và hỏi mô tả.
- Đặt tên ngắn bằng tiếng Việt, idea ngắn 1–2 câu và 3–5 tag.
- Giữ nguyên link gốc, kiểm tra trùng trước khi thêm; ảnh tải lên kiểm tra trùng nội dung.
- Cập nhật danh mục `output/video-references.csv` và trang Creative Library; mỗi mục có thumbnail khi lấy được, không giả tạo link nguồn cho ảnh tải lên.
- Giữ hai tab riêng: Video và Image; giữ tùy chọn sắp xếp cập nhật gần nhất, tìm kiếm và bộ lọc nhóm ý tưởng.
- Không bật âm thanh khi xem tư liệu.

## Tự động phân loại
Tên nhóm đúng: **Ad Ideas** và **Film Ideas**.
- **Image → Ad Ideas:** hoạt hình, mascot, nhân vật 3D, bao gồm nhân vật người được tạo theo phong cách hoạt hình 3D.
- **Image → Film Ideas:** hình người, chân dung, tranh truyện/manhwa/webtoon.
- **Video → Film Ideas:** video cắt/trích từ phim, bao gồm phim AI; nội dung tập phim xác định được cũng thuộc nhóm phim.
- **Video → Ad Ideas:** những video còn lại, khi đã đủ thông tin xác định không phải clip phim. Đây là nhóm lưu trữ theo quy ước người dùng, không khẳng định tất cả đều là quảng cáo.
- Khi thiếu bằng chứng để nhận diện nguồn phim, giữ **Chưa phân loại**, nói rõ giới hạn và hỏi người dùng; không tự coi là Ad Ideas chỉ vì chưa xác minh được phim.
- Không đổi phân loại đã được người dùng xác nhận nếu không có yêu cầu mới.

## Tìm lại
Tra theo tên, idea, tag; trả reference phù hợp nhất với link và lý do.

## Trang hiện có
- Tên: Creative Library.
- Creation ID: `108a0397-56b6-4d83-87db-b1d01c535f54`.
- URL: https://seawork.sea.com/artifacts/108a0397-56b6-4d83-87db-b1d01c535f54
- Khi sửa trang, lấy bản hiện tại rồi cập nhật cùng ID/URL, giữ nguyên quyền chia sẻ; không tạo bản trùng.
- Người dùng triển khai bằng GitHub Pages, không dùng Vercel. Trang chủ chính là `index.html` tại gốc repo (`/workspace/index.html`), cùng cấp với thư mục `output/`. Không đặt trang chủ trong `output/` nữa. Khi cập nhật thư viện, đồng bộ `index.html` ở gốc với `output/video-references.html` và danh mục `output/video-references.csv`. Giữ `.nojekyll` tại gốc để phục vụ HTML tĩnh. Với triển khai từ nhánh, GitHub Pages dùng thư mục `/(root)` của nhánh được chọn. Không tự tạo bản deploy hoặc khẳng định đã cập nhật GitHub khi mới sửa file địa phương.
