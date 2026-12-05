# TODO — Điều phối Quan trắc

## 1. Đăng nhập, phân quyền và hồ sơ cán bộ
- [x] Hệ thống yêu cầu đăng nhập bằng Tên đăng nhập / Mật khẩu và phân quyền chặt chẽ theo 3 vai trò: Cấp 1 - Admin (Trưởng phòng), Cấp 2 - Cán bộ lập Kế hoạch (Planner), Cấp 3 - Nhân viên (Cán bộ kỹ thuật).
- [x] Admin có toàn quyền quản lý danh sách nhân sự: thêm mới, sửa thông tin, đổi mật khẩu, khóa tài khoản, phân vai trò.
- [x] Có nút “Sửa” rõ ràng bên cạnh từng nhân sự để Admin chỉnh sửa Họ và tên, Chức vụ, Tên đăng nhập, Vai trò.
- [x] Trong cơ sở dữ liệu tách biệt khóa chính ID nhân viên với Họ và tên hiển thị để khi đổi tên cán bộ, toàn bộ lịch sử Kế hoạch (KH) và điểm công cũ vẫn giữ nguyên ID và tự động cập nhật theo tên mới sau khi Lưu/tải lại trang.
- [x] Planner không được quản lý tài khoản nhân sự. Nhân viên tuyệt đối không có quyền thêm, sửa, xóa bất kỳ dữ liệu nào.
- [x] Mỗi người dùng đã đăng nhập, bao gồm Nhân viên, tự đổi được mật khẩu của chính mình bằng cách xác nhận mật khẩu hiện tại; mật khẩu mới tối thiểu 8 ký tự, giữ phiên hiện tại và đăng xuất các phiên khác.
- [x] Nhân viên chỉ có quyền xem (read-only): lịch phân công chung, thiết bị/vật tư cần chuẩn bị cho chuyến đi của mình, chi tiết điểm trực tiếp/gián tiếp từng KH và bảng tổng hợp điểm công + tỷ lệ % của 10 cán bộ.

## 2. Cấu hình định mức mẫu
- [x] Có phân hệ “Cấu hình định mức điểm”; chỉ Admin được chỉnh sửa, các quyền khác chỉ xem.
- [x] Khởi tạo sẵn 11 loại hình và điểm/mẫu: Nước thải 10; Nước dưới đất 10; Nước biển 12; Nước mặt 8; Đất 12; Trầm tích 15; Không khí xung quanh 8; Khí thải 15; Tiếng ồn 5; Độ rung 5; Vi khí hậu 5.
- [x] Admin có thể thêm loại mẫu mới, xóa loại mẫu cũ hoặc cập nhật số điểm bất cứ lúc nào.
- [x] Định mức điểm/mẫu hỗ trợ nhập và chỉnh sửa số thập phân; các kế hoạch đã tạo giữ nguyên snapshot định mức cũ.
- [x] Thay đổi định mức chỉ áp dụng cho KH tạo mới về sau, không làm sai lệch lịch sử KH cũ.

## 3. Kế hoạch công tác và phân công
- [x] Mỗi KH có mã tự động sinh (ví dụ KH-2026-001), Tên Kế hoạch / Tuyến quan trắc, thời gian đi (ngày, giờ), thời gian về (ngày, giờ), trạng thái Chờ duyệt hoặc Đã duyệt.
- [x] Cho phép chọn nhiều loại mẫu cùng lúc trong một KH và nhập số lượng mẫu tương ứng từng loại.
- [x] Dụng cụ, vật tư, thiết bị mang theo được chọn nhiều mục từ danh mục có sẵn (máy đo nhanh hiện trường, lọ mẫu, hóa chất bảo quản, gàu lấy mẫu trầm tích, thiết bị đo khí thải...) hoặc gõ thêm mới trực tiếp.
- [x] Ghi nhận số lượng cán bộ đi lấy mẫu trực tiếp và danh sách cán bộ được giao nhiệm vụ gián tiếp (lập kế hoạch, chuẩn bị dụng cụ, tổng hợp số liệu, viết báo cáo...).
- [x] Admin được tạo, sửa, xóa KH; Duyệt / Chốt lịch hoặc Mở khóa KH; chạy thuật toán tự động bố trí; điều chỉnh thủ công người tham gia và tỷ lệ % điểm gián tiếp; chỉ Admin được dùng “Sửa điểm đặc thù”.
- [x] Admin/Trưởng phòng có thể điều chỉnh tỷ lệ quỹ điểm trực tiếp và gián tiếp cho từng kế hoạch; mặc định 50% / 50%; Planner không được tự thay đổi tỷ lệ quỹ này.
- [x] Planner được tạo mới và chỉnh nội dung KH Chờ duyệt / Đang lập; nhập tuyến, thời gian đi/về, loại hình, số lượng mẫu, vật tư, số lượng người dự kiến, cán bộ gián tiếp; chạy thử đề xuất và thêm/bớt người trên KH chưa duyệt.
- [x] Planner không được sửa bảng định mức chung, KH đã duyệt/chốt, nhân sự/tỷ lệ điểm của KH đã duyệt; không được nhập đè tổng điểm KH và không được quản lý tài khoản.
- [x] Nhân viên chỉ xem dữ liệu.

## 4. Tính điểm và cơ cấu quỹ trực tiếp / gián tiếp
- [x] Tổng điểm KH tự động bằng Tổng (Số lượng từng loại mẫu × Định mức điểm tương ứng). Admin có nút “Sửa điểm đặc thù” để nhập đè tổng điểm nếu tuyến đi xa hoặc địa hình phức tạp; giá trị được lưu riêng, không thay đổi định mức mẫu.
- [x] Tỷ lệ quỹ trực tiếp / gián tiếp mặc định 50% / 50%, Admin/Trưởng phòng có thể điều chỉnh theo từng kế hoạch; điểm trực tiếp được chia đều theo tỷ lệ quỹ trực tiếp, điểm gián tiếp được tính theo tỷ lệ người nhận trên quỹ gián tiếp.
- [x] Tổng tỷ lệ % gián tiếp không bắt buộc đủ 100%; vẫn lưu và tính điểm theo tỷ lệ đã nhập, phần quỹ còn lại chưa phân bổ. Tổng tỷ lệ trên 100% không được lưu.
- [x] Một cán bộ có thể cùng KH vừa có điểm trực tiếp vừa có tỷ lệ/điểm gián tiếp; tổng điểm nhận trong KH bằng tổng hai phần.
- [x] Thêm/bớt người trực tiếp hoặc chỉnh tỷ lệ gián tiếp làm tính lại điểm KH và cập nhật tức thì bảng tổng hợp toàn phòng.

## 5. Tự động bố trí nhân sự
- [x] Có nút “Tự động bố trí nhân sự lấy mẫu” cho các KH chưa có người đi hiện trường.
- [x] Chống trùng lịch tuyệt đối: kiểm tra khoảng [Thời gian đi – Thời gian về], không xếp một cán bộ vào hai KH có khung giờ trùng hoặc giao nhau trong cùng ngày.
- [x] Sắp KH cần chia theo Tổng điểm giảm dần; với từng KH ưu tiên cán bộ hợp lệ (không trùng lịch) có Tổng điểm công tích lũy thấp nhất, gồm điểm trực tiếp + gián tiếp trong kỳ hiện tại; nếu bằng điểm, ưu tiên người đi ít chuyến hơn.
- [x] Đề xuất phải được lưu theo hành động có quyền và không ghi đè/đổi lịch KH đã duyệt.

## 6. Báo cáo và xuất dữ liệu
- [x] Bảng thống kê điểm công lọc theo Tháng, Quý, Năm hoặc Khoảng ngày tùy chọn; hiển thị đủ 10 cán bộ với STT, Họ tên, Chức vụ, số chuyến trực tiếp, số KH gián tiếp, tổng điểm trực tiếp, tổng điểm gián tiếp, tổng điểm công.
- [x] Tỷ lệ % điểm công toàn phòng = (Tổng điểm công cán bộ / Tổng điểm công toàn bộ 10 cán bộ trong kỳ lọc) × 100%, làm tròn 2 chữ số; kèm thanh tiến trình so với mốc cân bằng 10%/người.
- [x] Có biểu đồ cột xếp chồng so sánh điểm trực tiếp và gián tiếp, đồng thời thể hiện tỷ lệ % giữa 10 cán bộ.
- [x] “Copy lịch gửi Zalo” xuất văn bản sạch gồm tên tuyến, thời gian đi/về, cán bộ trực tiếp, cán bộ gián tiếp, thiết bị cần chuẩn bị để dán vào nhóm chat.
- [x] “Xuất file Excel (.xlsx)” tạo workbook có 2 sheet: Sheet 1 Chi tiết phân công, điểm trực tiếp và tỷ lệ/điểm gián tiếp từng KH; Sheet 2 Bảng tổng hợp điểm công và tỷ lệ % của 10 cán bộ.

## 7. Giao diện, đồng bộ và dữ liệu mẫu
- [x] Giao diện 100% tiếng Việt, hiện đại, trực quan, thao tác nhanh, responsive tốt trên máy tính và điện thoại.
- [x] Màn hình tổng quan hiển thị đúng thứ/ngày hiện tại và lời chào theo giờ địa phương (sáng/chiều/tối), tự cập nhật khi thời gian chuyển.
- [x] Dùng database thực tế để nhiều cán bộ cùng truy cập và đồng bộ dữ liệu; dữ liệu nghiệp vụ tồn tại qua tải lại, khởi động lại và triển khai.
- [x] Tần suất nghiệp vụ thực tế: 10 cán bộ kỹ thuật, trung bình 2–3 tuyến/kế hoạch quan trắc mỗi ngày.
- [x] Khởi tạo sẵn 10 tài khoản cán bộ (01 Admin, 01 Planner, 08 Nhân viên kỹ thuật); màn hình đăng nhập hiển thị sẵn thông tin đăng nhập mẫu để test nhanh.
- [x] Khởi tạo 11 loại hình quan trắc đúng định mức tại mục 2.
- [x] Khởi tạo 04 KH mẫu: 02 KH đã duyệt có sẵn phân công cán bộ trực tiếp và tỷ lệ % cán bộ gián tiếp để thấy cách tính 50%-50%; 02 KH chờ duyệt chưa xếp người trực tiếp để chạy thử “Tự động bố trí nhân sự”.

## 8. Đóng gói, kiểm tra và triển khai
- [x] Có route manifest đồng bộ với các trang ứng dụng; API không được khai báo như trang.
- [x] Mọi lỗi TypeScript có ý nghĩa được xử lý; Preview server trả lời HTTP và health endpoint thành công.
- [x] Cấu hình Docker/build dùng server + database managed, endpoint health không yêu cầu đăng nhập; schema migrations và dữ liệu mẫu được khởi tạo an toàn.
- [x] Lưu phiên bản ứng dụng vào checkpoint canonical main và chỉ báo URL sau khi publish thành công. Ứng dụng demo publish ở quyền riêng tư mặc định, không tự chuyển thành công khai.
