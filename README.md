# LTD CMMS

## Bảo mật

Xem [báo cáo rà soát và hướng dẫn áp dụng Rules ngày 11/11/2026](docs/SECURITY-REVIEW-2026-11-11.md). Web đã bổ sung tài khoản chờ duyệt và chống chèn mã; cần quản trị viên Publish Rules Firebase đã đối chiếu để bảo vệ dữ liệu trên máy chủ.

## Cài đặt bảo mật bắt buộc

1. Trong Firebase Console, bật **Authentication > Sign-in method > Email/Password**.
2. Tạo từng tài khoản bằng email công ty/cá nhân, gửi và hoàn tất xác minh email. Không tạo mật khẩu trong mã nguồn.
3. Điền Web App config vào `assets/js/firebase-config.js`.
4. Trong Realtime Database, tạo hồ sơ cho từng UID tại `users/<uid>`:
   `{ "displayName": "Nguyen Van A", "role": "technician" }`.
5. Dán nội dung `firebase/database.rules.json` vào tab **Rules** của Realtime Database và Publish.

Nếu email chưa xác minh, màn hình đăng nhập sẽ tự gửi lại liên kết xác minh. Hãy mở email, hoàn tất xác minh, rồi đăng nhập lại.

## Vận hành CMMS

- Ứng dụng yêu cầu đăng nhập lại mỗi khi trang được mở; phiên Firebase cũ được đóng chủ động.
- `accountHistory/<uid>` lưu tạo tài khoản, đăng nhập và đăng xuất của từng tài khoản.
- `deviceHistory` lưu lịch sử thao tác CMMS: thêm, sửa, xóa và nhập/xuất dữ liệu.
- `admin`, `manager` và `technician` đều được thao tác nghiệp vụ; `viewer` chỉ có quyền xem. Chỉ `admin` được quản lý tài khoản và phân quyền.
- Sau mỗi lần thay đổi, upload lại `index.html`, `assets/css/app.css`, `assets/js/app.js`, `assets/js/auth.js` và publish lại Firebase Rules.

Vai trò: `admin` quản trị người dùng và dữ liệu; `manager` được chỉnh sửa nghiệp vụ; `technician` và `viewer` chỉ xem. Firebase Rules là lớp kiểm soát bắt buộc trên máy chủ, nên người dùng không thể vượt quyền chỉ bằng cách sửa trình duyệt.

## Chạy ứng dụng

Mở bằng máy chủ tĩnh, ví dụ `npx serve .`, vì JavaScript module không được trình duyệt cho phép chạy ổn định qua đường dẫn file trực tiếp.

## Cầu nối máy CNC Neway 1260S

- Tải [gói Windows](downloads/Neway-1260S-Bridge.zip), đọc [hướng dẫn](tools/fanuc-bridge/README-VI.txt).
- Cầu nối chỉ đọc thông tin/trạng thái CNC, đăng nhập Firebase bằng tài khoản CMMS đã xác minh và PATCH riêng `cncs/neway-1260s`. Không đóng kèm DLL hoặc thông tin đăng nhập.
- Dữ liệu FOCAS thật có nhãn riêng và hết hạn sau 30 giây không nhận tín hiệu mới. Không tự tạo số liệu mô phỏng khi thêm máy. Các bản ghi cũ chưa rõ nguồn vẫn được giữ nhưng không coi là tín hiệu thật.
- Cầu nối đọc thêm tốc độ trục chính/chạy dao thực tế (đúng đơn vị và số thập phân), số O hiện tại/chính; API tùy chọn lỗi không làm mất trạng thái cơ bản. Tốc độ đặt, override, dòng lệnh NC, bộ đếm và alarm chi tiết chưa được đọc.
- Kiểm thử: `node --test tests/cnc-status.test.mjs`, `pwsh -NoProfile -File tests/fanuc-bridge.Tests.ps1`, `pwsh -NoProfile -File tests/fanuc-reader.Tests.ps1`, `python3 tests/cnc-browser-smoke.py` (cần Playwright/Chromium). Các kiểm thử dùng dữ liệu giả, không truy cập CNC hoặc Firebase thật.

## Báo cáo vận hành CNC theo tuần, tháng, quý

Nút **Báo cáo vận hành CNC** thay xuất danh sách CSV. Có tổng quan theo chương trình và nhật ký chu kỳ, Excel OOXML 2 sheet và in/PDF. Tính RUN/STOP/HOLD/alarm từ phiên quan sát FOCAS; không coi mất dữ liệu là dừng hoặc setup.

Cập nhật cầu nối kèm `ReportCollector.ps1`, giữ `lib`, config và `report-outbox` cũ. Quản trị viên cần thêm **chỉ nhánh** trong [mảnh Rules](firebase/cnc-reports.rules-fragment.json) vào Rules đang chạy rồi Publish. Không thay Rules sản xuất bằng bản cũ trong repository, không mở quyền công khai. `FIREBASE UPDATED` chỉ xác nhận telemetry; `REPORTS UPDATED` xác nhận thống kê đã lưu.

Cầu nối giữ tổng tích lũy theo ngày/phiên và lưu cục bộ trước khi gửi. Gửi lại cùng phiên không cộng đôi. Khoảng đọc >15 giây/mất tín hiệu/đồng hồ quay lùi không được ngoại suy. Các phiên chồng nhau bị loại khỏi báo cáo. Không khôi phục số liệu cũ từ trạng thái mới nhất. Đây chưa phải OEE theo lịch ca.

Chỉ đọc tham số 6711 để thử lấy bộ đếm. Mặc định chưa quy đổi thành sản lượng: cần đối chiếu trên CNC và xác nhận `partCounterVerified`/`partsPerCount`. Không dùng số lần Cycle Start thay số sản phẩm; chưa phân loại đạt/lỗi hoặc setup. Có thể xuất tăng bộ đếm thô và độ phủ quan sát.

Kiểm thử bổ sung: `node tests/cnc-reports.test.mjs`, `pwsh -NoProfile -File tests/cnc-collector.Tests.ps1`. Báo cáo XLSX đã được kiểm tra ZIP/XML và mở bằng OpenPyXL; UI/browser dùng dữ liệu giả, không tạo số liệu trong Firebase thật.

### Chu kỳ và thời gian CNC — bản không đọc PMC

Bản hiện tại chỉ dùng FOCAS CNC; đã loại bỏ hoàn toàn API đọc PMC và luồng nền, không chỉ tắt cấu hình. Reader có `AccessMode=FOCAS_STATUS_ONLY_V1`; PowerShell từ chối tái sử dụng lớp C# cũ. Config cũ bật PMC không có tác dụng. Khi cập nhật phải đóng PowerShell cũ trước.

Giao diện PART COUNT, RUN TIME, CYCLE TIME và đèn logic từ trạng thái FOCAS. START bắt đầu, STOP/RESET kết thúc hàng; HOLD/resume không tạo hàng mới. Không khẳng định nút Cycle Start hoặc M30; sai số theo chu kỳ đọc, chu kỳ quá ngắn có thể bị bỏ lỡ. Đây không phải đọc bóng đèn vật lý. Không có chức năng sửa ladder/ghi tham số hay điều khiển CNC.

Excel chỉ Tổng quan và Theo ngày. Dữ liệu lịch sử vẫn giữ, không dựng lại chu kỳ từ tổng hợp ngày. Đèn xanh RUN, vàng HOLD, đỏ alarm, xám dừng/mất tín hiệu.

Kiểm thử: `pwsh -NoProfile -File tests/fanuc-access.Tests.ps1` xác nhận allowlist native và không có PMC/thread; `pwsh -NoProfile -File tests/cnc-cycles.Tests.ps1` kiểm tra START/HOLD/STOP/RESET và dữ liệu thiếu. Bản ZIP StatusOnly là đường tải ưu tiên để tránh nhầm với bản cũ.

### Đồng bộ web và đồng hồ

Telemetry CNC được đọc ngay sau đăng nhập, độc lập với kho, presence và lịch sử alarm. GET không dùng cache, có timeout và chặn yêu cầu chồng. Mỗi nhánh lỗi không ngăn hiển thị nhánh khác. Dòng trạng thái đồng bộ trên trang CNC phân biệt lỗi đọc Firebase với tín hiệu quá hạn.

Độ mới tín hiệu dùng độ lệch thời gian đo từ server timestamp trên presence của chính phiên đăng nhập; không sửa đồng hồ Windows. Khi máy tính lệch hơn một phút, web hiển thị cảnh báo để sửa giờ thiết bị (nhật ký do cầu nối vẫn dùng giờ Windows). Không thay đổi API CNC/cầu nối/PMC. Kiểm thử trình duyệt tái hiện alarm endpoint lỗi và đồng hồ lệch 11 phút.

## Bản xem trước lập trình laser Mitsubishi M700

Trong menu web có mục **Lập trình laser MITSU** dành cho ML2512HV2-R: khổ phôi mặc định 2440 × 1220 mm trên hành trình máy 2500 × 1250 mm, chọn gốc chương trình, vẽ/import DXF ASCII và SVG, bắt điểm đầu mút/trung điểm/tâm cung, nhập chiều dài ngay sau khi vẽ đường thẳng, kéo đường kích thước và nhấp đúp số đo để chỉnh riêng contour được đo, di chuyển contour, offset và trim đường thẳng giao nhau, quản lý thứ tự contour, mô phỏng XY, lưu dự án JSON và xem trước NC ISO. Gốc được chọn dịch tọa độ NC tương ứng với G54; phải thiết lập datum giống vậy trên máy. Post vẫn là ISO tổng quát, chưa xác nhận bởi Mitsubishi/nhà chế tạo và không có mặc định pierce, gas, focus/Z hay mã M. Trang giám sát CNC hiện chỉ kết nối FANUC FOCAS, chưa kết nối máy laser Mitsubishi. Xem [hướng dẫn và giới hạn](docs/MITSU-LASER-M700.md).

## Bản CMMS nội bộ offline (12/11/2026)

[Tải LTD-CMMS-Offline](downloads/LTD-CMMS-Offline-20261112.zip) · [Hướng dẫn](tools/ltd-cmms-offline/HUONG-DAN.md).

Bản tách riêng dùng đầy đủ giao diện kho/máy/bảo trì/sửa chữa/báo cáo và giám sát FANUC chỉ đọc. Máy chủ, tài khoản và dữ liệu lưu trên máy tính thu thập, chỉ phục vụ loopback; không Firebase/Internet, không sửa website online. Có tạo admin lần đầu, quản lý tài khoản nội bộ, sao lưu/nhập JSON và thu thập nhiều CNC bằng tiến trình riêng. Chưa bật truyền chương trình CNC hoặc chia sẻ LAN trong bản này.

Build tự chứa từ nguồn giao diện: `python tools/ltd-cmms-offline/build.py`. Không tải thư viện ngoài, không đóng gói DLL có bản quyền hoặc dữ liệu công ty. Kiểm thử API/storage/browser: `python tests/offline-cmms.test.py`; collector: `pwsh -File tests/offline-collector.Tests.ps1`; compile .NET 4.8: `pwsh -File tests/offline-netframework.Tests.ps1 -ReferenceDirectory <net48-refs>`. Chưa kiểm chứng WinForms và CNC thật trên Windows người dùng.

## CMMS Desktop native (12/11/2026)

[Tải LTD-CMMS-Desktop](downloads/LTD-CMMS-Desktop-20261112.zip) · [Hướng dẫn Desktop](tools/ltd-cmms-offline/desktop/HUONG-DAN-DESKTOP.md).

Giao diện Windows WPF riêng, mở bằng `LTD-CMMS.exe`, không dùng trình duyệt/WebView hoặc mở cổng localhost. Dùng chung dữ liệu và tài khoản offline hiện có; không thay giao diện website online. Có bảng và cửa sổ nghiệp vụ native, nhập/xuất và hoàn tất bảo trì nguyên tử, giám sát CNC chỉ đọc, alarm riêng máy, XLSX native có logo LTD. Bản đầu chưa chuyển tất cả biểu đồ web hoặc truyền chương trình CNC.

Kiểm thử phần xử lý: `pwsh -File tests/desktop-cmms.Tests.ps1`; build: `python tools/ltd-cmms-offline/desktop/build-desktop.py` (cần PowerShell/Roslyn và bộ reference .NET Framework 4.8 tại môi trường build). Bản phát hành không yêu cầu những công cụ build này. Chưa xác nhận chạy WPF trên Windows/CNC thật.
