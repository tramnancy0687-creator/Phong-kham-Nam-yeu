# Quy trình tạo một web app (checklist)

Rút ra từ dự án **Phòng khám Nấm yêu** (PostgreSQL + Node.js/Express + Next.js, deploy Neon + Render). Dùng làm checklist khi bắt đầu dự án mới hoặc làm tiếp dự án này.

## Bước 1 — Phân tích yêu cầu

- [ ] Viết **use case**: tác nhân (ai dùng), mỗi người làm được gì, luật nghiệp vụ (vd. không đặt trùng lịch, dưới 15 tuổi phải có người giám hộ).
- [ ] Lưu thành tài liệu: `.claude/docs/requirements/use-case.md` (+ sơ đồ `.puml` nếu có).

> Đây là gốc của mọi bước sau — use case càng rõ, AI xây càng đúng.

## Bước 2 — Chuẩn bị môi trường

- [ ] Cài **PostgreSQL**, **Node.js**, **VS Code** + extension: Database Client, Draw.io Integration, REST Client, Markdown Preview Enhanced.
- [ ] Không có quyền admin / không cài được Docker → dùng bản **portable**.
- [ ] Tạo **user + database riêng** cho dự án (không dùng chung superuser).

## Bước 3 — Thiết kế database

- [ ] Từ use case → các **bảng**, **quan hệ** (khóa ngoại), **ràng buộc** (CHECK, UNIQUE, EXCLUDE chống trùng, trigger).
- [ ] Viết script chạy theo thứ tự trong `database/`:
  `00_create_database` → `01_schema` → `02_functions_triggers` → `03_views_reports` → `04_seed_data`.
- [ ] **Kiểm thử ràng buộc**: cố tình nhập dữ liệu sai trong transaction rồi `ROLLBACK`, xem DB có chặn đúng không.
- [ ] Đăng ký vào **pgAdmin / Database Client** để xem dữ liệu.

## Bước 4 — Xây backend (API)

- [ ] Công nghệ: Node.js + Express (thư mục `server/`).
- [ ] Cấu trúc:
  - `db.js` — kết nối DB (pool), hàm `query`, `tx`.
  - `auth.js` — đăng nhập (JWT), phân quyền theo vai trò.
  - `routes/` — mỗi file một nhóm use case.
  - `errors.js` — dịch lỗi ràng buộc DB sang thông báo tiếng Việt.
- [ ] Bí mật (mật khẩu DB, `JWT_SECRET`) để trong **`.env`**, không viết vào code; tạo `.env.example` làm mẫu.
- [ ] **Kiểm thử API** bằng file `.http` (REST Client) hoặc Postman — cả trường hợp đúng lẫn sai (sai quyền, trùng lịch…).

## Bước 5 — Xây frontend (giao diện)

- [ ] Công nghệ: Next.js (thư mục `web/`), chuyển `/api/*` sang backend bằng `rewrites`.
- [ ] Vẽ **sơ đồ màn hình + wireframe** trước (draw.io): `.claude/docs/ui-ux/`.
- [ ] Mỗi use case ↔ một màn hình; menu lọc theo vai trò người dùng.
- [ ] Kiểm tra biên dịch: `npx next build`.
- [ ] **Tự bấm thử các luồng chính** trên trình duyệt (vd. đặt lịch → khám → lập hóa đơn → thu tiền).

## Bước 6 — Lưu trữ & tài liệu

- [ ] **Git**: `git init`, `.gitignore` chặn `.env`, `node_modules/`, `.next/`; commit sau mỗi phần xong.
- [ ] **GitHub**: push lên để sao lưu.
- [ ] Tài liệu cho AI và cho mình:
  - `CLAUDE.md` — mô tả dự án, quy ước, lệnh thường dùng (AI tự đọc khi mở dự án).
  - `CHANGELOG.md` — đã làm gì, còn dở gì (ghi sau mỗi lần sửa).
  - `.claude/docs/architecture/overview.md` — kiến trúc, route ↔ màn hình ↔ use case.
- [ ] Script khởi động một lần nhấp: `start-app.bat`.

## Bước 7 — Đưa lên online (deploy)

1. [ ] **Database → Neon**: tạo project (gần người dùng, vd. Singapore), chép dữ liệu lên (`database/deploy-online.ps1`), đặt múi giờ.
2. [ ] **Cấu hình production** backend: `server/.env.production` (không đưa lên Git), kết nối SSL, giới hạn số kết nối.
3. [ ] **Backend → Render**: `render.yaml`, khai biến môi trường trên Render (`DATABASE_URL`, `JWT_SECRET`).
4. [ ] **Frontend → Render** (hoặc Vercel nếu mạng cho phép): trỏ `API_URL` về backend.
5. [ ] **Kiểm tra trọn đường**: web → API → DB (đăng nhập, xem dữ liệu, các trang chính).
6. [ ] Bật **Auto-Deploy: On Commit** để push là tự cập nhật. Sửa `render.yaml` thì phải bấm **Manual sync** trong Blueprint.

## Bước 8 — Bảo trì

- [ ] Mỗi lần sửa: sửa code → thử trên máy → ghi `CHANGELOG.md` → commit & push → Render tự deploy → kiểm tra bản online.
- [ ] Trước khi dùng thật: bỏ nút / tài khoản demo, đổi mật khẩu mặc định.
- [ ] Theo dõi mức dùng gói free (Neon: 1 GB, ~100 CU-giờ/tháng; Render: ngủ sau 15 phút không dùng).

## Kinh nghiệm rút ra

- **Luật nghiệp vụ đặt trong database** → API hay giao diện có sai thì dữ liệu vẫn không bị hỏng.
- **Không bao giờ đưa `.env` lên GitHub** — kiểm tra `git status` trước mỗi lần push.
- **Ghi CHANGELOG thường xuyên** → mở lại sau nhiều ngày vẫn biết đang ở đâu.
- **Kiểm tra mạng công ty trước khi chọn dịch vụ** (Vercel bị Sophos chặn → chuyển sang Render).
- **PostgreSQL portable không tự chạy** → luôn chạy `start-db.bat` / `start-app.bat` trước khi làm việc.
- **Tiếng Việt có dấu**: locale C không hạ chữ hoa có dấu → dùng `COLLATE pg_c_utf8` khi tìm kiếm; PowerShell 5.1 làm hỏng chữ có dấu khi truyền cho psql → kiểm thử bằng id hoặc ASCII.
- **Giờ địa phương**: đặt timezone cho DB online, không dùng `toISOString()` để lấy ngày.
