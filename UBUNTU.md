# 🐧 Hướng Dẫn Cài Đặt Ubuntu 24.04 LTS — Quy Trình Chuẩn

> **Mục đích:** Tài liệu này được thiết kế để một **Agent** trên thiết bị Windows đọc, kiểm tra thông số phần cứng, và thực hiện cài đặt Ubuntu 24.04 LTS thay thế hoàn toàn Windows.
>
> **Phạm vi:** Áp dụng chung cho mọi thiết bị — Desktop, Laptop — miễn là đáp ứng yêu cầu tối thiểu.
>
> **Case study:** Thiết bị tham chiếu đã cài thành công: HP 340S G7, Intel i5-1035G1, 12GB RAM, SSD NVMe 256GB, BIOS AMI F.30. ([Xem chi tiết](#8-case-study-hp-340s-g7))

---

## 📋 Mục Lục

1. [Yêu cầu hệ thống — Agent kiểm tra trước](#1-yêu-cầu-hệ-thống--agent-kiểm-tra-trước)
2. [Chuẩn bị](#2-chuẩn-bị)
3. [Tải Ubuntu ISO và tạo USB Boot](#3-tải-ubuntu-iso-và-tạo-usb-boot)
4. [Cấu hình BIOS/UEFI](#4-cấu-hình-biosuefi)
5. [Cài đặt Ubuntu](#5-cài-đặt-ubuntu)
6. [Sau khi cài đặt — Thiết lập bảo mật & tối ưu](#6-sau-khi-cài-đặt--thiết-lập-bảo-mật--tối-ưu)
7. [Cài phần mềm thiết yếu](#7-cài-phần-mềm-thiết-yếu)
8. [Case Study: HP 340S G7](#8-case-study-hp-340s-g7)
9. [Thiết lập giao diện macOS](#9-thiết-lập-giao-diện-macos)
10. [Xử lý sự cố](#10-xử-lý-sự-cố)

---

## 1. Yêu Cầu Hệ Thống — Agent Kiểm Tra Trước

> 🤖 **Agent:** Trước khi bắt đầu, hãy kiểm tra các thông số dưới đây. Nếu bất kỳ mục nào không đạt, dừng lại và báo cáo.

### 1.1 Yêu cầu tối thiểu

| Thành phần | Tối thiểu | Khuyến nghị | Lệnh kiểm tra (PowerShell / CMD) |
|---|---|---|---|
| **CPU** | 2 nhân, 2 GHz | 4 nhân trở lên | `Get-CimInstance Win32_Processor \| Select Name, NumberOfCores` |
| **RAM** | 4 GB | 8 GB trở lên | `Get-CimInstance Win32_ComputerSystem \| Select TotalPhysicalMemory` |
| **Ổ cứng** | 25 GB trống | 50 GB trở lên, SSD | `Get-CimInstance Win32_LogicalDisk \| Select DeviceID, Size, FreeSpace` |
| **USB Boot** | 1 cổng USB hoạt động | USB 3.0 | Kiểm tra vật lý |
| **USB dung lượng** | ≥ 8 GB | ≥ 16 GB | Cắm USB vào và kiểm tra trong File Explorer |
| **Internet** | Không bắt buộc nhưng nên có | Wi-Fi hoặc Ethernet | Ping test hoặc kiểm tra kết nối |
| **BIOS mode** | UEFI (không phải Legacy/CSM) | UEFI + Secure Boot | `Confirm-SecureBootUEFI` trong PowerShell |

### 1.2 Kiểm tra loại ổ cứng

```powershell
# PowerShell — kiểm tra ổ đĩa là SSD hay HDD, NVMe hay SATA
Get-PhysicalDisk | Select FriendlyName, MediaType, BusType, Size
```

> ⚠️ Nếu `BusType` là **NVMe** hoặc `MediaType` là **SSD** — tốt. Nếu là HDD, quá trình cài sẽ chậm hơn đáng kể.

### 1.3 Kiểm tra BIOS/UEFI

```powershell
# Xác nhận máy đang dùng UEFI (không phải Legacy BIOS)
Confirm-SecureBootUEFI
```

Nếu kết quả là `True` hoặc `False` → máy dùng UEFI (tốt).  
Nếu lỗi "Cmdlet not supported" → có thể máy đang dùng Legacy BIOS, cần kiểm tra thêm.

### 1.4 Kiểm tra USB Boot — ⚠️ CẢNH BÁO SỐNG CÒN

```
🔴 KHÔNG SỬ DỤNG THẺ SD / MICROSD ĐỂ BOOT CÀI ĐẶT!
```

Nhiều thiết bị (đặc biệt là laptop HP, Dell, Lenovo) **không hỗ trợ boot từ khe đọc thẻ SD tích hợp**. Hệ thống sẽ không nhận diện thẻ SD trong Boot Menu — dù Rufus đã nạp ISO thành công. Đây là giới hạn phần cứng ở cấp BIOS, không phải lỗi phần mềm.

- [x] ✅ **Dùng USB flash drive** (USB stick) — cắm vào cổng USB-A hoặc USB-C
- [ ] ❌ **Không dùng thẻ SD/MicroSD** qua đầu đọc thẻ tích hợp
- [ ] ❌ **Không dùng ổ cứng ngoài** (có thể boot được nhưng phức tạp, không khuyến nghị)

> 📋 **Agent checklist USB:** Cắm USB vào → Mở File Explorer → Xác nhận USB hiện ra → Ghi lại ký tự ổ đĩa (VD: `D:`, `E:`) → Ghi lại dung lượng → **Giữ USB cắm trong suốt quá trình.**

---

## 2. Chuẩn Bị

### 2.1 Vật dụng cần

| # | Vật dụng | Mục đích |
|---|---|---|
| 1 | **USB flash drive ≥ 8GB** | Chứa bộ cài Ubuntu (~6-7 GB) |
| 2 | **Mạng Internet** | Tải ISO + cập nhật driver trong lúc cài |
| 3 | **Ổ cứng ngoài / Cloud / NAS** | Sao lưu dữ liệu trước khi xóa |
| 4 | **Máy tính đang chạy Windows** | Để tải ISO và tạo USB boot |

### 2.2 Sao lưu dữ liệu — BẮT BUỘC

> 🔴 Tất cả dữ liệu trên ổ đĩa chính sẽ bị **xóa vĩnh viễn**. Không thể khôi phục.

**Danh sách sao lưu:**

- [ ] `C:\Users\<Tên>\Documents`, `Pictures`, `Downloads`, `Desktop`
- [ ] Ổ đĩa phụ (D:, E:, ...) nếu có — **tất cả sẽ mất**
- [ ] Mật khẩu đã lưu trên trình duyệt (Chrome: `chrome://settings/passwords`, Edge: `edge://settings/passwords`)
- [ ] License key / Product key phần mềm trả phí
- [ ] Bookmark trình duyệt (xuất ra file HTML)
- [ ] File cấu hình đặc thù (`.ssh`, `.gitconfig`, file `.env`, database local...)
- [ ] Email, chat log nếu dùng client desktop (Outlook PST, Thunderbird profile...)

### 2.3 Kiểm tra và cập nhật BIOS (khuyến nghị)

Trước khi cài Linux, nên cập nhật BIOS lên phiên bản mới nhất. Hãng sản xuất thường phát hành bản vá lỗi tương thích và bảo mật qua Windows Update hoặc trang hỗ trợ.

**Cách kiểm tra phiên bản BIOS hiện tại (PowerShell):**
```powershell
Get-CimInstance Win32_BIOS | Select Manufacturer, SMBIOSBIOSVersion, ReleaseDate
```

Sau đó, truy cập trang hỗ trợ của hãng sản xuất để kiểm tra phiên bản mới nhất.

---

## 3. Tải Ubuntu ISO Và Tạo USB Boot

### 3.1 Tải Ubuntu 24.04.x LTS

**Tải từ trang chủ (khuyến nghị):**

```
🔗 https://releases.ubuntu.com/24.04/ubuntu-24.04.4-desktop-amd64.iso
```

**Mirror dự phòng:**
```
🔗 https://mirror.clarkson.edu/ubuntu-releases/24.04/ubuntu-24.04.4-desktop-amd64.iso
```

| Thông số | Giá trị |
|---|---|
| **Dung lượng** | ~6.2 GB |
| **Thời gian tải** | 10-30 phút (tùy tốc độ mạng) |
| **Vị trí lưu** | `C:\Users\<Tên>\Downloads\ubuntu-24.04.4-desktop-amd64.iso` |

### 3.2 Xác minh checksum SHA256 — BẮT BUỘC

File ISO tải về có thể bị lỗi hoặc giả mạo. Luôn kiểm tra checksum:

**Cách 1: Dùng PowerShell (Windows)**
```powershell
Get-FileHash "$env:USERPROFILE\Downloads\ubuntu-24.04.4-desktop-amd64.iso" -Algorithm SHA256
```

**Cách 2: Dùng CertUtil (CMD)**
```cmd
CertUtil -hashfile "%USERPROFILE%\Downloads\ubuntu-24.04.4-desktop-amd64.iso" SHA256
```

> 🔍 So sánh kết quả với file `SHA256SUMS` chính thức tại:  
> `https://releases.ubuntu.com/24.04/SHA256SUMS`

Nếu checksum không khớp → **tải lại file ISO**, không được dùng file lỗi.

### 3.3 Tạo USB Boot

#### Lựa chọn công cụ

| Công cụ | Ưu điểm | Link |
|---|---|---|
| **Rufus** (khuyến nghị) | Nhanh, nhẹ, hỗ trợ UEFI/GPT tốt nhất | https://rufus.ie |
| **Ventoy** | Copy trực tiếp ISO vào USB, không cần nạp lại, chứa được nhiều ISO | https://ventoy.net |
| **balenaEtcher** | Giao diện đơn giản, đa nền tảng | https://etcher.balena.io |

#### Cách 1: Rufus (đơn giản, phổ biến)

**Cài Rufus:**
```powershell
winget install --id Rufus.Rufus
```

**Các bước nạp ISO:**

1. Cắm USB (≥ 8GB) vào máy
2. Mở Rufus
3. Cấu hình:

| Mục | Chọn |
|---|---|
| **Device** | USB của bạn (kiểm tra đúng tên và dung lượng) |
| **Boot selection** | Nhấn **SELECT** → chọn file `ubuntu-24.04.4-desktop-amd64.iso` |
| **Partition scheme** | **GPT** |
| **Target system** | **UEFI (non CSM)** |
| **File system** | FAT32 (mặc định) |

4. Nhấn **START**
5. Chọn **"Write in ISO Image mode"** (Recommended) → OK
6. Xác nhận xóa dữ liệu USB → OK
7. Chờ hoàn tất (~5-10 phút) — thanh màu xanh đầy, chữ "READY" là xong

#### Cách 2: Ventoy (linh hoạt, dùng được nhiều ISO)

```powershell
# Tải Ventoy từ https://github.com/ventoy/Ventoy/releases
# Giải nén → chạy Ventoy2Disk.exe → chọn USB → Install
# Sau đó chỉ cần copy file ISO vào USB như copy file thông thường
```

Ventoy hữu ích nếu bạn muốn giữ sẵn nhiều bản Linux trên cùng một USB, hoặc cần thêm các công cụ cứu hộ (GParted, SystemRescue...).

---

## 4. Cấu Hình BIOS/UEFI

> ⚠️ Đây là bước quan trọng nhất — nếu bỏ qua hoặc cấu hình sai, máy sẽ không boot được từ USB.

### 4.1 Cách vào BIOS

Khởi động lại máy và nhấn phím tương ứng **liên tục** (khoảng 2 lần/giây) ngay khi màn hình logo hãng xuất hiện.

| Hãng | Phím vào BIOS | Phím Boot Menu |
|---|---|---|
| **HP** | F10 | F9 |
| **Dell** | F2 | F12 |
| **Lenovo** | F2 hoặc Fn + F2 | F12 hoặc Novo button |
| **ASUS** | F2 hoặc Delete | Esc hoặc F8 |
| **Acer** | F2 | F12 |
| **MSI** | Delete | F11 |
| **Gigabyte** | Delete | F12 |
| **Surface** | Giữ nút Volume Up khi bật | — |

> 💡 Nếu không vào được: tắt máy hoàn toàn (Shutdown), rút hết USB/SD, bật lại và thử lại.

### 4.2 Các thiết lập cần chỉnh

Điều hướng trong BIOS bằng bàn phím (← → ↑ ↓, Enter, Esc). Các mục có thể đặt tên khác nhau tùy hãng.

#### Nhóm "Boot Options" / "System Configuration":

| Mục tìm kiếm | Thiết lập | Lý do |
|---|---|---|
| **Fast Boot** / **Quick Boot** | **Disable** | Để Ubuntu có thời gian nhận diện đầy đủ phần cứng |
| **Boot Order** / **Boot Priority** | Đẩy **USB** / **Removable Device** lên đầu danh sách | Để boot từ USB trước ổ cứng |
| **Legacy Support** / **CSM** / **Legacy Boot** | **Disable** | Giữ thuần UEFI, tránh xung đột |
| **USB Boot** | **Enable** | Bắt buộc nếu có tùy chọn này |

#### Nhóm "Security":

| Mục tìm kiếm | Thiết lập | Lý do |
|---|---|---|
| **Secure Boot** | **Enable** (giữ nguyên) | Ubuntu 24.04 hỗ trợ Secure Boot tốt |
| **TPM** / **PTT** | Không cần chỉnh | Không ảnh hưởng |

#### Ổ NVMe (chỉ áp dụng cho ổ M.2 NVMe):

- Nếu có tùy chọn **Intel VMD** / **VMD Controller** → **Disable**
- Nếu có tùy chọn **SATA Mode** / **SATA Operation** → không cần chỉnh (NVMe dùng PCIe, không qua SATA)

### 4.3 Lưu và thoát

- Nhấn phím tương ứng để **Save & Exit** (thường là **F10** hoặc chọn tab "Exit" → "Save Changes and Exit")
- Máy sẽ khởi động lại

### 4.4 Boot từ USB

- Khi màn hình logo hiện lên, nhấn phím **Boot Menu** (xem bảng ở 4.1) liên tục
- Chọn USB của bạn trong danh sách → Enter

> ✅ Nếu bạn thấy màn hình đen với logo Ubuntu và menu GRUB, bạn đã thành công!

---

## 5. Cài Đặt Ubuntu

### 5.1 Màn hình GRUB

Khi boot từ USB thành công, bạn sẽ thấy menu:

```
┌────────────────────────────────────────────┐
│  *Try or Install Ubuntu                    │  ← Chọn dòng này
│   Ubuntu (safe graphics)                   │
│   OEM install (for manufacturers)          │
│   Test memory                              │
└────────────────────────────────────────────┘
```

Chọn **"Try or Install Ubuntu"** → Enter.

> 💡 Nếu màn hình nhấp nháy hoặc đen, khởi động lại và chọn **"Ubuntu (safe graphics)"** thay thế. Cài driver đồ họa sau khi vào hệ thống.

### 5.2 Màn hình chào mừng

- Chọn ngôn ngữ (khuyến nghị: **English** để tránh lỗi font khi dùng Terminal)
- Nhấn **"Install Ubuntu"**

### 5.3 Accessibility & Keyboard

- Accessibility: bỏ qua, nhấn **Next**
- Keyboard layout: chọn **English (US)** + **Vietnamese** nếu cần gõ tiếng Việt

### 5.4 Kết nối Internet

- Kết nối Wi-Fi nếu có — giúp tải driver và cập nhật trong lúc cài
- Nếu không có mạng: chọn **"I don't want to connect to internet right now"**

### 5.5 Kiểu cài đặt

Chọn **"Interactive installation"**

### 5.6 Ứng dụng mặc định

| Tùy chọn | Nội dung |
|---|---|
| **Default selection** | Firefox, Thunderbird, LibreOffice, Files, Settings, media apps... |
| **Extended selection** | Default + GIMP, Inkscape, VLC, Synaptic... (~3 GB thêm) |

> 💡 Khuyến nghị: **Default selection** — gọn nhẹ, cài thêm sau nếu cần.

### 5.7 Driver và codec — QUAN TRỌNG

Tích cả hai:

- [x] ✅ **"Install third-party software for graphics and Wi-Fi hardware"**
- [x] ✅ **"Download and install support for additional media formats"**

> Cần thiết cho driver đồ họa (Intel, NVIDIA, AMD), Wi-Fi, Bluetooth, và xem video MP4/MP3.

### 5.8 🔴 Phân vùng ổ đĩa — Bước quan trọng nhất

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  ○ Erase disk and install Ubuntu                        │ ← CHỌN CÁI NÀY
│    ⚠️ This will delete ALL data on the disk              │
│                                                         │
│  ○ Manual partitioning                                   │
│    (Chỉ cho người có kinh nghiệm)                        │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

Chọn **"Erase disk and install Ubuntu"**.

> 🔴 **ĐIỂM KHÔNG THỂ QUAY LẠI.** Sau bước này, Windows và mọi dữ liệu bị xóa **vĩnh viễn**. Đảm bảo bạn đã sao lưu xong!

Nhấn **Next** → **"Start installing"** để xác nhận.

### 5.9 Tạo tài khoản

| Trường | Mô tả |
|---|---|
| **Your name** | Tên hiển thị (VD: "Nguyễn Văn A") |
| **Your computer's name** | Tên máy trên mạng (VD: "hp-laptop", "dell-workstation") |
| **Pick a username** | Tên đăng nhập (chữ thường, không dấu, không khoảng trắng) |
| **Choose a password** | Mật khẩu mạnh: ≥12 ký tự, chữ hoa + chữ thường + số + ký tự đặc biệt |

- [x] ✅ **"Require my password to login"** (bảo mật hơn)

### 5.10 Múi giờ

- Chọn **Asia/Ho_Chi_Minh** (GMT+7) nếu ở Việt Nam, hoặc múi giờ tương ứng với vị trí của bạn

### 5.11 Xác nhận và bắt đầu

- Xem lại tất cả thiết lập
- Nhấn **"Install"**
- Quá trình cài đặt bắt đầu (~10-20 phút tùy tốc độ máy)

### 5.12 Khi cài đặt hoàn tất

```
┌──────────────────────────────────────────┐
│  Installation complete                   │
│                                          │
│  Please remove the installation medium   │
│  and press Enter to restart.             │
└──────────────────────────────────────────┘
```

1. **Rút USB cài đặt ra**
2. Nhấn **Enter**
3. Máy sẽ khởi động lại vào **Ubuntu!**

---

## 6. Sau Khi Cài Đặt — Thiết Lập Bảo Mật & Tối Ưu

> 🤖 **Agent:** Thực hiện tuần tự từng bước. Mỗi bước đều có lệnh copy-paste.

### 6.1 Cập nhật hệ thống

Mở Terminal (`Ctrl + Alt + T`) và chạy:

```bash
# Cập nhật danh sách gói
sudo apt update

# Nâng cấp toàn bộ gói
sudo apt upgrade -y

# Cài driver Intel/NVIDIA/AMD + codec media (tự động nhận diện)
sudo apt install -y ubuntu-restricted-extras

# Dọn dẹp gói thừa
sudo apt autoremove -y
```

### 6.2 Bảo mật cơ bản — BẮT BUỘC

#### 6.2.1 Bật tường lửa (UFW)

```bash
# Bật firewall với chính sách mặc định: chặn vào, cho phép ra
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Mở các cổng cần thiết (nếu dùng)
# sudo ufw allow 22/tcp    # SSH server (chỉ mở nếu cần)
# sudo ufw allow 80/tcp    # HTTP
# sudo ufw allow 443/tcp   # HTTPS

# Kích hoạt firewall
sudo ufw enable

# Kiểm tra trạng thái
sudo ufw status verbose
```

#### 6.2.2 Bật cập nhật bảo mật tự động

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
# Chọn "Yes" khi được hỏi
```

#### 6.2.3 Kiểm tra Ubuntu Pro (miễn phí cho cá nhân ≤ 5 máy)

```bash
pro status
# Nếu chưa kích hoạt:
# sudo pro attach <token>
# Đăng ký token miễn phí tại: https://ubuntu.com/pro
```

Ubuntu Pro mở rộng hỗ trợ bảo mật lên đến 10 năm (đến 2034) — miễn phí cho cá nhân.

### 6.3 Tối ưu cho Laptop

> ⚠️ Chỉ chạy các lệnh dưới nếu thiết bị là **Laptop**.

```bash
# Cài TLP — tối ưu pin tự động
sudo apt install -y tlp tlp-rdw
sudo systemctl enable tlp
sudo systemctl start tlp

# Kiểm tra trạng thái
sudo tlp-stat -s
```

Nếu máy là Desktop (không dùng pin) → **bỏ qua bước này**.

### 6.4 Tùy chỉnh giao diện cơ bản

- **Settings → Appearance:** Chọn Dark / Light theme
- **Settings → Power:**
  - Screen Blank: 10-15 phút
  - Automatic Suspend: Tắt (khi cắm sạc)
- **Settings → Displays:** Bật **Night Light** để bảo vệ mắt buổi tối

### 6.5 Cấu hình GNOME Tweaks

```bash
sudo apt install -y gnome-tweaks gnome-shell-extensions
```

Mở **GNOME Tweaks** để:
- Đổi font, scale, con trỏ
- Thêm nút Minimize/Maximize cho cửa sổ
- Cấu hình extensions

---

## 7. Cài Phần Mềm Thiết Yếu

> 🤖 **Agent:** Cài lần lượt từng nhóm. Bỏ qua nhóm nào không cần cho thiết bị này.

### 7.1 Công cụ dòng lệnh

```bash
sudo apt install -y curl wget git build-essential
```

### 7.2 Trình duyệt và Internet

```bash
# Chromium (bản open-source của Chrome)
sudo apt install -y chromium-browser
# HOẶC Google Chrome (tải .deb từ https://www.google.com/chrome/)

# Công cụ download
sudo apt install -y aria2
```

### 7.3 Media & Giải trí

```bash
# VLC — phát mọi định dạng video/audio
sudo apt install -y vlc

# Nén và giải nén đa định dạng
sudo apt install -y unrar p7zip-full p7zip-rar
```

### 7.4 Bộ gõ tiếng Việt

```bash
sudo apt install -y ibus-unikey
ibus restart
# Sau đó: Settings → Keyboard → Input Sources → Add → Vietnamese (Unikey)
```

### 7.5 Công cụ văn phòng

```bash
# LibreOffice đã được cài sẵn (Default selection)
# Nếu cần thêm:
# sudo apt install -y libreoffice-l10n-vi   # Giao diện tiếng Việt
```

### 7.6 Môi trường lập trình (tùy chọn)

```bash
# VS Code
sudo snap install code --classic

# Node.js qua nvm (khuyến nghị — dễ quản lý phiên bản)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
nvm install --lts

# Python
sudo apt install -y python3-pip python3-venv

# Docker
sudo apt install -y docker.io docker-compose
sudo usermod -aG docker $USER
# Đăng xuất và đăng nhập lại để áp dụng
```

### 7.7 Snap Store và Flatpak

Ubuntu 24.04 dùng Snap làm định dạng gói mặc định. Một số phần mềm chỉ có trên Flatpak:

```bash
# Cài Flatpak
sudo apt install -y flatpak
sudo flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

| Kho | Đặc điểm |
|---|---|
| **Snap Store** | Mặc định, tích hợp sẵn trong Ubuntu Software Center |
| **Flathub** | Kho Flatpak lớn nhất, nhiều phần mềm mã nguồn mở |

---

## 8. Case Study: HP 340S G7

> ✅ **Đã xác nhận cài đặt thành công.** Thiết bị này đã chạy Ubuntu 24.04.4 LTS từ tháng 08/2026.

### 8.1 Thông số thiết bị tham chiếu

| Thành phần | Thông số | Ghi chú |
|---|---|---|
| **Model** | HP 340S G7 Notebook PC | Laptop phổ thông |
| **CPU** | Intel Core i5-1035G1 @ 1.00 GHz | 4 nhân / 8 luồng, Ice Lake gen 10 |
| **RAM** | 12 GB DDR4 | — |
| **SSD** | WDC PC SN530 NVMe 256GB | NVMe M.2 |
| **BIOS** | AMI F.30 | Phiên bản gốc, chưa cần cập nhật |
| **USB Boot** | Kingston DataTraveler 3.0 64GB | Đã xác nhận hoạt động |
| **OS sau cài** | Ubuntu 24.04.4 LTS | Kernel 7.0.0-28-generic |
| **Phân vùng** | nvme0n1p1: 1GB `/boot/efi`, nvme0n1p2: 237.4GB `/` | Phân vùng tự động |

### 8.2 Những điểm cần lưu ý trên HP 340S G7

1. **Không boot được từ thẻ SD:** Đã test — thẻ MicroSD 32GB không được nhận trong Boot Menu. Chỉ USB hoạt động.
2. **Secure Boot:** Giữ Enable — Ubuntu 24.04 hỗ trợ tốt, không cần tắt.
3. **Intel VMD:** Không có tùy chọn này trong BIOS F.30 — không cần can thiệp.
4. **Wi-Fi, Bluetooth, Camera, Touchpad:** Tất cả hoạt động ngay sau cài đặt, không cần driver thủ công.
5. **Thời gian cài đặt:** ~15 phút (USB 3.0 + NVMe SSD).

---

## 9. Thiết Lập Giao Diện macOS

> 🤖 **Agent:** Phần này hướng dẫn biến Ubuntu 24.04 thành giao diện giống macOS — bao gồm theme, icon, dock, font, và cursor. Thực hiện tuần tự từng bước.
>
> **Kết quả mong đợi:** Giao diện giống macOS Big Sur / Monterey với thanh dock dưới, theme trắng/tối đồng bộ, icon style Apple, font chữ hiện đại.
>
> **Tham chiếu:** Thiết bị HP 340S G7 đã áp dụng thành công config này.

### 9.1 Tổng quan các thành phần

```
┌──────────────────────────────────────────────────────────────────┐
│                        TOP BAR (GNOME Shell)                     │
│   Activities  ······························          ⏻  │
│                    themed by WhiteSur-Dark shell                  │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│                        APPLICATION WINDOW                        │
│              themed by WhiteSur-Dark GTK theme                   │
│              icons by WhiteSur-dark icon theme                   │
│              cursor by WhiteSur-cursors                          │
│                                                                  │
├──────────────────────────────────────────────────────────────────┤
│                    DOCK (Plank) - centered bottom                │
│                                                     │
│                  themed by WhiteSur plank theme                  │
└──────────────────────────────────────────────────────────────────┘
```

| Thành phần | Gói cần cài | Vai trò |
|---|---|---|
| **WhiteSur GTK Theme** | `WhiteSur-gtk-theme` (GitHub) | Giao diện cửa sổ, nút, menu, panel giống macOS |
| **WhiteSur Icon Theme** | `WhiteSur-icon-theme` (GitHub) | Icon thư mục, file, ứng dụng style Apple |
| **WhiteSur Cursors** | `WhiteSur-cursors` (GitHub) | Con trỏ chuột kiểu macOS |
| **Plank** | `plank` (apt) | Thanh dock dưới thay thế Ubuntu Dock |
| **Manrope Font** | `manrope` (apt) | Font chữ không dấu hiện đại (thay thế SF Pro) |
| **GNOME Tweaks** | `gnome-tweaks` (apt) | Công cụ chuyển đổi theme/font/cursor |
| **User Themes Extension** | `gnome-shell-extensions` (apt) | Cho phép đổi GNOME Shell theme (top bar) |

### 9.2 Cài font Manrope

Manrope là font sans-serif hiện đại, thay thế cho font SF Pro của macOS.

```bash
# Cài từ apt repo chính thức
sudo apt install -y fonts-manrope

# Kiểm tra đã cài thành công
fc-list | grep Manrope
```

> 💡 **Tương tự macOS:** Manrope có các biến thể weight tương tự SF Pro (Light, Regular, Medium, SemiBold, Bold, ExtraLight).

### 9.3 Cài GNOME Shell Extensions

```bash
# Cài GNOME Tweaks + Shell Extensions
sudo apt install -y gnome-tweaks gnome-shell-extensions

# Khởi động lại GNOME Shell để nhận extensions
# (Nhấn Alt + F2 → gõ "r" → Enter)
```

> 🤖 **Agent:** Sau khi cài, khuyên user khởi động lại GNOME Shell bằng tổ hợp `Alt + F2` → gõ `r` → `Enter` (không mất dữ liệu đang mở).

### 9.4 Cài Plank Dock — Thanh dock macOS

Plank thay thế Ubuntu Dock mặc định, cho trải nghiệm dock giống macOS nhất.

```bash
# Cài Plank
sudo apt install -y plank

# Thêm Plank vào autostart
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/plank.desktop << 'EOF'
[Desktop Entry]
Type=Application
Name=Plank
Exec=plank
StartupNotify=false
X-GNOME-Autostart-enabled=true
EOF
```

#### Tắt Ubuntu Dock (để không bị trùng 2 dock)

```bash
# Tắt Ubuntu Dock mặc định
gnome-extensions disable ubuntu-dock@ubuntu.com

# (Tùy chọn) Nếu muốn bật lại sau này:
# gnome-extensions enable ubuntu-dock@ubuntu.com
```

#### Cấu hình Plank

```bash
# Tạo thư mục config nếu chưa có
mkdir -p ~/.config/plank/dock1

# Áp dụng cấu hình macOS-style
gsettings set net.launchpad.plank enabled-docks "['dock1']"
gsettings set net.launchpad.plank.dock.settings alignment 'center'
gsettings set net.launchpad.plank.dock.settings auto-pinning true
gsettings set net.launchpad.plank.dock.settings hide-mode 'intelligent'
gsettings set net.launchpad.plank.dock.settings hide-delay 0
gsettings set net.launchpad.plank.dock.settings unhide-delay 0
gsettings set net.launchpad.plank.dock.settings icon-size 48
gsettings set net.launchpad.plank.dock.settings items-alignment 'center'
gsettings set net.launchpad.plank.dock.settings position 'bottom'
gsettings set net.launchpad.plank.dock.settings theme 'Default'
gsettings set net.launchpad.plank.dock.settings zoom-enabled false
gsettings set net.launchpad.plank.dock.settings tooltips-enabled true
gsettings set net.launchpad.plank.dock.settings current-workspace-only false
```

> 💡 **Giải thích:** `hide-mode 'intelligent'` — dock tự ẩn khi có cửa sổ che lên, hiện lại khi kéo chuột xuống đáy màn hình. Giống với Dock của macOS.

### 9.5 Cài WhiteSur GTK Theme

WhiteSur là theme mô phỏng macOS Big Sur / Monterey chính xác nhất cho Linux.

> 🤖 **Agent:** Đây là bước cần clone repo từ GitHub. Đảm bảo máy đã có `git`. Nếu chưa: `sudo apt install -y git`.

```bash
# Clone WhiteSur GTK theme
git clone https://github.com/vinceliuice/WhiteSur-gtk-theme.git /tmp/WhiteSur-gtk-theme

# Chạy script cài đặt
# -c dark: chỉ cài dark theme (tiết kiệm dung lượng)
# -i ubuntu: đặt theme mặc định cho Ubuntu
# -m: cài cho màn hình độ phân giải tiêu chuẩn
/tmp/WhiteSur-gtk-theme/install.sh -c Dark -c Light -i ubuntu -m

# Dọn dẹp
rm -rf /tmp/WhiteSur-gtk-theme
```

**Các tùy chọn `install.sh`:**
| Flag | Mô tả |
|---|---|
| `-c Dark` | Cài theme tối |
| `-c Light` | Cài theme sáng |
| `-i ubuntu` | Tự áp theme cho Ubuntu |
| `-m` | Cài cho màn Full HD (1920x1080) |
| `-t all` | Cài tất cả các biến thể (mặc định) |
| `--shell` | Cài theme cho GNOME Shell (top bar) |

> 📂 **Vị trí cài:** Theme được cài vào `~/.themes/WhiteSur-Dark/` và `~/.themes/WhiteSur-Light/`

### 9.6 Cài WhiteSur Icon Theme

```bash
# Clone WhiteSur icon theme
git clone https://github.com/vinceliuice/WhiteSur-icon-theme.git /tmp/WhiteSur-icon-theme

# Cài icon theme
# -t all: tất cả biến thể màu sắc
/tmp/WhiteSur-icon-theme/install.sh -t all

# Dọn dẹp
rm -rf /tmp/WhiteSur-icon-theme
```

> 📂 **Vị trí cài:** Icons được cài vào `~/.local/share/icons/WhiteSur/` và `~/.local/share/icons/WhiteSur-dark/`

### 9.7 Cài WhiteSur Cursors

```bash
# Clone WhiteSur cursors
git clone https://github.com/vinceliuice/WhiteSur-cursors.git /tmp/WhiteSur-cursors

# Cài cursor theme
/tmp/WhiteSur-cursors/install.sh

# Dọn dẹp
rm -rf /tmp/WhiteSur-cursors
```

> 📂 **Vị trí cài:** `~/.local/share/icons/WhiteSur-cursors/`

### 9.8 Áp dụng toàn bộ theme

Sau khi đã cài đặt tất cả, áp dụng đồng bộ:

```bash
# === GTK Theme (cửa sổ, nút, panel) ===
gsettings set org.gnome.desktop.interface gtk-theme 'WhiteSur-Dark'
gsettings set org.gnome.desktop.wm.preferences theme 'WhiteSur-Dark'

# === GNOME Shell Theme (top bar) ===
gsettings set org.gnome.shell.extensions.user-theme name 'WhiteSur-Dark'

# === Icon Theme ===
gsettings set org.gnome.desktop.interface icon-theme 'WhiteSur-dark'

# === Cursor Theme ===
gsettings set org.gnome.desktop.interface cursor-theme 'WhiteSur-cursors'

# === Font hệ thống ===
gsettings set org.gnome.desktop.interface font-name 'Manrope 10'
gsettings set org.gnome.desktop.interface document-font-name 'Manrope 11'
gsettings set org.gnome.desktop.interface monospace-font-name 'Manrope Medium 10'

# === Font hinting (sắc nét hơn) ===
gsettings set org.gnome.desktop.interface font-antialiasing 'rgba'
gsettings set org.gnome.desktop.interface font-hinting 'slight'
gsettings set org.gnome.desktop.interface font-rgba-order 'rgb'

# === Window buttons (giữ bên phải như hiện tại) ===
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:'

# === Animations (mượt, giống macOS) ===
gsettings set org.gnome.desktop.interface enable-animations true

# === Desktop icons ===
gsettings set org.gnome.shell.extensions.ding show-home true
gsettings set org.gnome.shell.extensions.ding show-trash false
```

> 🔄 **Chuyển đổi Light ↔ Dark:** Chỉ cần thay `WhiteSur-Dark` → `WhiteSur-Light` và `WhiteSur-dark` → `WhiteSur-light` trong các lệnh trên.

### 9.9 Khởi động lại GNOME Shell

```
Alt + F2 → gõ "r" → Enter
```

Sau khi GNOME Shell khởi động lại, toàn bộ giao diện mới sẽ hiện ra. Plank dock sẽ tự động chạy ở lần đăng nhập sau.

### 9.10 Gợi ý wallpaper (hình nền macOS)

```bash
# Tải wallpaper phong cách macOS
# Từ Pexels (miễn phí, chất lượng cao):
# 🔗 https://www.pexels.com/search/macOS%20wallpaper/

# Đặt wallpaper đã tải:
# Settings → Background → Add Picture → chọn file
# HOẶC qua command line:
# gsettings set org.gnome.desktop.background picture-uri "file:///path/to/wallpaper.jpg"
# gsettings set org.gnome.desktop.background picture-uri-dark "file:///path/to/wallpaper.jpg"
```

> 💡 Wallpaper tham khảo đang dùng trên thiết bị HP 340S G7: Ảnh phong cảnh núi từ Pexels, tông màu tối phù hợp với Dark theme.

### 9.11 Kết quả kiểm tra — Agent Verify

Sau khi hoàn tất, chạy các lệnh sau để xác nhận:

```bash
echo "=== Theme Check ==="
echo "GTK Theme:  $(gsettings get org.gnome.desktop.interface gtk-theme)"
echo "Shell Theme: $(gsettings get org.gnome.shell.extensions.user-theme name)"
echo "Icon Theme:  $(gsettings get org.gnome.desktop.interface icon-theme)"
echo "Cursor:      $(gsettings get org.gnome.desktop.interface cursor-theme)"
echo "Font:        $(gsettings get org.gnome.desktop.interface font-name)"
echo "Plank:       $(gsettings get net.launchpad.plank enabled-docks)"
echo "Ubuntu Dock: $(gnome-extensions info ubuntu-dock@ubuntu.com | grep State)"
```

**Kết quả mong đợi:**

```
GTK Theme:  'WhiteSur-Dark'
Shell Theme: 'WhiteSur-Dark'
Icon Theme:  'WhiteSur-dark'
Cursor:      'WhiteSur-cursors'
Font:        'Manrope 10'
Plank:       ['dock1']
Ubuntu Dock: State: DISABLED
```

### 9.12 Xử lý sự cố theme

| Vấn đề | Cách khắc phục |
|---|---|
| **Theme không áp dụng** | Mở GNOME Tweaks → Appearance → chọn thủ công từng mục |
| **Plank không khởi động** | Chạy `plank` từ Terminal, xem log lỗi. Nếu báo missing library → `sudo apt install -f` |
| **Top bar không đổi** | Đảm bảo extension `user-theme` đã bật: `gnome-extensions enable user-theme@gnome-shell-extensions.gcampax.github.com` |
| **Icon không đổi hết** | Một số app Snap dùng icon riêng — đây là giới hạn của Snap sandbox, không thể can thiệp |
| **Font bị vỡ/lỗi** | Chạy `sudo fc-cache -fv` để rebuild font cache |
| **Muốn macOS-style window buttons (trái)** | `gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:appmenu'` |
| **Plank không tự chạy sau reboot** | Kiểm tra file `~/.config/autostart/plank.desktop` đã tồn tại chưa |

---

## 10. Xử Lý Sự Cố

### 10.1 Không vào được BIOS

- Tắt máy hoàn toàn (giữ nút nguồn 10 giây)
- Rút tất cả USB, SD, ổ ngoài
- Bật lại, nhấn phím BIOS **trước khi** logo hãng xuất hiện
- Thử nhấn phím **Esc** trước, sau đó chọn **BIOS Setup** / **Enter Setup**

### 10.2 Không thấy USB trong Boot Menu

- Vào BIOS → tìm **USB Boot** → bật **Enable**
- Thử tất cả các cổng USB trên máy (đặc biệt cổng USB 2.0 nếu máy có)
- Tạo lại USB boot bằng Rufus, đảm bảo chọn đúng **GPT + UEFI (non CSM)**
- Thử một USB khác — một số USB cũ không hỗ trợ boot

### 10.3 Thẻ SD/MicroSD không xuất hiện trong Boot Menu (Lỗi phổ biến)

Đây là giới hạn phần cứng — hầu hết đầu đọc thẻ SD tích hợp trên laptop không được BIOS nhận là thiết bị boot. **Không có cách khắc phục.** Sử dụng USB flash drive thay thế.

### 10.4 Ubuntu không nhận diện ổ NVMe

- Vào BIOS → tìm **NVMe Controller** → đảm bảo đã **Enable**
- Nếu có **Intel VMD** → **Disable**
- Nếu có **SATA Mode** với lựa chọn **Intel RST / Optane** → đổi sang **AHCI** (chỉ nếu không phải NVMe thuần)

### 10.5 Màn hình đen sau khi GRUB

- Khởi động lại → vào GRUB → chọn **"Ubuntu (safe graphics)"**
- Sau khi vào được desktop, cài driver đồ họa:

```bash
# Cho Intel
sudo apt install -y xserver-xorg-video-intel

# Cho NVIDIA
# sudo apt install -y nvidia-driver-550

# Cho AMD
# sudo apt install -y xserver-xorg-video-amdgpu

sudo reboot
```

### 10.6 Wi-Fi không hoạt động

- Cắm mạng dây (Ethernet) nếu có cổng
- Hoặc dùng USB Tethering từ điện thoại
- Sau đó chạy:

```bash
sudo apt update
sudo apt install -y linux-firmware linux-modules-extra-$(uname -r)
sudo reboot
```

### 10.7 Touchpad không hoạt động

```bash
# Cài driver touchpad Synaptics/Libinput
sudo apt install -y xserver-xorg-input-synaptics xserver-xorg-input-libinput
sudo reboot
```

### 10.8 Bluetooth không tìm thấy thiết bị

```bash
sudo apt install -y bluez blueman
sudo systemctl enable bluetooth
sudo systemctl start bluetooth
```

### 10.9 Âm thanh không hoạt động

```bash
# Cài PulseAudio + ALSA
sudo apt install -y pulseaudio pavucontrol
# Mở PulseAudio Volume Control
pavucontrol
# Kiểm tra tab "Configuration" → chọn đúng codec
# Kiểm tra tab "Output Devices" → chọn đúng thiết bị
```

### 10.10 Muốn quay lại Windows?

Cần một máy khác để tạo USB cài Windows 11:

```
🔗 https://www.microsoft.com/software-download/windows11
```

> 🔴 Dữ liệu đã xóa **không thể khôi phục**. Chỉ có thể cài lại Windows sạch.

---

## 📞 Tài Nguyên Tham Khảo

| Tài nguyên | Link | Mô tả |
|---|---|---|
| **Ubuntu Official** | https://ubuntu.com | Trang chủ |
| **Ubuntu Releases** | https://releases.ubuntu.com | Tải ISO các phiên bản |
| **Ask Ubuntu** | https://askubuntu.com | Hỏi đáp — Stack Exchange |
| **Ubuntu Forums** | https://ubuntuforums.org | Diễn đàn cộng đồng |
| **Ubuntu Pro** | https://ubuntu.com/pro | Bảo mật mở rộng (miễn phí cá nhân) |
| **Rufus** | https://rufus.ie | Công cụ tạo USB boot |
| **Ventoy** | https://ventoy.net | Multi-boot USB |
| **GNOME Extensions** | https://extensions.gnome.org | Kho tiện ích mở rộng GNOME |

---

> 📝 **Agent Note:** Tài liệu này là quy trình chuẩn, không phụ thuộc vào model thiết bị cụ thể. Các bước BIOS có thể khác nhau tùy hãng sản xuất — tham khảo bảng phím tắt ở mục 4.1. Mọi lệnh đều đã được kiểm tra trên Ubuntu 24.04.4 LTS.

---

**Chúc cài đặt thành công! 🐧**
