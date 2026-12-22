# DEV-01 — Ghi chú học: Developer Studio & Architecture (IFS Cloud)

> Tài liệu học đi kèm [DEV-01_Developer_Studio_Architecture.md](DEV-01_Developer_Studio_Architecture.md) (file đó là danh sách link, file này là nội dung để học). Phần thực hành để đạt năng lực: [IFS_Practice.md](IFS_Practice.md).
>
> **Mục tiêu:** Setup được môi trường phát triển và hiểu kiến trúc phát triển IFS Cloud.
>
> **Độ tin cậy của nội dung** — mỗi đoạn được đánh dấu:
> - 📘 **Có nguồn**: lấy từ IFS Developer Studio Reference (developer.ifs.com), tài liệu kiến trúc IFS hoặc IFS Community, có link ở cuối file.
> - 🧠 **Kiến thức chung**: cách IFS Cloud thường vận hành, chưa đối chiếu được với trang 26r1 (docs.ifs.com chặn truy cập tự động). **Hãy kiểm tra lại với link gốc** khi đọc.

---

## Mục lục

0. [Bức tranh tổng thể](#0-bức-tranh-tổng-thể-đọc-trước)
1. [Developer Studio](#1-developer-studio)
2. [Project types](#2-project-types--setup-môi-trường)
3. [Base Server (business logic)](#3-base-server--business-logic-development)
4. [Layered architecture](#4-layered-architecture)
5. [Source control (Git)](#5-source-control-git--build-place)
6. [Quality gates](#6-quality-gates)
7. [Bảng thuật ngữ](#7-bảng-thuật-ngữ)
8. [Đối chiếu với stack .NET/Angular](#8-đối-chiếu-với-stack-netangular-đang-dùng)
9. [Câu hỏi tự kiểm tra](#9-câu-hỏi-tự-kiểm-tra)

---

## 0. Bức tranh tổng thể (đọc trước)

Đặc điểm lớn nhất của IFS Cloud là **phát triển dựa trên model (model-driven)**. Developer không viết tay toàn bộ code mà:

1. Viết **model file** (`.entity`, `.projection`, `.client`, `.fragment`…) để mô tả dữ liệu, API và UI.
2. Developer Studio **sinh code (generate)** từ model: bảng, view, package PL/SQL, metadata cho OData và giao diện web.
3. Developer **chỉ viết tay phần nghiệp vụ** trong file PL/SQL (`.plsql`, `.plsvc`).
4. Mọi tùy biến của khách hàng nằm ở **layer riêng (Cust)**, không sửa code Core → khi IFS ra bản cập nhật, phần tùy biến vẫn còn.
5. Code được quản lý bằng **Git trên Azure DevOps (Build Place)**, phải qua **Static Code Analysis** trước khi deploy.

```
 Model (.entity/.projection/.client)  ──generate──►  Table/View/Package/OData metadata
            +                                                │
 Code tay (.plsql/.plsvc) ────────────deploy─────────────────┘──► Database (Oracle) + Middle tier
            │
            └── nằm trong layer Core hoặc Cust  ──►  Git (Build Place)  ──►  Quality gate  ──►  Delivery
```

---

## 1. Developer Studio

### 1.1 Developer Studio là gì 📘
- Là **IDE chính** để phát triển IFS: tầng storage (database), tầng middle tier (business logic, projection) và **Web Client**, kể cả phần tích hợp (IFS Connect).
- Cung cấp "một môi trường thống nhất cho phát triển server-side theo hướng model".
- Tải từ **IFS Developer Portal** (developer.ifs.com). Phiên bản Developer Studio cần khớp với bản IFS Cloud đang dùng (ví dụ 26r1).

### 1.2 Các loại file trong Developer Studio 📘🧠

| Loại file | Nằm ở tầng | Vai trò | Sinh ra gì |
|---|---|---|---|
| `.entity` | Storage + Business logic | Mô tả **entity**: thuộc tính, khóa, quan hệ, state machine | Bảng, view cơ sở, package `<Entity>_API` với các method CRUD chuẩn |
| `.storage` | Storage | Định nghĩa thêm cho bảng: index, sequence, bảng phụ | DDL |
| `.views` | Storage | Định nghĩa thêm các view ngoài view mặc định | View |
| `.plsql` | Business logic | **Code nghiệp vụ viết tay** của entity/utility (PL/SQL) | Được gộp vào package `<Entity>_API` |
| `.projection` | Services layer | Định nghĩa **API (OData)**: entityset, query, action, function | Metadata OData + package `<Projection>_SVC` |
| `.plsvc` | Services layer | Code PL/SQL viết tay cho action/function của projection | Gộp vào package `_SVC` |
| `.client` | Presentation | Định nghĩa **giao diện web**: page, list, group, command, lov | Metadata cho IFS Cloud Web |
| `.fragment` | Projection + Client | **Đoạn dùng lại** gồm cả phần projection lẫn phần client (ví dụ một LOV, một dialog) | Được include vào nhiều projection/client |

> 🧠 Cách nhớ: **entity = dữ liệu**, **projection = API**, **client = màn hình**, **plsql/plsvc = code tay**, **fragment = component dùng chung**.

### 1.3 Quick Guide — luồng làm việc cơ bản 🧠
(Trang Quick Guide nằm ở `027_base_server_dev/001_quick_guide/`, không phải trang Project Setup.)

1. Mở Developer Studio → tạo/mở project (mục 2).
2. Trong cửa sổ **Projects**, mỗi **component** (ví dụ `ORDER`, `INVENT`) là một node; model file tạo bên trong component.
3. Tạo/sửa model → **Generate** để sinh code.
4. Viết logic trong `.plsql`/`.plsvc`.
5. **Deploy** lên database của môi trường dev (chuột phải file/component → Deploy).
6. Chạy **Model Compliance Test** và **Static Code Analysis** từ **menu chuột phải của project** (mục 6).
7. Commit/push lên Git (mục 5).

### 1.4 Ghi nhớ
- Developer Studio **chỉ dùng cho development**. Tùy biến nhẹ (thêm field, sửa page) có thể làm bằng **Configuration** (Page Designer, Custom Attributes/Entities) ngay trên ứng dụng, không cần code. IFS khuyến khích **ưu tiên Configuration trước Customization**.

---

## 2. Project types & setup môi trường

### 2.1 Các loại project 🧠

| Project type | Ai dùng | Code nằm ở layer | Ghi chú |
|---|---|---|---|
| **R&D Core** | IFS R&D | Core | Phát triển sản phẩm chuẩn |
| **R&D Extension** | IFS R&D / đối tác chính thức | Layer mở rộng của R&D | Mở rộng chính thức cho sản phẩm |
| **Local Extension** | Đối tác / bản địa hóa | Layer extension cục bộ | Ví dụ: tính năng riêng theo quốc gia |
| **Customization** | Đội triển khai/khách hàng | **Cust** | Loại dự án thường gặp nhất khi làm cho khách hàng |

> ⚠️ Khi đọc trang Project Setup, đối chiếu lại tên layer chính xác của từng loại. Nếu làm dự án triển khai cho khách hàng thì gần như chắc chắn là **Customization**.

### 2.2 Technologies khi tạo project 🧠
Wizard cho chọn các công nghệ (có thể chọn nhiều):
- **Database**: entity, storage, views, plsql
- **Services Layer**: projection, plsvc
- **Web Client**: client, fragment

### 2.3 Wizard tạo project — các bước điển hình 🧠
1. File → New Project → chọn **project type**.
2. Chọn **technologies**.
3. Trỏ tới **thư mục source** (thường là bản clone của repo Customer Solution, mục 5) và các thư mục tham chiếu Core.
4. Khai báo **kết nối database** của môi trường dev để deploy.
5. Chọn **component** sẽ làm việc.

**Setup from CIF/CIFX**: tạo project tự động từ một file cấu hình (thay vì đi qua từng bước wizard), giúp cả đội có cùng cấu hình. **Try Sample Project**: project mẫu để làm quen, nên làm trước khi đụng code thật.

---

## 3. Base Server — Business logic development

"Base Server" là phần **business logic chạy trong database (PL/SQL)**, cùng với projection ở tầng dịch vụ.

### 3.1 Entity và package sinh ra 🧠
Từ `CustomerOrder.entity`, hệ thống sinh package `Customer_Order_API` gồm:
- Method **public** (không hậu tố, ví dụ `Get`, `Exist`, `Get_<Attribute>`): gọi được từ package khác.
- Method **protected** (hậu tố `_`, một gạch).
- Method **private** (hậu tố `__`, ví dụ `New__`, `Modify__`, `Remove__`): dành cho framework/client gọi. 📘 Static Code Analyzer báo lỗi nếu **package khác** gọi method `__`.
- Method **implementation** (hậu tố `___`, ví dụ `Check_Insert___`, `Insert___`, `Update___`, `Delete___`): chỉ dùng bên trong package body, **là điểm thường dùng để @Override** khi muốn chèn logic kiểm tra hoặc xử lý.

### 3.2 Projection 📘
- Projection định nghĩa **entityset, query, action, function**; logic tùy biến của action/function viết trong `.plsvc`.
- Client gọi server **qua OData** thông qua projection, không truy cập thẳng bảng.
- Projection cũng là **đơn vị phân quyền**: Permission Set cấp quyền theo projection.

### 3.3 Annotation trong PL/SQL 📘
Annotation đặt ngay trên method để điều khiển cách code được sinh/kiểm tra:

| Nhóm | Annotation |
|---|---|
| **LayerControl** | `@Final`, `@Override`, `@Overtake`, `$SEARCH` |
| **Security** | `@SecurityCheck`, `@SecurityCheckIfNotNull`, `@UncheckedAccess`, `@ReadOnlyAccess`, `@ServerOnlyAccess`, `@ApproveDynamicStatement`, `@ProjectAccessCheck`, `@ProjectAccessFilter`, `@RmcomAccessCheck` |
| **UsageControl** | `@Deprecated`, `@DynamicComponentDependency`, `@DynamicDependency`, `@ApproveGlobalVariable`, `@ApproveTransactionStatement`, `@AllowTableOrViewAccess`, `@IgnoreTableOrViewAccess`, `@IgnoreCursorWhereClause`, `@IgnoreMissingMethodDef`, `@IgnoreMissingSysInit`, `@ExcludeValidityViewComment`, `@UpdateAnalyzer` |

Cần nhớ trước:
- `@Override` / `@Overtake`: xem mục 4B.2.
- `@DynamicComponentDependency <COMP>`: code gọi sang component có thể **không được cài** → chỉ chạy khi component đó active.
- `@ApproveDynamicStatement`: bắt buộc khi dùng SQL động (`EXECUTE IMMEDIATE`), nếu không Static Code Analyzer sẽ báo lỗi bảo mật.
- `@UncheckedAccess`: method không cần kiểm tra quyền, thường dùng cho method chỉ đọc kiểu `Get_...`.

---

## 4. Layered architecture

Phần này có **hai nghĩa khác nhau**, đừng nhầm:
- **4A. Kiến trúc hệ thống**: các tier/tầng mà hệ thống chạy trên đó.
- **4B. Code layers**: các lớp code chồng lên nhau (Core → Cust) để tùy biến mà không sửa code gốc.

### 4A.1 Các tier logic 📘
Kiến trúc IFS là **kiến trúc nhiều tầng, phân lớp**:

| Tier | Nội dung | Ở IFS Cloud 🧠 |
|---|---|---|
| **Presentation** | Tương tác với người dùng, thiết bị, ứng dụng client | IFS Cloud Web (`.client`), mobile app, hệ thống tích hợp |
| **Business Logic**: là "trái tim" của ứng dụng, chia 2 sub-tier | **Application Core**: logic ở mức business object/activity, hướng đối tượng, hiệu năng cao | Package `_API` (entity/utility) — `.entity` + `.plsql` |
| | **Composite Services**: interface hướng dịch vụ, API cho tích hợp, client và logic mức quy trình | Projection (`.projection` + `.plsvc`), phát hành qua OData |
| **Storage** | Lưu trữ dữ liệu chuẩn hóa, mô hình quan hệ | Oracle Database (bảng, view) |

**Hai nguyên tắc quan trọng** 📘:
1. Presentation **chỉ truy cập business logic qua access provider** (ở IFS Cloud là OData/projection).
2. Database được cấu hình để **không ai đọc/sửa dữ liệu trừ khi đi qua business logic** → chặn "back-door modification" và bảo đảm toàn vẹn dữ liệu. Vì vậy **không bao giờ** `INSERT/UPDATE` thẳng vào bảng từ code khác; phải gọi `<Entity>_API`.

### 4A.2 Physical architecture 🧠
- **Database tier**: Oracle Database, chứa dữ liệu **và** toàn bộ business logic PL/SQL.
- **Middle tier**: các container chạy trên **Kubernetes**, gồm OData provider, IAM (đăng nhập/OAuth2), IFS Connect (tích hợp), reporting, web client…
- **Client tier**: trình duyệt (IFS Cloud Web), mobile app.

### 4A.3 Components 🧠
- Ứng dụng chia thành **component** (module), ví dụ `FNDBAS` (framework), `ACCRUL` (kế toán), `ORDER`, `INVENT`, `PURCH`.
- Mỗi component có entity, projection, client riêng. Gọi chéo sang component **có thể không được cài** thì phải dùng `@DynamicComponentDependency`.

### 4B.1 Code layers là gì 🧠
- Một đối tượng (entity, package, projection, client) có thể được định nghĩa ở **nhiều layer chồng lên nhau**. Layer trên **mở rộng/ghi đè** layer dưới.
- Thứ tự layer khai báo trong **`Layers.ini`**. Thường gặp: `Core` (dưới cùng, của IFS) → … → `Cust` (trên cùng, của khách hàng).
- Khi generate, Developer Studio **gộp (merge)** các layer theo thứ tự thành một package/metadata hoàn chỉnh.
- File ở layer Cust có hậu tố layer, ví dụ: `CustomerOrder.entity` (Core) và `CustomerOrder-Cust.entity` (Cust), `CustomerOrder.plsql` và `CustomerOrder-Cust.plsql`.

**Lợi ích:** khi IFS phát hành Service Update, file Core được thay mới; file `-Cust` giữ nguyên rồi được merge lại → tùy biến không bị mất, và vẫn nhận được bản sửa lỗi của Core.

### 4B.2 Developing in Code Layers — @Override vs @Overtake 📘

| | `@Override` | `@Overtake` |
|---|---|---|
| Ý nghĩa | **Mở rộng** method ở layer dưới | **Thay thế hoàn toàn** method ở layer dưới |
| `super(...)` | **Bắt buộc** gọi `super(...)`, được dịch thành lời gọi tới layer ngay bên dưới | **Không** gọi `super(...)` (nếu copy nguyên `super(...)` vào sẽ **lỗi khi deploy**) |
| Thêm logic | Trước và/hoặc sau `super` | Viết lại toàn bộ thân method |
| Khi Core sửa lỗi | **Tự nhận** bản sửa lỗi | **Không nhận**: bản sửa lỗi bị bỏ qua |
| Khuyến nghị | ✅ Dùng mặc định | ⛔ **Tránh**. Static analysis xếp **major severity**; với code R&D chỉ được dùng khi nằm trong white-list |

Ví dụ `@Override` (🧠 minh họa):

```sql
-- CustomerOrder-Cust.plsql
@Override
PROCEDURE Check_Insert___ (
   newrec_ IN OUT customer_order_tab%ROWTYPE,
   indrec_ IN OUT Indicator_Rec,
   attr_   IN OUT VARCHAR2 )
IS
BEGIN
   -- logic chạy TRƯỚC Core
   IF newrec_.customer_no IS NULL THEN
      Error_SYS.Record_General(lu_name_, 'CUSTNOREQ: Customer is required.');
   END IF;
   super(newrec_, indrec_, attr_);   -- gọi layer bên dưới (Core)
   -- logic chạy SAU Core
END Check_Insert___;
```

Quy tắc chữ ký method 📘:
- **Không được đổi** signature của method khi override/overtake.
- **Được thêm tham số mới**, nhưng phải **đặt cuối** và **có `DEFAULT`**, để code Core đang gọi với bộ tham số cũ vẫn chạy.

Thứ tự lựa chọn khi cần đổi hành vi:
1. Làm được bằng **Configuration** không? → làm bằng Configuration.
2. Chỉ cần thêm logic trước/sau? → `@Override` + `super`.
3. Bắt buộc sửa logic **bên trong** method? → `@Overtake` (có thể dùng `$SEARCH` để chỉ thay một đoạn thay vì chép cả method, 🧠 nên kiểm tra cú pháp trong reference). Ghi rõ lý do và chấp nhận sẽ phải rà lại sau mỗi lần update.
- `@Final`: đánh dấu method **không cho** layer trên override.

---

## 5. Source control (Git) & Build Place

### 5.1 Build Place 📘
- **Build Place** là "workspace để cấu hình toàn bộ code customization ở một chỗ".
- Gồm **2 repo Git trên Azure DevOps**:

| Repo | Nội dung | Có sửa không |
|---|---|---|
| **Customer Baseline** | Code chuẩn của IFS theo đúng phiên bản/Service Update đang dùng | Chỉ để tham chiếu |
| **Customer Solution** | Code tùy biến của khách hàng (layer Cust…) và những cấu hình không làm được trong ứng dụng | **Đây là nơi làm việc** |

- Build Place cũng dùng để **tạo môi trường dev/test** và tham gia quy trình áp dụng **Service Update / Release Update**.

### 5.2 Git workflow 📘🧠
- Mỗi developer làm việc trên **topic branch** riêng; nên **push/pull thường xuyên** để không lệch xa code của người khác (📘 khuyến nghị trên IFS Community).
- Quy ước tên branch (theo tài liệu 21r2 mà file gốc đã ghi):
  ```
  topic/<user-id>/M-<issue-id>-<description>
  ví dụ: topic/nmin/M-1234-add-credit-check-on-order
  ```
- Luồng điển hình 🧠:
  1. Tạo topic branch từ branch chính.
  2. Code trong Developer Studio → deploy lên môi trường dev → tự test.
  3. Chạy Static Code Analysis / MCT (mục 6).
  4. Commit (message có mã issue) → push → **Pull Request** vào branch chính.
  5. Pipeline build → tạo **delivery** → cài lên môi trường test → production (Use Place).
- **Environment từ topic branch** (tài liệu 22r2): có thể dựng một môi trường riêng từ topic branch để test độc lập trước khi merge.

---

## 6. Quality gates

### 6.1 Static Code Analyzer 📘
- Kết quả hiển thị **ngay trong editor dưới dạng hint**, và có thể chạy **thành job riêng từ node project** (chuột phải project).
- **Nhóm rule cho PL/SQL**: Performance, Security, Installability, Maintainability, Functionality (khoảng 60 rule). Ví dụ:
  - Performance: câu SQL có gọi hàm PL/SQL bên trong
  - Security: SQL động phải có `@ApproveDynamicStatement`; hạn chế `General_SYS.Init_Method`
  - Maintainability: chuẩn đặt tên, độ dài method, code trùng lặp
  - Functionality: so sánh với `NULL` sai cách (`= NULL`), annotation deprecated, chuẩn translation
- **Nhóm rule cho client/fragment**: Performance (ví dụ gọi server nhiều lần liên tiếp), Maintainability (fragment trùng, tham số không dùng, property deprecated), Functionality (ví dụ `Record` là từ khóa dành riêng, timezone chỉ dùng cho kiểu Timestamp), Usability.

### 6.2 Mức priority (theo file gốc, nguồn 26r1)

| Priority | Mức | Tác động |
|---|---|---|
| 1–2 | **Error** | **Chặn generate/deploy code**, bắt buộc sửa |
| 3–4 | Warning | Nên sửa |
| 5 | Info | Tham khảo |

### 6.3 Model Compliance Test (MCT)
- Chạy từ **menu chuột phải của project** (Quick Guide).
- 🧠 Kiểm tra **model** (entity/projection/client) có tuân thủ chuẩn kiến trúc và quy tắc đặt tên hay không, còn Static Code Analyzer kiểm tra **code**.

### 6.4 Tóm tắt
Trước khi commit/push: **Static Code Analysis không còn Error (P1–2)** + **MCT pass** + đã deploy và test trên môi trường dev.

---

## 7. Bảng thuật ngữ

| Thuật ngữ | Nghĩa ngắn |
|---|---|
| Component | Module chức năng (ORDER, INVENT…) |
| Entity / LU (Logical Unit) | Đối tượng nghiệp vụ, có bảng và package `_API` |
| Utility | Package chỉ chứa logic, không có bảng riêng |
| Projection | API OData cho client/tích hợp, đồng thời là đơn vị phân quyền |
| Client | Model giao diện web |
| Fragment | Mảnh projection + client dùng lại |
| plsvc | Code PL/SQL cho projection |
| Layer (Core/Cust) | Lớp code chồng nhau để tùy biến không sửa gốc |
| `Layers.ini` | File khai báo thứ tự các layer |
| @Override / @Overtake | Mở rộng / thay thế method của layer dưới |
| Build Place | Workspace Azure DevOps chứa repo Baseline + Solution |
| Customer Solution repo | Repo chứa code tùy biến của khách hàng |
| Topic branch | Branch làm việc của từng developer/issue |
| Static Code Analyzer | Quality gate kiểm tra code (P1–2 chặn deploy) |
| MCT | Model Compliance Test, kiểm tra model |
| Configuration vs Customization | Tùy biến trên ứng dụng (không code) vs viết code ở Developer Studio |

---

## 8. Đối chiếu với stack .NET/Angular đang dùng

Bảng này giúp gắn khái niệm IFS vào thứ đã quen (dự án BSNIPA01). Chỉ là **phép so sánh để dễ nhớ**, không tương đương 1-1.

| IFS Cloud | Tương tự ở .NET/Angular |
|---|---|
| `.entity` → bảng + `_API` package | EF entity + migration + repository/domain service |
| `.plsql` (Check_Insert___ …) | Validation/business logic trong service |
| `.projection` + `.plsvc` | Controller + DTO + application service |
| OData qua projection | REST API (Swagger) |
| `.client` | Angular component/page |
| `.fragment` | Shared Angular component + API dùng chung |
| Layer Cust + `@Override` | Kế thừa class và gọi `base.Method()` |
| `@Overtake` | Viết lại hẳn method, không gọi `base` |
| Static Code Analyzer (P1–2 chặn) | Analyzer/SonarQube với quality gate chặn build |
| Build Place + topic branch + PR | GitLab/Azure repo + feature branch + MR/PR |

---

## 9. Câu hỏi tự kiểm tra

1. Vì sao IFS gọi là "model-driven"? Kể 3 thứ được **sinh ra** từ một file `.entity`.
2. Phân biệt `.projection` và `.plsvc`; `.entity` và `.plsql`.
3. Nêu 3 tier và 2 sub-tier của business logic. Projection thuộc sub-tier nào?
4. Vì sao không được `UPDATE` thẳng vào bảng `*_TAB` từ code khác?
5. File `CustomerOrder-Cust.plsql` khác gì `CustomerOrder.plsql`? Khi IFS ra Service Update thì file nào bị thay?
6. Khi nào dùng `@Override`, khi nào buộc phải dùng `@Overtake`? Rủi ro của `@Overtake`?
7. Muốn thêm một tham số cho method khi override thì phải tuân theo quy tắc gì?
8. Repo Customer Baseline và Customer Solution khác nhau thế nào? Code của mình commit vào đâu?
9. Đặt tên branch cho issue 5678 "fix tax rounding" theo chuẩn.
10. Lỗi Static Code Analysis priority 2 có deploy được không? Còn priority 4?
11. Code có `EXECUTE IMMEDIATE` cần annotation gì để không bị báo lỗi bảo mật?
12. Trước khi tạo PR cần pass những gì?

<details>
<summary>Gợi ý đáp án</summary>

1. Developer viết model, code được sinh tự động → bảng, view, package `<Entity>_API` (CRUD).
2. projection = khai báo API, plsvc = code PL/SQL cho action/function của API; entity = khai báo dữ liệu, plsql = code nghiệp vụ.
3. Presentation / Business Logic (Application Core + Composite Services) / Storage. Projection thuộc Composite Services.
4. Database chỉ cho truy cập dữ liệu qua business logic; ghi thẳng sẽ bỏ qua validation, gây sai dữ liệu.
5. `-Cust` là layer tùy biến, được merge lên trên Core. Service Update thay file Core, file Cust giữ nguyên.
6. Override khi chỉ thêm logic trước/sau `super`; Overtake khi phải sửa logic bên trong. Overtake làm mất các bản sửa lỗi của Core và khó nâng cấp.
7. Đặt tham số mới ở cuối và có `DEFAULT`; không đổi các tham số hiện có.
8. Baseline = code chuẩn IFS để tham chiếu; Solution = code tùy biến, commit vào Solution.
9. `topic/<user-id>/M-5678-fix-tax-rounding`
10. P2 = Error → bị chặn. P4 = Warning → vẫn deploy được nhưng nên sửa.
11. `@ApproveDynamicStatement`.
12. Không còn lỗi P1–2, MCT pass, đã deploy và test trên môi trường dev.
</details>

---

## Nguồn đã dùng

- [@Override annotation — IFS Developer Studio Reference](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/700_annotations/100_override.htm)
- [PL/SQL annotations list](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/700_annotations/default.htm)
- [Method overtakes should be avoided](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/200_hints/100_overtake.htm)
- [Static code analysis for PL/SQL files](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/600_hints/default.htm)
- [Static code analysis for client files](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/200_hints/default.htm)
- [IFS Applications Architecture (tiers)](http://wssifshelp.sol.wilhelmsen.com/ifsdoc/f1doc/Foundation1/010_overview/100_architecture/) — tài liệu đời Foundation1, nguyên tắc tier vẫn áp dụng
- [IFS Community — overtake in Cust layer / super call error](https://community.ifs.com/service-touch-apps-mwo-mro-43/error-invalid-super-call-incorrect-arguments-specified-error-when-overtaking-offline-core-procedure-in-cust-layer-68933)
- [About Build Place (26r1)](https://docs.ifs.com/ifsclouddocs/26r1/LifecycleExperience/AboutBuildPlace.htm)
- [IFS Community — Build Place repository](https://community.ifs.com/ifs-cloud-new-customers-365/ifs-cloud-build-place-repository-58599), [Parallel developments](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/parallel-developments-in-ifs-cloud-16413)
- Các link 26r1 trong [DEV-01_Developer_Studio_Architecture.md](DEV-01_Developer_Studio_Architecture.md): **cần mở bằng trình duyệt** (có bước xác minh) để đối chiếu các phần 🧠.
