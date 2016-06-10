# MÔ HÌNH TÍCH HỢP KÝ SỐ ĐIỆN TỬ
## Mô hình kiến trúc
![opencps-pki-structure](https://raw.githubusercontent.com/VietOpenCPS/pki/master/docs/opencps-pki-structure.jpg)

Mô hình gồm 2 thành phần chính: Client và Server.
Thành phần Client bao gồm:
* USB Token: Là thiết bị điện tử có chứa chứng thư số và cặp khóa tương ứng của người dùng do CA cung cấp cho người dùng.
* Browser Plugin: Là một trình cắm vào trình duyệt do thực hiện việc kết nối vào USB Token để phục vụ việc ký số điện tử trên trình duyệt.
* Client Signer: Là một thư viện phía client. Thư viện này sẽ truyền vào một tài liệu (hoặc hash key của tài liệu) được cung cấp từ phía server dựa tới Plugin của trình duyệt để thực hiện việc ký số điện tử.

Thành phần Server bao gồm:
* Document: Tài liệu của người dùng cần được ký số điện tử
* Fdf Signature: Là một thành phần phục vụ việc ký số điện tử và xác nhận ký số điện tử cho các tập tin văn bản pdf.
* Xml Signature: Là một thành phần phục vụ việc ký số điện tử và xác nhận ký số điện tử cho các tập tin xml.
* Signed Document: Là tài liệu của người dùng đã được ký số điện tử.
* Key Store: Là kho chứa các chứng thư điện tử của các tổ chức và cá nhân.
* Revocation List: Là danh sách các chứng thư đẵ được thu hồi. Danh sách này được cung cấp bởi CA
* OpenCPS: Là hệ thống Core của OpenCPS

## Quy trình ký số điện tử
![opencps-pki-signing](https://raw.githubusercontent.com/VietOpenCPS/pki/master/docs/opencps-pki-signing.jpg)
* Client yêu cầu phía Server một đối tượng có chứa chuỗi hash key của văn bản cần ký số và kèm theo thuật toán hashing
* Server sinh ra hash key kèm theo thuật toán hashing từ một tập tin tài liệu cần được ký số và gửi về Client.
* Client sau khi nhận được hash key từ phía server sẽ triệu gọi Browser Plugin để thực hiện việc ký số đối với hash key bằng USB Token (USB Token sẽ thực hiện việc ký số).
* Client sau khi nhận được chữ ký số từ  Browser Plugin sẽ gửi về phía server cho Server chữ ký số kèm chứng thư số của người dùng.
* Server khi nhận được chữ ký số và chứng thư số của người dùng từ Client sẽ thực hiện việc đính kèm chữ ký số lên văn bản cần ký số và tạo ra văn bản đã được ký số điện tử.

##Quy trình xác nhận ký số điện tử
![opencps-pki-verification](https://raw.githubusercontent.com/VietOpenCPS/pki/master/docs/opencps-pki-verification.jpg)
* Văn bản sau khi được ký sẽ được tách thành 3 thành phần: Dữ liệu văn bản; Chữ ký số; Chứng thư của người dùng.
* Sau khi có được chứng thư của người dùng. Hệ thống sẽ tiến hành xác nhận tính hợp lệ của chứng thư dựa vào  Key Store và Revocation List và trả về trạng thái hợp lệ của chứng thư.
* Nếu chứng thư của người dùng hợp lệ. Hệ thống sẽ tiến hành giải mã chữ ký số bằng Khóa công khai lấy được từ chứng thư người dùng và tạo ra một hash key từ chữ ký số.
* Từ dữ liệu văn bản hệ thống sẽ sinh ra một hash key cho dữ liệu văn bản đó và tiến hành so sánh với hash key được giải mã tử chữ ký số và trả về trạng thái hợp lệ của chữ ký số.
