# PHÂN CÔNG HỆ THỐNG SLMS — 6 NGƯỜI (CHIA ĐỀU)

**Dự án:** Smart Library Management System (`baitaplon`)  
**Nguyên tắc:** Mỗi người ~**1 UI lớn + 1–2 UI vừa + backend module tương ứng**  
**Nhóm:** 3 Client · 3 Admin

---

## 1. BẢNG CHIA ĐỀU (NHÌN NHANH)

| Mã | Nhóm | Gói việc (đều khối lượng) | Ước lượng |
|----|------|---------------------------|-----------|
| **C1** | Client | Auth + Profile + Trang chủ client | UI ~1.1k dòng + Auth backend |
| **C2** | Client | Catalog + Giỏ mượn + Nội quy client | UI ~1.2k dòng + ClientPortal/Book search |
| **C3** | Client | Phiếu mượn/đặt trước + Phạt VNPay | UI ~0.9k dòng + VNPay/Fine (backend nặng hơn) |
| **A1** | Admin | Sách + Danh mục + Kệ + Độc giả | UI ~1.9k dòng + Book/Category/Shelf/Reader |
| **A2** | Admin | Mượn–trả quầy + Scanner + Đặt trước admin | UI ~1.8k dòng + Loan/Scanner/Reservation |
| **A3** | Admin | Dashboard + Phạt quầy + Rules + Staff login | UI ~1.9k dòng + Statistics/Fine pay/Auth staff |

> C3 UI nhẹ hơn một chút nhưng bù bằng module **VNPay** (khó hơn).  
> A1/A2/A3 cân bằng theo **số trang + độ phức tạp nghiệp vụ**.

---

## 2. CHI TIẾT TỪNG NGƯỜI

### CLIENT

#### C1 — Auth, hồ sơ, trang chủ
| | |
|--|--|
| **UI** | `client/login.html`, `register.html`, `profile.html`, `index.html` + phần auth/header trong `client/js/client.js` |
| **Backend** | `AuthHandler`, `AuthService`, `SessionStore`, `PasswordUtil`, model `Reader` (auth fields) |
| **API** | `/api/auth/*` |
| **Xong khi** | Đăng ký → đăng nhập → trang chủ → sửa profile; chặn trang khi chưa login |

#### C2 — Catalog & giỏ mượn
| | |
|--|--|
| **UI** | `client/catalog.html`, `cart.html`, `borrow-cart.html`, `rules.html` |
| **Backend** | `ClientPortalHandler` (catalog/cart), `BookService`/`BookRepository` (GET/search), đọc rule hiển thị |
| **API** | `/api/client/*` (catalog/cart), `GET /api/books` |
| **Xong khi** | Tìm sách → thêm giỏ → gửi yêu cầu mượn; trang nội quy client đầy đủ |

#### C3 — Phiếu mượn/đặt trước + nộp phạt VNPay
| | |
|--|--|
| **UI** | `client/loans.html`, `reservations.html`, `fines.html`, `payment-result.html`, `vnpay-sandbox.html` |
| **Backend** | `VnPayHandler`, `payment/*`, `FineService.payFine`, đọc loans/reservations theo `readerId` |
| **API** | `/api/vnpay/*`, `GET /api/fines?readerId=`, `GET /api/loans?readerId=`, `GET /api/reservations` (client) |
| **Xong khi** | Xem phiếu mượn/đặt trước; nộp 1 phạt / nộp tất cả qua VNPay → `Paid` |

---

### ADMIN

#### A1 — Kho sách & độc giả
| | |
|--|--|
| **UI** | `books.html`, `categories.html`, `shelves.html`, `readers.html` |
| **Backend** | `BookHandler`, `CategoryHandler`, `ShelfHandler`, `ReaderHandler` + service/repository tương ứng |
| **API** | `/api/books`, `/api/categories`, `/api/shelves`, `/api/readers` |
| **Xong khi** | CRUD sách/bản sao/danh mục/kệ; CRUD độc giả; gán vị trí kệ |

#### A2 — Nghiệp vụ mượn trả tại quầy
| | |
|--|--|
| **UI** | `loans.html`, `scanner.html`, `reservations.html`, `barcode-samples.html` |
| **Backend** | `LoanHandler`, `LoanService`, `ScannerHandler`, `ReservationHandler`/`ReservationService` |
| **API** | `/api/loans` (borrow/return/renew), `/api/scanner`, `/api/reservations` |
| **Xong khi** | UC21 mượn + UC22 trả (đúng hạn/trễ/hỏng/mất); quét barcode; xử lý đặt trước |

#### A3 — Báo cáo, phạt quầy, vận hành admin
| | |
|--|--|
| **UI** | `dashboard.html`, `fines.html`, `rules.html`, `staff-login.html`, `index.html` (admin), `js/app.js` (sidebar) |
| **Backend** | `StatisticsHandler`, `FineHandler` (thu tiền mặt), staff login trong `AuthService` |
| **API** | `/api/statistics`, `/api/statistics/chart`, `POST /api/fines/pay`, staff `/api/auth/login` |
| **Xong khi** | Staff login; dashboard có số liệu/biểu đồ; thu phạt quầy; trang quy định admin |

---

## 3. PHẦN CHUNG (CHIA ĐỀU, KHÔNG DỒN 1 NGƯỜI)

| Việc chung | Ai làm |
|------------|--------|
| `database/schema.sql` + seed | **A1** (bảng sách/độc giả) + **A2** (loans/reservations) + **C3** (fines seed/VNPay test) |
| Đăng ký route `App.java` | Mỗi người **tự thêm context** module mình; **A3** rà soát cuối |
| `HUONG_DAN_CHAY.md` | Cả nhóm cập nhật mục mình; **C1** tổng hợp mục chạy/login |
| Review PR | Client review chéo trong nhóm Client; Admin review chéo trong nhóm Admin |

---

## 4. MA TRẬN FILE (TRÁNH ĐỤNG CODE)

| Owner | Được sửa chính | Không đụng (trừ khi xin) |
|-------|----------------|---------------------------|
| C1 | `client/login|register|profile|index`, `Auth*`, `auth/*` | `payment/*`, `loans.html` admin |
| C2 | `client/catalog|cart|borrow-cart|rules`, `ClientPortal*` | `VnPay*`, admin pages |
| C3 | `client/loans|reservations|fines|payment*`, `payment/*`, `VnPay*` | `books.html`, `dashboard.html` |
| A1 | `books|categories|shelves|readers.html`, Book/Category/Shelf/Reader* | `client/**`, `VnPay*` |
| A2 | `loans|scanner|reservations|barcode-samples.html`, Loan/Scanner/Reservation* | `client/fines`, `dashboard` |
| A3 | `dashboard|fines|rules|staff-login`, Statistics/Fine pay, `app.js` | `client/catalog`, `BookHandler` |

---

## 5. CHECKLIST HOÀN THÀNH (ĐỀU NHAU)

- [ ] **C1** Login/register/profile/index  
- [ ] **C2** Catalog + giỏ mượn + rules client  
- [ ] **C3** Loans/reservations client + VNPay  
- [ ] **A1** CRUD sách/danh mục/kệ/độc giả  
- [ ] **A2** Mượn–trả + scanner + đặt trước admin  
- [ ] **A3** Dashboard + thu phạt quầy + staff login + rules  

---

## 6. DEMO BẢO VỆ (MỖI NGƯỜI ~2–3 PHÚT)

1. **A3** — Staff login + Dashboard  
2. **A1** — Thêm sách / độc giả  
3. **A2** — Mượn + trả quá hạn (tạo phạt)  
4. **C1** — Login độc giả  
5. **C2** — Tra cứu + giỏ mượn  
6. **C3** — Nộp phạt VNPay  

---

## 7. ĐIỀN TÊN THÀNH VIÊN

| Mã | Họ tên | MSSV | Module |
|----|--------|------|--------|
| C1 |  |  | Auth + Profile + Home |
| C2 |  |  | Catalog + Cart |
| C3 |  |  | Loans/Reservations + VNPay |
| A1 |  |  | Books + Categories + Shelves + Readers |
| A2 |  |  | Loans + Scanner + Reservations |
| A3 |  |  | Dashboard + Fines + Staff + Rules |
| Nhóm trưởng |  |  | Merge PR, chốt demo |

---

*Phiên bản chia đều — cập nhật khi đổi người phụ trách.*
