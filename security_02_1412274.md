# Giải pháp sử dụng chữ ký điện tử

### 1. Khái niệm chữ ký điện tử
- _“Chữ ký điện tử”_ là thông tin đi kèm theo dữ liệu (văn bản, hình ảnh, video...) nhằm mục đích xác định người chủ của dữ liệu đó.
- Chữ ký điện tử được sử dụng trong các giao dịch điện tử. Xuất phát từ thực tế, chữ ký điện tử cũng cần đảm bảo các chức năng: xác định được người chủ của một dữ liệu nào đó: văn bản, ảnh, video, ... dữ liệu đó có bị thay đổi hay không.

### 2. Tạo chữ ký điện tử
- Sử dụng các ứng dụng hỗ trợ tạo chữ ký điện tử từ khóa bí mật, khóa bí mật do nhà cung cấp dịch vụ chứng thức chữ ký số công cộng cấp được lưu giữ dưới dạng tệp tin (có mật khẩu khi sử dụng).
- Để an toàn và chống copy khóa bí mật một số nhà cung cấp dịch vụ lưu trữ khóa bí mật trong một thiết bị phần cứng chuyên dụng là USB Token hoặc SmartCard. Thiết bị này sẽ đảm bảo khóa bí mật được lưu trữ an toàn, không thể sao chép hay nhân bản được và cũng không thể bị virus phá hỏng.

### 3. Áp dụng ký điện tử vào Oracle
- Về mặt cơ bản thì Oracle không tích hợp loại mã hóa bất đối xứng (ví dụ như cơ chế RSA). Muốn sử dụng ta có thể cài đặt thêm package ORA RSA giúp cho Oracle có thể áp dụng mã hóa RSA.
- Ta có thể download bản xài thử tại https://www.didisoft.com/ora-rsa/

 ### 3.1 Bối cảnh
 - Ta cần xác định thông tin lương của nhân viên có phải do trưởng dự án thiết lập hay không. 
 - Ta sẽ áp dụng mã hóa cho trường lương của nhân viên trong bảng Nhan Vien.

 ### 3.2 Tạo chữ ký điện tử 
 - Để tạo chữ ký điện tử cho thông tin lương thì ta càn có một RSA private key và key này sẽ do trưởng dự án giữ.
 - Trưởng dự án sẽ đưa cho các nhân viên thuộc dự án mình quản lý các public key dùng cho việc giải mã. 
 - Trưởng dự án sẽ tiến hành hash thông tin lương và dùng private key để mã hóa:

  `signature := ORA_RSA.SIGN(message => UTL_I18N.STRING_TO_RAW(data, 'AL32UTF8'),`
                              `private_key => UTL_RAW.cast_to_raw(private_key),`
                              `private_key_password => '',`
                              `hash => ORA_RSA.HASH_SHA256);`

 ### 3.3 Xác thực chữ ký điện tử 
 - Để xác thực chữ ký điện tử thì ta cần 3 thứ: dữ liệu lương, chữ ký điện tử và RSA public key tương ứng dùng để giả mã.
 - Khi nhân viên truy cập vào thông tin lương thì họ sẽ dùng thông tin public key do trưởng dự án mà mình tham gia đưa để tiến hành giải mã.
 - Nếu giả mã được ta sẽ đem kết quả đi hash và so với thông tin lương hiện tại, nếu giống nhau thì xác định lương do trưởng dự án thiết lập.

  `signature_check_result := ORA_RSA.VERIFY(message => UTL_I18N.STRING_TO_RAW(data, 'AL32UTF8'),` 
                                             `signature => signature,` 
                                             `public_key => DBMS_LOB.substr(public_key),`
                                             `hash => ORA_RSA.HASH_SHA1);`
   


