# Học thực hành Phát triển ứng dụng Web 2

Cập nhật: 02/01/2027. Kho này dùng làm điểm bàn giao giữa các cuộc trò chuyện và mô hình AI. Chỉ khẳng định đã hoàn thành khi người học xác nhận.

## Mục tiêu và cách hướng dẫn
Người học muốn tự thực hành, được hướng dẫn chi tiết từng thao tác, giải thích dễ hiểu, kiểm tra từng mốc và xử lý lỗi. Cuối mỗi lần trao đổi có thay đổi, cập nhật trạng thái, lỗi, kết quả, bước tiếp theo vào kho nếu có quyền ghi; nêu rõ nếu không lưu được. Không giả định máy của người học giống máy trợ lý. Không lưu mật khẩu, dữ liệu riêng tư hoặc toàn bộ trò chuyện nhạy cảm; kho đang công khai.

## Tài liệu đã đọc
- De_03_Phat_trien_ung_dung_Web_2.docx: đề số 03, 60 phút, không dùng tài liệu trong thi. Tên dự án MaSVHotenDeSo. QLMONHOC.mdf trong App_Data, bảng MONHOC (MaMH khóa chính, TenMH, SoTinChi, SoTiet), hai mẫu; DanhSachMH.aspx hiển thị, link Sửa sang SuaMH.aspx, nút LƯU cập nhật.
- baitapthuchanh_ngay8_9_26.docx: đề mẫu tương tự QLVATTU/VATTU (MaVT, TenVT, DVTinh, PhanTram), DanhsachVT.aspx, SuaVT.aspx. Đề lẫn từ nhà xuất bản/sản phẩm; hiểu đối tượng là vật tư, hỏi giảng viên khi cần. Phần bài tập bổ sung yêu cầu 10 vật tư; đề mẫu nêu 2.
- Huongdanthuchanh_Baitap_8_9_26 (1).docx: hướng dẫn VATTU đến trang danh sách, còn thiếu phần sửa. Dùng SQL Server riêng; đề lại yêu cầu MDF trong App_Data.
- Huong_dan_thuc_hanh_Quan_ly_Thiet_bi_VS2022_LocalDB.docx: bài tương tự QLTHIETBI, giả định VS2022, .NET Framework 4.8, Web Forms, LocalDB; mới hướng dẫn tạo CSDL, phần danh sách/sửa là bước tiếp theo. Không coi các giả định đã được xác nhận trên máy người học.

## Trạng thái
- Ngày 02/01/2027 người học xác nhận đã cài VS 2022 và SQL 2022. Chưa kiểm tra LocalDB hoặc mẫu Web Forms. Các lỗi cài bên dưới là lịch sử.
- Bắt đầu đề 03, Câu 1. Đã trích đề trong chat và hướng dẫn tạo project C# ASP.NET Web Application (.NET Framework 4.8), Empty + Web Forms, tên kết thúc 03. Chờ xác nhận có Web.config và App_Data rồi tạo QLMONHOC.mdf.
- Lộ trình: (1) kiểm tra môi trường; (2) tạo project Web Forms; (3) tạo MDF và bảng + 2 bản ghi; (4) connectionStrings; (5) GridView danh sách; (6) trang sửa, SELECT và UPDATE tham số hóa; (7) chạy thử sửa và kiểm tra dữ liệu; (8) luyện VATTU; (9) tự làm trong 60 phút.
- Lưu ý namespace C# có thể khác tên project bắt đầu bằng số; dùng namespace thực tế Visual Studio tự tạo. Giữ directive trang do VS tạo khi dán markup. Kết nối LocalDB dựa trên |DataDirectory| và kiểm tra cấu hình thực tế; tránh hai bản MDF khác nhau do sao chép.
- Chưa có mã dự án hoặc chức năng đã kiểm thử trên Windows.

## Bắt đầu lại ở cuộc chat mới
Gửi AI: “Hãy đọc README và các nhật ký học mới nhất tại https://github.com/ThanTuan399/BE_TH; hướng dẫn mình tiếp từ trạng thái đã xác nhận, không tự đánh dấu hoàn thành. Sau mỗi mốc hãy cập nhật Git nếu có quyền và báo rõ kết quả lưu.”

Khi AI không truy cập được kho riêng tư hoặc không có quyền ghi, người học cần cung cấp nội dung/file mới nhất hoặc tự commit phần tóm tắt AI soạn. Không bảo đảm tự đồng bộ giữa các AI hay sau khi cuộc chat kết thúc.

## Cập nhật môi trường 01/01/2027

Người học muốn gỡ môi trường hiện tại và cài lại theo hướng dẫn VS 2022, giữ VS Code. Ảnh Installed apps cho thấy Visual Studio Community 2026, 2026 Insiders, Visual Studio Installer, VS Code và .NET SDK 10.0.301, 10.0.400, 11.0.100 (from Visual Studio). Chưa xác nhận đã gỡ phần nào. Hướng dẫn gỡ hai bản Visual Studio 2026 bằng Installer, giữ VS Code và Installer; chưa cần gỡ các SDK do có thể dùng cho dự án khác. Chưa xác nhận LocalDB hay cài VS2022. Tiếp tục sau khi người học báo kết quả.

### Vướng mắc Visual Studio Installer
Ảnh cho thấy thông báo “Cannot start another instance of the installer while this instance is running”, Visual Studio 2026 Insiders có trạng thái Setup paused; SSMS 22 xuất hiện trong Installer. Chưa xác nhận bản Community thường đã gỡ hoặc quá trình đang chạy là cài hay gỡ. Hướng dẫn đóng thông báo, chỉ dùng một cửa sổ Installer, kiểm tra hoạt động trước khi tiếp tục; giữ SSMS. Chưa xác nhận đã xử lý.

### Bắt đầu cài Visual Studio 2022
Người học báo đã gỡ xong. Chưa xác minh độc lập tình trạng từng bản; chưa cài VS 2022. Hướng dẫn tải Visual Studio Community 2022 từ trang Microsoft Older Downloads, chọn ASP.NET and web development, kiểm tra .NET Framework 4.8 targeting/developer pack và SQL Server Express LocalDB. Giữ SSMS và VS Code. Chờ xác nhận cài xong và kiểm tra mẫu dự án, LocalDB.

### Tải VS 2022
Người học gặp trang hoàn thiện hồ sơ Microsoft khi dùng liên kết Older Downloads; ảnh phần 2022 liệt kê Professional/Enterprise, không thấy Community. Hướng dẫn thử bootstrapper Community 2022 chính thức qua tài liệu Microsoft, kiểm tra Installer hiển thị 2022 trước cài. Chưa xác nhận tải hoặc cài thành công. Không ghi thông tin tài khoản cá nhân vào kho công khai.

### Prompt dành cho AI tiếp theo
Xem [PROMPT_CHO_AI.md](PROMPT_CHO_AI.md): hướng dẫn đọc tiến độ, dạy từng bước, kiểm tra thực tế và cập nhật Git. Trạng thái mới nhất vẫn lấy theo README và nhật ký, không theo snapshot cũ trong prompt.

### Mở bộ cài VS 2022
Người học báo nhấn mở bộ cài không thấy phản hồi. Video ngắn cho thấy tệp vs_Community (1), Microsoft, file version 17.14.38010.16, Explorer còn hiển thị, không thấy lỗi trong các khung hình; không đủ kết luận nguyên nhân hoặc hoạt động sau video. Hướng dẫn thử một lần bằng chuột phải Run as administrator, chờ, kiểm tra Installer và báo trạng thái; chưa xác nhận cài đặt thành công.

### Làm rõ triệu chứng
Người học xác nhận khi mở bộ cài cửa sổ bật chớp nhoáng rồi tắt, không đọc được lỗi. Chưa xác định nguyên nhân. Bước tiếp: tìm nhật ký dd_bootstrapper hoặc dd_client mới nhất trong %TEMP% và xem thông báo lỗi; không xóa Installer vì còn SSMS. Chưa có log và chưa cài thành công.

### Kết quả tìm log
Ảnh cho thấy tìm dd_bootstrapper trong Temp trả về 0 kết quả; không kết luận chưa có log ở vị trí khác. Tiếp tục tìm dd_client hoặc dd_setup và gửi kết quả. Chưa xác định nguyên nhân bộ cài chớp rồi tắt.

### Phân tích nhật ký được gửi
Đã đọc dd_setup_20270101170457.log: ghi quá trình gỡ các thành phần Visual Studio Insiders 18, kết thúc 17:09:57 với Completed uninstall. Nhật ký trước lần thử mở VS2022 khoảng 17:34, do đó không cho biết nguyên nhân cửa sổ bộ cài mới tắt. Cần tìm log dd_client/dd_setup mới nhất gần lần mở hoặc kiểm tra trong Visual Studio Installer tab Available. Không lưu nhật ký thô (có dữ liệu máy) vào kho công khai.

### Không tìm thấy dd_client
Ảnh tìm dd_client trong Temp trả về 0 kết quả. Chưa xác định lỗi bootstrapper. Tiếp theo kiểm tra Visual Studio Installer tab Available hoặc Installed xem Community 2022 có được nhận diện; không xóa Installer vì SSMS dùng chung.

### Nghi tiến trình cài đặt bị kẹt
Người học hỏi liệu ứng dụng hoặc tiến trình còn chạy chặn khởi động bộ cài. Trước đó từng có thông báo installer khác đang chạy, nhưng chưa chứng minh nguyên nhân hiện tại. Hướng dẫn kiểm tra một phiên installer; lưu công việc, khởi động lại Windows nếu không có cài đặt đang chạy và thử bộ cài 2022 một lần, quan sát kết quả. Chưa xác nhận đã khởi động lại hay sửa được.

### Sau khi khởi động lại
Người học xác nhận đã restart nhưng bộ cài VS Community 2022 vẫn chớp lên rồi tắt. Nguyên nhân chưa xác định. Hướng dẫn dùng Reliability Monitor (perfmon /rel) xem lỗi gần giờ thử, hoặc kiểm tra Available của Visual Studio Installer; không xóa Installer/SSMS. Chưa có kết quả chẩn đoán mới.

### Reliability Monitor
Ảnh ngày 01/01/2027 chỉ thấy informational events, các mục gỡ thành phần trước đó; chưa thấy lỗi cụ thể bộ cài 2022. Chưa kết luận không có lỗi vì dữ liệu có thể chưa cập nhật. Bước tiếp: Event Viewer > Windows Logs > Application, tìm Error đúng thời điểm mở bộ cài, xem General; không xóa hoặc sửa dữ liệu.

### Mục tiêu và phân tích cài VS 2022
Người học cần VS2022 để luyện đúng môi trường thi tại trường. Từng dùng/cài VS2026 nhưng chưa chứng minh nó hoạt động đầy đủ; không thể suy ra VS2022 không tương thích máy. Đính chính: hai phiên bản lớn có thể cài song song; việc gỡ VS2026 không phải điều kiện bắt buộc. File bootstrapper quan sát có file version 17.14, chưa xác nhận Product version/channel. Không có lỗi mới trong Reliability Monitor; cần kiểm tra Event Viewer cùng thời điểm hoặc tab Available của Installer và bằng chứng Product version. Không xóa Installer chung với SSMS, không thay chính sách hay tắt bảo mật.

### Ảnh tab Available
Ảnh tab Available chỉ hiển thị các bản Visual Studio 2026 Stable và Insiders trong vùng quan sát; không thấy Community 2022. Installer mở được; chưa kết luận nguyên nhân bộ cài 2022 tắt. Bước tiếp: đóng Installer nếu không có thao tác đang chạy, chạy bootstrapper 2022 qua PowerShell Start-Process -Wait -PassThru để thu mã thoát, không coi mã 0 là đã cài; chờ kết quả người học. Giữ SSMS.

### Lỗi đường dẫn Installer
Ảnh khi thử cài VS2022 hiện Visual Studio Installer: “The filename, directory name, or volume label syntax is incorrect.” Chưa biết chính xác đường dẫn gây lỗi hay cách người dùng khởi chạy. Hướng dẫn sao chép bootstrapper mới sang C:\VS2022Setup\vs2022.exe và chạy một lần; nếu vẫn lỗi kiểm tra TEMP/TMP và đường dẫn cài đặt, không thay đổi chưa có bằng chứng. Chưa xác nhận sửa được.

### 02/01/2027 — Đã cài VS 2022 và SQL 2022 theo xác nhận của người học. Tiếp tục Câu 1 đề 03 theo mục Trạng thái.
