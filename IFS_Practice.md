# IFS Cloud — Hướng dẫn thực hành

> **File thực hành chung cho toàn bộ lộ trình IFS.** Mỗi bài lab ghi rõ cần đọc mục nào trong **[IFS_Theory.md](IFS_Theory.md)** trước khi làm (dòng 📖).
>
> | Cặp tài liệu | Vai trò |
> |---|---|
> | [IFS_Theory.md](IFS_Theory.md) | **Lý thuyết**: đọc để hiểu |
> | **IFS_Practice.md** (file này) | **Thực hành**: làm theo từng bước, kiểm tra kết quả, tự đánh giá |
>
> **Ký hiệu:**
> - 📖 Lý thuyết cần đọc trước (link sang IFS_Theory.md)
> - 📘 Có nguồn (link ở cuối file)
> - 🧠 Kiến thức chung, cần đối chiếu
> - ⚠️ Điểm dễ sai
> - ✅ **Kết quả cần thấy**

---

## Lộ trình theo module (Excel)

| Module | Năng lực cần đạt | Thực hành | Lý thuyết | Trạng thái |
|---|---|---|---|---|
| DEV-01 Developer Studio & Architecture | Setup được development environment và hiểu kiến trúc phát triển IFS | Phần 0, Lab 01.1–01.2 | [Phần I (mục 1–9)](IFS_Theory.md#phần-i--nền-tảng--kiến-trúc-dev-01) | ✅ Có nội dung |
| DEV-02 Entity & Business Logic | Thiết kế được business object và logic cơ bản | Lab 02.1–02.7 | [Phần II (mục 10–19)](IFS_Theory.md#phần-ii--entity--business-logic-dev-02) | ✅ Có nội dung |
| DEV-03 Projection & OData | Expose và thao tác business capability qua projection/API | Lab 03.1–03.7 | [Phần III (mục 20–27)](IFS_Theory.md#phần-iii--projection--odata-dev-03) | ✅ Có nội dung |
| DEV-04 API Explorer & Integration | Discover API và tích hợp hệ thống ngoài | Lab 04.1–04.7 | [Phần IV (mục 28–36)](IFS_Theory.md#phần-iv--api-explorer--integration-dev-04) | ✅ Có nội dung |
| DEV-05 IFS Cloud Web Development | Xây được page/client sử dụng projection | Lab 05.1–05.8 | [Phần V (mục 37–47)](IFS_Theory.md#phần-v--ifs-cloud-web-development-dev-05) | ✅ Có nội dung |
| DEV-06 Workflow Development | Triển khai workflow liên quan validation/automation/API | Lab 06.1–06.7 | [Phần VI (mục 48–57)](IFS_Theory.md#phần-vi--workflow-development-dev-06) | ✅ Có nội dung |
| DEV-07 Tailoring Decision | Biết khi nào không nên customize | Lab 07.1–07.6 | [Phần VII (mục 58–64)](IFS_Theory.md#phần-vii--tailoring-decision-dev-07) | ✅ Có nội dung |
| DEV-08 Build / Deploy / Debug | Hiểu flow DEV → TEST → UAT → PROD và cách xử lý lỗi | Lab 08.1–08.7 | [Phần VIII (mục 65–71)](IFS_Theory.md#phần-viii--build--deploy--debug-dev-08) | ✅ Có nội dung |

> Khi thêm module mới: thêm một mục `# DEV-0x` với các lab `Lab 0x.y`, mỗi lab có dòng 📖 trỏ sang IFS_Theory.md, và thêm tiêu chí vào phần **Tự đánh giá**.

---

## Mục lục

- [Phần 0 — Chuẩn bị môi trường (dùng chung cho mọi module)](#phần-0--chuẩn-bị-môi-trường)
  - [0.1 Checklist quyền truy cập](#01-checklist-quyền-truy-cập)
  - [0.2 Cài Developer Studio](#02-cài-developer-studio)
  - [0.3 Lấy source và tạo project](#03-lấy-source-và-tạo-project)
  - [0.4 Kết nối database dev](#04-kết-nối-database-dev)
  - [0.5 Những gì phải hỏi team dự án](#05-những-gì-phải-hỏi-team-dự-án)
- [DEV-01 — Developer Studio & Architecture](#dev-01--developer-studio--architecture)
  - [Lab 01.1 Đọc hiểu một entity Core có sẵn](#lab-011-đọc-hiểu-một-entity-core-có-sẵn)
  - [Lab 01.2 Chu trình hoàn chỉnh trên một thay đổi nhỏ](#lab-012-chu-trình-hoàn-chỉnh-trên-một-thay-đổi-nhỏ)
- [DEV-02 — Entity & Business Logic](#dev-02--entity--business-logic)
  - [Lab 02.1 Enumeration](#lab-021-enumeration)
  - [Lab 02.2 Entity mới + tạo bảng + deploy](#lab-022-entity-mới--tạo-bảng--deploy)
  - [Lab 02.3 Master–detail (parent) và reference](#lab-023-masterdetail-parent-và-reference)
  - [Lab 02.4 Business rules bằng @Override](#lab-024-business-rules-bằng-override)
  - [Lab 02.5 State machine](#lab-025-state-machine)
  - [Lab 02.6 Tùy biến entity Core ở layer Cust](#lab-026-tùy-biến-entity-core-ở-layer-cust)
  - [Lab 02.7 (khuyến khích) Unit test PL/SQL](#lab-027-khuyến-khích-unit-test-plsql)
- [DEV-03 — Projection & OData](#dev-03--projection--odata)
  - [Chuẩn bị chung: token và URL gốc](#chuẩn-bị-chung-cho-dev-03-lấy-token-và-url-gốc)
  - [Lab 03.1 Đọc và gọi một projection Core có sẵn](#lab-031-đọc-và-gọi-một-projection-core-có-sẵn)
  - [Lab 03.2 Projection đầu tiên: CRUD cho Movie](#lab-032-projection-đầu-tiên-crud-cho-movie)
  - [Lab 03.3 Giới hạn và lọc dữ liệu qua projection](#lab-033-giới-hạn-và-lọc-dữ-liệu-qua-projection)
  - [Lab 03.4 Action và function](#lab-034-action-và-function)
  - [Lab 03.5 Structure làm kết quả trả về](#lab-035-structure-làm-kết-quả-trả-về)
  - [Lab 03.6 Tùy biến projection Core ở layer Cust](#lab-036-tùy-biến-projection-core-ở-layer-cust)
  - [Lab 03.7 (khuyến khích) Bảo mật và xử lý lỗi](#lab-037-khuyến-khích-bảo-mật-và-xử-lý-lỗi)
- [DEV-04 — API Explorer & Integration](#dev-04--api-explorer--integration)
  - [Lab 04.1 Tìm API đằng sau một màn hình](#lab-041-tìm-api-đằng-sau-một-màn-hình)
  - [Lab 04.2 Metadata và OpenAPI](#lab-042-metadata-và-openapi)
  - [Lab 04.3 IAM client, service user và token](#lab-043-iam-client-service-user-và-token)
  - [Lab 04.4 Viết một client tích hợp nhỏ](#lab-044-viết-một-client-tích-hợp-nhỏ)
  - [Lab 04.5 Tái hiện và xử lý lỗi của IFS](#lab-045-tái-hiện-và-xử-lý-lỗi-của-ifs)
  - [Lab 04.6 (khuyến khích) Chiều ra: IFS gọi ra ngoài](#lab-046-khuyến-khích-chiều-ra-ifs-gọi-ra-ngoài)
  - [Lab 04.7 Tài liệu thiết kế tích hợp](#lab-047-tài-liệu-thiết-kế-tích-hợp-bài-kiểm-tra-cuối-dev-04)
- [DEV-05 — IFS Cloud Web Development](#dev-05--ifs-cloud-web-development)
  - [Lab 05.1 Đọc một client Core có sẵn](#lab-051-đọc-một-client-core-có-sẵn)
  - [Lab 05.2 Màn hình đầu tiên: menu + trang danh sách](#lab-052-màn-hình-đầu-tiên-menu--trang-danh-sách)
  - [Lab 05.3 Trang chi tiết master–detail](#lab-053-trang-chi-tiết-masterdetail)
  - [Lab 05.4 Điều kiện động, LOV và CRUD](#lab-054-điều-kiện-động-lov-và-crud)
  - [Lab 05.5 Command gọi action và function](#lab-055-command-gọi-action-và-function)
  - [Lab 05.6 Dialog: "Sao chép phim"](#lab-056-dialog-sao-chép-phim)
  - [Lab 05.7 Thêm field vào màn hình Core ở layer Cust](#lab-057-thêm-field-vào-màn-hình-core-ở-layer-cust)
  - [Lab 05.8 (khuyến khích) Tabs và Assistant](#lab-058-khuyến-khích-tabs-và-assistant)
- [DEV-06 — Workflow Development](#dev-06--workflow-development)
  - [Lab 06.1 Làm quen Workflow Manager và Designer](#lab-061-làm-quen-workflow-manager-và-designer)
  - [Lab 06.2 Validation workflow: chặn lưu khi sai luật](#lab-062-validation-workflow-chặn-lưu-khi-sai-luật)
  - [Lab 06.3 Process Enrichment bất đồng bộ: gọi ra ngoài](#lab-063-process-enrichment-bất-đồng-bộ-gọi-ra-ngoài-khi-phát-hành)
  - [Lab 06.4 User Interaction: nút "Sao chép nhanh"](#lab-064-user-interaction-nút-sao-chép-nhanh-có-hỏi-người-dùng)
  - [Lab 06.5 Version, quay lui và theo dõi](#lab-065-version-quay-lui-và-theo-dõi)
  - [Lab 06.6 Đóng gói chuyển môi trường (ACP)](#lab-066-đóng-gói-chuyển-môi-trường-acp)
  - [Lab 06.7 (khuyến khích) Gọi workflow từ bên ngoài](#lab-067-khuyến-khích-gọi-workflow-từ-bên-ngoài)
- [DEV-07 — Tailoring Decision](#dev-07--tailoring-decision)
  - [Lab 07.1 Kiểm kê tailoring của dự án](#lab-071-kiểm-kê-tailoring-của-dự-án)
  - [Lab 07.2 Phân loại 12 yêu cầu](#lab-072-phân-loại-12-yêu-cầu)
  - [Lab 07.3 Cùng một yêu cầu, hai cách làm](#lab-073-cùng-một-yêu-cầu-hai-cách-làm)
  - [Lab 07.4 Review: tìm mẫu xấu](#lab-074-review-tìm-mẫu-xấu)
  - [Lab 07.5 Viết Tailoring Decision Record](#lab-075-viết-tailoring-decision-record)
  - [Lab 07.6 (khuyến khích) Đọc trước ảnh hưởng nâng cấp](#lab-076-khuyến-khích-đọc-trước-ảnh-hưởng-nâng-cấp)
- [DEV-08 — Build / Deploy / Debug](#dev-08--build--deploy--debug)
  - [Lab 08.1 Vẽ bản đồ môi trường và luồng của dự án](#lab-081-vẽ-bản-đồ-môi-trường-và-luồng-của-dự-án)
  - [Lab 08.2 Đưa một thay đổi nhỏ đi hết luồng](#lab-082-đưa-một-thay-đổi-nhỏ-đi-hết-luồng-làm-cùng-technician)
  - [Lab 08.3 Đưa configuration qua repo](#lab-083-đưa-configuration-qua-repo)
  - [Lab 08.4 Debug phía client và API](#lab-084-debug-phía-client-và-api)
  - [Lab 08.5 Debug phía server: trace, logger, debugger](#lab-085-debug-phía-server-trace-logger-debugger)
  - [Lab 08.6 Mô phỏng sự cố và corrective delivery](#lab-086-mô-phỏng-sự-cố-và-corrective-delivery)
  - [Lab 08.7 (khuyến khích) Hiệu năng: SQL Trace và Profiling](#lab-087-khuyến-khích-hiệu-năng-sql-trace-và-profiling)
- [Xử lý sự cố thường gặp](#xử-lý-sự-cố-thường-gặp)
- [Tự đánh giá](#tự-đánh-giá)

---

# Phần 0 — Chuẩn bị môi trường

📖 Lý thuyết: [mục 3 Developer Studio](IFS_Theory.md#3-developer-studio-và-các-loại-file), [mục 4 Project types và setup](IFS_Theory.md#4-project-types-và-setup), [mục 8 Build Place](IFS_Theory.md#8-source-control-và-build-place)

## 0.1 Checklist quyền truy cập

Không có các quyền này thì không làm được lab. **Xin quyền trước tiên.**

| # | Cần gì | Dùng để | Hỏi ai |
|---|---|---|---|
| 1 | Tài khoản vào **developer.ifs.com** (hoặc file cài do IFS gửi) | Tải Developer Studio | PM / đầu mối IFS |
| 2 | **Release** IFS Cloud (ví dụ 26R1) và Service Update hiện tại | Chọn đúng bản Developer Studio | Người quản lý môi trường |
| 3 | Quyền **JFrog Artifactory** | Tải source Core (Customer Baseline) | Người quản lý Build Place |
| 4 | Quyền **Azure DevOps** của Build Place | Clone repo **Customer Solution** | Người quản lý Build Place |
| 5 | **VPN** (thường là Azure VPN) | Vào DB và môi trường dev | IT / Build Place |
| 6 | **Kết nối DB dev**: host, port, service name, user/pass có quyền deploy | Deploy code | Người quản lý môi trường |
| 7 | Tài khoản **IFS Cloud Web** ở môi trường dev | Kiểm tra kết quả trên giao diện | Admin môi trường |
| 8 | Một công cụ SQL (SQL Developer, DBeaver…) | Chạy script kiểm tra | Tự cài |

✅ Đăng nhập được IFS Cloud Web ở môi trường dev và kết nối SQL được vào DB dev.

## 0.2 Cài Developer Studio

📖 [mục 3.1](IFS_Theory.md#3-developer-studio-và-các-loại-file)

1. Vào `https://developer.ifs.com/tools/devstudio` 📘.
2. Tải bản có **2 số đầu khớp với release**, ví dụ `v26.1.x` cho **26R1** 📘.
3. Chạy installer. Không cần Visual Studio 📘.
4. Nếu lỗi không load được module: xóa `C:\Users\<user>\AppData\Roaming\DeveloperStudio\<version>` rồi cài lại 📘.

✅ Mở Developer Studio và thấy cửa sổ **Projects**.

## 0.3 Lấy source và tạo project

📖 [mục 4.3–4.4](IFS_Theory.md#4-project-types-và-setup)

Các bước 🧠 (tên màn hình có thể khác, hãy đối chiếu trang *Project Setup*):
1. `git clone <url Customer Solution>` về máy, ví dụ `D:\ifs\customer-solution`.
2. Tải và giải nén source Core đúng release + SU, ví dụ `D:\ifs\core-26.1.x`.
3. **File → New Project**, chọn project type **Customization**.
4. Chọn **Technologies**: Database, Services Layer, Web Client (chọn hết nếu chưa rõ).
5. Trỏ **source của project** tới Customer Solution, và **source tham chiếu** tới Core.
6. Chọn các **component** sẽ làm việc.

> 💡 Nếu team có file **CIF/CIFX**, dùng **Setup from CIF/CIFX** để có cấu hình giống cả đội.

✅ Thấy các component trong cửa sổ Projects và mở được một file `.entity` của Core.

## 0.4 Kết nối database dev

1. Mở **Setup Databases** 📘: Add / Remove / Edit / **Set As Main Database**.
2. Thêm kết nối DB dev rồi **Set As Main Database**.
3. Test kết nối.

✅ Kết nối OK, và khi chuột phải lên file thì thấy các lệnh **Deploy**.

> ⚠️ **Không bao giờ** trỏ Main Database vào test, UAT hay production.

## 0.5 Những gì phải hỏi team dự án

Những điểm này không tài liệu nào trả lời thay được:

1. Release và Service Update hiện tại? Dùng bản Developer Studio nào?
2. Có file **CIF/CIFX** để setup project không?
3. Có bật **FNDNZD / Delivery Continuity** không? Từ đó biết dùng `.cdb` hay `.ddlsource` (📖 [mục 7](IFS_Theory.md#7-thay-đổi-cấu-trúc-db-cre--cdb--ddlsource)).
4. **Branch chính** tên gì? Quy ước tên branch và commit message ra sao? Ai review PR?
5. Ai cấp **môi trường dev**? Có dựng được **topic environment** không?
6. Có **component hoặc entity sandbox** để làm lab không, hay dùng Try Sample Project?
7. Chuẩn riêng của dự án: prefix cột `C_`, cách đặt tên file, chính sách dùng `@Overtake`…
8. Có **code mẫu** trong Customer Solution (entity Cust, `.ddlsource` đã chạy tốt) để copy theo không?
9. *(DEV-03)* **Host, Realm IAM** và một **IAM client** để test REST API (client id/secret hoặc luồng Authorization Code)? Ai grant projection vào Permission Set?
10. *(DEV-04)* Ai có quyền **tạo IAM client / service user**? Có quy ước đặt tên client không? Ai xem được **log pod `ifsapp-odata` / `ifsapp-connect`**? Môi trường dev có cho **gọi ra Internet** (IFS Connect) không?
11. *(DEV-06)* Ai cấp quyền **`FND_BPA_AUTHOR_FNDWF`**? Dự án có quy ước đặt **Process Key** không? Ai phụ trách chuyển workflow sang môi trường khác bằng ACP? Môi trường dev có cho workflow gọi REST ra Internet không?

---

# DEV-01 — Developer Studio & Architecture

> **Năng lực cần đạt:** Setup được development environment và hiểu kiến trúc phát triển IFS.
> Hoàn thành **Phần 0 + Lab 01.1 + Lab 01.2**.
>
> Quy tắc chung: sau **mỗi** lab, chạy Static Code Analysis và bảo đảm không còn blocker/critical (📖 [mục 9](IFS_Theory.md#9-quality-gates)).

## Lab 01.1 Đọc hiểu một entity Core có sẵn

📖 Lý thuyết: [mục 5 Code layers](IFS_Theory.md#5-code-layers-core--cust-override--overtake), [mục 6 Generate → Deploy](IFS_Theory.md#6-luồng-generate--deploy), [mục 11–13](IFS_Theory.md#11-entity), [mục 16](IFS_Theory.md#16-crud-code-sinh-ra-và-luồng-xử-lý)

**Mục tiêu:** đối chiếu lý thuyết với code thật. Đây cũng là cách để xác nhận các chỗ 🧠 trong IFS_Theory.md.

1. Trong source Core, mở một entity quen thuộc, ví dụ `CustomerOrder.entity` hoặc một entity của module dự án.
2. Ghi vào sổ tay:
   - [ ] Component, các attribute `key`, 3 attribute có flag khác nhau và ý nghĩa của từng flag.
   - [ ] Các `parent` / `reference` và delete behaviour.
   - [ ] Có `states` không? Liệt kê state và event.
3. Mở file `.plsql` tương ứng:
   - [ ] Các method có `@Override` đang override method nào?
   - [ ] **Copy nguyên signature** của `Check_Common___`, `Check_Insert___`, `Check_Update___`. Đây là signature **chuẩn** cho release của bạn.
   - [ ] Tìm 3 chỗ dùng `Error_SYS` và chỗ dùng `$IF Component_..._SYS.INSTALLED`.
4. Chạy SQL trên DB dev:
   ```sql
   SELECT object_name, object_type FROM user_objects
   WHERE object_name LIKE 'CUSTOMER_ORDER%' ORDER BY 2,1;      -- thấy _TAB (hoặc _RTB), view, _API

   SELECT text FROM user_source
   WHERE name = 'CUSTOMER_ORDER_API' AND type = 'PACKAGE' ORDER BY line;  -- spec: method nào public
   ```
5. Mở thư mục *Generated Files* của entity và xem `.cre` gồm những gì.
6. **Cập nhật IFS_Theory.md**: với các chỗ 🧠 đã kiểm chứng được (signature ở mục 16–17, hậu tố method ở mục 16.1), sửa lại cho đúng và đổi thành 📘.

✅ **Đạt khi** tự giải thích được: entity gồm bảng, view, package nào; rule nào nằm ở flag, rule nào nằm ở code.

## Lab 01.2 Chu trình hoàn chỉnh trên một thay đổi nhỏ

📖 Lý thuyết: [mục 5.2 @Override](IFS_Theory.md#5-code-layers-core--cust-override--overtake), [mục 8.2 Git workflow](IFS_Theory.md#8-source-control-và-build-place), [mục 9 Quality gates](IFS_Theory.md#9-quality-gates), [mục 18 Chuẩn code](IFS_Theory.md#18-chuẩn-code-plsql-và-annotation)

**Mục tiêu:** chạy hết một vòng branch → code → deploy → kiểm tra → quality gate → commit.

1. Tạo topic branch theo mục 8.2.
2. Trong layer Cust của một entity được phép sửa, tạo `<Entity>-Cust.plsql` (nếu chưa có), rồi `@Override` **`Check_Insert___`** với một kiểm tra vô hại.
   - **Copy đúng signature** từ Lab 01.1.
   - Gọi `super(...)`.
3. **Generate** rồi **Deploy** file `-Cust.plsql`.
4. Mở IFS Cloud Web, tạo một bản ghi và xác nhận logic chạy.
5. Thử **cố tình** viết `IF x_ = NULL` và một biến không có `_` ở cuối, xem hint của Static Code Analyzer, rồi sửa lại.
6. Chạy Static Code Analysis và MCT cho project.
7. Commit và push. Không tạo PR nếu chỉ là bài tập; xóa branch sau khi xong.

✅ **Đạt khi:** deploy thành công, thấy rule chạy trên UI, quality gate sạch, và biết file nào được commit.

---

# DEV-02 — Entity & Business Logic

> **Năng lực cần đạt:** Thiết kế được business object và logic cơ bản.
> Hoàn thành **Lab 02.1–02.6** (02.7 là khuyến khích). Các tên `Movie…` chỉ là ví dụ; thay `<COMP>` bằng component sandbox của dự án.

## Lab 02.1 Enumeration

📖 Lý thuyết: [mục 14 Enumeration](IFS_Theory.md#14-enumeration)

`MovieGenre.enumeration`:
```
enumerationname MovieGenre;
component       <COMP>;

codegenproperties {
   TitleText "Movie genre";
}

values {
   value Action;
   value Comedy;
   value Drama;
   value SciFi;
}

subsets {
   subset Serious (Drama,SciFi);
}
```
1. Generate rồi Deploy.
2. Kiểm tra:
   ```sql
   SELECT Movie_Genre_API.Decode('DRAMA') FROM dual;    -- 🧠 xác nhận db value thật (DRAMA? Drama?)
   SELECT text FROM user_source WHERE name='MOVIE_GENRE_API' AND type='PACKAGE' ORDER BY line;
   ```
3. **Cập nhật IFS_Theory.md mục 14.2**: ghi db value thật có dạng gì và package có những hàm gì, rồi đổi 🧠 thành 📘.

✅ Biết chính xác **db value** của enumeration trong release của mình.

## Lab 02.2 Entity mới + tạo bảng + deploy

📖 Lý thuyết: [mục 11 Entity](IFS_Theory.md#11-entity), [mục 12 Attribute (flags)](IFS_Theory.md#12-attribute), [mục 6 Generate → Deploy](IFS_Theory.md#6-luồng-generate--deploy), [mục 7 .cdb/.ddlsource](IFS_Theory.md#7-thay-đổi-cấu-trúc-db-cre--cdb--ddlsource), [mục 16 CRUD](IFS_Theory.md#16-crud-code-sinh-ra-và-luồng-xử-lý)

`Movie.entity`:
```
entityname Movie;
component  <COMP>;

attributes {
   key        MovieId        NUMBER(10)              KMI-L;
   public     Title          TEXT(100)               AMIUL;
   public     ReleaseDate    DATE                    A-IUL;
   public     Genre          ENUMERATION(MovieGenre) AMIUL;
   public     Budget         NUMBER                  A-IU-;
   public     CreatedBy      TEXT(30)                A----;
}
```
1. **Generate**, rồi mở *Generated Files* để xem `.cre`.
2. **Tạo bảng** bằng `.ddlsource` hoặc `.cdb`, tùy dự án (mục 7). Deploy file này **trước**.
3. Deploy entity.
4. Kiểm tra:
   ```sql
   DESC movie_tab;                         -- có ROWVERSION, ROWKEY ...
   SELECT * FROM movie;                    -- view: OBJID, OBJVERSION, OBJKEY, GENRE, GENRE_DB ...
   ```
5. Test CRUD bằng test block:
   ```sql
   DECLARE
      info_ VARCHAR2(2000); objid_ VARCHAR2(2000); objversion_ VARCHAR2(2000); attr_ VARCHAR2(32000);
   BEGIN
      Client_SYS.Clear_Attr(attr_);
      Client_SYS.Add_To_Attr('MOVIE_ID', 1, attr_);
      Client_SYS.Add_To_Attr('TITLE', 'Inception', attr_);
      Client_SYS.Add_To_Attr('GENRE_DB', '<db value thật từ Lab 02.1>', attr_);
      Movie_API.New__(info_, objid_, objversion_, attr_, 'DO');
      Dbms_Output.Put_Line(objid_ || ' / ' || objversion_);
   END;
   ```
6. **Test tác dụng của flag**, không viết thêm dòng code nào:
   - [ ] Bỏ `TITLE` → lỗi bắt buộc (`M`).
   - [ ] `Modify__` đổi `MOVIE_ID` → lỗi (không có `U`).
   - [ ] Truyền `CREATED_BY` khi tạo → lỗi (không có `I`).
   - [ ] `Modify__` với `objversion_` cũ → lỗi bản ghi đã bị sửa (optimistic lock).

✅ **Đạt khi** cả 4 test flag ra đúng kết quả **mà không viết code**.

## Lab 02.3 Master–detail (parent) và reference

📖 Lý thuyết: [mục 12.2 parentkey](IFS_Theory.md#12-attribute), [mục 13 Reference / Association](IFS_Theory.md#13-reference--association)

`MovieActor.entity`:
```
entityname MovieActor;
component  <COMP>;

attributes {
   parentkey  MovieId     NUMBER(10)  PMI-L;
   key        ActorId     NUMBER(10)  KMI-L;
   public     RoleName    TEXT(100)   A-IUL;
   public     CountryCode TEXT(2)     A-IUL;
}

associations {
   parent     MovieRef    Movie(MovieId)/CASCADE;
   reference  CountryRef  IsoCountry(CountryCode);
}
```
🧠 Cú pháp chi tiết của association (dấu ngoặc, `;` hay `{ }`): **copy theo entity Core đã xem ở Lab 01.1**.

Kiểm tra:
- [ ] Tạo actor với `MOVIE_ID` không tồn tại → lỗi.
- [ ] `COUNTRY_CODE = 'XX'` → lỗi (reference tự kiểm tra).
- [ ] `Movie_API.Remove__` → các actor bị xóa theo (CASCADE).
- [ ] Bỏ `/CASCADE`, deploy lại, rồi xóa Movie còn actor → lỗi (RESTRICT mặc định).

✅ Giải thích được `parent` khác `reference` thế nào, và thấy tác dụng của delete behaviour.

## Lab 02.4 Business rules bằng @Override

📖 Lý thuyết: [mục 17 Business rules](IFS_Theory.md#17-business-rules-viết-ở-đâu-viết-thế-nào), [mục 16.4–16.5 luồng xử lý, indrec_](IFS_Theory.md#16-crud-code-sinh-ra-và-luồng-xử-lý), [mục 18.1 chuẩn code](IFS_Theory.md#18-chuẩn-code-plsql-và-annotation)

| # | Rule | Đặt ở |
|---|---|---|
| R1 | `ReleaseDate` không được ở quá khứ khi **tạo** | `Check_Insert___` |
| R2 | `Budget` ≥ 0, áp dụng **cả tạo và sửa** | `Check_Common___` |
| R3 | Tự gán `CreatedBy = user hiện tại` khi tạo | `Insert___` (trước `super`) hoặc `Prepare_Insert___` 🧠 |
| R4 | `Genre` = `SciFi` và `Budget` < 1000 thì cảnh báo (không chặn) | `Check_Common___` + `Client_SYS.Add_Info` 🧠 |

Mẫu (⚠️ **thay signature bằng bản đã copy ở Lab 01.1**):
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

@Override
PROCEDURE Check_Insert___ (
   newrec_ IN OUT movie_tab%ROWTYPE,
   indrec_ IN OUT Indicator_Rec,
   attr_   IN OUT VARCHAR2 )
IS
BEGIN
   super(newrec_, indrec_, attr_);
   IF newrec_.release_date < TRUNC(SYSDATE) THEN
      Error_SYS.Record_General(lu_name_, 'PASTRELEASE: Release date :P1 cannot be in the past.',
                               newrec_.release_date);
   END IF;
END Check_Insert___;
```
Kiểm tra:
- [ ] R1: tạo bản ghi có ngày quá khứ → lỗi; **sửa** bản ghi cũ có ngày quá khứ → vẫn được.
- [ ] R2: lỗi cả khi tạo lẫn khi sửa.
- [ ] R3: `CREATED_BY` có giá trị dù không truyền.
- [ ] R4: lưu được, nhưng có thông báo.
- [ ] Static Code Analysis: không còn lỗi **translation**.

✅ **Đạt khi** với mỗi rule giải thích được **vì sao đặt ở method đó**.

## Lab 02.5 State machine

📖 Lý thuyết: [mục 15 State machine](IFS_Theory.md#15-state-machine)

Thêm vào `Movie.entity`:
```
states {
   startstate {
      always transitionTo Planned;
   }
   state Planned {
      on GoAhead [HasBudget] transitionTo InProduction;
   }
   state InProduction {
      on Release transitionTo Released;
   }
   endstate Released {
   }
}
```
1. Generate. Xem package sinh ra những method event nào và cần viết **function điều kiện** tên gì. 🧠 Developer Studio có thể báo thiếu method; viết đúng tên được báo trong `.plsql`.
2. Vì có thêm cột `ROWSTATE`, phải cập nhật `.ddlsource`/`.cdb` (mục 7), rồi deploy.
3. Rule thêm: chỉ được sửa `Title` khi đang `Planned` (`Check_Update___`, kiểm tra `oldrec_.rowstate`).
4. Kiểm tra:
   - [ ] Bản ghi mới có `OBJSTATE = 'Planned'`.
   - [ ] GoAhead khi `Budget` null → không chuyển state.
   - [ ] Có budget → chuyển sang `InProduction`.
   - [ ] Đã `Released` mà sửa Title → lỗi.

✅ Vẽ được sơ đồ state và chỉ ra mỗi rule nằm ở đâu.

## Lab 02.6 Tùy biến entity Core ở layer Cust

📖 Lý thuyết: [mục 5 Code layers](IFS_Theory.md#5-code-layers-core--cust-override--overtake), [mục 12.5 Thêm attribute ở layer Cust](IFS_Theory.md#12-attribute), [mục 7 .cdb/.ddlsource, prefix C_](IFS_Theory.md#7-thay-đổi-cấu-trúc-db-cre--cdb--ddlsource)

Đây là **dạng công việc thực tế phổ biến nhất** trong dự án customization.

**Đề bài:** thêm cột `C_PRIORITY` (số, không bắt buộc) vào một entity Core, và chặn giá trị ngoài khoảng 1–5.

1. **Trước khi code:** việc này làm được bằng **Custom Attribute (Configuration)** không? Nếu được thì **không code** (DEV-07).
2. Tạo `<Entity>-Cust.entity`:
   ```
   entityname <Entity>;
   component  <COMP>;
   layer      Cust;

   attributes {
      public CPriority NUMBER A-IU-;     -- 🧠 xác nhận cách map ra cột C_PRIORITY theo repo dự án
   }
   ```
3. Thêm cột `C_PRIORITY` bằng `.ddlsource` hoặc `.cdb` (mẫu ở mục 7).
4. `<Entity>-Cust.plsql`: `@Override Check_Common___` để kiểm tra khoảng 1–5, có gọi `super`.
5. Generate, rồi deploy theo thứ tự: cấu trúc DB trước, entity sau.
6. Kiểm tra trên DB. Việc hiển thị trên UI cần sửa projection/client (DEV-03/05).
7. **Không** dùng `@Overtake`. Nếu buộc phải dùng, ghi lý do vào commit message.

✅ **Đạt khi** file Core **không bị sửa dòng nào**; mọi thay đổi chỉ nằm trong các file `-Cust.*`.

## Lab 02.7 (khuyến khích) Unit test PL/SQL

📖 Lý thuyết: [mục 18.5 Unit test PL/SQL](IFS_Theory.md#18-chuẩn-code-plsql-và-annotation)

1. Mở `Movie.plsql` → chuột phải → **Create PL/SQL test file** để tạo file `.pltst`.
2. Viết test cho R2 (Budget âm thì phải ra lỗi `NEGBUDGET`). Mock bảng `movie_tab` bằng `@MockTable`.
3. Chuột phải → **Run Test**.

✅ Test pass khi code đúng; sửa code cho sai thì test fail.

---

# DEV-03 — Projection & OData

> **Năng lực cần đạt:** Expose và thao tác business capability qua projection/API.
> Hoàn thành **Lab 03.1–03.6** (03.7 là khuyến khích).
>
> 💡 **Nói đơn giản**: ở DEV-02 bạn đã có entity `Movie` trong database. DEV-03 gồm 2 việc:
> 1. **Mở API** cho entity đó (viết `.projection`).
> 2. **Gọi thử API** như một hệ thống bên ngoài (Postman/curl): đọc, tạo, sửa, xóa, bấm nút nghiệp vụ.
>
> **Công cụ cần thêm:** **Postman** (hoặc Bruno, Insomnia, curl) để gọi REST API.

### Chuẩn bị chung cho DEV-03: lấy token và URL gốc

📖 [mục 26.1 URL](IFS_Theory.md#26-odata-gọi-projection-qua-rest-api), [mục 26.6 Xác thực](IFS_Theory.md#26-odata-gọi-projection-qua-rest-api)

1. Hỏi team (thêm vào danh sách ở 0.5):
   - **Host** của môi trường dev.
   - **Realm** IAM.
   - Một **IAM client** được dùng để test API (client id/secret, hoặc cho phép Authorization Code).
2. Tạo biến môi trường trong Postman:
   ```
   base  = https://<host>/main/ifsapplications/projection/v1
   token = <access token>
   ```
3. Lấy token 🧠 (theo luồng mà team cấp):
   - Mở `https://<host>/auth/realms/<Realm>/.well-known/openid-configuration` và tìm `token_endpoint`.
   - Client Credentials: gửi `POST` tới `token_endpoint` với body form `grant_type=client_credentials&client_id=...&client_secret=...&scope=openid`.
   - Hoặc dùng tab **Authorization → OAuth 2.0** của Postman với luồng Authorization Code, đăng nhập bằng user dev.
4. Mỗi request đều kèm header `Authorization: Bearer {{token}}`.

✅ `GET {{base}}/AllProjections.svc/Projections?$format=json` trả về danh sách projection (📘 lệnh này chạy trên `/main/`).

> ⚠️ **Không** để client secret trong code hoặc trong collection commit lên Git.

## Lab 03.1 Đọc và gọi một projection Core có sẵn

📖 Lý thuyết: [mục 20 Projection là gì](IFS_Theory.md#20-projection-là-gì), [mục 21 Cấu trúc file](IFS_Theory.md#21-cấu-trúc-file-projection), [mục 26 OData](IFS_Theory.md#26-odata-gọi-projection-qua-rest-api)

**Mục tiêu:** hiểu projection thật trông thế nào trước khi tự viết.

> 💡 Lab này **chỉ cần quyền đọc** trên một môi trường IFS có dữ liệu. Phần đọc file chỉ cần source Core. Đây là lab có thể làm sớm nhất, kể cả khi chưa có quyền deploy.

1. **Đọc file**: trong source Core, mở một projection quen thuộc, ví dụ `IsoUnitHandling.projection` hoặc projection của màn hình hay dùng.
   - [ ] Ghi lại: các `entityset`, các khối `@Override entity`, `crud`, `reference`, `array`.
   - [ ] Tìm một **action bound**, một **action unbound** (có `initialcheck`) và một **function**. Mở `.plsvc` tương ứng, **copy signature** của procedure/function sinh ra. Đây là mẫu chuẩn cho Lab 03.4.
2. **Gọi API** projection đó:
   ```http
   GET {{base}}/<Projection>.svc/$metadata
   GET {{base}}/<Projection>.svc/<EntitySet>?$top=5
   GET {{base}}/<Projection>.svc/<EntitySet>?$select=<2 cột>&$orderby=<cột> desc&$top=5
   GET {{base}}/<Projection>.svc/<EntitySet>?$filter=<cột> eq '<giá trị>'
   GET {{base}}/<Projection>.svc/<EntitySet>(<Khóa>='<giá trị>')?$expand=<một reference hoặc array>
   ```
3. Trong kết quả, tìm:
   - [ ] Trường `@odata.etag` của mỗi bản ghi.
   - [ ] Một cột enumeration: giá trị trả về là db value hay client value? **Ghi vào IFS_Theory.md mục 26.2.**
   - [ ] Trong `$metadata`: **tên đầy đủ** của action bound (dạng `IfsApp.<Projection>.<Entity>_<Action>`?). **Ghi vào mục 26.5.**
4. Thêm `&odata-debug=json` vào một request và xem trace 📘.

✅ **Đạt khi** nhìn một URL OData bất kỳ là biết nó gọi entityset nào, lọc gì, lấy kèm gì; và đọc được `$metadata` để tìm action/function.

## Lab 03.2 Projection đầu tiên: CRUD cho Movie

📖 Lý thuyết: [mục 21](IFS_Theory.md#21-cấu-trúc-file-projection), [mục 22 EntitySet và entity](IFS_Theory.md#22-entityset-và-entity-trong-projection), [mục 26.3–26.4 CRUD, ETag](IFS_Theory.md#26-odata-gọi-projection-qua-rest-api), [mục 27.1 Cấp quyền](IFS_Theory.md#27-bảo-mật-phân-loại-và-tùy-biến-projection)

Dùng entity `Movie`, `MovieActor` đã làm ở Lab 02.2–02.3.

`MovieHandling.projection`:
```
projection MovieHandling;
component  <COMP>;
layer      Core;
description "Manage movies and their actors";
category   Users;

----------------------------- MAIN ENTRY POINTS -----------------------------
entityset Movies for Movie;

------------------------------ ENTITY DETAILS -------------------------------
@Override
entity Movie {
   reference CountryRef(CountryCode) to IsoCountry(CountryCode);
   array     Actors(MovieId)        to MovieActor(MovieId);
}

@Override
entity MovieActor {
}
```
🧠 Header, vị trí từng khối và cú pháp chi tiết: **copy theo projection Core đã đọc ở Lab 03.1**.

1. **Generate** rồi **Deploy** projection.
2. **Grant** projection `MovieHandling` vào Permission Set của user test (📖 mục 27.1).
3. Gọi API, theo đúng thứ tự:
   ```http
   GET    {{base}}/MovieHandling.svc/$metadata
   GET    {{base}}/MovieHandling.svc/Movies

   POST   {{base}}/MovieHandling.svc/Movies
   Content-Type: application/json
   { "MovieId": 10, "Title": "Interstellar", "Genre": "<giá trị enum theo Lab 03.1>", "CountryCode": "US" }

   GET    {{base}}/MovieHandling.svc/Movies(MovieId=10)?$expand=Actors,CountryRef
          → copy giá trị @odata.etag

   PATCH  {{base}}/MovieHandling.svc/Movies(MovieId=10)
   If-Match: <etag vừa copy>
   { "Budget": 5000 }

   POST   {{base}}/MovieHandling.svc/Movies(MovieId=10)/Actors
   { "ActorId": 1, "RoleName": "Cooper" }

   DELETE {{base}}/MovieHandling.svc/Movies(MovieId=10)
   If-Match: <etag mới nhất>
   ```
4. Kiểm tra rule của entity (DEV-02) **vẫn chạy khi đi qua API**:
   - [ ] POST thiếu `Title` → **400** với message lỗi của flag `M`.
   - [ ] POST `Budget` âm → **400** với message `NEGBUDGET` (Lab 02.4).
   - [ ] POST `CountryCode = "XX"` → **400** (reference).
   - [ ] PATCH bằng **etag cũ** → **412**.
   - [ ] DELETE phim còn actor → các actor bị xóa theo (CASCADE từ Lab 02.3).

✅ **Đạt khi** làm được đủ CRUD qua API, và giải thích được vì sao **không cần viết dòng validation nào trong projection**.

## Lab 03.3 Giới hạn và lọc dữ liệu qua projection

📖 Lý thuyết: [mục 22.1–22.4](IFS_Theory.md#22-entityset-và-entity-trong-projection), [mục 23.1 Query](IFS_Theory.md#23-query-virtual-và-structure)

Thêm vào `MovieHandling.projection`:
```
entityset ReleasedMovies for Movie {
   where = "objstate = 'Released'";
}
```
Trong `@Override entity Movie`:
```
   crud = Create, Read, Update;                 -- bỏ quyền Delete
   attribute GenreDescription Text {
      fetch = "Movie_Genre_API.Decode(genre)";  -- 🧠 cột tính toán
   }
```
Thêm một query chỉ đọc. View nguồn `movie_genre_summary` tự tạo trong `.views`: `SELECT genre, COUNT(*) movie_count FROM movie_tab GROUP BY genre`.
```
query MovieGenreSummary {
   from = "movie_genre_summary";
   keys = Genre;
   attribute Genre      Text;
   attribute MovieCount Number;
}
```
Kiểm tra:
- [ ] `GET .../ReleasedMovies` chỉ trả phim ở state `Released` (Lab 02.5).
- [ ] `DELETE .../Movies(MovieId=…)` → bị từ chối (vì `crud` không có Delete).
- [ ] `GenreDescription` có trong kết quả. PATCH cột này → không sửa được.
- [ ] `GET .../MovieGenreSummary` trả số phim theo thể loại. POST vào query → bị từ chối.

✅ Giải thích được khác biệt giữa **lọc ở server** (`where` của entityset) và **lọc ở client** (`$filter`).

## Lab 03.4 Action và function

📖 Lý thuyết: [mục 24 Action và Function](IFS_Theory.md#24-action-và-function), [mục 25 `.plsvc`](IFS_Theory.md#25-viết-code-trong-plsvc), [mục 15 State machine](IFS_Theory.md#15-state-machine)

| # | Loại | Tên | Việc cần làm |
|---|---|---|---|
| A1 | Action **bound** | `ReleaseMovie` | Chuyển phim sang `Released` (gọi event state machine của Lab 02.5) |
| F1 | Function **unbound** | `GetTotalBudget(Genre)` | Trả tổng ngân sách theo thể loại |
| A2 | Action **unbound** | `CopyMovie(SourceMovieId, NewTitle)` | Tạo phim mới từ phim cũ, trả về MovieId mới |

1. **Entity trước (DEV-02).** Trong `Movie.plsql`, viết 3 method **public**: `Release(movie_id_)`, `Get_Total_Budget(genre_)` và `Copy(source_movie_id_, new_title_) RETURN NUMBER`. Đây là nơi chứa nghiệp vụ.
2. **Projection.** Khai báo thêm:
   ```
   -- trong @Override entity Movie
   action ReleaseMovie {
      enabled = [Objstate = "InProduction"];
   }

   -- phần chính
   function GetTotalBudget Number {
      parameter Genre Text;
   }
   action CopyMovie Number {
      initialcheck implementation;
      parameter SourceMovieId Number;
      parameter NewTitle      Text;
   }
   ```
3. **`.plsvc`.** Generate, để Developer Studio báo thiếu method hoặc sinh stub. Mỗi method chỉ **gọi sang method public** ở bước 1 (mẫu ở mục 25.1). **Copy signature theo Lab 03.1.**
4. Deploy theo thứ tự: entity → projection.
5. Gọi API (lấy **tên đầy đủ trong `$metadata`**):
   ```http
   POST {{base}}/MovieHandling.svc/Movies(MovieId=1)/<tên đầy đủ của ReleaseMovie>
   {}

   GET  {{base}}/MovieHandling.svc/GetTotalBudget(Genre='<giá trị>')

   POST {{base}}/MovieHandling.svc/CopyMovie
   { "SourceMovieId": 1, "NewTitle": "Inception 2" }
   ```
6. Kiểm tra:
   - [ ] A1 khi phim đang `Planned` → lỗi từ state machine. Khi đang `InProduction` → thành công, `Objstate` đổi thành `Released`.
   - [ ] F1 trả đúng tổng. Gọi F1 bằng **POST** → bị từ chối (function chỉ dùng GET).
   - [ ] A2 trả MovieId mới, bản ghi mới tồn tại.
   - [ ] Cố tình cho A2 lỗi giữa chừng (ví dụ `NewTitle` rỗng) → **không có dữ liệu rác** (rollback tự động).
   - [ ] Static Code Analysis: `.plsvc` không có `COMMIT` và không gọi method `__` của package khác.

✅ **Đạt khi** giải thích được vì sao A1 là bound còn A2 là unbound, và vì sao nghiệp vụ nằm ở `Movie.plsql` chứ không nằm ở `.plsvc`.

## Lab 03.5 Structure làm kết quả trả về

📖 Lý thuyết: [mục 23.3 Structure](IFS_Theory.md#23-query-virtual-và-structure), [mục 24.3](IFS_Theory.md#24-action-và-function)

1. Khai báo:
   ```
   structure MovieStatistics {
      attribute MovieCount    Number;
      attribute TotalBudget   Number;
      attribute AverageBudget Number;
   }
   function GetMovieStatistics Structure(MovieStatistics) {    -- 🧠 cú pháp kiểu trả về: đối chiếu reference
      parameter Genre Text;
   }
   ```
2. Viết `.plsvc` trả về record của structure. 🧠 Kiểu record do framework sinh: xem stub mà Developer Studio tạo.
3. `GET .../GetMovieStatistics(Genre='…')` → trả về JSON có 3 trường.

✅ Biết cách trả về **nhiều giá trị** cùng lúc mà không cần tạo bảng.

## Lab 03.6 Tùy biến projection Core ở layer Cust

📖 Lý thuyết: [mục 27.3 Tùy biến ở layer Cust](IFS_Theory.md#27-bảo-mật-phân-loại-và-tùy-biến-projection), [mục 5 Code layers](IFS_Theory.md#5-code-layers-core--cust-override--overtake)

Nối tiếp **Lab 02.6** (cột `C_PRIORITY` đã thêm vào một entity Core).

1. Tìm projection Core đang dùng entity đó (Lab 03.1).
2. Tạo `<ProjectionCore>-Cust.projection`:
   ```
   @Override
   entity <Entity> {
      attribute CPriority Number;     -- 🧠 tên attribute theo cách đã map ở Lab 02.6
   }
   ```
3. Generate rồi deploy projection.
4. Kiểm tra:
   - [ ] **Trước** bước 2: GET entity đó qua API → **không có** `CPriority`.
   - [ ] **Sau** bước 3: có `CPriority`; PATCH được; nhập giá trị 9 → **400** (rule 1–5 của Lab 02.6).
5. File `.projection` Core **không bị sửa dòng nào**.

✅ **Đạt khi** hiểu vì sao thêm cột vào entity thôi là chưa đủ để API thấy cột đó.

## Lab 03.7 (khuyến khích) Bảo mật và xử lý lỗi

📖 Lý thuyết: [mục 26.7 Mã lỗi](IFS_Theory.md#26-odata-gọi-projection-qua-rest-api), [mục 27.1–27.2](IFS_Theory.md#27-bảo-mật-phân-loại-và-tùy-biến-projection)

Tái hiện có chủ đích từng mã lỗi và ghi lại response:

| Mã | Cách tái hiện | Ghi lại |
|---|---|---|
| 401 | Bỏ header `Authorization`, hoặc dùng token đã hết hạn | |
| 403 | Dùng user **chưa được grant** `MovieHandling` | |
| 404 | Sai tên entityset; gọi `MovieHandling` qua `/int/` | |
| 400 | Vi phạm rule entity | Message lỗi có `KEY` không? |
| 412 | PATCH bằng etag cũ | |

Thêm: mở **API Explorer** (Solution Manager → Integration → API Explorer), tìm `MovieHandling` và xem nó thuộc **category/API class** nào (DEV-04 sẽ học kỹ).

✅ Nhìn mã lỗi là biết ngay nguyên nhân và cách xử lý.

---

# DEV-04 — API Explorer & Integration

> **Năng lực cần đạt:** Discover API và tích hợp hệ thống ngoài.
> Hoàn thành **Lab 04.1–04.5 và Lab 04.7** (04.6 là khuyến khích).
>
> 💡 **Nói đơn giản**: DEV-03 bạn đã **tạo** API. DEV-04 bạn đóng vai **người làm tích hợp** ở phía ngoài IFS:
> 1. **Tìm** API cần dùng.
> 2. **Đọc** tài liệu của nó.
> 3. Xin **"thẻ ra vào cho máy"**.
> 4. Viết một chương trình nhỏ gọi IFS **an toàn**: đúng quyền, xử lý lỗi, thử lại, ghi log.
>
> **Công cụ:** Postman và .NET SDK 8 trở lên (cho Lab 04.4; code mẫu đã được build thử thành công). Có thể đổi sang ngôn ngữ khác nếu muốn.

## Lab 04.1 Tìm API đằng sau một màn hình

📖 Lý thuyết: [mục 29 API Explorer](IFS_Theory.md#29-api-explorer-danh-bạ-api-của-ifs), [mục 29.3 Từ màn hình tìm projection](IFS_Theory.md#29-api-explorer-danh-bạ-api-của-ifs)

> 💡 Lab này **chỉ cần tài khoản IFS Cloud Web** có quyền mở API Explorer. **Không cần** source hay quyền deploy.

1. Mở một màn hình quen thuộc, ví dụ danh sách **Customer Order** hoặc **ISO Units**.
2. Bật debug console: bấm tên user ở góc phải → **Debug** → **Enable debug console**.
   - [ ] Tab **Page Info**: ghi lại **projection** và **entity** của màn hình.
   - [ ] Trên màn hình, lọc một cột rồi sửa một bản ghi. Tab **Server invokes**: copy URL và body của lời gọi **GET có `$filter`** và của lời gọi **PATCH**.
   - [ ] Xem câu **SQL** tương ứng với lời gọi GET.
3. Mở Chrome DevTools → **Network**, lọc `projection/v1`. So sánh với những gì Server invokes hiện.
4. Mở **Solution Manager → Integration → API Explorer**:
   - [ ] Tìm projection vừa ghi lại. Thêm cột **API Class** bằng Column Chooser.
   - [ ] Lọc `Categories eq 'Integration'`. Có bao nhiêu projection? Có cái nào liên quan tới màn hình bạn đang xem không?
   - [ ] Mở **Documentation → API Doc** của projection. Tìm endpoint ứng với lời gọi GET ở bước 2.
   - [ ] Trong API Doc, mở một endpoint → **AUTHORIZATIONS** → Connect URL. Ghi lại **realm** (phần giữa `/realms/` và `/protocol/`).

✅ **Đạt khi** với một màn hình bất kỳ, bạn tìm ra được trong vòng 5 phút: projection, entityset, request mẫu, và API class/category của nó.

## Lab 04.2 Metadata và OpenAPI

📖 Lý thuyết: [mục 30 Metadata và OpenAPI](IFS_Theory.md#30-metadata-và-openapi)

1. Trong API Explorer, tải **OpenAPI v3** của projection ở Lab 04.1 (hoặc `MovieHandling` của DEV-03).
2. **Import vào Postman** → có một collection mới. Đặt biến `{{base}}`, `{{token}}` như ở phần Chuẩn bị của DEV-03.
3. Mở `GET .../<Projection>.svc/$metadata` và tìm đủ **5 thứ** (mục 30.2):
   - [ ] 1 EntityType và 3 cột của nó (tên, kiểu, độ dài).
   - [ ] Khóa của entity đó.
   - [ ] 1 NavigationProperty (quan hệ dùng được với `$expand`).
   - [ ] 1 EnumType và các giá trị hợp lệ.
   - [ ] 1 Action hoặc Function, ghi **tên đầy đủ** dùng trong URL.
4. Từ collection Postman, gọi 1 GET có `$filter` + `$select` + `$expand`, dùng đúng tên lấy từ `$metadata`.
5. Lưu file OpenAPI vào một thư mục `integration-specs/` (để dùng lại ở Lab 04.4).

✅ Không đoán tên cột hay tên action nữa, mà tra thẳng trong `$metadata`.

## Lab 04.3 IAM client, service user và token

📖 Lý thuyết: [mục 31 Xác thực cho hệ thống ngoài](IFS_Theory.md#31-xác-thực-cho-hệ-thống-ngoài-iam-client-và-service-user), [DEV-03 mục 27.1 Cấp quyền](IFS_Theory.md#27-bảo-mật-phân-loại-và-tùy-biến-projection)

> ⚠️ Cần **quyền admin IAM** trên môi trường dev. Nếu không có, nhờ admin làm cùng, hoặc xin sẵn một IAM client test.

1. Tạo IAM client theo mục 31.2:
   - **Client ID**: `LAB_MOVIE_SYNC` (đặt theo quy ước của dự án).
   - Bật **Enabled** và **Service Accounts**.
   - Tạo service user cùng tên, **Active**.
   - Copy **secret** vào một nơi an toàn (biến môi trường của máy, **không** để trong file commit lên Git).
2. Lấy token bằng Postman:
   ```http
   GET  https://<host>/auth/realms/<realm>/.well-known/openid-configuration      → lấy token_endpoint
   POST <token_endpoint>
        Content-Type: application/x-www-form-urlencoded
        grant_type=client_credentials&client_id=LAB_MOVIE_SYNC&client_secret=<secret>&scope=openid
   ```
   - [ ] Có `access_token`. Ghi lại `expires_in`.
   - [ ] Dán token vào https://jwt.io (hoặc decode base64) và xem `preferred_username` của service user. ⚠️ Chỉ làm với **token của môi trường dev**.
3. Gọi `GET {{base}}/MovieHandling.svc/Movies` bằng token này:
   - [ ] **Trước khi grant** → **403**.
   - [ ] Tạo permission set `LAB_MOVIE_SYNC_PS`, grant projection `MovieHandling` vào đó, rồi gán cho service user → gọi lại → **200**.
4. Thử thêm:
   - [ ] Đợi token hết hạn, hoặc sửa 1 ký tự trong token → **401**.
   - [ ] Gọi một projection **không** được grant → **403**.

✅ **Đạt khi** tự tạo được "tài khoản máy" có **đúng và chỉ đủ** quyền cần thiết.

## Lab 04.4 Viết một client tích hợp nhỏ

📖 Lý thuyết: [mục 31.3 Lấy token](IFS_Theory.md#31-xác-thực-cho-hệ-thống-ngoài-iam-client-và-service-user), [mục 33 Retry](IFS_Theory.md#33-retry-thử-lại-thế-nào-cho-an-toàn), [mục 34.1 Logging phía tích hợp](IFS_Theory.md#34-logging-và-theo-dõi), [DEV-03 mục 26.4 ETag](IFS_Theory.md#26-odata-gọi-projection-qua-rest-api)

**Đề bài:** một console app .NET mô phỏng "hệ thống ngoài" đồng bộ phim vào IFS:
1. Lấy token và **cache** token.
2. Đọc **toàn bộ** phim theo trang (`$top/$skip`).
3. **Tạo phim nếu chưa có**, theo cách an toàn khi gọi lại (kiểm tra trước khi POST).
4. **Sửa** ngân sách bằng `If-Match`.
5. **Retry có backoff** cho lỗi tạm thời. **Log** mỗi lời gọi, kèm correlation id, và không log secret/token.

```bash
dotnet new console -n IfsMovieSync && cd IfsMovieSync
# đặt biến môi trường: IFS_HOST, IFS_REALM, IFS_CLIENT_ID, IFS_CLIENT_SECRET
```

`Program.cs` (🧠 khung mẫu, chưa chạy thử trên IFS thật; tên cột lấy theo `$metadata` của bạn):
```csharp
using System.Net;
using System.Net.Http.Headers;
using System.Text;
using System.Text.Json;
using System.Text.Json.Nodes;

var host   = Env("IFS_HOST");                       // ví dụ: myenv.ifs.cloud
var realm  = Env("IFS_REALM");
var baseUrl = $"https://{host}/main/ifsapplications/projection/v1/MovieHandling.svc";
var http   = new HttpClient { Timeout = TimeSpan.FromSeconds(30) };
var tokens = new TokenCache(http, host, realm, Env("IFS_CLIENT_ID"), Env("IFS_CLIENT_SECRET"));

// 1) Đọc tất cả phim, phân trang
const int pageSize = 50;
for (int skip = 0; ; skip += pageSize)
{
    var page = await Send(HttpMethod.Get,
        $"{baseUrl}/Movies?$select=MovieId,Title,Budget&$orderby=MovieId&$top={pageSize}&$skip={skip}");
    var rows = page!["value"]!.AsArray();
    foreach (var r in rows) Console.WriteLine($"{r!["MovieId"]} {r["Title"]} {r["Budget"]}");
    if (rows.Count < pageSize) break;              // IFS không luôn trả @odata.nextLink → dừng khi trang thiếu
}

// 2) Tạo phim nếu chưa có: kiểm tra trước, để gọi lại không tạo trùng
const int movieId = 900;
var existing = await Send(HttpMethod.Get, $"{baseUrl}/Movies?$filter=MovieId eq {movieId}");
if (existing!["value"]!.AsArray().Count == 0)
    await Send(HttpMethod.Post, $"{baseUrl}/Movies",
        new JsonObject { ["MovieId"] = movieId, ["Title"] = "Synced from web", ["Genre"] = "Drama" },
        retryWrites: false);                        // POST không tự retry: timeout thì quay lại bước kiểm tra

// 3) Sửa ngân sách với If-Match (ETag)
var movie = await Send(HttpMethod.Get, $"{baseUrl}/Movies(MovieId={movieId})");
await Send(HttpMethod.Patch, $"{baseUrl}/Movies(MovieId={movieId})",
    new JsonObject { ["Budget"] = 1234 }, ifMatch: movie!["@odata.etag"]!.GetValue<string>());

// ─────────────────────────────────────────────────────────────────────────────
async Task<JsonNode?> Send(HttpMethod method, string url, JsonNode? body = null,
                           string? ifMatch = null, bool retryWrites = true)
{
    var correlationId = Guid.NewGuid().ToString("N")[..12];
    bool canRetry = method == HttpMethod.Get || retryWrites;
    for (int attempt = 1; ; attempt++)
    {
        using var req = new HttpRequestMessage(method, url);
        req.Headers.Authorization = new AuthenticationHeaderValue("Bearer", await tokens.Get());
        if (ifMatch != null) req.Headers.TryAddWithoutValidation("If-Match", ifMatch);
        if (body != null) req.Content = new StringContent(body.ToJsonString(), Encoding.UTF8, "application/json");

        var started = DateTime.UtcNow;
        HttpResponseMessage? res = null;
        try { res = await http.SendAsync(req); }
        catch (Exception ex) when (ex is HttpRequestException or TaskCanceledException)
        { Log(correlationId, method, url, null, started, $"network: {ex.GetType().Name}"); }

        var text = res == null ? "" : await res.Content.ReadAsStringAsync();
        var code = res?.StatusCode;
        string? errCode = null;
        if (res is { IsSuccessStatusCode: false } && text.StartsWith("{"))
            errCode = JsonNode.Parse(text)?["error"]?["code"]?.GetValue<string>();
        Log(correlationId, method, url, code, started, errCode);   // KHÔNG log token/secret/body nhạy cảm

        if (res is { IsSuccessStatusCode: true })
            return text.Length == 0 ? null : JsonNode.Parse(text);
        if (code == HttpStatusCode.Unauthorized && attempt == 1) { tokens.Invalidate(); continue; }

        bool transient = res == null                                    // timeout / mất mạng
            || code is HttpStatusCode.TooManyRequests or HttpStatusCode.BadGateway
                    or HttpStatusCode.ServiceUnavailable or HttpStatusCode.GatewayTimeout
            || errCode == "MI_MODIFIED_ERROR";                           // cache metadata vừa làm mới
        if (!transient || !canRetry || attempt >= 4)
            throw new Exception($"[{correlationId}] {method} {url} → {(int?)code} {errCode}: {text}");

        var delay = res?.Headers.RetryAfter?.Delta
                    ?? TimeSpan.FromSeconds(Math.Pow(2, attempt - 1)) + TimeSpan.FromMilliseconds(Random.Shared.Next(500));
        await Task.Delay(delay);
    }
}

void Log(string cid, HttpMethod m, string url, HttpStatusCode? code, DateTime started, string? err) =>
    Console.WriteLine($"{DateTime.UtcNow:O} cid={cid} {m} {url} status={(int?)code} " +
                      $"ms={(DateTime.UtcNow - started).TotalMilliseconds:F0} err={err}");

static string Env(string k) => Environment.GetEnvironmentVariable(k) ?? throw new Exception($"Missing env {k}");

class TokenCache(HttpClient http, string host, string realm, string id, string secret)
{
    string? token; DateTime expiresAt;
    public void Invalidate() => token = null;
    public async Task<string> Get()
    {
        if (token != null && DateTime.UtcNow < expiresAt) return token;
        var cfg = JsonNode.Parse(await http.GetStringAsync(
            $"https://{host}/auth/realms/{realm}/.well-known/openid-configuration"))!;
        var res = await http.PostAsync(cfg["token_endpoint"]!.GetValue<string>(), new FormUrlEncodedContent(new Dictionary<string, string>
        { ["grant_type"] = "client_credentials", ["client_id"] = id, ["client_secret"] = secret, ["scope"] = "openid" }));
        res.EnsureSuccessStatusCode();
        var json = JsonNode.Parse(await res.Content.ReadAsStringAsync())!;
        token = json["access_token"]!.GetValue<string>();
        expiresAt = DateTime.UtcNow.AddSeconds(json["expires_in"]!.GetValue<int>() - 60);   // làm mới sớm 60s
        return token;
    }
}
```

Kiểm tra:
- [ ] Chạy 2 lần liên tiếp → lần 2 **không tạo trùng** phim 900.
- [ ] Log có `cid`, `status`, `ms`, `err`, và **không có** token/secret.
- [ ] Sửa `Genre` thành giá trị sai → nhận **400**, chương trình **không** retry, và in ra `error.code`.
- [ ] Giảm `expiresAt` để token hết hạn sớm → gặp 401 → tự lấy token mới rồi chạy tiếp.
- [ ] Gán tạm `baseUrl` thành một host không tồn tại → thấy retry 4 lần với thời gian chờ tăng dần, rồi dừng.

✅ **Đạt khi** giải thích được từng nhánh xử lý lỗi trong `Send()` ứng với dòng nào của bảng ở mục 33.1.

## Lab 04.5 Tái hiện và xử lý lỗi của IFS

📖 Lý thuyết: [mục 32 Đọc hiểu lỗi](IFS_Theory.md#32-đọc-hiểu-lỗi-trả-về), [mục 33.1](IFS_Theory.md#33-retry-thử-lại-thế-nào-cho-an-toàn)

Dùng Postman hoặc client ở Lab 04.4. Với mỗi dòng, ghi lại **HTTP status + `error.code` + `error.message`**:

| # | Cách tái hiện | `code` dự kiến | Nên retry? | Kết quả thật |
|---|---|---|---|---|
| 1 | `PATCH` không gửi `If-Match` | `ODP_MISSING_PRECONDITION` | ❌ | |
| 2 | `POST` không có `Content-Type: application/json`, hoặc body sai JSON | `ODP_DESERIALIZATION_ERROR` | ❌ | |
| 3 | `GET .../Movies(MovieId=999999)` | `ODP_RESOURCE_NOTFOUND` | ❌ | |
| 4 | Deploy lại `MovieHandling` (sửa nhỏ) rồi gọi ngay một request | `MI_MODIFIED_ERROR` (500) | ✅ 1 lần | |
| 5 | Gọi `MovieHandling` qua `/int/` thay vì `/main/` | `MI_METADATA_NOTFOUND` | ❌ | |
| 6 | `POST` Movie có `Budget` âm | Lỗi nghiệp vụ `NEGBUDGET` (DEV-02) | ❌ | |
| 7 | `PATCH` với ETag cũ | 412 | ✅ sau khi đọc lại | |

✅ Có một **bảng lỗi thật** của môi trường dự án. Dùng bảng này để cập nhật mục 32.3 trong IFS_Theory.md (đổi 🧠 thành 📘).

## Lab 04.6 (khuyến khích) Chiều ra: IFS gọi ra ngoài

📖 Lý thuyết: [mục 35 Chiều ra](IFS_Theory.md#35-chiều-ra-ifs-gọi-hệ-thống-ngoài), [mục 34.2 Logging phía IFS](IFS_Theory.md#34-logging-và-theo-dõi)

> ⚠️ Cần quyền admin IFS Connect. Hỏi team xem môi trường dev có cho gọi ra Internet không.

1. Tạo một endpoint nhận thử, ví dụ trên https://webhook.site, để xem IFS gửi gì. Chỉ dùng **dữ liệu test**.
2. Cấu hình để khi một Movie chuyển sang `Released` thì IFS gửi một POST tới endpoint đó. 🧠 Dùng **Event Action** gọi REST, hoặc routing rule/address của IFS Connect. Cách cụ thể sẽ học kỹ ở DEV-06.
3. Thực hiện `ReleaseMovie` (Lab 03.4) → kiểm tra webhook nhận được request.
4. Đổi URL đích thành một địa chỉ sai → xem message lỗi trong **Application Messages**, rồi thử **chạy lại** message sau khi sửa.

✅ Biết tìm lỗi của tích hợp chiều ra ở đâu.

## Lab 04.7 Tài liệu thiết kế tích hợp (bài kiểm tra cuối DEV-04)

📖 Lý thuyết: [mục 36 Checklist thiết kế một tích hợp](IFS_Theory.md#36-checklist-thiết-kế-một-tích-hợp)

**Đề bài:** hệ thống web bán hàng của khách cần **đẩy đơn hàng mới vào IFS** mỗi 5 phút, và **nhận lại trạng thái giao hàng** khi IFS cập nhật.

Viết một tài liệu 1–2 trang trả lời đủ **10 câu ở mục 36**. Cụ thể:
- Mỗi chiều dùng projection nào hoặc cơ chế nào? Tìm trong API Explorer và ghi rõ API class/category.
- IAM client, service user và permission set cần những gì?
- Bảng xử lý lỗi: lỗi nào retry, mấy lần, chờ bao lâu.
- Làm sao **chống tạo trùng đơn** khi gọi lại (lưu số đơn web vào cột tham chiếu nào?).
- Log gì, ai nhận cảnh báo khi lỗi.
- Kế hoạch kiểm tra lại sau khi IFS nâng cấp release.

✅ Một người khác đọc tài liệu là **làm theo được** mà không cần hỏi lại bạn.

---

# DEV-05 — IFS Cloud Web Development

> **Năng lực cần đạt:** Xây được page/client sử dụng projection.
> Hoàn thành **Lab 05.1–05.7** (05.8 là khuyến khích).
>
> 💡 **Nói đơn giản**: DEV-03 bạn đã có API `MovieHandling`. DEV-05 bạn **vẽ màn hình** cho API đó bằng file `.client`:
> - Có mục menu.
> - Có trang danh sách và trang chi tiết.
> - Có ô chọn từ danh sách, nút bấm, hộp thoại.
> - Cuối cùng, thêm field vào một màn hình có sẵn của IFS.
>
> **Điều kiện:** projection `MovieHandling` của **Lab 03.2–03.5** đã deploy và đã được grant quyền.

## Lab 05.1 Đọc một client Core có sẵn

📖 Lý thuyết: [mục 37 Client là gì](IFS_Theory.md#37-client-là-gì), [mục 38 Cấu trúc file](IFS_Theory.md#38-cấu-trúc-file-client), [mục 46.3 Tìm tên khối](IFS_Theory.md#46-fragment-và-tùy-biến-màn-hình-có-sẵn)

**Mục tiêu:** xem client thật trông thế nào, và **lấy cú pháp chuẩn** của release bạn đang dùng.

1. Trên IFS Cloud Web, mở một màn hình có dạng **master–detail**, ví dụ một trang có selector ở trên và danh sách dòng chi tiết ở dưới.
2. Bật **debug console → Page Info**: ghi lại **projection**, **client** (nếu hiện), tên page và các thành phần.
3. Trong source Core, mở file `.client` tương ứng:
   - [ ] Header có `projection ...;` trỏ tới projection nào?
   - [ ] Tìm `navigator`: mục menu của màn hình này nằm dưới menu cha nào? Ghi lại **cú pháp đặt `parent`**.
   - [ ] Tìm `page ... using ...`: page gồm những khối nào (selector, group, list, tabs…)?
   - [ ] Tìm một `list X(Y)`: `Y` là array nào trong projection?
   - [ ] Tìm một `lov`: dùng selector nào? selector đó đến từ fragment nào?
   - [ ] Tìm một `command` có `execute { call ... }` và một command có `dialog`. **Copy nguyên cú pháp** các nhánh `when ...`.
   - [ ] Tìm một chỗ dùng `${...}` và một chỗ dùng `$[...]`.
4. **Cập nhật IFS_Theory.md**: với các chỗ 🧠 ở mục 38.2, 39, 43.3, 44.1, sửa theo cú pháp thật rồi đổi thành 📘.

✅ **Đạt khi** nhìn một màn hình bất kỳ là chỉ ra được nó ghép từ những khối nào, và tìm được khối đó trong file `.client`.

## Lab 05.2 Màn hình đầu tiên: menu + trang danh sách

📖 Lý thuyết: [mục 38 Cấu trúc file](IFS_Theory.md#38-cấu-trúc-file-client), [mục 39 Navigator](IFS_Theory.md#39-navigator-mục-menu), [mục 40 Page](IFS_Theory.md#40-page), [mục 41.1 List](IFS_Theory.md#41-list-group-và-selector)

`MovieHandling.client`:
```
client MovieHandling;
component <COMP>;
layer Core;
projection MovieHandling;

navigator {
   entry MovieNavEntry toplevel at index 100 {
      label = "Movies";
      page List;
   }
}

page List using Movies {
   label = "Movies";
   list MovieList;
}

list MovieList for Movie {
   field MovieId;
   field Title;
   field Genre;
   field ReleaseDate;
   field Budget;
   static Objstate;
}
```
1. Generate rồi Deploy client.
2. Đăng nhập IFS Cloud Web bằng user **có quyền** trên `MovieHandling` → tìm mục menu **Movies**.
   - [ ] Danh sách hiện đúng dữ liệu đã tạo ở DEV-02/03.
   - [ ] Lọc, sắp xếp, đổi cột ngay trên giao diện: những chức năng này IFS **có sẵn**, bạn không phải viết.
   - [ ] Thêm một dòng, sửa ngay trên dòng, xóa một dòng. Các nút CRUD tự có, dựa trên `crud` của projection.
   - [ ] Nhập `Budget` âm → **message `NEGBUDGET` của entity** hiện trên màn hình.
3. Đăng nhập bằng user **không có quyền** trên projection → **không thấy** mục menu.
4. Debug console → **Server invokes**: xem lời gọi `GET .../MovieHandling.svc/Movies?...` mà màn hình gửi đi. Nó giống hệt cách bạn gọi bằng Postman ở DEV-03.

✅ **Đạt khi** hiểu được rằng: chỉ khai báo ~20 dòng là có màn hình đầy đủ xem, lọc, thêm, sửa, xóa; còn validation thì vẫn đến từ entity.

## Lab 05.3 Trang chi tiết master–detail

📖 Lý thuyết: [mục 40.2 Master–detail](IFS_Theory.md#40-page), [mục 41 List, Group, Selector](IFS_Theory.md#41-list-group-và-selector), [mục 43.2 navigate](IFS_Theory.md#43-command-nút-bấm)

Thêm vào `MovieHandling.client`:
```
page Form using Movies {
   label = "Movie";
   selector MovieSelector;
   group MovieGroup;
   list ActorList(Actors);
}

selector MovieSelector for Movie {
   label = "${MovieId} - ${Title}";
   static MovieId;
   static Title;
}

group MovieGroup for Movie {
   label = "General";
   field MovieId;
   field Title;
   field Genre;
   field ReleaseDate;
   field Budget;
}

list ActorList for MovieActor {
   field ActorId;
   field RoleName;
}

command OpenFormCommand for Movie {
   label = "Details";
   execute {
      navigate "page/MovieHandling/Form?$filter=MovieId eq $[MovieId]";
   }
}
```
Trong `list MovieList`, thêm dòng `command OpenFormCommand;`.

Kiểm tra:
- [ ] Từ trang List, chọn một phim → bấm **Details** → mở trang Form của đúng phim đó.
- [ ] Đổi phim trên **selector** → group và danh sách diễn viên **tự đổi theo**.
- [ ] Thêm hoặc xóa diễn viên ngay trong `ActorList`.
- [ ] Mở trực tiếp URL `.../page/MovieHandling/Form?$filter=MovieId eq 1` trên trình duyệt.

✅ Tự viết được một trang master–detail, và giải thích được `(Actors)` nối list con với master như thế nào.

## Lab 05.4 Điều kiện động, LOV và CRUD

📖 Lý thuyết: [mục 42 Điều kiện động và LOV](IFS_Theory.md#42-điều-kiện-động-và-lov), [mục 45 CRUD trên màn hình](IFS_Theory.md#45-crud-trên-màn-hình)

1. Trong `group MovieGroup`:
   ```
   field Budget {
      editable = [Objstate = "Planned"];
   }
   field ReleaseDate {
      required = [Genre = "SciFi"];          -- ví dụ: phim SciFi bắt buộc nhập ngày phát hành (chỉ ở giao diện)
   }
   lov CountryRef with <Selector quốc gia>;  -- lấy tên selector từ fragment đã tìm ở Lab 05.1
   ```
   (Khai báo `include fragment ...;` ở header của client nếu selector nằm trong fragment.)
2. Tạo thêm một page chỉ để xem các phim đã phát hành (dùng entityset `ReleasedMovies` của Lab 03.3) và **tắt nút thêm mới**:
   ```
   page ReleasedList using ReleasedMovies {
      label = "Released movies";
      crudactions {
         new {
            enabled = [false];
         }
      }
      list MovieList;
   }
   ```
3. Kiểm tra:
   - [ ] `Budget` khóa khi phim không ở trạng thái `Planned`.
   - [ ] Gọi `PATCH Budget` **bằng Postman** cho phim đã `Released` → **có bị chặn không?** Nếu không bị chặn: thêm rule vào `Check_Update___` của entity (DEV-02), deploy lại, rồi thử lại. Đây là bài học quan trọng nhất của lab này.
   - [ ] LOV quốc gia mở được danh sách, chọn được, và nhập mã sai thì báo lỗi (reference).
   - [ ] Trang `ReleasedList` không có nút **New**.
   - [ ] Thử bật Delete ở client cho một page mà projection không cho Delete → vẫn không xóa được.

✅ Phân biệt được **điều kiện giao diện** (client) và **luật thật** (entity), và hiểu quy tắc "lớp ngoài chỉ được hẹp hơn".

## Lab 05.5 Command gọi action và function

📖 Lý thuyết: [mục 43 Command](IFS_Theory.md#43-command-nút-bấm), [DEV-03 mục 24 Action và Function](IFS_Theory.md#24-action-và-function)

Dùng action `ReleaseMovie` và function `GetTotalBudget` của **Lab 03.4**.
```
command ReleaseCommand for Movie {
   label   = "Release";
   enabled = [Objstate = "InProduction"];
   execute {
      call ReleaseMovie();
   }
}

command ShowTotalBudgetCommand for Movie {
   label = "Total budget of this genre";
   variable TotalVar Number;
   execute {
      call GetTotalBudget(Genre) into TotalVar;
      alert("Total: ${TotalVar}");                -- 🧠 cách chèn biến vào chuỗi: đối chiếu Lab 05.1
   }
}
```
Thêm cả hai command vào `page Form`.

Kiểm tra:
- [ ] Nút **Release** chỉ bật khi phim `InProduction`. Bấm xong thì trạng thái chuyển sang `Released` và màn hình cập nhật.
- [ ] Tạm bỏ dòng `enabled` → bấm Release khi phim đang `Planned` → **lỗi từ state machine** hiện trên màn hình. Lỗi vẫn bị chặn ở server dù giao diện cho bấm.
- [ ] Nút **Total budget** hiện đúng tổng.
- [ ] Debug console → Server invokes: thấy lời gọi POST (action) và GET (function).

✅ Nối được nút trên màn hình với action/function ở projection, và nghiệp vụ ở entity.

## Lab 05.6 Dialog: "Sao chép phim"

📖 Lý thuyết: [mục 44.1 Dialog](IFS_Theory.md#44-dialog-và-assistant), [DEV-03 mục 23 Virtual/Structure](IFS_Theory.md#23-query-virtual-và-structure)

**Mục tiêu:** bấm **Copy** → hộp thoại hỏi tên mới → OK → gọi action `CopyMovie` (Lab 03.4) → mở phim mới.

1. Trong **projection**, thêm dữ liệu tạm cho dialog (🧠 structure hay virtual: đối chiếu cách dialog Core ở Lab 05.1 đang dùng):
   ```
   structure CopyMovieStructure {
      attribute SourceMovieId Number;
      attribute NewTitle      Text;
   }
   ```
2. Trong **client**:
   ```
   group CopyMovieGroup for CopyMovieStructure {
      field NewTitle {
         required = [true];
      }
   }

   dialog CopyMovieDialog for CopyMovieStructure {
      label = "Copy movie";
      input(SourceMovieId);
      output(NewTitle);
      group CopyMovieGroup;
      command Ok;          -- 🧠 command OK/Cancel chuẩn: lấy theo dialog Core ở Lab 05.1
      command Cancel;
   }

   command CopyCommand for Movie {
      label = "Copy";
      variable NewTitleVar Text;
      variable NewIdVar    Number;
      execute {
         dialog CopyMovieDialog(MovieId) into(NewTitleVar) {
            when OK {
               call CopyMovie(MovieId, NewTitleVar) into NewIdVar;
               navigate "page/MovieHandling/Form?$filter=MovieId eq $[NewIdVar]";
            }
         }
      }
   }
   ```
3. Deploy projection trước, rồi deploy client.
4. Kiểm tra:
   - [ ] Bấm **Copy** → hộp thoại hiện ra. Bỏ trống tên thì không bấm OK được.
   - [ ] OK → tạo phim mới và mở đúng phim đó.
   - [ ] Cancel → không có gì thay đổi.

✅ Làm được luồng **nút → hộp thoại → action → điều hướng**.

## Lab 05.7 Thêm field vào màn hình Core ở layer Cust

📖 Lý thuyết: [mục 46.2 Tùy biến màn hình có sẵn](IFS_Theory.md#46-fragment-và-tùy-biến-màn-hình-có-sẵn), [mục 37.2 Configuration hay code](IFS_Theory.md#37-client-là-gì)

Nối tiếp **Lab 02.6 + Lab 03.6**: cột `C_PRIORITY` đã có ở entity và đã lộ ra qua projection.

1. **Cách 1, không code:** mở màn hình Core đó → **Page Designer** → thử thêm field `CPriority` vào form. Ghi lại: làm được không? Có giới hạn gì?
2. **Cách 2, code:** debug console → Page Info → tìm client và group (mục 46.3). Tạo `<ClientCore>-Cust.client`:
   ```
   @Override
   group <TênGroupCore> {
      field CPriority {
         label = "Priority";
      }
   }
   ```
3. Generate rồi deploy client.
4. Kiểm tra:
   - [ ] Field **Priority** hiện trên màn hình Core.
   - [ ] Nhập 9 → **lỗi từ rule 1–5** của Lab 02.6.
   - [ ] File `.client` Core **không bị sửa dòng nào**.
5. Ghi lại so sánh cách 1 và cách 2. Kết quả này là đầu vào cho **DEV-07 Tailoring Decision**.

✅ **Đạt khi** đưa được một cột tùy biến đi hết **entity → projection → client** chỉ bằng file `-Cust`, và biết khi nào chỉ cần Page Designer là đủ.

## Lab 05.8 (khuyến khích) Tabs và Assistant

📖 Lý thuyết: [mục 38.3 Bảng khối giao diện](IFS_Theory.md#38-cấu-trúc-file-client), [mục 44.2 Assistant](IFS_Theory.md#44-dialog-và-assistant)

1. **Tabs**: chia `page Form` thành 2 tab, "General" (group) và "Actors" (list). Lấy cú pháp `tab` theo một page Core có tab.
2. **Assistant** "Tạo phim mới 3 bước":
   - Bước 1: nhập tên và thể loại.
   - Bước 2: chọn quốc gia và ngân sách.
   - Bước 3: xác nhận → gọi action tạo phim.
   - Dữ liệu tạm dùng **virtual** trong projection. Lấy mẫu từ một assistant Core.
3. Thêm một `entry` trong navigator để mở thẳng assistant.

✅ Biết khi nào nên dùng dialog, khi nào dùng assistant.

---

# DEV-06 — Workflow Development

> **Năng lực cần đạt:** Triển khai workflow liên quan validation/automation/API.
> Hoàn thành **Lab 06.1–06.6** (06.7 là khuyến khích).
>
> 💡 **Nói đơn giản**: ở các DEV trước bạn viết code. Ở DEV-06 bạn **vẽ quy trình trên trình duyệt** rồi gắn nó vào thao tác lưu hoặc nút bấm của màn hình Movie:
> - (a) **chặn** lưu khi sai luật;
> - (b) **tự động** gửi thông tin ra ngoài khi phim được phát hành;
> - (c) **hỏi** người dùng bằng form.
>
> **Điều kiện:**
> - Projection `MovieHandling` (DEV-03) và client (DEV-05) đã chạy.
> - User có quyền **`FND_BPA_AUTHOR_FNDWF`** để thiết kế workflow. Nhờ admin cấp nếu chưa có (thêm vào câu hỏi 0.5).
> - Tên menu và tên task dưới đây lấy từ nguồn thứ cấp: **đối chiếu với môi trường thật** ở Lab 06.1.

## Lab 06.1 Làm quen Workflow Manager và Designer

📖 Lý thuyết: [mục 48 Workflow là gì](IFS_Theory.md#48-workflow-là-gì), [mục 51 Các viên gạch](IFS_Theory.md#51-các-viên-gạch-để-vẽ-workflow), [mục 56 Vòng đời](IFS_Theory.md#56-vòng-đời-version-deploy-quyền-theo-dõi-chuyển-môi-trường)

1. Mở **Solution Manager → Workflow Manager → Workflow**. Ghi lại các trang có trong menu Workflow Manager.
2. Nếu môi trường đã có workflow (của IFS hoặc dự án), mở một cái và ghi lại:
   - [ ] **Process Key**, các version, version nào **Active**.
   - [ ] Các loại ô trong sơ đồ: IFS API task, REST task, script, user task, gateway, Failure Event.
   - [ ] Workflow được gắn vào đâu: Projection Action (`DATA`/`CALL`, timing), Event Action hay Command.
3. Mở **Workflow Designer** bằng một workflow nháp mới (chưa deploy):
   - [ ] Kéo thả thử từng loại ô trong bảng mục 51.1. Ghi lại **tên thật** của từng loại trong release của bạn.
   - [ ] Tìm nút **Validate BPMN Diagram** và **Inspect BPMN Diagram**.
4. Mở **Workflow Status lobby** (hoặc trang theo dõi tương đương) và xem có những số liệu gì.
5. **Cập nhật IFS_Theory.md**: sửa tên menu và tên task ở mục 51, 56 theo môi trường thật.

✅ Biết workflow được quản lý ở đâu, vẽ ở đâu, gắn ở đâu và theo dõi ở đâu.

## Lab 06.2 Validation workflow: chặn lưu khi sai luật

📖 Lý thuyết: [mục 49 Ba loại workflow](IFS_Theory.md#49-ba-loại-workflow), [mục 50 Trigger và timing](IFS_Theory.md#50-gắn-workflow-vào-đâu-và-lúc-nào-trigger-và-timing), [mục 53 Validation workflow](IFS_Theory.md#53-validation-workflow)

**Luật:** phim có `Budget > 1000000` mà **không có tên đạo diễn** thì không cho lưu. Dùng một cột chữ sẵn có của Movie, ví dụ `Title` hoặc một cột đạo diễn nếu đã thêm.

1. Tạo workflow, Process Key `LAB_MOVIE_BUDGET_GUARD`, version `1.0.0`.
2. Vẽ:
   ```
   ○ Start
     │
   ▭ IFS API task — READ  MovieHandling / Movies  (MovieId = ${MovieId})   → lưu Budget, Director…
     │
   ◇ "Budget > 1000000 và Director trống?"
     ├─ "Không" (nhánh mặc định) ─► ◉ End
     └─ "Có" ────────────────────► ⊗ IFS Failure Event
                                     Error ID: LAB_MOVIE_DIRECTOR_REQUIRED
                                     EN: "Director is required when budget exceeds 1,000,000."
                                     (+ các ngôn ngữ khác đang dùng)
   ```
   🧠 Có thể các giá trị đang lưu đã có sẵn trong biến của trigger, không cần bước READ. Xem lại kết quả ở Lab 06.1.
3. **Validate**. Rồi **Inspect** với 3 bộ dữ liệu: ngân sách nhỏ; ngân sách lớn có đạo diễn; ngân sách lớn không có đạo diễn.
4. **Deploy**.
5. **Projection Action Configuration**:
   - Projection `MovieHandling`, loại **`DATA`**, entityset `Movies`.
   - Thao tác **insert + update**, timing **Before**, loại **Validation**.
   - **Enable**.
6. Test theo bảng:

   | # | Cách thử | Budget | Đạo diễn | Kết quả mong đợi |
   |---|---|---|---|---|
   | 1 | Màn hình | 500.000 | trống | Lưu được |
   | 2 | Màn hình | 2.000.000 | có | Lưu được |
   | 3 | Màn hình | 2.000.000 | trống | **Bị chặn**, hiện message |
   | 4 | **Postman** `POST/PATCH` (DEV-03) | 2.000.000 | trống | **Bị chặn**, trả lỗi |
   | 5 | Màn hình, user **không phải admin** | 2.000.000 | trống | Bị chặn, không có lỗi quyền lạ |

7. DevTools: xem **trace của workflow** (Process Key, timing, trigger).

✅ **Đạt khi** luật chặn được cả màn hình **và** API, và bạn giải thích được vì sao luật này có thể làm bằng workflow thay vì `Check_Common___` (hoặc vì sao không nên).

## Lab 06.3 Process Enrichment bất đồng bộ: gọi ra ngoài khi phát hành

📖 Lý thuyết: [mục 50.2 Timing](IFS_Theory.md#50-gắn-workflow-vào-đâu-và-lúc-nào-trigger-và-timing), [mục 52 Biến và script](IFS_Theory.md#52-biến-biểu-thức-và-script), [mục 55 Gọi API trong workflow](IFS_Theory.md#55-gọi-api-trong-workflow), [DEV-04 mục 33 Retry](IFS_Theory.md#33-retry-thử-lại-thế-nào-cho-an-toàn)

**Yêu cầu:** khi action `ReleaseMovie` (Lab 03.4) chạy xong thì gửi `{MovieId, Title, ReleaseDate}` sang hệ thống quảng cáo. Dùng https://webhook.site với **dữ liệu test** để giả lập.

1. Nếu dự án dùng 24R2 trở lên: tạo một **IFS REST Task Configuration** chứa URL của webhook (tham số hóa URL).
2. Tạo workflow `LAB_MOVIE_RELEASE_NOTIFY`:
   ```
   ○ Start
   ▭ IFS API task — READ Movie (MovieId = ${MovieId}) → Title, ReleaseDate
   ▭ IFS REST Call — POST ${url}
        Header: Content-Type: application/json
        Body:   {"movieId": "${MovieId}", "title": "${Title}", "releaseDate": "${ReleaseDate}"}
        Output: JSONPath $.status (nếu có) → _status ; mã HTTP → _httpCode
   ◇ "_httpCode là 2xx?"
     ├─ Có ──► ◉ End
     └─ Không ► ◉ End "Notify failed"   (ghi lại để xử lý; KHÔNG chặn việc phát hành)
   ```
3. Deploy. Gắn bằng Projection Action: **`CALL`** action `ReleaseMovie`, timing **Asynchronous**, loại **Process Enrichment**, Enable.
4. Test:
   - [ ] Phát hành một phim → phim chuyển `Released` **ngay** → webhook nhận request sau đó.
   - [ ] Đổi URL thành địa chỉ sai → phát hành phim khác → **phim vẫn `Released`**. Đây là điểm khác với timing Before/After. Ghi lại: lỗi này **thấy ở đâu**? (DevTools chỉ có `POSTED`; xem lobby hoặc kết quả nghiệp vụ.)
   - [ ] Thử đổi timing sang **After** với URL sai → việc phát hành **bị rollback**. Ghi lại khác biệt, rồi trả về **Asynchronous**.
5. Trả lời: nếu webhook nhận được request **2 lần** cho cùng một phim thì hệ thống bên kia phải xử lý thế nào (DEV-04 mục 33.3)?

✅ Hiểu rõ vì sao gọi ra ngoài phải dùng **Asynchronous**, và biết cách phát hiện khi nó lỗi.

## Lab 06.4 User Interaction: nút "Sao chép nhanh" có hỏi người dùng

📖 Lý thuyết: [mục 50.1 Workflow Command](IFS_Theory.md#50-gắn-workflow-vào-đâu-và-lúc-nào-trigger-và-timing), [mục 54 User Interaction](IFS_Theory.md#54-user-interaction-hỏi-người-dùng-bằng-form)

**Yêu cầu:** trên trang Movie có nút **Quick copy** → form hỏi "Tên mới" và "Chép cả diễn viên? (Có/Không)" → gọi action `CopyMovie` (Lab 03.4) → hiện form chỉ đọc báo MovieId mới.

1. Workflow `LAB_MOVIE_QUICK_COPY`:
   ```
   ○ Start  (biến vào: MovieId, truyền từ command)
   ▭ User Task — form: newTitle (text, bắt buộc), copyActors (Có/Không — danh sách tĩnh)
   ▭ IFS API task — CALL CopyMovie(SourceMovieId=${MovieId}, NewTitle=${newTitle}) → newMovieId
   ◇ "copyActors = Có?"  → (khuyến khích) chép diễn viên bằng IFS API task
   ▭ User Task — form chỉ đọc: "Đã tạo phim ${newMovieId}"
   ◉ End
   ```
   ⚠️ Field ID của form **không có dấu cách** (`newTitle`, `copyActors`).
2. Deploy.
3. **Page Designer** trên trang Movie → thêm command **ExecuteWorkflow** vào header → chọn workflow và truyền `MovieId` của bản ghi hiện tại → **Save + Publish** 📘.
4. Test:
   - [ ] Bấm **Quick copy** → form hiện ra → nhập tên → OK → form kết quả có MovieId mới.
   - [ ] Bấm Cancel ở form đầu → không có gì được tạo.
   - [ ] Cố tình làm `CopyMovie` lỗi (tên rỗng nếu entity bắt buộc) → quan sát: lỗi xảy ra **sau** form, các bước **trước** form có bị rollback không (mục 54.2)?
5. So sánh với **dialog `.client`** ở Lab 05.6: mỗi cách mất bao lâu để làm, linh hoạt đến đâu, và có LOV không?

✅ Làm được luồng **nút → form hỏi → gọi API → báo kết quả** mà không cần viết `.client`.

## Lab 06.5 Version, quay lui và theo dõi

📖 Lý thuyết: [mục 56 Vòng đời](IFS_Theory.md#56-vòng-đời-version-deploy-quyền-theo-dõi-chuyển-môi-trường)

1. Với `LAB_MOVIE_BUDGET_GUARD` (Lab 06.2):
   - [ ] Thử **sửa** version đang Active → không sửa được (đã bị khóa).
   - [ ] **Clone** thành `1.1.0`, đổi ngưỡng thành 5.000.000, Validate, Inspect, **Deploy** → version 1.0.0 thành inactive.
   - [ ] Test lại: 2.000.000 không có đạo diễn → **lưu được** (vì ngưỡng mới).
   - [ ] **Quay lui** về 1.0.0 (deploy lại version cũ hoặc theo cách môi trường hỗ trợ) → bị chặn lại như cũ.
2. **Disable** Projection Action Configuration → luật không chạy nữa dù workflow vẫn Active. **Enable** lại.
3. Mở **Workflow Status lobby**: tìm các lần chạy của các workflow lab, cùng user task đang mở (nếu có).
4. Ghi lại vào một bảng nhỏ: mỗi workflow lab → Process Key, version Active, trigger, timing, loại.

✅ Hiểu rằng "deploy" khác "đang chạy", và biết cách đổi hoặc quay lui an toàn.

## Lab 06.6 Đóng gói chuyển môi trường (ACP)

📖 Lý thuyết: [mục 56.5 Chuyển môi trường](IFS_Theory.md#56-vòng-đời-version-deploy-quyền-theo-dõi-chuyển-môi-trường)

> ⚠️ Cần quyền tạo/xuất **Application Configuration Package**. Nếu không có, làm cùng admin hoặc chỉ làm phần liệt kê (bước 1, 3).

1. Liệt kê những gì cần đưa vào package để 3 workflow lab chạy được ở môi trường khác: workflow, **trigger** (projection action, command trong Page Designer), REST Task Configuration…
2. Tạo ACP chứa các mục đó và export.
3. Viết **checklist sau khi import** cho môi trường đích:
   - [ ] Workflow có deploy thành công không, version Active là gì?
   - [ ] Trigger có bật đúng không? (Rủi ro: workflow deploy lỗi nhưng trigger vẫn bật.)
   - [ ] Secret/URL của REST task đã cấu hình lại chưa?
   - [ ] Quyền của người dùng đích trên các projection mà workflow gọi?
   - [ ] Chạy lại bảng test của Lab 06.2–06.4.

✅ Có một **checklist chuyển môi trường** dùng lại được cho dự án.

## Lab 06.7 (khuyến khích) Gọi workflow từ bên ngoài

📖 Lý thuyết: [mục 50.1 REST engine-rest](IFS_Theory.md#50-gắn-workflow-vào-đâu-và-lúc-nào-trigger-và-timing), [DEV-04 mục 31 Xác thực](IFS_Theory.md#31-xác-thực-cho-hệ-thống-ngoài-iam-client-và-service-user)

1. Dùng token của service user (Lab 04.3):
   ```http
   GET  {{host}}/main/ifsapplications/projection/engine-rest/process-definition
   POST {{host}}/main/ifsapplications/projection/engine-rest/process-definition/key/LAB_MOVIE_RELEASE_NOTIFY/start
        { "variables": { "MovieId": { "value": "1", "type": "String" } },
          "withVariablesInReturn": true }
   ```
2. Ghi lại: workflow chạy bằng **user nào**? Có cần thêm quyền gì? Response trả về những gì?
3. Thảo luận: vì sao **không nên** dùng cách này để gọi workflow từ workflow khác (mục 55.3)?

---

# DEV-07 — Tailoring Decision

> **Năng lực cần đạt:** Biết khi nào không nên customize.
> Hoàn thành **Lab 07.1–07.5** (07.6 là khuyến khích).
>
> 💡 **Nói đơn giản**: DEV-07 **ít code**. Việc chính là **phân tích, so sánh, ra quyết định, và viết lại lý do**. Bạn dùng lại sản phẩm của DEV-02 đến DEV-06: entity Movie, hai cách thêm field ở Lab 05.7, các workflow ở DEV-06.
>
> **Điều kiện:**
> - Đọc được source của Customer Solution repo.
> - Có quyền vào phần Configuration của Solution Manager (Page Designer, Custom Attributes, ACP) trên một môi trường dev hoặc CFG. Nếu chưa có, làm cùng consultant của dự án.

## Lab 07.1 Kiểm kê tailoring của dự án

📖 Lý thuyết: [mục 58 Ba loại tailoring](IFS_Theory.md#58-tailoring-là-gì-ba-loại-tailoring), [mục 59 Ba mức](IFS_Theory.md#59-ba-mức-tailoring-core-configured-customized), [mục 60 Bộ công cụ Configuration](IFS_Theory.md#60-bộ-công-cụ-configuration-làm-được-gì-mà-không-cần-code), [mục 62 Luật kết hợp](IFS_Theory.md#62-luật-kết-hợp-và-những-điều-cấm)

1. **Phần code** (Customer Solution repo). 🧠 Cấu trúc thư mục có thể khác, điều chỉnh lệnh cho đúng:
   ```bash
   # Số file -Cust theo component
   git ls-files | grep -E -- '-Cust\.' | cut -d/ -f1 | sort | uniq -c
   # Các chỗ dùng @Overtake
   git grep -n "@Overtake" -- '*.plsql' '*.plsvc' '*.client' '*.projection'
   # Configuration đã export vào repo
   git ls-files | grep -E '/(nobuild|server)/appconfig/'
   ```
   - [ ] Ghi lại các component **mới** do dự án tạo.
   - [ ] Có file `-Cust` nào nằm trong component **final** không (FNDBAS, FNDWF…; bảng ở mục 62.4)?
2. **Phần configuration** (trên môi trường). Liệt kê:
   - [ ] Custom Attributes, Custom Entities, Custom Enumerations.
   - [ ] Custom Events và Event Actions. **Lọc riêng loại Execute Online SQL**.
   - [ ] Workflows, page configuration, ACP.
3. Điền bảng:

   | Loại | Số lượng | Ví dụ | Đã có trong repo chưa? |
   |---|---|---|---|
   | Inside: file `-Cust`, component mới | | | |
   | Inside: `@Overtake` | | | |
   | Configuration: custom attribute/entity/enum | | | |
   | Configuration: event action Execute Online SQL | | | |
   | Configuration: workflow, page, lobby | | | |
   | Outside: hệ thống gọi API của IFS | | | |

4. Kết luận: dự án đang ở **mức tailoring** nào? Liệt kê các điểm **vi phạm** mục 62: code đọc custom attribute, Execute Online SQL, customize component final, configuration chưa có trong repo.

✅ Có bảng kiểm kê và danh sách "nợ" cần xử lý trước lần nâng cấp tới.

## Lab 07.2 Phân loại 12 yêu cầu

📖 Lý thuyết: [mục 61 Cây quyết định](IFS_Theory.md#61-chọn-cách-tùy-biến-cây-quyết-định), [mục 62](IFS_Theory.md#62-luật-kết-hợp-và-những-điều-cấm), [mục 63 Vùng không nên customize](IFS_Theory.md#63-những-vùng-không-nên-customize)

Bài tập trên giấy. Với mỗi yêu cầu, điền: **loại tailoring**, **công cụ**, **mức tailoring**, **lý do** (dẫn tới bảng mục 61.1) và **rủi ro khi nâng cấp**.

| # | Yêu cầu |
|---|---|
| 1 | Ẩn ô "Discount" trên Customer Order với nhóm user bán lẻ |
| 2 | Thêm ô "Mã khách nội bộ" vào Customer, để hiển thị và tìm kiếm |
| 3 | Không cho lưu Purchase Order trên 500 triệu nếu thiếu file báo giá đính kèm. Khách hay đổi ngưỡng |
| 4 | **Mọi** cách tạo phiếu xuất kho đều phải kiểm tra hạn dùng của lô theo một luật riêng, phức tạp |
| 5 | Gửi đơn bán đã duyệt sang hệ thống vận chuyển, vài chục đơn mỗi ngày |
| 6 | Đồng bộ 200.000 bản ghi tồn kho sang data warehouse mỗi đêm |
| 7 | App mobile cho tài xế xác nhận giao hàng và chụp ảnh |
| 8 | Đổi cách tính giá trên Customer Order theo công thức riêng |
| 9 | Sửa logic MRP để ưu tiên nhà cung cấp trong nước |
| 10 | Biểu đồ "phim theo đạo diễn" trên một lobby |
| 11 | Nút "Gửi email nhắc" trên trang Movie, hỏi người dùng nội dung trước khi gửi |
| 12 | Sửa một lỗi trong `Customer_Order_API` của Core mà IFS chưa phát hành bản vá |

<details>
<summary>Gợi ý đáp án</summary>

1. Configuration: Page Designer + Configuration Context theo nhóm user (🧠 kiểm tra khả năng của release). Mức Configured.
2. Custom Attribute + Page Designer. Không override entity/page.
3. Validation workflow, timing Before (DEV-06). Luật riêng, hay đổi. Lưu ý: chỉ chặn ở projection đã gắn trigger.
4. Inside: `Check_*___` ở entity (`-Cust.plsql`, `@Override`). Luật phải đúng ở mọi đường ghi, logic phức tạp.
5. Workflow Async + REST task. Nếu bên kia cần hàng đợi hoặc chạy lại thì dùng IFS Connect.
6. Outside (middleware/ETL) hoặc IFS Connect. Không làm bằng workflow.
7. Outside: app mobile gọi API Premium hoặc custom projection.
8. **Discouraged** ("Price logic on Customer Order"). Tìm tham số giá chuẩn trước; nếu vẫn phải làm thì viết TDR có rủi ro và cần kiến trúc sư duyệt.
9. **Discouraged** (MRP). Tương tự câu 8.
10. Query Designer + Lobby (configuration).
11. User Interaction workflow + Workflow Command (DEV-06 Lab 06.4). Nếu cần LOV hoặc form phức tạp thì dùng dialog `.client`.
12. Báo IFS Support trước. Nếu phải sửa tạm: `@Override` (hoặc `@Overtake` có ghi chú), ghi TDR với điều kiện **gỡ bỏ** khi IFS phát hành bản vá.
</details>

✅ Mỗi yêu cầu có lựa chọn kèm lý do. Nhận ra câu 8 và 9 thuộc vùng discouraged, và câu 4 không được làm bằng workflow.

## Lab 07.3 Cùng một yêu cầu, hai cách làm

📖 Lý thuyết: [mục 58.1](IFS_Theory.md#58-tailoring-là-gì-ba-loại-tailoring), [mục 62.1 Luật kết hợp](IFS_Theory.md#62-luật-kết-hợp-và-những-điều-cấm), Lab 05.7

**Yêu cầu:** thêm ô "Người duyệt" vào Movie. Phim có ngân sách trên 1 triệu thì bắt buộc nhập.

1. **Cách A, configuration:**
   - Custom Attribute "Người duyệt" trên entity Movie.
   - Page Designer: thêm field vào trang Movie, publish.
   - Validation workflow (dùng lại Lab 06.2), đọc custom attribute.
   - 🧠 Nếu môi trường không cho thêm custom attribute vào entity Movie tự viết, làm trên một entity Core đơn giản.
2. **Cách B, inside:** dùng lại chuỗi Lab 02.6 → 03.6 → 05.7, thêm rule vào `Check_Common___`.
3. So sánh:

   | Tiêu chí | Cách A | Cách B |
   |---|---|---|
   | Thời gian làm | | |
   | Số file / commit | | |
   | Có cần delivery để lên UAT không? | | |
   | Ai bảo trì được? | | |
   | Luật có chạy ở **mọi** đường ghi (API khác, PL/SQL khác)? | | |
   | Test tự động được không? | | |
   | Việc phải làm khi có SU/RU | | |
   | Cách chuyển sang môi trường khác | | |

4. **Mẫu xấu, chỉ để hiểu, không commit:** viết thử một đoạn trong `Movie-Cust.plsql` đọc giá trị custom attribute của cách A. Trả lời:
   - Đoạn này vi phạm luật nào?
   - Khi delivery chứa đoạn code này được cài lên UAT, mà ACP chứa custom attribute **chưa** được import, thì chuyện gì xảy ra?
5. Gỡ đoạn thử ở bước 4.

✅ Có bảng so sánh, và giải thích được vì sao cách B **không được** dùng custom attribute của cách A.

## Lab 07.4 Review: tìm mẫu xấu

📖 Lý thuyết: [mục 62](IFS_Theory.md#62-luật-kết-hợp-và-những-điều-cấm), [mục 63](IFS_Theory.md#63-những-vùng-không-nên-customize), [mục 5.2](IFS_Theory.md#5-code-layers-core--cust-override--overtake)

Mỗi tình huống: chỉ ra vi phạm và đề xuất cách sửa.

| # | Tình huống |
|---|---|
| 1 | `@Overtake Core` cả `Check_Insert___` của Customer Order (chép 120 dòng) chỉ để thêm một điều kiện |
| 2 | Event action kiểu Execute Online SQL gọi `C_Order_Util_API.Set_Priority`, package này ghi vào một custom attribute |
| 3 | Projection custom của dự án được gắn nhãn Premium API để bên tích hợp yên tâm dùng |
| 4 | Thêm `Xxx-Cust.entity` vào component FNDBAS |
| 5 | Muốn bỏ tính năng cũ nên xóa `OldFeature-Cust.plsql` khỏi repo |
| 6 | Cùng một custom attribute được tạo tay ở CFG và ở DEV. Định export ACP từ DEV rồi import vào CFG |
| 7 | Utility view do Developer Studio sinh ra, join với một Custom Entity |

<details>
<summary>Gợi ý đáp án</summary>

1. `@Overtake` không cần thiết. Dùng `@Override` + `super(...)`, thêm điều kiện trước hoặc sau.
2. Execute Online SQL đã deprecated, và customization phụ thuộc configuration. Thay bằng workflow; hoặc chuyển cột và logic sang customization.
3. Premium API chỉ dành cho IFS. Bỏ nhãn, ghi tài liệu API riêng của dự án.
4. FNDBAS là component final, code generation sẽ bị chặn. Đặt ở component của dự án.
5. Xóa file thì delivery không nhận. Dùng Make File Obsolete, commit file rỗng.
6. Hai item cùng tên khác ROWKEY, import sẽ xung đột. Chỉ tạo ở một nơi, xóa bản tạo tay ở nơi kia rồi mới import.
7. Customization phụ thuộc configuration. Đưa bảng vào customization (entity thật), hoặc làm bằng Query Designer.
</details>

✅ Tìm đúng vi phạm và cách sửa cho ít nhất 6/7 tình huống.

## Lab 07.5 Viết Tailoring Decision Record

📖 Lý thuyết: [mục 64.3 TDR](IFS_Theory.md#64-thiết-kế-an-toàn-khi-nâng-cấp-và-ghi-lại-quyết-định)

1. Chọn 3 yêu cầu: một yêu cầu làm bằng configuration và một làm bằng inside (lấy từ Lab 07.2), cộng **một yêu cầu thật** của dự án.
2. Viết TDR cho từng yêu cầu theo mẫu ở mục 64.3.
3. Nhờ senior hoặc solution architect review. Ghi lại những chỗ bị góp ý.

✅ Có 3 TDR đã được review.

## Lab 07.6 (khuyến khích) Đọc trước ảnh hưởng nâng cấp

📖 Lý thuyết: [mục 64.1](IFS_Theory.md#64-thiết-kế-an-toàn-khi-nâng-cấp-và-ghi-lại-quyết-định), [mục 71.3 Impact Analyzer](IFS_Theory.md#71-cập-nhật-phiên-bản-service-update-và-release-update)

1. Nếu có quyền Build Place: mở **Impact Analyzer**, chạy **Customization Impact** và **Workflow Impact** với một SU mới hơn bản đang dùng. Nếu không có quyền: xin team báo cáo gần nhất.
2. Gắn từng mục trong báo cáo với tailoring tương ứng ở Lab 07.1.
3. Ước lượng công sức xử lý cho mỗi loại: configuration, `@Override`, `@Overtake`, workflow.

✅ Thấy được bằng số liệu: loại tailoring nào "đắt" nhất khi nâng cấp.

---

# DEV-08 — Build / Deploy / Debug

> **Năng lực cần đạt:** Hiểu flow DEV → TEST → UAT → PROD và cách xử lý lỗi.
> Hoàn thành **Lab 08.1–08.6** (08.7 là khuyến khích).
>
> 💡 **Nói đơn giản**: nhiều bước của DEV-08 cần quyền Build Place hoặc Use Place mà developer mới thường chưa có. Với các bước đó, **làm cùng Technician hoặc lead**, hoặc ít nhất **quan sát và ghi lại**. Các lab debug (08.4, 08.5) thì tự làm được trên DEV.
>
> **Điều kiện:**
> - VPN tới Build Place (mục 65.1). Xem được Build Studio.
> - Movie và các workflow từ DEV-02 đến DEV-06 đang chạy trên DEV.
> - Chrome có extension **IFS Cloud Web DevTools**.

## Lab 08.1 Vẽ bản đồ môi trường và luồng của dự án

📖 Lý thuyết: [mục 65 Build Place và Use Place](IFS_Theory.md#65-bức-tranh-môi-trường-build-place-và-use-place), [mục 66 Luồng code](IFS_Theory.md#66-luồng-code-từ-topic-branch-đến-production)

1. Mở **Lifecycle Experience Center → Build Studio → Build Place** của dự án. Ghi lại mỗi môi trường: loại (DEV/TOP/QAS/DEL/BAS), phiên bản IFS, ngày hết hạn, giờ tự tắt.
2. Use Place: liệt kê CFG/UAT/PRD (và môi trường thêm nếu có). Mỗi môi trường đang ở **delivery** nào?
3. Repo: chính sách của `master` (số approve, reviewer). Danh sách tag `-OK` gần nhất.
4. Vẽ sơ đồ DEV → TEST → UAT → PROD **bằng tên thật** của dự án. Ghi ai duyệt ở mỗi bước, lịch cài delivery.
5. Kiểm tra VPN: kết nối DB của DEV bằng Developer Studio.
6. Hỏi team và ghi lại (bổ sung vào [0.5](#05-những-gì-phải-hỏi-team-dự-án)):
   - [ ] Dự án là **Cloud** hay **Remote**?
   - [ ] Ai là **Technician** (được order delivery)?
   - [ ] Delivery được đặt lịch thế nào? Có khung downtime không?
   - [ ] Quy ước khi cần **hotfix** (corrective delivery)?
   - [ ] Configuration được tạo ở CFG hay DEV? Ai export vào repo?

✅ Có một sơ đồ một trang: môi trường, luồng, người duyệt, lịch.

## Lab 08.2 Đưa một thay đổi nhỏ đi hết luồng (làm cùng Technician)

📖 Lý thuyết: [mục 66](IFS_Theory.md#66-luồng-code-từ-topic-branch-đến-production), [mục 8](IFS_Theory.md#8-source-control-và-build-place), [mục 9](IFS_Theory.md#9-quality-gates)

1. Chọn một thay đổi nhỏ, ví dụ thêm một validation cho Movie. Tạo topic branch → deploy lên DEV → Static Code Analysis + MCT sạch.
2. Order môi trường **TOP** từ branch → test trên đó.
3. Tạo PR → review → merge vào master.
4. Quan sát **Sanity Build** → ghi lại **Sanity Tag**.
5. Cùng Technician: **Order Delivery** (chọn baseline và target). Ghi lại **Delivery ID** và **version**.
6. Test trên môi trường **DEL** → **Approve**. Mở Repos → Tags, xem tag đổi từ `-PENDING` sang `-OK`.
7. Áp lên **UAT**. Tính trước thời gian đặt lịch theo quy tắc build time + 1 giờ (mục 66.3), rồi so với thời gian thật.
8. Điền bảng:

   | Bước | Bắt đầu | Kết thúc | Ai làm | Ghi chú |
   |---|---|---|---|---|
   | Topic branch → PR merge | | | | |
   | Sanity Build | | | | |
   | Delivery build | | | | |
   | Test DEL + Approve | | | | |
   | Áp lên UAT | | | | |

✅ Biết một thay đổi mất bao lâu để từ máy bạn tới UAT, và mỗi bước cần ai.

## Lab 08.3 Đưa configuration qua repo

📖 Lý thuyết: [mục 67 Luồng cấu hình](IFS_Theory.md#67-luồng-cấu-hình-configuration-đi-qua-các-môi-trường-thế-nào), DEV-06 Lab 06.6

1. Trên CFG (hoặc DEV), tạo ACP `LAB_<tên bạn>_MOVIE` gồm: custom attribute ở Lab 07.3, page configuration, workflow `LAB_MOVIE_BUDGET_GUARD` (Lab 06.2).
2. **Export** → commit vào topic branch, thư mục `<component>/nobuild/appconfig/LAB_<tên bạn>_MOVIE/` → tạo PR.
3. **Import** vào một môi trường khác được phép thử (UAT nếu team đồng ý, hoặc một DEV khác) → publish → test lại.
4. Thử: bỏ một item khỏi ACP → export → import lại. Item đó ở môi trường đích **có bị xóa không**?
5. Thử trên môi trường nháp: tạo tay một custom attribute **cùng tên** ở môi trường đích **trước**, rồi import. Quan sát lỗi xung đột ROWKEY.
6. Viết **checklist sau import**, gộp với checklist Lab 06.6.

✅ Biết configuration đi qua repo thế nào, và gặp tận mắt 2 giới hạn của ACP.

## Lab 08.4 Debug phía client và API

📖 Lý thuyết: [mục 69.1 DevTools](IFS_Theory.md#69-debug-công-cụ-theo-từng-tầng), [mục 69.4 Error_SYS](IFS_Theory.md#69-debug-công-cụ-theo-từng-tầng)

1. Cài **IFS Cloud Web DevTools**. Vào User Profile → **Debug** → **Enable devtools link**, rồi tải lại trang.
2. Mở trang Movie → F12 → tab **IFS Cloud**:
   - [ ] **Page Info**: projection, entity, field.
   - [ ] **State → Metadata**: kiểu dữ liệu, validation của field.
3. Lưu một Movie hợp lệ → **Logs → Network** → xem Payload, Response, **Trace**. Copy câu SQL được sinh.
4. Gây **lỗi nghiệp vụ** (ngân sách âm) → toast hiện ra → lấy **KEY** → tìm vị trí trong source: `git grep -n "NEGBUDGET"`.
5. Gây **lỗi kỹ thuật**, chỉ trên DEV: tạm thêm `x_ := 1/0;` vào một method trong `Movie-Cust.plsql` → deploy → lưu Movie → xem hộp lỗi, bấm **Report**, đọc call stack. **Gỡ ngay** sau khi xong.
6. Gọi bằng Postman, dùng `{{base}}` như ở DEV-03 (🧠 kiểm tra cách ghép tham số trên release của bạn):
   ```http
   GET {{base}}/MovieHandling.svc/Movies?$top=5&odata-debug=json
   ```
   Tìm mảng `ifs-trace` trong response.
7. **Export** log ra file zip → **Import** lại file `.ifscloud`. Đây là thứ cần đính kèm khi báo lỗi.

✅ Từ một lỗi trên màn hình, tìm được projection, request, trace và vị trí trong source.

## Lab 08.5 Debug phía server: trace, logger, debugger

📖 Lý thuyết: [mục 69.2–69.5](IFS_Theory.md#69-debug-công-cụ-theo-từng-tầng)

1. **Trace bằng `Log_SYS`:**
   - Xem package spec của `Log_SYS` trên DB DEV để lấy đúng signature:
     ```sql
     SELECT text FROM all_source
     WHERE  name = 'LOG_SYS' AND type = 'PACKAGE'
     ORDER  BY line;
     ```
   - Thêm một lời gọi trace (mức debug) vào `Check_Common___` của Movie, in ra giá trị `Budget`. Deploy lên DEV.
   - Lưu Movie → xem dòng trace trong **DevTools → Trace**.
2. **`Application_Logger_API`** (khuyến khích): trong action `ReleaseMovie`, ghi 3 bước xử lý, rồi dùng `Get_All` lấy ra. Thảo luận khi nào nên trả nhật ký này cho người dùng.
3. **Debugger** 🧠:
   - Mở một test block trong Developer Studio gọi `Movie_API.New__` (như Lab 02.2).
   - Đặt breakpoint ở `Check_Common___` → chạy debug → đi từng dòng, xem giá trị biến.
4. (Nếu DB cho phép) **Remote debug**: nhờ DBA cấu hình ACL và quyền `DBMS_DEBUG_JDWP`. Bấm lưu trên màn hình → dừng ở breakpoint.
5. Ghi lại bảng: công cụ nào dùng được ở môi trường nào (DEV / UAT / PRD), và vì sao.
6. Gỡ các trace tạm trước khi commit, hoặc để ở mức debug nếu team đồng ý giữ.

✅ Debug được logic PL/SQL trên DEV, và biết ở UAT/PRD thì chỉ còn trace và log.

## Lab 08.6 Mô phỏng sự cố và corrective delivery

📖 Lý thuyết: [mục 68 Rollback và sửa lỗi](IFS_Theory.md#68-rollback-và-sửa-lỗi-sau-khi-đã-lên-môi-trường), [mục 70 Quy trình xử lý lỗi](IFS_Theory.md#70-quy-trình-xử-lý-lỗi)

**Kịch bản:** delivery mới nhất làm lỗi action `ReleaseMovie` trên UAT. Trong lúc đó master đã có thêm 2 tính năng **chưa test xong**.

1. **Triage** theo mục 70.1. Viết một báo lỗi mẫu gồm: bước tái hiện, file export DevTools, error key, môi trường và mức delivery, thay đổi gần nhất.
2. **Giảm thiệt hại**: liệt kê các cách tạm thời làm ngay được (ẩn command bằng Page Designer, tắt trigger workflow…), và tác dụng phụ của từng cách.
3. **Sửa trên master trước.**
4. **Corrective delivery** (làm cùng Technician; nếu không có quyền thì viết ra từng lệnh và từng thao tác):
   - Tìm Delivery Tag đang chạy trên UAT (Repos → Tags).
   - Tạo topic branch từ tag đó, cherry-pick commit sửa, push:
     ```bash
     git fetch --tags
     git checkout -b topic/<user-id>/M-<issue-id>-fix-release <delivery-tag>
     git cherry-pick <sha-của-bản-sửa-trên-master>
     git push -u origin HEAD
     ```
   - Trên Azure DevOps: tạo **delivery branch** có tên đúng bằng tag, mở PR từ topic branch vào đó.
   - Corrective Deliveries → Impact Analysis → Order Delivery → kiểm tra version mới (số cuối tăng).
5. Trả lời: nếu **chờ** normal delivery thay vì corrective thì 2 tính năng chưa test trên master gây rủi ro gì?
6. **Gỡ tính năng lab cũ**: chọn một file `-Cust` của lab không còn dùng → **Make File Obsolete** → commit. Kiểm tra delivery sau có mang thay đổi đó không.

✅ Xử lý được một sự cố theo đúng quy trình, mà không sửa tay trên môi trường và không làm repo lệch.

## Lab 08.7 (khuyến khích) Hiệu năng: SQL Trace và Profiling

📖 Lý thuyết: [mục 69.6](IFS_Theory.md#69-debug-công-cụ-theo-từng-tầng)

1. Trên DEV, gọi `GET {{base}}/MovieHandling.svc/Movies` kèm header `X-IFS-Trace-Id: MOV01`. Ghi lại header `X-IFS-Client-Id` trong response.
2. Nhờ DBA lấy file `*_IFS.trc` trên DB server, rồi chạy:
   ```
   trcsess output=movie.trc clientid=<X-IFS-Client-Id> *IFS.trc
   tkprof  movie.trc movie.txt sys=n sort=exeela
   ```
3. Tìm câu lệnh tốn thời gian nhất. Đề xuất cách cải thiện: index, đổi `where` trong projection, giảm `$expand`…
4. (Tùy chọn) Bật **Profiling**, chạy lại thao tác, xem method PL/SQL nào tốn thời gian nhất.

✅ Biết cách đo trước khi tối ưu.

---

# Xử lý sự cố thường gặp

| Triệu chứng | Nguyên nhân thường gặp | Cách xử lý | 📖 |
|---|---|---|---|
| Deploy entity mới OK nhưng **không có bảng**; log chỉ có `.api/.apy/.apv` | `.cre` không tự deploy 📘 | Tạo `.ddlsource`/`.cdb` từ `.cre`, deploy trước | mục 6 |
| Lỗi **invalid super call / incorrect arguments** | Signature override khác Core, hoặc dùng `super` trong `@Overtake` 📘 | Copy đúng signature; `@Overtake` thì không gọi `super` | mục 5.2 |
| Lỗi deploy liên quan `$IF ... $END` | Thiếu `$ELSE` (blocker) 📘 | Thêm `$ELSE NULL;` | mục 18.3 |
| Static analysis báo **translation** | Message thiếu `KEY:` | Viết theo dạng `'KEY: Text :P1'` | mục 17.3 |
| `.ddlsource` không có tác dụng | Không gắn với model file 📘 | Gắn vào `.entity`/`.utility`/`.enumeration`/`.dbchange` | mục 7.2 |
| Build hoặc upgrade 25R2+ báo `.cdb` không được hỗ trợ | Bật FNDNZD 📘 | Chuyển sang `.ddlsource`; DML chuyển sang `.sql` + `deploy.ini` | mục 7.2 |
| Entity không hiện trong IFS Cloud | Sai chữ hoa/thường tên component/module 📘 | Đặt tên đúng chuẩn | |
| Developer Studio không mở, lỗi module | Cache cấu hình cũ 📘 | Xóa `AppData\Roaming\DeveloperStudio\<ver>` | |
| Lỗi "bản ghi đã bị sửa" khi Modify | `objversion_` cũ | Đọc lại `OBJVERSION` mới nhất | mục 11.5 |
| So sánh enum không bao giờ đúng | So sánh bằng client value | So sánh bằng **db value** | mục 14.2 |
| Static analysis cảnh báo gọi `X_API.New__` | Gọi method private từ package khác 📘 | Viết method public trong package đích để bọc | mục 16.1 |
| **DEV-03** | | | |
| API trả **403**, nhưng admin gọi được | Projection chưa được grant vào Permission Set của user 📘 | Grant projection | mục 27.1 |
| API trả **401** | Thiếu token hoặc token hết hạn | Lấy token mới | mục 26.6 |
| `MI_METADATA_NOTFOUND` / 404 | Gọi projection UI qua `/int/`, hoặc sai tên projection/entityset 📘 | Dùng `/main/`; kiểm tra `$metadata` | mục 26.6 |
| PATCH/DELETE trả **412** | Gửi ETag cũ | Đọc lại bản ghi, lấy `@odata.etag` mới | mục 26.4 |
| Gọi action custom bị lỗi lúc chạy | Thiếu code trong `.plsvc` 📘 | Viết method trong `.plsvc` đúng signature | mục 25.2 |
| Đã thêm cột vào entity nhưng API không thấy | Chưa khai báo trong `-Cust.projection` 📘 | `@Override entity` + `attribute` | mục 27.3 |
| `$filter` theo enum không ra kết quả | So sánh sai dạng giá trị enum | Xem giá trị thật trong dữ liệu/`$metadata` | mục 26.2 |
| Không có `@odata.nextLink` khi phân trang | IFS không luôn trả nextLink 📘 | Dùng `$top/$skip`, dừng khi trang < `$top` | mục 26.2 |
| **DEV-04** | | | |
| Admin gọi được, service user bị 403 | Service user chưa có permission set chứa projection 📘 | Grant cho **service user**, test lại bằng chính nó | mục 31.2 |
| Lấy token báo sai client hoặc sai realm | Sai realm hoặc client chưa bật Service Accounts | Lấy realm từ API Doc → AUTHORIZATIONS; kiểm tra cấu hình IAM client 📘 | mục 29.2, 31.2 |
| `ODP_MISSING_PRECONDITION` | Thiếu `If-Match` khi sửa/xóa 📘 | Đọc bản ghi, gửi `@odata.etag` | mục 32.3 |
| `ODP_DESERIALIZATION_ERROR` | Thiếu `Content-Type: application/json` hoặc body sai JSON 📘 | Sửa header hoặc body | mục 32.3 |
| 500 `MI_MODIFIED_ERROR` ngay sau khi deploy | Cache metadata cũ, IFS tự làm mới 📘 | Gọi lại 1 lần | mục 32.3 |
| Đồng bộ bị tạo **trùng** bản ghi | Retry `POST` sau timeout trong khi lần đầu đã thành công | Kiểm tra tồn tại theo mã nguồn trước khi gọi lại | mục 33.3 |
| Import OpenAPI vào Postman chỉ thấy 1 projection | Mỗi file OpenAPI chỉ chứa một projection 📘 | Import từng projection | mục 30.3 |
| Không thấy lời gọi projection của workflow trong DevTools | Lời gọi trong workflow không hiện trong trace 📘 | Xem log phía server hoặc trong workflow | mục 34.2 |
| **DEV-05** | | | |
| Deploy client xong nhưng không thấy màn hình trong menu | Thiếu `navigator`/`entry`, hoặc user chưa có quyền trên projection | Thêm entry; grant projection | mục 39 |
| Màn hình mở nhưng trống hoặc báo lỗi 403 | Projection chưa deploy hoặc chưa grant | Deploy và grant projection trước client | mục 47 |
| Field trong `group`/`list` báo lỗi khi generate | Attribute không có trong entity của projection (bị `exclude` hoặc chưa khai báo) | Kiểm tra projection | mục 41 |
| List con không đổi theo bản ghi master | Sai tên array trong `list X(Array)`, hoặc chưa `bind` đúng selector | Dùng đúng tên `array` của projection | mục 40.2 |
| Điều kiện `editable`/`enabled` đúng trên UI nhưng gọi API vẫn sửa được | Điều kiện client chỉ ảnh hưởng giao diện | Thêm rule ở entity | mục 37.1, 42.1 |
| Bật lại nút Delete ở client nhưng vẫn không xóa được | Projection không cho Delete | Lớp ngoài chỉ được hẹp hơn | mục 45 |
| LOV không mở được danh sách | Thiếu `include fragment` của selector, hoặc thiếu `reference` trong projection | Thêm fragment/reference | mục 42.3, 46.1 |
| Field tùy biến không hiện trên màn hình Core | Thiếu một trong 3 file `-Cust` (entity / projection / client) | Kiểm tra đủ chuỗi 3 layer | mục 46.2 |
| **DEV-06** | | | |
| Deploy workflow rồi nhưng không chạy | Chưa có trigger, hoặc trigger chưa **Enable** 📘 | Tạo hoặc bật Projection Action / Event Action / Command | mục 56.1 |
| Không sửa được workflow | Version Active bị khóa 📘 | Clone thành version mới | mục 56.1 |
| Validation chặn trên màn hình nhưng hệ thống khác vẫn ghi được | Dữ liệu được ghi qua projection khác hoặc PL/SQL khác, không qua projection đã cấu hình | Gắn thêm trigger, hoặc chuyển luật về entity | mục 53.2 |
| Lưu bị rollback vì hệ thống ngoài lỗi | Gọi REST trong timing Before/After | Chuyển sang **Asynchronous** | mục 50.2 |
| Workflow async lỗi nhưng không thấy gì | Trace chỉ có `POSTED` 📘 | Theo dõi qua lobby và kết quả nghiệp vụ; thiết kế nhánh xử lý lỗi | mục 56.4 |
| Workflow treo dở, không xong | Dùng user form trong workflow async 📘 | Không đặt form trong async | mục 54.2 |
| Lỗi khi xử lý JSON trong script | Kiểu dữ liệu không tương thích 📘 | Bọc giá trị bằng `String(...)`, test bằng Inspect | mục 52.3 |
| Lỗi *table mutating* khi đọc entity | Đọc chính entity đang lưu trong event action 📘 | Đọc bằng IFS API task trong workflow | mục 55.1 |
| Sau khi import ACP, workflow lỗi lúc chạy | Workflow deploy lỗi nhưng trigger vẫn bật; thiếu secret của REST task 📘 | Chạy checklist sau import (Lab 06.6) | mục 56.5 |
| **DEV-07** | | | |
| Delivery cài lỗi, báo thiếu cột/đối tượng | Customization dùng custom attribute/entity/enum (phụ thuộc configuration) 📘 | Đưa cột/bảng vào customization (`-Cust.entity` + `.ddlsource`) | mục 62.1 |
| Code generation bị chặn ở component FNDxxx | Customize component `@Final` 📘 | Gỡ customization, chuyển sang component của dự án | mục 62.4 |
| Lên release mới thì event action không chạy hoặc bị cảnh báo | Execute Online SQL đã deprecated 📘 | Thay bằng workflow / Query Designer / customization | mục 62.2 |
| `@Overtake` không nhận bản sửa lỗi của Core sau SU | `@Overtake` thay hẳn code Core 📘 | So sánh tay với Core mới; đổi sang `@Override` nếu được | mục 5.2, 64.1 |
| Page chậm sau khi thêm nhiều custom field | Quá nhiều custom attribute trên một trang (🧠 community: > 15–20) | Bớt field, tách tab, hoặc chuyển sang customization | mục 60 |
| **DEV-08** | | | |
| Không kết nối được DB Build Place | VPN quá 15 ngày không dùng; môi trường đang tắt theo lịch hoặc đã hết hạn 📘 | Tạo lại VPN; Start môi trường; gia hạn | mục 65.1 |
| Không áp được delivery | Baseline delivery chưa có trên môi trường đó 📘 | Áp các delivery trước, đúng thứ tự | mục 66.3 |
| Không áp được lên PRD | Chưa áp lên UAT 📘 | Áp UAT trước | mục 65.2 |
| Không thấy form Use Place Management | Chưa thuộc nhóm "Use Place Management" 📘 | Xin quyền qua Support Portal | mục 66.3 |
| Muốn quay lại delivery cũ | Delivery không hạ cấp được 📘 | Corrective delivery | mục 68 |
| Xóa file custom nhưng môi trường vẫn chạy code cũ | Delivery build không nhận file bị xóa 📘 | Make File Obsolete | mục 68.4 |
| Import ACP báo trùng tên | Cùng tên nhưng khác ROWKEY 📘 | Chỉ tạo ở một nơi; xóa bản tạo tay ở đích | mục 67.3 |
| Sau import vẫn còn item đã bỏ khỏi ACP | Import không xóa 📘 | Xóa tay ở đích | mục 67.3 |
| Configuration trên PRD khác repo | Có người sửa trực tiếp trên PRD 📘 | Export, commit lại; lần sau sửa ở CFG | mục 67.2 |
| Không thấy tab "IFS Cloud" trong F12 | Chưa bật "Enable devtools link", hoặc icon extension xám (trang không được nhận là IFS) 📘 | Bật trong User Profile → Debug, tải lại trang | mục 69.1 |
| Remote debug báo thiếu quyền | Thiếu ACL hoặc quyền `DBMS_DEBUG_JDWP` 📘 | Nhờ DBA cấp | mục 69.5 |
| Không compile/debug được trên UAT/PRD | Use Place cloud chỉ có IFSINFO chỉ đọc 📘 | Tái hiện trên DEV/TOP | mục 65.2, 70.1 |

---

# Tự đánh giá

Tự đánh giá **không mở tài liệu**. Mục nào chưa đạt thì quay lại lab và mục lý thuyết tương ứng.

### DEV-01 — "Setup được development environment và hiểu kiến trúc phát triển IFS"

| # | Tiêu chí (làm hoặc nói được) | Thực hành | 📖 Lý thuyết |
|---|---|---|---|
| 1 | Developer Studio mở được, đúng version với release | 0.2 | mục 3.1 |
| 2 | Project có source Customer Solution + Core, deploy được lên DB dev | 0.3, 0.4 | mục 4 |
| 3 | Vẽ được 3 tier + 2 sub-tier, chỉ ra mỗi loại file nằm ở tier nào | — | mục 2, 3.2 |
| 4 | Giải thích được Core/Cust layer, `@Override` khác `@Overtake` | Lab 01.2 | mục 5 |
| 5 | Nói được generate sinh ra những file gì và vì sao `.cre` không tự deploy | Lab 01.1 | mục 6 |
| 6 | Biết dự án dùng `.cdb` hay `.ddlsource` và vì sao | 0.5 #3 | mục 7 |
| 7 | Tự làm được một vòng branch → deploy → quality gate → commit | Lab 01.2 | mục 8, 9 |
| 8 | Đọc hint của Static Code Analyzer và biết hint nào **chặn** deploy | Lab 01.2 | mục 9 |

### DEV-02 — "Thiết kế được business object và logic cơ bản"

| # | Tiêu chí | Thực hành | 📖 Lý thuyết |
|---|---|---|---|
| 1 | Viết được `.entity` có key, flag đúng, enum, reference, parent mà không cần nhìn mẫu | Lab 02.1–02.3 | mục 11–14 |
| 2 | Chọn đúng flag cho một yêu cầu mô tả bằng lời | Lab 02.2 | mục 12.3 |
| 3 | Biết db value của enum và dùng đúng trong code | Lab 02.1 | mục 14.2 |
| 4 | Tạo bảng, deploy, CRUD được bằng test block | Lab 02.2 | mục 6, 7, 16 |
| 5 | Với một rule bất kỳ, chọn đúng chỗ đặt (flag / reference / state / `Check_*___`) và giải thích được | Lab 02.4 | mục 17.1 |
| 6 | Thiết kế được state machine + điều kiện + rule theo state | Lab 02.5 | mục 15 |
| 7 | Thêm cột và rule vào entity Core **chỉ** bằng file `-Cust` | Lab 02.6 | mục 5, 12.5 |
| 8 | Code qua Static Code Analysis không còn blocker/critical | Lab 02.1–02.6 | mục 9, 18 |

**Bài kiểm tra cuối DEV-02.** Tự làm từ đầu, không xem lại lab:

> Thiết kế entity `EquipmentLoan` (mượn thiết bị):
> - Key `LoanNo`.
> - Tham chiếu `Equipment` và `Person`.
> - `LoanDate` bắt buộc và không sửa được.
> - `ReturnDate` ≥ `LoanDate`.
> - State: `Requested → Approved → OnLoan → Returned`, có thêm `Rejected`.
> - Chỉ được Approve khi thiết bị đang rảnh.
> - Không cho xóa khi đã `OnLoan`.
>
> Ghi rõ rule nào nằm ở model, rule nào nằm ở code, và nằm ở method nào.

### DEV-03 — "Expose và thao tác business capability qua projection/API"

| # | Tiêu chí | Thực hành | 📖 Lý thuyết |
|---|---|---|---|
| 1 | Đọc một `.projection` Core và chỉ ra entityset, CRUD, quan hệ, action/function | Lab 03.1 | mục 21 |
| 2 | Lấy token và gọi được `$metadata` + GET có `$filter/$select/$expand/$orderby/$top` | Chuẩn bị, Lab 03.1 | mục 26.1–26.2, 26.6 |
| 3 | Viết projection mới có CRUD và quan hệ, deploy, grant quyền, gọi đủ GET/POST/PATCH/DELETE | Lab 03.2 | mục 22, 26.3, 27.1 |
| 4 | Dùng ETag/`If-Match` đúng, giải thích được 412 | Lab 03.2 | mục 26.4 |
| 5 | Giới hạn API bằng `crud`, `where`, cột `fetch`, query chỉ đọc | Lab 03.3 | mục 22, 23.1 |
| 6 | Viết action bound/unbound + function, nghiệp vụ đặt ở entity, `.plsvc` mỏng | Lab 03.4 | mục 24, 25 |
| 7 | Trả kết quả bằng structure | Lab 03.5 | mục 23.3 |
| 8 | Lộ cột tùy biến qua `-Cust.projection` mà không sửa file Core | Lab 03.6 | mục 27.3 |
| 9 | Nhìn mã 400/401/403/404/412 là biết nguyên nhân | Lab 03.7 | mục 26.7 |

**Bài kiểm tra cuối DEV-03.** Dựa trên entity `EquipmentLoan` của bài kiểm tra DEV-02, thiết kế projection `EquipmentLoanHandling` gồm:
> - Entityset tất cả phiếu mượn, và một entityset chỉ phiếu đang `OnLoan`.
> - Không cho xóa qua API.
> - Lấy kèm thông tin thiết bị và người mượn bằng `$expand`.
> - Action bound `Approve` và `Return`; action unbound `BulkReturn(PersonId)`.
> - Function `GetOverdueCount` trả về số phiếu quá hạn.
>
> Viết ra các URL để gọi từng chức năng, và ghi rõ logic nào nằm ở entity, logic nào nằm ở `.plsvc`.

### DEV-04 — "Discover API và tích hợp hệ thống ngoài"

| # | Tiêu chí | Thực hành | 📖 Lý thuyết |
|---|---|---|---|
| 1 | Từ một màn hình, tìm ra projection, request mẫu và API class trong vòng 5 phút | Lab 04.1 | mục 29 |
| 2 | Chọn đúng loại projection để tích hợp (Premium/Integration) và giải thích lý do | Lab 04.1, 04.7 | mục 28.2 |
| 3 | Tải OpenAPI, import Postman; đọc `$metadata` lấy khóa, quan hệ, enum, tên action | Lab 04.2 | mục 30 |
| 4 | Tạo IAM client + service user + permission set đủ quyền tối thiểu; lấy token Client Credentials | Lab 04.3 | mục 31 |
| 5 | Viết client có cache token, phân trang, chống tạo trùng, `If-Match`, retry có backoff | Lab 04.4 | mục 33 |
| 6 | Đọc `error.code` và quyết định đúng có retry hay không | Lab 04.5 | mục 32, 33.1 |
| 7 | Log đủ thông tin (correlation id, status, thời gian) và không lộ secret/token | Lab 04.4 | mục 34.1 |
| 8 | Biết tìm log và lỗi phía IFS (debug console, Application Messages, pod log) | Lab 04.1, 04.6 | mục 34.2 |
| 9 | Viết được tài liệu thiết kế tích hợp đủ 10 câu của checklist | Lab 04.7 | mục 36 |

### DEV-05 — "Xây được page/client sử dụng projection"

| # | Tiêu chí | Thực hành | 📖 Lý thuyết |
|---|---|---|---|
| 1 | Nhìn một màn hình Core là chỉ ra được nó ghép từ khối nào, và tìm được khối đó trong `.client` | Lab 05.1 | mục 38, 46.3 |
| 2 | Tạo client có mục menu + trang danh sách, deploy và mở được bằng user có quyền | Lab 05.2 | mục 38–40 |
| 3 | Viết trang master–detail (selector + group + list con) và điều hướng từ danh sách | Lab 05.3 | mục 40.2, 41, 43.2 |
| 4 | Dùng `editable`/`visible`/`required`/`enabled`, LOV, `crudactions` | Lab 05.4 | mục 42, 45 |
| 5 | Giải thích vì sao điều kiện client không thay được rule ở entity | Lab 05.4, 05.5 | mục 37.1 |
| 6 | Viết command gọi action/function và điều hướng | Lab 05.5 | mục 43 |
| 7 | Làm dialog lấy dữ liệu từ người dùng rồi gọi action | Lab 05.6 | mục 44.1 |
| 8 | Thêm field vào màn hình Core bằng `-Cust.client`; so sánh với Page Designer | Lab 05.7 | mục 46.2, 37.2 |

**Bài kiểm tra cuối DEV-05.** Dựa trên projection `EquipmentLoanHandling` của bài kiểm tra DEV-03, xây client gồm:
> - Mục menu "Equipment loans".
> - Trang danh sách phiếu mượn, với một trang riêng chỉ chứa phiếu đang `OnLoan` và **không có nút thêm mới**.
> - Trang chi tiết: selector + group (LOV chọn thiết bị, LOV chọn người mượn) + list lịch sử.
> - Nút **Approve** chỉ bật khi `Requested`; nút **Return** chỉ bật khi `OnLoan`.
> - Dialog **Bulk return** hỏi người mượn, rồi gọi action `BulkReturn`.
>
> Ghi rõ: điều kiện nào chỉ là giao diện, điều kiện nào entity phải kiểm tra lại.

### DEV-06 — "Triển khai workflow liên quan validation/automation/API"

| # | Tiêu chí | Thực hành | 📖 Lý thuyết |
|---|---|---|---|
| 1 | Biết nơi quản lý, vẽ, gắn và theo dõi workflow | Lab 06.1 | mục 48, 56 |
| 2 | Chọn đúng **loại** (Validation / Enrichment / User Interaction) cho một yêu cầu | Lab 06.2–06.4 | mục 49 |
| 3 | Chọn đúng **trigger** (`DATA`/`CALL`/Event/Command) và **timing** (Before/After/Async), giải thích được hậu quả khi lỗi | Lab 06.2, 06.3 | mục 50 |
| 4 | Làm validation workflow chặn được cả màn hình lẫn API, message đa ngôn ngữ | Lab 06.2 | mục 53 |
| 5 | Gọi projection (IFS API task) và REST ra ngoài (REST task), xử lý mã lỗi bằng gateway | Lab 06.3 | mục 55 |
| 6 | Làm form hỏi người dùng qua command và biết giới hạn transaction của nó | Lab 06.4 | mục 54 |
| 7 | Quản lý version, deploy, quay lui; phân biệt "deploy" với "đang chạy" | Lab 06.5 | mục 56.1 |
| 8 | Chuyển workflow sang môi trường khác có checklist | Lab 06.6 | mục 56.5 |
| 9 | Quyết định được khi nào dùng workflow, khi nào viết code | Lab 06.2, 06.4 | mục 53.2, 57 |

**Bài kiểm tra cuối DEV-06.** Với hệ thống `EquipmentLoan` (bài kiểm tra DEV-02/03/05), thiết kế và làm ít nhất 2 trong 3 workflow:
> 1. **Validation:** không cho Approve phiếu mượn nếu người mượn đang có **hơn 3 phiếu `OnLoan`**.
> 2. **Process Enrichment:** khi phiếu chuyển sang `Returned` thì gửi thông tin sang hệ thống kho ngoài (REST), mà **không làm chậm** người dùng.
> 3. **User Interaction:** nút **Report damage** hỏi mức độ hư hỏng (Nhẹ/Nặng) và ghi chú, rồi cập nhật phiếu.
>
> Với mỗi workflow, ghi rõ: loại, trigger, timing, xử lý khi lỗi, và **lý do chọn workflow thay vì code** (hoặc ngược lại).

### DEV-07 — "Biết khi nào không nên customize"

| # | Tiêu chí | Thực hành | 📖 Lý thuyết |
|---|---|---|---|
| 1 | Phân biệt 3 loại tailoring: làm ở đâu, lưu ở đâu, đi môi trường bằng gì | Lab 07.1 | mục 58 |
| 2 | Xác định được mức tailoring của dự án và giải thích ảnh hưởng khi nâng cấp | Lab 07.1, 07.6 | mục 59, 64.1 |
| 3 | Kể được các công cụ configuration và việc mỗi công cụ làm được | Lab 07.3 | mục 60 |
| 4 | Dùng cây quyết định để chọn cách làm cho một yêu cầu bất kỳ, có lý do | Lab 07.2 | mục 61 |
| 5 | Giải thích vì sao customization không được phụ thuộc configuration | Lab 07.3, 07.4 | mục 62.1 |
| 6 | Nhận ra mẫu xấu: `@Overtake` thừa, Execute Online SQL, component final, Premium API, xóa file | Lab 07.4 | mục 62, 68.4 |
| 7 | Nhận ra yêu cầu rơi vào vùng discouraged và đề xuất hướng khác | Lab 07.2 | mục 63 |
| 8 | Viết được TDR mà senior duyệt không phải sửa nhiều | Lab 07.5 | mục 64.3 |

**Bài kiểm tra cuối DEV-07.** Hệ thống `EquipmentLoan` (bài kiểm tra DEV-02/03/05/06) có 6 yêu cầu mới. Viết TDR cho từng yêu cầu:
> 1. Thêm ô "Phòng ban" vào phiếu mượn, chỉ để hiển thị và lọc.
> 2. Không cho mượn thiết bị đắt tiền nếu chưa có trưởng phòng duyệt. Ngưỡng giá thay đổi theo quý.
> 3. Thiết bị quá hạn trả 7 ngày thì **mọi** cách tạo phiếu mượn mới cho người đó đều bị chặn, kể cả import từ file.
> 4. Gửi thông báo sang Microsoft Teams khi phiếu chuyển sang `OnLoan`.
> 5. App mobile cho nhân viên quét mã QR khi trả thiết bị.
> 6. Đổi cách tính lead time của nhà cung cấp khi mua thiết bị mới.
>
> Với mỗi yêu cầu: loại tailoring, công cụ, mức của hệ thống sau thay đổi, phụ thuộc, và việc phải kiểm tra lại sau mỗi SU/RU.

### DEV-08 — "Hiểu flow DEV → TEST → UAT → PROD và cách xử lý lỗi"

| # | Tiêu chí | Thực hành | 📖 Lý thuyết |
|---|---|---|---|
| 1 | Vẽ được Build Place / Use Place của dự án, kể được vai trò từng môi trường | Lab 08.1 | mục 65 |
| 2 | Kể đúng 10 bước từ topic branch tới PRD, giải thích Sanity Tag, `-PENDING`, `-OK` | Lab 08.2 | mục 66.1 |
| 3 | Giải thích version A.B.C, baseline delivery, luật cài tuần tự, không hạ cấp | Lab 08.2 | mục 66.2, 66.3 |
| 4 | Đưa được một bộ configuration qua repo tới môi trường khác; biết giới hạn của ACP | Lab 08.3 | mục 67 |
| 5 | Dùng DevTools: Page Info, Network, Trace, export log | Lab 08.4 | mục 69.1 |
| 6 | Thêm trace PL/SQL và debug từng dòng trên DEV | Lab 08.5 | mục 69.2–69.5 |
| 7 | Phân biệt soft error và hard error, đọc được call stack | Lab 08.4 | mục 69.4 |
| 8 | Xử lý sự cố theo quy trình; làm được corrective delivery | Lab 08.6 | mục 68, 70 |
| 9 | Biết gỡ customization bằng obsolete, không xóa file | Lab 08.6 | mục 68.4 |
| 10 | Kể các bước áp SU/RU và checklist sau nâng cấp | Lab 07.6 | mục 71 |

**Bài kiểm tra cuối DEV-08.** Với hệ thống `EquipmentLoan`:
> 1. Viết **kế hoạch phát hành** bản đầu tiên từ DEV tới PRD: phần code (entity, projection, client) và phần configuration (workflow, custom field). Ghi rõ thứ tự, môi trường, người duyệt, cái gì đi bằng delivery, cái gì đi bằng ACP, và checklist sau mỗi bước.
> 2. Một tuần sau go-live, người dùng báo "Approve phiếu mượn bị lỗi ORA-01476". Viết quy trình xử lý: thu thập gì, debug bằng công cụ nào, sửa ở đâu, đưa bản sửa lên PRD bằng cách nào khi master đang có tính năng dở dang.

---

## Nguồn

Nguồn lý thuyết đầy đủ ở cuối [IFS_Theory.md](IFS_Theory.md#nguồn). Dưới đây là các nguồn liên quan trực tiếp đến thao tác thực hành:

- [IFS Developer Portal — Developer Studio](https://developer.ifs.com/tools/devstudio)
- [Setup Databases (Developer Studio)](https://docs.ifs.com/techdocs/Foundation1/050_development/050_development_tools/002_developer_studio/020_project_setup/090_wizard/120_setup_databases.htm)
- [PL/SQL Unit Tests (pltst, mock)](https://ifstechdocs21r1.azurewebsites.net/Foundation1/050_development/050_development_tools/002_developer_studio/030_reference/330_pl_sql_tester/010_unit_tests.htm)
- [IFS Community — Create an entity and deploy it with error (.cre → .cdb)](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/create-an-entity-and-deploy-it-with-error-62638)
- [IFS Community — Developer Studio installation problem](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/developer-studio-installation-problem-20897)
- [IFS Community — Developer Studio với 22R2+ (Artifactory + solution repo)](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/ifs-developer-studio-connect-to-ifs-22r2-35953)
- [IFS Community — metadata not found (/main vs /int, AllProjections.svc, odata-debug)](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/metadata-not-found-955)
- [Model Syntax for Client](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/default.htm) · [Client keywords](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/default.htm)
- [Syrett — IFS Cloud Workflows (BPA): A Practical Guide](https://syrettconsultancy.com/blog/ifs-cloud-native-workflows-bpa) · [dsj23 — Send data to a REST API using IFS Workflow](https://dsj23.me/2024/02/23/send-data-to-a-rest-api-using-ifs-workflow/) · [dsj23 — Start workflow using REST API](https://dsj23.me/2024/09/04/start-ifs-cloud-workflow-using-rest-api/) · [dsj23 — Workflow example (command + REST + form)](https://dsj23.me/2025/07/22/ifs-cloud-workflow-example-checking-the-weather-forecast-%F0%9F%8C%A4%EF%B8%8F/)
- [Workato — IFS connector (tạo IAM client, realm)](https://docs.workato.com/connectors/ifs.html)
- [Novacura — Errors from IFS](https://docs.novacura.com/flow-ifs-cloud-development-guidelines/flow-development-with-odata/implementation/response-status-handling/errors-from-ifs) · [IFS debug console](https://docs.novacura.com/flow-ifs-cloud-development-guidelines/flow-development-with-odata/debugging-and-testing/aurena-debugging/ifs-debug-console)
- [IFS Community — REST API logs](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/rest-api-logs-39517)
- [Model Syntax for Projection](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/030_projection_source/default.htm)
- [IFS Cloud REST API: OData Projections (nguồn thứ cấp)](https://knowledgelib.io/business/erp-integration/ifs-rest-api/2026)
- [IFS Community — CDB files in 25R2](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/cdb-files-in-25r2-when-the-custom-is-not-opting-for-zero-down-time-67817)
- DEV-07: [Tailoring Overview (26r1)](https://docs.ifs.com/techdocs/26r1/040_tailoring/100_tailoring_overview/) · [Discouraged Customization Areas](https://docs.ifs.com/techdocs/26r1/040_tailoring/400_customization/040_discouraged_customization_areas/) · [ACP Known Limitations](https://docs.ifs.com/techdocs/26r1/040_tailoring/225_configuration/850_configuration_lifecycle_management/070_known_limitations/)
- DEV-08: [Working with environments](https://docs.ifs.com/techdocs/ale/en/020_build_studio/050_working_with_environments/) · [Corrective deliveries](https://docs.ifs.com/techdocs/ale/en/020_build_studio/040_build_place_deliveries/010_ordering-deliveries/020_corrective_deliveries/) · [Configuration management](https://docs.ifs.com/techdocs/ale/en/020_build_studio/035_configuration_management/) · [IFS Cloud Web debugging](https://docs.ifs.com/techdocs/26r1/060_development/022_user_interface/030_aurena_dev/100_how_to_develop_aurena_pages/050_debugging/) · [Server Trace](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/110_tracing-and-diagnostics/010_server_trace/) · [SQL Trace](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/110_tracing-and-diagnostics/030_sql_trace/)
