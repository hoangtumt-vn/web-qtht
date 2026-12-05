# Kế hoạch — Điều phối Quan trắc

## Phạm vi và cách triển khai

Xây dựng ứng dụng full-stack tiếng Việt cho phòng 10 cán bộ, dựa trên starter React 19 + TypeScript/Vite, Express/tRPC và Drizzle/MySQL của WebDev. Dùng database MySQL được quản lý làm nguồn dữ liệu chung cho Preview và production. Giữ nguyên bảng OAuth mẫu của starter nhưng không dùng nó cho phiên đăng nhập; triển khai username/password riêng theo yêu cầu, mật khẩu được băm bằng scrypt, phiên ngẫu nhiên có token hash lưu trong bảng session, cookie HttpOnly/Secure/SameSite=None ở HTTPS. Mọi thao tác được kiểm tra RBAC ở backend, không chỉ ẩn nút ở giao diện.

Schema nghiệp vụ gồm cán bộ với khóa ID bất biến, loại mẫu có định mức số thập phân, kế hoạch với số điểm/định mức chụp tại thời điểm tạo để giữ lịch sử, mẫu thuộc kế hoạch, phân công trực tiếp/gián tiếp và phiên đăng nhập. Tạo dữ liệu mẫu idempotent: 10 tài khoản mẫu, 11 định mức, danh mục thiết bị và bốn kế hoạch. Tránh sửa/xóa bảng users OAuth hiện hữu; các bảng nghiệp vụ mới là additive. Áp dụng migrations Drizzle đã commit, không xóa dữ liệu hay tái seed đè lên chỉnh sửa thật.

Backend tRPC cung cấp login/logout/me, đổi mật khẩu cá nhân có xác minh mật khẩu hiện tại (mọi vai trò, giữ phiên hiện tại và thu hồi các phiên khác), dashboard, danh sách và CRUD kế hoạch, duyệt/mở khóa, gán cán bộ, cấu hình tỷ lệ gián tiếp, nhân sự, định mức, báo cáo, đề xuất tự động và seed an toàn. Quy tắc trạng thái được áp dụng ở từng mutation: Planner chỉ sửa kế hoạch chờ duyệt; Nhân viên chỉ đọc dữ liệu nghiệp vụ; Admin quản trị tất cả và là vai trò duy nhất được sửa định mức, nhân sự, điểm đặc thù, duyệt hoặc mở khóa. Không nhận tổng điểm tính toán từ client trừ luồng ghi đè riêng của Admin. Cả phân công thủ công lẫn tự động đều kiểm tra giao nhau với các khoảng lịch trực tiếp hiện có trước khi lưu.

Điểm kế hoạch = tổng quantity × snapshot pointsPerSample hoặc điểm đặc thù Admin. Khi sửa kế hoạch cũ, các loại mẫu đã có tiếp tục dùng snapshot cũ. Mỗi kế hoạch lưu tỷ trọng quỹ trực tiếp và gián tiếp, mặc định 50%/50%; Admin/Trưởng phòng được điều chỉnh, Planner không được tự thay đổi. Quỹ trực tiếp chia đều cho người đi; quỹ gián tiếp phân theo tỷ lệ từng người, không bắt buộc tổng các tỷ lệ đủ 100%; phần chưa phân bổ vẫn để trống, còn tổng trên 100% bị từ chối. Báo cáo lọc kỳ theo thời gian xuất phát với khoảng đầu vào/cuối ra nửa mở, tính tổng điểm, chuyến trực tiếp, kế hoạch gián tiếp và tỷ lệ trên tổng điểm đã phân bổ. Bộ xếp lịch xử lý kế hoạch chưa có người trực tiếp theo điểm giảm dần; ứng viên không trùng khoảng thời gian với kế hoạch trực tiếp đã xếp, ưu tiên tổng điểm tích lũy trong tháng hiện tại thấp nhất rồi số chuyến thấp nhất.

Frontend có dashboard điều hành với đồng hồ địa phương tự cập nhật thứ/ngày và lời chào sáng/chiều/tối, lịch/danh sách kế hoạch và biểu mẫu nhiều loại mẫu, bảng phân công, nhân sự, định mức, báo cáo Recharts, sao chép lịch Zalo và xuất XLSX hai sheet. Giao diện responsive, có điều hướng gọn, tìm kiếm/lọc, trạng thái duyệt và phản hồi thao tác; mọi vai trò có mục đổi mật khẩu cá nhân. Gói `xlsx` được thêm để tạo workbook thật.

## Cấu trúc dự án

- `client/src/pages/`: trang ứng dụng chính, đăng nhập, kế hoạch, báo cáo, quản trị.
- `client/src/components/`: vỏ điều hướng, biểu mẫu và thành phần giao diện dùng lại.
- `client/src/index.css`: bảng màu, kiểu chữ và quy tắc responsive.
- `server/_core/`: Express, cookie/session và context xác thực.
- `server/routers.ts`: API tRPC và middleware RBAC.
- `server/db.ts`: truy vấn Drizzle, seed idempotent và các nghiệp vụ tính điểm/đề xuất.
- `drizzle/schema.ts`, `drizzle/`: bảng nghiệp vụ và migrations additive.
- `client/public/manus-routes.json`: khai báo route tĩnh `/`.
- `Dockerfile`, `package.json`, lockfile: runtime/build container; health tại `/api/health`.

## Hướng thiết kế

Ba hướng thiết kế khác biệt (xác suất thuộc nhóm lựa chọn hiếm): “Field Operations Console” — 0,07; “Calm Editorial Lab” — 0,04; “Industrial Neon Monitor” — 0,02. Chọn **Field Operations Console**.

- **Chuyển động thiết kế:** bảng điều hành tác nghiệp hiện trường, lấy cảm hứng từ sổ nhật ký khảo sát được số hóa; ưu tiên thông tin dùng được trong vài giây.
- **Nguyên tắc cốt lõi:** mật độ thông tin có thứ bậc; thao tác trạng thái luôn rõ; lịch và điểm công nhất quán; dùng tốt một tay trên điện thoại.
- **Triết lý màu sắc:** nền trắng ngà và mực xanh than gợi hồ sơ chuyên môn; xanh ngọc là màu nhận diện riêng cho hiện trường/đã phân công; hổ phách dùng cho chờ duyệt, đỏ chỉ cho xung đột hoặc hành động nguy hiểm.
- **Bố cục:** thanh điều hướng dọc thu gọn ở desktop, thanh điều hướng đáy trên mobile; dashboard lệch trục với dải chỉ số đầu trang, lịch tác nghiệp và bảng điểm; không dồn mọi thứ vào một lưới thẻ đồng dạng.
- **Dấu hiệu nhận diện:** thanh thời gian như tuyến lấy mẫu, nhãn trạng thái dạng “tem hồ sơ”, dấu chấm tuyến màu ngọc gắn với mã KH.
- **Tương tác:** thao tác một lần cho sao chép/xuất/duyệt; chi tiết nhiều trường trong drawer/dialog; Admin cấu hình cơ cấu quỹ theo kế hoạch, các vai trò khác xem tỷ trọng; thông báo phần tỷ lệ gián tiếp chưa phân bổ và chỉ cảnh báo khi tổng vượt 100%; không để UI giả quyền thay backend.
- **Chuyển động:** chuyển cảnh ngắn 140–200ms, ưu tiên phản hồi hover/focus và trạng thái lưu; tôn trọng `prefers-reduced-motion`; không dùng chuyển động trang trí kéo dài.
- **Chữ:** sans-serif UI hệ thống (`Inter` nếu sẵn, fallback system) cho nội dung, số liệu dạng tabular; tiêu đề gọn, tiêu đề cấp 1 26–32px desktop / 22–26px mobile, thân bài 14–16px.
- **Bản sắc:** “Điều phối rõ tuyến, chia điểm công bằng”; tính cách chính xác, điềm tĩnh, thực địa.
- **Giọng điệu:** CTA ngắn, cụ thể; ví dụ “Tạo kế hoạch mới”, “Lịch đã cân bằng — kiểm tra rồi chốt”.
- **Wordmark/biểu trưng:** chữ “ĐP” ghép với hai đường tuyến hội tụ thành giọt mẫu, dựng bằng SVG/CSS gọn, không dùng logo mặc định.
- **Màu thương hiệu:** xanh ngọc sâu, dùng tiết chế cho trạng thái điều phối và điểm trực tiếp.

## Giới hạn triển khai

Database managed là MySQL (không phải SQLite/PostgreSQL), dùng chung giữa development và production. Schema/migration/seed phải additive và idempotent. Container/đĩa runtime không phải nơi lưu dữ liệu bền vững. Tài khoản mẫu là thông tin demo; cần nhắc thay mật khẩu trước khi đưa hệ thống vào sử dụng thật. Publish đầu tiên ở chế độ riêng tư theo mặc định nền tảng; không tự đổi thành công khai.
