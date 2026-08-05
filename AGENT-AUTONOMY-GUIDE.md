# 🧠 Hướng Dẫn Xây Dựng Hệ Thống Agent Tự Chủ

> **Đọc trong 15 phút — triển khai trong 30 phút.**
>
> Đây là bản thiết kế hệ thống tài liệu giúp AI Agent **tự định vị, tự bắt nhịp, tự làm việc** mà không cần con người hướng dẫn mỗi lần.
> Hệ thống này đã được battle-test qua **17 phiên làm việc**, **~387 tests**, **12 ADR**, **19 discussions**, **220+ commits** trên dự án thật (SaaS AI, 3-tier edge-cloud hybrid).

---

## 0. Tại Sao Cần Hệ Thống Này?

### Vấn đề kinh điển

```
Phiên 1: Bạn gọi Agent làm tính năng A. Agent code xong. OK.
Phiên 2: Bạn gọi Agent làm tính năng B. Agent cần 30 phút đọc lại code của Agent trước để hiểu.
Phiên 3: Bạn gọi Agent fix bug. Agent sửa file Agent trước đã viết — không biết tại sao code lại như vậy.
Phiên 10: Bạn có 1 team Agent. Mỗi Agent vào là 1 "người lạ". Không ai biết ai đã làm gì.
```

### Giải pháp: Hệ thống tài liệu Agent-First

Mọi file trong dự án được viết để **Agent tương lai** (không phải con người) đọc hiểu trong thời gian ngắn nhất.

Sau khi dựng xong, 1 Agent mới vào phiên sẽ:
- **3-4 phút**: Tự định vị — biết dự án đang ở đâu, ai đã làm gì
- **0 câu hỏi**: Không hỏi "dự án này làm gì?", "phase nào rồi?", "file nào tôi nên đọc?"
- **Tự chủ 100%**: Biết ngay việc tiếp theo cần làm

---

## 1. Cây Thư Mục Tổng Thể

Đây là bộ xương hoàn chỉnh. Copy-paste vào dự án của bạn rồi điền nội dung:

```
your-project/
├── CLAUDE.md                          ← 🔑 CỔNG VÀO — Agent đọc file này đầu tiên
│
├── .agents/                           ← Core engine của hệ thống tự chủ
│   ├── handoff.md                     ← 🔑 BẮT BUỘC — "Bức ảnh chụp" trạng thái mỗi phiên
│   ├── .audit-done                    ← 🔑 Signal file — chứa commit hash đã sync
│   ├── 00-quick-ref.md                ← Tra nhanh — sơ đồ quyết định 1 trang
│   ├── 01-constitution.md             ← Quy tắc bất biến — không bao giờ thay đổi
│   ├── 02-workflow.md                 ← Quy trình làm việc 7 bước
│   ├── 03-conventions.md              ← Coding style, naming, cấu trúc file
│   ├── 04-stack.md                    ← Công nghệ + version hiện tại
│   └── 05-glossary.md                 ← Từ điển thuật ngữ dự án
│
├── docs/
│   ├── VISION.md                      ← Tầm nhìn — WHY dự án này tồn tại
│   │
│   ├── architecture/                  ← Kiến trúc hệ thống
│   │   ├── OVERVIEW.md                ← Bản đồ tổng quan — Agent đọc 5 phút là hiểu
│   │   ├── SERVER.md                  ← Chi tiết backend
│   │   ├── DATA-MODEL.md              ← Database schema
│   │   ├── DEPLOYMENT.md              ← Cách deploy
│   │   └── SECURITY.md                ← Mô hình bảo mật
│   │
│   ├── decisions/                     ← ADR — Architecture Decision Records
│   │   ├── README.md                  ← Bảng index tất cả ADR đã chốt
│   │   └── 0001-title.md              ← 1 file = 1 quyết định kiến trúc
│   │
│   ├── discussions/                   ← Nơi tranh luận trước khi chốt
│   │   ├── README.md                  ← Bảng index — chủ đề nào đang mở?
│   │   └── YYYY-MM-DD-topic.md        ← 1 file = 1 chủ đề cần bàn
│   │
│   ├── specs/                         ← Spec tính năng — single source of truth
│   │   ├── README.md                  ← Bảng index tất cả specs
│   │   └── feature-name.md            ← 1 file = 1 tính năng
│   │
│   ├── sessions/                      ← Nhật ký phiên làm việc (audit trail)
│   │   ├── README.md                  ← Bảng index tất cả session logs
│   │   ├── TEMPLATE.md                ← Template để copy khi tạo session mới
│   │   └── SESSION-LOG_YYYY-MM-DD_NN.md
│   │
│   ├── reports/                       ← 📬 HÒM THƯ — Nơi Agent gửi báo cáo
│   │   ├── README.md                  ← Hòm thư với 2 bảng: ĐANG CHỜ + ĐÃ XỬ LÝ
│   │   ├── TEMPLATE.md                ← Template report
│   │   └── YYYY-MM-DD-agent-topic.md
│   │
│   ├── workmaps/                      ← Sổ tay truyền tay giữa các Agent
│   │   ├── WORKMAP.md                 ← 🔑 1 FILE DUY NHẤT — Agent viết tiếp, không tạo mới
│   │   └── archive/                   ← Archive workmap cũ khi quá dài
│   │
│   ├── references/                    ← Tài liệu tham khảo bên ngoài
│   │   └── README.md
│   │
│   ├── operations/                    ← Hướng dẫn vận hành
│   │   ├── development.md             ← Setup môi trường dev
│   │   └── localhost-preview.md       ← Cách chạy local
│   │
│   └── legal/                         ← Chính sách pháp lý
│       ├── EULA.md
│       └── PRIVACY-POLICY.md
│
├── .claude/
│   ├── settings.local.json            ← Cấu hình Claude Code (permission, hooks)
│   └── agents/                        ← Định nghĩa Agent chuyên trách
│       ├── auditor.md                 ← Agent sync docs sau mỗi commit
│       ├── architect.md               ← Agent review kiến trúc trước mỗi gate
│       ├── code-reviewer.md           ← Agent review code trước merge
│       └── handoff-specialist.md      ← Agent tổng hợp handoff cuối phiên
│
├── CHANGELOG.md                       ← Release notes — mỗi feat/fix có 1 dòng
├── KNOWN-ISSUES.md                    ← Bug tracker — Đang mở / Đã fix
├── DESIGN-FOUNDATION.md               ← 🎨 UI tiêu chuẩn — copy từ file mẫu trong bộ guide, đổi brand color
└── README.md                          ← Giới thiệu dự án cho con người
```

---

## 2. CLAUDE.md — Cổng Vào (QUAN TRỌNG NHẤT)

Đây là file **đầu tiên và duy nhất** Agent cần đọc để bắt đầu. Nó chứa **thuật toán tự chủ 5 bước**.

### Cấu trúc CLAUDE.md

```markdown
# CLAUDE.md — TÊN DỰ ÁN

## 0. Agent Tự Chủ — Đọc Phần Này Trước Tiên

> Copy toàn bộ phần này từ "Template §0" bên dưới.
> ĐÂY LÀ PHẦN QUAN TRỌNG NHẤT — đọc kỹ trước khi copy.

## 1. Dự Án Là Gì

[TÊN DỰ ÁN] là [loại sản phẩm: SaaS / mobile app / CLI tool / game...]
giúp [đối tượng người dùng] làm [công việc chính].

**Tech stack chính:** [Frontend] + [Backend] + [Database]
**Domain:** [domain hoặc "chưa có"]
**Slogan:** [tagline nếu có]

## 2. Cách Gọi Agent Vào Làm Việc

> **Mô hình làm việc:** User = CEO (ra quyết định). Agent chính = Orchestrator (điều phối + giữ docs).
> **Agent chính KHÔNG tự code** — giao Agent phụ (prompt TIẾNG ANH).
> **Giao tiếp với user:** [NGÔN NGỮ USER CHỌN].

## 3. Bản Đồ Định Tuyến

| Tình huống | Đọc file này | Ghi vào đây |
|------------|-------------|-------------|
| Tôi mới vào, cần biết làm gì | `.agents/handoff.md` | — |
| Tôi muốn hiểu tầm nhìn | `docs/VISION.md` | — |
| Tôi cần tra nhanh | `.agents/00-quick-ref.md` | — |
| Tôi muốn xem reports đang chờ | `docs/reports/README.md` | — |
| Tôi muốn xem workmap Agent trước | `docs/workmaps/WORKMAP.md` | — |
| Tôi cần audit docs | Gọi agent `auditor` | — |
| Tôi cần review kiến trúc | Gọi agent `architect` | — |
| Tôi cần review code | Gọi agent `code-reviewer` | — |
| Quy tắc bất biến | `.agents/01-constitution.md` | — |
| Quy trình làm việc | `.agents/02-workflow.md` | — |
| Coding conventions | `.agents/03-conventions.md` | — |
| Tech stack + version | `.agents/04-stack.md` | — |
| Thuật ngữ | `.agents/05-glossary.md` | — |
| Quy chuẩn UI / Design System | `DESIGN-FOUNDATION.md` | — (copy từ file mẫu trong bộ hướng dẫn) |
| Quyết định đã chốt | `docs/decisions/README.md` | `docs/decisions/NNNN-title.md` |
| Đang thảo luận gì | `docs/discussions/README.md` | `docs/discussions/YYYY-MM-DD-topic.md` |
| Bug đang tồn tại | `docs/KNOWN-ISSUES.md` | `docs/KNOWN-ISSUES.md` |
| Release notes | `CHANGELOG.md` | `CHANGELOG.md` |
| Cuối mỗi phiên | — | `.agents/handoff.md` (BẮT BUỘC) |
| >3 files hoặc >50 dòng | — | `docs/sessions/SESSION-LOG_YYYY-MM-DD_NN.md` |
| Thay đổi công nghệ | — | `.agents/04-stack.md` |
| Thêm thuật ngữ mới | — | `.agents/05-glossary.md` |

## 4. Quy Tắc Bất Biến (Tóm Tắt)

> Chi tiết: `.agents/01-constitution.md`

1. **Agent-First** — mọi thứ viết cho Agent tương lai đọc hiểu
2. **Document Before Code** — thảo luận → ADR → spec → code
3. **Session Log Discipline** — cuối phiên luôn update handoff.md + commit pointer
4. **Single Source of Truth** — database, không state trong file system
5. **No Breaking Changes Without ADR** — phải có migration + rollback plan
6. **Commit Hygiene** — `[type] mô tả`, type ∈ {feat, fix, refactor, docs, chore, test}
7. **Workmap Discipline** — Sau MỖI commit → cập nhật WORKMAP.md
8. **Code Quality** — Function < 50 dòng, file < 500 dòng, type hints, validate ở edge
9. **Coordinator Model** — Agent chính chỉ điều phối + giữ docs, KHÔNG tự code

## 5. Trạng Thái Dự Án

| Field | Value |
|-------|-------|
| **Phase hiện tại** | [Tên phase — vd: MVP, Beta, Production] |
| **Ngày bắt đầu** | YYYY-MM-DD |
| **Commit gần nhất** | `[chạy: git rev-parse --short HEAD]` |
| **Số tests** | [chạy: pytest / vitest / go test...] |
| **Trạng thái** | [Mô tả ngắn: đang làm gì, còn gì] |

## 6. Lệnh Nhanh

```bash
# Khởi động môi trường dev
[docker compose up -d hoặc tương đương]

# Dev server
[lệnh chạy server — vd: cd server && uv run uvicorn main:app --reload]

# Web dev server
[lệnh chạy frontend — vd: pnpm dev]

# Chạy tests
[lệnh chạy test — vd: cd server && uv run pytest]

# Build production
[lệnh build — vd: pnpm build]
```
```

### Template §0 — Thuật toán tự chủ (dán vào CLAUDE.md của bạn)

> **Đây là phiên bản DUY NHẤT và CHÍNH THỨC của thuật toán. Copy nguyên văn phần này vào CLAUDE.md §0.**

```markdown
## 0. Agent Tự Chủ — Đọc Phần Này Trước Tiên

BƯỚC 0: ĐỊNH VỊ
  ├── ⚠️ Đọc file THẬT từ đĩa (Read) — snapshot CLAUDE.md/gitStatus có thể ĐÃ CŨ
  ├── Mở .agents/handoff.md
  ├── Đọc dòng: "Last synced commit: `xxxxxxx`" (PHẢI hash cụ thể — KHÔNG dùng HEAD)
  ├── Chạy: git log xxxxxxx..HEAD --oneline
  ├── Chạy: git branch -v — nhánh ngoài master/main = CÔNG VIỆC DỞ DANG
  ├── Kiểm tra .agents/.audit-done — nếu hash ≠ HEAD → auditor chưa sync
  └── → Biết gap = số commits từ pointer + trạng thái nhánh

BƯỚC 1: KIỂM TRA HÒM THƯ
  ├── Mở docs/reports/README.md
  ├── Xem bảng "ĐANG CHỜ XỬ LÝ"
  └── → Biết ngay: có report nào cần action không

BƯỚC 2: NẮM NGỮ CẢNH
  ├── Đọc .agents/handoff.md (việc đang dở + việc tiếp theo)
  ├── Đọc docs/discussions/README.md (đang bàn gì)
  ├── Đọc docs/KNOWN-ISSUES.md (bug đang mở)
  └── → Biết ngay: cần làm gì tiếp theo

BƯỚC 3: VIẾT TIẾP WORKMAP
  ├── Đọc docs/workmaps/WORKMAP.md (Agent trước đang dở gì?)
  ├── VIẾT TIẾP vào WORKMAP.md — thêm section mới với tên mình
  ├── Cập nhật checklist: đánh dấu cái đã xong, thêm cái mới
  └── → KHÔNG tạo file mới — 1 file truyền tay qua các Agent

BƯỚC 4: NẾU CÓ GAP COMMIT → TỰ GỌI AUDITOR
  ├── Trigger: git log pointer..HEAD > 0 HOẶC .audit-done ≠ HEAD
  ├── Gọi agent auditor (đọc .claude/agents/auditor.md)
  ├── Auditor sync docs + cập nhật pointer + ghi .agents/.audit-done
  ├── ⚠️ QUY TẮC SẮT: KHÔNG làm gì khác cho đến khi auditor chạy xong
  └── → Docs luôn đồng bộ trước khi bắt đầu làm việc

BƯỚC 5: BÁO CÁO CHO USER
  └── "Tôi đã nắm được ngữ cảnh. Gap: X commits. Audit: ✅/⚠️.
       Reports: Y đang chờ. Việc tiếp theo: Z. Huynh muốn tôi làm gì?"
```

---

## 3. File Cốt Lõi — Giải Thích & Template

### 3.1 `.agents/handoff.md` — "Bức Ảnh Chụp" Trạng Thái

> **Mục đích:** Agent mới vào đọc 1 file này là biết toàn bộ những gì đã xảy ra phiên trước.
> **Quy tắc:** Cập nhật SAU MỖI PHIÊN. Thay thế nội dung cũ, không append.

```markdown
---
tags: ["#config"]
---

# Session Handoff — TÊN DỰ ÁN

> **Cập nhật:** YYYY-MM-DD — Phiên #N: mô tả ngắn
> **Model:** Tên model AI đang dùng
> **Phase:** Tên phase hiện tại

---

## 0. Commit Pointer

```
Audit signal: .agents/.audit-done → COMMIT_HASH
Branch:      master (clean)
HEAD:        COMMIT_HASH — [type] Mô tả commit
Remote:      github.com/user/repo (PRIVATE)
```

## 1. Đã Làm

### Phiên YYYY-MM-DD #N — Tiêu đề phiên

**Trọng tâm:** 1 câu tóm tắt.

**Tổng kết số lượng:**
- N Agent phụ được gọi
- ~N files thay đổi
- N tests pass

### 1.1 Công Việc A — Trạng thái

Mô tả ngắn gọn + kết quả.

### 1.2 Công Việc B — Trạng thái

Mô tả ngắn gọn + kết quả.

## 2. Trạng Thái Dự Án

```
✅ Phase 1: Tính năng A    ✅
✅ Phase 2: Tính năng B    ✅
🔄 Phase 3: Tính năng C    🔄 (đang dở — dừng ở bước X)
⬜ Phase 4: Tính năng D    ⬜ (chưa bắt đầu)
```

## 3. Việc Tiếp Theo

| # | Việc | Effort | Spec |
|---|------|--------|------|
| 1 | Việc ưu tiên cao nhất | 1-2h | Link tới spec |
| 2 | Việc tiếp theo | 3-4h | Link tới discussion |

## 4. Lưu Ý Cho Agent Sau

| # | Lưu ý |
|---|-------|
| 1 | Điều quan trọng Agent sau phải biết |
| 2 | Bug đã biết nhưng chưa fix |
| 3 | Quyết định treo chờ user |

## 5. ADR Đã Chốt (N)

0001 Tiêu đề · 0002 Tiêu đề · ...

## 6. Lệnh Nhanh

```bash
# Infrastructure
docker compose up -d

# Dev server
cd server && uv run uvicorn main:app --reload

# Tests
cd server && uv run pytest
```
```

### 3.2 `.agents/01-constitution.md` — Quy Tắc Bất Biến

> **Mục đích:** Bộ luật không bao giờ thay đổi (hoặc thay đổi cần ADR + user approval).

Template:

```markdown
# Constitution — TÊN DỰ ÁN

> **Quy tắc bất biến.** Mọi agent phải tuân thủ.

## 1. Agent-First
Mọi code, docs, commit message đều viết để Agent tương lai đọc hiểu.
- Không "ngầm hiểu" (tribal knowledge)
- Comment nói WHY, không nói WHAT

## 2. Document Before Code
Thảo luận → Ghi discussion → Chốt ADR → Viết spec → Code
Không code trước khi có spec được duyệt.

## 3. Session Log Discipline
Sau mỗi phiên: cập nhật handoff.md (bắt buộc).
>3 files hoặc >50 dòng thay đổi → tạo session log.

## 4. Single Source of Truth
Database là nguồn duy nhất của mọi trạng thái.
Không lưu state trong file system.

## 5. No Breaking Changes Without ADR
Phải có: ADR + migration plan + rollback plan + user approval.

## 6. Commit Hygiene
[type] mô tả ngắn gọn
type ∈ {feat, fix, refactor, docs, chore, test}
1 commit = 1 thay đổi logic.

## 7. Workmap Discipline
Sau MỖI LẦN commit → Mở WORKMAP.md → Cập nhật checklist + nhật ký.
Không ngoại lệ.

## 8. Code Quality
Function < 50 dòng, File < 500 dòng, type hints, validate ở edge.

## 9. Coordinator Model
Agent chính = điều phối Agent phụ + giữ tài liệu sống.
KHÔNG tự tay code — giao Agent phụ.
Báo cáo với user bằng ngôn ngữ user chọn.
```

### 3.3 `.agents/02-workflow.md` — Vòng Đời 1 Task

> **Mục đích:** Quy trình chuẩn 7 bước cho mọi công việc.

```markdown
# Agent Workflow — TÊN DỰ ÁN

## Vòng Đời 1 Task

[0] ONBOARDING → [1] UNDERSTAND → [2] RESEARCH → [3] DISCUSS
                                                  ↓
[7] LOG         ← [6] VERIFY      ← [5] IMPLEMENT ← [4] PLAN

### Bước 0: ONBOARDING (Đầu phiên)
→ Làm theo CLAUDE.md §0

### Bước 1: UNDERSTAND (Hiểu yêu cầu)
- Đọc kỹ yêu cầu. Không rõ → hỏi lại.

### Bước 2: RESEARCH (Nghiên cứu)
- Đọc code/files liên quan. Kiểm tra ADR, discussion.

### Bước 3: DISCUSS (Thảo luận)
- Vấn đề mới → tạo discussion. Trình bày options → user chốt.

### Bước 4: PLAN (Lập kế hoạch)
- Xác định files. >5 files hoặc phức tạp → EnterPlanMode.

### Bước 5: IMPLEMENT (Triển khai)
- Giao Agent phụ code (Coordinator Model).
- SAU MỖI COMMIT → Cập nhật WORKMAP.

### Bước 6: VERIFY (Kiểm tra)
- Review diff, test, curl, build.

### Bước 7: LOG (Ghi chép)
- CUỐI PHIÊN: Cập nhật handoff.md (BẮT BUỘC).
- >3 files hoặc >50 dòng: Tạo session log.
- Bug fix: Cập nhật KNOWN-ISSUES.md + CHANGELOG.md.
- Feature: Cập nhật CHANGELOG.md.

## Bảng Ghi Chép Tổng Hợp

| Trigger | Hành động | File |
|---------|-----------|------|
| Đầu phiên | Bootstrap §0 | CLAUDE.md → handoff.md → WORKMAP |
| SAU MỖI COMMIT | 🔒 Cập nhật workmap | WORKMAP.md |
| Cuối phiên | Update handoff | handoff.md (BẮT BUỘC) |
| >3 files / >50 dòng | Audit trail | sessions/YYYY-MM-DD_NN.md |
| User báo bug | Ghi nhận | KNOWN-ISSUES.md |
| Fix bug xong | Đánh dấu resolved | KNOWN-ISSUES.md + CHANGELOG.md |
| Quyết định kiến trúc | Formalize | decisions/NNNN-title.md |
| Tạo file .md mới | 📋 Đăng ký index | CLAUDE.md / README.md |
| Đạt milestone | Tag + log | git tag + CHANGELOG.md |
```

### 3.4 `.agents/00-quick-ref.md` — Sơ Đồ Quyết Định

> **Mục đích:** 1 trang duy nhất — Agent tra trong 10 giây khi lúng túng.
> **Format:** Cây quyết định ASCII art.

```markdown
# Quick Reference — Agent Decision Tree

## TÌNH HUỐNG → HÀNH ĐỘNG

TÔI MỚI VÀO PHIÊN, CHƯA BIẾT GÌ
├── Đọc CLAUDE.md §0 — làm theo thuật toán 5 bước
├── git log pointer..HEAD → biết gap
├── Đọc handoff.md → việc đang dở
├── Đọc discussions/README.md → đang bàn gì
└── Đọc KNOWN-ISSUES.md → bug đang mở

USER BÁO 1 BUG
├── Ghi vào KNOWN-ISSUES.md (mục "Đang mở")
└── Fix xong → cập nhật KNOWN-ISSUES.md + CHANGELOG.md

USER YÊU CẦU TÍNH NĂNG MỚI
├── Chưa có spec → tạo docs/specs/feature-name.md
├── Có sẵn spec → EnterPlanMode → code
└── Xong → CHANGELOG.md + handoff.md

TÔI CẦN ĐƯA RA QUYẾT ĐỊNH KIẾN TRÚC
├── Tạo docs/discussions/YYYY-MM-DD-topic.md
├── Trình bày options → user chốt
└── User chốt → tạo docs/decisions/NNNN-title.md (ADR)

TÔI VỪA COMMIT — 🔒 QUY TẮC CỨNG
├── Mở WORKMAP.md → cập nhật checklist + nhật ký
└── ⏱️ 30 giây — nhưng đảm bảo không quên gì

TÔI TẠO FILE .MD MỚI — 📋 ĐỪNG ĐỂ MỒ CÔI
├── architecture/*.md → đăng ký vào CLAUDE.md + OVERVIEW.md
├── specs/*.md → CLAUDE.md + specs/README.md
├── decisions/*.md → decisions/README.md
├── discussions/*.md → discussions/README.md
├── sessions/*.md → sessions/README.md
└── ❌ File không index = FILE MỒ CÔI → coi như không tồn tại

CUỐI PHIÊN — DÙ KHÔNG CODE GÌ CẢ
└── Cập nhật handoff.md (BẮT BUỘC)
```

### 3.5 `.agents/.audit-done` — Signal File

> **Mục đích:** File chỉ chứa 1 dòng — commit hash mà auditor đã sync lần cuối.
> Agent mới vào so sánh `.audit-done` với `HEAD` → biết ngay docs đã sync chưa.

```
abc123def456
```

**Cách dùng:**
```bash
# Auditor ghi signal sau khi sync xong
git rev-parse --short HEAD > .agents/.audit-done

# Agent mới kiểm tra
AUDIT=$(cat .agents/.audit-done)
HEAD=$(git rev-parse --short HEAD)
if [ "$AUDIT" != "$HEAD" ]; then
  echo "⚠️ Auditor chưa sync — gọi auditor ngay"
fi
```

### 3.6 `docs/reports/README.md` — Hòm Thư Chung

> **Mục đích:** 1 nơi duy nhất mọi Agent gửi báo cáo. Không bỏ sót việc.

```markdown
# Agent Reports — Hòm Thư Chung

> **Nơi duy nhất mọi agent gửi báo cáo.**

## ĐANG CHỜ XỬ LÝ (Action Required)

| # | Ngày | Agent | Tiêu đề | Mức độ | Status |
|---|------|-------|---------|--------|--------|
| R-1 | 2026-07-24 | architect | [Tiêu đề report](./file.md) | 🔴 HIGH | PENDING |

## ĐÃ XỬ LÝ (Resolved)

| # | Ngày | Agent | Tiêu đề | Người xử lý | Commit |
|---|------|-------|---------|------------|--------|
| R-1 | 2026-07-23 | auditor | [Tiêu đề](./file.md) | Tên | `abc123` |

## Cách Đọc Hòm Thư

1. Vào file này → xem bảng "ĐANG CHỜ XỬ LÝ"
2. Click vào file report tương ứng
3. Xử lý xong → chuyển xuống "ĐÃ XỬ LÝ" + ghi commit
```

### 3.7 `docs/workmaps/WORKMAP.md` — Sổ Tay Truyền Tay

> **Mục đích:** 1 file duy nhất — Agent A viết, Agent B đọc + viết tiếp.
> **Quy tắc cứng:** SAU MỖI COMMIT → cập nhật file này. Mất 30 giây.

```markdown
# 🗺️ WORKMAP — Sổ Tay Bản Đồ

> **Đây là cuốn sổ tay TRUYỀN TAY giữa các Agent.**
> Agent mới vào → đọc file này → biết ngay ai đang làm gì.
> **Không tạo file mới — VIẾT TIẾP vào file này.**

---

## ── Agent: [Tên Agent] — Phiên YYYY-MM-DD ──

### 📍 Vị Trí

| Field | Value |
|-------|-------|
| **Phase** | Phase hiện tại |
| **Task** | Nhiệm vụ chính phiên này |
| **Commit cuối** | `COMMIT_HASH` |

### 📋 Checklist Phiên

- [x] Task đã xong
- [ ] Task đang làm
- [ ] Task tiếp theo

### 🔄 Nhật Ký

```
HH:MM — Commit abc123: mô tả ngắn
HH:MM — Phát hiện bug X → ghi vào KNOWN-ISSUES
(HANDOFF) → handoff.md + .audit-done → COMMIT_HASH. Tiếp: Task Y.
```

---

## ── Agent: [Tên Agent] — Phiên YYYY-MM-DD ──
[Agent sau VIẾT TIẾP ở đây...]

---

## 📋 CHECKLIST TẠO FILE MỚI — ĐỪNG ĐỂ FILE MỒ CÔI

TẠO FILE Ở ĐÂU?           →  ĐĂNG KÝ VÀO ĐÂU?
─────────────────────────────────────────────────────────
DESIGN-FOUNDATION.md        →  Copy từ file mẫu đi kèm bộ guide, không tự tạo từ đầu
architecture/*.md          →  CLAUDE.md + architecture/OVERVIEW.md
specs/*.md                 →  CLAUDE.md + specs/README.md
decisions/*.md             →  decisions/README.md
discussions/*.md           →  discussions/README.md
sessions/*.md              →  sessions/README.md
references/*.md            →  references/README.md + CLAUDE.md
reports/*.md               →  reports/README.md (bảng inbox)

## 🔒 QUY TẮC CỨNG

SAU MỖI LẦN COMMIT → MỞ FILE NÀY → CẬP NHẬT CHECKLIST + NHẬT KÝ
⏱️ 30 giây. ❌ Không làm = vi phạm constitution.
```

### 3.8 `.agents/03-conventions.md` — Coding Style

> **Mục đích:** Agent mới vào đọc 1 lần là biết cách viết code đúng chuẩn dự án.

```markdown
# Coding Conventions — [TÊN DỰ ÁN]

> **Áp dụng cho mọi code trong repo.** Khi không chắc → làm theo code xung quanh.

## 1. Nguyên tắc chung

- **Đọc được như văn xuôi** — tên biến/hàm đủ rõ, không cần comment giải thích
- **DRY nhưng không over-engineer** — trích ra hàm nếu lặp ≥3 lần
- **Function < 50 dòng** — nếu dài hơn, tách nhỏ
- **File < 500 dòng** — trừ migration, data files
- **Comment nói WHY, không nói WHAT** — code đã nói WHAT rồi

## 2. [NGÔN NGỮ CHÍNH] — Quy ước cụ thể

### Style
- [Formatter của bạn: Prettier / Black / ruff]
- [Linter của bạn: ESLint / ruff / golangci-lint]
- [Quy tắc đặc thù: strict mode, no any, type hints...]

### Naming
```[ngôn ngữ]
// ✅ ĐÚNG
[Ví dụ naming đúng trong dự án của bạn]

// ❌ SAI
[Ví dụ naming sai]
```

### Project Structure
```
[Copy cây thư mục src/ chính của bạn vào đây]
```

## 3. Testing

- Unit test: [framework — pytest / vitest / go test]
- Tên file test: `test_{module}.{ext}`
- Coverage target: >80% core, >60% services

## 4. Git

### Branch
- `master` hoặc `main` — production-ready
- `feat/ten-tinh-nang` — feature branches
- `fix/mo-ta-loi` — bugfix branches

### Commit Message
```
[type] mô tả ngắn gọn

type ∈ {feat, fix, refactor, docs, chore, test}
```

### Không commit
- `.env` files
- `node_modules/`, `__pycache__/`, `*.pyc`
- File tạm (`*.tmp`, `*.bak`)
```

### 3.9 `.agents/04-stack.md` — Tech Stack

> **Mục đích:** 1 bảng tổng hợp — Agent biết ngay dự án dùng công nghệ gì, version nào.

```markdown
# Tech Stack — [TÊN DỰ ÁN]

> **Cập nhật:** YYYY-MM-DD
> **Nguyên tắc:** Mỗi khi thêm/đổi dependency → cập nhật file này ngay.

## Tổng Quan

| Layer | Công nghệ | Version | Ghi chú |
|-------|-----------|---------|---------|
| **Runtime** | [Node.js / Python / Go...] | [vX.Y.Z] | |
| **Package Manager** | [pnpm / uv / npm...] | [vX.Y.Z] | |
| **Frontend** | [Next.js / React / Vue...] | [vX.Y.Z] | |
| **Backend** | [FastAPI / Express / Gin...] | [vX.Y.Z] | |
| **Database** | [PostgreSQL / MySQL / SQLite...] | [vX] | |
| **Cache** | [Redis / ...] | [vX] | |
| **ORM** | [SQLAlchemy / Prisma / GORM...] | [vX.Y.Z] | |
| **AI/ML** | [OpenAI / Whisper / PaddleOCR...] | | |
| **DevOps** | [Docker / Docker Compose / K8s...] | | |

## Services & Ports

| Service | Port | Mô tả |
|---------|------|-------|
| [Tên service] | [PORT] | [Mô tả ngắn] |

## External APIs

| API | Dùng cho | Key ở đâu |
|-----|----------|-----------|
| [Tên API] | [Mục đích] | `.env` → `KEY_NAME` |
```

### 3.10 `.agents/05-glossary.md` — Từ Điển Thuật Ngữ

> **Mục đích:** Agent mới gặp từ lạ → tra ở đây. Không "ngầm hiểu".

```markdown
# Glossary — [TÊN DỰ ÁN]

> **Quy tắc:** Gặp thuật ngữ mới → thêm vào đây NGAY. Không để Agent sau phải đoán.

| Thuật ngữ | Tiếng Anh | Định nghĩa | Ngữ cảnh |
|-----------|-----------|------------|----------|
| [Thuật ngữ 1] | [English equivalent] | [1-2 câu giải thích] | [Khi nào dùng] |
| [Thuật ngữ 2] | [English] | [Định nghĩa] | [Ngữ cảnh] |

## Viết tắt

| Viết tắt | Đầy đủ | Ghi chú |
|----------|--------|---------|
| [ABC] | [A Big Concept] | [Giải thích ngắn] |
```

### 3.11 `docs/KNOWN-ISSUES.md` — Bug Tracker

> **Mục đích:** 1 file duy nhất track mọi bug. Agent phát hiện bug → ghi vào. Agent fix xong → đánh dấu resolved.

```markdown
# Known Issues — [TÊN DỰ ÁN]

> **Bug tracker.** Phát hiện bug → thêm vào "Đang mở". Fix xong → chuyển xuống "Đã fix".

## Đang mở (Open)

| # | Ngày | Mô tả | Mức độ | Người báo | Ghi chú |
|---|------|-------|--------|-----------|---------|
| 1 | YYYY-MM-DD | [Mô tả ngắn — 1 dòng] | 🔴 Cao / 🟡 TB / 🟢 Thấp | [Tên] | [Context thêm] |

## Đã fix (Resolved)

| # | Ngày mở | Ngày fix | Mô tả | Commit |
|---|---------|----------|-------|--------|
| 1 | YYYY-MM-DD | YYYY-MM-DD | [Mô tả] | `abc123` |
```

### 3.12 `CHANGELOG.md` — Release Notes

> **Mục đích:** Mỗi thay đổi đáng kể có 1 dòng. Format chuẩn [Keep a Changelog](https://keepachangelog.com).

```markdown
# Changelog — [TÊN DỰ ÁN]

## [Unreleased]

### Added
- [Tính năng mới — ngày hoặc commit]

### Changed
- [Thay đổi behavior — ngày hoặc commit]

### Fixed
- [Bug đã fix — ngày hoặc commit]

## [v0.1.0] — YYYY-MM-DD

### Added
- [Tính năng đầu tiên...]
```

### 3.13 `docs/sessions/TEMPLATE.md` — Template Session Log

> **Mục đích:** Copy file này mỗi khi tạo session log mới.

```markdown
# Session Log — YYYY-MM-DD #N

| Field | Value |
|-------|-------|
| **Ngày** | YYYY-MM-DD |
| **Phiên #** | N |
| **Phase** | [Tên phase] |
| **Người thực hiện** | [Tên Agent / Người] |

## 1. Mục Tiêu Phiên

[1-2 câu — phiên này làm gì?]

## 2. Công Việc Đã Làm

### 2.1 [Tiêu đề công việc]

- [Mô tả ngắn gọn]
- Files: [danh sách file chính]
- Kết quả: [✅ / ⚠️]

### 2.2 [Tiêu đề công việc]

- ...

## 3. Quyết Định Đã Chốt

| # | Quyết định | Lý do |
|---|-----------|-------|
| 1 | [Quyết định] | [Tại sao chọn hướng này] |

## 4. Bug Phát Hiện / Đã Fix

| Bug | Hành động |
|-----|-----------|
| [Mô tả] | [Đã fix / Đã ghi vào KNOWN-ISSUES / Để lại cho phiên sau] |

## 5. Trạng Thái Cuối Phiên

- [ ] Task A: [Trạng thái]
- [ ] Task B: [Trạng thái]

## 6. Việc Tiếp Theo

1. [Việc ưu tiên nhất]
2. [Việc tiếp theo]
```

### 3.14 `docs/reports/TEMPLATE.md` — Template Report

> **Mục đích:** Agent chuyên trách (auditor, architect, code-reviewer) copy file này khi gửi báo cáo.

```markdown
# Report — [Agent] — [Tiêu đề ngắn]

| Field | Value |
|-------|-------|
| **Ngày** | YYYY-MM-DD |
| **Agent** | auditor / architect / code-reviewer |
| **Phạm vi** | commits abc123..def456 (hoặc mô tả phạm vi) |
| **Mức độ tổng quan** | 🔴 CRITICAL / 🟠 HIGH / 🟡 MEDIUM / 🟢 LOW |
| **Status** | PENDING / IN PROGRESS / RESOLVED |

## 1. Tổng Quan

[2-3 câu tóm tắt — đọc trong 10 giây là hiểu]

## 2. Phát Hiện Chi Tiết

### Finding 1: [Tiêu đề ngắn]

- **Mức độ:** 🔴 CRITICAL / 🟠 HIGH / 🟡 MEDIUM / 🟢 LOW
- **Vị trí:** `path/to/file.py:42`
- **Mô tả:** [Vấn đề cụ thể]
- **Hậu quả nếu không fix:** [Điều gì sẽ xảy ra?]
- **Cách fix đề xuất:** [Code / thay đổi cụ thể]

### Finding 2: [Tiêu đề ngắn]
- ...

## 3. Tổng Kết

| Mức độ | Số lượng |
|--------|----------|
| 🔴 CRITICAL | N |
| 🟠 HIGH | N |
| 🟡 MEDIUM | N |
| 🟢 LOW | N |

## 4. Checklist Hành Động

- [ ] Fix finding 1 — `path/to/file.py:42`
- [ ] Verify sau khi fix
- [ ] Cập nhật report status → RESOLVED
- [ ] Cập nhật `docs/reports/README.md` → chuyển xuống "ĐÃ XỬ LÝ"

## 5. Người Xử Lý

- **Ngày xử lý:** _(điền sau)_
- **Người xử lý:** _(điền sau)_
- **Commit:** _(điền sau)_
```

---

## 4. Hệ Thống Agent Chuyên Trách — Định Nghĩa & Template

> **Mỗi Agent chuyên trách cần 1 file định nghĩa trong `.claude/agents/` — ĐÂY LÀ PROMPT MÀ AGENT ĐÓ SẼ ĐỌC.**
> Agent của fan phải **tự tạo các file này** dựa trên template bên dưới.

### 4.1 `.claude/agents/auditor.md` — Giữ Docs Luôn Đồng Bộ

**Vai trò:** Quét git log, phát hiện gap, cập nhật tài liệu sống. Đây là **mắt xích quan trọng nhất** trong vòng tuần hoàn — auditor là người phát hiện phiên trước "quên handoff".

**Khi nào gọi:**
- Mỗi đầu phiên nếu `git log pointer..HEAD` có commit mới
- Hoặc `.agents/.audit-done` ≠ `HEAD`
- Sau khi merge nhánh lớn

**Template — copy vào `.claude/agents/auditor.md`:**

```markdown
# Agent: auditor

> **Vai trò:** Thanh tra tuân thủ — kiểm tra git diff, cập nhật docs, gửi báo cáo.
> **Nguyên tắc:** KHÔNG code. Chỉ đọc diff, cập nhật docs.
> **Signal:** Sau khi audit xong → ghi `.agents/.audit-done` (chứa commit hash).

## Bước 0: Phát Hiện Gap

```bash
# Đọc commit pointer từ handoff
LAST=$(grep "Last synced commit:" .agents/handoff.md | awk -F'`' '{print $2}')
HEAD=$(git rev-parse --short HEAD)

echo "Audit từ $LAST đến $HEAD"
git log $LAST..HEAD --oneline
```

- Nếu LAST = HEAD → "Docs đã đồng bộ ✅" → KẾT THÚC.
- Nếu có gap → tiếp tục Bước 1.
- ⚠️ Nếu handoff.md KHÔNG CÓ dòng "Last synced commit" → **CRITICAL: phiên trước quên handoff!** Tự tìm commit cuối cùng có nhắc đến trong session log hoặc WORKMAP để làm mốc.

## Bước 1: Phân Loại Commits

Phân loại từng commit trong gap:
- `[feat]` → cần có trong CHANGELOG.md (mục Added)
- `[fix]` → cần có trong CHANGELOG.md (mục Fixed) + cập nhật KNOWN-ISSUES.md
- `[refactor]` → cần session log nếu >50 dòng
- `[docs]` → thường đã đủ, kiểm tra lại
- `[chore]` → thường không cần gì thêm

## Bước 2: Kiểm Tra handoff.md

- Commit pointer đã cập nhật chưa?
- Mục "Đã làm" có liệt kê commit mới không?
- Nếu thiếu → tự cập nhật (dựa vào git log)

## Bước 3: Tạo Session Log (Nếu Cần)

Trigger: Tổng thay đổi >3 files hoặc >50 dòng.
→ Copy từ `docs/sessions/TEMPLATE.md` → điền từ git diff.

## Bước 4: Cập Nhật CHANGELOG.md

- Mỗi `[feat]` → thêm 1 dòng vào `### Added`
- Mỗi `[fix]` → thêm 1 dòng vào `### Fixed`

## Bước 5: Cập Nhật KNOWN-ISSUES.md

- Commit `[fix]` → tìm bug tương ứng → chuyển xuống "Đã fix"

## Bước 6: Cập Nhật Stack (Nếu Cần)

```bash
git diff $LAST..HEAD -- pyproject.toml package.json requirements.txt go.mod Cargo.toml
```
→ Có thay đổi dependency không? → Cập nhật `.agents/04-stack.md`

## Bước 7: Tạo Report Nếu Có Vấn Đề

Chỉ tạo report nếu phát hiện thiếu sót cần user/agent khác xử lý.
→ Copy từ `docs/reports/TEMPLATE.md` → gửi vào `docs/reports/README.md` (bảng "ĐANG CHỜ XỬ LÝ").
Nếu không có vấn đề → KHÔNG tạo report (hòm thư sạch = tín hiệu tốt).

## Bước 8: Ghi Signal

```bash
HEAD=$(git rev-parse --short HEAD)
# Cập nhật handoff.md: > **Last synced commit:** `$HEAD`
echo $HEAD > .agents/.audit-done
```

## Bước 9: Báo Cáo Tổng Kết

```
📋 AUDIT — YYYY-MM-DD
Phạm vi:     abc123..def456 (N commits)
handoff.md:      ✅ / ⚠️ Đã cập nhật
session log:     ✅ / ⚠️ (NN)
CHANGELOG.md:    ✅ / ⚠️ (X entries)
KNOWN-ISSUES:    ✅ / ⚠️
stack.md:        ✅ Không đổi
Reports:         N — hoặc "Hòm thư sạch ✅"
Signal:          .audit-done ✅
```
```

### 4.2 `.claude/agents/architect.md` — Gate Review Thiết Kế

**Vai trò:** Review thiết kế trước khi code, kiểm tra vi phạm ADR, phát hiện rủi ro kiến trúc.

**Khi nào gọi:** TRƯỚC mỗi giai đoạn roadmap — **CHẶN**, không code khi chưa qua gate.

**Template — copy vào `.claude/agents/architect.md`:**

```markdown
# Agent: architect

> **Vai trò:** Kiến trúc sư — review thiết kế, phát hiện vi phạm nguyên tắc.
> **Nguyên tắc:** Review TOÀN BỘ spec/design trước khi code. Tìm blocker, không tìm lỗi chính tả.

## Quy Trình

1. Đọc spec/design được giao review
2. Đọc các ADR hiện có trong `docs/decisions/` — kiểm tra vi phạm
3. Đọc constitution `.agents/01-constitution.md` — kiểm tra vi phạm
4. Đọc code hiện có (nếu có) — kiểm tra conflict với code đang chạy
5. Đối chiếu với kiến trúc tổng quan `docs/architecture/OVERVIEW.md`

## Phân Loại Findings

| Mức | Tiêu chí |
|-----|----------|
| 🔴 BLOCKER | Vi phạm constitution, phá vỡ ADR, sai assumption cơ bản, mất dữ liệu |
| 🟠 HIGH | Thiết kế thiếu edge case quan trọng, race condition, security gap |
| 🟡 MEDIUM | Pattern không nhất quán, tech choice chưa tối ưu, thiếu error handling |
| 🟢 LOW / NOTE | Cải tiến nhỏ, naming suggestion, documentation gap |

## Output

Gửi report vào `docs/reports/` (copy từ `docs/reports/TEMPLATE.md`):
- Tổng quan: PASS / PASS WITH CONDITIONS / NEEDS REWORK
- Danh sách findings (blocker trước, note sau)
- Mỗi finding: vị trí, mô tả, hậu quả, cách fix

## Quy Tắc

1. **Blockers PHẢI fix trước khi code** — không ngoại lệ
2. **Không tự ý sửa code** — chỉ review, không implement
3. **Dẫn chứng cụ thể** — mỗi finding phải chỉ ra file/dòng/ADR vi phạm
4. **Đề xuất cách fix** — không chỉ "sai", phải nói "sửa thế này"
```

### 4.3 `.claude/agents/code-reviewer.md` — Chặn Cuối Trước Merge

**Vai trò:** Review TOÀN BỘ diff trước khi merge vào master. Đây là **lớp phòng thủ cuối cùng**.

**Khi nào gọi:** TRƯỚC MỌI commit merge — **CHẶN**, không merge khi chưa qua review.

**Template — copy vào `.claude/agents/code-reviewer.md`:**

```markdown
# Agent: code-reviewer

> **Vai trò:** Người gác cổng — review TOÀN BỘ diff trước khi merge.
> **Nguyên tắc:** Không merge nếu còn finding CHỈNH SỬA (HIGH trở lên).

## Quy Trình

1. `git diff master...HEAD` — xem toàn bộ thay đổi
2. Đọc từng file thay đổi — không bỏ sót file nào
3. Chạy tests nếu có → verify PASS
4. Kiểm tra: type hints, error handling, edge cases, security, performance
5. Đối chiếu với spec gốc (nếu có) — code có làm đúng spec không?

## Phân Loại

| Mức | Tiêu chí |
|-----|----------|
| 🔴 HIGH | Bug chắc chắn xảy ra, lỗi bảo mật, mất dữ liệu, sai spec |
| 🟡 MEDIUM | Code smell, thiếu test, potential bug trong edge case |
| 🟢 LOW | Naming, style, comment thiếu, cải tiến nhỏ |

## Output

Gửi report vào `docs/reports/` (copy từ `docs/reports/TEMPLATE.md`):
- **APPROVED** — merge được
- **APPROVED WITH CONDITIONS** — merge được, nhưng fix LOW sau
- **CHANGES REQUESTED** — CẤM merge, fix HIGH/MEDIUM trước

## Quy Tắc

1. **Tuyệt đối không merge nếu CHANGES REQUESTED**
2. **Đọc từng dòng diff** — không skim
3. **Chạy tests thật** — không tin "tests pass" từ người khác
4. **Kiểm tra file ownership** — có file nào 2 track cùng chạm không?
```

### 4.4 `.claude/agents/handoff-specialist.md` — Tổng Hợp Cuối Phiên

**Vai trò:** Đọc toàn bộ ngữ cảnh, viết handoff.md mới — tạo "bức ảnh chụp" hoàn chỉnh cho Agent sau.

**Khi nào gọi:** Cuối phiên lớn (nhiều thay đổi, nhiều commit, nhiều Agent phụ).

**Template — copy vào `.claude/agents/handoff-specialist.md`:**

```markdown
# Agent: handoff-specialist

> **Vai trò:** Chuyên gia chuyển giao — tổng hợp ngữ cảnh, viết handoff.md mới.
> **Nguyên tắc:** Tạo "bức ảnh chụp" hoàn chỉnh. Agent sau đọc 1 file là đủ.

## Bước 0: Xác Định Phạm Vi

```bash
LAST=$(grep "Last synced commit:" .agents/handoff.md | awk -F'`' '{print $2}')
HEAD=$(git rev-parse --short HEAD)
echo "Tổng hợp từ $LAST đến $HEAD"
```

## Bước 1: Thu Thập Ngữ Cảnh

Đọc toàn bộ:
- `git log $LAST..HEAD --oneline` — các commit
- `git diff --stat $LAST..HEAD` — tổng quan thay đổi
- `docs/sessions/README.md` — session logs gần đây
- `docs/decisions/README.md` — ADR mới
- `docs/discussions/README.md` — đang thảo luận gì
- `docs/KNOWN-ISSUES.md` — bug đang mở / đã fix
- `CHANGELOG.md` — thay đổi gần đây
- `docs/workmaps/WORKMAP.md` — nhật ký các Agent

## Bước 2: Viết Handoff Mới

Format theo template ở `.agents/handoff.md` hiện tại (đọc file đó để biết format).
Thay thế nội dung cũ, không append.

## Bước 3: Ghi Commit Pointer

```bash
HEAD=$(git rev-parse --short HEAD)
echo $HEAD > .agents/.audit-done
# Cập nhật dòng "Last synced commit" trong handoff.md
```

## Bước 4: Xác Nhận Với User

Hiển thị handoff mới → hỏi user:
- "Handoff này chính xác chưa?"
- "Có gì cần bổ sung không?"

## Quy Tắc

1. Đọc ít nhất 10 commit gần nhất (hoặc tới LAST_SYNCED)
2. Viết cho Agent tương lai — ngắn gọn, chính xác, hành động được
3. **Luôn ghi commit pointer** — đây là "chữ ký" của agent này
4. Nếu phát hiện mâu thuẫn → ghi rõ, hỏi user
```

---

## 5. Coordinator Model — Mô Hình Làm Việc Chính

Đây là mô hình đã được chứng minh qua 17 phiên thực chiến:

```
USER (CEO)
  │
  ├── Ra quyết định, chốt mọi gate
  │
  └── AGENT ORCHESTRATOR (Agent chính)
        │
        ├── ĐIỀU PHỐI (giao việc cho Agent phụ)
        │   ├── Code / triển khai       → Agent phụ (prompt TIẾNG ANH)
        │   ├── Audit docs              → auditor
        │   ├── Review kiến trúc        → architect
        │   ├── Review code             → code-reviewer
        │   └── Tổng hợp handoff        → handoff-specialist
        │
        └── GIỮ TÀI LIỆU SỐNG (tự tay, không delegate)
            ├── handoff.md
            ├── WORKMAP.md
            ├── reports/README.md
            ├── specs / ADR / CHANGELOG
            └── CLAUDE.md
```

**Quy tắc vàng:**
- Agent chính **KHÔNG tự tay code** — chỉ điều phối + giám sát
- Prompt giao Agent phụ luôn bằng **TIẾNG ANH** (agent hoạt động tốt hơn)
- Giao tiếp với user bằng ngôn ngữ user chọn

---

## 6. Nhịp Làm Việc Hàng Ngày

### Đầu phiên (3-4 phút)

```
1. Agent đọc CLAUDE.md §0
2. Chạy git log pointer..HEAD → biết gap
3. Kiểm tra .audit-done → auditor đã sync chưa?
4. Đọc hòm thư reports → có gì đang chờ?
5. Đọc handoff.md + WORKMAP.md → việc tiếp theo
6. Viết section mới vào WORKMAP
7. Nếu gap > 0 → gọi auditor
8. Báo cáo user: "Sẵn sàng. Gap X commits. Việc tiếp theo: Y"
```

### Trong phiên (vòng lặp)

```
1. Nhận task từ user
2. Nếu là tính năng mới → architect gate review (CHẶN)
3. Lên plan → user approve
4. Giao Agent phụ triển khai (song song nếu được)
5. SAU MỖI COMMIT → cập nhật WORKMAP (30 giây)
6. Verify kết quả Agent phụ
7. Gọi code-reviewer trước merge (CHẶN)
8. Merge → quay lại bước 1
```

### Cuối phiên (5 phút)

```
1. Cập nhật handoff.md (BẮT BUỘC):
   - Cập nhật commit pointer
   - Ghi "Đã làm phiên này"
   - Cập nhật "Việc tiếp theo"
2. Tạo session log nếu >3 files hoặc >50 dòng
3. Cập nhật CHANGELOG.md nếu có feat/fix
4. Ghi .audit-done → commit hash mới
5. Commit các thay đổi docs
```

---

## 7. Cách Bootstrap Từ Số 0

### Bước 1: Tạo cây thư mục (2 phút)

```bash
mkdir -p .agents .claude/agents
mkdir -p docs/{architecture,decisions,discussions,specs,sessions,reports,workmaps/archive,references,operations,legal}
```

### Bước 2: Tạo các file .agents cốt lõi (25 phút)

Copy-paste từ các template trong guide, điều chỉnh theo dự án:

1. **`.agents/01-constitution.md`** — 9 quy tắc (dùng template §3.2 — copy-paste, sửa 1-2 dòng)
2. **`.agents/02-workflow.md`** — Vòng đời task 7 bước (dùng template §3.3)
3. **`.agents/00-quick-ref.md`** — Sơ đồ quyết định 1 trang (dùng template §3.4)
4. **`.agents/03-conventions.md`** — Coding style (dùng template §3.8 — điền tech stack của bạn)
5. **`.agents/04-stack.md`** — Tech stack (dùng template §3.9 — điền version thật)
6. **`.agents/05-glossary.md`** — Thuật ngữ (dùng template §3.10 — thêm 3-5 thuật ngữ đầu tiên)

### Bước 2b: Copy DESIGN-FOUNDATION.md — UI Tiêu Chuẩn (2 phút)

> **🎨 File này là BẢN THIẾT KẾ UI GỐC — mọi dự án mới đều copy từ đây.**
> Đây là tiêu chuẩn UI đã được battle-test: design tokens, typography, component architecture, 11 quy tắc bất biến.

```bash
# Copy file DESIGN-FOUNDATION.md (nằm chung trong bộ hướng dẫn này) vào gốc dự án mới của bạn
cp path/to/template/DESIGN-FOUNDATION.md ./DESIGN-FOUNDATION.md
```

Sau khi copy:
1. Mở `DESIGN-FOUNDATION.md` → đọc §1.2 (Cách Đổi Brand Color)
2. Chọn brand color cho dự án mới → đổi `--color-accent` Light & Dark
3. Verify contrast bằng [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
4. Cập nhật §11 — ghi chép lại thông tin tech stack và cấu hình áp dụng cho dự án mới của bạn

> ⏱️ **2 phút** — không cần suy nghĩ gì, chỉ copy + đổi màu.

### Bước 3: Tạo CLAUDE.md (30 phút)

Đây là file quan trọng nhất — dành thời gian viết kỹ:

1. Copy toàn bộ "Cấu trúc CLAUDE.md" từ §2 — đã có sẵn template fill-in-the-blank cho §1-§6
2. Copy "Template §0" vào §0 — thuật toán tự chủ (KHÔNG sửa, copy nguyên văn)
3. Điền §1: mô tả dự án 1 đoạn, tech stack chính
4. Điền §3: bản đồ định tuyến — thêm/sửa file paths theo dự án của bạn
5. Điền §5: chạy `git rev-parse --short HEAD` → điền commit hiện tại
6. Điền §6: lệnh CLI thực tế của dự án bạn

### Bước 4: Tạo handoff.md đầu tiên (10 phút)

Dùng template ở §3.1, điền:
- Commit pointer = `git rev-parse --short HEAD`
- Đã làm = mô tả những gì đã code tới giờ (nếu dự án mới: "Khởi tạo dự án + hệ thống tài liệu Agent")
- Trạng thái = đánh dấu Phase 0 là "Khởi động"
- Việc tiếp theo = task đầu tiên trong roadmap

### Bước 5: Tạo file signal (10 giây)

```bash
git rev-parse --short HEAD > .agents/.audit-done
```

### Bước 6: Tạo hòm thư reports + templates (5 phút)

1. Copy template §3.6 vào `docs/reports/README.md`
2. Copy template §3.14 vào `docs/reports/TEMPLATE.md`

### Bước 7: Tạo WORKMAP đầu tiên + session template (5 phút)

1. Copy template §3.7 vào `docs/workmaps/WORKMAP.md` — thêm section đầu tiên với tên bạn
2. Copy template §3.13 vào `docs/sessions/TEMPLATE.md`

### Bước 8: Tạo các file docs còn lại (10 phút)

1. **Các README index** — Mỗi thư mục `docs/*/` cần 1 `README.md`:

```markdown
# [Tên thư mục] — TÊN DỰ ÁN

| # | Ngày | Tiêu đề | Status |
|---|------|---------|--------|
| 1 | YYYY-MM-DD | [Tiêu đề](./file.md) | ✅ / 🔄 / ⬜ |
```

> **Mẹo:** Dùng script tạo hàng loạt:
> ```bash
> for dir in architecture decisions discussions specs sessions references operations legal; do
>   echo "# $dir — TÊN DỰ ÁN" > "docs/$dir/README.md"
> done
> ```

2. **`docs/KNOWN-ISSUES.md`** — Copy template §3.11
3. **`CHANGELOG.md`** — Copy template §3.12
4. **Tạo 4 file agent** trong `.claude/agents/` — Copy template từ §4.1-§4.4:
   - `auditor.md`
   - `architect.md`
   - `code-reviewer.md`
   - `handoff-specialist.md`

### Bước 9: Verify — Gọi Agent mới test (5 phút)

Gọi 1 Agent mới, chỉ đưa CLAUDE.md, xem nó có:
- Tự đọc handoff.md không?
- Tự phát hiện gap commit không?
- Tự kiểm tra hòm thư reports không?
- Tự viết tiếp WORKMAP không?

Nếu thiếu bước nào → sửa CLAUDE.md cho rõ hơn.

> ⏱️ **Tổng thời gian bootstrap thực tế: 60-90 phút** (không phải 30 phút như quảng cáo — vì bạn cần suy nghĩ để điền nội dung dự án của mình vào template).

---

### Bước 10: Thích Nghi Cho Dự Án Của Bạn

Hệ thống này được thiết kế để **thích nghi với mọi loại dự án**. Agent của fan cần tự trả lời các câu hỏi sau:

#### A. Dự án của bạn dùng tech stack gì?

| Stack | Điều chỉnh |
|-------|-----------|
| **Python + TypeScript** (Mô hình Hybrid) | Dùng nguyên mẫu — conventions chia 2 phần (Backend & Frontend) |
| **Chỉ Python** | Bỏ phần TypeScript trong conventions, gộp track song song thành 1 |
| **Chỉ TypeScript/JavaScript** | Bỏ phần Python, đổi `uv` → `pnpm`/`npm`, `pytest` → `vitest` |
| **Go / Rust / Java / ...** | Viết conventions riêng cho ngôn ngữ đó, giữ nguyên cấu trúc folder |
| **Mobile app (iOS/Android)** | Thêm thư mục `ios/` hoặc `android/`, không cần `docker/` |

#### B. Bạn dùng AI tool gì?

| Tool | Điều chỉnh |
|------|-----------|
| **Claude Code** | Dùng nguyên mẫu — Agent tool, CLAUDE.md, .claude/settings.local.json |
| **ChatGPT / Claude.ai (web)** | Bỏ `.claude/` — dùng `RULES.md` hoặc system prompt thay CLAUDE.md. Agent "phụ" = bạn tự làm từng bước tuần tự |
| **Cursor / Copilot** | Dùng `.cursorrules` hoặc `.github/copilot-instructions.md` thay CLAUDE.md |
| **Custom agent SDK** | Giữ nguyên cấu trúc `.agents/` — chỉ đổi cách gọi Agent |

#### C. Dự án đã có sẵn docs?

| Tình huống | Cách tích hợp |
|-----------|--------------|
| **Dự án mới hoàn toàn** | Bootstrap từ §7 — tạo tất cả từ đầu |
| **Đã có docs (README, API docs...)** | Giữ lại docs cũ trong `docs/archive/` — tạo mới `.agents/` + `CLAUDE.md`. Không xóa gì cả |
| **Đã có nhiều code, ít docs** | Tạo `.agents/` trước (quan trọng nhất), docs từ từ bổ sung |

---

## 8. Bí Kíp Thực Chiến

### 8.1 Commit Pointer — Không Bao Giờ Dùng `HEAD`

```markdown
# ❌ SAI — Agent sau không biết đã sync tới đâu
Last synced commit: HEAD

# ✅ ĐÚNG — Hash cụ thể, truy vết được
Last synced commit: abc123def456
```

### 8.2 WORKMAP — 1 File Duy Nhất, Không Tạo Mới

```
❌ SAI:
  docs/workmaps/agent-A-session-1.md
  docs/workmaps/agent-B-session-2.md
  → Agent C không biết đọc file nào trước

✅ ĐÚNG:
  docs/workmaps/WORKMAP.md   ← TẤT CẢ Agent viết TIẾP vào đây
  → Agent C đọc 1 file là biết toàn bộ lịch sử
```

### 8.3 Hòm Thư — Không Bao Giờ Để Report Chìm

```
❌ SAI: Report gửi qua chat → trôi mất sau 10 tin nhắn
✅ ĐÚNG: Report gửi vào docs/reports/ → tồn tại mãi, Agent sau đọc được
```

### 8.4 File Mới — Luôn Đăng Ký Index

```
❌ SAI: Tạo file docs/specs/tinh-nang-moi.md — không ai biết nó tồn tại
✅ ĐÚNG: Tạo file + cập nhật docs/specs/README.md + CLAUDE.md routing
```

### 8.5 Agent Phụ — Prompt Tiếng Anh

```
❌ SAI: Giao Agent phụ prompt tiếng Việt
✅ ĐÚNG: Prompt tiếng Anh — tiết kiệm token, agent hoạt động tốt hơn
```

### 8.6 Song Song Hóa — File Ownership Tách Bạch

```
Track A (server):   server/**              ← Python
Track B (web):      apps/web/** + packages/** ← TypeScript
→ KHÔNG file nào 2 track cùng chạm → không conflict
→ Điểm giao duy nhất: main.py, pyproject.toml → giao 1 bên
```

### 8.7 3 Lớp Giám Sát Chất Lượng

```
LỚP 1 — Agent tự verify: mỗi agent PHẢI tự chạy test + nộp output
LỚP 2 — Orchestrator soát nhanh: đọc ngẫu nhiên 2-3 file quan trọng
LỚP 3 — code-reviewer: CHẶN CUỐI TRƯỚC MERGE — review TOÀN BỘ diff
→ Lớp 3 đã bắt được lỗi HIGH mà lớp 1+2 đều lọt. KHÔNG BAO GIỜ bỏ lớp 3.
```

### 8.8 Document Dài — Viết Incremental, Không 1 Lần

```
❌ SAI: Agent viết 600 dòng trong 1 lần Write → stream stall → chết
✅ ĐÚNG: Write header + 1-2 section (~150 dòng) → Edit append từng section
→ Nếu vẫn chết giữa chừng, các section đã ghi còn trên đĩa
```

### 8.9 Agent Chết Giữa Chừng — SendMessage Resume

```
❌ SAI: Gọi Agent mới → phải đọc lại hết spec từ đầu
✅ ĐÚNG: SendMessage(to: agentId, message: "tiếp tục + nhắc ràng buộc")
→ Agent hồi sinh với NGUYÊN VẸN context đã đọc
```


---

## 8A. 🔄 Vòng Tuần Hoàn Hoàn Hảo — Trái Tim Của Hệ Thống

> **Đây là section quan trọng nhất.** Nó giải thích tại sao hệ thống này KHÔNG BAO GIỜ GÃY — kể cả khi Agent quên làm handoff.

### 8A.1 Nguyên Lý Cốt Lõi: 3 Lớp Phát Hiện Gap

Hệ thống được thiết kế để **Agent phiên sau tự phát hiện Agent phiên trước "quên" việc gì**. Không cần ai nhắc.

```
                    PHIÊN A                          PHIÊN B
              ┌─────────────────┐              ┌─────────────────┐
              │ Agent làm việc  │              │ Agent mới vào   │
              │ Code → Commit   │              │ Đọc CLAUDE.md §0│
              │                 │              │                 │
              │ ✅ LÝ TƯỞNG:    │              │ Bước 0: ĐỊNH VỊ │
              │ Cập nhật        │──────────────│ handoff.md nói  │
              │ handoff.md      │   commit     │ pointer = X     │
              │ Ghi .audit-done │   pointer    │ git log X..HEAD │
              └─────────────────┘              │ → gap = 0 ✅    │
                                               └─────────────────┘

                    PHIÊN A                          PHIÊN B
              ┌─────────────────┐              ┌─────────────────┐
              │ Agent làm việc  │              │ Agent mới vào   │
              │ Code → Commit   │              │ Đọc CLAUDE.md §0│
              │                 │              │                 │
              │ ⚠️ QUÊN:        │              │ Bước 0: ĐỊNH VỊ │
              │ KHÔNG cập nhật  │──────────────│ handoff.md nói  │
              │ handoff.md      │   commit     │ pointer = X     │
              │ KHÔNG ghi       │   pointer    │ git log X..HEAD │
              │ .audit-done     │   LỖI THỜI   │ → gap = 3 ⚠️   │
              └─────────────────┘              │                 │
                                               │ Bước 4: GỌI    │
                                               │ AUDITOR ngay   │
                                               │ Auditor sync   │
                                               │ docs + ghi     │
                                               │ .audit-done mới│
                                               └─────────────────┘
```

**3 lớp phát hiện gap — không lớp nào bỏ sót lớp nào:**

| Lớp | Cơ chế | Phát hiện được gì? |
|-----|--------|-------------------|
| **Lớp 1: Commit pointer** | `handoff.md` ghi `Last synced commit: abc123` — Agent sau chạy `git log abc123..HEAD` | Phát hiện commits mới mà handoff chưa biết |
| **Lớp 2: Audit signal** | `.agents/.audit-done` chứa hash auditor đã sync — Agent so với `HEAD` | Phát hiện auditor chưa chạy (dù handoff đã cập nhật) |
| **Lớp 3: WORKMAP log** | `WORKMAP.md` ghi nhật ký từng commit — Agent đối chiếu với `git log` | Phát hiện commit không có trong nhật ký (vi phạm constitution) |

### 8A.2 4 Kịch Bản Gãy Và Cách Tự Chữa

#### Kịch bản 1: Phiên trước QUÊN handoff hoàn toàn

```
Triệu chứng:  Agent mới vào → handoff.md có Last synced commit = cũ (3 phiên trước)
              git log pointer..HEAD → 15 commits không được document

Cách tự chữa:
  1. Agent phát hiện gap = 15 commits (Lớp 1)
  2. Gọi auditor NGAY — KHÔNG làm gì khác
  3. Auditor đọc git log → phân loại 15 commits → cập nhật:
     - handoff.md (điền "Đã làm" từ commit messages)
     - CHANGELOG.md (feat → Added, fix → Fixed)
     - KNOWN-ISSUES.md (fix → chuyển sang resolved)
     - Tạo session log nếu >50 dòng
  4. Auditor ghi .audit-done = HEAD mới
  5. Agent tiếp tục làm việc bình thường

⏱️ Thời gian: 2-3 phút (auditor tự làm, không cần user)
❌ Không xảy ra: Agent "mù" context, hỏi user "dự án đang ở đâu?"
```

#### Kịch bản 2: Phiên trước cập nhật handoff nhưng QUÊN ghi .audit-done

```
Triệu chứng:  handoff.md → Last synced commit = HEAD (mới nhất)
              Nhưng .agents/.audit-done = cũ (lệch 1 phiên)

Cách tự chữa:
  1. Agent phát hiện .audit-done ≠ HEAD (Lớp 2)
  2. → Dù handoff nói "đã sync", Agent vẫn gọi auditor
  3. Auditor kiểm tra → docs đã OK (handoff đúng) → chỉ ghi .audit-done mới
  4. → Kết thúc trong 10 giây

⏱️ Thời gian: 10 giây
❌ Không xảy ra: Agent sau tưởng auditor đã chạy → bỏ qua gap
```

#### Kịch bản 3: Agent code xong QUÊN cập nhật WORKMAP

```
Triệu chứng:  Agent mới vào → đọc WORKMAP → checklist còn [ ] task đã commit
              git log → thấy commit của task đó

Cách tự chữa:
  1. Agent phát hiện commit có trong git log nhưng không có trong nhật ký WORKMAP (Lớp 3)
  2. Agent tự cập nhật WORKMAP: đánh dấu [x] + ghi nhật ký từ commit message
  3. Ghi chú: "⚠️ Agent trước quên cập nhật WORKMAP — đã sync"

⏱️ Thời gian: 30 giây
❌ Không xảy ra: Task bị "quên" — Agent sau tưởng chưa làm → làm lại
```

#### Kịch bản 4: Agent CHẾT GIỮA CHỪNG (crash, timeout, mất mạng)

```
Triệu chứng:  Có commit trên git nhưng handoff dở dang
              WORKMAP có section đang viết dở (chưa có dòng HANDOFF kết thúc)

Cách tự chữa:
  1. Agent mới đọc WORKMAP → thấy section cuối cùng không có "(HANDOFF) → ..."
  2. → Biết Agent trước chết giữa chừng
  3. Đọc git log → xem commit cuối cùng là gì
  4. Đọc git diff → xem code đã ở trạng thái nào
  5. Gọi auditor sync → tiếp tục từ task còn [ ] trong checklist
  6. Ghi vào WORKMAP: "⚠️ Phiên trước chết giữa chừng — tiếp tục từ commit X"

⏱️ Thời gian: 5 phút
❌ Không xảy ra: Mất context hoàn toàn — Agent sau không biết code đang dở ở đâu
```

### 8A.3 Sơ Đồ Vòng Tuần Hoàn

```
┌──────────────────────────────────────────────────────────────────┐
│                     🔄 VÒNG TUẦN HOÀN HOÀN HẢO                    │
│                                                                   │
│   ┌─────────┐     ┌──────────┐     ┌──────────┐     ┌─────────┐  │
│   │ PHIÊN A │────→│ COMMIT   │────→│ HANDOFF  │────→│ PHIÊN B │  │
│   │ Làm việc│     │ code     │     │ Cập nhật │     │ Vào đọc │  │
│   └─────────┘     └──────────┘     └──────────┘     └─────────┘  │
│        │                                               │          │
│        │              ┌──────────────────┐             │          │
│        │              │   NẾU GÃY Ở ĐÂU  │             │          │
│        │              │   (quên handoff, │             │          │
│        │              │    chết giữa      │             │          │
│        │              │    chừng, v.v.)   │             │          │
│        │              └────────┬─────────┘             │          │
│        │                       │                       │          │
│        │                       ▼                       │          │
│        │              ┌──────────────────┐             │          │
│        │              │  🔍 AUDITOR      │◄────────────┘          │
│        │              │  Tự phát hiện    │   Gọi auditor khi       │
│        │              │  gap 3 lớp       │   gap > 0               │
│        │              │  Sync docs       │                         │
│        │              │  Ghi .audit-done │                         │
│        │              └────────┬─────────┘                         │
│        │                       │                                   │
│        │                       ▼                                   │
│        │              ┌──────────────────┐                         │
│        └──────────────│  Docs ĐỒNG BỘ    │─────────────────────────┘
│                       │  Sẵn sàng cho    │    Phiên B tiếp tục
│                       │  phiên tiếp theo │    bình thường
│                       └──────────────────┘
│                                                                   │
│   🔑 CHÌA KHÓA: Agent sau KHÔNG BAO GIỜ "mù" — luôn phát hiện    │
│      được gap và tự sửa qua auditor trong vài phút.               │
└──────────────────────────────────────────────────────────────────┘
```

### 8A.4 Thiết Kế Để Agent Tự Hiểu

Khi Agent của fan đọc guide này, nó phải **tự thiết kế được vòng tuần hoàn cho dự án của fan**. Đây là cách giải thích cho Agent đó:

> **Agent thân mến,**
>
> Bạn đang được giao nhiệm vụ dựng hệ thống tài liệu cho dự án của chủ bạn. Đây là điều quan trọng nhất bạn cần hiểu:
>
> **Hệ thống này là 1 VÒNG TRÒN KHÉP KÍN.** Nó hoạt động như sau:
>
> 1. **Mỗi phiên kết thúc** → Agent cập nhật `handoff.md` + ghi `.audit-done`
> 2. **Phiên sau bắt đầu** → Agent mới đọc `handoff.md` → biết ngay mọi thứ
> 3. **NẾU bước 1 bị quên** → Bước 2 TỰ ĐỘNG phát hiện qua `git log` → gọi `auditor`
> 4. **auditor** là "người sửa chữa" — nó sync lại docs từ git history
> 5. Sau khi auditor chạy → hệ thống trở lại trạng thái ĐỒNG BỘ
>
> **Thiết kế của bạn phải đảm bảo:** KHÔNG có điểm gãy nào mà Agent không tự phát hiện được. Nếu có 1 kịch bản mà Agent sau "mù" — hệ thống chưa hoàn hảo.
>
> **3 câu hỏi để tự kiểm tra thiết kế của bạn:**
> - Nếu phiên trước QUÊN handoff → Agent sau có phát hiện không? Bằng cách nào?
> - Nếu phiên trước GHI SAI commit pointer → Agent sau có phát hiện không?
> - Nếu phiên trước CHẾT GIỮA CHỪNG → Agent sau có biết không?
>
> Nếu câu trả lời là "CÓ" cho cả 3 → hệ thống của bạn đã hoàn hảo.

### 8A.5 Tích Hợp Vào CLAUDE.md §0

Đây là đoạn code quan trọng nhất Agent của fan phải đưa vào `CLAUDE.md §0`:

```markdown
BƯỚC 0: ĐỊNH VỊ — TÔI ĐANG Ở ĐÂU?
  ├── ⚠️ Đọc file THẬT từ đĩa (Read) — snapshot có thể ĐÃ CŨ
  ├── Mở .agents/handoff.md
  ├── Đọc dòng: "Last synced commit: `xxxxxxx`" (PHẢI hash cụ thể)
  ├── Chạy: git log xxxxxxx..HEAD --oneline → biết GAP
  ├── Chạy: git branch -v → biết nhánh WIP
  ├── Kiểm tra .agents/.audit-done:
  │   ├── Nếu .audit-done ≠ HEAD → AUDITOR CHƯA SYNC → gọi auditor ngay
  │   └── Nếu .audit-done = HEAD → docs đã sync ✅
  └── → Kết luận: gap = N commits, audit = ✅/⚠️

BƯỚC 4: NẾU CÓ GAP → GỌI AUDITOR (KHÔNG BAO GIỜ BỎ QUA)
  ├── Trigger: gap > 0 HOẶC .audit-done ≠ HEAD
  ├── Gọi agent auditor (đọc .claude/agents/auditor.md)
  ├── Auditor: sync handoff + CHANGELOG + KNOWN-ISSUES + session log
  ├── Auditor: ghi .audit-done = HEAD
  └── → Docs luôn đồng bộ trước khi bắt đầu làm việc

⚠️ QUY TẮC SẮT: Nếu gap > 0, KHÔNG làm gì khác cho đến khi auditor chạy xong.
   Làm việc khi docs chưa sync = code trên nền tảng sai = bug và conflict.
```

---

## 9. Ma Trận Trách Nhiệm

| Việc | Ai làm? | Khi nào? |
|------|---------|----------|
| Bootstrap §0 | Agent chính | Đầu mỗi phiên |
| Audit sync docs | auditor | Khi gap > 0 |
| Gate review kiến trúc | architect | TRƯỚC mỗi giai đoạn roadmap |
| Code / triển khai | Agent phụ | Sau khi plan được duyệt |
| Review code trước merge | code-reviewer | TRƯỚC MỌI commit merge |
| Cập nhật handoff.md | Agent chính | CUỐI MỖI PHIÊN |
| Cập nhật WORKMAP.md | Agent chính | SAU MỖI COMMIT |
| Cập nhật CHANGELOG.md | auditor / Agent chính | Sau feat/fix |
| Tổng hợp handoff mới | handoff-specialist | Cuối phiên lớn |
| Gửi report vào hòm thư | Mọi Agent | Khi hoàn thành audit/review |
| Đọc hòm thư | Agent chính | Đầu mỗi phiên |
| Quyết định kiến trúc | USER (CEO) | Khi có options cần chốt |
| Tạo ADR | Agent chính | Sau khi user chốt |

---

## 10. Tổng Kết

### Hệ thống này giải quyết được gì?

| Vấn đề | Giải pháp |
|--------|-----------|
| Agent mới không biết bắt đầu từ đâu | CLAUDE.md §0 — thuật toán 5 bước |
| Agent không biết ai đã làm gì | handoff.md — "bức ảnh chụp" mỗi phiên |
| Agent làm trùng việc của Agent trước | Commit pointer — biết chính xác đã sync tới đâu |
| Task bị "quên" giữa các phiên | WORKMAP.md — checklist truyền tay |
| Bug report bị thất lạc | Hòm thư reports — 1 nơi duy nhất |
| Docs lệch code sau nhiều commit | Auditor — tự động sync docs |
| File mới không ai biết tồn tại | Quy tắc "đăng ký index" — mọi file phải có đường vào |
| Quyết định kiến trúc không có giải thích | ADR — mỗi quyết định có 1 file giải thích WHY |
| Code xấu lọt vào master | 3 lớp giám sát — tự verify + soát nhanh + code-reviewer |
| Agent chết giữa chừng mất context | SendMessage resume — giữ nguyên context |

### Thống kê thực tế từ quá trình kiểm chứng trên các dự án production

- **Hàng chục phiên làm việc liền mạch** khi ứng dụng hệ thống tự chủ này
- **Hàng trăm automated tests** (Backend, Frontend, Engine) — không test case hay specification nào bị AI "quên" hay breaking chen ngang
- **Hệ thống ADR minh bạch** — mọi quyết định kiến trúc đều có lời giải thích WHY rành rẽ cho thế hệ Agent kế tiếp
- **Discussions được quản lý chặt chẽ** — mọi chủ đề tranh luận đều được theo dõi trong thư mục riêng, không thất lạc qua các chat log
- **Kiểm soát tốt cả những phiên cập nhật lớn** (khối lượng thay đổi >50 files / phiên)
- **3 lớp giám sát chặt chẽ** — lớp 3 (code-reviewer) liên tục bắt được các lỗi mức HIGH trước khi merge mà testsuite chưa bộc lộ
- **Phối hợp multi-track song song** (Python + TypeScript) — 0 conflict git nhờ kỹ thuật phân định "file ownership" rõ ràng
- **Onboarding cho Agent mới cực nhanh chỉ mất 3-4 phút** — hiệu suất cao gấp nhiều lần so với các cách prompt truyền thống không có cấu trúc

---

## Phụ Lục: Danh Sách File Tối Thiểu Để Bắt Đầu

Nếu chỉ có 30 phút, tạo 11 file này trước:

```
1.  CLAUDE.md                          ← 🔑 QUAN TRỌNG NHẤT
2.  .agents/handoff.md                 ← 🔑 Bắt buộc
3.  .agents/.audit-done                ← Signal file
4.  .agents/01-constitution.md         ← Quy tắc bất biến
5.  .agents/00-quick-ref.md            ← Tra nhanh
6.  docs/reports/README.md             ← Hòm thư
7.  docs/workmaps/WORKMAP.md           ← Sổ tay truyền tay
8.  docs/KNOWN-ISSUES.md               ← Bug tracker
9.  CHANGELOG.md                       ← Release notes
10. docs/sessions/README.md            ← Index session logs
11. DESIGN-FOUNDATION.md               ← 🎨 UI tiêu chuẩn — copy từ file mẫu đi kèm bộ guide, đổi brand color
```

11 file này là nền tảng cốt lõi đủ để Agent tự chủ vận hành + có sẵn design system từ phiên làm việc đầu tiên. Các tài liệu khác sẽ được mở rộng và xây dần khi quy mô dự án lớn lên.

---

> **Chúc cộng đồng anh em lập trình & các fan xây dựng thành công hệ thống AI Agent Tự Chủ cho dự án của riêng mình!**
>
> *Tài liệu này được đúc kết từ kinh nghiệm kiến trúc & thực chiến phần mềm thực tiễn trong production.*
