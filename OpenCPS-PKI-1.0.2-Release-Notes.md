# Chức năng
* Tạo hash key (digest message) cho tài liệu pdf phía server.
* Ký số tài liệu pdf từ chữ ký số có sẵn.
* Ký số cho hash key (digest message) trên trình duyệt bằng token của Ban cơ yếu
* Ký số cho hash key (digest message) trên trình duyệt bằng token sử dụng Browser token signing

#Thay đổi
* Bổ xung ký tài liệu pdf từ pkcs7 được trả về từ client
* Bổ xung lấy thông tin chi tiết chữ ký từ trình xác nhận chữ ký
* Verify chữ ký trước khi ký vào tài liệu

# Download
* https://github.com/VietOpenCPS/pki/releases/tag/1.0.0

# Report bugs
* https://github.com/VietOpenCPS/pki/issues