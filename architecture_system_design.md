# TÀI LIỆU THIẾT KẾ KIẾN TRÚC VÀ CẤU TRÚC HỆ THỐNG

Tài liệu này cung cấp cái nhìn tổng quan và sâu sát nhất về cấu trúc hệ thống phần mềm Quản lý Đoàn - Khoa, bao gồm Schema cơ sở dữ liệu, Kiến trúc vận hành (Architecture) và Thiết kế luồng tính năng (Feature Design).

---

## 1. Sơ đồ Kiến trúc Tổng thể (System Architecture)

Hệ thống được xây dựng dựa trên mô hình Full-stack Serverless với bộ khung (framework) **Next.js** (App Router), tận dụng triệt để cả giao diện máy khách (Client-side) và xử lý máy chủ (Server-side API Routes).

```mermaid
graph TD
    subgraph Client_Tier["Tầng trình diễn - Client"]
        Browser["Trình duyệt Web - Admin/ChiDoan"]
        Mobile["Thiết bị Di động - Quét QR Code"]
    end

    subgraph Application_Tier["Tầng Ứng dụng - Next.js"]
        UI["React Components / Server Components"]
        API_Routes["Next.js API Handler Routes"]
        Auth["Hệ thống Xác thực - JWT / NextAuth"]
        
        UI <--> |"Fetch / Server Actions"| API_Routes
        UI --> Auth
    end

    subgraph Data_Tier["Tầng Dữ liệu và Tích hợp"]
        Prisma["Prisma ORM Engine"]
        DB[("Cơ sở dữ liệu PostgreSQL")]
        Gemini["Google Gemini API"]
        Mail["Dịch vụ Gửi Email"]
    end

    Browser -->|"HTTPS Request"| UI
    Mobile -->|"HTTPS Request"| UI
    
    API_Routes <-->|"Truy vấn chuẩn hóa"| Prisma
    Prisma <-->|"Connection Pool"| DB
    
    API_Routes -->|"Prompt Engineering"| Gemini
    API_Routes -->|"SMTP"| Mail
```

**Mô tả các thành phần:**
*   **Tầng Client:** Nơi người dùng (Đoàn Khoa, Chi đoàn) tương tác trực tiếp. Giao diện được tối ưu hiển thị (Responsive) kết hợp Tailwind CSS.
*   **Tầng Ứng dụng:** Xử lý kết xuất giao diện và logic phân quyền. Phân tách rõ ràng luồng UI của Admin (`/src/app/admin`) và Chi đoàn (`/src/app/chi-doan`).
*   **Tầng Dữ liệu:** Sử dụng Prisma ORM để giao tiếp với DB PostgreSQL mã nguồn mở, đảm bảo Data Integrity (tính toàn vẹn dữ liệu) và Query an toàn chống SQL Injection.
*   **Tích hợp AI:** Module gọi Google Gemini xử lý bài toán gợi ý Hạng mục nhanh chóng.

---

## 2. Sơ đồ Thực thể - Liên kết CSDL (ERD Schema)

Cơ sở dữ liệu được chuẩn hóa, chia làm 9 thực thể chính bao gồm quản lý người dùng, luồng duyệt sự kiện và hồ sơ check-in sinh viên.

```mermaid
erDiagram
    CHI_DOAN {
        String id PK
        String tenChiDoan
        String maChiDoan UK
        Boolean trangThai
    }
    
    NGUOI_DUNG {
        String id PK
        String email UK
        String hoTen
        String vaiTro "DOAN_KHOA or CHI_DOAN"
        String chiDoanId FK
    }

    HOC_KY {
        String id PK
        String tenHocKy
        Int ky
        String namHoc
    }

    SU_KIEN {
        String id PK
        String tenSuKien
        String hinhThuc "ONLINE hoac OFFLINE"
        String trangThaiDuyet "CHO_DUYET DA_DUYET TU_CHOI"
        String hangMuc
        String maMuc
        DateTime thoiGianBatDau
        String chiDoanId FK
        String hocKyId FK
        String nguoiTaoId FK
    }

    GHI_CHU_DUYET {
        String id PK
        String noiDung
        String loaiGhiChu
        String suKienId FK
        String nguoiGhiId FK
    }

    SINH_VIEN {
        String id PK
        String mssv UK
        String hoTen
        String lop
    }

    DIEM_DANH {
        String id PK
        DateTime thoiGianDiemDanh
        String phuongThuc "QR_CODE BARCODE THU_CONG"
        String suKienId FK
        String sinhVienId FK
    }
    
    SU_KIEN_DONG_TO_CHUC {
        String id PK
        String suKienId FK
        String chiDoanId FK
    }

    LICH_SU_SU_KIEN {
        String id PK
        String hanhDong
        String suKienId FK
    }

    CHI_DOAN ||--o{ NGUOI_DUNG : "so huu tai khoan"
    CHI_DOAN ||--o{ SU_KIEN : "don vi chu tri"
    CHI_DOAN ||--o{ SU_KIEN_DONG_TO_CHUC : "tham gia dong to chuc"
    
    NGUOI_DUNG ||--o{ SU_KIEN : "tao hoac duyet"
    NGUOI_DUNG ||--o{ GHI_CHU_DUYET : "de lai log duyet"
    NGUOI_DUNG ||--o{ DIEM_DANH : "can bo ghi nhan"
    
    HOC_KY ||--o{ SU_KIEN : "thuoc ky"
    SU_KIEN ||--o{ GHI_CHU_DUYET : "chua cac comment"
    SU_KIEN ||--o{ LICH_SU_SU_KIEN : "duoc theo doi boi"
    SU_KIEN ||--o{ SU_KIEN_DONG_TO_CHUC : "lien ket to chuc"
    SU_KIEN ||--o{ DIEM_DANH : "chua danh sach SV"
    
    SINH_VIEN ||--o{ DIEM_DANH : "luot tham gia"
```

---

## 3. Sơ đồ Luồng Phân quyền và Vai trò (Role-Based Access)

Hệ thống phân biệt 2 vai trò chính với luồng tác vụ khác nhau hoàn toàn.

```mermaid
graph LR
    subgraph Role_System["Hệ thống Phân quyền"]
        Admin["DOAN_KHOA - Ban Thường Vụ"]
        ChiDoan["CHI_DOAN - Ban Chấp hành"]
    end

    subgraph Admin_Actions["Tác vụ Admin"]
        A1["Quản lý Chi đoàn"]
        A2["Duyệt / Từ chối Sự kiện"]
        A3["Cấu hình Học kỳ"]
        A4["Xem Báo cáo Tổng hợp"]
        A5["Xuất dữ liệu Excel/PDF"]
    end

    subgraph ChiDoan_Actions["Tác vụ Chi đoàn"]
        C1["Tạo Sự kiện mới + AI gợi ý"]
        C2["Chỉnh sửa Sự kiện"]
        C3["Bật Điểm danh"]
        C4["Quét QR / Barcode Check-in"]
        C5["Xem Lịch hoạt động Khoa"]
    end

    Admin --> A1 & A2 & A3 & A4 & A5
    ChiDoan --> C1 & C2 & C3 & C4 & C5
```

---

## 4. Thiết kế luồng tính năng chính (Feature Design Flows)

Hệ thống xoay quanh 3 trụ cột (Pillars) tính năng chính: **(1) Đề xuất và Phê duyệt Sự kiện**, **(2) Vận hành Điểm danh**, và **(3) Báo cáo Thống kê**.

### 4.1. Luồng 1: Quy trình tạo và duyệt sự kiện (Tích hợp AI)

Luồng thể hiện việc ứng dụng Trí tuệ Nhân tạo giúp Chi đoàn tiết kiệm thời gian phân loại hoạt động.

```mermaid
sequenceDiagram
    autonumber
    participant CD as User Chi Doan
    participant UI as Next.js Frontend
    participant API as Next.js API Routes
    participant AI as Gemini Service
    participant DB as PostgreSQL via Prisma
    participant BTV as Ban Thuong Vu Admin

    CD->>UI: Nhap Ten va Mo ta su kien
    UI->>API: Debounce Call /api/ai-suggest
    API->>AI: Gui Prompt Phan tich Van ban LLM
    AI-->>API: Phan hoi hangMuc va maMuc
    API-->>UI: Hien thi Chip goi y Hang muc
    CD->>UI: Click chon Hang muc va An Tao Su kien
    UI->>API: POST /api/chi-doan/su-kien
    API->>DB: INSERT SuKien voi Trang thai CHO_DUYET
    DB-->>UI: Bao tao thanh cong va Gui Mail Notification cho BTV
    
    Note over BTV, API: Admin vao He thong Duyet
    BTV->>UI: Xem ds CHO_DUYET va Bam DUYET
    UI->>API: PUT /api/admin/su-kien/id/duyet
    API->>DB: UPDATE SuKien thanh DA_DUYET
    API->>DB: INSERT GhiChuDuyet Log luu vet
    DB-->>UI: Xac nhan xong va thong bao cho Chi doan
```

### 4.2. Luồng 2: Quy trình Điểm danh đa phương thức (Check-in System)

Hệ thống cho phép Sinh viên check-in tốc độ cao mà không gây nghẽn mạng do ghi đè dữ liệu.

```mermaid
sequenceDiagram
    autonumber
    participant SV as Sinh vien hoac Can bo
    participant Scan as Thiet bi Quet Camera
    participant API as API Server
    participant DB as Database

    SV->>Scan: Dua the SV Barcode hoac Quet QR Code
    Scan->>API: Gui Request Check-in kem MSSV va EventID
    API->>DB: Truy van thong tin SinhVien qua MSSV
    
    alt Neu chua co SV trong DB
        API->>DB: Tu dong tao ho so SinhVien moi Lazy Init
    end
    
    API->>DB: Kiem tra DiemDanh Transaction
    
    alt Da diem danh roi
        DB-->>API: Tra ve loi Bi trung lap luot
        API-->>Scan: Hien thi canh bao DO
    else Lan dau diem danh
        API->>DB: INSERT DiemDanh record moi
        DB-->>API: Success Code 200
        API-->>Scan: Canh bao XANH Don SV vao hoi truong
    end
```

### 4.3. Luồng 3: Vòng đời Trạng thái Sự kiện (Event State Machine)

Thiết kế máy trạng thái hoàn chỉnh cho một sự kiện từ lúc khởi tạo đến khi hoàn thành.

```mermaid
stateDiagram-v2
    [*] --> CHO_DUYET: Chi Doan tao su kien moi
    CHO_DUYET --> DA_DUYET: Admin phe duyet
    CHO_DUYET --> TU_CHOI: Admin tu choi
    CHO_DUYET --> YEU_CAU_SUA: Admin yeu cau chinh sua
    YEU_CAU_SUA --> CHO_DUYET: Chi Doan cap nhat va gui lai
    TU_CHOI --> [*]: Ket thuc
    DA_DUYET --> DANG_DIEN_RA: Den thoi gian bat dau
    DANG_DIEN_RA --> DA_KET_THUC: Het thoi gian
    DA_KET_THUC --> [*]: Luu tru va Bao cao
```

---

## 5. Cấu trúc Module Thư mục Code (Project Folder Structure)

Thiết kế kiến trúc code hướng module theo triết lý App Router của môi trường Next.js.
```text
doan-khoa-app/
├── prisma/
│   ├── schema.prisma         # Đặc tả Schema cơ sở dữ liệu (Source of Truth)
│   └── migrations/           # Lịch sử đồng bộ DB
├── src/
│   ├── app/
│   │   ├── (auth)/           # Module đăng nhập, cấp token
│   │   ├── admin/            # [MODULE DOAN KHOA]
│   │   │   ├── su-kien/      # Quản trị xét duyệt / Báo cáo sự kiện
│   │   │   ├── chi-doan/     # Quản lý danh sách các chi đoàn
│   │   │   └── hoc-ky/       # Cấu hình học kỳ và năm học
│   │   ├── chi-doan/         # [MODULE CHI DOAN CƠ SỞ]
│   │   │   ├── su-kien/      # Khởi tạo, chỉnh sửa, điểm danh sự kiện của Chi đoàn
│   │   │   └── lich/         # Xem lịch trình hoạt động toàn khoa
│   │   └── api/              # [BACKEND & LOGIC CONTROLLERS]
│   │       ├── admin/        # RESTful API cho Admin
│   │       ├── chi-doan/     # RESTful API cho Chi đoàn
│   │       └── webhooks/     # API cho tích hợp hệ thống/AI bên ngoài
│   ├── components/           # UI Components chia sẻ chung (Buttons, Modals, Forms)
│   └── lib/                  # Utilities (Prisma Client, Auth config, Gemini Engine)
└── package.json
```

---

## 6. Sơ đồ Tích hợp API với Hệ thống Trường (Integration Blueprint)

Blueprint dự kiến cho việc đồng bộ thông tin giữa hệ thống Đoàn Khoa và các Cổng thông tin đào tạo nội bộ cấp trường đại học.

```mermaid
graph LR
    subgraph DoanKhoa_System["He thong Doan Khoa"]
        DK_API["RESTful API v1"]
        DK_DB[("PostgreSQL")]
    end
    
    subgraph University_Systems["He thong Truong Dai hoc"]
        Portal["Cong Thong tin Dao tao"]
        SIS["He thong Quan ly Sinh vien"]
        RenLuyen["He thong Cham diem Ren luyen"]
    end

    Portal -->|"OAuth 2.0 SSO"| DK_API
    SIS -->|"Webhook dong bo Sinh vien moi"| DK_API
    DK_API -->|"API dong bo diem danh"| RenLuyen
    DK_API <--> DK_DB
```

**Chi tiết các kết nối:**

| Kênh tích hợp | Giao thức | Mô tả |
|:---|:---|:---|
| **SSO Login** | OAuth 2.0 / OpenID Connect | SV và GV đăng nhập bằng email `@edu.vn` của trường |
| **Đồng bộ Sinh viên** | REST Webhook | Tự động lấy danh sách SV nhập học mới mỗi đầu năm |
| **Xuất Điểm Rèn luyện** | REST API + JWT | Đẩy kết quả tham gia hoạt động sang hệ thống chấm điểm chung |

---

## 7. Tóm lược Ưu điểm Cấu trúc (Architectural Highlights)
*   **Decoupled and Scalable:** Giao diện tách biệt theo từng `role` người dùng, API được chia nhỏ endpoint rõ ràng, dễ dàng bảo trì hoặc mở rộng thêm cho các cấp bộ Đoàn cao hơn (Ví dụ: Đoàn Trường).
*   **Traceability (Tính truy vết):** Bảng `LichSuSuKien` và `GhiChuDuyet` lưu lại mọi hoạt động thay đổi nội dung kế hoạch (Change Logs), đảm bảo tính minh bạch tuyệt đối giữa Đoàn Khoa và Sinh viên tổ chức.
*   **Real-time Ready:** Các thành phần lõi đều được thiết kế chờ sẵn cho kiến trúc tương tác thời gian thực nếu về sau cần nâng cấp hiển thị số lượng người đến sự kiện liên tục (Live Counter).
*   **AI-Powered:** Tích hợp trí tuệ nhân tạo từ giai đoạn khởi tạo sự kiện, giúp giảm thiểu sai sót phân loại và tăng tốc quy trình lập kế hoạch.
