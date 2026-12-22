# IFS Cloud — Migration Database (lý thuyết + thực hành)

> **File tự học riêng cho chủ đề "migration DB"** trong IFS Cloud 26R1. Lý thuyết và bài lab nằm chung trong file này.
> File này bổ sung cho bộ notes chính:
> - [IFS_Theory.md](IFS_Theory.md): lý thuyết DEV-01 → DEV-08
> - [IFS_Practice.md](IFS_Practice.md): lab DEV-01 → DEV-08
>
> | Module (đề xuất thêm vào Excel) | Năng lực cần đạt | Kiến thức/Kỹ năng | Nguồn chính |
> |---|---|---|---|
> | DEV-09 DB / Data Migration | Đổi được cấu trúc DB an toàn khi nâng cấp, và nạp được dữ liệu cũ vào IFS qua business logic | `.cdb`/`.upg`; Delivery Continuity; EBR; `.ddlsource`/`.xetrigger`/`.dmlsource`; Migration Job; Data Migration Manager | Base Server Development › Developing Code for Delivery Continuity; Administration › Data Management |
>
> **Mới bắt đầu, chưa có môi trường, cần vào dự án sớm:** đọc [0.5 Lộ trình học nhanh](#05-lộ-trình-học-nhanh-chưa-có-môi-trường) trước, phần còn lại dùng để tra cứu.
>
> **Ký hiệu** (giống IFS_Theory.md):
> - 📘 **Có nguồn**: lấy từ docs.ifs.com bản 26R1 (hoặc bản ghi rõ). Link ở [cuối file](#nguồn).
> - 🧠 **Kiến thức chung / tự dựng**: chưa đối chiếu được với trang IFS, hoặc là ví dụ tự viết. **Phải đối chiếu** với code thật trong repo dự án.
> - ⚠️ Điểm dễ sai.
> - ✅ Kết quả cần thấy (trong lab).
>
> **Về code mẫu:** các dòng chính (tên procedure, tham số, `@CodeRegistration`…) chép từ trang how-to 26R1 📘. Phần "khung" bao quanh (`DECLARE … BEGIN … END`, khai báo biến) là 🧠 tự ghép lại cho chạy được. Trước khi dùng thật, **mở một file `.ddlsource` / `.dmlsource` có sẵn trong repo** và copy đúng khung của dự án.

---

## Mục lục

**Phần 0 — Bức tranh chung**
- [0.1 "Migration DB" trong IFS có 3 nghĩa](#01-migration-db-trong-ifs-có-3-nghĩa)
- [0.2 Cần biết gì trước khi học phần này](#02-cần-biết-gì-trước-khi-học-phần-này)
- [0.3 Những câu phải hỏi team trước](#03-những-câu-phải-hỏi-team-trước)
- [0.4 Thứ tự học gợi ý](#04-thứ-tự-học-gợi-ý)
- [0.5 Lộ trình học nhanh (chưa có môi trường)](#05-lộ-trình-học-nhanh-chưa-có-môi-trường)

**Phần R — Ôn nhanh kiến thức đã học**
- [R1. Entity sinh ra gì trong database](#r1-entity-sinh-ra-gì-trong-database)
- [R2. Attribute: flag, kiểu dữ liệu, khóa](#r2-attribute-flag-kiểu-dữ-liệu-khóa)
- [R3. Generate → Deploy và thứ tự deploy](#r3-generate--deploy-và-thứ-tự-deploy)
- [R4. Ba thế hệ file thay đổi cấu trúc](#r4-ba-thế-hệ-file-thay-đổi-cấu-trúc)
- [R5. CRUD: `New__`, `Modify__`, `attr_`, `action_`](#r5-crud-new__-modify__-attr_-action_)
- [R6. Business rule đặt ở đâu và báo lỗi](#r6-business-rule-đặt-ở-đâu-và-báo-lỗi)
- [R7. Delivery: code đi từ branch đến PRD](#r7-delivery-code-đi-từ-branch-đến-prd)
- [R8. Rollback và sửa dữ liệu sau khi đã lên môi trường](#r8-rollback-và-sửa-dữ-liệu-sau-khi-đã-lên-môi-trường)
- [R9. Configuration và ACP](#r9-configuration-và-acp)
- [R10. Service Update và Release Update](#r10-service-update-và-release-update)

**Phần A — Đổi cấu trúc DB (schema migration)**
- [A1. Vì sao cần script nâng cấp](#a1-vì-sao-cần-script-nâng-cấp)
- [A2. Cách cổ điển: `.cdb`, `.upg`, `.sql` và `deploy.ini`](#a2-cách-cổ-điển-cdb-upg-sql-và-deployini)
- [A3. Kiến thức Oracle nền: EBR](#a3-kiến-thức-oracle-nền-ebr)
- [A4. Delivery Continuity: IFS dùng EBR thế nào](#a4-delivery-continuity-ifs-dùng-ebr-thế-nào)
- [A5. Mẫu chung "Mở rộng → Chuyển dữ liệu → Thu gọn"](#a5-mẫu-chung-mở-rộng--chuyển-dữ-liệu--thu-gọn)
- [A6. Công thức 1: Sửa dữ liệu (Patch Data)](#a6-công-thức-1-sửa-dữ-liệu-patch-data)
- [A7. Công thức 2: Thêm cột bắt buộc](#a7-công-thức-2-thêm-cột-bắt-buộc)
- [A8. Công thức 3: Đổi kiểu dữ liệu cột](#a8-công-thức-3-đổi-kiểu-dữ-liệu-cột)
- [A9. Công thức 4: Đổi khóa chính](#a9-công-thức-4-đổi-khóa-chính)
- [A10. Công thức 5: Bỏ cột, bỏ bảng, bỏ cột bắt buộc](#a10-công-thức-5-bỏ-cột-bỏ-bảng-bỏ-cột-bắt-buộc)
- [A11. Chuyển dự án cũ sang EBR / Delivery Continuity](#a11-chuyển-dự-án-cũ-sang-ebr--delivery-continuity)
- [A12. Checklist và lỗi thường gặp](#a12-checklist-và-lỗi-thường-gặp)

**Phần B — Data Migration tool (Migration Job)**
- [B1. Data Migration là gì](#b1-data-migration-là-gì)
- [B2. Dữ liệu đi qua business logic thế nào](#b2-dữ-liệu-đi-qua-business-logic-thế-nào)
- [B3. Cấu trúc một Migration Job](#b3-cấu-trúc-một-migration-job)
- [B4. Các loại migration và procedure](#b4-các-loại-migration-và-procedure)
- [B5. Chạy job, xử lý lỗi, chạy lại](#b5-chạy-job-xử-lý-lỗi-chạy-lại)
- [B6. Ví dụ đầu-cuối: nạp danh sách Movie từ file CSV](#b6-ví-dụ-đầu-cuối-nạp-danh-sách-movie-từ-file-csv)

**Phần C — Data Migration Manager (DMM)**
- [C1. DMM là gì, khác Migration Job ở đâu](#c1-dmm-là-gì-khác-migration-job-ở-đâu)
- [C2. Luồng dữ liệu qua các container](#c2-luồng-dữ-liệu-qua-các-container)
- [C3. Deploy, bảo mật, lập lịch](#c3-deploy-bảo-mật-lập-lịch)

**Phần D — Chọn công cụ nào**
- [D1. Bảng quyết định](#d1-bảng-quyết-định)

**Phần E — Thực hành**
- [Lab M.0 Thử EBR bằng Oracle thuần (không cần IFS)](#lab-m0-thử-ebr-bằng-oracle-thuần-không-cần-ifs)
- [Lab M.1 Dự án đang dùng cách nào?](#lab-m1-dự-án-đang-dùng-cách-nào)
- [Lab M.2 (cổ điển) Thêm cột `C_` bằng `.cdb`](#lab-m2-cổ-điển-thêm-cột-c_-bằng-cdb)
- [Lab M.3 (Delivery Continuity) Thêm cột bắt buộc](#lab-m3-delivery-continuity-thêm-cột-bắt-buộc)
- [Lab M.4 (Delivery Continuity) Sửa dữ liệu Budget](#lab-m4-delivery-continuity-sửa-dữ-liệu-budget)
- [Lab M.5 (Delivery Continuity) Dọn cột cũ](#lab-m5-delivery-continuity-dọn-cột-cũ)
- [Lab M.6 Migration Job: nạp Movie từ CSV](#lab-m6-migration-job-nạp-movie-từ-csv)
- [Lab M.7 Chuyển Migration Job sang môi trường khác](#lab-m7-chuyển-migration-job-sang-môi-trường-khác)
- [Lab M.8 (tùy chọn) Dạo một vòng DMM](#lab-m8-tùy-chọn-dạo-một-vòng-dmm)

**Phần F — Ôn tập**
- [F1. Tự đánh giá](#f1-tự-đánh-giá)
- [F2. Câu hỏi tự kiểm tra (có đáp án)](#f2-câu-hỏi-tự-kiểm-tra-có-đáp-án)
- [F3. Bảng thuật ngữ](#f3-bảng-thuật-ngữ)
- [Nguồn](#nguồn)

---

# Phần 0 — Bức tranh chung

> 📖 **Tóm tắt cả phần bằng một câu chuyện**
> Dự án Movie đã chạy production được một năm. Ba việc xảy ra cùng tuần:
> 1. Khách hàng muốn thêm cột **Language bắt buộc** cho Movie, nhưng bảng đã có 2 triệu dòng. → Đây là **đổi cấu trúc DB** (Phần A).
> 2. Phát hiện cột **Budget** lưu sai đơn vị (nghìn thay vì đồng), phải sửa toàn bộ dữ liệu cũ khi deploy. → Đây cũng là Phần A (**Patch Data**).
> 3. Công ty mua lại một hãng phim khác, cần **nạp 5.000 phim từ file Excel** của hệ thống cũ vào IFS. → Đây là **Data Migration** (Phần B), hoặc **DMM** (Phần C) nếu là cả một dự án chuyển đổi lớn.
>
> Cả ba đều được gọi chung là "migration", nhưng công cụ, người làm và rủi ro khác nhau hoàn toàn.

## 0.1 "Migration DB" trong IFS có 3 nghĩa

> 💡 **Nói đơn giản**
> - **Đổi cấu trúc** = sửa "cái khuôn" (bảng, cột, khóa). Developer làm, đi theo code và delivery.
> - **Data Migration** = đổ "nội dung" từ hệ thống khác vào khuôn có sẵn. Làm trên màn hình IFS, không cần deliver code.
> - **DMM** = cả một "nhà máy" xử lý dữ liệu cũ: làm sạch, lọc trùng, đổi mã, rồi mới đổ vào.

| Nhóm | Là gì | Ai làm | Đi theo | Giống bên .NET |
|---|---|---|---|---|
| **A. Đổi cấu trúc DB** | Script thêm/sửa/bỏ cột, bảng, index, khóa; sửa dữ liệu kèm theo | Developer | Code → delivery → deploy | **EF Core migration** (`Up()` + SQL sửa dữ liệu) |
| **B. Data Migration tool** (Migration Job) | Nạp dữ liệu từ file / bảng / Excel vào IFS **qua business logic** | Consultant hoặc developer | Cấu hình trên màn hình | Tool import gọi qua domain service (không insert thẳng DB) |
| **C. Data Migration Manager (DMM)** | Công cụ độc lập cho cả dự án chuyển đổi: lưu, làm sạch, lọc trùng, chuyển đổi, deploy sang nhiều môi trường | Đội migration, nghiệp vụ là chính | Workflow trong DMM | Một nền tảng ETL/MDM riêng |

Ngoài ra còn nghĩa thứ tư: **nâng cấp cả hệ thống** (Service Update / Release Update, hoặc từ IFS Apps 10 lên Cloud). Việc này do IFS và đội hạ tầng làm, developer chỉ cần biết code tùy biến của mình chạy đúng sau nâng cấp (xem [IFS_Theory.md mục 71](IFS_Theory.md#71-cập-nhật-phiên-bản-service-update-và-release-update)).

## 0.2 Cần biết gì trước khi học phần này

> 💡 **Nói đơn giản**
> - **Không cần học thêm module IFS nào.** DEV-01 → DEV-08 đã đủ nền. Chỉ cần **ôn lại** khoảng 10 mục, đã được tóm tắt sẵn trong [Phần R](#phần-r--ôn-nhanh-kiến-thức-đã-học) ngay bên dưới.
> - Thứ **còn thiếu** chủ yếu là **kiến thức Oracle** (EBR, constraint, cập nhật số lượng lớn), không phải kiến thức IFS. Phần này đã được gói vào Phần A.
> - Mục quan trọng nhất cần ôn: **R5 (CRUD và `attr_`)**. Migration Job thực chất chỉ ghép dữ liệu nguồn thành `attr_` rồi gọi `New__` / `Modify__`. Nắm chắc R5 thì Phần B, C đọc rất nhanh.

### 0.2.1 Phần đã học: chỉ cần ôn lại vài mục

| Dùng cho | Cần ôn | Ôn nhanh tại | Bản đầy đủ |
|---|---|---|---|
| **A. Đổi cấu trúc DB** | Entity sinh ra bảng `_TAB`, view, package `_API` | [R1](#r1-entity-sinh-ra-gì-trong-database) | [IFS_Theory.md mục 11.5](IFS_Theory.md#115-đối-tượng-database-được-sinh-) |
| | Attribute, flag (`AMIUL`…), kiểu dữ liệu, `key` | [R2](#r2-attribute-flag-kiểu-dữ-liệu-khóa) | [mục 12](IFS_Theory.md#12-attribute) |
| | Generate → Deploy, thứ tự "bảng trước, package sau" | [R3](#r3-generate--deploy-và-thứ-tự-deploy) | [mục 6](IFS_Theory.md#6-luồng-generate--deploy) |
| | `.cre` / `.cdb` / `.ddlsource`, tiền tố `C_`, Dbchange | [R4](#r4-ba-thế-hệ-file-thay-đổi-cấu-trúc) | [mục 7](IFS_Theory.md#7-thay-đổi-cấu-trúc-db-cre--cdb--ddlsource), [19.2](IFS_Theory.md#192-dbchange-) |
| | Delivery, Build Place, luật áp delivery | [R7](#r7-delivery-code-đi-từ-branch-đến-prd) | [mục 66](IFS_Theory.md#66-luồng-code-từ-topic-branch-đến-production) |
| | Rollback, corrective delivery, obsolete | [R8](#r8-rollback-và-sửa-dữ-liệu-sau-khi-đã-lên-môi-trường) | [mục 68](IFS_Theory.md#68-rollback-và-sửa-lỗi-sau-khi-đã-lên-môi-trường) |
| | Service Update / Release Update | [R10](#r10-service-update-và-release-update) | [mục 71](IFS_Theory.md#71-cập-nhật-phiên-bản-service-update-và-release-update) |
| **B. Migration Job** | **`New__` / `Modify__`, chuỗi `attr_`, `action_`** (quan trọng nhất) | [R5](#r5-crud-new__-modify__-attr_-action_) | [mục 16](IFS_Theory.md#16-crud-code-sinh-ra-và-luồng-xử-lý) |
| | Business rule chạy ở đâu (migration chạy qua đúng chỗ này) | [R6](#r6-business-rule-đặt-ở-đâu-và-báo-lỗi) | [mục 17](IFS_Theory.md#17-business-rules-viết-ở-đâu-viết-thế-nào) |
| | Luồng configuration giữa các môi trường (ACP) | [R9](#r9-configuration-và-acp) | [mục 67](IFS_Theory.md#67-luồng-cấu-hình-configuration-đi-qua-các-môi-trường-thế-nào) |
| **C. DMM** | Chủ yếu là thao tác nghiệp vụ trên màn hình; chỉ cần hiểu `New__` / `Modify__` như nhóm B | [R5](#r5-crud-new__-modify__-attr_-action_) | [mục 16](IFS_Theory.md#16-crud-code-sinh-ra-và-luồng-xử-lý) |

### 0.2.2 Phần chưa có trong notes: cần học thêm (chủ yếu cho nhóm A)

| Kiến thức | Vì sao cần | Mức độ | Học ở |
|---|---|---|---|
| **Oracle EBR**: edition, editioning view, editionable và non-editionable | Toàn bộ cơ chế `.ddlsource` / `_RTB` / `_$1` của Delivery Continuity dựa trên nó | **Bắt buộc** nếu dự án bật Delivery Continuity | [A3](#a3-kiến-thức-oracle-nền-ebr), [Lab M.0](#lab-m0-thử-ebr-bằng-oracle-thuần-không-cần-ifs) |
| **Cross-edition trigger** (forward và reverse) | Hiểu `.xetrigger` làm gì; vì sao DDL và XET chung ID | Bắt buộc, đi cùng EBR | [A3](#a3-kiến-thức-oracle-nền-ebr), [A10](#a10-công-thức-5-bỏ-cột-bỏ-bảng-bỏ-cột-bắt-buộc) |
| **Constraint Oracle**: PK, unique index, `NOVALIDATE` / `VALIDATE`, NOT NULL | Hiểu 3 giai đoạn đổi PK; vì sao điền dữ liệu trước rồi mới `Mark_Column_Not_Null#` | Nên có | [A7](#a7-công-thức-2-thêm-cột-bắt-buộc), [A9](#a9-công-thức-4-đổi-khóa-chính) |
| **Cập nhật số lượng lớn**: chia chunk, commit, lock, undo | Vì sao docs bắt dùng `Run_Chunk_Update#` thay vì một câu `UPDATE` lớn | Nên có | [A6](#a6-công-thức-1-sửa-dữ-liệu-patch-data) |
| **Làm sạch dữ liệu, lọc trùng, mapping mã cũ → mã mới** | Nghiệp vụ chính của DMM | Chỉ khi tham gia dự án go-live / chuyển đổi dữ liệu | [Phần C](#phần-c--data-migration-manager-dmm) |

Tài liệu EBR tốt nhất là docs Oracle: chương *"Using Edition-Based Redefinition"* trong *Oracle Database Development Guide*. Đọc phần khái niệm khoảng 1–2 tiếng là đủ để hiểu docs của IFS.

## 0.3 Những câu phải hỏi team trước

| # | Câu hỏi | Vì sao quan trọng |
|---|---|---|
| 1 | Dự án có bật **Delivery Continuity** (component **FNDNZD**, cập nhật gần như không dừng hệ thống) không? | **Có** → học kỹ A3–A11, dùng `.ddlsource`/`.xetrigger`/`.dmlsource`. **Không** → chủ yếu dùng A2 (`.cdb`/`.upg`). |
| 2 | Database đã **EBR-compliant** chưa (bảng thật là `_RTB` hay vẫn `_TAB`)? | Quyết định DDL viết vào tên bảng nào (A11). |
| 3 | Repo có sẵn file `.cdb`, `.upg`, `.ddlsource`, `.dmlsource` nào? | **Copy khung từ file có sẵn**, đừng tự viết từ đầu. |
| 4 | Dữ liệu cũ được nạp bằng **Migration Job**, **DMM**, hay script riêng? | Chọn Phần B hay C. |
| 5 | Ai được quyền chạy Migration Job trên PROD? Job được chuyển giữa các môi trường bằng cách nào? | Lab M.7. |

Có thể kiểm tra nhanh câu 1–2 bằng SQL trên DB dev (🧠, cần quyền đọc dictionary):
```sql
-- Bảng thật của Movie tên gì? Có _RTB là đã EBR
SELECT object_name, object_type
FROM   user_objects
WHERE  object_name IN ('MOVIE_TAB', 'MOVIE_RTB');
-- MOVIE_TAB = VIEW và MOVIE_RTB = TABLE  → đã EBR
-- MOVIE_TAB = TABLE                       → chưa EBR

-- User có bật edition không
SELECT username, editions_enabled FROM all_users WHERE username = USER;
```

## 0.4 Thứ tự học gợi ý

> 💡 **Nói đơn giản**: ôn nền → hỏi team một câu quyết định khối lượng học → học đúng nhánh của dự án → học nạp dữ liệu khi được giao.

```
 ① Ôn Phần R (R1–R6 trước, R7–R10 sau)           ~ nửa ngày
        │
 ② Lab M.1 + hỏi team: dự án có bật Delivery Continuity (FNDNZD) không?
        │
        ├── CÓ ──► A3 + Lab M.0 (EBR) ──► A4, A5 ──► A6 → A7 → A8 → A9 → A10 ──► Lab M.3 → M.4 → M.5 ──► A11, A12
        │
        └── KHÔNG ► A1, A2 ──► Lab M.2 ──► A12   (đọc lướt A3–A11 để biết, vì dự án có thể chuyển sau này)
        │
 ③ Khi được giao nạp dữ liệu: Phần B ──► Lab M.6 → M.7
        │
 ④ Khi có dự án chuyển đổi lớn: Phần C ──► Lab M.8
        │
 ⑤ Phần D (chọn công cụ) + Phần F (tự đánh giá, câu hỏi)
```

| Tình huống của bạn | Đọc tối thiểu | Lab tối thiểu |
|---|---|---|
| Dự án **không** bật Delivery Continuity, chỉ sửa cấu trúc | R1–R4, R7, R8, A1, A2, A12 | M.1, M.2 |
| Dự án **có** bật Delivery Continuity | R1–R4, R7, R8, R10, A1–A12 | M.0, M.1, M.3, M.4, M.5 |
| Được giao nạp dữ liệu cũ | R5, R6, R9, Phần B, D | M.6, M.7 |
| Tham gia dự án go-live / chuyển đổi lớn | R5, R6, Phần B, C, D | M.6, M.8 |

Chưa có môi trường IFS, hoặc cần vào dự án càng sớm càng tốt: theo lộ trình rút gọn ở [0.5](#05-lộ-trình-học-nhanh-chưa-có-môi-trường).

## 0.5 Lộ trình học nhanh (chưa có môi trường)

> 💡 **Nói đơn giản**
> - **Học theo việc sẽ phải làm**, không học theo thứ tự file. Khoảng 20% nội dung dưới đây đủ cho 80% task migration.
> - Chưa có môi trường IFS: chỉ **Lab M.0** làm thật được (Oracle trên Docker). Các lab M.2–M.8 làm **"trên giấy"**: tự đoán kết quả, rồi mở đáp án đối chiếu ([0.5.4](#054-lab-trên-giấy-thay-cho-m2m8)).
> - Mục tiêu sau khoảng **5 buổi** (mỗi buổi 2–3 tiếng): đọc hiểu được script migration của team, trao đổi được với senior, và nhận được task nhỏ đầu tiên.
> - Phần còn lại của file dùng để **tra cứu** khi gặp tình huống cụ thể.

### 0.5.1 Bốn ý cốt lõi

Nắm 4 ý này là nắm khung của toàn bộ chủ đề. Mọi mục khác chỉ là chi tiết của một trong 4 ý.

| # | Ý cốt lõi | Hiểu bằng một câu | Chi tiết |
|---|---|---|---|
| ① | **"Migration DB" là 1 trong 3 việc** | Nhận task thì hỏi trước: đổi **cái khuôn** (bảng, cột, khóa → Phần A), đổ **nội dung** vào khuôn (Migration Job → Phần B), hay cả **nhà máy** chuyển đổi dữ liệu (DMM → Phần C)? | [0.1](#01-migration-db-trong-ifs-có-3-nghĩa), [D1](#d1-bảng-quyết-định) |
| ② | **Không bao giờ ghi thẳng vào bảng** | Dữ liệu luôn đi qua `New__` / `Modify__` của entity, nên mọi kiểm tra nghiệp vụ vẫn chạy. Nạp dữ liệu bị lỗi thì gần như luôn là **lỗi nghiệp vụ** (thiếu trường bắt buộc, giá trị sai, thiếu basic data), không phải lỗi SQL. | [R5](#r5-crud-new__-modify__-attr_-action_), [R6](#r6-business-rule-đặt-ở-đâu-và-báo-lỗi), [B2](#b2-dữ-liệu-đi-qua-business-logic-thế-nào) |
| ③ | **Script phải chạy lại được, và không xóa ngay** | Luôn theo thứ tự **thêm cái mới → chép dữ liệu → bỏ cái cũ sau**. Cột cũ chỉ đánh dấu bỏ rồi đổi tên `OBSOLETE$...`, không `DROP`. Câu tự hỏi thường trực: *"chạy 2 lần thì sao?"* | [A2](#a2-cách-cổ-điển-cdb-upg-sql-và-deployini), [A5](#a5-mẫu-chung-mở-rộng--chuyển-dữ-liệu--thu-gọn), [A10](#a10-công-thức-5-bỏ-cột-bỏ-bảng-bỏ-cột-bắt-buộc) |
| ④ | **EBR = bản cũ và bản mới chạy song song** | Bảng thật là `_RTB`, còn `_TAB` chỉ là view. Trigger giữ cho 2 phiên bản đồng bộ trong lúc nâng cấp. Chỉ bắt buộc phải hiểu sâu khi dự án bật Delivery Continuity. | [A3](#a3-kiến-thức-oracle-nền-ebr), [A4](#a4-delivery-continuity-ifs-dùng-ebr-thế-nào), [Lab M.0](#lab-m0-thử-ebr-bằng-oracle-thuần-không-cần-ifs) |

✅ **Tự kiểm tra:** nói lại được 4 ý trên bằng lời của mình, mỗi ý kèm một ví dụ Movie, mà không nhìn bảng. Chỗ nào nói vấp là chỗ chưa hiểu.

### 0.5.2 Đọc gì trước, bỏ qua gì lúc đầu

| Ưu tiên | Đọc | Bỏ qua lúc đầu (đọc khi gặp) |
|---|---|---|
| 🔴 **Phải biết** | [0.1](#01-migration-db-trong-ifs-có-3-nghĩa), [D1](#d1-bảng-quyết-định), [R5](#r5-crud-new__-modify__-attr_-action_), [R6](#r6-business-rule-đặt-ở-đâu-và-báo-lỗi) | Các mục R còn lại: chỉ đọc ô 💡 và dòng 🔗 |
| 🔴 **Phải biết** | [A2](#a2-cách-cổ-điển-cdb-upg-sql-và-deployini), [A5](#a5-mẫu-chung-mở-rộng--chuyển-dữ-liệu--thu-gọn), [A6](#a6-công-thức-1-sửa-dữ-liệu-patch-data) (Patch Data), [A7](#a7-công-thức-2-thêm-cột-bắt-buộc) (thêm cột bắt buộc), [A12](#a12-checklist-và-lỗi-thường-gặp) (bảng lỗi) | [A8](#a8-công-thức-3-đổi-kiểu-dữ-liệu-cột) đổi kiểu, [A9](#a9-công-thức-4-đổi-khóa-chính) đổi khóa chính, [A11](#a11-chuyển-dự-án-cũ-sang-ebr--delivery-continuity) chuyển sang EBR |
| 🔴 **Phải biết** | [B2](#b2-dữ-liệu-đi-qua-business-logic-thế-nào), [B5](#b5-chạy-job-xử-lý-lỗi-chạy-lại), [B6](#b6-ví-dụ-đầu-cuối-nạp-danh-sách-movie-từ-file-csv) (ví dụ CSV có dòng lỗi) | [B4](#b4-các-loại-migration-và-procedure) chi tiết các loại job, Export/Import, Internal Replication |
| 🟡 **Nên làm** | [A3](#a3-kiến-thức-oracle-nền-ebr) + [Lab M.0](#lab-m0-thử-ebr-bằng-oracle-thuần-không-cần-ifs) trên Docker | |
| ⚪ **Để sau** | | [Phần C](#phần-c--data-migration-manager-dmm) (DMM) nếu dự án không dùng; tên procedure đánh dấu ⚠️ chưa xác minh |

### 0.5.3 Lịch 5 buổi

| Buổi | Đọc / làm | Sản phẩm cuối buổi |
|---|---|---|
| 1 | [0.1](#01-migration-db-trong-ifs-có-3-nghĩa), [D1](#d1-bảng-quyết-định), [R5](#r5-crud-new__-modify__-attr_-action_), [R6](#r6-business-rule-đặt-ở-đâu-và-báo-lỗi). **Gửi team các câu ở [0.3](#03-những-câu-phải-hỏi-team-trước)** | Nói lại được 4 ý cốt lõi ([0.5.1](#051-bốn-ý-cốt-lõi)); đã gửi câu hỏi cho team |
| 2 | [A3](#a3-kiến-thức-oracle-nền-ebr) + [Lab M.0](#lab-m0-thử-ebr-bằng-oracle-thuần-không-cần-ifs) | Thấy tận mắt 2 session ở 2 edition đọc ra dữ liệu khác nhau trên cùng một bảng |
| 3 | [A2](#a2-cách-cổ-điển-cdb-upg-sql-và-deployini), [A5](#a5-mẫu-chung-mở-rộng--chuyển-dữ-liệu--thu-gọn), [A6](#a6-công-thức-1-sửa-dữ-liệu-patch-data), [A7](#a7-công-thức-2-thêm-cột-bắt-buộc), [A12](#a12-checklist-và-lỗi-thường-gặp) + lab trên giấy M.2–M.5 | Các dòng "thêm cột", "sửa dữ liệu", "bỏ cột" trong cheat sheet của mình ([0.5.5](#055-cheat-sheet-gặp-task-x-thì-làm-y)) |
| 4 | [B2](#b2-dữ-liệu-đi-qua-business-logic-thế-nào), [B5](#b5-chạy-job-xử-lý-lỗi-chạy-lại), [B6](#b6-ví-dụ-đầu-cuối-nạp-danh-sách-movie-từ-file-csv) + lab trên giấy M.6 | Giải thích được vì sao dòng 1003, 1004, 1005 lỗi và mỗi lỗi do tầng nào chặn |
| 5 | Đọc lướt A8–A10 (và [C1](#c1-dmm-là-gì-khác-migration-job-ở-đâu) nếu dự án dùng DMM). Làm [F2](#f2-câu-hỏi-tự-kiểm-tra-có-đáp-án) **không mở đáp án** | Cheat sheet hoàn chỉnh; danh sách câu F2 còn sai để đọc lại |

Nếu team đã trả lời câu hỏi ở 0.3 trước buổi 3:
- **Không** bật Delivery Continuity → buổi 3 tập trung [A2](#a2-cách-cổ-điển-cdb-upg-sql-và-deployini) + lab trên giấy M.2, đọc lướt A5–A7.
- **Có** bật Delivery Continuity → buổi 3 tập trung A5–A7 + lab trên giấy M.3–M.5.
- Dự án chỉ cần **nạp dữ liệu** → rút gọn buổi 2–3, dồn thời gian cho Phần B.

### 0.5.4 Lab trên giấy (thay cho M.2–M.8)

Cách làm: đọc đề lab ở Phần E, **trả lời câu hỏi bằng giấy hoặc bằng lời trước**, rồi mới mở đáp án. Đánh dấu lại những lab chỉ mới làm trên giấy, để làm lại thật khi có môi trường.

<details><summary>Lab M.2 (cổ điển): ① Vì sao lệnh <code>UPDATE</code> không được đặt trong <code>.cdb</code>? ② Chạy file <code>.sql</code> lần 2 thì dữ liệu có đổi không? ③ Deploy theo thứ tự nào?</summary>

1. Quy tắc 📘: `.cdb` **không chứa DML**. Sửa dữ liệu đặt trong file `.sql` hoặc `.upg`, khai báo trong `deploy.ini` mục `[ComponentUpgrade]`.
2. Không đổi, vì có `WHERE c_language IS NULL`: lần 2 không còn dòng nào thỏa điều kiện.
3. `.cdb` trước (có cột), rồi entity / package (code dùng cột), cuối cùng `.sql` (điền dữ liệu).
</details>

<details><summary>Lab M.3 (Delivery Continuity, thêm cột bắt buộc): ① Vì sao không tạo cột NOT NULL ngay ở <code>.ddlsource</code>? ② Quên viết <code>.xetrigger</code> thì chuyện gì xảy ra? ③ Đặt <code>@CodeRegistration</code> thế nào cho 3 file?</summary>

1. Dòng cũ chưa có giá trị, và code cũ (vẫn chạy trong lúc Apply) không biết điền cột mới. Tạo NOT NULL ngay thì lỗi.
2. Dòng do **code cũ** thêm trong lúc nâng cấp sẽ có `C_LANGUAGE` = NULL. `Mark_Column_Not_Null#` gặp dòng NULL sẽ lỗi, hoặc dữ liệu bị thiếu.
3. `.ddlsource` và `.xetrigger` **cùng một ID**; `.dmlsource` dùng **ID riêng** (quy định 📘 của IFS).
</details>

<details><summary>Lab M.4 (Patch Data Budget): ① Chạy lại DML lần 2, Budget có bị nhân 1000 thêm lần nữa không? ② Sau Apply, cột <code>BUDGET</code> cũ còn không? ③ Rule "Budget không âm" có phải sửa không?</summary>

1. Không. DML ghi vào cột **mới** và tính từ cột **cũ** (`BUDGET_$1 = BUDGET * 1000`), nên chạy bao nhiêu lần kết quả vẫn như nhau.
2. Còn, với giá trị cũ. Cột cũ chỉ bị đánh dấu bỏ ở bước Cleanup (Lab M.5).
3. Không. Rule viết theo attribute `budget_`; entity dùng `DbRealColumnName "BUDGET_$1"` nên attribute tự trỏ sang cột mới.
</details>

<details><summary>Lab M.5 (dọn cột cũ): ① <code>Obsolete_Column#</code> có xóa dữ liệu ngay không? ② Tham số <code>column_name_</code> là tên gì? ③ <code>force_drop_ =&gt; TRUE</code> khác gì?</summary>

1. Không. Apply chỉ **ghi nhận** cột sẽ bỏ; Cleanup mới **đổi tên** thành `OBSOLETE$BUDGET`. Dữ liệu vẫn còn.
2. **Tên cột DB** (`BUDGET`), không phải tên attribute.
3. `TRUE` = xóa hẳn, **mất dữ liệu**. Mặc định dùng `FALSE`; chỉ dùng `TRUE` khi chắc chắn không cần cứu dữ liệu, và nên hỏi senior trước.
</details>

<details><summary>Lab M.6 (Migration Job): ① Dòng 1003, 1004, 1005 lỗi vì sao, do tầng nào chặn? ② Sửa xong thì chạy lại thế nào? ③ Chạy lại toàn bộ job thì các dòng đã vào sẽ ra sao?</summary>

1. 1003 thiếu Title → luật bắt buộc (flag `M`) **sinh sẵn từ entity**. 1004 Budget âm → rule `Check_Common___` tự viết ở Lab 02.4. 1005 Genre không có trong enumeration → thiếu **basic data**. Cả ba đều bị chặn trong `New__`, vì Migration Job gọi đúng business logic.
2. Lỗi do dữ liệu nguồn → sửa nguồn; lỗi do basic data → bổ sung basic data. Sau đó **Restart**: chỉ xử lý lại các dòng lỗi.
3. `New__` sẽ báo trùng khóa. Muốn chạy lại an toàn phải dùng cơ chế insert-or-update (`New__` + `Modify__`), xem [R5](#r5-crud-new__-modify__-attr_-action_).
</details>

<details><summary>Lab M.7 và M.8: ① Migration Job được chuyển giữa các môi trường bằng cách nào? ② DMM: Deploy without Commit khác Deploy with Commit ở đâu?</summary>

1. Có loại job **Export/Import Migration Definition**. Còn quy trình chuẩn (file export hay gói ACP) là **câu phải hỏi team** (⚠️ chưa xác minh được).
2. **Without Commit** = chạy thử rồi rollback, kết quả ghi vào Deploy Message. **With Commit** mới thật sự ghi dữ liệu, cập nhật Deploy Status và lấy khóa tự sinh về Target Key ([C3](#c3-deploy-bảo-mật-lập-lịch)).
</details>

### 0.5.5 Cheat sheet "gặp task X thì làm Y"

Bảng mẫu dưới đây nên được **chép lại và viết lại bằng lời của mình**, rồi bổ sung dần khi xem script thật của team.

| Gặp task | Thuộc nhóm | Làm thế nào (rút gọn) | Đọc |
|---|---|---|---|
| Thêm cột **không bắt buộc** (cổ điển) | A | `.cdb`: `Set_Table_Column(..., 'Y')` + `Create_Or_Replace_Table`. Điền dữ liệu bằng `.sql` có `WHERE` chặn chạy 2 lần | [A2](#a2-cách-cổ-điển-cdb-upg-sql-và-deployini), Lab M.2 |
| Thêm cột **bắt buộc** (Delivery Continuity) | A | `.ddlsource` tạo cột cho phép NULL → `.xetrigger` (cùng ID) điền cho dòng mới → `.dmlsource` (ID riêng) điền bù bằng `Run_Chunk_Update#` → `Mark_Column_Not_Null#` | [A7](#a7-công-thức-2-thêm-cột-bắt-buộc), Lab M.3 |
| Sửa dữ liệu sai hàng loạt khi deploy | A | Cổ điển: `.sql` trong `deploy.ini`, có `WHERE` chặn chạy lại. Delivery Continuity: ghi sang cột `_$1`, tính từ cột cũ (Patch Data) | [A2](#a2-cách-cổ-điển-cdb-upg-sql-và-deployini), [A6](#a6-công-thức-1-sửa-dữ-liệu-patch-data) |
| Đổi kiểu dữ liệu cột | A | Không `ALTER ... MODIFY`. Tạo cột `_$1` kiểu mới, chuyển giá trị, chuyển view, bỏ cột cũ | [A8](#a8-công-thức-3-đổi-kiểu-dữ-liệu-cột) |
| Đổi khóa chính | A | Quy trình 3 giai đoạn, rủi ro cao → **hỏi senior trước khi làm** | [A9](#a9-công-thức-4-đổi-khóa-chính) |
| Bỏ cột / bỏ bảng | A | `Obsolete_Column#` / `Obsolete_Table#`, `force_drop_ => FALSE`. Không `DROP` | [A10](#a10-công-thức-5-bỏ-cột-bỏ-bảng-bỏ-cột-bắt-buộc) |
| Nạp dữ liệu từ file CSV / Excel | B | Job 1: đọc file vào bảng `IC_<JOB_ID>_TAB`. Job 2: nạp từ bảng đó vào entity qua `New__` | [B6](#b6-ví-dụ-đầu-cuối-nạp-danh-sách-movie-từ-file-csv), Lab M.6 |
| Nạp dữ liệu bị lỗi hàng loạt | B | Đọc thông báo lỗi như lỗi nghiệp vụ. Sửa dữ liệu nguồn hoặc bổ sung basic data → **Restart** | [B5](#b5-chạy-job-xử-lý-lỗi-chạy-lại) |
| Dự án chuyển đổi lớn, nhiều nguồn, cần làm sạch / lọc trùng | C | DMM | [Phần C](#phần-c--data-migration-manager-dmm) |
| Sửa vài dòng dữ liệu trên PROD | B | Sửa trên màn hình, hoặc Migration Job nhỏ. **Tránh** `UPDATE` thẳng `_TAB` | [D1](#d1-bảng-quyết-định) |
| Đồng bộ liên tục với hệ thống ngoài | — | **Không phải migration** → REST / OData, IFS Connect | [D1](#d1-bảng-quyết-định) |

**Ba câu luôn tự hỏi trước khi commit một script migration** 🧠:
1. Chạy **2 lần** thì sao?
2. **Code cũ** đang chạy (hoặc màn hình đang mở) có bị ảnh hưởng không?
3. Có **mất dữ liệu** không, và nếu sai thì cứu bằng cách nào?

### 0.5.6 Vào dự án sớm nhất

- **Hỏi team ngay buổi 1** các câu ở [0.3](#03-những-câu-phải-hỏi-team-trước), nhất là: phiên bản IFS nào, có bật Delivery Continuity không, nạp dữ liệu bằng Migration Job hay DMM. Câu trả lời có thể giúp bỏ được một nửa nội dung phải học.
- **Xin xem các script migration team đã viết** (`.cdb`, `.ddlsource`, `.dmlsource`, Migration Job đã có). Code thật của dự án là tài liệu tốt nhất: thấy ngay quy ước đặt tên và mẫu team hay dùng. Đối chiếu với cheat sheet của mình.
- **Xin một task nhỏ đầu tiên có người review**, ví dụ thêm một cột hoặc nạp một file dữ liệu nhỏ. Làm 1 task thật có review học nhanh hơn đọc thêm 1 tuần.
- Khi có môi trường: làm lại thật các lab đã làm trên giấy, theo thứ tự ở [0.4](#04-thứ-tự-học-gợi-ý).

---

# Phần R — Ôn nhanh kiến thức đã học

> 📖 **Tóm tắt cả phần bằng một câu chuyện**
> Trước khi sửa "đường đi" của database, phải nhớ lại database được **sinh ra** thế nào (R1–R4). Trước khi nạp dữ liệu qua business logic, phải nhớ lại business logic **chạy** thế nào (R5–R6). Và vì mọi script migration đều đi qua delivery, phải nhớ lại code **đi đến production** thế nào, quay lui được gì, cấu hình đi đường nào, nâng cấp phiên bản ra sao (R7–R10).
>
> Mỗi mục dưới đây là **bản rút gọn** của IFS_Theory.md, kèm dòng **🔗 Dùng ở migration** cho biết kiến thức đó xuất hiện ở đâu trong file này. Đã nắm chắc thì chỉ cần đọc ô 💡 và dòng 🔗.

## R1. Entity sinh ra gì trong database

> 💡 **Nói đơn giản**
> - Một file `.entity` sinh ra **3 thứ** trong DB: **bảng** `MOVIE_TAB`, **view** `MOVIE`, **package** `MOVIE_API`.
> - Bảng có thêm vài **cột kỹ thuật** do framework quản lý. Bạn không tự điền các cột này. Đó là lý do insert thẳng SQL rất nguy hiểm.
> - Từ 25R2, khi bật EBR, "bảng" `MOVIE_TAB` thật ra là **editioning view**, còn bảng thật là `MOVIE_RTB`.

| Đối tượng | Tên mặc định | Ghi chú |
|---|---|---|
| Bảng | `MOVIE_TAB` (EBR: `MOVIE_RTB` + editioning view `MOVIE_TAB`) | Cột kỹ thuật `ROWVERSION`, `ROWKEY`, `ROWSTATE` (nếu có state) |
| View cơ sở | `MOVIE` | Lộ ra `OBJID`, `OBJVERSION`, `OBJKEY`, `OBJSTATE`. Cột enum có cả client value và db value (`..._DB`) |
| Package | `MOVIE_API` | CRUD + Get/Exist + state machine |

Ý nghĩa cột kỹ thuật:
- `OBJID`: định danh dòng.
- `OBJVERSION`: **optimistic locking**, báo lỗi nếu bản ghi đã bị người khác sửa.
- `OBJKEY` / `ROWKEY`: khóa kỹ thuật duy nhất. ACP dùng `ROWKEY` để nhận diện item (R9).
- `OBJSTATE` / `ROWSTATE`: trạng thái hiện tại.

> 🔗 **Dùng ở migration**
> - Tên `_TAB` / `_RTB` và editioning view → [A4](#a4-delivery-continuity-ifs-dùng-ebr-thế-nào), [A11](#a11-chuyển-dự-án-cũ-sang-ebr--delivery-continuity).
> - Cột kỹ thuật không tự sinh khi insert thẳng SQL → [B2](#b2-dữ-liệu-đi-qua-business-logic-thế-nào).
> - Migration Job dùng **View Name** (ví dụ `MOVIE`) để tự sinh mapping → [B3](#b3-cấu-trúc-một-migration-job).

## R2. Attribute: flag, kiểu dữ liệu, khóa

> 💡 **Nói đơn giản**
> - **Attribute** = một cột của entity. Chuỗi **5 ký tự** sau mỗi cột (ví dụ `AMIUL`) là **5 công tắc**: loại / bắt buộc / nhập khi tạo / sửa / hiện trong LOV.
> - Đặt đúng công tắc là IFS **tự kiểm tra hộ**, không cần viết code.
> - **Tên attribute ≠ tên cột DB**: attribute `ReleaseDate` ↔ cột `RELEASE_DATE` (🧠 quy ước CamelCase → UPPER_SNAKE). Có thể trỏ attribute sang cột khác bằng `DbRealColumnName`.

**Flag** 📘:

| Vị trí | 1. Loại | 2. Bắt buộc | 3. Insert | 4. Update | 5. LOV |
|---|---|---|---|---|---|
| Giá trị | `K` key, `P` parent key, `A` attribute | `M` bắt buộc, `-` không | `I` nhập khi tạo, `-` không | `U` sửa được, `N` chỉ khi đang null, `-` không | `L` có, `-` không |

| Flag hay gặp | Đọc là |
|---|---|
| `KMI-L` | Khóa: bắt buộc, nhập khi tạo, **không sửa được** |
| `AMIUL` | Bắt buộc, nhập và sửa được |
| `A-IUL` | Không bắt buộc, nhập và sửa được |
| `A----` 🧠 | Server tự set (ngày tạo, người tạo…) |

**Kiểu dữ liệu** 📘🧠: `TEXT(n)` = VARCHAR2; `NUMBER(p)` / `NUMBER`; `DATE`; `BOOLEAN` (lưu `'TRUE'`/`'FALSE'`); `ENUMERATION(X)`.

**Ví dụ Movie** (IFS_Practice.md Lab 02.2):
```
attributes {
   key        MovieId        NUMBER(10)              KMI-L;
   public     Title          TEXT(100)               AMIUL;
   public     ReleaseDate    DATE                    A-IUL;
   public     Genre          ENUMERATION(MovieGenre) AMIUL;
   public     Budget         NUMBER                  A-IU-;
   public     CreatedBy      TEXT(30)                A----;
}
```

**Thêm attribute ở layer Cust** 🧠: tạo `<Entity>-Cust.entity` có `layer Cust;`, khai báo attribute mới, rồi thêm cột `C_...` bằng `.ddlsource` / `.cdb`.

> 🔗 **Dùng ở migration**
> - Flag `M` trong entity **không** tự tạo NOT NULL trên bảng đã có dữ liệu. Phải làm theo 2 bước: entity khai `M` + script NOT NULL → [A7](#a7-công-thức-2-thêm-cột-bắt-buộc).
> - `key` → đổi khóa chính [A9](#a9-công-thức-4-đổi-khóa-chính).
> - `DbRealColumnName "CỘT_$1"` → [A6](#a6-công-thức-1-sửa-dữ-liệu-patch-data), [A8](#a8-công-thức-3-đổi-kiểu-dữ-liệu-cột).
> - `Obsolete_Column#` dùng **tên cột**, không dùng tên attribute → [A10](#a10-công-thức-5-bỏ-cột-bỏ-bảng-bỏ-cột-bắt-buộc).
> - Migration Job cũng bị flag chặn: thiếu Title (`M`) → dòng lỗi → [B6](#b6-ví-dụ-đầu-cuối-nạp-danh-sách-movie-từ-file-csv).

## R3. Generate → Deploy và thứ tự deploy

> 💡 **Nói đơn giản**
> - **Generate** = biên dịch model thành SQL/PL/SQL. **Deploy** = chạy các file đó vào database.
> - Bẫy hay gặp nhất: với entity **mới**, file tạo bảng (`.cre`) **không tự chạy**. Chỉ deploy package thì có package nhưng **không có bảng**.
> - Thứ tự luôn là: **bảng trước, package sau**. Giống phải chạy EF migration trước khi chạy code dùng bảng đó.

```
.entity + .plsql + .views + .storage
        │  Generate Code
        ▼
 Generated Files/
   ├─ .cre   = script TẠO BẢNG + constraint    ← KHÔNG tự deploy
   ├─ .api   = package spec
   ├─ .apy   = package body
   └─ .apv   = view
        │  Deploy
        ▼
 Database dev
```

**Thứ tự deploy an toàn cho một entity mới** 🧠:
1. Enumeration
2. Cấu trúc bảng (`.cdb` / `.ddlsource`)
3. Entity (`.api` / `.apv` / `.apy`)
4. Projection
5. Client

> 🔗 **Dùng ở migration**
> - Mọi script đổi cấu trúc phải chạy **trước** package dùng cột mới → [A2](#a2-cách-cổ-điển-cdb-upg-sql-và-deployini), Lab M.2 bước 4.
> - `.cre` là "nguyên liệu" để viết `.cdb` / `.ddlsource` → [A1](#a1-vì-sao-cần-script-nâng-cấp), [A11](#a11-chuyển-dự-án-cũ-sang-ebr--delivery-continuity).
> - Với Delivery Continuity, `.ddlsource` chạy ở giai đoạn **Apply**, trước khi code mới được bật → [A4](#a4-delivery-continuity-ifs-dùng-ebr-thế-nào).

## R4. Ba thế hệ file thay đổi cấu trúc

> 💡 **Nói đơn giản**
> - `.entity` chỉ mô tả bảng ở **trạng thái cuối**. Môi trường đã có dữ liệu cần **script nâng cấp** để đi từ cũ sang mới, giống EF migration.
> - Có 3 "thế hệ": `.cre` (sinh ra, dùng khi cài mới) → `.cdb` (cách cũ) → `.ddlsource` (từ 25R2).
> - Dự án dùng cách nào phụ thuộc cấu hình dự án → **phải hỏi team**.

| File | Khi nào | Quy tắc chính 📘 |
|---|---|---|
| `.cre` | Developer Studio sinh ra | Không tự deploy |
| `.cdb` | Trước 25R2, hoặc khi **không** bật FNDNZD | Lấy phần tối thiểu từ `.cre`; **chạy lại được**; không có `-- [END IFS COMPLETE BLOCK]`; tạo bằng menu Developer Studio |
| `.ddlsource` / `.dmlsource` | Từ 25R2, **bắt buộc** khi dùng Delivery Continuity (FNDNZD) | Phải **gắn với một model file** (`.entity`, `.utility`, `.enumeration`, `.dbchange`), nếu không sẽ bị build bỏ qua |
| `.sql` + `deploy.ini [ComponentUpgrade]` | DML (insert/update dữ liệu) | DML **không** để trong `.cdb` |

- **Dbchange** 📘: model dùng để khai báo thay đổi cấu trúc DB khi nâng cấp (cú pháp `DbchangeName`, `DbchangeComponent`, `DbchangeLayerSpecification`). Là một model mà `.ddlsource` có thể gắn vào, khi thay đổi không thuộc về entity cụ thể nào.
- **Tiền tố `C_`** 📘 cho cột tùy biến trên bảng chuẩn của IFS, ví dụ `C_CREATED_BY`.
- **EBR** 📘: `Database_SYS.Prepare_Table_For_EBR(table_name_)` đổi bảng thật thành `..._RTB` và tạo editioning view mang tên cũ; sau đó dùng các biến thể có `#`.

> 🔗 **Dùng ở migration**: đây là "tóm tắt cũ" của cả Phần A. Bản đầy đủ và mới hơn → [A1](#a1-vì-sao-cần-script-nâng-cấp), [A2](#a2-cách-cổ-điển-cdb-upg-sql-và-deployini), [A4](#a4-delivery-continuity-ifs-dùng-ebr-thế-nào), [A11](#a11-chuyển-dự-án-cũ-sang-ebr--delivery-continuity).

## R5. CRUD: `New__`, `Modify__`, `attr_`, `action_`

> 💡 **Nói đơn giản**
> - Package `<Entity>_API` có sẵn thêm/sửa/xóa/đọc. Mỗi thao tác đi qua **một dây chuyền cố định**: nhận dữ liệu → kiểm tra → ghi.
> - Dữ liệu được truyền vào dưới dạng **một chuỗi `attr_`** chứa các cặp tên = giá trị, không phải từng tham số.
> - **Đây là mục quan trọng nhất cho Phần B và C**: Migration Job và DMM đều chỉ làm một việc là ghép dữ liệu thành `attr_` rồi gọi `New__` / `Modify__`.

**Hậu tố method** 📘🧠:

| Hậu tố | Mức truy cập | Ví dụ |
|---|---|---|
| (không có) | Public | `Get`, `Exist`, `Get_Title` |
| `__` | Private: framework / client / **migration** gọi | `New__`, `Modify__`, `Remove__` |
| `___` | Implementation: điểm thường `@Override` | `Check_Insert___`, `Insert___` |

**Luồng xử lý** 🧠:
```
INSERT:  New__ ─► Unpack___ ─► Check_Insert___ ─► (Check_Common___) ─► Insert___
                                   ▲ flag M/I, reference Exist, enum Exist được kiểm tra ở đây

UPDATE:  Modify__ ─► Lock ─► Unpack___ ─► Check_Update___ ─► (Check_Common___) ─► Update___
                                              ▲ flag U, OBJVERSION (optimistic lock)

DELETE:  Remove__ ─► Lock ─► Check_Delete___ ─► Delete___
```

**Tham số `action_`** 🧠:

| Giá trị | Ý nghĩa |
|---|---|
| `'PREPARE'` | Chỉ lấy giá trị mặc định |
| `'CHECK'` | Chỉ validate, **không ghi** |
| `'DO'` | Validate và ghi |

**`attr_` và `indrec_`** 🧠:
- `attr_` được thao tác bằng `Client_SYS`: `Clear_Attr`, `Add_To_Attr`, `Get_Item_Value`.
- `indrec_`: mỗi attribute có một cờ cho biết **có được truyền / thay đổi** trong lần gọi này không, ví dụ `IF indrec_.release_date THEN ... END IF;`.

**Ví dụ tạo một Movie** 🧠 (đây chính là việc Migration Job làm cho **từng dòng** dữ liệu nguồn):
```sql
DECLARE
   info_       VARCHAR2(2000);
   objid_      VARCHAR2(2000);
   objversion_ VARCHAR2(2000);
   attr_       VARCHAR2(32000);
BEGIN
   Client_SYS.Clear_Attr(attr_);
   Client_SYS.Add_To_Attr('MOVIE_ID', 1001, attr_);
   Client_SYS.Add_To_Attr('TITLE', 'Inception', attr_);
   Client_SYS.Add_To_Attr('GENRE_DB', 'SCIFI', attr_);    -- enum truyền bằng db value
   Movie_API.New__(info_, objid_, objversion_, attr_, 'DO');
END;
```

**"Insert or update" làm thế nào?** 🧠: kiểm tra dòng đã tồn tại chưa (theo khóa) → có thì lấy `objid_`/`objversion_` rồi gọi `Modify__`, chưa có thì gọi `New__`. Procedure `INSERT_OR_UPDATE` của Migration Job và bước deploy của DMM làm đúng việc này.

> 🔗 **Dùng ở migration**
> - Toàn bộ luồng của Migration Job → [B2](#b2-dữ-liệu-đi-qua-business-logic-thế-nào).
> - Method List của job (`New__`, `Modify__`) → [B3](#b3-cấu-trúc-một-migration-job).
> - DMM deploy bằng `New__` / `Modify__` → [C3](#c3-deploy-bảo-mật-lập-lịch).
> - 🧠 `action_ = 'CHECK'` (chỉ validate, không ghi) cùng ý tưởng với "Deploy without Commit" của DMM: chạy thử để xem lỗi trước khi ghi thật.

## R6. Business rule đặt ở đâu và báo lỗi

> 💡 **Nói đơn giản**
> - Trước khi viết code cho một luật, hỏi theo thứ tự: dùng **flag** được không? **reference** được không? **enum / state** được không? Chỉ khi cả ba không được mới viết `@Override`.
> - Luật đặt **trong entity** thì chạy ở **mọi đường ghi**: màn hình, API, **Migration Job**, DMM.
> - Luật đặt trong **workflow** chỉ gắn với **một projection**, nên **không** chạy khi nạp dữ liệu bằng Migration Job.

| Loại rule | Cách làm | Cần code? |
|---|---|---|
| Bắt buộc nhập, không được sửa | Flag `M`, `U` / `-` | Không |
| Giá trị phải tồn tại ở bảng khác | `reference` | Không |
| Giá trị trong danh sách cố định | `enumeration` | Không |
| Ràng buộc giữa các field, cả tạo và sửa | `@Override Check_Common___` | Có |
| Chỉ khi tạo / chỉ khi sửa | `@Override Check_Insert___` / `Check_Update___` | Có |
| Giá trị mặc định | `@Override Prepare_Insert___` | Có |

**Mẫu rule Budget** (Lab 02.4) 🧠:
```sql
@Override
PROCEDURE Check_Common___ (
   oldrec_ IN     movie_tab%ROWTYPE,
   newrec_ IN OUT movie_tab%ROWTYPE,
   indrec_ IN OUT Indicator_Rec,
   attr_   IN OUT VARCHAR2 )
IS
BEGIN
   super(oldrec_, newrec_, indrec_, attr_);
   IF indrec_.budget AND newrec_.budget < 0 THEN
      Error_SYS.Record_General(lu_name_, 'NEGBUDGET: Budget cannot be negative.');
   END IF;
END Check_Common___;
```

**Báo lỗi** 📘: dùng `Error_SYS`, message theo dạng **`KEY: text`** (sai format là lỗi critical của static analysis).

> 🔗 **Dùng ở migration**
> - Dòng `1004` (Budget âm) bị Migration Job từ chối nhờ đúng rule này → [B6](#b6-ví-dụ-đầu-cuối-nạp-danh-sách-movie-từ-file-csv), [Lab M.6](#lab-m6-migration-job-nạp-movie-từ-csv).
> - Thông báo lỗi ở tab Details của job chính là các message `KEY: text` này → [B5](#b5-chạy-job-xử-lý-lỗi-chạy-lại).
> - ⚠️ Luật **chỉ** nằm trong validation workflow sẽ **không** chặn dữ liệu migration (IFS_Theory.md mục 53.2, 61.1). Luật phải đúng với mọi nguồn dữ liệu thì đặt trong entity.
> - Đổi cột bằng `DbRealColumnName` không làm hỏng rule, vì rule viết theo tên attribute (`newrec_.budget`) → Lab M.4 câu 7.

## R7. Delivery: code đi từ branch đến PRD

> 💡 **Nói đơn giản**
> - Code (kể cả mọi script migration) đi bằng **delivery**: topic branch → PR → master → Sanity Build → delivery → UAT → PRD.
> - Delivery được cài **tuần tự** và **không hạ cấp** được. Script nâng cấp của bạn sẽ chạy trên **mọi** môi trường, mỗi nơi một trạng thái dữ liệu khác nhau.

```
① topic branch ─► ② môi trường TOP ─► ③ Pull Request (≥ 1 approve) ─► ④ merge vào master
      ─► ⑤ Sanity Build → Sanity Tag ─► ⑥ Order Delivery ─► ⑦ môi trường DEL, tag "<id>-PENDING"
      ─► ⑧ Approve → tag "<id>-OK" ─► ⑨ UAT ─► ⑩ PRD
```

**Luật áp delivery** 📘:
- Mỗi delivery dựa trên một **Baseline Delivery**; baseline phải **đã có** trên môi trường đích.
- Áp **tuần tự**, đủ và đúng thứ tự. **Không hạ cấp** được.
- Delivery version **A.B.C**: B tăng mỗi delivery thường, C chỉ tăng với **corrective** (R8).
- 🧠 Kiểu **Online / Offline** liên quan tới zero-downtime (FNDNZD): delivery Offline cần khung giờ dừng hệ thống.

**Developer làm gì ở bước liên quan tới migration** 🧠:

| Bước | Việc |
|---|---|
| TOP | Test branch trên môi trường độc lập, **có cả script `.ddlsource` / `.sql`**; chạy được từ trạng thái "sạch" |
| DEL | Test ứng viên delivery, **cài đè lên dữ liệu cũ** để kiểm script nâng cấp |
| PR | Ghi rõ script nâng cấp và configuration đi kèm |

> 🔗 **Dùng ở migration**
> - Script chạy trên nhiều môi trường khác trạng thái → phải **chạy lại được** → [A2](#a2-cách-cổ-điển-cdb-upg-sql-và-deployini), [A12](#a12-checklist-và-lỗi-thường-gặp).
> - Delivery Online ↔ Delivery Continuity (Apply / Cutover / Cleanup) → [A4](#a4-delivery-continuity-ifs-dùng-ebr-thế-nào).
> - Test "cài đè lên dữ liệu cũ" ở DEL chính là bước kiểm script migration quan trọng nhất.

## R8. Rollback và sửa dữ liệu sau khi đã lên môi trường

> 💡 **Nói đơn giản**
> - IFS **không có nút "quay về delivery cũ"**. Lỗi được sửa bằng cách **đi tiếp**: một **corrective delivery** chỉ chứa bản sửa (giống hotfix roll-forward).
> - Với database, điều đó có nghĩa: **một khi script đã chạy và xóa dữ liệu thì không lấy lại được** bằng rollback delivery. Vì vậy IFS luôn "đánh dấu bỏ" thay vì xóa.

| Thứ | Quay lui được không? | Cách làm |
|---|---|---|
| Delivery (code) | **Không** hạ cấp 📘 | Corrective delivery |
| Workflow | **Có** 📘 | Deploy lại version cũ |
| Configuration khác | 🧠 Gián tiếp | Import lại ACP cũ; item mới phải xóa tay |
| **Dữ liệu bị sai do lỗi** | **Không tự động** | **Script sửa dữ liệu** đi kèm delivery (`.sql` + `deploy.ini`); 📘 docs có nhắc tới *repair script* cho từng môi trường |

**Corrective delivery** 📘 (rút gọn):
1. Sửa trên master trước.
2. Tạo topic branch từ **Delivery Tag** đang chạy trên môi trường lỗi.
3. Tạo delivery branch có tên đúng bằng tag, PR vào đó.
4. Impact Analysis → Order Delivery → version tăng số cuối (1.11.0 → 1.11.1).

**Gỡ customization: dùng "obsolete", đừng xóa file** 📘: Developer Studio → **Make Model Obsolete** / **Make File Obsolete**. Xóa file khỏi repo thì delivery **không nhận**, môi trường vẫn giữ code cũ. Script insert/delete dữ liệu: xóa nội dung rồi commit.

> 🔗 **Dùng ở migration**
> - Không rollback được → mẫu "mở rộng → chuyển dữ liệu → thu gọn" giữ cột cũ đến phút cuối → [A5](#a5-mẫu-chung-mở-rộng--chuyển-dữ-liệu--thu-gọn).
> - Cột cũ đổi tên `OBSOLETE$…` thay vì xóa, `force_drop_ => FALSE` → [A10](#a10-công-thức-5-bỏ-cột-bỏ-bảng-bỏ-cột-bắt-buộc). Cùng triết lý với "Make Model Obsolete".
> - Sửa dữ liệu sai sau khi lên PRD → script `.sql` / Patch Data → [A2](#a2-cách-cổ-điển-cdb-upg-sql-và-deployini), [A6](#a6-công-thức-1-sửa-dữ-liệu-patch-data).

## R9. Configuration và ACP

> 💡 **Nói đơn giản**
> - Code đi bằng **delivery**. Configuration (custom field, page, workflow…) tạo **trực tiếp trên môi trường**, rồi **export** thành ACP (Application Configuration Package), **lưu Git**, **import** vào UAT / PRD.
> - **Dữ liệu nghiệp vụ** (phim, khách hàng…) **không** đi bằng cả hai đường này. Dữ liệu đi bằng Migration Job / DMM.

```
 CFG hoặc DEV: tạo / sửa configuration, publish
   │  export ACP
   ▼
 topic branch, thư mục <component>/nobuild/appconfig/<tên ACP>/
   ▼  Pull Request → master (nếu phụ thuộc code: chờ delivery chứa code đó)
 import tay vào UAT (SAU KHI delivery đã cài) → test → import tay vào PRD
```

**Giới hạn ACP cần nhớ** 📘:
- **Loại item hỗ trợ**: Custom Attribute, Custom Enumeration, Custom Entity, Custom Page, Projection Configuration, Custom Event, Custom Event Action, Quick Report (SQL), Mobile Application, Navigator Configuration, Configuration Context, Query, Workflow.
- Import **chỉ thêm và sửa, không xóa**.
- Item nhận diện bằng **ROWKEY**, không bằng tên → tạo cùng tên ở hai nơi sẽ xung đột. **Chỉ tạo ở một nơi rồi chuyển đi.**
- Một item chỉ thuộc **một** ACP.
- **Repo là bản lưu duy nhất**: sửa trực tiếp trên UAT/PRD thì phải export và commit lại.

> 🔗 **Dùng ở migration**
> - 🧠 Danh sách item ACP ở trên **không có Migration Job**. Định nghĩa job chuyển bằng **Export/Import Migration Definition** (hoặc theo quy trình dự án) → [B4](#b4-các-loại-migration-và-procedure), [Lab M.7](#lab-m7-chuyển-migration-job-sang-môi-trường-khác). ⚠️ Chưa xác minh được (trang "Migration jobs and external files" bị CAPTCHA), hãy hỏi team.
> - Áp dụng nguyên tắc "repo là bản lưu duy nhất" cho file export job: lưu vào Git như ACP.
> - Custom Attribute tạo bằng Configuration (không code) cũng sinh cột trên DB. Đây **không** phải việc của `.cdb` / `.ddlsource`.

## R10. Service Update và Release Update

> 💡 **Nói đơn giản**
> - **Service Update (SU)**: bản sửa lỗi trong cùng release (25.2.1 → 25.2.2). **Release Update (RU)**: lên release mới (25R2 → 26R1).
> - Mỗi lần như vậy, **mọi tailoring** (kể cả script DB tùy biến) phải được kiểm tra lại.
> - RU là thời điểm IFS khuyên **giảm customization**, và là dịp hợp lý để chuyển `.cdb` → `.ddlsource`.

**SU khi có customization** 📘 (rút gọn):
1. Áp SU vào Customer Baseline repo.
2. Impact Analysis.
3. Áp SU vào Customer Solution repo → topic branch tự tạo → developer **uplift** customization → TOP → PR → Sanity Build → delivery.

**RU** 📘: Impact Analysis → Request RU → Apply RU to Customer Baseline → uplift customization → RU delivery → cập nhật dữ liệu test → Complete RU.

**Impact Analyzer** 📘:
- **Customization Impact**: tìm chỗ customization chồng lấn với thay đổi của bản SU/RU đích.
- **Workflow Impact**: tìm workflow và projection action gọi API có thay đổi không tương thích.

**Checklist sau mỗi SU/RU** 🧠 (rút gọn): Impact Analyzer sạch; page đã rebase; workflow impact sạch; chạy lại bộ test bằng user không phải admin; UAT trước PRD.

> 🔗 **Dùng ở migration**
> - `Obsolete_Column#` / `Obsolete_Table#` chỉ có **từ SU1** → kiểm tra SU hiện tại của dự án → [A10](#a10-công-thức-5-bỏ-cột-bỏ-bảng-bỏ-cột-bắt-buộc).
> - Khóa version trong `deploy.ini [ComponentUpgrade]` (ví dụ `25.1.0=2520-cust.upg`) gắn với release → [A2](#a2-cách-cổ-điển-cdb-upg-sql-và-deployini), [A11](#a11-chuyển-dự-án-cũ-sang-ebr--delivery-continuity).
> - Delivery Continuity có từ **25R2**; RU lên 25R2 trở lên là lúc phải chuẩn bị EBR → [A11](#a11-chuyển-dự-án-cũ-sang-ebr--delivery-continuity).

---

# Phần A — Đổi cấu trúc DB (schema migration)

> 📖 **Tóm tắt cả phần bằng một câu chuyện**
> File `.entity` chỉ nói "bảng Movie **cuối cùng** trông thế này". Nhưng production đã có dữ liệu, nên bạn phải viết thêm "đường đi" từ cấu trúc cũ sang cấu trúc mới.
> - **Cách cũ** (A2): viết file `.cdb` / `.upg` chạy khi deploy. Đơn giản nhưng hệ thống phải **dừng** trong lúc chạy.
> - **Cách mới từ 25R2** (A3–A11): dùng **EBR** của Oracle để code cũ và code mới **chạy song song** trong lúc nâng cấp. Mọi thay đổi đều theo một mẫu chung: **thêm cột mới bên cạnh → chép dữ liệu sang → bỏ cột cũ** (A5).

## A1. Vì sao cần script nâng cấp

> 💡 **Nói đơn giản**
> - Môi trường mới tinh: generate entity → tạo bảng từ `.cre` → xong.
> - Môi trường đã có dữ liệu: không thể xóa bảng tạo lại. Cần script "**sửa tại chỗ**": thêm cột, đổi kiểu, điền dữ liệu cũ.
> - Giống EF: `DbContext` model = trạng thái cuối (như `.entity`), còn các file migration = đường đi (như `.cdb` / `.ddlsource`).

| File | Ai tạo | Dùng khi nào | Ghi chú |
|---|---|---|---|
| `.cre` | Developer Studio **sinh** từ `.entity` | Cài mới | Tạo nguyên bảng. Là "nguyên liệu" để viết `.cdb` / `.ddlsource` 📘 |
| `.cdb` | Developer viết | Cách cổ điển: thay đổi DDL khi nâng cấp | Phải chạy lại được nhiều lần 📘 |
| `.upg` | Developer viết | Cách cổ điển: script nâng cấp theo version (ví dụ `2520-cust.upg`) | Được gọi từ `deploy.ini` 📘 |
| `.sql` (khai báo trong `deploy.ini`) | Developer viết | DML (sửa dữ liệu) khi nâng cấp | Mục `[ComponentUpgrade]` 📘 |
| `.ddlsource` | Developer viết | Delivery Continuity: DDL kiểu khai báo hoặc dùng `Database_SYS.*#` | Phải gắn với một model file 📘 |
| `.xetrigger` | Developer viết | Delivery Continuity: trigger chép dữ liệu giữa phiên bản cũ và mới | 📘 |
| `.dmlsource` | Developer viết | Delivery Continuity: điền bù dữ liệu cũ | 📘 |
| `CLNSOURCE` | Developer viết | Delivery Continuity: dọn dẹp sau khi nâng cấp xong | Docs chỉ nhắc tên, chưa mô tả chi tiết 📘 |

## A2. Cách cổ điển: `.cdb`, `.upg`, `.sql` và `deploy.ini`

> 💡 **Nói đơn giản**
> - `.cdb` = script tạo hoặc sửa bảng, viết sao cho **chạy 1 lần hay 10 lần đều ra cùng kết quả**.
> - Sửa dữ liệu (DML) **không** để trong `.cdb`; để trong file `.sql` hoặc `.upg` được khai báo trong `deploy.ini`.
> - Hệ thống **dừng** trong lúc chạy deploy, nên không phải lo code cũ đang đọc ghi bảng.

**Quy tắc `.cdb`** 📘:
- Lấy **phần tối thiểu** từ file `.cre` để tạo `.cdb` trong layer Cust. Nên tạo bằng menu có sẵn trong Developer Studio.
- **Chạy lại được nhiều lần** (re-executable).
- **Không** chứa dòng `-- [END IFS COMPLETE BLOCK]`.
- **Không** chứa DML.
- Cột tùy biến trên bảng Core đặt tiền tố **`C_`**.

**Ví dụ: thêm cột tùy biến** 📘 (từ IFS_Theory.md mục 7.1):
```sql
DECLARE
   table_name_ VARCHAR2(30) := 'TRANSPORT_TASK_TAB';
   columns_    Database_SYS.ColumnTabType;
BEGIN
   Database_SYS.Reset_Column_Table(columns_);
   Database_SYS.Set_Table_Column(columns_, 'C_CREATED_BY', 'VARCHAR2(120)', 'Y');
   Database_SYS.Create_Or_Replace_Table(table_name_, columns_, '&IFSAPP_DATA', NULL, TRUE);
END;
```
Cách đọc 🧠:
- `Reset_Column_Table` = xóa danh sách cột tạm.
- `Set_Table_Column(..., 'Y')` = thêm một cột vào danh sách; `'Y'` = cho phép NULL.
- `Create_Or_Replace_Table(..., TRUE)` = bảng chưa có thì tạo; đã có thì chỉ **thêm cột còn thiếu**. Vì vậy chạy lại nhiều lần vẫn an toàn.

**Ví dụ: sửa dữ liệu kèm theo** 🧠. File `.sql` riêng, viết sao cho chạy lại an toàn:
```sql
-- C_FixMovieBudget.sql   (khai báo trong deploy.ini, mục [ComponentUpgrade])
BEGIN
   UPDATE movie_tab
      SET budget = budget * 1000
    WHERE budget < 1000000;        -- điều kiện chặn chạy 2 lần: chỉ sửa dòng chưa sửa
   COMMIT;
END;
/
```
⚠️ Một câu `UPDATE` sai điều kiện, nếu bị chạy lại, sẽ nhân 1000 thêm lần nữa. **Luôn tự hỏi: chạy 2 lần thì sao?**

**`deploy.ini`, mục `[ComponentUpgrade]`** 📘: khai báo file nâng cấp nào chạy khi lên version nào. Ví dụ từ trang Preparing for EBR:
```ini
[ComponentUpgrade]
25.1.0=2520-cust.upg
```
⚠️ Nếu `deploy.ini` của component **đã có** `2520.upg` thì installer tự chạy `2520-cust.upg`. **Nếu không có**, phải tự thêm dòng như trên, nếu không file UPG tùy biến **sẽ không bao giờ chạy** 📘.

## A3. Kiến thức Oracle nền: EBR

> 💡 **Nói đơn giản**
> - **Edition** = một "phiên bản" của code (view, package, trigger…) trong cùng một database. Code cũ chạy ở edition cũ, code mới chạy ở edition mới, **cùng lúc**.
> - **Bảng thì không có phiên bản**: chỉ có một bảng thật cho cả hai edition.
> - Mẹo: đặt trước mỗi bảng thật một **editioning view** (view mỏng). Mỗi edition có view riêng, "nhìn" vào các cột khác nhau của cùng bảng thật.
> - **Cross-edition trigger** = trigger "phiên dịch": khi code cũ ghi vào cột cũ, trigger tự điền sang cột mới (và ngược lại).
> - Giống bên web: **blue-green deployment**, nhưng làm ngay bên trong database.

**Các khái niệm** (🧠 kiến thức Oracle chung; Lab M.0 cho thử tận tay):

| Khái niệm | Ý nghĩa |
|---|---|
| **Edition** | Một không gian tên cho object "có phiên bản". Edition gốc là `ORA$BASE`; edition con kế thừa từ edition cha. |
| **Editionable object** | View, synonym, package, procedure, function, trigger, type… Mỗi edition có thể có bản riêng. 📘 (IFS gọi là views, packages) |
| **Non-editionable object** | **Table**, index, materialized view… Chỉ có một bản dùng chung. 📘 |
| **Editioning view** | View đặc biệt, chỉ chọn và đổi tên cột từ **một** bảng. Cho phép INSERT, UPDATE, DELETE, SELECT, nhưng **không** cho DDL như ALTER, TRUNCATE. 📘 |
| **Forward cross-edition trigger** | Đặt trên bảng thật. Khi **edition cũ** ghi dữ liệu, trigger điền sang cột mới. |
| **Reverse cross-edition trigger** | Ngược lại: khi **edition mới** ghi, trigger điền về cột cũ cho code cũ còn đọc được. |

```
                 ┌──── Edition CŨ (code đang chạy) ─────┐    ┌──── Edition MỚI (code vừa deploy) ────┐
 Người dùng ───► │ MOVIE_API (bản cũ)                    │    │ MOVIE_API (bản mới)                    │
                 │ view MOVIE_TAB: RATING AS rating       │    │ view MOVIE_TAB: RATING_$1 AS rating    │
                 └──────────────┬────────────────────────┘    └──────────────┬─────────────────────────┘
                                │ ghi cột RATING                              │ ghi cột RATING_$1
                                ▼                                             ▼
                 ┌──────────── Bảng thật MOVIE_RTB (một bản duy nhất) ──────────────────────────┐
                 │  MOVIE_ID | TITLE | RATING | RATING_$1                                       │
                 │            forward xetrigger: khi edition cũ ghi RATING → tự tính RATING_$1   │
                 └───────────────────────────────────────────────────────────────────────────────┘
```

## A4. Delivery Continuity: IFS dùng EBR thế nào

> 💡 **Nói đơn giản**
> - Từ **25R2**, IFS có tính năng **Delivery Continuity**: áp bản cập nhật mà hệ thống chỉ ngừng **vài phút** 📘.
> - Muốn vậy, database phải tuân thủ EBR: bảng thật đổi tên thành `..._RTB`, còn tên cũ `..._TAB` trở thành editioning view 📘.
> - Cái giá: **mọi thay đổi cấu trúc phải viết sao cho code cũ vẫn chạy được** trong lúc nâng cấp. Không được "đổi thẳng" cột đang dùng.

**Nguyên tắc** 📘:
- Thời gian dừng hệ thống phải tối thiểu.
- **Tương thích với hệ thống đang chạy**: trong lúc deploy, phiên bản cũ vẫn phục vụ người dùng.
- **Dữ liệu và cấu hình đi theo từng giai đoạn**: chuẩn bị trước, chỉ "bật" khi phiên bản mới đã sẵn sàng.
- Tính năng đang ở dạng **controlled rollout**: phải liên hệ IFS mới dùng được.

**Ba giai đoạn** (📘 tên giai đoạn xuất hiện trong các trang how-to; mô tả gộp là 🧠):

| Giai đoạn | Hệ thống | Việc chạy |
|---|---|---|
| **Apply** | Code cũ **vẫn chạy** | Thêm cột hoặc bảng mới (`.ddlsource`), bật cross-edition trigger (`.xetrigger`), điền bù dữ liệu (`.dmlsource`), deploy code ở edition mới |
| **Cutover** | Dừng vài phút | Chuyển người dùng sang edition mới; job nền cũ bị dừng sau một khoảng chờ ngắn |
| **Cleanup** | Code mới chạy | Dọn cột cũ (đổi tên `OBSOLETE$…` hoặc xóa), tạo constraint cuối cùng, gỡ trigger |

**Những gì xảy ra trong lúc Cutover** 📘:
- Cấu hình, system parameter và các chức năng thay đổi dữ liệu bị **khóa tạm**.
- Job nền đang chạy bị **dừng** sau một khoảng chờ ngắn. Code job phải chịu được việc bị ngắt đột ngột.
- Scheduled task và deferred call được **xếp hàng**; job khẩn vẫn chạy.
- Workflow dừng chạy bất đồng bộ. Sau Cutover chạy tiếp nếu `ALLOW_EXECUTE_ASYNC_JOBS_FROM_PREVIOUS_VERSION = TRUE`, nếu không thì admin phải duyệt.

**Quy ước tên** 📘:

| Thứ | Tên | Ví dụ |
|---|---|---|
| Bảng thật | `<TÊN>_RTB` | `MOVIE_RTB` |
| Editioning view (tên mà code dùng) | `<TÊN>_TAB` | `MOVIE_TAB` |
| Cột "phiên bản mới" của một cột cũ | `<CỘT>_$1` | `RATING_$1` |
| Cột đã bỏ (sau Cleanup) | `OBSOLETE$<CỘT>` | `OBSOLETE$GENRE` |
| Materialized view | `ABC_MV` → `ABC_RMV`; `ABC_CMV` → `ABC_CMV_RMV` | |

**Các file và quy tắc ID** 📘:

| File | Nội dung | ID `@CodeRegistration` |
|---|---|---|
| `.entity` | Khai báo attribute; nếu attribute trỏ sang cột mới thì dùng `DbRealColumnName "CỘT_$1"` | — |
| `.ddlsource` | Thêm cột hoặc bảng, đổi PK, bỏ cột/bảng | ID **A** |
| `.xetrigger` | Cross-edition trigger | **Cùng ID A** với DDL |
| `.dmlsource` | Điền bù dữ liệu cũ | ID **B riêng** |
| Editioning view | `CREATE OR REPLACE EDITIONING VIEW ... FROM ..._RTB` (🧠 thường do generator sinh từ entity) | — |

Mỗi khối thay đổi được "đăng ký" bằng `@CodeRegistration <ID>`, ví dụ `MOVIE_RATING_FIX_25R2`. Có vẻ hệ thống ghi nhận ID nào đã chạy rồi (🧠), nên **ID phải duy nhất và mang nghĩa**: `<BẢNG>_<VIỆC>_<VERSION>`.

**Bộ procedure `Database_SYS.*#` hay dùng** (📘 tên lấy từ các trang how-to):

| Procedure | Việc |
|---|---|
| `Get_Rtb_Name#('MOVIE_TAB')` | Lấy tên bảng thật (`MOVIE_RTB`) |
| `Reset_Column_Table#(columns_)` | Xóa danh sách cột tạm |
| `Set_Table_Column#(columns_, 'CỘT', 'KIỂU', 'Y')` | Thêm cột vào danh sách; `'Y'` = cho phép NULL |
| `Create_Or_Extend_Real_Table#(table_, columns_, '&IFSAPP_DATA', NULL, TRUE)` | Tạo bảng thật hoặc thêm cột còn thiếu |
| `Run_Chunk_Update#(table_name_ =>, stmt_ =>)` | Chạy UPDATE **theo từng lô nhỏ** |
| `Mark_Column_Not_Null#(real_table_name_, column_name_)` | Đặt NOT NULL sau khi đã điền đủ dữ liệu |
| `Replace_Primary_Key#(table_name_, new_pk_columns_)` | Đổi khóa chính theo 3 giai đoạn |
| `Obsolete_Column#(module_, table_name_, column_name_, show_info_, force_drop_)` | Đánh dấu bỏ cột, dọn ở Cleanup |
| `Obsolete_Table#(...)` | Đánh dấu bỏ bảng |

⚠️ Trang "Preparing for EBR" dùng bản **không có `#`** (`Reset_Column_Table`, `Set_Table_Column`) cho script cổ điển, còn các trang how-to dùng bản **có `#`**. Theo IFS_Theory.md mục 7.2: sau khi bảng đã `Prepare_Table_For_EBR` thì dùng bản `#`. **Xem file có sẵn trong repo để chắc chắn.**

## A5. Mẫu chung "Mở rộng → Chuyển dữ liệu → Thu gọn"

> 💡 **Nói đơn giản**
> Mọi công thức ở A6–A10 đều lặp lại đúng 5 bước sau (🧠 cách gọi "expand–migrate–contract" là thuật ngữ chung trong ngành, IFS không dùng tên này):
> 1. **Mở rộng**: thêm cột mới **bên cạnh** cột cũ, cho phép NULL. Không đụng cột cũ.
> 2. **Đồng bộ**: cross-edition trigger giữ cột mới luôn đúng khi code cũ còn ghi vào cột cũ.
> 3. **Điền bù**: chạy UPDATE theo lô cho các dòng đã có.
> 4. **Chuyển hướng**: editioning view ở edition mới trỏ vào cột mới; entity dùng `DbRealColumnName`.
> 5. **Thu gọn**: sau khi chuyển xong, đánh dấu bỏ cột cũ; ràng buộc cuối cùng (NOT NULL, PK) đặt lúc này.

```
 Apply ───────────────────────────────────────────────►  Cutover  ──►  Cleanup
 [1] .ddlsource   [2] .xetrigger   [3] .dmlsource   [4] view + entity        [5] Obsolete_Column# / constraint
     thêm cột         đồng bộ          điền bù          trỏ cột mới              dọn cột cũ
```

**Vì sao không `ALTER TABLE ... MODIFY` cho nhanh?** 🧠
- Trong lúc Apply, **code cũ vẫn đang chạy** và đọc ghi cột cũ. Đổi kiểu tại chỗ làm code cũ lỗi ngay.
- `ALTER` trên bảng lớn có thể khóa bảng lâu.
- Editioning view **không cho DDL**, mà code thì chỉ thấy view.

## A6. Công thức 1: Sửa dữ liệu (Patch Data)

> 💡 **Tình huống (ví dụ của IFS)**: điểm `Rating` của Movie bị lưu thiếu 2 điểm. Cần cộng 2 cho mọi dòng, kể cả dòng mà code cũ còn ghi vào trong lúc nâng cấp.
> **Ý tưởng:** không sửa thẳng cột `RATING`. Tạo cột `RATING_$1` = `RATING + 2`, cho code mới dùng cột này.

**Bước 1 — `Movie.entity`**: attribute giữ tên cũ nhưng trỏ sang cột mới 📘
```
public Rating NUMBER(2,1)/DECIMAL A-IUL {
   DbRealColumnName "RATING_$1";
}
```

**Bước 2 — `Movie.ddlsource`**: thêm cột mới (📘 các dòng chính, 🧠 khung)
```sql
@CodeRegistration MOVIE_RATING_FIX_25R2
DECLARE
   table_name_ VARCHAR2(34) := Database_SYS.Get_Rtb_Name#('MOVIE_TAB');
   columns_    Database_SYS.ColumnTabType;
BEGIN
   Database_SYS.Reset_Column_Table#(columns_);
   Database_SYS.Set_Table_Column#(columns_, 'RATING_$1', 'NUMBER(2,1)', 'Y');
   Database_SYS.Create_Or_Extend_Real_Table#(table_name_, columns_, '&IFSAPP_DATA', NULL, TRUE);
END;
```

**Bước 3 — `Movie.xetrigger`**: dòng mà code cũ thêm hoặc sửa cũng được tính đúng. **Cùng ID** với bước 2 📘
```sql
XETRIGGER FOR MOVIE_TAB IS
@CodeRegistration MOVIE_RATING_FIX_25R2
BEGIN
   IF inserting OR updating THEN
      :new.RATING_$1 := :new.RATING + 2;
   END IF;
END MOVIE_TAB;
```

**Bước 4 — `Movie.dmlsource`**: điền bù dòng cũ theo lô. **ID riêng** 📘
```sql
@CodeRegistration POPULATE_MOVIE_RATING_25R2
DECLARE
   ed_view_name_ VARCHAR2(128) := 'MOVIE_TAB';                 -- 🧠 tên biến lấy từ docs, cách gán là tự đoán
   sql_stmt_     VARCHAR2(32000) := 'UPDATE ' || ed_view_name_ ||
                                    ' SET RATING_$1 = RATING + 2';
BEGIN
   Database_SYS.Run_Chunk_Update#(
      table_name_ => ed_view_name_,
      stmt_       => sql_stmt_);
END;
```

**Bước 5 — Editioning view** ở edition mới: cột mới mang tên cũ 📘
```sql
CREATE OR REPLACE EDITIONING VIEW MOVIE_TAB AS
SELECT movie_id,
       ...,
       RATING_$1 AS rating
FROM   movie_rtb;
```

**Bước 6 — Cleanup** (`Movie.ddlsource`, sau Cutover): bỏ cột cũ 📘
```sql
@CodeRegistration MOVIE_OBSOLETE_OLD_RATING_25R2
BEGIN
   Database_SYS.Obsolete_Column#(
      table_name_  => 'MOVIE_TAB',
      column_name_ => 'RATING',
      show_info_   => TRUE);
END;
```

**Vì sao trigger và DML cùng cộng 2 mà không bị cộng 2 lần?** 🧠
- Cả hai đều tính `RATING_$1 = RATING + 2`, tức **từ cột cũ**, không phải `RATING_$1 = RATING_$1 + 2`.
- Chạy 1 hay 10 lần, kết quả vẫn là "cột cũ + 2". Đây là cách làm cho patch dữ liệu **an toàn khi chạy lại** (idempotent).
- ⚠️ Nếu viết `SET RATING = RATING + 2` (sửa tại chỗ) thì mỗi lần chạy lại sẽ cộng thêm 2.

**Vì sao phải `Run_Chunk_Update#`?** 🧠 Một câu `UPDATE` trên hàng triệu dòng sẽ giữ lock lâu và tốn undo, trong khi code cũ vẫn đang ghi vào bảng. Cập nhật theo lô giữ mỗi transaction ngắn. Docs dặn **luôn dùng** `Run_Chunk_Update#` cho điền bù 📘.

## A7. Công thức 2: Thêm cột bắt buộc

> 💡 **Tình huống (ví dụ của IFS)**: thêm cột `Genre` **bắt buộc** cho Movie, bảng đã có dữ liệu.
> **Vấn đề:** không thể tạo cột NOT NULL ngay, vì dòng cũ chưa có giá trị, và code cũ không biết phải điền cột này.
> **Ý tưởng:** tạo cột **cho phép NULL** → trigger điền cho dòng mới từ code cũ → điền bù dòng cũ → **cuối cùng** mới đặt NOT NULL.

**Bước 1 — `Movie.entity`**: khai báo bắt buộc (`M` trong flag) 📘
```
public Genre VARCHAR2(20)/UPPERCASE AMIUL;
```

**Bước 2 — `Movie.ddlsource`**: tạo cột **cho phép NULL** 📘
```sql
@CodeRegistration MOVIE_ADD_GENRE_25R2
DECLARE
   table_name_ VARCHAR2(34) := Database_SYS.Get_Rtb_Name#('MOVIE_TAB');
   columns_    Database_SYS.ColumnTabType;
BEGIN
   Database_SYS.Reset_Column_Table#(columns_);
   Database_SYS.Set_Table_Column#(columns_, 'GENRE', 'VARCHAR2(20)', 'Y');  -- 'Y' = nullable
   Database_SYS.Create_Or_Extend_Real_Table#(table_name_, columns_, '&IFSAPP_DATA', NULL, TRUE);
END;
```

**Bước 3 — `Movie.xetrigger`**: dòng do code cũ thêm hoặc sửa được gán giá trị mặc định. Cùng ID với bước 2 📘
```sql
XETRIGGER FOR MOVIE_TAB IS
@CodeRegistration MOVIE_ADD_GENRE_25R2
BEGIN
   IF inserting OR updating THEN
      :new.GENRE := 'UNKNOWN';
   END IF;
END MOVIE_TAB;
```
🧠 Có thể chặt hơn: chỉ gán khi `:new.GENRE IS NULL`, để không ghi đè giá trị đã có. Ví dụ của docs gán thẳng.

**Bước 4 — `Movie.dmlsource`**: điền bù, **rồi** đặt NOT NULL. ID riêng 📘
```sql
@CodeRegistration POPULATE_MOVIE_GENRE_25R2
DECLARE
   ed_view_name_    VARCHAR2(128) := 'MOVIE_TAB';                                  -- 🧠
   real_table_name_ CONSTANT VARCHAR2(34) := Database_SYS.Get_Rtb_Name#('MOVIE_TAB');
   sql_stmt_        VARCHAR2(32000);
BEGIN
   sql_stmt_ := 'UPDATE ' || ed_view_name_ || ' SET GENRE = ''UNKNOWN''';
   -- 🧠 nên thêm: || ' WHERE GENRE IS NULL'
   Database_SYS.Run_Chunk_Update#(
      table_name_ => ed_view_name_,
      stmt_       => sql_stmt_);
   Database_SYS.Mark_Column_Not_Null#(
      real_table_name_ => real_table_name_,
      column_name_     => 'GENRE');
END;
```

**Bước 5 — Editioning view** thêm `GENRE AS genre` 📘.

⚠️ **Lưu ý** 📘:
- Phải điền **hết** NULL trước khi gọi `Mark_Column_Not_Null#`, nếu không sẽ lỗi.
- Chỉ dùng cách này cho cột **được thêm trong lần cài này**. Đặt NOT NULL cho cột mà edition đang chạy đã tham chiếu sẽ làm editioning view của edition đó bị invalid.
- Ví dụ trên docs có vài lỗi cú pháp (thừa `END` trong trigger…). **Đừng copy nguyên văn từ docs**, hãy copy từ file trong repo.

## A8. Công thức 3: Đổi kiểu dữ liệu cột

> 💡 **Tình huống (ví dụ của IFS)**: cột `Released` đang là NUMBER `1`/`0`, cần đổi thành VARCHAR2 `'true'`/`'false'`.
> **Ý tưởng:** **không bao giờ** `ALTER ... MODIFY` tại chỗ. Tạo cột `RELEASED_$1` kiểu mới, chuyển đổi giá trị, rồi bỏ cột cũ.

**Bước 1 — `Movie.entity`** 📘
```
public Released VARCHAR2(5)/UPPERCASE A-IUL {
   DbRealColumnName "RELEASED_$1";
}
```

**Bước 2 — `Movie.ddlsource`** 📘
```sql
@CodeRegistration MOVIE_RELEASED_DATATYPE_25R2
...
   Database_SYS.Set_Table_Column#(columns_, 'RELEASED_$1', 'VARCHAR2(5)', 'Y');
   Database_SYS.Create_Or_Extend_Real_Table#(table_name_, columns_, '&IFSAPP_DATA', NULL, TRUE);
...
```

**Bước 3 — `Movie.xetrigger`**: chuyển đổi giá trị, **xử lý cả NULL** 📘
```sql
XETRIGGER FOR MOVIE_TAB IS
@CodeRegistration MOVIE_RELEASED_DATATYPE_25R2
BEGIN
   IF :new.RELEASED = 1 THEN
      :new.RELEASED_$1 := 'true';
   ELSIF :new.RELEASED = 0 THEN
      :new.RELEASED_$1 := 'false';
   ELSE
      :new.RELEASED_$1 := NULL;
   END IF;
END MOVIE_TAB;
```

**Bước 4 — `Movie.dmlsource`**: cùng logic, viết bằng `CASE` 📘
```sql
@CodeRegistration POPULATE_MOVIE_RELEASED_25R2
...
   sql_stmt_ := 'UPDATE ' || ed_view_name_ ||
                ' SET RELEASED_$1 = CASE WHEN RELEASED = 1 THEN ''true'' ' ||
                ' WHEN RELEASED = 0 THEN ''false'' ' ||
                ' ELSE NULL END';
   Database_SYS.Run_Chunk_Update#(table_name_ => ed_view_name_, stmt_ => sql_stmt_);
...
```

**Bước 5 — Editioning view**: `RELEASED_$1 AS released` 📘.
**Bước 6 — Cleanup**: `Obsolete_Column#` cho cột `RELEASED` 📘.

⚠️ **Lưu ý** 📘🧠:
- Logic trong trigger và trong DML **phải giống hệt nhau**. Nếu lệch nhau, dòng cũ và dòng mới sẽ ra kết quả khác nhau. 🧠 Có thể viết hàm chuyển đổi một lần rồi gọi ở cả hai chỗ.
- Test với dữ liệu **cỡ production**.

## A9. Công thức 4: Đổi khóa chính

> 💡 **Tình huống (ví dụ của IFS)**: PK của Movie đổi từ `(movie_id)` thành `(movie_id, studio_id)`.
> **Ý tưởng:** không `DROP CONSTRAINT` rồi `ADD` ngay. Dùng `Replace_Primary_Key#`, hệ thống tự chia việc qua 3 giai đoạn.

**`Movie.ddlsource`** 📘 (khung 🧠)
```sql
@CodeRegistration MOVIE_CHANGE_PK_25R2
DECLARE
   table_name_ VARCHAR2(34) := Database_SYS.Get_Rtb_Name#('MOVIE_TAB');
   columns_    Database_SYS.ColumnTabType;
BEGIN
   Database_SYS.Reset_Column_Table#(columns_);
   Database_SYS.Set_Table_Column#(columns_, 'MOVIE_ID');
   Database_SYS.Set_Table_Column#(columns_, 'STUDIO_ID');
   Database_SYS.Replace_Primary_Key#(table_name_ => table_name_, new_pk_columns_ => columns_);
END;
```

**`Movie.entity`**: khai báo khóa mới rồi generate lại 📘
```
key MovieId  NUMBER ...;
key StudioId NUMBER ...;
```

**Ba giai đoạn** 📘:

| Giai đoạn | Việc |
|---|---|
| Apply | Tạo **unique index** trên cột khóa mới; ghi nhận vào `installation_pk_changes_rtb` |
| Cutover | Xóa PK cũ |
| Cleanup | Tạo PK mới ở chế độ `NOVALIDATE` (không kiểm tra dữ liệu cũ, nhanh), rồi `VALIDATE` |

**Test trên môi trường dev**: chạy tay lần lượt 📘
```sql
BEGIN Installation_SYS.Create_Indexes_For_PK_Changes; END;
/
BEGIN Installation_SYS.Drop_Curr_PK_For_PK_Change; END;
/
BEGIN Installation_SYS.Apply_PK_Changes; END;
/
```

⚠️ **Lưu ý** 📘:
- **Kiểm tra dữ liệu trước**: cặp khóa mới phải duy nhất, nếu không unique index sẽ tạo thất bại. Câu kiểm tra 🧠:
  ```sql
  SELECT movie_id, studio_id, COUNT(*) FROM movie_tab GROUP BY movie_id, studio_id HAVING COUNT(*) > 1;
  ```
- Nếu **thêm cột** vào khóa, cần thêm **reverse cross-edition trigger** trước, để dòng do code mới ghi vẫn hợp lệ với code cũ.
- Đổi khóa kéo theo mọi reference, projection, client dùng khóa đó. **Rất tốn kém**, nên cân nhắc kỹ trước khi làm.

## A10. Công thức 5: Bỏ cột, bỏ bảng, bỏ cột bắt buộc

> 💡 **Nói đơn giản**
> - Đừng bao giờ `DROP COLUMN` / `DROP TABLE` trực tiếp. Code cũ có thể còn dùng, và dữ liệu mất là không lấy lại được.
> - IFS chỉ **đánh dấu** "sẽ bỏ" ở Apply, rồi **đổi tên** thành `OBSOLETE$...` ở Cleanup. Dữ liệu vẫn còn nếu cần cứu.

**Bỏ cột** (từ SU1) 📘
```sql
@CodeRegistration MOVIE_OBSOLETE_OLD_RATING_25R2
BEGIN
   Database_SYS.Obsolete_Column#(
      module_      => '<MODULE>',        -- bắt buộc
      table_name_  => 'MOVIE_TAB',       -- tên editioning view
      column_name_ => 'RATING',          -- ⚠️ tên CỘT DB, không phải tên attribute
      show_info_   => TRUE,
      force_drop_  => FALSE);            -- TRUE = xóa luôn, mất dữ liệu
END;
```
- Apply: ghi nhận vào `installation_obsolete_columns_rtb`, **chưa** đổi tên hay xóa gì.
- Cleanup: đổi tên thành `OBSOLETE$RATING` (🧠 docs ghi "hoặc tương tự").
- Dọn tay **chỉ trên dev/test**: `BEGIN Installation_SYS.Process_Obsolete_Columns; END;`

**Bỏ bảng** (từ SU1) 📘
```sql
@CodeRegistration OBSOLETE_LEGACY_MOVIE_25R2
BEGIN
   Database_SYS.Obsolete_Table#(
      module_     => '<MODULE>',
      table_name_ => 'LEGACY_MOVIE_TAB',
      show_info_  => TRUE,
      force_drop_ => FALSE);
END;
```
- Editioning view bị xóa **ngay**, bảng thật vẫn giữ lại.
- Cleanup: `force_drop_ => FALSE` thì đổi tên; `TRUE` thì **xóa, mất dữ liệu**.
- Dọn tay trên dev: `Installation_SYS.Process_Obsolete_Tables`.

**Bỏ một cột đang bắt buộc** 📘: khó hơn, vì code cũ **vẫn insert** mà không còn biết điền cột đó. Cách làm: thêm **reverse** trigger để điền giá trị cho cột bị bỏ.
```sql
-- Movie XETrigger file
REVERSE XETRIGGER FOR MOVIE_TAB IS
@CodeRegistration OBSOLETE_MANDATORY_GENRE_25R2
BEGIN
   IF INSERTING OR UPDATING THEN
      :NEW.GENRE := 'UNKNOWN';
   END IF;
END MOVIE_TAB;

-- DDLSource, CÙNG ID với trigger
@CodeRegistration OBSOLETE_MANDATORY_GENRE_25R2
BEGIN
   Database_SYS.Obsolete_Column#(
      table_name_  => 'MOVIE_TAB',
      column_name_ => 'GENRE',
      show_info_   => TRUE,
      force_drop_  => FALSE);
END;
```
Thứ tự 📘:
1. Deploy reverse trigger.
2. Apply: ghi nhận cột sẽ bỏ.
3. Cutover: edition cũ ngừng; trigger vẫn giữ.
4. Cleanup: framework tự **gỡ NOT NULL**, xóa reverse trigger, đổi tên `GENRE` → `OBSOLETE$GENRE`.

## A11. Chuyển dự án cũ sang EBR / Delivery Continuity

> 💡 **Nói đơn giản**: dự án đã có code tùy biến viết kiểu cũ (`.cdb`, bảng `_TAB`) phải "dọn nhà" một lần trước khi dùng được Delivery Continuity.

**1. Chuẩn bị bảng cho EBR** 📘

*Cài mới (storage file)*: chuyển sang cú pháp **khai báo**, generator sẽ tự tạo `_RTB` và editioning view.
```sql
-- Trước (PL/SQL)
Database_SYS.Create_Or_Replace_Table('MOVIE_TAB', columns_, '&IFSAPP_DATA', NULL, TRUE);
Installation_SYS.Create_Index(table_name_, index_name_, columns_, 'U');

-- Sau (khai báo)
TABLE movie_tab IS
( movie_name VARCHAR2(128) NOT NULL,
  genre      VARCHAR2(128) NOT NULL );

INDEX MOVIE_UIX IS MOVIE_TAB (MOVIE_NAME, GENRE);
```
Bảng bắt buộc phải tạo bằng PL/SQL thì đặt tên `_RTB`, rồi tự viết editioning view trong file `.views` (IFS không khuyến khích):
```sql
Database_SYS.Create_Or_Replace_Table('ACTOR_RTB', columns_, '&IFSAPP_DATA', NULL, TRUE);
-- .views
EDITIONING VIEW ACTOR_TAB IS
SELECT ACTOR_NAME AS ACTOR_NAME,
       AGE        AS AGE
FROM   ACTOR_RTB;
```

*Khách hàng đang nâng cấp (CDB/UPG)*: gọi `Prepare_Table_For_EBR` cho **mọi** bảng tùy biến, đặt trong `2520-cust.upg`:
```sql
Database_SYS.Prepare_Table_For_EBR('MOVIE_TAB', TRUE);
Database_SYS.Prepare_Table_For_EBR('ACTOR_TAB', TRUE);
Database_SYS.Prepare_Table_For_EBR('MOVIE_ACTOR_TAB', TRUE);
Database_SYS.Prepare_M_V_For_EBR('MOVIE_MV', TRUE);
Database_SYS.Create_Or_Replace_Synonym('ABC_MV', 'ABC_RMV', TRUE);
```
- Lệnh trên đổi tên bảng thật thành `..._RTB` và tạo editioning view mang tên cũ.
- Mọi DDL sau đó phải trỏ vào `_RTB`, **không** trỏ vào `_TAB`. Ví dụ trong storage file: `table_name_ VARCHAR2(30) := 'MOVIE_RTB';`
- DML động trên cột tùy biến lấy tên bảng thật bằng: `rtb_name_ VARCHAR2(128) := Database_SYS.Get_Or_Generate_Rtb_Name('TAB_NAME');`
- File xóa (`.drp`): thay `Database_SYS.Obsolete_Table('&module', ...)` bằng `Prepare_Table_For_EBR(...)`, thay `Remove_Materialized_View` bằng `Prepare_M_V_For_EBR`.
- Nhớ khai báo `2520-cust.upg` trong `deploy.ini` (xem [A2](#a2-cách-cổ-điển-cdb-upg-sql-và-deployini)).

**2. Chuyển `.cdb` sang `.ddlsource`** 📘. Lý do: `.cdb` không đảm bảo chạy được khi hệ thống đang online.
1. **Làm rỗng** các file CDB hiện có.
2. Trong Developer Studio, **sinh `.cre`** cho các entity tùy biến và entity mới, ở bản mới nhất.
3. **Dán** nội dung `.cre` vào `.ddlsource` của entity tương ứng.
4. Chuyển sequence, index và các DDL khác từ CDB sang `.ddlsource` phù hợp.
- Chỉ chuyển **DDL**. DML trong CDB cũ **đã chạy** trên production rồi nên không cần chuyển.
- Test trên môi trường non-production trước.
- `.ddlsource` phải gắn với một model file (`.entity`, `.utility`, `.enumeration`, `.dbchange`); file không gắn sẽ **bị build bỏ qua** (IFS_Theory.md mục 7.2).

**3. Công cụ hỗ trợ trong Developer Studio** 📘 (chỉ biết tên, chưa đọc chi tiết): EBR Validations, Readiness Tool, Preparation Tool, EBR Compliancy Tool, Delivery Continuity Compliancy Tools.

## A12. Checklist và lỗi thường gặp

**Checklist trước khi commit một thay đổi cấu trúc** 🧠 (tổng hợp từ các trang how-to):
- [ ] Đã biết dự án dùng cách cổ điển hay Delivery Continuity (câu hỏi 0.3).
- [ ] Không có `ALTER ... MODIFY`, `DROP COLUMN`, `DROP TABLE` trực tiếp.
- [ ] Cột mới tạo **cho phép NULL**; NOT NULL đặt sau khi điền đủ dữ liệu.
- [ ] DDL và `.xetrigger` **cùng** `@CodeRegistration`; `.dmlsource` dùng ID **riêng**; ID không trùng với ID đã có.
- [ ] Logic trong trigger **giống hệt** logic trong DML điền bù; đã xử lý NULL.
- [ ] DML **chạy lại vẫn an toàn** (tính từ cột cũ, hoặc có `WHERE` chặn).
- [ ] Điền bù dùng `Run_Chunk_Update#`, không dùng một câu `UPDATE` lớn.
- [ ] `Obsolete_Column#` dùng **tên cột DB**, `force_drop_ => FALSE`.
- [ ] DDL trỏ vào `_RTB` (khi đã EBR).
- [ ] Đã test: chạy 2 lần; với dữ liệu thật (cỡ lớn); có dòng NULL; code cũ ghi trong lúc nâng cấp.

**Lỗi thường gặp** 🧠:

| Triệu chứng | Nguyên nhân hay gặp | Sửa |
|---|---|---|
| `ORA-01758` / lỗi khi đặt NOT NULL | Còn dòng NULL | Điền bù trước, kiểm tra `COUNT(*) WHERE col IS NULL` |
| `ORA-00955 name is already used` khi chạy lại | Script không re-executable | Dùng `Create_Or_Extend_Real_Table#` / `Create_Or_Replace_Table` thay cho `CREATE TABLE` |
| Dữ liệu bị cộng 2 lần sau khi chạy lại | DML sửa tại chỗ (`SET X = X + 2`) | Ghi sang cột mới, tính từ cột cũ |
| Unique index tạo thất bại khi đổi PK | Dữ liệu trùng khóa mới | Chạy câu kiểm tra trùng trước |
| Editioning view invalid sau deploy | Đổi kiểu / NOT NULL trên cột edition cũ đang dùng | Theo đúng mẫu A5 |
| File `.ddlsource` "không chạy" | Không gắn với model file | Gắn với `.entity` / `.dbchange` (IFS_Theory.md 19.2) |
| UPG tùy biến không chạy | `deploy.ini` thiếu dòng `[ComponentUpgrade]` | Thêm `25.1.0=2520-cust.upg` |
| `ORA-...` khi `ALTER` / `TRUNCATE MOVIE_TAB` | `MOVIE_TAB` giờ là editioning view, không cho DDL | Dùng `Database_SYS.*#` trỏ vào `_RTB` |

---

# Phần B — Data Migration tool (Migration Job)

> 📖 **Tóm tắt cả phần bằng một câu chuyện**
> Công ty mua lại hãng phim khác, có file 5.000 phim. Cách "nhanh" là `INSERT INTO movie_tab` bằng SQL, nhưng như vậy sẽ **bỏ qua mọi luật nghiệp vụ**: Budget âm, Genre sai, thiếu ROWKEY / OBJVERSION.
> IFS có sẵn công cụ **Data Migration**: bạn khai báo một **Migration Job** "đọc file này, map cột kia, gọi `Movie_API.New__`". Mỗi dòng đi qua đúng con đường mà màn hình đi qua. Dòng lỗi được giữ lại kèm thông báo để sửa và chạy lại.

## B1. Data Migration là gì

> 💡 **Nói đơn giản**
> - Là công cụ **có sẵn trong IFS Cloud** để nạp dữ liệu từ ngoài vào (và xuất ra).
> - Mỗi lần nạp = một **Migration Job**: khai báo nguồn, đích, cách map. Khai báo xong **chưa chạy gì cả**, phải bấm **Execute** 📘.
> - Bên .NET: giống viết một console app đọc CSV rồi gọi `MovieService.Create(dto)` cho từng dòng, có log lỗi từng dòng. Nhưng ở IFS thì **cấu hình**, không cần code.

- **Dùng khi** 📘: đưa dữ liệu hệ thống cũ vào khi triển khai IFS lần đầu, hoặc khi gộp hệ thống.
- **Đường dẫn** 📘: Solution Manager → Data Management → Data Migration → **Migration Job**.
- **Nguồn dữ liệu** 📘: file text (ký tự phân cách tùy chọn), bảng hoặc view Oracle, Excel (qua IFS Data Migration Excel Add-In). Database link: docs ghi **không có trong bản Cloud**.
- **Có sẵn** 📘: một số component cung cấp sẵn định nghĩa migration cho người dùng, khách hàng, nhà cung cấp…, cài thành Migration Job kèm container Excel.
- ⚠️ **Hướng phát triển** (theo nhân viên IFS trên community, không phải docs): công cụ này **không còn được đầu tư tính năng mới**, chỉ sửa lỗi; IFS dồn đầu tư vào **DMM** (Phần C).

## B2. Dữ liệu đi qua business logic thế nào

> 💡 **Đây là điều quan trọng nhất của Phần B.** Data Migration **luôn** nạp qua business logic API, nên validation, luật nghiệp vụ và kiểm tra toàn vẹn **không bị bỏ qua** 📘.

Luồng xử lý 📘:
```
  Nguồn (file / bảng / Excel)
        │  1 dòng
        ▼
  Data Migration Procedure ── map cột → attribute ──►  chuỗi attr_
        │                                              'MOVIE_ID'||chr(31)||'1'||chr(30)||'TITLE'||chr(31)||'Inception'||chr(30)...
        ▼
  Method List:  Movie_API.New__(info_, objid_, objversion_, attr_, 'DO')     ← nếu dòng chưa có
                Movie_API.Modify__(info_, objid_, objversion_, attr_, 'DO')  ← nếu dòng đã có
        │       (method khác: gọi qua một procedure động nhận attr_)
        ▼
  Check_Insert___ / Check_Common___ / @Override của bạn  →  lỗi?  →  ghi lỗi cho dòng đó, chạy tiếp dòng sau
        ▼
  MOVIE_TAB
```
Nghĩa là mọi thứ ở [IFS_Theory.md mục 16](IFS_Theory.md#16-crud-code-sinh-ra-và-luồng-xử-lý) (`attr_`, `New__`, `action_`) và [mục 17](IFS_Theory.md#17-business-rules-viết-ở-đâu-viết-thế-nào) (rule trong `Check_Insert___`) **đều áp dụng nguyên vẹn** cho dữ liệu migration. Đây cũng là lý do IFS_Theory.md mục 61.1 nói rule phải đúng ở mọi đường ghi dữ liệu thì phải đặt trong entity: Migration Job cũng là một đường ghi.

⚠️ So sánh với insert thẳng SQL 🧠:

| | Migration Job | `INSERT INTO movie_tab` |
|---|---|---|
| Chạy luật nghiệp vụ, flag `M`/`I`/`U` | Có | **Không** |
| Sinh `ROWVERSION`, `ROWKEY`, `OBJVERSION`, history, event | Có | Phải tự làm, dễ sai |
| Chuyển client value ↔ db value của enumeration | Có | Không |
| Log lỗi từng dòng, chạy lại dòng lỗi | Có | Không |
| Tốc độ | Chậm hơn (từng dòng qua API) | Nhanh |

## B3. Cấu trúc một Migration Job

**Header** 📘:

| Trường | Ý nghĩa |
|---|---|
| **Job Id** | Chỉ chữ, số, dấu `_`. 🧠 nên đặt tiền tố `C_` cho job tùy biến |
| **Description** | Mô tả ngắn |
| **Procedure** | **Loại job** (đọc file, nạp từ bảng…). Các tab chi tiết thay đổi theo procedure |
| **Direction** | Chỉ đọc; tự đổi theo procedure (In / Out) |
| **View Name** | View IFS đích, tùy chọn. Với job nạp từ nguồn: tự sinh method `New__` trong Method List và tự điền File Mapping, Source Mapping, Method List |
| **Group ID** | Nhóm job, tùy chọn |
| **Note Text** | Mục đích job; được **in ra cùng tài liệu job**, nên luôn ghi |
| **Last Info** | Log lần chạy cuối |

**Các tab chi tiết** 📘 (hiện hay ẩn tùy procedure):

| Tab | Dùng cho |
|---|---|
| File Configuration | Tên và vị trí file, ký tự phân cách, dòng tiêu đề… |
| File Mapping | Cột trong file ↔ cột đích |
| Database Information | Thông tin bảng hoặc view nguồn |
| Source Mapping | Cột nguồn ↔ attribute IFS, kèm giá trị mặc định / biểu thức |
| Method List (+ Attributes) | Gọi method nào, theo thứ tự nào (`New__`, `Modify__`, method khác) |
| Rules | Tự điền các rule áp dụng cho loại job; có thể thêm rule khác |

## B4. Các loại migration và procedure

**5 loại** 📘 (trang Migration Types 26R1):

| Loại | Làm gì |
|---|---|
| **File Migration** | Đọc file vào **một LU** hoặc vào **bảng container** (`IC_<JOB_ID>_TAB`); xuất nhiều LU ra một file |
| **Source Migration** | Nạp từ TABLE, VIEW, JOIN hoặc UNION vào một hay nhiều LU |
| **Excel Migration** | Đọc/ghi qua IFS Excel Add-In, với một hoặc nhiều LU |
| **Internal Replication** | Nhân bản dữ liệu trong cùng một IFS: giữa các Site, Company |
| **Export/Import Migration Definition** | Xuất/nhập **định nghĩa job** giữa các môi trường IFS |

**Procedure hay gặp** (📘 từ đoạn trích trang Procedures/File Migration qua tìm kiếm; ⚠️ chưa đối chiếu được danh sách đầy đủ trên trang 26R1, hãy mở màn hình chọn Procedure trong IFS để xem tên chính xác):

| Procedure | Hướng | Làm gì |
|---|---|---|
| `CREATE_TABLE_FROM_FILE` | In | Đọc file vào **bảng container** `IC_<JOB_ID>_TAB`; bảng do quy trình tự tạo |
| `INSERT_OR_UPDATE` | In (file) | Đọc file vào **LU** (suy ra từ View Name): dòng đã có thì `Modify__`, chưa có thì `New__` |
| `MIGRATE_SOURCE_DATA` 🧠 | In (nguồn) | Nạp từ bảng hoặc view (thường là bảng IC ở trên) vào LU. Tên lấy từ community |

**Cách làm 2 bước phổ biến** (community):
```
 Bước 1: CREATE_TABLE_FROM_FILE  ──►  IC_C_MOV_FILE_TAB  (bảng tạm: dữ liệu thô từ file)
                                         │  ← có thể SELECT, sửa, làm sạch bằng SQL ở đây
 Bước 2: Source Migration  ───────────►  Movie_API.New__/Modify__  ──►  MOVIE_TAB
```
Lợi ích 🧠: xem và làm sạch dữ liệu thô bằng SQL trước khi đưa vào IFS; bước 2 chạy lại nhiều lần mà không phải upload lại file.

**Múi giờ cho dữ liệu ngày** 📘 (từ 24R1): dùng hàm `TIME_SYS` làm giá trị mặc định trong Source Mapping, ví dụ `TIME_SYS.Convert_Utc_To_Server(INVOICE_DATE)`. Entity có thuộc tính `TimestampTZRef` thì giá trị thời gian được coi là thuộc múi giờ đó.

## B5. Chạy job, xử lý lỗi, chạy lại

📘 (trang Execute Job 26R1, nội dung đọc qua bản tóm tắt):

| Việc | Cách |
|---|---|
| Chạy | **Online**, hoặc **background job** (nên dùng cho job dài) |
| Lập lịch | **Schedule Job**: theo ngày, giờ hoặc hằng tuần |
| Xem lỗi | Mỗi dòng lỗi là một dòng ở tab **Details**, kèm thông báo |
| Lỗi do **dữ liệu nguồn** | Xóa dữ liệu, sửa nguồn, chạy lại |
| Lỗi do **basic data trong IFS** (ví dụ thiếu mã Genre) | Bổ sung basic data, rồi **Restart** |
| Restart | Chỉ xử lý lại **các dòng đang ở tab Details** (dòng lỗi). Job nguồn Oracle cần có `OBJID` trong câu select thì mới restart được |
| Clean Up | Xóa các dòng lỗi trước khi chạy mới từ đầu |
| Lịch sử | Thời điểm chạy, thời gian chạy, số lỗi, thông báo lỗi từng dòng (Execution History) |

Mẹo và giới hạn 📘:
- **Load File** chỉ dành cho File Migration, và chỉ khi tab chi tiết đang trống.
- **Unpack File** chỉ để debug: xem file đã nạp đúng chưa trước khi Execute.
- Tab **Default** sửa chung bảng với form Migration Job: đợi lần chạy xong rồi mới đổi giá trị mặc định và chạy lại. Dùng tab này để chạy **cùng một job cho nhiều site hoặc company**.
- Job hướng **Out**: đặt **Default Where** để lọc dữ liệu cần xuất.

## B6. Ví dụ đầu-cuối: nạp danh sách Movie từ file CSV

🧠 Ví dụ tự dựng theo đúng luồng ở B2–B5. Tên nút và tab có thể khác chút trên màn hình thật. Làm thật ở [Lab M.6](#lab-m6-migration-job-nạp-movie-từ-csv).

**File nguồn** `movies_legacy.csv` (dòng 4 và 5 cố tình sai):
```
MOVIE_ID;TITLE;RELEASE_DATE;GENRE;BUDGET
1001;Inception;2010-07-16;SCIFI;160000000
1002;Parasite;2019-05-30;DRAMA;11400000
1003;;2020-01-01;DRAMA;5000000
1004;Bad Budget;2021-03-03;ACTION;-10
1005;Spirited Away;2001-07-20;ANIMATION;19000000
```

**Kết quả mong đợi**:

| Dòng | Kết quả | Vì sao |
|---|---|---|
| 1001, 1002 | Vào `MOVIE_TAB` | Hợp lệ |
| 1003 | **Lỗi** | `TITLE` bắt buộc (flag `M`): luật sinh sẵn từ entity |
| 1004 | **Lỗi** | Budget âm: rule `@Override Check_Common___` tự viết ở Lab 02.4 |
| 1005 | **Lỗi**, nếu `ANIMATION` không có trong enumeration | Basic data thiếu → bổ sung rồi Restart, hoặc map sang giá trị khác |

Ba dòng lỗi chứng minh: Migration Job **không** đi đường tắt. Insert thẳng SQL thì cả 5 dòng đều vào, kể cả dòng rác.

---

# Phần C — Data Migration Manager (DMM)

> 📖 **Tóm tắt cả phần bằng một câu chuyện**
> Dự án go-live IFS phải chuyển dữ liệu từ **3 hệ thống cũ**. Cùng một khách hàng có mặt ở cả 3 hệ thống với tên viết khác nhau, mã cũ phải đổi sang mã mới, và dữ liệu phải đổ vào TEST, rồi UAT, rồi PROD nhiều lần trong suốt dự án.
> Migration Job xử lý được từng lần nạp, nhưng không quản lý nổi cả dự án như vậy. **DMM** là công cụ cho bài toán đó: lưu dữ liệu cũ, làm sạch, đánh dấu trùng, đổi mã, rồi **deploy** sang từng môi trường, có theo dõi cái gì đã đổ vào đâu, khi nào.

## C1. DMM là gì, khác Migration Job ở đâu

> 💡 **Nói đơn giản**
> - DMM (tên cũ **Smart Data Manager**) là **công cụ độc lập**, chạy theo workflow, hướng tới người làm **nghiệp vụ** ("ít hoặc không cần kiến thức kỹ thuật") 📘.
> - Migration Job = "một lần nạp". DMM = "cả dự án chuyển đổi", từ ngày đầu dự án đến go-live 📘.

| | Migration Job (Phần B) | DMM |
|---|---|---|
| Phạm vi | Một lần nạp, một nguồn → một hay vài LU | Cả dự án, nhiều nguồn, nhiều môi trường đích |
| Làm sạch / lọc trùng / đổi mã | Tự làm (SQL trên bảng IC, hoặc biểu thức mapping) | **Có sẵn**: Conversion List, Duplication Control |
| Theo dõi đã deploy gì, khi nào, sang đâu | Lịch sử từng job | Có sẵn cho từng bản ghi |
| Người dùng chính | Consultant, developer | Đội migration, nghiệp vụ |
| Hướng phát triển | Chỉ sửa lỗi (theo community) | IFS đang đầu tư |

**Khái niệm** 📘:

| Khái niệm | Ý nghĩa |
|---|---|
| **Migration Project** | "Chìa khóa" gom mọi thứ. Trước khi làm cần có: Sources, Connected Environments, Main Processes, Sprints, Migration Object Scope, Target Table Scope |
| **Source** | Hệ thống cũ, hoặc môi trường IFS đích (sau khi trích dữ liệu từ đó). Có **độ ưu tiên** dùng khi loại trùng; 1–9 dành cho môi trường đã cài hoặc đã kết nối |
| **Migration Object** | Phần tử trung tâm, ví dụ "Khách hàng". Gắn với các Target Table |
| **Target Table** | Bảng đích. Loại: Master Data, Transactional Data, Basic Data LOV, Basic Data Set Up, Work File |
| **Conversion List** | Quy tắc đổi giá trị (mã cũ → mã mới), áp dụng khi validate |
| **Duplication Control** | Đánh dấu bản ghi trùng theo tối đa **5 trường** cho mỗi bảng đích |
| **Template project** | Dự án mẫu có sẵn migration object, target table, conversion list, quy trình deploy |

## C2. Luồng dữ liệu qua các container

📘:
```
 Legacy Data ──► Input Container ──► Output Container ──► Basic Data Container ──► Deployment Container ──► IFS (TEST/UAT/PROD)
                   │ biến đổi (Conversion List, chỉ "mô phỏng" cho tới khi chuyển sang Output)
                   │ validate (Meta Data, Basic Data)
                   │ loại trùng (Duplication Control)
                   │ đánh dấu bản ghi: New / Modified / Existing / Deleted (so với lần import trước)
```
- **Input Container**: bảng chung, mỗi trường 4.000 ký tự.
  - Trạng thái dữ liệu: *Not Validated*, *Error*, *Validated by Rule Ready for Transfer*, *Validated Ready for Transfer*.
  - Người dùng chỉ được sửa "Exclude from Transfer" và "Exclude Comment".
- Khi chuyển sang Output có thể chạy kèm Meta Data Validation, Basic Data Validation và Approve.
- ⚠️ Chỉ chạy Duplication Control **sau khi** đã đặt bộ lọc nguồn và bộ lọc cột.

## C3. Deploy, bảo mật, lập lịch

**Deploy** 📘:
- Bản ghi chưa có ở đích thì INSERT qua **`New__`**; đã có thì UPDATE qua **`Modify__`**. Có thể khai báo method deploy khác. Vẫn là business logic API như Phần B.
- **Deploy without Commit** = chạy thử rồi **rollback**, kết quả ghi vào Deploy Message.
- **Deploy with Commit** mới cập nhật Deploy Status / Date Time và lấy khóa tự sinh về Target Key.
- Có quy trình **Pre / Post Deployment**; Post chỉ chạy được khi Deploy with Commit.
- Pre-deployment dạng SQL: **chỉ** `SELECT`/`WITH` trả về một giá trị; cấm DML và DDL; chạy cho **từng bản ghi**, nên tránh tính toán nặng.

**Bảo mật** 📘:
- DMM thường được cài trên **PROD** (Installed Environment).
- Kết nối sang môi trường khác qua **database link do Cloud Operations tạo**, dùng service user **`IFSMIG`** (dành riêng cho migration).
- Database link **chỉ đi từ PROD sang non-PROD**; không có link nào trỏ **vào** PROD.

**Lập lịch** 📘:
- Scheduled job tạo qua `DAT_EXECUTION_PLAN_UTIL_API.START_SCHEDULED_JOB`.
- Chỉ ở trạng thái *Active* khi không có lỗi validate (ngược lại là *Warning*).
- Mỗi scheduled job chỉ chạy **một** background job tại một thời điểm.
- Phải dựng xong project (scope, mapping, dữ liệu nguồn) **trước** khi lập lịch.

**Đối soát** 📘: **Project Analyzer** liệt kê mọi Target Table và trạng thái so với môi trường Master; chạy scan để ra báo cáo khác biệt.

---

# Phần D — Chọn công cụ nào

## D1. Bảng quyết định

> 💡 **Câu hỏi đầu tiên:** đang đổi **cái khuôn** (cấu trúc) hay đổ **nội dung** (dữ liệu nghiệp vụ)?

| Tình huống | Dùng | Phần |
|---|---|---|
| Thêm / đổi / bỏ cột, bảng, index, khóa | `.cdb`/`.upg` (cổ điển) hoặc `.ddlsource` (+ `.xetrigger`, `.dmlsource`) | A |
| Sửa dữ liệu sai **do code hoặc thiết kế cũ**, áp dụng mọi môi trường khi deploy | `.sql` trong `deploy.ini` (cổ điển) hoặc công thức Patch Data | A2, A6 |
| Nạp dữ liệu nghiệp vụ một lần (vài trăm đến vài chục nghìn dòng), một nguồn | **Migration Job** | B |
| Nạp lại định kỳ từ file hoặc bảng | Migration Job + **Schedule** (hoặc tích hợp qua API) | B5, IFS_Theory.md Phần IV |
| Dự án chuyển đổi lớn: nhiều nguồn, cần làm sạch / lọc trùng / đổi mã, nhiều lần đổ vào TEST/UAT/PROD | **DMM** | C |
| Đồng bộ liên tục với hệ thống ngoài | **Không phải migration** → REST/OData, IFS Connect | IFS_Theory.md Phần IV |
| Sửa vài dòng dữ liệu trên PROD bằng tay | Màn hình IFS, hoặc Migration Job nhỏ. **Tránh** `UPDATE` thẳng `_TAB` | B |

⚠️ **Mẫu xấu** 🧠:
- `INSERT` / `UPDATE` thẳng vào `_TAB` để "nạp nhanh" dữ liệu nghiệp vụ: bỏ qua luật, sinh dữ liệu rác.
- Để DML trong `.cdb`.
- `ALTER TABLE` trực tiếp trên môi trường đã bật Delivery Continuity.
- Dùng Execute Online SQL làm công cụ migration (xem IFS_Theory.md mục 62.2).

---

# Phần E — Thực hành

> Các lab dùng entity **Movie** của [IFS_Practice.md Lab 02.2](IFS_Practice.md#lab-022-entity-mới--tạo-bảng--deploy) và rule Budget của Lab 02.4.
> - Lab **M.0** chỉ cần một Oracle cá nhân, **không cần IFS**: làm trước để hiểu EBR.
> - Lab **M.2** dành cho dự án **cổ điển**; Lab **M.3–M.5** dành cho dự án **Delivery Continuity**. Làm nhánh phù hợp với câu trả lời ở Lab M.1.
> - Mọi lab chạy trên DB **dev cá nhân**, không chạy trên môi trường chung.

## Lab M.0 Thử EBR bằng Oracle thuần (không cần IFS)

📖 [A3](#a3-kiến-thức-oracle-nền-ebr), [A5](#a5-mẫu-chung-mở-rộng--chuyển-dữ-liệu--thu-gọn) · 🧠 Oracle thuần, cú pháp chuẩn Oracle 19c/23ai, đối chiếu Oracle docs nếu báo lỗi

**Mục tiêu:** tự tay thấy "hai phiên bản code nhìn cùng một bảng theo hai cách" và trigger chép dữ liệu giữa chúng. Đây chính là cơ chế đằng sau `RATING_$1` ở A6.

**Chuẩn bị:** một Oracle cá nhân, ví dụ Docker:
```bash
docker run -d --name ora-free -p 1521:1521 -e ORACLE_PASSWORD=Oracle123 gvenzl/oracle-free
# kết nối: SYSTEM/Oracle123@localhost:1521/FREEPDB1
```

**Bước 1 — Tạo user có bật edition và tạo edition mới** (đăng nhập `SYSTEM`, vào PDB `FREEPDB1`):
```sql
CREATE USER ebr_demo IDENTIFIED BY ebr_demo QUOTA UNLIMITED ON users;
GRANT CREATE SESSION, CREATE TABLE, CREATE VIEW, CREATE PROCEDURE, CREATE TRIGGER TO ebr_demo;
ALTER USER ebr_demo ENABLE EDITIONS;
CREATE EDITION v2;                      -- con của ORA$BASE
GRANT USE ON EDITION v2 TO ebr_demo;
```

**Bước 2 — "Phiên bản 1"** (đăng nhập `ebr_demo`; mặc định ở edition `ORA$BASE`):
```sql
CREATE TABLE movie_rtb (
   movie_id NUMBER PRIMARY KEY,
   title    VARCHAR2(100),
   rating   NUMBER(3,1)
);
CREATE EDITIONING VIEW movie_tab AS
   SELECT movie_id, title, rating FROM movie_rtb;

INSERT INTO movie_tab VALUES (1, 'Inception', 7.0);
INSERT INTO movie_tab VALUES (2, 'Parasite',  6.5);
COMMIT;
```

**Bước 3 — Mở rộng: thêm cột mới** (bảng không có phiên bản, nên thêm một lần dùng chung):
```sql
ALTER TABLE movie_rtb ADD (rating_$1 NUMBER(3,1));
```

**Bước 4 — "Phiên bản 2"**: view mới và forward cross-edition trigger, tạo **trong edition v2**:
```sql
ALTER SESSION SET EDITION = v2;

CREATE OR REPLACE EDITIONING VIEW movie_tab AS
   SELECT movie_id, title, rating_$1 AS rating FROM movie_rtb;

CREATE OR REPLACE TRIGGER movie_fwd_xet
   BEFORE INSERT OR UPDATE ON movie_rtb
   FOR EACH ROW
   FORWARD CROSSEDITION
   DISABLE
BEGIN
   :new.rating_$1 := :new.rating + 2;   -- giống ví dụ Patch Data của IFS
END;
/
ALTER TRIGGER movie_fwd_xet ENABLE;
```

**Bước 5 — Điền bù dòng cũ** (giống `.dmlsource`; tính từ cột cũ nên chạy lại vẫn an toàn):
```sql
UPDATE movie_rtb SET rating_$1 = rating + 2;
COMMIT;
```

**Bước 6 — Quan sát hai phiên bản chạy song song.** Mở **2 cửa sổ SQL**:
```sql
-- Cửa sổ A: "người dùng code cũ"
ALTER SESSION SET EDITION = ORA$BASE;
SELECT * FROM movie_tab;                          -- thấy rating cũ: 7.0, 6.5
INSERT INTO movie_tab VALUES (3, 'Spirited Away', 8.0);
COMMIT;

-- Cửa sổ B: "người dùng code mới"
ALTER SESSION SET EDITION = v2;
SELECT * FROM movie_tab;                          -- thấy 9.0, 8.5 và 10.0 (dòng 3 do trigger tính)
SELECT * FROM movie_rtb;                          -- bảng thật có cả RATING và RATING_$1
```

**Bước 7 — Thử ràng buộc của editioning view:**
```sql
TRUNCATE TABLE movie_tab;      -- ⚠️ phải LỖI: editioning view không cho DDL
```

✅ **Đạt khi:**
- [ ] Cửa sổ A và B cùng `SELECT * FROM movie_tab` nhưng ra **giá trị rating khác nhau**.
- [ ] Dòng 3 do "code cũ" insert vẫn có `rating_$1 = 10.0` nhờ trigger.
- [ ] Chạy lại bước 5 lần nữa, giá trị **không đổi**.
- [ ] `TRUNCATE` trên view bị lỗi.
- [ ] Giải thích được: trong IFS, bước 3 ↔ `.ddlsource`, bước 4 trigger ↔ `.xetrigger`, bước 5 ↔ `.dmlsource`, bước 4 view ↔ editioning view do generator sinh.

Dọn dẹp: `DROP USER ebr_demo CASCADE; DROP EDITION v2 CASCADE;` (bằng SYSTEM).

## Lab M.1 Dự án đang dùng cách nào?

📖 [0.3](#03-những-câu-phải-hỏi-team-trước), [A1](#a1-vì-sao-cần-script-nâng-cấp)

1. Trong repo dự án (thư mục source các component), tìm file theo đuôi:
   ```powershell
   Get-ChildItem -Recurse -Include *.cdb,*.upg,*.ddlsource,*.dmlsource,*.xetrigger | Group-Object Extension | Select-Object Name, Count
   ```
2. Mở 1–2 file mỗi loại. Ghi lại: khung `DECLARE/BEGIN`, cách đặt `@CodeRegistration`, có dùng bản `#` không.
3. Mở `deploy.ini` của component Cust. Tìm mục `[ComponentUpgrade]`.
4. Chạy câu SQL ở mục 0.3 trên DB dev: `MOVIE_TAB` (hoặc một bảng Core như `CUSTOMER_INFO_TAB`) là TABLE hay VIEW?
5. Hỏi team câu 1 và 4 trong bảng 0.3.

✅ **Đạt khi** viết được 3 dòng:
- (1) Dự án dùng **cổ điển** hay **Delivery Continuity**.
- (2) File mẫu sẽ copy khung khi viết script mới.
- (3) Dữ liệu cũ được nạp bằng công cụ gì.

## Lab M.2 (cổ điển) Thêm cột `C_` bằng `.cdb`

📖 [A2](#a2-cách-cổ-điển-cdb-upg-sql-và-deployini) · Làm nếu Lab M.1 ra "cổ điển"

**Yêu cầu:** thêm cột tùy biến `C_LANGUAGE` (VARCHAR2(10), không bắt buộc) vào Movie, và điền `'EN'` cho mọi dòng cũ.

1. Thêm attribute vào entity (layer Cust nếu Movie là Core; xem IFS_Theory.md 12.5). Generate, rồi mở `.cre` để xem cột được sinh thế nào.
2. Tạo `.cdb` bằng menu Developer Studio, giữ phần tối thiểu:
   ```sql
   DECLARE
      table_name_ VARCHAR2(30) := 'MOVIE_TAB';
      columns_    Database_SYS.ColumnTabType;
   BEGIN
      Database_SYS.Reset_Column_Table(columns_);
      Database_SYS.Set_Table_Column(columns_, 'C_LANGUAGE', 'VARCHAR2(10)', 'Y');
      Database_SYS.Create_Or_Replace_Table(table_name_, columns_, '&IFSAPP_DATA', NULL, TRUE);
   END;
   ```
3. Viết file `.sql` điền dữ liệu, **có điều kiện chặn chạy 2 lần**:
   ```sql
   UPDATE movie_tab SET c_language = 'EN' WHERE c_language IS NULL;
   COMMIT;
   ```
   Khai báo file này trong `deploy.ini`, mục `[ComponentUpgrade]`, theo mẫu đã thấy ở Lab M.1.
4. Deploy `.cdb` **trước**, rồi đến entity / package, rồi đến `.sql`.
5. **Chạy lại** `.cdb` và `.sql` thêm một lần nữa.

✅ **Đạt khi:**
- [ ] `DESC movie_tab` có `C_LANGUAGE`.
- [ ] Mọi dòng cũ có `'EN'`.
- [ ] Chạy lại lần 2 **không lỗi** và **không đổi** dữ liệu.
- [ ] `.cdb` không có DML và không có `-- [END IFS COMPLETE BLOCK]`.

## Lab M.3 (Delivery Continuity) Thêm cột bắt buộc

📖 [A4](#a4-delivery-continuity-ifs-dùng-ebr-thế-nào), [A7](#a7-công-thức-2-thêm-cột-bắt-buộc) · Làm nếu Lab M.1 ra "Delivery Continuity"

**Yêu cầu:** thêm cột **bắt buộc** `C_LANGUAGE` (VARCHAR2(10)) cho Movie; dòng cũ và dòng do code cũ ghi trong lúc nâng cấp đều nhận `'EN'`.

1. **Entity**: thêm `public CLanguage TEXT(10) AMIUL;` (🧠 tên attribute và cú pháp kiểu dữ liệu theo quy ước dự án). Generate.
2. **`.ddlsource`**: theo A7 bước 2, ID `MOVIE_ADD_C_LANGUAGE_<VER>`, cột tạo `'Y'` (nullable).
3. **`.xetrigger`**: **cùng ID**; gán `'EN'` khi `:new.C_LANGUAGE IS NULL`.
4. **`.dmlsource`**: ID **riêng** `POPULATE_MOVIE_C_LANGUAGE_<VER>`:
   - `Run_Chunk_Update#` với `UPDATE ... SET C_LANGUAGE = 'EN' WHERE C_LANGUAGE IS NULL`
   - sau đó `Mark_Column_Not_Null#`.
5. Deploy theo trình tự dự án; kiểm tra trên DB:
   ```sql
   SELECT COUNT(*) FROM movie_tab WHERE c_language IS NULL;       -- phải = 0
   SELECT column_name, nullable FROM user_tab_columns
   WHERE  table_name = 'MOVIE_RTB' AND column_name = 'C_LANGUAGE'; -- nullable = 'N'
   ```
6. **Thử nghiệm thất bại có chủ đích**: trên DB dev, tạm bỏ bước `Run_Chunk_Update#`, để một dòng NULL rồi chạy `Mark_Column_Not_Null#`. Quan sát lỗi, sau đó khôi phục.

✅ **Đạt khi:**
- [ ] Không còn dòng NULL; cột là NOT NULL.
- [ ] Tạo Movie mới qua projection mà không truyền Language thì bị lỗi bắt buộc (flag `M`).
- [ ] Giải thích được vì sao **không** thể tạo cột NOT NULL ngay ở bước 2.

## Lab M.4 (Delivery Continuity) Sửa dữ liệu Budget

📖 [A6](#a6-công-thức-1-sửa-dữ-liệu-patch-data)

**Yêu cầu:** phát hiện `BUDGET` đang lưu theo đơn vị **nghìn**. Phiên bản mới lưu theo **đồng**: `BUDGET_$1 = BUDGET * 1000`.

1. **Entity**: `Budget` thêm `DbRealColumnName "BUDGET_$1";`
2. **`.ddlsource`**: thêm cột `BUDGET_$1 NUMBER`, ID `MOVIE_BUDGET_UNIT_FIX_<VER>`.
3. **`.xetrigger`** (cùng ID): `:new.BUDGET_$1 := :new.BUDGET * 1000;`
4. **`.dmlsource`** (ID riêng): `UPDATE ... SET BUDGET_$1 = BUDGET * 1000` qua `Run_Chunk_Update#`.
5. Kiểm tra editioning view đã trỏ `BUDGET_$1 AS budget`.
6. **Kiểm tra tính chạy lại an toàn**: chạy lại khối DML lần nữa trên dev.
7. Rule "Budget không âm" từ Lab 02.4 có cần sửa không? (Gợi ý: rule viết theo attribute `budget_`, không theo tên cột.)

✅ **Đạt khi:**
- [ ] `SELECT budget FROM movie_tab` trả về giá trị đã nhân 1000.
- [ ] Bảng thật vẫn còn cột `BUDGET` cũ, giá trị cũ.
- [ ] Chạy lại DML **không** nhân thêm lần nữa.
- [ ] Trả lời được câu 7.

## Lab M.5 (Delivery Continuity) Dọn cột cũ

📖 [A10](#a10-công-thức-5-bỏ-cột-bỏ-bảng-bỏ-cột-bắt-buộc)

**Yêu cầu:** sau Lab M.4, bỏ cột `BUDGET` cũ.

1. **`.ddlsource`**: `Obsolete_Column#` với `column_name_ => 'BUDGET'` (**tên cột DB**), `force_drop_ => FALSE`, ID `MOVIE_OBSOLETE_OLD_BUDGET_<VER>`.
2. Deploy, rồi kiểm tra:
   ```sql
   SELECT * FROM installation_obsolete_columns_rtb WHERE column_name = 'BUDGET';  -- 🧠 tên cột trong bảng dictionary có thể khác
   ```
3. Trên **dev**, chạy cleanup bằng tay:
   ```sql
   BEGIN Installation_SYS.Process_Obsolete_Columns; END;
   /
   SELECT column_name FROM user_tab_columns WHERE table_name = 'MOVIE_RTB';  -- thấy OBSOLETE$BUDGET
   ```
4. Trả lời: nếu đặt `force_drop_ => TRUE` thì khác gì? Khi nào được phép?

✅ **Đạt khi:**
- [ ] Cột cũ được đổi tên thành `OBSOLETE$...`, dữ liệu vẫn còn.
- [ ] Màn hình Movie vẫn chạy bình thường.
- [ ] Trả lời được câu 4.

## Lab M.6 Migration Job: nạp Movie từ CSV

📖 [B2](#b2-dữ-liệu-đi-qua-business-logic-thế-nào)–[B6](#b6-ví-dụ-đầu-cuối-nạp-danh-sách-movie-từ-file-csv) · 🧠 tên nút / tab đối chiếu màn hình thật

**Chuẩn bị:** file `movies_legacy.csv` ở mục B6 (sửa `GENRE` theo **db value** thật của enumeration ở Lab 02.1); rule Budget của Lab 02.4 đã deploy.

**Bước 1 — Job đọc file vào bảng container**
1. Mở **Migration Job** → New:
   - Job Id `C_MOV_FILE`
   - Procedure `CREATE_TABLE_FROM_FILE`
   - Note Text ghi mục đích.
2. Tab **File Configuration**: tên file, ký tự phân cách `;`, có 1 dòng tiêu đề.
3. Tab **File Mapping**: khai báo 5 cột (hoặc dùng action đọc cột từ file nếu có).
4. **Load File** / chọn file → **Unpack File** để xem dữ liệu đã tách cột đúng chưa → **Execute**.
5. Kiểm tra bằng SQL:
   ```sql
   SELECT * FROM ic_c_mov_file_tab;     -- tên theo quy tắc IC_<JOB_ID>_TAB
   ```

**Bước 2 — Job nạp từ bảng container vào Movie**
1. New job: Job Id `C_MOV_LOAD`; Procedure = loại **Source Migration** (`MIGRATE_SOURCE_DATA` hoặc tên tương đương trong danh sách); **View Name** = `MOVIE`.
2. Kiểm tra: Method List tự có `Movie_API.New__`; Source Mapping tự điền theo view.
3. Tab **Database Information**: nguồn = `IC_C_MOV_FILE_TAB`, có `OBJID` (hoặc `ROWID AS OBJID`) để restart được.
4. Source Mapping: map `RELEASE_DATE` bằng biểu thức `TO_DATE(RELEASE_DATE, 'YYYY-MM-DD')`; map `GENRE` vào `GENRE_DB` (hoặc client value, tùy mapping).
5. **Execute online**.

**Bước 3 — Xử lý lỗi và chạy lại**
1. Mở tab **Details** / lịch sử: phải thấy lỗi ở 1003 (thiếu Title), 1004 (Budget âm), có thể cả 1005 (Genre).
2. Sửa dữ liệu nguồn trong bảng IC:
   ```sql
   UPDATE ic_c_mov_file_tab SET title = 'Untitled 1003' WHERE movie_id = '1003';
   UPDATE ic_c_mov_file_tab SET budget = '0' WHERE movie_id = '1004';
   COMMIT;
   ```
3. **Restart**: chỉ các dòng lỗi được xử lý lại.
4. Thử chạy **lại toàn bộ** job lần nữa: các dòng đã có sẽ lỗi trùng khóa với `New__`. Thêm `Modify__` / dùng cơ chế insert-or-update để chạy lại an toàn, và ghi lại cách đã làm.

✅ **Đạt khi:**
- [ ] Ban đầu đúng 2–3 dòng lỗi, với thông báo trùng với thông báo khi nhập trên màn hình.
- [ ] Sau Restart, đủ 5 dòng trong `movie_tab`, có `OBJVERSION` / `ROWKEY` đầy đủ.
- [ ] Giải thích được vì sao dòng 1004 bị từ chối dù không viết gì trong Migration Job.
- [ ] Biết cách làm cho job chạy lại an toàn.

## Lab M.7 Chuyển Migration Job sang môi trường khác

📖 [B4](#b4-các-loại-migration-và-procedure) (Export/Import Migration Definition), [IFS_Theory.md mục 67](IFS_Theory.md#67-luồng-cấu-hình-configuration-đi-qua-các-môi-trường-thế-nào)

1. Dùng loại **Export/Import Migration Definition** để xuất `C_MOV_FILE` và `C_MOV_LOAD` ra file.
2. Hỏi team: dự án chuyển Migration Job bằng file export này, hay gói trong **Application Configuration Package**? (⚠️ trang IFS "Migration jobs and external files" bị CAPTCHA, chưa xác minh được. Hãy mở bằng trình duyệt.)
3. Nếu có môi trường thứ hai (dev của đồng nghiệp hoặc TEST): import, rồi so sánh header và mapping.

✅ **Đạt khi** job ở môi trường đích giống hệt nguồn, và bạn biết quy trình chuyển job **chuẩn của dự án**.

## Lab M.8 (tùy chọn) Dạo một vòng DMM

📖 [Phần C](#phần-c--data-migration-manager-dmm) · Chỉ làm nếu dự án có DMM

1. Tìm Data Migration Manager trong navigator; mở một **template project** nếu có.
2. Ghi lại: Sources, Connected Environments, Migration Objects, Target Tables của project.
3. Lần theo một Migration Object qua **Input → Output → Basic Data → Deployment**; xem trạng thái dữ liệu từng bước.
4. Thử **Deploy without Commit** một bản ghi; đọc Deploy Message.
5. Khóa học miễn phí IFS Academy: *"Smart Data Manager Essentials"* (theo gợi ý trên community).

✅ **Đạt khi** vẽ lại được luồng container của project thật và giải thích được with / without Commit.

---

# Phần F — Ôn tập

## F1. Tự đánh giá

| # | Tôi làm được… | Lab |
|---|---|---|
| 0 | Trả lời được các câu ở Phần R mà không mở lại IFS_Theory.md: entity sinh ra gì, flag `AMIUL`, thứ tự deploy, luồng `New__` / `attr_`, rule đặt ở đâu, vì sao không rollback được delivery | Phần R |
| 1 | Phân biệt 3 nghĩa của "migration" và chọn đúng công cụ cho một tình huống | Phần D |
| 2 | Biết dự án của mình dùng cổ điển hay Delivery Continuity, và file mẫu ở đâu | M.1 |
| 3 | Viết `.cdb` + `.sql` chạy lại an toàn | M.2 |
| 4 | Giải thích edition, editioning view, cross-edition trigger bằng ví dụ tự chạy | M.0 |
| 5 | Viết đủ 4 file (`.entity`, `.ddlsource`, `.xetrigger`, `.dmlsource`) cho thêm cột bắt buộc / patch dữ liệu | M.3, M.4 |
| 6 | Bỏ cột đúng cách, không mất dữ liệu | M.5 |
| 7 | Tạo, chạy, sửa lỗi, restart một Migration Job | M.6 |
| 8 | Biết quy trình chuyển Migration Job giữa các môi trường của dự án | M.7 |

## F2. Câu hỏi tự kiểm tra (có đáp án)

<details><summary>1. Vì sao file <code>.entity</code> không đủ để đổi cấu trúc một bảng đã có dữ liệu?</summary>

`.entity` chỉ mô tả **trạng thái cuối**. Từ nó sinh được `.cre` (tạo bảng mới), nhưng không biết "đường đi" từ cấu trúc cũ sang mới: thêm cột nào, điền dữ liệu cũ thế nào. Đường đi đó nằm ở `.cdb`/`.upg`/`.sql` (cổ điển) hoặc `.ddlsource`/`.xetrigger`/`.dmlsource` (Delivery Continuity).
</details>

<details><summary>2. Vì sao <code>.cdb</code> phải "chạy lại được nhiều lần"?</summary>

Vì nó có thể chạy trên những môi trường ở trạng thái khác nhau (đã có cột hoặc chưa), và có thể bị chạy lại khi deploy lại. Dùng `Database_SYS.Create_Or_Replace_Table` (chỉ thêm phần thiếu) thay cho `CREATE TABLE` / `ALTER TABLE ADD` trần.
</details>

<details><summary>3. Trong Delivery Continuity, vì sao không được <code>ALTER TABLE ... MODIFY</code> để đổi kiểu cột?</summary>

Trong giai đoạn Apply, **code cũ vẫn đang chạy** và dùng cột đó. Đổi kiểu tại chỗ làm code cũ lỗi ngay. Ngoài ra `_TAB` là editioning view, không cho DDL. Cách đúng là thêm cột `_$1`, đồng bộ bằng trigger, điền bù, chuyển view, rồi bỏ cột cũ.
</details>

<details><summary>4. <code>.ddlsource</code> và <code>.xetrigger</code> dùng chung hay riêng <code>@CodeRegistration</code>? Còn <code>.dmlsource</code>?</summary>

DDL và XET **dùng chung** một ID (trigger thuộc cùng thay đổi cấu trúc). DML dùng **ID riêng**.
</details>

<details><summary>5. Trigger và DML trong ví dụ Patch Data đều "cộng 2". Có bị cộng hai lần không?</summary>

Không. Cả hai đều tính `RATING_$1 = RATING + 2`, tức tính **từ cột cũ** sang cột mới. Chạy bao nhiêu lần kết quả vẫn như nhau. Chỉ bị cộng dồn nếu viết `SET RATING = RATING + 2` (sửa tại chỗ).
</details>

<details><summary>6. Thêm cột bắt buộc: vì sao tạo nullable trước?</summary>

Dòng cũ chưa có giá trị, và code cũ (đang chạy trong Apply) không biết điền cột này. Phải tạo nullable → trigger điền cho dòng mới → điền bù dòng cũ → `Mark_Column_Not_Null#` cuối cùng.
</details>

<details><summary>7. <code>Obsolete_Column#</code> nhận tên attribute hay tên cột? <code>force_drop_ => TRUE</code> nguy hiểm thế nào?</summary>

Tên **cột DB**, ví dụ `'RATING'`, không phải `Rating`. `force_drop_ => TRUE` bỏ qua cơ chế "đổi tên `OBSOLETE$` rồi giữ lại" và **xóa luôn**, dữ liệu không lấy lại được.
</details>

<details><summary>8. Vì sao nạp dữ liệu bằng Migration Job "an toàn" hơn <code>INSERT INTO movie_tab</code>?</summary>

Migration Job ghép dữ liệu thành `attr_` rồi gọi `New__` / `Modify__`, nên mọi flag (`M`, `I`, `U`), `Check_Insert___`, `@Override` rule, chuyển đổi enumeration, `OBJVERSION`/`ROWKEY`/history đều chạy. Dòng lỗi được log riêng và restart được. Insert thẳng bỏ qua tất cả những thứ đó.
</details>

<details><summary>9. Job lỗi vì thiếu mã Genre trong IFS. Xử lý thế nào? Còn nếu lỗi do file nguồn sai định dạng?</summary>

Thiếu basic data trong IFS → bổ sung basic data rồi **Restart** (chỉ chạy lại dòng lỗi). File nguồn sai → xóa dữ liệu đã nạp / **Clean Up**, sửa file, chạy lại.
</details>

<details><summary>10. Khi nào chọn DMM thay vì Migration Job?</summary>

Khi là **cả một dự án chuyển đổi**: nhiều hệ thống nguồn, cần làm sạch, loại trùng, đổi mã (Conversion List), đổ nhiều lần vào TEST/UAT/PROD, và cần theo dõi bản ghi nào đã deploy sang đâu, khi nào. Nạp một lần, một nguồn thì Migration Job là đủ.
</details>

<details><summary>11. Database link của DMM đi theo chiều nào? Vì sao?</summary>

Chỉ **từ PROD sang non-PROD**; không có link trỏ vào PROD. Lý do bảo mật: môi trường thấp hơn không được phép với vào PROD. Link do Cloud Operations tạo với user `IFSMIG`.
</details>

<details><summary>12. Dự án cũ dùng <code>.cdb</code> muốn chuyển sang Delivery Continuity. Các bước chính?</summary>

1. `Prepare_Table_For_EBR` cho mọi bảng tùy biến trong `2520-cust.upg` (và khai báo trong `deploy.ini` nếu cần).
2. Đổi DDL sang trỏ `_RTB`.
3. Chuyển `.cdb` sang `.ddlsource`: làm rỗng CDB → sinh `.cre` → dán vào `.ddlsource` → chuyển sequence / index. Chỉ chuyển DDL, không chuyển DML đã chạy.
4. Test trên non-production.
</details>

## F3. Bảng thuật ngữ

| Thuật ngữ | Nghĩa |
|---|---|
| **Schema migration** | Đổi cấu trúc DB (bảng, cột, khóa) kèm sửa dữ liệu theo |
| **Data migration** | Nạp dữ liệu nghiệp vụ từ nguồn ngoài vào IFS |
| **`.cre`** | Script tạo bảng do Developer Studio sinh từ entity |
| **`.cdb`** | Script đổi cấu trúc kiểu cổ điển, chạy lại được, không chứa DML |
| **`.upg`** | Script nâng cấp theo version, khai báo trong `deploy.ini` |
| **`deploy.ini` `[ComponentUpgrade]`** | Bảng "lên version X thì chạy file Y" |
| **Delivery Continuity** | Tính năng 25R2+ cho cập nhật gần như không dừng hệ thống (component FNDNZD) |
| **EBR** | Edition-Based Redefinition (Oracle): nhiều phiên bản code chạy song song trên cùng database |
| **Edition** | Một phiên bản của tập object code (view, package, trigger) |
| **`_RTB`** | Bảng thật sau khi EBR ("real table") |
| **Editioning view** | View mỏng mang tên `_TAB`, mỗi edition có bản riêng; không cho DDL |
| **`_$1`** | Hậu tố cột "phiên bản mới" của một cột cũ |
| **`.ddlsource`** | File thay đổi cấu trúc (Delivery Continuity) |
| **`.xetrigger`** | File cross-edition trigger (forward / reverse) |
| **`.dmlsource`** | File điền bù dữ liệu (Delivery Continuity) |
| **`@CodeRegistration`** | ID đăng ký một khối thay đổi; DDL + XET chung ID, DML ID riêng |
| **Apply / Cutover / Cleanup** | Ba giai đoạn của một lần cập nhật online |
| **`Run_Chunk_Update#`** | UPDATE theo từng lô nhỏ |
| **`Obsolete_Column#` / `Obsolete_Table#`** | Đánh dấu bỏ; Cleanup đổi tên `OBSOLETE$…` |
| **Migration Job** | Định nghĩa một lần nạp / xuất dữ liệu trong Data Migration tool |
| **Procedure (của job)** | Loại job, ví dụ `CREATE_TABLE_FROM_FILE`, `INSERT_OR_UPDATE` |
| **Container table `IC_<JOB_ID>_TAB`** | Bảng tạm chứa dữ liệu thô đọc từ file |
| **Restart / Clean Up** | Chạy lại dòng lỗi / xóa dòng lỗi |
| **DMM** | Data Migration Manager (tên cũ Smart Data Manager) |
| **Migration Object / Target Table** | Đơn vị dữ liệu cần chuyển / bảng đích trong DMM |
| **Conversion List** | Quy tắc đổi mã cũ sang mã mới trong DMM |
| **`IFSMIG`** | Service user dành cho database link migration |

---

## Nguồn

**Đổi cấu trúc DB — IFS Cloud 26R1** 📘
- [Developing Code for Delivery Continuity](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/225_reduced_downtime_delivery/)
- [Oracle Edition Based Redefinition in IFS Cloud](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/225_reduced_downtime_delivery/005_ebr_intro/)
- [Preparing for EBR](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/225_reduced_downtime_delivery/010_ebr_prep/)
- [Migrating from CDB Files](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/225_reduced_downtime_delivery/020_code_changes/020_uptime_changes/010_migrating_cdbs/)
- [How-To Guides for Online Upgrades](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/225_reduced_downtime_delivery/030_how_to/):
  - [Patch Data](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/225_reduced_downtime_delivery/030_how_to/010_patching_data/)
  - [Change Column Data Type](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/225_reduced_downtime_delivery/030_how_to/020_changing_data_type/)
  - [Change Primary Keys](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/225_reduced_downtime_delivery/030_how_to/030_change_primary_keys/)
  - [Add a Mandatory Column](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/225_reduced_downtime_delivery/030_how_to/040_adding_mandatory_column/)
  - [Obsolete Columns](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/225_reduced_downtime_delivery/030_how_to/050_obsolete_column/)
  - [Obsolete Tables](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/225_reduced_downtime_delivery/030_how_to/060_obsolete_table/)
  - [Obsolete Mandatory Columns](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/225_reduced_downtime_delivery/030_how_to/070_obsolete_mandatory_column/)
- Chỉ đọc được tiêu đề, chưa đọc nội dung: [Deploying Upgrade (26R1)](https://docs.ifs.com/techdocs/26r1/070_remote_deploy/040_upgrading_system/040_deploying_upgrade/) (Pre-scripts → Main Upgrade → Post-Scripts → Clean and Drop)

**Data Migration tool** 📘
- [Data Migration (26R1)](https://docs.ifs.com/techdocs/26r1/030_administration/050_data_management/050_data_migration/)
- [Data Migration Job (26R1)](https://docs.ifs.com/techdocs/26r1/030_administration/050_data_management/050_data_migration/010_data_migration/)
- [Migration Types (26R1)](https://docs.ifs.com/techdocs/26r1/030_administration/050_data_management/050_data_migration/030_migration_types/)
- [Execute Job (26R1)](https://docs.ifs.com/techdocs/26r1/030_administration/050_data_management/050_data_migration/021_execute_migration_job/)
- [Rules (26R1)](https://docs.ifs.com/techdocs/26r1/030_administration/050_data_management/050_data_migration/010_data_migration/060_rules/)
- [Data Migration Procedures (24R2)](https://docs.ifs.com/techdocs/24r2/030_administration/050_data_management/050_data_migration/060_basic_data/010_procedures) — chưa đọc được nội dung, tên procedure lấy từ đoạn trích tìm kiếm
- [Migrate from file to single LU (24R2)](https://docs.ifs.com/techdocs/24r2/030_administration/050_data_management/050_data_migration/030_migration_types/010_file_migration/020_migrate_to_single_lu)
- Bị CAPTCHA, cần mở bằng trình duyệt:
  - [Create Table from File (23R2)](https://docs.ifs.com/techdocs/23r2/030_administration/050_data_management/050_data_migration/030_migration_types/010_file_migration/010_create_table_from_file)
  - [Export/Import (23R2)](https://docs.ifs.com/techdocs/23r2/030_administration/050_data_management/050_data_migration/030_migration_types/050_export_import)
  - [Default Rules (23R2)](https://docs.ifs.com/techdocs/23r2/030_administration/050_data_management/050_data_migration/060_basic_data/020_default_rules)
  - [Migration jobs and external files (Tailoring, 23R2)](https://docs.ifs.com/techdocs/23r2/040_tailoring/300_extensibility/600_integration/060_mig_jobs_and_ext_files)

**Data Migration Manager (26R1)** 📘
- [Data Migration Manager](https://docs.ifs.com/techdocs/26r1/030_administration/050_data_management/080_data_migration_manager/)
- Các trang con:
  - [Project Setup](https://docs.ifs.com/techdocs/26r1/030_administration/050_data_management/080_data_migration_manager/010_project_setup/)
  - [Migration Scope](https://docs.ifs.com/techdocs/26r1/030_administration/050_data_management/080_data_migration_manager/020_migration_scope/)
  - [Input Container](https://docs.ifs.com/techdocs/26r1/030_administration/050_data_management/080_data_migration_manager/060_input_container/)
  - [Deployment Container](https://docs.ifs.com/techdocs/26r1/030_administration/050_data_management/080_data_migration_manager/090_deployment_container/)
  - [Schedule Migration](https://docs.ifs.com/techdocs/26r1/030_administration/050_data_management/080_data_migration_manager/110_schedule_migration/)
- Chưa đọc: 030 Target Table Definition, 040 Legacy Source Data Import, 050 Map Legacy Data, 070 Output Container, 080 Basic Data Container, 100 Extra Configurations (cùng thư mục trên).

**IFS Community**
- [IFS Data Migration Tool future](https://community.ifs.com/data-migration-333/ifs-data-migration-tool-future-28753)
- [Data migration in IFS Cloud](https://community.ifs.com/data-migration-333/data-migration-in-ifs-cloud-28518)
- [Best practice for grouping migration jobs and promoting to prod (25R2)](https://community.ifs.com/getting-started-with-ifs-132/best-practice-for-grouping-migration-jobs-and-promoting-to-prod-ifs-cloud-2025-r2-66078)
- [Documents on IFS data migration / Smart Data tool](https://community.ifs.com/data-migration-333/documents-on-ifs-data-migration-tool-kit-ifs-smart-data-tool-9327)

**Oracle (kiến thức nền EBR)** 🧠
- Oracle Database Development Guide, chương *Using Edition-Based Redefinition* (docs.oracle.com, chọn đúng version DB của dự án).
