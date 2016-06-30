# THIẾT KẾ CHI TIẾT CÁC THÀNH PHẦN
## Các thư viện bên thứ 3
* [OpenSC](https://github.com/OpenSC/OpenSC): Là các công cụ và thư viện để làm việc với smart cards. OpenSC cung cập một tập các thư viện các tiện ích để làm việc với  smart cards. Trọng tâm chính của nó là trên các thẻ có hỗ trợ hoạt động mật mã, và tạo điều kiện cho việc sử dụng chúng trong các ứng dụng bảo mật như xác thực, mã hóa email và chữ ký số. OpenSC hiện thực các API của chuẩn PKCS#11 mà các ứng dụng hỗ trợ các API này (như Firefox hoặc Thunderbird).  OpenSC được phát hành như là phần mềm mã mở sử dụng giấy phép [LGPL](https://raw.githubusercontent.com/OpenSC/OpenSC/master/COPYING) phiên bản 2.1.
* [Browser token signing](https://github.com/open-eid/browser-token-signing): Đây là một plugin của trình duyệt cho phép ký các văn bản trực tiếp trên trang web với các thẻ thông minh (USB Token cũng là một dạng thẻ thông minh). Dự án này bao gồm một NPAPI plugin cho trình duyệt Firefox và một BHO plugin cho trình duyệt Internet Explorer. Browser token signing được phát hành như là phần mềm mã mở sử dụng giấy phép [LGPL](https://raw.githubusercontent.com/open-eid/browser-token-signing/master/LICENSE.LGPL) phiên bản 2.1.
* [Chrome token signing](https://github.com/open-eid/chrome-token-signing): Đây là thành phần mở rộng của trình duyệt Chrome cho phép ký các văn bản trực tiếp trên trang web với các thẻ thông minh hoặc các thẻ phần cứng khác. Chrome token signing được phát hành như là phần mềm mã mở sử dụng giấy phép [LGPL](https://raw.githubusercontent.com/open-eid/chrome-token-signing/master/LICENSE.LGPL) phiên bản 2.1.
* [hwcrypto.js](https://github.com/open-eid/hwcrypto.js): Đây là một thư viện lập trình Javascript cho phép ký số trên trình duyệt với các thẻ phần cứng. hwcrypto.js giao tiếp với các thẻ phần cứng thông qua plugin của Firefox và Internet Explorer hoặc phần mở rộng của Chrome tại hai dự án Browser token signing và Chrome token signing. hwcrypto.js được phát hành như là phần mềm mã mở sử dụng giấy phép [MIT](https://raw.githubusercontent.com/open-eid/hwcrypto.js/master/LICENSE).
* [iTextPDF](https://github.com/itext/itext7):  Là một thư viện Java hỗ trợ việc tạo và thao tác với các tài liệu PDF. iTextPDF được phát hành như là phần mềm mã mở sử dụng giấy phép [AGPL](https://raw.githubusercontent.com/itext/itextpdf/develop/gnu-agpl-v3.0.md) phiên bản 3.0.
* [Bouncy Castle Crypto](https://github.com/bcgit/bc-java): Là một thư viện  Java mà thực hiện các thuật toán mã hóa, nó được phát triển bởi Legion of the Bouncy Castle, có thể được tìm thấy tại http://www.bouncycastle.org. Bouncy Castle Crypto được phát hành như là phần mềm mã mở sử dụng giấy phép [MIT](https://www.bouncycastle.org/license.html).

## Client
### Client Signer
Client Signer sẽ thực hiện việc mở rộng đối tượng jQuery để thực hiện việc ký số.

Thuộc tính:
* hash: Là đối tượng hash key dạng json được tính toán từ phía server gồm các thuộc tính thuật toán hashing (type), giá trị hash (value) hoặc giá trị hash dạng hex (hex).
* document: Là đối tượng dạng json chứa thông tin văn bản sẽ được ký.
* signature: Là là chữ ký của tài liệu để trả về phái server, bao gồm: chứng thư (certificate) của token và giá trị (value) chữ ký.
* certificate: Là certificate của người dùng được lưu tại server.
* backend: Xác định loại plugin cho ký số. Mặc định là hwcrypto. Nếu sử dụng plugin của Ban cơ yếu thì đặt backend = 'bcy'

Phương thức:
* sign: là phương thức thực hiện việc ký số. Phương thức này nhận các tham số đầu vào được mô tả ở phần thuộc tính ở trên. Nếu returnUrl được thiết lập, phương thức sẽ gửi một đối tượng dữ liệu dạng json tới  returnUrl. Dữ liệu gồm 2 thành phần document và signature, signature gồm 2 thành phần: certificate và value. Phương thức này sử dụng ajax của jQuery để nhận và truyền dữ liệu. Nếu thuộc tính certificate được thiết lập, phương thức này sẽ tiến hành so sánh  certificate từ usb token với certificate được truyền từ phía server, nếu 2  certificate trùng nhau thì hash value sẽ được ký.
* getCertificate(): phương thức này chỉ trả về certificate của người dùng từ token.

Sự kiện:
* beforeSign: là sự kiện xảy ra trước khi thực hiện việc ký số.
* afterSign: là sự kiện xảy ra sau khi ký số thành công.
* onError: là sự kiện xảy ra khi có lỗi xuất hiện.

Ví dụ truyền xử lý chữ ký sau khi được ký thành công:
```javascript
$.sign({
    hash: {
        type: 'sha512',
        hex: '413140d54372f9baf481d4c54e2d5c7bcf28fd6087000280e07976121dd54af2'
    },
    document: {
        fileName: 'fileName',
        filePath: 'filePath'
    },
    'backend': 'hwcrypto',
    beforeSign: function(signer, hash) {
        // do something
    },
    afterSign: function(signer, signature) {
        $.ajax({
            type: 'POST',
            url : signatureURL,
            data {
                signature: signature.value,
                certificate: signature.certificate,
                documentName: signer.options.document.fileName,
                documentPath: signer.options.document.filePath,
            }
        });
    },
    onError: function(signer, error) {
        // do something
    }
});
```

## Server
Được chia thành 2 thành phần chính:
* Ký số cho tài liệu pdf
* Ký số cho tài liệu XML phục vụ ký số trên  cho web forms.

### Các phương thức:

* parseCertificate(byte[] certificate): phương thức này sẽ thực hiện việc phân tích một  certificate thành các thông tin có có cấu trúc để sử dụng.
* validateCertificate(Certificate certificate): phương thức này sẽ thực hiện việc xác nhận tính hợp lệ của một  certificate bằng cách xác định thời gian hết hạn, kiểm tra certificate được ký bởi một CA tin tưởng và kiểm tra trạng thái bị thu hồi tại revocation list của CA.
* computeHash: Sử dụng các thuật toán digest để hashing ra một hash key từ tài liệu cần được ký số.
* sign: thực hiện việc ký số điện tử vào tài liệu từ hash key đã được ký số

### Ký số tài liệu pdf
Ví dụ sinh hash key cho tài liệu pdf với một tập tin hình ảnh chữ ký và chứng thư số của của người dùng:

```java
  String pdfPath = "./src/test/java/resources/opencps.pdf";
  String signImagePath = "./src/test/java/resources/signature.png";
  CertificateFactory cf = CertificateFactory.getInstance("X.509");
  X509Certificate cert = (X509Certificate) cf.generateCertificate(new FileInputStream(new File(certPath)));
  PdfSigner signer = new PdfSigner(pdfPath, cert);
  signer.setSignatureGraphic(signImagePath);
  byte[] hash = signer.computeHash();
```

Ví dụ hoàn thành ký tài liệu pdf từ chữ ký số trả về từ client:
```java
  String pdfPath = "./src/test/java/resources/opencps.pdf";
  String certPath = "./src/test/java/resources/cert.pem";
  byte[] signature = new byte[0],
  CertificateFactory cf = CertificateFactory.getInstance("X.509");
  X509Certificate cert = (X509Certificate) cf.generateCertificate(new FileInputStream(new File(certPath)));
  PdfSigner signer = new PdfSigner(pdfPath, cert);
  Boolean signed = signer.sign(signature);
```
Ví dụ xác nhận chữ ký hợp lệ và lấy thông tin chứng thư trên tài liệu pdf:
```java
rootCaPath = "./src/test/java/resources/rootca.pem"
String keyStorePath = "./src/test/java/resources/opencsp.jks"
String keyStorePass = "opencps"
String signedFilePath = "./src/test/java/resources/opencsp.signed.pdf"
PdfVerifier verifier = new PdfVerifier();
File file = new File(keyStorePath);
if (!file.exists()) {
    KeyStore ks = KeyStore.getInstance(KeyStore.getDefaultType());
    ks.load(null, null);
    Certificate cert = cf.generateCertificate(new FileInputStream(rootCaPath));
    ks.setCertificateEntry("rootCa", cert);

    OutputStream os = new FileOutputStream(keyStorePath);
    ks.store(os, keyStorePass.toCharArray());
    os.close();
    verifier.setKeyStore(ks);
}
else {
    verifier.loadKeyStore(keyStorePath, keyStorePass);
}

Boolean isValid = verifier.verifySignature(signedFilePath)
List<CertificateInfo> infors = verifier.getSignatureInfo(signedFilePath);
```
### Ký số tài liệu XML