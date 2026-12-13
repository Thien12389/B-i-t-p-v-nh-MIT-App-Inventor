# Bài tập về nhà: MIT App Inventor

**Sinh viên:** Lê Đỗ Hoàng Thiện - **MSSV:** K235480106068 - **Lớp:** K59KMT

## 1. Hiểu biết về MIT App Inventor

MIT App Inventor là công cụ lập trình trực quan chạy trên trình duyệt (https://ai2.appinventor.mit.edu), ban đầu do Google phát triển, hiện do MIT quản lý. Người dùng tạo ứng dụng di động bằng cách kéo thả, không cần viết mã Java/Kotlin.

| Thành phần | Công dụng |
|---|---|
| Designer | Thiết kế giao diện: kéo Button, Label, TextBox... vào màn hình |
| Blocks | Lập trình xử lý bằng cách ghép các khối lệnh |
| AI Companion | Ứng dụng trên điện thoại để chạy thử trực tiếp |
| Build | Đóng gói ứng dụng thành file cài đặt APK |

- **Ưu điểm:** miễn phí, dễ học, không cần cài môi trường lập trình, làm được sản phẩm nhanh.
- **Hạn chế:** khó làm ứng dụng lớn, tuỳ biến giao diện hạn chế, cần mạng khi soạn thảo và build.
- **File:** `.aia` là mã nguồn dự án, `.apk` là file cài đặt trên Android.

## 2. Ứng dụng: Giải phương trình ax + b = 0

| Màn hình | Nội dung |
|---|---|
| Screen1 | Thông báo bài toán, nút "Vào giải toán", nút "Thông tin tác giả" |
| ThongTin | Thông tin tác giả, nút "Quay lại" |
| GiaiToan | Ô nhập a, b; nút "Giải"; phần kết quả; nút "Quay lại" |

Thuật toán:
1. Nếu a hoặc b chưa phải là số: yêu cầu nhập lại.
2. Nếu a = 0 và b = 0: vô số nghiệm.
3. Nếu a = 0 và b khác 0: vô nghiệm.
4. Ngược lại: x = -b / a.

### Thiết kế giao diện

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5a0d4c9e-d159-48b6-ad9e-6dbe79bdffd2" />


*Màn hình GiaiToan trong Designer*

### Khối lệnh (Blocks)
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3402f154-9e37-4ad6-bb5e-e561e0f4a060" />


*Screen1: mở màn hình giải toán và thông tin tác giả*

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e0506872-5a57-44a5-a277-bff3b108ee26" />


*GiaiToan: kiểm tra dữ liệu, giải phương trình, quay lại*

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/757ef4b0-32f8-4390-9639-d18904fd0e3f" />


*ThongTin: nút quay lại*

## 3. Hướng dẫn sử dụng công cụ

1. Mở https://ai2.appinventor.mit.edu và đăng nhập bằng tài khoản Google.
2. Chọn **Projects > Import project (.aia) from my computer**, chọn `GiaiPTBacNhat.aia`.
3. Ở **Designer**, chọn từng màn hình để xem giao diện.
4. Bấm **Blocks** để xem khối lệnh.
5. Chạy thử: **Connect > AI Companion**, dùng app MIT AI2 Companion trên điện thoại quét mã.
6. Xuất file: **Build > Android App (.apk)**.

Muốn tự làm từ đầu: **Start new project**, dùng **Add Screen** để thêm `ThongTin` và `GiaiToan`, kéo thả các thành phần như bảng ở mục 2.

## 4. Làm gì với file APK và mã QR?

- **APK:** file cài đặt. Tải về máy tính rồi cài vào máy ảo hoặc chép sang điện thoại.
- **QR:** đường dẫn tải APK. Dùng điện thoại quét để tải và cài. Mã chỉ có hiệu lực khoảng 2 giờ.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2e173bb5-9864-4c36-83aa-2d6a55c2f6cf" />


*Kết quả Build: nút tải APK và mã QR*

## 5. Cài đặt

**Máy ảo (Android Studio Emulator):** khởi động máy ảo, kéo thả file APK vào cửa sổ máy ảo, hoặc chạy:

    adb install GiaiPTBacNhat.apk

**Điện thoại Android thật:** quét mã QR (hoặc chép APK sang máy), mở file, cho phép "Cài đặt ứng dụng không rõ nguồn gốc", bấm **Cài đặt**.

**Kết quả:** ứng dụng đã cài được lên điện thoại Android thật, có biểu tượng "Giai PT bac nhat" trên màn hình chính.

<img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/f43f7813-1c0b-4bcb-8c40-3e6c3f377b0e" />


*Ứng dụng sau khi cài từ file APK*

## 6. Kiểm thử và đánh giá

### Chạy thử trên điện thoại Android
<img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/333f514e-e95d-4706-bea9-a3a2853dcad9" />


*Giao diện trang chủ*

<img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/bf3d9a68-0f11-424e-a12a-03c643fa5ff3" />


*Nhập a = 2, b = -4, kết quả x = 2*

<img width="576" height="1280" alt="image" src="https://github.com/user-attachments/assets/4175df14-39d2-40d3-ac7a-9a0941f6dbff" />



*Màn hình thông tin tác giả*

### Bảng kiểm thử

| a | b | Kết quả mong đợi | Kết quả thực tế |
|---|---|---|---|
| 2 | -4 | x = 2 | x = 2 (đúng) |
| 4 | 2 | x = -0.5 | |
| 0 | 5 | Vô nghiệm | |
| 0 | 0 | Vô số nghiệm | |
| (trống) | 3 | Yêu cầu nhập số | |

**Nhận xét, đánh giá:** Với a = 2, b = -4, ứng dụng cho kết quả đúng x = 2 trên điện thoại Android. Giao diện đơn giản, dễ dùng, hiển thị đúng tiếng Việt. Có thể cải tiến thêm màu sắc và nút xoá dữ liệu.

## 7. Đưa lên GitHub

Tạo repository trống `app-inventor-giai-pt` trên GitHub, đặt `README.md`, thư mục `images`, `GiaiPTBacNhat.aia`, `GiaiPTBacNhat.apk` vào một thư mục rồi chạy:

    git init
    git add .
    git commit -m "Bai tap MIT App Inventor"
    git branch -M main
    git remote add origin https://github.com/Thien12389/app-inventor-giai-pt.git
    git push -u origin main
