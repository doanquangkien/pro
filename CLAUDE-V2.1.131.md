# Hướng dẫn cài đặt Claude Code v2.1.131 (Dành cho Agent)

Tài liệu này cung cấp các hướng dẫn tự động để Agent trên thiết bị khách (client device) tiến hành cài đặt chính xác phiên bản `v2.1.131` của công cụ Claude Code.

## 1. Yêu cầu hệ thống (Prerequisites)

### 1.1 Node.js và npm (bắt buộc — mọi hệ điều hành)

- Đảm bảo thiết bị khách đã cài đặt `Node.js` và `npm`, đồng thời đã được cấu hình trong `PATH` của hệ thống.
- Agent có thể kiểm tra bằng lệnh:

  ```bash
  node --version
  npm --version
  ```

- Nếu chưa có, Agent cài Node.js LTS trước:
  - **Windows** (winget):

    ```powershell
    winget install OpenJS.NodeJS.LTS --accept-package-agreements --accept-source-agreements
    ```

  - **macOS** (Homebrew): `brew install node`
  - **Linux** (Debian/Ubuntu): `sudo apt install nodejs npm`

> Sau khi cài Node.js, Agent cần **mở terminal mới** hoặc refresh `PATH` trước khi tiếp tục.

### 1.2 Git for Windows hoặc PowerShell 7 (bắt buộc — chỉ Windows)

Claude Code trên Windows **không chạy được** chỉ với Windows PowerShell 5.x. Cần **một trong hai**:

| Tùy chọn | Mục đích | Cách cài |
|----------|----------|----------|
| **Git for Windows** (khuyên dùng) | Cung cấp `bash.exe` | `winget install Git.Git --accept-package-agreements --accept-source-agreements` |
| **PowerShell 7** | Shell thay thế | `winget install Microsoft.PowerShell` hoặc https://aka.ms/powershell |

Agent kiểm tra:

```powershell
# Git for Windows
Test-Path "C:\Program Files\Git\bin\bash.exe"
git --version

# Hoặc PowerShell 7
pwsh --version
```

Nếu dùng Git nhưng Claude vẫn không tìm thấy bash, đặt biến môi trường:

```powershell
$env:CLAUDE_CODE_GIT_BASH_PATH = "C:\Program Files\Git\bin\bash.exe"
```

### 1.3 Execution Policy (bắt buộc — chỉ Windows PowerShell)

npm cài global tạo `claude.ps1`. Windows PowerShell mặc định **chặn script** nếu chưa đặt execution policy.

Agent chạy (chỉ áp dụng cho user hiện tại):

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Xác nhận `Y` khi được hỏi.

**Workaround tạm thời** (không cần đổi policy): dùng `claude.cmd` thay vì `claude`.

---

## 2. Cài đặt phiên bản cụ thể (Installation)

Agent thực thi lệnh sau để cài đúng phiên bản **v2.1.131**:

```bash
npm install -g @anthropic-ai/claude-code@2.1.131
```

> **Lưu ý:** Tùy hệ điều hành, Agent có thể cần quyền Administrator (Windows) hoặc `sudo` (Linux/macOS) cho cài global.

**Windows — global bin path npm:**

```
%APPDATA%\npm
→ C:\Users\<Tên_User>\AppData\Roaming\npm
```

Đảm bảo thư mục này nằm trong `PATH`. Sau khi cài, mở **terminal mới** để nhận PATH.

---

## 3. Xác minh cài đặt (Verification)

```bash
claude --version
```

- Kết quả mong đợi: `2.1.131 (Claude Code)`
- Hoặc khi chạy `claude`, terminal hiển thị header `Claude Code v2.1.131`.

**Windows — nếu `claude` lỗi execution policy**, thử:

```powershell
claude.cmd --version
```

---

## 4. Xử lý lỗi (Troubleshooting)

### 4.1 Lỗi chung (mọi hệ điều hành)

- **`permission denied (EACCES)`**: Chạy lại terminal với quyền Admin/sudo.
- **Lỗi mạng hoặc cache npm**:

  ```bash
  npm cache clean --force
  npm install -g @anthropic-ai/claude-code@2.1.131
  ```

- **`command not found: claude`**: Kiểm tra thư mục global bin npm có trong `PATH` hay không.
  - Windows: `C:\Users\<Tên_User>\AppData\Roaming\npm`
  - macOS/Linux: `npm prefix -g` → thêm `/bin` vào PATH

### 4.2 Lỗi riêng Windows

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|------------|
| `claude.ps1 cannot be loaded... running scripts is disabled` | Execution policy chặn `.ps1` | `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` hoặc dùng `claude.cmd` |
| `Claude Code on Windows requires either Git for Windows... or PowerShell 7` | Thiếu `bash.exe` hoặc `pwsh` | Cài Git for Windows hoặc PowerShell 7 (mục 1.2) |
| `node` / `npm` / `git` not recognized | PATH chưa cập nhật sau cài | Mở terminal mới hoặc refresh PATH |
| `claude` chạy nhưng không kết nối API | API key placeholder trong settings | Thay `ANTHROPIC_API_KEY` thật trong `settings.json` (mục 6) |

---

## 5. Cấu hình dự án (Project Initialization)

Sau khi cài xong, Agent chạy tại **thư mục gốc dự án** để tạo `CLAUDE.md`:

```bash
claude /init
```

---

## 6. Thiết lập Global Settings (`settings.json`)

Để đồng bộ API URL, model và permissions, Agent áp dụng cấu hình chuẩn vào file settings global.

### 6.1 Vị trí file `settings.json`

- **Windows**: `C:\Users\<Tên_User>\.claude\settings.json` (hoặc `%USERPROFILE%\.claude\settings.json`)
- **macOS / Linux**: `~/.claude/settings.json`

### 6.2 Các bước Agent thực hiện

1. **Đọc cấu hình mẫu**: Lấy JSON từ `CLAUDE-SETTING.md` hoặc nguồn được chỉ định (user cung cấp trực tiếp trong chat cũng được).
2. **Tạo thư mục**: Nếu `%USERPROFILE%\.claude` chưa tồn tại thì tạo mới.
3. **Ghi file**: Ghi nội dung JSON hợp lệ vào `settings.json`.
4. **Kiểm tra**: Mở terminal mới, chạy `claude` và xác nhận API URL, model, permissions đã áp dụng.

> **Lưu ý bảo mật:** Không commit API key thật vào git. Thay placeholder `sk-xxxxxxxxxxxxxxxxxxxx` bằng key thật trên từng máy khách.

---

## 7. Checklist cài đặt nhanh (Windows)

Agent thực hiện tuần tự:

```
[ ] 1. Cài Node.js LTS          → winget install OpenJS.NodeJS.LTS
[ ] 2. Cài Git for Windows      → winget install Git.Git
[ ] 3. Đặt execution policy     → Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
[ ] 4. Mở terminal mới
[ ] 5. Cài Claude Code          → npm install -g @anthropic-ai/claude-code@2.1.131
[ ] 6. Xác minh                 → claude --version  (kỳ vọng: 2.1.131)
[ ] 7. Ghi settings.json        → %USERPROFILE%\.claude\settings.json
[ ] 8. Thay API key thật        → ANTHROPIC_API_KEY trong settings.json
[ ] 9. Chạy thử                 → claude
```
