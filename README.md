# ePharmacity

**ePharmacity** là ứng dụng quản lý nhà thuốc được xây dựng bằng C# WinForms trên nền tảng .NET Framework 4.7.2. Ứng dụng hỗ trợ toàn bộ quy trình quản lý bán hàng, quản lý thuốc, quản lý khách hàng, quản lý đơn hàng và báo cáo, phù hợp cho các hiệu thuốc vừa và nhỏ.

## Nhóm thực hiện

- Lê Vũ Hải — 23110209
- Huỳnh Thanh Nhân — 23110280
- Huỳnh Hoài Phương — 23110289
- Lê Thị Thảo — 23110321
- Vũ Minh Khang — 23110238

## Tổng quan

- Dự án chính: `NhaThuoc.sln`
- Ứng dụng: `NhaThuoc` (Windows Forms)
- Mục tiêu: xây dựng hệ thống quản lý nhà thuốc, tự động hóa nghiệp vụ bán hàng và kho, hỗ trợ báo cáo và tra cứu dữ liệu.
- Công nghệ chính: .NET Framework 4.7.2, C#, Windows Forms, SQL Server, ADO.NET, OpenXML, EPPlus.

## Mô tả chức năng

1. Quản lý thuốc
   - Thêm, sửa, xóa, tìm kiếm thuốc.
   - Theo dõi tồn kho, hạn dùng và giá bán.
   - Phân loại thuốc theo nhóm và nhà cung cấp.

2. Quản lý bán hàng
   - Tạo đơn hàng, tính toán tổng tiền, nợ và chiết khấu.
   - Xử lý bán hàng trực tiếp cho khách hàng.
   - Lưu lịch sử giao dịch để tra cứu và xem báo cáo sau này.

3. Quản lý khách hàng
   - Lưu thông tin khách hàng, liên hệ và lịch sử mua hàng.
   - Hỗ trợ tìm kiếm khách hàng nhanh và xem công nợ.

4. Quản lý đơn hàng và trả hàng
   - Theo dõi trạng thái đơn hàng, chi tiết đơn và trạng thái thanh toán.
   - Hỗ trợ quản lý trả hàng, hoàn tiền và cập nhật tồn kho.

5. Quản lý công nợ
   - Ghi nhận công nợ khách hàng.
   - Theo dõi khoản phải thu, ngày hạn thanh toán và lịch sử trả nợ.

6. Báo cáo và xuất dữ liệu
   - In báo cáo xuất nhập hàng, báo cáo doanh thu, báo cáo tồn kho.
   - Xuất dữ liệu Excel bằng thư viện ClosedXML và EPPlus.

7. Quản lý phản hồi khách hàng
   - Lưu trữ phản hồi từ khách hàng.
   - Xem chi tiết phản hồi và tình trạng xử lý.

## Công nghệ sử dụng

- .NET Framework 4.7.2
- C#
- Windows Forms (WinForms)
- SQL Server / LocalDB
- ADO.NET để kết nối và thao tác dữ liệu
- ClosedXML và EPPlus để xuất/nhập Excel
- DocumentFormat.OpenXml để tương tác với file Office Open XML

## Yêu cầu hệ thống

- Hệ điều hành: Windows
- Phần mềm: Visual Studio 2017/2019/2022
- .NET Framework 4.7.2
- SQL Server hoặc LocalDB

## Cài đặt và chạy

1. Mở `NhaThuoc.sln` trong Visual Studio.
2. Khôi phục gói NuGet hoặc đảm bảo thư mục `packages/` có đủ thư viện.
3. Cấu hình kết nối cơ sở dữ liệu nếu cần (thông thường trong `App.config` hoặc mã nguồn kết nối).
4. Thiết lập `NhaThuoc` làm dự án khởi động.
5. Chạy ứng dụng bằng `F5` hoặc `Debug > Start Debugging`.

## Dữ liệu và SQL

- Thư mục `NhaThuoc/` chứa nhiều tập tin SQL để tạo bảng, thêm dữ liệu mẫu và kiểm tra cấu trúc.
- Tập tin SQL quan trọng:
  - `Create_Sample_Data.sql`
  - `Check_Data.sql`
  - `Check_Donhang_Structure.sql`
  - `Create_HoanTra_Table.sql`

## Ghi chú

- Kiểm tra chuỗi kết nối SQL trong mã nguồn hoặc `App.config` để đảm bảo ứng dụng kết nối đúng cơ sở dữ liệu.
- Dự án sử dụng `ClosedXML`, `DocumentFormat.OpenXml`, `EPPlus` để xử lý export/import Excel.

## Liên hệ

- Xem các form trong thư mục `NhaThuoc/GiaoDien` để biết chi tiết giao diện và nghiệp vụ.
- Xem các tập tin SQL để biết cách xây dựng dữ liệu và cấu trúc bảng.
