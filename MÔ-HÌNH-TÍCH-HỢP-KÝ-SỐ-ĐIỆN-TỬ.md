# MÔ HÌNH TÍCH HỢP KÝ SỐ ĐIỆN TỬ
![Digital Sinature Model](https://raw.githubusercontent.com/VietOpenCPS/pki/master/docs/digital-signature-model.jpg)
## Mô hình
Mô hình gồm 2 thành phần chính: Client và Server.
Thành phần Client bao gồm:
* USB Token: Là thiết bị điện tử có chứa chứng thư số và cặp khóa tương ứng của người dùng do CA cung cấp cho người dùng.
* Browser Plugin: Là một trình cắm vào trình duyệt do thực hiện việc kết nối vào USB Token để phục vụ việc ký số điện tử trên trình duyệt.
* Client Signer: Là một thư viện phía client. Thư viện này sẽ truyền vào một tài liệu (hoặc hash key của tài liệu) được cung cấp từ phía server dựa tới Plugin của trình duyệt để thực hiện việc ký số điện tử.

Thành phần Server bao gồm:
* Document: Tài liệu của người dùng cần được ký số điện tử
* Hash Key Generator: là một trình tạo hash key cho một tài liệu của người dùng.
* Server Signer: Là trình tạo văn bản được ký bằng cách kết hợp văn bản gốc và chữ ký trả về từ phía client.
* Signed Document: Là tài liệu của người dùng đã được ký số điện tử.
* Key Store: Là kho chứa các chứng thư điện tử của các tổ chức và cá nhân.
* Revocation List: Là danh sách các chứng thư đẵ được thu hồi. Danh sách này được cung cấp bởi CA
* Document Validator: là trình thực hiện việc verify tại liệu đã được ký số điện tử dựa trên Key Store và Revocation List

## Quy trình ký số điện tử
* Client Signer yêu cầu phía server một đối tượng có chứa chuỗi hash key của văn bản cần ký số và kèm theo thuật toán hashing
* Hash Key Generator sinh ra hash key kèm theo thuật toán hashing từ một tập tin tài liệu cần được ký số và gửi về client.
* Client Signer sau khi nhận được hash key từ phía server sẽ triệu gọi Browser Plugin để thực hiện việc ký số đối với hash key bằng USB Token (USB Token sẽ thực hiện việc ký số).
* Client  Signer sau khi nhận được chữ ký số từ  Browser Plugin sẽ gửi về phía server cho trình Server Signer.
* Server Signer khi nhận được chữ ký số từ client sẽ thực hiện việc ký số lên văn bản cần ký số và tạo ra văn bản đã được ký số điện tử.
* Văn bản sau khi được ký sẽ được trình Document Validator thực hiện việc xác nhận lại văn bản vừa được ký số có hợp lệ hay không dựa vào Key Store và Revocation List và trả về trạng thái hợp lệ của văn bản.
