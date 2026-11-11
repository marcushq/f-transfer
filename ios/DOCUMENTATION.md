# Fuji Transfer cho iOS: tài liệu chi tiết

Fuji Transfer chuyển ảnh từ máy ảnh Fujifilm X sang iPhone qua Wi-Fi của máy ảnh, thay cho FUJIFILM XApp. Đây là bản Swift/SwiftUI, chuyển từ app Android trong cùng repo và dùng chung giao thức.

Tài liệu này phản ánh mã nguồn ở nhánh `ios`, commit `8a0cfea`. Phiên bản app: `0.1.0`.

## Mục lục

1. [Tình trạng hiện tại](#1-tình-trạng-hiện-tại)
2. [Hướng dẫn sử dụng](#2-hướng-dẫn-sử-dụng)
3. [Build và cài đặt](#3-build-và-cài-đặt)
4. [Kiến trúc](#4-kiến-trúc)
5. [Kết nối](#5-kết-nối)
6. [Giao thức PTP của Fujifilm](#6-giao-thức-ptp-của-fujifilm)
7. [Thư viện ảnh trên máy ảnh](#7-thư-viện-ảnh-trên-máy-ảnh)
8. [Tải ảnh](#8-tải-ảnh)
9. [Chạy nền và hiển thị tiến độ](#9-chạy-nền-và-hiển-thị-tiến-độ)
10. [Tab Đã lưu](#10-tab-đã-lưu)
11. [Dữ liệu lưu trên điện thoại](#11-dữ-liệu-lưu-trên-điện-thoại)
12. [Quyền truy cập](#12-quyền-truy-cập)
13. [Chẩn đoán lỗi](#13-chẩn-đoán-lỗi)
14. [Kiểm thử không cần máy ảnh](#14-kiểm-thử-không-cần-máy-ảnh)
15. [So sánh với bản Android](#15-so-sánh-với-bản-android)
16. [Hạn chế đã biết](#16-hạn-chế-đã-biết)
17. [Nguồn tham khảo](#17-nguồn-tham-khảo)

---

## 1. Tình trạng hiện tại

Máy đã thử là **X-S20**. Các dòng máy khác mới chỉ được hỗ trợ theo giao thức, chưa thử trên bản iOS.

| Tính năng | Tình trạng kiểm thử |
|---|---|
| Kết nối, vào Wi-Fi thủ công, tải ảnh gốc | Đã chạy trên iPhone với X-S20 |
| Tải tiếp khi rời app (iOS 26 trở lên) | Đã chạy trên iPhone với X-S20 |
| Lọc theo ngày, chọn cả ngày, bật/tắt xoay ảnh | Giao diện đã thử trên Simulator bằng dữ liệu giả |
| Hộp thoại tải lại, chọn cỡ ảnh | Giao diện đã thử trên Simulator |
| Lưới Đã lưu, vuốt ảnh, thông số, chia sẻ | Đã thử trên Simulator |
| Đọc hướng ảnh từ EXIF trên máy thật | **Chưa thử với máy ảnh thật** |
| Bộ nhớ đệm giữa các lần kết nối | **Chưa thử với máy ảnh thật** |
| Tải cỡ S/XS | **Chưa thử với máy ảnh thật**, gắn nhãn thử nghiệm |
| Tab Đã lưu trên iPhone | **Chưa thử** |
| Xoá ảnh trong trình xem | **Chưa thử** |

iOS chưa có unit test. Bộ test giao thức với máy ảnh giả chỉ có ở bản Android.

---

## 2. Hướng dẫn sử dụng

### 2.1. Kết nối máy đời mới (X-S20, X-T5, X-H2, X100VI…)

1. Lần đầu, trên máy ảnh vào **MENU › CÀI ĐẶT MẠNG/USB › CÀI ĐẶT Bluetooth/ĐIỆN THOẠI › ĐĂNG KÝ GHÉP ĐÔI**.
2. Trong app, chọn **Máy đời mới** rồi bấm **Kết nối**.
3. Xác nhận ghép đôi trên cả iPhone và máy ảnh.
4. App nhờ máy ảnh bật Wi-Fi rồi xin vào mạng đó.
   - Nếu cài bằng Apple ID miễn phí, app không tự vào được. Mật khẩu được sao chép sẵn và hiện trên màn hình.
   - Khi đó, vào **Cài đặt › Wi-Fi**, chọn mạng `FUJIFILM-…`, dán mật khẩu rồi quay lại app.
   - App tự đi tiếp khi thấy iPhone đã ở trong mạng của máy ảnh. App đợi tối đa 3 phút.

### 2.2. Kết nối máy đời cũ, hoặc khi đã vào Wi-Fi sẵn

1. Trong **Cài đặt › Wi-Fi** của iPhone, chọn mạng `FUJIFILM-…` của máy ảnh.
2. Trong app, chọn **Đã vào Wi-Fi** rồi bấm **Kết nối**.
3. Bấm **OK** trên máy ảnh nếu máy hỏi.

> Với X-S20 đã vào Wi-Fi sẵn, nên giữ chế độ **Máy đời mới**. App sẽ bỏ qua bước Bluetooth nhưng vẫn dùng giao thức XApp mà máy này cần. Chế độ **Đã vào Wi-Fi** không dùng được cỡ S/XS.

### 2.3. Chọn và tải ảnh

Tab **Máy ảnh** hiện ảnh mới nhất trước, nhóm theo ngày chụp, 3 cột.

| Thao tác | Cách làm |
|---|---|
| Chọn một ảnh | Chạm vào ảnh |
| Chọn cả ngày | Bấm **Chọn cả ngày** ở tiêu đề ngày; bấm lại để bỏ chọn |
| Chọn tất cả ảnh đang hiện | Menu **⋯** › **Chọn tất cả ảnh đang hiện** |
| Chọn ảnh chưa tải | Menu **⋯** › **Chọn ảnh mới (chưa tải)** |
| Lọc theo ngày | Chạm chip ngày ở đầu màn hình |
| Ẩn ảnh đã tải | Chạm chip **Chưa tải** (app nhớ lựa chọn này) |
| Tải về | Bấm nút cam **Tải N ảnh về máy** |
| Dừng tải | Bấm **Dừng** ở thanh tiến độ |

Ảnh được lưu vào ứng dụng Ảnh của iPhone. Ảnh đã tải có nhãn **ĐÃ LƯU**. Ảnh không phải JPG có nhãn định dạng, ví dụ `RAF`.

Nếu trong các ảnh đã chọn có ảnh đã tải, app hỏi trước:

- Có cả ảnh mới và ảnh cũ: **Chỉ tải N ảnh mới**, **Tải lại cả M** hoặc **Huỷ**.
- Tất cả đã tải rồi: **Tải lại M ảnh** hoặc **Huỷ**. Tải lại sẽ tạo thêm một bản trong thư viện.

### 2.4. Menu ⋯

| Mục | Tác dụng |
|---|---|
| Kích thước khi tải ảnh JPEG | **Ảnh gốc**, **Nhỏ (S)**, **Rất nhỏ (XS)**. Hai cỡ nhỏ đang thử nghiệm; HEIF và RAF luôn giữ nguyên |
| Xoay ảnh thu nhỏ theo hướng chụp | Bật mặc định. App đọc EXIF của từng file để xoay ảnh dọc |
| Xoá bộ nhớ đệm ảnh | Xoá tên, ngày, hướng và ảnh thu nhỏ đã lưu. Không đụng đến ảnh đã tải |
| Nhật ký kết nối | Xem và chia sẻ nhật ký |
| Ngắt kết nối | Đóng phiên với máy ảnh |

### 2.5. Tab Đã lưu

Tab này hoạt động không cần máy ảnh và cần quyền xem thư viện ảnh.

- Đầu tab hiện tổng số ảnh và dung lượng, rồi tới bộ lọc định dạng nếu có từ hai loại trở lên.
- Thẻ **LẦN NHẬP GẦN NHẤT** hiện mọi ảnh đã nhập trong ngày nhập mới nhất.
- Bên dưới là lưới 4 cột theo tháng chụp. Kéo xuống để làm mới.
- Chạm một ảnh để mở trình xem: vuốt để chuyển ảnh, chụm hoặc chạm hai lần để phóng to.
- Trình xem hiện tiêu cự, khẩu độ, tốc độ, ISO, ống kính, thời gian chụp, dung lượng và kích thước.
- **Chia sẻ** gửi file gốc. **Xoá** xoá ảnh khỏi thư viện, sau khi iOS hỏi xác nhận.

---

## 3. Build và cài đặt

### 3.1. Yêu cầu

- Máy Mac có Xcode. Mã nguồn dùng `BGContinuedProcessingTask`, nên cần **SDK iOS 26 trở lên**. Bản đang dùng để build là Xcode 27.2.
- iPhone chạy **iOS 17 trở lên**. Tải tiếp khi rời app cần **iOS 26 trở lên**.
- Một Apple ID. Apple ID miễn phí vẫn dùng được, xem [mục 3.4](#34-apple-id-miễn-phí-và-tài-khoản-trả-phí).

> `README.md` đang ghi "Xcode 15 or newer". Thông tin đó đã cũ, hãy theo yêu cầu ở trên.

### 3.2. Tạo project

`FujiTransfer.xcodeproj` không nằm trong git, nên sau khi clone phải tạo lại từ `project.yml`:

```bash
brew install xcodegen
```

```bash
cd ios && xcodegen && open FujiTransfer.xcodeproj
```

Trong Xcode, vào target **FujiTransfer › Signing & Capabilities** và chọn **Team**. Làm tương tự với target **FujiTransferActivity**. Đổi bundle id nếu `dev.fujitransfer.ios` đã bị dùng.

Project được viết với chế độ Swift 5 và chỉ hỗ trợ iPhone, màn hình dọc.

### 3.3. Build bằng dòng lệnh

Lấy UDID của thiết bị:

```bash
xcrun devicectl list devices
```

Build cho iPhone, thay `<DEVICE_UDID>` bằng UDID vừa lấy:

```bash
xcodebuild -project FujiTransfer.xcodeproj -scheme FujiTransfer -configuration Debug -destination "id=<DEVICE_UDID>" -derivedDataPath build -allowProvisioningUpdates build
```

Cài lên iPhone:

```bash
xcrun devicectl device install app --device <DEVICE_UDID> build/Build/Products/Debug-iphoneos/FujiTransfer.app
```

Thư mục `ios/build/` đã được đưa vào `.gitignore`.

### 3.4. Apple ID miễn phí và tài khoản trả phí

| | Apple ID miễn phí | Apple Developer trả phí |
|---|---|---|
| Tự vào Wi-Fi máy ảnh | Không, phải chọn trong Cài đặt | Có, sau khi thêm capability **Hotspot Configuration** |
| Thời hạn bản cài | 7 ngày, sau đó phải cài lại | Theo provisioning profile |
| Mọi tính năng khác | Có | Có |

Với Apple ID miễn phí, lần đầu cần tin cậy nhà phát triển trong **Cài đặt › Cài đặt chung › Quản lý VPN & Thiết bị**.

---

## 4. Kiến trúc

### 4.1. Sơ đồ

```mermaid
flowchart TD
    UI["UI: ConnectView, GalleryView, SavedView, PhotoViewer, LogView"]
    S["Session (main actor)"]
    L["SavedLibrary (main actor)"]
    TP["TransferProgress"]
    BLE["FujiBluetooth"]
    WIFI["CameraWifi"]
    CAM["FujiCamera (hàng đợi camera)"]
    LINK["PtpLink (socket TCP)"]
    META["MetadataCache"]
    SAVER["PhotoSaver"]
    PHOTOS[("Thư viện Ảnh iOS")]
    BODY(["Máy ảnh Fujifilm"])

    UI --> S
    UI --> L
    S --> BLE
    S --> WIFI
    S --> CAM
    S --> META
    S --> SAVER
    S --> TP
    CAM --> LINK
    LINK -->|"Wi-Fi, cổng 55740"| BODY
    BLE -->|"Bluetooth LE"| BODY
    SAVER --> PHOTOS
    L --> PHOTOS
```

### 4.2. Tầng và luồng

| Tầng | Chạy ở đâu | Quy tắc |
|---|---|---|
| Giao diện, `Session`, `SavedLibrary`, `MetadataCache`, `TransferProgress` | Main actor | Mọi trạng thái giao diện nằm ở đây |
| `FujiCamera`, `PtpLink` | Hàng đợi tuần tự `camera` | Lệnh chặn luồng, mỗi lúc chỉ chạy một lệnh. `Session.onCamera` đưa lệnh vào hàng đợi rồi `await` |
| `FujiBluetooth` | Hàng đợi `ble` | Mỗi lúc chỉ một yêu cầu Bluetooth, mỗi yêu cầu có timeout |
| Đọc ghi file của cache | Hàng đợi `metadata-cache` | Không chạy trên luồng chính |
| Truy vấn thư viện ảnh | `Task.detached` | Kết quả trả về main actor |

Cờ huỷ tải (`Flag`) dùng `NSLock`, vì giao diện đặt cờ còn luồng camera đọc.

### 4.3. Tệp mã nguồn

| Tệp | Vai trò | Tương ứng trên Android |
|---|---|---|
| `FujiTransfer/App/FujiTransferApp.swift` | Điểm vào, hai tab, đối số demo | `MainActivity.kt`, `ui/App.kt` |
| `FujiTransfer/Protocol/Bytes.swift` | Đọc ghi little-endian, chuỗi PTP | `protocol/Bytes.kt` |
| `FujiTransfer/Protocol/Fuji.swift` | Hằng số giao thức, `PtpError`, `TransferSize` | `protocol/Fuji.kt` |
| `FujiTransfer/Protocol/PtpLink.swift` | Container PTP trên socket BSD | `protocol/PtpLink.kt` |
| `FujiTransfer/Protocol/FujiCamera.swift` | Bắt tay, liệt kê, ảnh thu nhỏ, tải | `protocol/FujiCamera.kt` |
| `FujiTransfer/Protocol/ExifOrientation.swift` | Tìm thẻ Orientation trong EXIF | `protocol/ExifOrientation.kt` |
| `FujiTransfer/Connection/FujiBluetooth.swift` | Ghép đôi, đánh thức Wi-Fi, lấy SSID và mật khẩu | `FujiBluetooth.kt` |
| `FujiTransfer/Connection/CameraWifi.swift` | Vào Wi-Fi, kiểm tra đang ở mạng máy ảnh | `CameraWifi.kt` |
| `FujiTransfer/Session/Session.swift` | Luồng kết nối, nạp ảnh, chọn, lọc, tải | `MainViewModel.kt` |
| `FujiTransfer/Session/MetadataCache.swift` | Bộ nhớ đệm theo từng máy ảnh | `MetadataCache.kt` |
| `FujiTransfer/Session/TransferProgress.swift` | Chạy nền, Live Activity | `TransferService.kt`, `LiveUpdates.kt` |
| `FujiTransfer/Session/PhotoSaver.swift` | Lưu vào Ảnh, cắt viền đen ảnh thu nhỏ | `PhotoStore.kt`, `Thumbs.kt` |
| `FujiTransfer/Session/SavedLibrary.swift` | Dữ liệu của tab Đã lưu | `SavedPhotos.kt`, `SavedViewModel.kt` |
| `FujiTransfer/UI/ConnectView.swift` | Màn hình kết nối | `ui/ConnectScreen.kt` |
| `FujiTransfer/UI/GalleryView.swift` | Lưới ảnh trên máy ảnh | `ui/GalleryScreen.kt` |
| `FujiTransfer/UI/SavedView.swift` | Tab Đã lưu | `ui/SavedScreen.kt` |
| `FujiTransfer/UI/PhotoViewer.swift` | Trình xem toàn màn hình | `ui/PhotoViewer.kt` |
| `FujiTransfer/UI/LogView.swift` | Nhật ký kết nối | |
| `FujiTransfer/UI/Theme.swift` | Màu, font, nút dùng chung | |
| `Shared/TransferActivity.swift` | Dữ liệu Live Activity, nút Dừng; dùng chung cho app và extension | |
| `FujiTransferActivity/TransferLiveActivity.swift` | Giao diện Dynamic Island và màn hình khoá | |

### 4.4. Giao diện

Giao diện theo bản Android: nền màu giấy, chữ ấm, một màu nhấn cam `#FF9D28`. Font **Inter Tight** dùng cho giao diện, **JetBrains Mono** dùng cho dữ liệu máy ảnh. Sáng/tối theo cài đặt của iPhone. Riêng trình xem ảnh luôn tối.

---

## 5. Kết nối

### 5.1. Toàn bộ luồng

```mermaid
sequenceDiagram
    participant U as Người dùng
    participant A as App
    participant B as Máy ảnh (Bluetooth)
    participant W as Máy ảnh (Wi-Fi)

    U->>A: Bấm Kết nối (Máy đời mới)
    alt Chưa ở trong Wi-Fi máy ảnh
        A->>B: Quét, kết nối, ghép đôi
        A->>B: Gửi tên client, đăng ký thông báo
        A->>B: Đọc SSID, ghi 03 00 để bật Wi-Fi
        A->>B: Đọc mật khẩu, chờ AP_STATE = 01
        A->>A: Tự vào Wi-Fi, hoặc chờ vào thủ công (tối đa 3 phút)
    end
    A->>W: TCP 192.168.0.1:55740, Init
    A->>W: OpenSession
    W-->>A: Chờ bấm OK nếu máy yêu cầu (tối đa 120 s)
    A->>W: Đọc phiên bản, cấu hình thư viện
    A->>W: Lấy danh sách handle
    A->>A: Kiểm tra cache, dựng lưới ảnh
    A->>A: Đóng Bluetooth
```

### 5.2. Bluetooth

Ảnh không bao giờ đi qua Bluetooth. Bluetooth chỉ dùng để nhờ máy ảnh bật Wi-Fi và lấy thông tin mạng.

1. **Quét.** App lọc quảng bá theo company id `0x04D8`. Quảng bá loại `0x02` kèm mã ghép đôi 4 byte. App ưu tiên máy đã ghép lần trước; sau 6 giây sẽ nhận bất kỳ máy Fujifilm nào.
2. **Thử lại.** Có tối đa 3 lượt, vì máy ảnh thường ngắt kết nối ngay sau khi ghép đôi xong. Lượt đầu quét 25 giây, hoặc 12 giây nếu app đã biết Wi-Fi của máy. Các lượt sau quét 15 giây.
3. **Xác thực.**
   - Máy có đặc tính secure status: app đọc đặc tính này để iOS hiện hộp thoại ghép đôi, đặt byte thứ tư thành `0x20` rồi ghi lại.
   - Máy khác: app gửi mã ghép đôi lấy từ quảng bá.
4. **Giới thiệu.** App ghi tên `Fuji Transfer` rồi đăng ký 13 đặc tính thông báo như XApp.
5. **Bật Wi-Fi.** App đọc SSID, ghi `03 00` vào đặc tính đánh thức, rồi đọc mật khẩu.
6. **Chờ Wi-Fi.** `01` ở đặc tính `INDICATION1` nghĩa là Wi-Fi đã lên. X-S20 trả `00` gần như ngay lập tức, khoảng 7 giây sau mới trả `01`. App hỏi lại mỗi 5 giây, tối đa 25 giây.

Nếu Bluetooth lỗi nhưng app còn nhớ Wi-Fi lần trước, app thử vào thẳng mạng đó. Máy ảnh đã bật Wi-Fi thường không quảng bá Bluetooth nữa.

### 5.3. Wi-Fi

- `CameraWifi.join` dùng `NEHotspotConfiguration`. Thiếu capability thì lệnh này thất bại và app chuyển sang chờ vào thủ công.
- `CameraWifi.onCameraNetwork` kiểm tra iPhone có địa chỉ `192.168.0.x` khác `.1` trên giao diện `en*` hay không. Cách này không cần quyền đọc SSID. Mạng gia đình cũng dùng dải `192.168.0.x` sẽ bị nhận nhầm là mạng máy ảnh, xem [mục 16](#16-hạn-chế-đã-biết).

### 5.4. Bắt tay Wi-Fi

`FujiCamera.connect` làm lần lượt:

1. Mở TCP tới `192.168.0.1:55740`. Timeout kết nối 8 giây, timeout đọc 15 giây.
2. Gửi gói Init, thử lại tối đa 3 lần nếu máy từ chối. Gói trả lời chứa tên máy ảnh.
3. Đợi 60 ms rồi gửi `OpenSession`, vì lệnh gửi trong khoảng 50 ms sau ack sẽ không được trả lời.
4. Nếu `DF00` là `0` hoặc chưa rõ, chờ người dùng bấm OK, tối đa 120 giây.
5. Đọc `DF22`, `DF25`, `DF21`, `DF24`.
6. Chọn chế độ:
   - **XApp**: kết nối theo chế độ Máy đời mới và `DF24 ≥ 0x20007`.
   - **Camera Remote**: các trường hợp còn lại.

`Session` thử lại toàn bộ bước này tối đa 6 lần khi lỗi mạng hoặc timeout, cách nhau 1,5 giây, vì Wi-Fi máy ảnh có thể cần vài giây mới nhận TCP.

### 5.5. Thẻ nhớ vừa cắm

Sau khi cắm thẻ, máy ảnh cần thời gian lập chỉ mục và trả lời `Device Busy` hoặc `Store Not Available`. App hỏi lại mỗi 2 giây, tối đa 180 giây, và hiện "Máy ảnh đang đọc thẻ nhớ…". Hết thời gian, app đoán handle từ số ảnh ở `D222`.

---

## 6. Giao thức PTP của Fujifilm

Fujifilm dùng bắt tay kiểu PTP/IP, sau đó dùng container PTP kiểu USB trên cùng một socket TCP. Phần đầu container dài 12 byte, little-endian:

| Offset | Kích thước | Nội dung |
|---|---|---|
| 0 | 4 | Tổng độ dài gói |
| 4 | 2 | Loại: 1 lệnh, 2 dữ liệu, 3 phản hồi |
| 6 | 2 | Mã lệnh hoặc mã phản hồi |
| 8 | 4 | Transaction id, `OpenSession` bắt đầu từ 1 |

Cổng: `55740` (lệnh), `55741` (sự kiện), `55742` (live view).

### 6.1. Lệnh

| Mã | Tên | Dùng để |
|---|---|---|
| `0x1002` / `0x1003` | OpenSession / CloseSession | Mở và đóng phiên |
| `0x1008` | GetObjectInfo | Tên, kích thước, ngày chụp |
| `0x100A` | GetThumb | Ảnh thu nhỏ |
| `0x1015` / `0x1016` | GetPropValue / SetPropValue | Đọc và ghi thuộc tính máy |
| `0x101B` | GetPartialObject | Đọc một đoạn file, tối đa 1 MB |
| `0x101C` / `0x1018` | InitiateOpenCapture / TerminateOpenCapture | Vào và ra chế độ remote một lần khi bắt tay |
| `0x9803` | GetObjectPropValue | Đọc thuộc tính của từng ảnh |
| `0x9050`, `0x9053` | Thư mục và ngày nhập ảnh | Cấu hình XApp |
| `0x9054`, `0x9055` | Thông tin và thumbnail mở rộng | Cấu hình XApp |

### 6.2. Thuộc tính thiết bị

| Mã | Ý nghĩa |
|---|---|
| `D212` | Danh sách thay đổi, dùng để đọc sự kiện |
| `D222` | Số ảnh |
| `D226` | `2` gửi ảnh gốc, `1` gửi ảnh thu nhỏ, `0` là giá trị khi cấu hình |
| `D227` | `1` để máy báo đúng kích thước file |
| `D22E` | Cỡ thu nhỏ: `1` là S, `0` là XS |
| `D620`, `D621` | Số ảnh và danh sách handle trong chế độ XApp |
| `DF00` | Trạng thái máy: `0` chờ cho phép, `1` gửi ảnh đã chọn, `3` PC AutoSave, `6` remote |
| `DF01` | Kiểu client: `1`, `2`, `3`, `5`, `11`, `20` (XApp) |
| `DF21`, `DF22`, `DF24`, `DF25` | Các số phiên bản |
| `DF28` | Remote photo view, app đọc rồi ghi lại nguyên giá trị |

### 6.3. Thuộc tính của ảnh

| Mã | Ý nghĩa |
|---|---|
| `DC04` | Kích thước thật |
| `DC07` | Tên file |
| `DC08` | Ngày chụp |
| `D802` | Kích thước của bản thu nhỏ |

### 6.4. Mã phản hồi

| Mã | Ý nghĩa | Xử lý |
|---|---|---|
| `0x2001` | OK | |
| `0x2009` | Handle không hợp lệ | Bỏ qua ảnh đó |
| `0x2013`, `0x2019` | Thẻ chưa sẵn sàng, máy đang bận | Lỗi tạm thời, đợi rồi thử lại |
| `0x201D` | Tham số sai | Có thể là đã đọc quá cuối file, xem [mục 8.3](#83-cách-xác-định-cuối-file) |
| `0x201E` | Phiên đã mở | Chấp nhận, đi tiếp |

### 6.5. Những điều riêng của X-S20

Đây là các quy tắc rút ra từ máy thật. Sửa `FujiCamera.swift` thì cần giữ nguyên:

- `GetThumb` và `GetPartialObject` sẽ không được trả lời nếu `GetObjectInfo` của đúng handle đó không chạy ngay trước.
- `GetPartialObject` cần `D226 ≠ 0`.
- Khi `D227 = 0`, `ObjectInfo` báo khoảng 100 KB cho mọi file.
- Kích thước máy báo có thể bị làm tròn: lên một chút, hoặc thiếu đến hơn 4 MB.
- Đọc từ offset không chia hết cho 512 có thể chậm tới 40 lần.
- `ObjectSize` có thể trả `0x2006`, `DateCreated` có thể không bao giờ trả lời. Khi đó app chuyển sang `GetObjectInfo` cho đến hết phiên.
- Mỗi lần ghi `D226` làm máy đổi chế độ, nên app chỉ ghi khi giá trị thay đổi. Quy tắc này cũng áp dụng cho `D22E`.

---

## 7. Thư viện ảnh trên máy ảnh

### 7.1. Thứ tự nạp

Máy ảnh chỉ làm được một việc mỗi lúc, nên `Session.startThumbnails` chạy một vòng lặp theo độ ưu tiên:

1. Ảnh đang hiện trên màn hình, mới nhất trước. App nhớ tối đa 60 ảnh.
2. Đọc hướng ảnh còn thiếu từ EXIF.
3. Đọc tên và ngày của mọi ảnh, để nhóm ngày và bộ lọc có dữ liệu.
4. Các ảnh thu nhỏ còn lại, theo thứ tự.

Vòng lặp tạm dừng khi đang tải ảnh, vì lúc đó máy ảnh đang bận.

### 7.2. Hướng ảnh

Ảnh thu nhỏ từ máy ảnh không bao giờ được xoay, nên ảnh dọc sẽ nằm ngang nếu app không xử lý.

1. App thử tìm thẻ EXIF `0x0112` ngay trong dữ liệu ảnh thu nhỏ.
2. Nếu không có, app đọc phần đầu của file gốc:
   - JPEG: 4 KB đầu.
   - HEIF: 4 KB đầu, không thấy thì đọc 64 KB.
   - RAF: lấy vị trí JPEG nhúng tại byte 84 (big-endian), căn về bội số 512 rồi đọc.
3. Lần đọc này dùng timeout 8 giây. **Nếu máy ảnh không trả lời**, app tắt "Xoay ảnh thu nhỏ", báo mất kết nối và yêu cầu kết nối lại. Một lệnh bị treo sẽ làm mất cả phiên, nên app không thử lại.

Hướng ảnh được lưu trong cache, nên mỗi ảnh chỉ phải đọc một lần.

### 7.3. Cắt viền đen

Ảnh thu nhỏ của máy luôn là 4:3 (160×120), nên ảnh 3:2 hoặc 16:9 có viền đen. `trimBlackBars` cắt viền nếu hai cạnh đối diện có độ dày gần bằng nhau. Ảnh chụp đêm chỉ tối ở một cạnh vẫn được giữ nguyên.

### 7.4. Chọn cả ngày

Khi bấm **Chọn cả ngày**, có thể còn ảnh của ngày đó chưa đọc được ngày chụp. Ảnh cùng ngày nằm cạnh nhau trên thẻ, nên `toggleDay` đọc dần ra hai phía từ các ảnh đã biết, đến khi gặp ngày khác. Trong lúc đó nút hiện **Đang tìm…**.

Đổi bộ lọc sẽ bỏ chọn các ảnh không còn hiện, nên ảnh đang chọn luôn là ảnh nhìn thấy được.

### 7.5. Bộ nhớ đệm

Trên X-S20, mỗi ảnh tốn một lệnh `GetObjectInfo` chậm và một lệnh `GetThumb`. Cache giúp thẻ đã đọc mở gần như ngay ở lần sau.

```text
Application Support/meta/<tên máy ảnh>/
├── index.json          { "<handle>": { name, date, orientation, hasThumb } }
└── thumbs/<handle>.jpg
```

- **Kiểm tra thẻ.** Khi kết nối, app đọc tên của 3 ảnh đã biết (mới nhất, giữa, cũ nhất). Có ảnh không khớp thì app không dùng cache để dựng lưới.
- **Kiểm tra từng ảnh.** Nếu handle đó nay có tên hoặc ngày khác, hướng ảnh và ảnh thu nhỏ cũ bị bỏ.
- **Khi nào ghi.** Cứ mỗi 100 thay đổi, khi rời app, khi mất kết nối và khi ngắt kết nối. Ảnh thu nhỏ được ghi ngay khi nhận.
- **Khi index hỏng.** App chỉ mất công đọc lại từ máy ảnh.

---

## 8. Tải ảnh

### 8.1. Luồng tải

1. Xin quyền thêm ảnh (`addOnly`).
2. Bắt đầu chạy nền, giữ màn hình sáng để Wi-Fi không tắt.
3. Với từng ảnh:
   1. Ghi vào file tạm `download.part`, mỗi lần tối đa 1 MB.
   2. Đổi tên về tên gốc, vì ứng dụng Ảnh dựa vào phần mở rộng để nhận loại file.
   3. Chuyển file vào thư viện Ảnh và ghi nhớ id của ảnh cho tab Đã lưu.
   4. Đánh dấu đã tải và bỏ chọn ảnh đó.
4. Báo kết quả, ví dụ "Đã lưu 12 ảnh vào ứng dụng Ảnh, 1 ảnh lỗi".

| Sự cố | Xử lý |
|---|---|
| Lỗi ở một ảnh | Ghi nhật ký, tăng số lỗi, tải ảnh tiếp theo |
| Mất kết nối | Dừng, báo số ảnh đã lưu trước đó, về màn hình kết nối |
| Bấm Dừng | Dừng trước khi đọc đoạn tiếp theo, bỏ ảnh đang tải dở |

Khi tải ảnh, timeout đọc là 30 giây.

### 8.2. Ảnh gốc và ảnh thu nhỏ

| Trường hợp | Cách lấy kích thước |
|---|---|
| XApp, ảnh gốc | `D226 = 2`, đọc `DC04`. Máy không hỗ trợ thì đặt `D227 = 1` rồi dùng `GetObjectInfo` |
| XApp, S/XS, file JPEG | `D22E` theo cỡ, `D226 = 1`, `D227 = 1`, đọc `D802`, rồi `GetObjectInfo` ngay trước khi đọc file |
| Camera Remote | `D227 = 1` rồi `GetObjectInfo`. Luôn tải ảnh gốc |
| HEIF, RAF | Luôn tải file gốc, kể cả khi chọn S/XS |

Việc thu nhỏ do máy ảnh làm, giống cài đặt Resize trong XApp, nên iPhone không phải tải ảnh gốc rồi giảm cỡ. Cách làm theo bản Android, chưa thử trên iOS với máy thật.

Cỡ đã chọn được nhớ giữa các lần mở app và không đổi được trong lúc đang tải.

### 8.3. Cách xác định cuối file

Vì kích thước máy báo không đáng tin, app kiểm tra như sau:

- **JPEG chưa tới `FF D9` tại độ dài đã báo:** đọc tiếp, tối đa 64 MB.
- **Máy trả `0x201D` khi đọc gần cuối:** giảm một nửa cửa sổ đọc đến khi được. Nếu 1 byte cũng bị từ chối thì file kết thúc ở đó.
- **Đoạn trả về ngắn hơn yêu cầu:** cắt phần lẻ để offset sau chia hết cho 512. Hai lần liên tiếp ngắn tại cùng một vị trí thì coi là hết file.
- **Bản thu nhỏ:** đoạn ngắn kết thúc bằng `FF D9` thì dừng ngay, vì quá điểm này X100VI có thể gửi lặp các byte cuối.

**JPEG thiếu `FF D9` sẽ bị coi là lỗi**, với điều kiện đó là bản thu nhỏ hoặc độ dài nhận được khác độ dài máy báo. App không giữ nửa tấm ảnh.

---

## 9. Chạy nền và hiển thị tiến độ

| Điều kiện | Cơ chế | Người dùng thấy |
|---|---|---|
| iOS 26 trở lên, hệ thống chấp nhận | `BGContinuedProcessingTask` | Tiến độ do iOS hiển thị, tải tiếp khi rời app |
| iOS 26 trở lên, bị từ chối | Live Activity | Dynamic Island, màn hình khoá, nút Dừng |
| Dưới iOS 26 | Live Activity, `beginBackgroundTask` | Như trên, nhưng iOS treo app khoảng 30 giây sau khi rời màn hình |

Hai cơ chế không chạy cùng lúc, để tránh hiện hai thanh tiến độ cho cùng một lần tải.

- Yêu cầu chạy nền dùng `strategy = .fail`: chạy ngay hoặc không chạy, vì người dùng đang đợi.
- Khi iOS hết thời gian cho phép hoặc người dùng dừng từ giao diện hệ thống, `onExpire` gọi `stopTransfer`.
- Tiêu đề và phụ đề tiến độ được cập nhật mỗi giây và khi sang file mới.
- Nút Dừng trên Live Activity là `StopTransferIntent`, gửi notification `.stopTransfer` trong tiến trình của app.
- Live Activity còn hiện 5 phút sau khi tải xong.

iOS vẫn có thể dừng tác vụ nền khi hệ thống thiếu tài nguyên.

---

## 10. Tab Đã lưu

iOS không cho app có thư mục riêng trong thư viện Ảnh, nên app ghi nhớ id của từng ảnh đã lưu.

### 10.1. Nguồn dữ liệu

1. `PhotoSaver.save` lấy `localIdentifier` của ảnh vừa tạo.
2. `SavedLibrary.record` lưu vào UserDefaults `savedAssets` dạng `[id: thời điểm lưu]`.
3. `reload` lấy lại ảnh bằng `PHAsset.fetchAssets(withLocalIdentifiers:)`, sắp xếp theo ngày chụp mới nhất trước.
4. Ảnh đã bị xoá ở nơi khác sẽ bị bỏ khỏi danh sách.
5. `photoLibraryDidChange` tải lại danh sách sau 600 ms, vì lúc đang tải ảnh sự kiện đến dồn dập.

### 10.2. Ảnh tải trước khi có tab này

Khi mở tab lần đầu với **toàn quyền**, app quét một lần: so tên file và ngày chụp với danh sách `Downloaded`, chấp nhận lệch dưới 2 ngày. Quét xong đặt `savedScanDone`. Nếu lúc đó chỉ có quyền giới hạn, app chưa quét và hiện thông báo gợi ý mở toàn quyền.

### 10.3. Hiển thị

| Việc | Cách làm |
|---|---|
| Ảnh trong lưới | `PHCachingImageManager`, cạnh 300 px |
| Ảnh toàn màn hình | Hiện ảnh 300 px trước, rồi thay bằng ảnh khoảng 2400 px |
| Thông số chụp | Đọc EXIF và TIFF bằng `CGImageSource` |
| RAF | Hiện theo cách iOS tự giải mã |
| Phóng to | `UIScrollView`, tối đa 5 lần, nên vuốt ở mép ảnh vẫn chuyển được trang |
| Chia sẻ | Xuất file gốc ra thư mục tạm bằng `PHAssetResourceManager` |
| Xoá | `PHAssetChangeRequest.deleteAssets`; đồng thời xoá khỏi `savedAssets` và `Downloaded`, nên **Chọn ảnh mới** sẽ đề xuất lại ảnh đó |

Giả lập phim (film simulation) không được hiển thị, vì app không đọc được từ file.

---

## 11. Dữ liệu lưu trên điện thoại

### 11.1. UserDefaults

| Khoá | Nội dung |
|---|---|
| `connectMode` | Chế độ kết nối gần nhất |
| `hideDownloaded` | Trạng thái chip Chưa tải |
| `rotateThumbs` | Xoay ảnh thu nhỏ |
| `transferSize` | Cỡ khi tải JPEG |
| `downloaded` | Danh sách ảnh đã tải, dạng `tên file|ngày chụp` |
| `savedAssets` | Id ảnh trong thư viện và thời điểm lưu |
| `savedScanDone` | Đã quét ảnh tải trước đây |
| `ble.peripheral` | Id Bluetooth của máy ảnh gần nhất |
| `wifi.lastAp` | SSID và **mật khẩu** Wi-Fi của máy ảnh gần nhất, dạng JSON không mã hoá |

### 11.2. File

| Vị trí | Nội dung | Thời gian tồn tại |
|---|---|---|
| `Application Support/meta/` | Bộ nhớ đệm ảnh | Đến khi xoá trong menu hoặc gỡ app |
| Thư mục tạm, thư mục UUID | File đang tải | Xoá sau khi lưu xong |
| Thư mục tạm, `share/` | File xuất để chia sẻ | Do iOS dọn dẹp |

Nhật ký chỉ nằm trong bộ nhớ, tối đa 3000 dòng, và mất khi tắt app. Nhật ký ghi độ dài mật khẩu Wi-Fi, không ghi mật khẩu.

---

## 12. Quyền truy cập

| Quyền | Dùng để | Khi nào được hỏi |
|---|---|---|
| Bluetooth | Tìm máy ảnh, nhờ bật Wi-Fi | Lúc dùng Bluetooth lần đầu |
| Mạng cục bộ | Kết nối tới máy ảnh | Lần kết nối đầu tiên |
| Thêm ảnh (`addOnly`) | Lưu ảnh tải về | Lần tải đầu tiên |
| Xem thư viện (`readWrite`) | Tab Đã lưu | Lần mở tab đầu tiên |

| Cấp quyền xem thư viện | Tab Đã lưu hoạt động thế nào |
|---|---|
| Toàn quyền | Đầy đủ, kể cả ảnh tải trước khi có tab |
| Giới hạn | Chỉ ảnh app truy cập được, có thông báo kèm nút mở Cài đặt |
| Từ chối | Hiện hướng dẫn và nút **Mở Cài đặt**. Tải ảnh vẫn hoạt động |

---

## 13. Chẩn đoán lỗi

### 13.1. Lấy nhật ký

- **Trong app:** **Xem nhật ký kết nối** ở màn hình kết nối, hoặc menu **⋯ › Nhật ký kết nối**, rồi bấm **Chia sẻ**.
- **Trên Mac:** cùng các dòng đó được ghi vào log hệ thống, xem bằng Console.app với subsystem `dev.fujitransfer`, category `session`.

Nhật ký ghi rõ lệnh đang bị treo, ví dụ `máy ảnh không trả lời lệnh 0x100A(#6044)`. Mã lỗi từ máy ảnh cũng được ghi lại, ví dụ `0x1008 → 0x2019`.

### 13.2. Lỗi thường gặp

| Thông báo | Nguyên nhân có thể | Cách xử lý |
|---|---|---|
| Không tìm thấy máy ảnh qua Bluetooth | Máy ảnh tắt, chưa bật Bluetooth, hoặc Wi-Fi đã bật nên không quảng bá nữa | Bật lại máy ảnh; hoặc vào Wi-Fi rồi bấm Kết nối |
| Không kết nối được qua Bluetooth | Máy đang ghép với điện thoại khác | Chạy lại **ĐĂNG KÝ GHÉP ĐÔI** trên máy ảnh |
| Máy ảnh báo đang bận và không bật Wi-Fi | Máy đang mở menu hoặc xem ảnh | Thoát menu rồi thử lại |
| Chưa thấy iPhone vào Wi-Fi sau 3 phút | Chưa chọn mạng trong Cài đặt | Chọn mạng `FUJIFILM-…` rồi bấm Kết nối lại |
| Hết thời gian chờ xác nhận trên máy ảnh | Không bấm OK trong 120 giây | Bấm Kết nối lại và bấm OK |
| Máy ảnh không phản hồi | Máy đã rời màn hình kết nối không dây | Mở lại màn hình đó rồi kết nối |
| Mất kết nối với máy ảnh | Wi-Fi rớt, máy ảnh tự tắt, iPhone đổi mạng | Kết nối lại; tắt tự động ngủ trên máy ảnh nếu tải nhiều |
| Đã tắt "Xoay ảnh thu nhỏ" | Máy ảnh không trả lời khi đọc EXIF | Kết nối lại; xoay ảnh vẫn tắt để tránh lỗi lặp lại |
| Ảnh thu nhỏ từ máy ảnh không hoàn chỉnh | Máy ảnh không gửi đúng bản S/XS | Chuyển về **Ảnh gốc** và gửi nhật ký |
| Thẻ nhớ trống (nhưng thẻ có ảnh) | Máy ảnh không trả về handle | Gửi nhật ký |

### 13.3. Khi sửa giao thức

- Giữ quy tắc một lệnh một lúc. Không gọi `FujiCamera` ngoài hàng đợi `camera`.
- Không chèn lệnh khác giữa `GetObjectInfo` và lần đọc đầu tiên. `PtpLink.lastWas` dùng để kiểm tra điều này.
- Đối chiếu với `app/src/main/java/dev/fujitransfer/protocol/FujiCamera.kt` khi thay đổi, để hai bản không lệch nhau.

---

## 14. Kiểm thử không cần máy ảnh

Các đối số khởi chạy chỉ có tác dụng ở bản Debug, trừ `-openSaved`:

| Đối số | Tác dụng |
|---|---|
| `-demoGallery` | Thẻ giả 40 ảnh trong 4 ngày, 10 ảnh cuối chưa có ngày, một phần là ảnh dọc |
| `-demoTransfer` | Tải giả 12 ảnh, dùng để xem tiến độ |
| `-demoSaved` | Coi mọi ảnh trong thư viện là ảnh do app lưu |
| `-openSaved` | Mở thẳng tab Đã lưu |

Build cho Simulator, thay `<SIMULATOR_ID>` bằng id của Simulator:

```bash
xcodebuild -project FujiTransfer.xcodeproj -scheme FujiTransfer -configuration Debug -destination "id=<SIMULATOR_ID>" -derivedDataPath build-sim build
```

Mở app với dữ liệu giả, thay `<BUNDLE_ID>` bằng bundle id của app:

```bash
xcrun simctl launch booted <BUNDLE_ID> -demoGallery
```

Khi thử với máy ảnh thật lần tới, nên kiểm tra theo thứ tự:

1. Kết nối, mở lưới, xem ảnh dọc có được xoay đúng không.
2. Ngắt rồi kết nối lại, xem ảnh có hiện ngay không. Nhật ký cần có dòng `Bộ nhớ đệm: đã có n/m ảnh`.
3. Tải vài ảnh JPEG ở cỡ S và XS, mở trong tab Đã lưu để xem dung lượng và kích thước.
4. Tải RAF hoặc HEIF khi đang chọn cỡ S, file phải giữ nguyên.
5. Xoá một ảnh trong trình xem, rồi xem **Chọn ảnh mới** có đề xuất lại ảnh đó không.

---

## 15. So sánh với bản Android

| Tính năng | Android | iOS |
|---|---|---|
| Kết nối Bluetooth, máy đời cũ | Có | Có |
| Tự vào Wi-Fi máy ảnh | Có | Chỉ với tài khoản trả phí |
| Lọc ngày, chọn cả ngày, ẩn ảnh đã tải | Có | Có |
| Xoay ảnh, bỏ viền đen, bộ nhớ đệm | Có | Có |
| Ảnh gốc, S, XS | Có | Có |
| Hỏi trước khi tải lại | Có | Có |
| Tab Đã lưu, trình xem | Có | Có |
| Chạy nền | Foreground service, Live Update | `BGContinuedProcessingTask` từ iOS 26 |
| Chuyển HEIF sang JPEG | Có | Không cần: iOS mở được HEIF |
| Cửa sổ nổi, bong bóng | Có | Không có trên iOS |
| Nút đổi sáng/tối | Có | Theo cài đặt của iPhone |
| Nền hạt film | Có | Không |
| Vị trí lưu ảnh | `Pictures/Fuji Transfer` | Thư viện Ảnh, không có thư mục riêng |
| Unit test giao thức | Có | Chưa có |

---

## 16. Hạn chế đã biết

**Do nền tảng:**

- Apple ID miễn phí không tự vào được Wi-Fi và bản cài chỉ có hiệu lực 7 ngày.
- Trước iOS 26, việc tải ngừng khoảng 30 giây sau khi rời app.
- iOS có thể dừng tác vụ nền bất cứ lúc nào khi thiếu tài nguyên.

**Trong mã hiện tại:**

| Hạn chế | Hệ quả |
|---|---|
| Cỡ S/XS chỉ có tác dụng trong chế độ XApp | Ở chế độ **Đã vào Wi-Fi**, nút tải vẫn hiện "CỠ S" nhưng app tải ảnh gốc |
| Danh sách đã tải không phân biệt cỡ ảnh | Ảnh đã tải ở cỡ S vẫn hiện **ĐÃ LƯU**, nên **Chọn ảnh mới** không đề xuất tải bản gốc |
| Xoá ảnh trong ứng dụng Ảnh không cập nhật `Downloaded` | Ảnh đó vẫn hiện **ĐÃ LƯU** trên máy ảnh. Chỉ xoá trong tab Đã lưu mới cập nhật |
| `Downloaded.forget` xoá theo tên file | Nếu hai ảnh khác ngày trùng tên, cả hai đều mất trạng thái đã tải |
| `reload` bỏ các id không còn truy cập được | Hạ từ toàn quyền xuống quyền giới hạn có thể làm mất id của ảnh không được chọn, và app không tự tìm lại |
| `reload` có thể ghi đè id mới | Nếu ảnh vừa lưu đúng lúc danh sách đang được dọn id cũ, ảnh đó có thể không hiện trong tab Đã lưu |
| `onCameraNetwork` chỉ kiểm tra dải `192.168.0.x` | Mạng gia đình dùng cùng dải bị nhận nhầm là mạng máy ảnh, app sẽ bỏ qua bước vào Wi-Fi và báo lỗi kết nối |
| Cache đặt theo tên máy ảnh | Hai máy cùng tên dùng chung một thư mục; bước kiểm tra tên ảnh sẽ phát hiện khác thẻ, nhưng cache bị ghi đè qua lại |
| Mật khẩu Wi-Fi máy ảnh không mã hoá | Lưu trong UserDefaults, nằm trong bộ nhớ tạm khi vào thủ công, và hiện trên màn hình |

**Chú thích cũ trong mã:** chú thích đầu `PhotoSaver.swift` còn ghi app không đọc thư viện. `TransferProgress.swift` và `runDownload` còn nhắc Dynamic Island như đường chính, trong khi từ iOS 26 Live Activity chỉ là phương án dự phòng.

---

## 17. Nguồn tham khảo

- Giao thức theo [petabyt/libfuji](https://github.com/petabyt/libfuji) (MIT), kèm chi tiết từ [gkoh/furble](https://github.com/gkoh/furble) và [Th0rgal/fuji-bridge](https://github.com/Th0rgal/fuji-bridge).
- Font Inter Tight và JetBrains Mono theo giấy phép SIL OFL, xem `../licenses/`.
- Ảnh sản phẩm X-S20 lấy từ fujifilm-x.com, © FUJIFILM.

Dự án không liên kết với FUJIFILM.
