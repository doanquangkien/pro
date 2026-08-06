# Hướng dẫn cài đặt Claude Code v2.1.131 (Dành cho Agent)

Tài liệu này cung cấp các hướng dẫn tự động để Agent trên thiết bị khách (client device) tiến hành cài đặt chính xác phiên bản `v2.1.131` của công cụ Claude Code.

## 1. Yêu cầu hệ thống (Prerequisites)
- Đảm bảo thiết bị khách đã cài đặt `Node.js` và `npm`, đồng thời đã được cấu hình trong `PATH` của hệ thống.
- Agent có thể kiểm tra bằng lệnh:
  ```bash
  node --version
  npm --version
  ```

## 2. Cài đặt phiên bản cụ thể (Installation)

Agent cần thực thi lệnh sau trên terminal/PowerShell để buộc npm cài đặt chính xác phiên bản **v2.1.131**:

```bash
npm install -g @anthropic-ai/claude-code@2.1.131
```

> **Lưu ý:** Tùy thuộc vào hệ điều hành và cấu hình môi trường, Agent có thể cần được phân quyền Administrator (Windows) hoặc sử dụng `sudo` (Linux/macOS) để cài đặt các package global.

## 3. Xác minh cài đặt (Verification)

Sau khi quá trình cài đặt hoàn tất, Agent phải xác minh lại phiên bản đang chạy bằng lệnh:

```bash
claude --version
```

- Kết quả trả về mong đợi: `2.1.131`
- Hoặc khi chạy lệnh `claude`, màn hình Terminal sẽ hiển thị header `Claude Code v2.1.131`.

## 4. Xử lý lỗi (Troubleshooting)

Agent cần lưu ý một số lỗi thường gặp trong quá trình tự động cài đặt:
- **Lỗi permission denied (EACCES)**: Yêu cầu chạy lại terminal với quyền quản trị viên (Admin/sudo).
- **Lỗi mạng hoặc bộ đệm npm**: Nếu gặp lỗi tải xuống package, Agent hãy thực hiện xóa cache npm và thử lại:
  ```bash
  npm cache clean --force
  npm install -g @anthropic-ai/claude-code@2.1.131
  ```
- **Lệnh claude không được tìm thấy (command not found)**: Agent cần kiểm tra xem thư mục global bin của npm có nằm trong biến môi trường PATH hay không.

## 5. Cấu hình dự án (Project Initialization)

Sau khi cài đặt xong, Agent có thể tự động chạy lệnh sau tại thư mục gốc của dự án để sinh ra file cấu hình `CLAUDE.md` phục vụ cho các hướng dẫn cụ thể của dự án:

```bash
claude /init
```

## 6. Thiết lập thông số Global Settings (settings.json)

Để đồng bộ cấu hình môi trường, model và quyền truy cập (permissions) giống với thiết lập chuẩn, Agent cần áp dụng các thông số từ file mẫu (như `CLAUDE-SETTING.md`) vào file settings global của Claude Code trên thiết bị khách.

### 6.1 Xác định vị trí file `settings.json` trên các hệ điều hành
- **Windows**: `C:\Users\<Tên_User>\.claude\settings.json` (hoặc truy cập qua biến môi trường `%USERPROFILE%\.claude\settings.json`)
- **macOS / Linux**: `~/.claude/settings.json`

### 6.2 Các bước Agent cần thực hiện
1. **Đọc cấu hình mẫu**: Đọc nội dung JSON chứa cấu hình chuẩn (từ file `CLAUDE-SETTING.md` hoặc một nguồn được chỉ định).
2. **Kiểm tra và tạo thư mục**: Kiểm tra xem thư mục `.claude` tại thư mục gốc của user (User Home Directory) đã tồn tại chưa. Nếu chưa có, Agent cần tạo thư mục này.
3. **Ghi đè/Cập nhật file**: Ghi nội dung cấu hình chuẩn vào file `settings.json` tại đường dẫn trên. (Lưu ý: Đảm bảo định dạng chuẩn JSON hợp lệ).
4. **Kiểm tra**: Khởi động lại công cụ `claude` để đảm bảo các thay đổi về API URL, Model và Permissions đã nhận cấu hình mới.
