# Trò Chơi Tìm Số (Game Tìm Số)

Ứng dụng game tìm số đối kháng 1v1 thời gian thực xây dựng bằng **Java 17**, **JavaFX 21**, **TCP Socket** và **MySQL/MariaDB**, tổ chức theo kiến trúc **Client–Server** đa module với **Apache Maven**.

---

## Mục lục

- [Công nghệ sử dụng](#công-nghệ-sử-dụng)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Chức năng chính](#chức-năng-chính)
- [Cơ sở dữ liệu](#cơ-sở-dữ-liệu)
- [Cấu hình hệ thống](#cấu-hình-hệ-thống)
- [Hướng dẫn cài đặt và chạy dự án](#hướng-dẫn-cài-đặt-và-chạy-dự-án)

---

## Công nghệ sử dụng

- **Ngôn ngữ:** Java 17
- **Quản lý dự án & Build:** Apache Maven (Multi-module)
- **Giao diện (Client):** JavaFX 21 (`javafx-controls`, `javafx-fxml`, `javafx-media`), Ikonli FontAwesome 5, CSS
- **Giao tiếp mạng:** Java TCP Socket (giao thức văn bản phân tách bằng `|`, mã hóa tham số Base64 UTF-8, theo dõi heartbeat)
- **Cơ sở dữ liệu:** MySQL / MariaDB (`mysql-connector-j 8.3.0`)
- **Bảo mật:** Mã hóa mật khẩu với `jBCrypt`
- **Thư viện hỗ trợ:** Lombok, `org.json`, Jsoup

---

## Cấu trúc thư mục

```text
troChoiTimSo/
├── pom.xml                                 # Maven Parent POM (quản lý 3 module con)
├── config.properties                       # Cấu hình tham số game (bảng số, thời gian, thưởng, kỹ năng...)
├── game_tim_so.sql                         # Script khởi tạo & dữ liệu mẫu CSDL MySQL/MariaDB
│
├── troChoiTImSo-common/                    # Module dùng chung giữa Client và Server
│   ├── pom.xml
│   └── src/main/java/com/timso/common/
│       └── model/
│           └── User.java                   # Model thông tin người chơi
│
├── troChoiTImSo-server/                    # Module Server (TCP Socket & xử lý logic game)
│   ├── pom.xml
│   └── src/main/java/com/timso/server/
│       ├── ServerApp.java                  # Điểm khởi chạy Server (mặc định cổng 12345)
│       ├── config/
│       │   └── ServerConfig.java           # Đọc và quản lý cấu hình từ config.properties
│       ├── core/
│       │   ├── ClientHandler.java          # Xử lý kết nối, lệnh giao thức, phiên & heartbeat cho từng client
│       │   ├── MatchMaker.java             # Hàng đợi ghép trận 1v1 tự động
│       │   └── Room.java                   # Quản lý phòng đấu, bảng số, điểm, sự kiện may mắn, kỹ năng & tái đấu
│       └── dao/
│           ├── DBConnection.java           # Kết nối JDBC tới MySQL/MariaDB
│           ├── UserDAO.java                # Thao tác CSDL tài khoản, vàng, kho kỹ năng
│           ├── StatsDAO.java               # Thao tác thống kê trận đấu & bảng xếp hạng
│           └── test/
│               └── TestConnection.java     # Kiểm tra kết nối CSDL
│
└── troChoiTImSo-client/                    # Module Client (JavaFX Desktop App)
    ├── pom.xml
    ├── readme.md                           # Ghi chú lệnh chạy nhanh & MySQL
    └── src/main/
        ├── java/com/timso/client/
        │   ├── MainApp.java                # Điểm khởi chạy ứng dụng JavaFX
        │   ├── controller/
        │   │   └── GameController.java     # Controller mở rộng cho game
        │   ├── network/
        │   │   ├── AuthClient.java         # Gửi yêu cầu đăng nhập, đăng ký, đổi mật khẩu, cập nhật hồ sơ
        │   │   ├── GameClient.java         # Kết nối Socket duy trì cho trận đấu, kỹ năng, bảng xếp hạng
        │   │   └── ClientSocket.java       # Tiện ích kết nối Socket cơ bản
        │   └── view/
        │       ├── LoginView.java          # Màn hình đăng nhập / đăng ký / quên mật khẩu
        │       ├── HomeView.java           # Màn hình chính, tìm trận, thống kê người chơi online
        │       ├── GameView.java           # Màn hình thi đấu tìm số 1v1 thời gian thực
        │       ├── Skill.java              # Cửa hàng mua kỹ năng & xem video nhận thưởng vàng
        │       ├── LeaderboardView.java    # Bảng xếp hạng Top 10 & tìm kiếm người chơi
        │       ├── InstructionView.java    # Màn hình hướng dẫn luật chơi
        │       ├── Setting.java            # Cài đặt âm thanh, ngôn ngữ, đổi tên/avatar, góp ý
        │       ├── ProfileDialog.java      # Hộp thoại xem hồ sơ cá nhân
        │       ├── EditProfileDialog.java  # Hộp thoại chỉnh sửa thông tin tài khoản
        │       ├── PlayerSession.java      # Quản lý trạng thái phiên, vàng và số lượng kỹ năng
        │       ├── LanguageManager.java    # Quản lý đa ngôn ngữ (Tiếng Việt / Tiếng Anh)
        │       ├── SoundManager.java       # Quản lý nhạc nền và hiệu ứng âm thanh
        │       ├── Toast.java              # Thông báo nổi (toast) trên giao diện
        │       └── test/                   # Các lớp chạy thử giao diện độc lập
        └── resources/
            ├── css/                        # Style CSS (style.css, reset-dialog.css)
            ├── i18n/                       # Tập tin ngôn ngữ (messages_vi.properties, messages_en.properties)
            ├── icon/                       # Bộ ảnh đại diện (avatar) và biểu tượng giao diện
            ├── images/                     # Hình ảnh và video nhận thưởng (302281_tiny.mp4)
            └── sounds/                     # Nhạc nền & hiệu ứng âm thanh (đúng/sai, thắng/thua/hòa, kỹ năng...)
```

---

## Chức năng chính

### 1. Tài khoản & Hồ sơ người chơi
- **Đăng ký & Đăng nhập:** Tạo tài khoản mới với thông tin cá nhân (email/username, mật khẩu, họ tên, giới tính, ngày sinh). Mật khẩu được băm an toàn bằng `BCrypt`.
- **Quên mật khẩu:** Hỗ trợ đặt lại mật khẩu theo email đã đăng ký.
- **Quản lý hồ sơ:** Xem và chỉnh sửa thông tin cá nhân, đổi tên hiển thị (`player_name`) và tùy chọn ảnh đại diện từ bộ avatar tích hợp sẵn.

### 2. Ghép trận & Thi đấu đối kháng 1v1
- **Ghép trận tự động:** Người chơi tham gia hàng đợi (`MatchMaker`) để ghép cặp 1v1 và có thể hủy tìm trận bất cứ lúc nào.
- **Lối chơi tìm số thời gian thực:**
  - Server sinh bảng số ngẫu nhiên (mặc định 100 số từ `1` đến `100`) và đồng bộ cho cả 2 người chơi.
  - Cả hai cùng tìm số mục tiêu trong thời gian quy định (mặc định `120` giây). Ai chọn đúng trước được cộng điểm và chuyển sang số tiếp theo.
- **Sự kiện Số May Mắn (Lucky Event):** Xuất hiện ngẫu nhiên trong trận đấu (kéo dài `3` giây); người chơi tìm đúng số may mắn sẽ nhận điểm thưởng nhân hệ số (mặc định `x3` điểm).
- **Tái đấu (Rematch):** Cho phép gửi lời mời tái đấu sau trận (chấp nhận, từ chối hoặc tự động hủy sau `30` giây).
- **Xử lý rời trận / mất kết nối:** Tự động xử thắng và cộng thưởng vàng cho người chơi còn lại nếu đối thủ rời phòng hoặc mất kết nối.

### 3. Hệ thống Kỹ năng & Phần thưởng vàng
Người chơi tích lũy vàng khi thắng trận (mặc định `+100` vàng) hoặc xem video nhận thưởng (`+1000` vàng) để mua và sử dụng 3 kỹ năng trong trận:
- **Kỹ năng Ánh Sáng (`Light Skill`):** Làm nổi bật/sáng vị trí số mục tiêu cần tìm trên bảng.
- **Kỹ năng Bóng Tối (`Dark Skill`):** Che khuất các con số trên màn hình của đối thủ trong `3` giây.
- **Kỹ năng Đóng Băng (`Freeze Skill`):** Đóng băng thao tác của đối thủ trong `3` giây.

### 4. Bảng xếp hạng & Thống kê
- Hiển thị **Top 10 người chơi** có tổng điểm và tỷ lệ thắng cao nhất kèm các chỉ số: số trận, thắng, thua, hòa, tổng điểm và tỷ lệ thắng (%).
- Xem thứ hạng cá nhân hiện tại và tìm kiếm người chơi trực tiếp trên bảng xếp hạng.
- Theo dõi số lượng người dùng đang trực tuyến và tổng số tài khoản đã đăng ký trên server.

### 5. Trải nghiệm người dùng
- **Đa ngôn ngữ (i18n):** Hỗ trợ chuyển đổi linh hoạt giữa **Tiếng Việt (`vi`)** và **Tiếng Anh (`en`)**, tự động lưu lựa chọn người dùng.
- **Âm thanh:** Bật/tắt nhạc nền và hiệu ứng âm thanh riêng biệt (chọn đúng, chọn sai, số may mắn, kỹ năng, thắng/thua/hòa).
- **Hướng dẫn & Góp ý:** Tích hợp bảng luật chơi ngay tại màn hình chính và nút gửi email góp ý/báo lỗi trong phần Cài đặt.

---

## Cơ sở dữ liệu

CSDL tên `game_tim_so` (file [`game_tim_so.sql`](game_tim_so.sql)) gồm 2 bảng chính:

- **`users`:** Lưu thông tin tài khoản (`id`, `username`, `password`, `full_name`, `gender`, `dob`), hồ sơ hiển thị (`player_name`, `avatar`), số dư `gold` và số lượng kỹ năng (`light_skill`, `dark_skill`, `freeze_skill`).
- **`game_stats`:** Lưu lịch sử thành tích của từng người chơi (`user_id`, `total_games`, `wins`, `losses`, `draws`, `total_points`) để tính bảng xếp hạng.

Thông số kết nối mặc định trong [`DBConnection.java`](troChoiTImSo-server/src/main/java/com/timso/server/dao/DBConnection.java):
- **URL:** `jdbc:mysql://localhost:3306/game_tim_so`
- **User:** `root`
- **Password:** *(trống)*

---

## Cấu hình hệ thống

File [`config.properties`](config.properties) ở thư mục gốc cho phép tùy chỉnh các thông số của Server:

| Tham số | Giá trị mặc định | Mô tả |
| :--- | :---: | :--- |
| `board.size` | `100` | Số lượng ô số trên bảng |
| `game.time` | `120` | Thời gian mỗi trận đấu (giây) |
| `max.players` | `2` | Số người chơi mỗi phòng |
| `win.gold.reward` | `100` | Số vàng thưởng khi thắng trận |
| `lucky.numbers.enable` | `true` | Bật/tắt sự kiện số may mắn |
| `lucky.number.multiplier` | `3` | Hệ số nhân điểm khi tìm đúng số may mắn |
| `lucky.event.time` | `60000` | Khoảng thời gian giữa các lần kích hoạt sự kiện (ms) |
| `lucky.event.duration.time` | `3000` | Thời gian tồn tại của sự kiện may mắn (ms) |
| `skill.light.price` / `dark` / `freeze` | `100` / `150` / `200` | Cấu hình giá kỹ năng phía server |
| `video.reward.enabled` | `true` | Bật/tắt tính năng xem video nhận vàng |
| `video.reward.amount` | `1000` | Số vàng thưởng sau khi xem xong video |
| `video.reward.daily.limit` | `5` | Giới hạn lượt xem video mỗi ngày |

---

## Hướng dẫn cài đặt và chạy dự án

### Yêu cầu môi trường
- **JDK 17** trở lên
- **Apache Maven 3.6+**
- **MySQL** hoặc **MariaDB** (có thể dùng XAMPP)

### Bước 1: Khởi tạo cơ sở dữ liệu
1. Khởi động MySQL/MariaDB.
2. Tạo database `game_tim_so` và import file `game_tim_so.sql`:
   ```sql
   CREATE DATABASE game_tim_so CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
   ```
   ```bash
   mysql -u root -p game_tim_so < game_tim_so.sql
   ```
3. *(Tùy chọn)* Nếu tài khoản MySQL của bạn có mật khẩu hoặc cổng khác, cập nhật lại trong [`DBConnection.java`](troChoiTImSo-server/src/main/java/com/timso/server/dao/DBConnection.java).

### Bước 2: Build toàn bộ dự án
Chạy tại thư mục gốc `troChoiTimSo`:
```bash
mvn clean install
```

### Bước 3: Khởi chạy Server
```bash
mvn -pl troChoiTImSo-server exec:java
```
Server sẽ lắng nghe mặc định tại `localhost:12345`.

### Bước 4: Khởi chạy Client
Mở terminal mới tại thư mục gốc và chạy:
```bash
mvn -pl troChoiTImSo-client javafx:run
```
> **Mẹo:** Mở **2 cửa sổ Client** (chạy lệnh trên ở 2 terminal khác nhau) và đăng nhập bằng 2 tài khoản khác nhau để trải nghiệm chế độ ghép trận đối kháng 1v1.
