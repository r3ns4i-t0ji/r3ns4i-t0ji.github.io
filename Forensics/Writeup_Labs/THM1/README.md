# Linux Privilege Escalation
## Introduction
`Leo thang đặc quyền` gồm nhiều yếu tố phụ thuộc vào cấu hình cụ thể của hệ thống mục tiêu. Phiên bản kernel, các ứng dụng đã cài đặt, ngôn ngữ lập trình được hỗ trợ, mật khẩu của người dùng khác là một vài yếu tố quan trọng sẽ ảnh hưởng đến con đường dẫn đến quyền truy cập root.
## What's Privillege Escalation?
`Privillege Escalation` thường liên quan đến việc chuyển từ tài khoản có quyền hạn thấp hơn sang tài khoản có quyền hạn cao hơn đó là việc khai thác lỗ hổng, sai sót trong thiết kế hoặc sơ suất cấu hình trong hệ điều hành hoặc ứng dụng để giành quyền truy cập trái phép vào các tài nguyên thường bị hạn chế đối với người dùng.
**Tác dụng**:
- Đặt lại mật khẩu
- Vượt qua các biện pháp kiểm soát truy cập để xâm phạm dữ liệu được bảo vệ
- Chỉnh sửa cấu hình phần mềm
- Kích hoạt persistence
- Thay đổi đặc quyền của người dùng hiện có (hoặc người dùng mới)
- Thực thi bất kỳ lệnh quản trị nào
## Enumeration 
`Enumeration` là bước đầu tiên phải thực hiện sau khi giành được quyền truy cập vào bất kỳ hệ thống nào có thể đã truy cập hệ thống bằng cách khai thác một lỗ hổng nghiêm trọng dẫn đến quyền truy cập cấp root hoặc chỉ đơn giản là tìm ra cách gửi lệnh bằng tài khoản có đặc quyền thấp.

- Lệnh `hostname` sẽ trả về tên máy chủ của máy mục tiêu. Mặc dù giá trị này có thể dễ dàng thay đổi hoặc có một chuỗi tương đối vô nghĩa (ví dụ: Ubuntu-3487340239), nhưng trong một số trường hợp, nó có thể cung cấp thông tin về vai trò của hệ thống mục tiêu trong mạng doanh nghiệp (ví dụ: SQL-PROD-01 cho máy chủ SQL sản xuất).
- Lệnh `uname -a` sẽ in ra thông tin hệ thống, cung cấp thêm chi tiết về nhân hệ điều hành mà hệ thống đang sử dụng. Điều này sẽ hữu ích khi tìm kiếm bất kỳ lỗ hổng bảo mật nào trong kernel có thể dẫn đến leo thang đặc quyền.
  - `/proc/version`: Hệ thống tệp `proc (procfs)` cung cấp thông tin về các tiến trình hệ thống mục tiêu. Việc xem `/proc/version` có thể cung cấp cho thông tin về phiên bản kernel và các dữ liệu bổ sung như liệu trình biên dịch (ví dụ: GCC) có được cài đặt hay không.
  - `/etc/issue`: Tệp này thường chứa một số thông tin về hệ điều hành nhưng có thể dễ dàng được tùy chỉnh hoặc thay đổi và bất kỳ tệp nào chứa thông tin hệ thống đều có thể được tùy chỉnh hoặc thay đổi.
- Lệnh `ps` là một cách hiệu quả để xem các tiến trình đang chạy trên hệ thống Linux.
  - **PID**: Mã định danh của tiến trình (duy nhất cho mỗi tiến trình)
  - **TTY**: Loại thiết bị đầu cuối mà người dùng sử dụng
  - **Time**: Lượng thời gian CPU mà tiến trình đã sử dụng (đây  KHÔNG phải là thời gian tiến trình đã chạy)
  - **CMD**: Lệnh hoặc tệp thực thi đang chạy (sẽ KHÔNG hiển    thị bất kỳ tham số dòng lệnh nào)
  - `ps -A`: Xem tất cả các tiến trình đang chạy
  - `ps axjf`: Xem cây tiến trình 
   ![image](https://hackmd.io/_uploads/HJN1GyZT-x.png)
- Lệnh `ps aux`: Tùy chọn `aux` sẽ hiển thị các tiến trình cho tất cả người dùng (a), hiển thị người dùng đã khởi chạy tiến trình (u) và hiển thị các tiến trình không được gắn với thiết bị đầu cuối (x).
- Lệnh `env` sẽ hiển thị các biến môi trường, Biến `PATH` có thể chứa trình biên dịch hoặc ngôn ngữ lập trình (ví dụ: Python) có thể được sử dụng để chạy mã trên hệ thống mục tiêu hoặc được lợi dụng để leo thang đặc quyền.
 ![image](https://hackmd.io/_uploads/SJj5Mk-6bg.png)
- `sudo -l`:  Hệ thống mục tiêu có thể được cấu hình để cho phép người dùng chạy một số (hoặc tất cả) lệnh với quyền root. Lệnh `sudo -l` có thể được sử dụng để liệt kê tất cả các lệnh mà người dùng có thể chạy bằng sudo.
- Lệnh `id` sẽ cung cấp cái nhìn tổng quan về cấp độ quyền hạn và tư cách thành viên nhóm của người dùng.
 ![image](https://hackmd.io/_uploads/HymdmkWpbe.png)
  - `/etc/passwd`: Việc đọc tệp `/etc/passwd` có thể là một cách dễ dàng để tìm ra người dùng trên hệ thống.
  ![image](https://hackmd.io/_uploads/rJXjQyW6Zg.png)
- `history`: Việc xem lại các lệnh trước đó bằng lệnh history có thể cho chúng ta một số thông tin về hệ thống mục tiêu và, mặc dù hiếm khi, có thể lưu trữ thông tin như mật khẩu hoặc tên người dùng.
- Lệnh `ifconfig` sẽ cung cấp cho chúng ta thông tin về các giao diện mạng của hệ thống.
  ![image](https://hackmd.io/_uploads/SJ3o4J-6Wg.png)
- Lệnh `ip route` để xem các tuyến mạng nào tồn tại.
  ![image](https://hackmd.io/_uploads/rJhpE1-Tbl.png)
- Lệnh `netstat` có thể được sử dụng với một số tùy chọn khác nhau để thu thập thông tin về các kết nối hiện có
  - `netstat -a`: hiển thị tất cả các cổng đang lắng nghe và các kết nối đã thiết lập.
  - `netstat -at` hoặc `netstat -au`: cũng có thể được sử dụng để liệt kê các giao thức TCP hoặc UDP tương ứng.
  - `netstat -l`: Liệt kê các cổng ở chế độ listening, các cổng này đang mở và sẵn sàng nhận kết nối đến.
  - `netstat -s`: liệt kê số liệu thống kê sử dụng mạng theo giao thức
  ![image](https://hackmd.io/_uploads/r1H2SybpZg.png)
  - `netstat -tp`: Liệt kê các kết nối kèm theo tên dịch vụ và thông tin PID
  ![image](https://hackmd.io/_uploads/BJ_1IJ-aZx.png)
  - `netstat -i`: Hiển thị số liệu thống kê của các giao diện
  ![image](https://hackmd.io/_uploads/ryTm8kWaZx.png)
- Lệnh `find`
  - `find . -name flag1.txt`: tìm tệp có tên “flag1.txt” trong thư mục hiện tại
  - `find /home -name flag1.txt`: tìm các tệp có tên “flag1.txt” trong thư mục /home
  - `find / -type d -name config`: tìm thư mục có tên config trong thư mục “/”
  - `find / -type f -perm 0777`: tìm các tệp có quyền 777 (các tệp có thể đọc, ghi và thực thi bởi tất cả người dùng)
  - `find / -perm a=x`: tìm các tệp thực thi
  - `find /home -user frank`: tìm tất cả các tệp của người dùng “frank” trong thư mục “/home”
  - `find / -mtime 10`: tìm các tệp đã được sửa đổi trong 10 ngày qua
  - `find / -atime 10`: tìm các tệp đã được truy cập trong 10 ngày qua
  - `find / -cmin -60`: tìm các tệp đã thay đổi trong vòng một giờ (60 phút) qua
  - `find / -amin -60`: tìm các tệp được truy cập trong vòng một giờ (60 phút) qua
  - `find / -size 50M`: tìm các tệp có kích thước 50 MB
  - `find / -writable -type d 2>/dev/null` : Tìm các thư mục có quyền ghi cho mọi người dùng
  - `find / -perm -222 -type d 2>/dev/null`: Tìm các thư mục có quyền ghi cho mọi người dùng
  - `find / -perm -o w -type d 2>/dev/null`: Tìm các thư mục có quyền ghi cho mọi người dùng
