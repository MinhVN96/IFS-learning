# IFS Cloud — Lý thuyết phát triển

> **File lý thuyết duy nhất**, gộp từ:
> - [DEV-01_Study_Notes.md](DEV-01_Study_Notes.md)
> - [DEV-02_Study_Notes.md](DEV-02_Study_Notes.md)
> - Phần lý thuyết của hướng dẫn thực hành trước đây (DEV-01-02_Hands_On_Guide.md)
>
> Phần thực hành (setup môi trường, lab theo từng mục lý thuyết, xử lý sự cố, tự đánh giá) xem tại **[IFS_Practice.md](IFS_Practice.md)**.
>
> | Module (Excel) | Năng lực cần đạt | Kiến thức/Kỹ năng | Phần |
> |---|---|---|---|
> | DEV-01 Developer Studio & Architecture | Setup được development environment và hiểu kiến trúc phát triển IFS | Developer Studio; project types; Base Server; layered architecture; source control; quality gates | I |
> | DEV-02 Entity & Business Logic | Thiết kế được business object và logic cơ bản | Entity; Attribute; Reference; Enumeration; State; CRUD; business rules | II |
> | DEV-03 Projection & OData | Expose và thao tác business capability qua projection/API | Projection; EntitySet; Function; Action; OData; REST; CRUD | III |
> | DEV-04 API Explorer & Integration | Discover API và tích hợp hệ thống ngoài | API Explorer; metadata; OpenAPI/OData; auth; errors; retry; logging | IV |
> | DEV-05 IFS Cloud Web Development | Xây được page/client sử dụng projection | Client; Page; List; Detail; Selector; Command; Dialog; CRUD | V |
> | DEV-06 Workflow Development | Triển khai workflow liên quan validation/automation/API | BPMN; validation workflow; user interaction; REST/projection operation | VI |
> | DEV-07 Tailoring Decision | Biết khi nào không nên customize | Standard vs Configuration vs Workflow vs External Extension vs Customization; upgrade-safe design | VII |
> | DEV-08 Build / Deploy / Debug | Hiểu flow DEV → TEST → UAT → PROD và cách xử lý lỗi | Build; deployment; configuration/deployment package; logs; debugging; rollback; upgrade consideration | VIII |
>
> **Độ tin cậy** — mỗi đoạn được đánh dấu:
> - 📘 **Có nguồn**: IFS Developer Studio Reference (developer.ifs.com), tài liệu IFS hoặc IFS Community. Link ở cuối file.
> - 🧠 **Kiến thức chung**: cách IFS thường vận hành, chưa đối chiếu được với trang 26r1 (docs.ifs.com bắt xác minh CAPTCHA). **Đối chiếu lại** với code hoặc tài liệu thật.
> - ⚠️ Điểm dễ sai.
>
> **Cách đọc cho dễ hiểu:** mỗi mục lớn đều mở đầu bằng một ô **💡 Nói đơn giản**, giải thích bằng lời thường kèm ví dụ so sánh với .NET/Angular.
> - **Đầu mỗi Phần** có một đoạn **📖 Tóm tắt cả phần bằng một câu chuyện**. Đọc đoạn đó trước để biết cả phần đang giải quyết bài toán gì.
> - **Lần đọc đầu:** chỉ đọc các ô 💡 của cả phần để nắm bức tranh chung.
> - **Lần đọc sau:** mới đọc phần chi tiết bên dưới mỗi ô.
> - Gặp từ lạ thì tra **[Bảng thuật ngữ](#72-bảng-thuật-ngữ)**.

---

## Mục lục

**Phần I — Nền tảng & kiến trúc (DEV-01)**
1. [Bức tranh tổng thể](#1-bức-tranh-tổng-thể)
2. [Kiến trúc hệ thống](#2-kiến-trúc-hệ-thống)
3. [Developer Studio và các loại file](#3-developer-studio-và-các-loại-file)
4. [Project types và setup](#4-project-types-và-setup)
5. [Code layers: Core / Cust, @Override / @Overtake](#5-code-layers-core--cust-override--overtake)
6. [Luồng Generate → Deploy](#6-luồng-generate--deploy)
7. [Thay đổi cấu trúc DB: .cre / .cdb / .ddlsource](#7-thay-đổi-cấu-trúc-db-cre--cdb--ddlsource)
8. [Source control và Build Place](#8-source-control-và-build-place)
9. [Quality gates](#9-quality-gates)

**Phần II — Entity & Business Logic (DEV-02)**

10. [Business object gồm những gì](#10-business-object-gồm-những-gì)
11. [Entity](#11-entity)
12. [Attribute](#12-attribute)
13. [Reference / Association](#13-reference--association)
14. [Enumeration](#14-enumeration)
15. [State machine](#15-state-machine)
16. [CRUD: code sinh ra và luồng xử lý](#16-crud-code-sinh-ra-và-luồng-xử-lý)
17. [Business rules: viết ở đâu, viết thế nào](#17-business-rules-viết-ở-đâu-viết-thế-nào)
18. [Chuẩn code PL/SQL và annotation](#18-chuẩn-code-plsql-và-annotation)
19. [Utility và Dbchange](#19-utility-và-dbchange)

**Phần III — Projection & OData (DEV-03)**

20. [Projection là gì](#20-projection-là-gì)
21. [Cấu trúc file `.projection`](#21-cấu-trúc-file-projection)
22. [EntitySet và entity trong projection](#22-entityset-và-entity-trong-projection)
23. [Query, Virtual và Structure](#23-query-virtual-và-structure)
24. [Action và Function](#24-action-và-function)
25. [Viết code trong `.plsvc`](#25-viết-code-trong-plsvc)
26. [OData: gọi projection qua REST API](#26-odata-gọi-projection-qua-rest-api)
27. [Bảo mật, phân loại và tùy biến projection](#27-bảo-mật-phân-loại-và-tùy-biến-projection)

**Phần IV — API Explorer & Integration (DEV-04)**

28. [Tích hợp với IFS: bức tranh chung](#28-tích-hợp-với-ifs-bức-tranh-chung)
29. [API Explorer: "danh bạ" API của IFS](#29-api-explorer-danh-bạ-api-của-ifs)
30. [Metadata và OpenAPI](#30-metadata-và-openapi)
31. [Xác thực cho hệ thống ngoài: IAM client và service user](#31-xác-thực-cho-hệ-thống-ngoài-iam-client-và-service-user)
32. [Đọc hiểu lỗi trả về](#32-đọc-hiểu-lỗi-trả-về)
33. [Retry: thử lại thế nào cho an toàn](#33-retry-thử-lại-thế-nào-cho-an-toàn)
34. [Logging và theo dõi](#34-logging-và-theo-dõi)
35. [Chiều ra: IFS gọi hệ thống ngoài](#35-chiều-ra-ifs-gọi-hệ-thống-ngoài)
36. [Checklist thiết kế một tích hợp](#36-checklist-thiết-kế-một-tích-hợp)

**Phần V — IFS Cloud Web Development (DEV-05)**

37. [Client là gì](#37-client-là-gì)
38. [Cấu trúc file `.client`](#38-cấu-trúc-file-client)
39. [Navigator: mục menu](#39-navigator-mục-menu)
40. [Page](#40-page)
41. [List, Group và Selector](#41-list-group-và-selector)
42. [Điều kiện động và LOV](#42-điều-kiện-động-và-lov)
43. [Command: nút bấm](#43-command-nút-bấm)
44. [Dialog và Assistant](#44-dialog-và-assistant)
45. [CRUD trên màn hình](#45-crud-trên-màn-hình)
46. [Fragment và tùy biến màn hình có sẵn](#46-fragment-và-tùy-biến-màn-hình-có-sẵn)
47. [Tóm tắt: từ projection đến màn hình](#47-tóm-tắt-từ-projection-đến-màn-hình-dùng-được)

**Phần VI — Workflow Development (DEV-06)**

48. [Workflow là gì](#48-workflow-là-gì)
49. [Ba loại workflow](#49-ba-loại-workflow)
50. [Gắn workflow vào đâu và lúc nào](#50-gắn-workflow-vào-đâu-và-lúc-nào-trigger-và-timing)
51. [Các "viên gạch" để vẽ workflow](#51-các-viên-gạch-để-vẽ-workflow)
52. [Biến, biểu thức và script](#52-biến-biểu-thức-và-script)
53. [Validation workflow](#53-validation-workflow)
54. [User Interaction: hỏi người dùng bằng form](#54-user-interaction-hỏi-người-dùng-bằng-form)
55. [Gọi API trong workflow](#55-gọi-api-trong-workflow)
56. [Vòng đời: version, deploy, quyền, theo dõi, chuyển môi trường](#56-vòng-đời-version-deploy-quyền-theo-dõi-chuyển-môi-trường)
57. [Khi nào dùng workflow, khi nào viết code](#57-khi-nào-dùng-workflow-khi-nào-viết-code)

**Phần VII — Tailoring Decision (DEV-07)**

58. [Tailoring là gì: ba loại tailoring](#58-tailoring-là-gì-ba-loại-tailoring)
59. [Ba mức tailoring: Core, Configured, Customized](#59-ba-mức-tailoring-core-configured-customized)
60. [Bộ công cụ Configuration](#60-bộ-công-cụ-configuration-làm-được-gì-mà-không-cần-code)
61. [Chọn cách tùy biến: cây quyết định](#61-chọn-cách-tùy-biến-cây-quyết-định)
62. [Luật kết hợp và những điều cấm](#62-luật-kết-hợp-và-những-điều-cấm)
63. [Những vùng không nên customize](#63-những-vùng-không-nên-customize)
64. [Thiết kế an toàn khi nâng cấp và ghi lại quyết định](#64-thiết-kế-an-toàn-khi-nâng-cấp-và-ghi-lại-quyết-định)

**Phần VIII — Build / Deploy / Debug (DEV-08)**

65. [Bức tranh môi trường: Build Place và Use Place](#65-bức-tranh-môi-trường-build-place-và-use-place)
66. [Luồng code: từ topic branch đến production](#66-luồng-code-từ-topic-branch-đến-production)
67. [Luồng cấu hình qua các môi trường](#67-luồng-cấu-hình-configuration-đi-qua-các-môi-trường-thế-nào)
68. [Rollback và sửa lỗi sau khi đã lên môi trường](#68-rollback-và-sửa-lỗi-sau-khi-đã-lên-môi-trường)
69. [Debug: công cụ theo từng tầng](#69-debug-công-cụ-theo-từng-tầng)
70. [Quy trình xử lý lỗi](#70-quy-trình-xử-lý-lỗi)
71. [Cập nhật phiên bản: Service Update và Release Update](#71-cập-nhật-phiên-bản-service-update-và-release-update)

**Phần IX — Tra cứu và ôn tập**

72. [Bảng thuật ngữ](#72-bảng-thuật-ngữ)
73. [Đối chiếu với stack .NET/Angular](#73-đối-chiếu-với-stack-netangular)
74. [Câu hỏi tự kiểm tra](#74-câu-hỏi-tự-kiểm-tra)
- [Nguồn](#nguồn)

---

# Phần I — Nền tảng & kiến trúc (DEV-01)

> 📖 **Tóm tắt cả phần bằng một câu chuyện**
> Bạn vừa vào một dự án IFS. Trước khi viết được dòng code nào, bạn cần biết:
> 1. **IFS "ghép" lại như thế nào**: màn hình → API → nghiệp vụ trong database (mục 1–2).
> 2. **Dụng cụ làm việc**: IDE Developer Studio, các loại file, và cách tạo project (mục 3–4).
> 3. **Luật chơi khi sửa code**: không sửa code gốc của IFS, chỉ "dán chồng" phần sửa ở layer Cust (mục 5).
> 4. **Code đi vào database thế nào**: generate → tạo bảng → deploy (mục 6–7).
> 5. **Code đi vào production thế nào**: Git → Pull Request → kiểm tra chất lượng → bản giao (mục 8–9).

## 1. Bức tranh tổng thể

> 💡 **Nói đơn giản**
> - Hãy hình dung IFS như một **bộ khung có sẵn**. Bạn không tự tạo bảng, viết câu INSERT hay viết API bằng tay.
> - Bạn chỉ **mô tả** mình muốn gì, ví dụ "có bảng Movie gồm các cột này, cột này bắt buộc". Developer Studio **tự sinh** ra bảng, view, package PL/SQL và API.
> - Phần bạn thật sự phải viết tay chỉ là **luật nghiệp vụ riêng**, ví dụ "ngân sách không được âm".
> - So với .NET: giống như chỉ viết class EF + attribute `[Required]`, còn migration, repository, controller CRUD đều được sinh tự động.

Đặc điểm lớn nhất của IFS Cloud là **phát triển dựa trên model (model-driven)**. Developer không viết tay toàn bộ code mà làm theo các bước sau:

1. Viết **model file** (`.entity`, `.projection`, `.client`, `.fragment`…) để mô tả dữ liệu, API và giao diện.
2. Developer Studio **sinh code (generate)** từ model: bảng, view, package PL/SQL, metadata cho OData và giao diện web.
3. Developer **chỉ viết tay phần nghiệp vụ** trong các file PL/SQL (`.plsql`, `.plsvc`).
4. Mọi tùy biến của khách hàng nằm ở **layer riêng (Cust)**, không sửa code Core. Nhờ vậy khi IFS ra bản cập nhật, phần tùy biến vẫn còn.
5. Code được quản lý bằng **Git trên Azure DevOps (Build Place)** và phải qua **Static Code Analysis** trước khi deploy.

```
 Model (.entity/.projection/.client)  ──generate──►  Table/View/Package/OData metadata
            +                                                │
 Code tay (.plsql/.plsvc) ────────────deploy─────────────────┘──► Database (Oracle) + Middle tier
            │
            └── nằm trong layer Core hoặc Cust  ──►  Git (Build Place)  ──►  Quality gate  ──►  Delivery
```

> **Configuration trước, Customization sau.** Tùy biến nhẹ như thêm field hay sửa page có thể làm bằng **Configuration** (Page Designer, Custom Attributes/Entities) ngay trên ứng dụng, không cần code. Developer Studio chỉ dùng khi Configuration không đáp ứng được.

---

## 2. Kiến trúc hệ thống

> 💡 **Nói đơn giản**
> - IFS có 3 tầng xếp chồng: **màn hình** (trình duyệt) → **API + nghiệp vụ** → **database**.
> - Điểm khác lớn so với dự án .NET hiện tại: **nghiệp vụ nằm trong database**, viết bằng PL/SQL package, chứ không nằm ở tầng C#.
> - Luật quan trọng nhất: **không ai được chạm thẳng vào bảng**. Mọi đọc/ghi phải đi qua package `_API` của entity, giống như bắt buộc mọi thao tác phải đi qua service, cấm query thẳng DbContext từ controller.

### 2.1 Các tier logic 📘
Kiến trúc IFS là **kiến trúc nhiều tầng, phân lớp**:

| Tier | Nội dung | Ở IFS Cloud 🧠 |
|---|---|---|
| **Presentation** | Tương tác với người dùng, thiết bị, ứng dụng client | IFS Cloud Web (`.client`), mobile app, hệ thống tích hợp |
| **Business Logic** (là "trái tim" của ứng dụng, chia 2 sub-tier) | **Application Core**: logic ở mức business object và activity, hướng đối tượng, hiệu năng cao | Package `_API` (entity/utility): `.entity` + `.plsql` |
| | **Composite Services**: interface hướng dịch vụ, API cho tích hợp, client và logic mức quy trình | Projection (`.projection` + `.plsvc`), phát hành qua OData |
| **Storage** | Lưu dữ liệu chuẩn hóa theo mô hình quan hệ | Oracle Database (bảng, view) |

**Hai nguyên tắc quan trọng** 📘:
1. Presentation **chỉ truy cập business logic qua access provider**. Ở IFS Cloud, access provider là OData/projection.
2. Database được cấu hình để **không ai đọc hoặc sửa dữ liệu trừ khi đi qua business logic**. Điều này chặn việc sửa dữ liệu "cửa sau" (back-door modification) và bảo đảm toàn vẹn dữ liệu. Vì vậy **không bao giờ** `INSERT/UPDATE` thẳng vào bảng từ code khác; phải gọi qua `<Entity>_API`.

### 2.2 Physical architecture 🧠
- **Database tier**: Oracle Database, chứa dữ liệu **và** toàn bộ business logic PL/SQL.
- **Middle tier**: các container chạy trên **Kubernetes**, gồm OData provider, IAM (đăng nhập/OAuth2), IFS Connect (tích hợp), reporting, web client…
- **Client tier**: trình duyệt (IFS Cloud Web) và mobile app.

### 2.3 Components 🧠
- Ứng dụng chia thành **component** (module), ví dụ `FNDBAS` (framework), `ACCRUL` (kế toán), `ORDER`, `INVENT`, `PURCH`.
- Mỗi component có entity, projection, client riêng. Nếu gọi chéo sang một component **có thể chưa được cài**, phải dùng `@DynamicComponentDependency` hoặc `$IF Component_X_SYS.INSTALLED` (xem mục 18.3).

---

## 3. Developer Studio và các loại file

> 💡 **Nói đơn giản**
> - **Developer Studio** là IDE của IFS, vai trò giống Visual Studio.
> - Mỗi **đuôi file** là một loại việc. Chỉ cần nhớ 4 cặp:
>   - `.entity` + `.plsql` = dữ liệu + nghiệp vụ (≈ EF entity + service)
>   - `.projection` + `.plsvc` = API (≈ controller)
>   - `.client` = màn hình (≈ Angular component)
>   - `.fragment` = mảnh dùng chung (≈ shared component)
> - Các file `.cre`, `.api`, `.apy`, `.apv` là **file sinh ra**, không sửa tay, giống thư mục `bin/` hay `obj/`.

### 3.1 Developer Studio là gì 📘
- Là **IDE chính** để phát triển IFS, dựa trên **NetBeans**. Dùng cho tầng storage (database), tầng middle tier (business logic, projection), **Web Client**, và cả phần tích hợp (IFS Connect).
- Tải tại `https://developer.ifs.com/tools/devstudio`. **Hai số đầu của phiên bản phải khớp với release**, ví dụ `v26.1.x` dùng cho 26R1.
- 📘 IFS có thêm **IFS Cloud Development Kit**, một extension cho VS Code (bản preview). Chính IFS vẫn khuyến nghị dùng Developer Studio cho công việc hằng ngày.

### 3.2 Các loại file 📘🧠

| Loại file | Tầng | Vai trò | Sinh ra gì |
|---|---|---|---|
| `.entity` | Storage + Business logic | Mô tả **entity**: thuộc tính, khóa, quan hệ, state machine | Bảng, view cơ sở, package `<Entity>_API` với CRUD chuẩn |
| `.enumeration` | Business logic | Tập giá trị cố định | Package `<Enum>_API` |
| `.utility` | Business logic | Package chỉ chứa logic, không có bảng | Package `<Util>_API` |
| `.storage` | Storage | Định nghĩa thêm cho bảng: index, sequence, bảng phụ | DDL |
| `.views` | Storage | View bổ sung ngoài view mặc định | View |
| `.plsql` | Business logic | **Code nghiệp vụ viết tay** của entity/utility | Gộp vào package `_API` |
| `.projection` | Services layer | Định nghĩa **API (OData)**: entityset, query, action, function | Metadata OData + package `<Projection>_SVC` |
| `.plsvc` | Services layer | Code PL/SQL viết tay cho action/function của projection | Gộp vào package `_SVC` |
| `.client` | Presentation | Định nghĩa **giao diện web**: page, list, group, command, lov | Metadata cho IFS Cloud Web |
| `.fragment` | Projection + Client | **Đoạn dùng lại** gồm cả phần projection lẫn phần client (ví dụ một LOV, một dialog) | Được include vào nhiều projection/client |
| `.ddlsource` / `.dmlsource` | Storage | Khai báo thay đổi cấu trúc / dữ liệu (25R2 trở đi) | Xem mục 7 |
| `.cdb` / `.upg` / `.sql` | Storage | Script tạo hoặc nâng cấp cấu trúc (cách cũ) | Xem mục 7 |
| `.pltst` | Test | Unit test PL/SQL | |
| `.cre` `.api` `.apy` `.apv` | *Sinh ra* | **Không sửa tay**. Nằm trong thư mục *Generated Files* 📘 | Xem mục 6 |

> Cách nhớ: **entity = dữ liệu**, **projection = API**, **client = màn hình**, **plsql/plsvc = code tay**, **fragment = component dùng chung**.

### 3.3 Cấu trúc thư mục thường gặp 🧠
Hãy mở repo thật để đối chiếu.

```
<component>/                     ví dụ: order/
├─ model/<component>/
│   ├─ CustomerOrder.entity             ← Core (trong source Core)
│   ├─ CustomerOrder-Cust.entity        ← layer Cust (trong Customer Solution)
│   ├─ CustomerOrderHandling.projection
│   ├─ CustomerOrder.client
│   └─ *.enumeration, *.utility, *.fragment
├─ source/<component>/database/
│   ├─ CustomerOrder.plsql / CustomerOrder-Cust.plsql
│   ├─ CustomerOrder.views / .storage
│   ├─ *.ddlsource / *.dmlsource
│   ├─ *.cdb / *.upg
│   └─ *.pltst
└─ source/<component>/server/
    └─ CustomerOrderHandling.plsvc
```

### 3.4 Luồng làm việc cơ bản (Quick Guide) 🧠
1. Mở Developer Studio, tạo hoặc mở project (mục 4).
2. Trong cửa sổ **Projects**, mỗi **component** là một node. Model file được tạo bên trong component.
3. Tạo hoặc sửa model, rồi **Generate** để sinh code.
4. Viết logic trong `.plsql`/`.plsvc`.
5. **Deploy** lên database dev (chuột phải file hoặc component → Deploy).
6. Chạy **Model Compliance Test** và **Static Code Analysis** từ **menu chuột phải của project** 📘.
7. Commit và push lên Git (mục 8).

---

## 4. Project types và setup

> 💡 **Nói đơn giản**
> - Muốn làm việc phải có 3 thứ: **Developer Studio** (IDE), **source code** và **database dev** để deploy.
> - Source có 2 phần:
>   - Code gốc của IFS (**Core**): chỉ để đọc.
>   - Code của dự án (**Customer Solution**): nơi bạn sửa.
> - Dự án làm cho khách hàng thì gần như luôn chọn loại project **Customization**.

### 4.1 Các loại project 🧠

| Project type | Ai dùng | Layer | Ghi chú |
|---|---|---|---|
| **R&D Core** | IFS R&D | Core | Phát triển sản phẩm chuẩn |
| **R&D Extension** | IFS R&D / đối tác chính thức | Layer mở rộng của R&D | Mở rộng chính thức cho sản phẩm |
| **Local Extension** | Đối tác / bản địa hóa | Layer extension cục bộ | Ví dụ tính năng riêng theo quốc gia |
| **Customization** | Đội triển khai / khách hàng | **Cust** | Loại hay gặp nhất khi làm dự án cho khách hàng |

### 4.2 Technologies khi tạo project 🧠
- **Database**: entity, storage, views, plsql
- **Services Layer**: projection, plsvc
- **Web Client**: client, fragment

### 4.3 Source cần có 📘
Từ IFS Cloud 22R2, source được **tách làm 2 phần**:

```
Source Core (Customer Baseline)  ← tải từ JFrog Artifactory   → CHỈ ĐỌC, để tham chiếu và để merge layer
Customer Solution repo           ← git clone từ Azure DevOps   → NƠI LÀM VIỆC (layer Cust)
```

### 4.4 Wizard tạo project 🧠
1. File → New Project, chọn **project type** (dự án khách hàng chọn **Customization**).
2. Chọn **technologies**.
3. Trỏ **source của project** tới Customer Solution, và **source tham chiếu** tới Core.
4. **Setup Databases** 📘: Add / Edit / **Set As Main Database**. Chọn DB dev. ⚠️ Không bao giờ chọn DB test, UAT hay production.
5. Chọn **component** sẽ làm việc.

- **Setup from CIF/CIFX**: tạo project từ file cấu hình có sẵn, để cả đội dùng cùng một cấu hình.
- **Try Sample Project**: project mẫu để làm quen.

---

## 5. Code layers: Core / Cust, @Override / @Overtake

> 💡 **Nói đơn giản**
> - Hãy tưởng tượng code IFS là một **chồng giấy trong suốt**. Tờ dưới cùng là code gốc của IFS (**Core**), tờ trên là phần sửa của dự án (**Cust**). Khi in ra (generate), hai tờ được **chồng lên nhau** thành một.
> - Lợi ích: IFS cập nhật tờ Core thì tờ Cust của bạn **vẫn còn nguyên**.
> - `@Override` = "chạy code gốc, rồi làm thêm việc của tôi" (gọi `super(...)`), giống `override` + `base.Method()` trong C#.
> - `@Overtake` = "bỏ code gốc, dùng hẳn code của tôi". Nguy hiểm vì sau này IFS sửa lỗi ở code gốc thì bạn **không nhận được** → hạn chế tối đa.

### 5.1 Code layers là gì 🧠
- Một đối tượng (entity, package, projection, client) có thể được định nghĩa ở **nhiều layer chồng lên nhau**. Layer trên **mở rộng hoặc ghi đè** layer dưới.
- Thứ tự layer khai báo trong **`Layers.ini`**. Thường gặp: `Core` (dưới cùng, của IFS) → … → `Cust` (trên cùng, của khách hàng).
- Khi generate, Developer Studio **gộp (merge)** các layer theo thứ tự thành một package/metadata hoàn chỉnh.
- File ở layer Cust có hậu tố layer, ví dụ `CustomerOrder.entity` (Core) và `CustomerOrder-Cust.entity` (Cust).

**Lợi ích:** khi IFS phát hành Service Update, file Core được thay mới còn file `-Cust` giữ nguyên rồi được merge lại. Tùy biến không bị mất, và vẫn nhận được bản sửa lỗi của Core.

### 5.2 @Override và @Overtake 📘

| | `@Override` | `@Overtake` |
|---|---|---|
| Ý nghĩa | **Mở rộng** method ở layer dưới | **Thay thế hoàn toàn** method ở layer dưới, không có code nào của layer dưới được chạy |
| `super(...)` | **Bắt buộc** gọi `super(...)`. Lời gọi này được dịch thành lời gọi tới layer ngay bên dưới | **Không** gọi `super(...)`. Nếu copy nguyên `super(...)` vào sẽ **lỗi khi deploy** |
| Thêm logic | Trước và/hoặc sau `super` | Viết lại toàn bộ thân method |
| Khi Core sửa lỗi | **Tự nhận** bản sửa lỗi | **Không nhận**, bản sửa lỗi bị bỏ qua |
| Khuyến nghị | ✅ Dùng mặc định | ⛔ **Tránh**. Static analysis xếp mức **major**; code R&D chỉ được dùng khi nằm trong white-list |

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
   super(newrec_, indrec_, attr_);   -- gọi layer bên dưới (Core)
   -- logic chạy SAU Core
END Check_Insert___;
```

Ví dụ `@Overtake` 📘:
```sql
@Overtake Core
FUNCTION Get_Night_End (
   expense_rule_ IN VARCHAR2,
   allowance_id_ IN VARCHAR2,
   account_date_ IN DATE DEFAULT SYSDATE ) RETURN DATE
IS
   temp_ allowance_tab.night_end%TYPE;
   CURSOR get_attr IS
      SELECT night_end
      FROM allowance_tab
      WHERE expense_rule = expense_rule_
      AND   allowance_id = allowance_id_
      AND   TRUNC(account_date_) BETWEEN valid_from AND valid_to;
   night_end_ DATE;
BEGIN
   OPEN get_attr;
   FETCH get_attr INTO temp_;
   CLOSE get_attr;
   night_end_:= TO_DATE(temp_,'HH24:MI');
   RETURN night_end_;
END Get_Night_End;
```

**Quy tắc chữ ký method** 📘:
- **Không được đổi** signature khi override hoặc overtake.
- **Được thêm tham số mới**, nhưng phải **đặt cuối** và **có `DEFAULT`**, để code Core đang gọi với bộ tham số cũ vẫn chạy.
- ⚠️ Luôn **copy nguyên signature** từ package Core đã sinh, vì signature sai sẽ gây lỗi "invalid super call".

**Thứ tự lựa chọn khi cần đổi hành vi:**
1. Làm được bằng **Configuration** không? Nếu được thì dùng Configuration.
2. Chỉ cần thêm logic trước hoặc sau? Dùng `@Override` + `super`.
3. Bắt buộc phải sửa logic **bên trong** method? Dùng `@Overtake`. 🧠 Có thể dùng `$SEARCH` để chỉ thay một đoạn thay vì chép cả method; nên kiểm tra cú pháp trong reference. Ghi rõ lý do và chấp nhận phải rà lại sau mỗi lần update.
- `@Final`: đánh dấu method hoặc entity **không cho** layer trên mở rộng.

---

## 6. Luồng Generate → Deploy

> 💡 **Nói đơn giản**
> - **Generate** = biên dịch model thành SQL/PL/SQL. **Deploy** = chạy những file đó vào database.
> - Bẫy hay gặp nhất: với entity **mới**, file tạo bảng (`.cre`) **không tự chạy**. Nếu chỉ deploy package thì package có, nhưng **bảng không có**.
> - Thứ tự luôn là: **bảng trước, package sau**. Giống phải chạy migration trước khi chạy code dùng bảng đó.

```
.entity + .plsql + .views + .storage
        │  Generate Code (chuột phải component hoặc file)
        ▼
 Generated Files/
   ├─ .cre   = script TẠO BẢNG + constraint    📘
   ├─ .api   = package spec                    📘 (theo log deploy)
   ├─ .apy   = package body                    📘
   └─ .apv   = view                            📘
        │  Deploy
        ▼
 Database dev
```

⚠️ **Bẫy số 1** 📘: tạo entity mới, Generate rồi Deploy, nhưng log chỉ có `.api/.apy/.apv` và **không có bảng**. Lý do là `.cre` **không tự deploy**. Phải đưa phần tạo bảng vào một file deploy được (`.cdb` hoặc `.ddlsource`, xem mục 7) và deploy file đó **trước**.

**Thứ tự deploy an toàn cho một entity mới** 🧠:
1. Enumeration
2. Cấu trúc bảng (`.cdb` / `.ddlsource`)
3. Entity (`.api` / `.apv` / `.apy`)
4. Projection
5. Client

---

## 7. Thay đổi cấu trúc DB: .cre / .cdb / .ddlsource

> 💡 **Nói đơn giản**
> - File `.entity` chỉ mô tả **bảng trông thế nào ở trạng thái cuối**. Còn database thật đã có dữ liệu, nên cần **script nâng cấp**: thêm cột, đổi cột…
> - Đó chính là vai trò của `.cdb` (cách cũ) hoặc `.ddlsource` (cách mới từ 25R2), giống **EF migration**.
> - Dự án dùng cách nào phụ thuộc vào cấu hình của dự án → **phải hỏi team**.

Lý do cần phần này: file entity chỉ mô tả cấu trúc **cuối cùng**. Môi trường đã có dữ liệu cần script để đi từ cấu trúc cũ sang cấu trúc mới.

### 7.1 Cách cũ: `.cdb` (trước 25R2, hoặc khi không bật zero-downtime) 📘
- Lấy **phần tối thiểu** từ file `.cre` được sinh ra để tạo `.cdb` trong layer Cust.
- File phải **chạy lại được nhiều lần** (re-executable).
- **Không** chứa dòng `-- [END IFS COMPLETE BLOCK]`.
- Nên tạo `.cdb` bằng **menu có sẵn trong Developer Studio**.

Ví dụ thêm cột tùy biến vào bảng Core 📘:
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

### 7.2 Từ 25R2 (áp dụng cho 26R1): `.ddlsource` / `.dmlsource` 📘
- `.cdb` **không được hỗ trợ** khi bật component zero-downtime **FNDNZD**. Khách hàng dùng *Delivery Continuity* **bắt buộc** phải chuyển `.cdb` sang **`.ddlsource`**.
- `.ddlsource` khai báo bảng, cột, index, sequence theo kiểu declarative. File này **phải gắn với một model file** (`.entity`, `.utility`, `.enumeration` hoặc `.dbchange`). File không gắn với model nào sẽ **bị build bỏ qua**.
- **DML** (insert/update dữ liệu) không được để trong `.cdb`. Phải chuyển sang file `.sql` và khai báo trong `deploy.ini`, mục `[ComponentUpgrade]`.
- **EBR (Edition-Based Redefinition)** từ 25R2:
  - `Database_SYS.Prepare_Table_For_EBR(table_name_)` đổi tên bảng thật thành `..._RTB` và tạo **editioning view** mang tên cũ.
  - Các thao tác sau bước đó dùng biến thể có dấu `#`: `Create_Or_Extend_Real_Table#`, `Set_Table_Column#`, `Create_Constraint#`, `Reset_Column_Table#`.

> ⚠️ Phải hỏi team: dự án có bật **FNDNZD / Delivery Continuity** không? Câu trả lời quyết định dùng `.cdb` hay `.ddlsource`. Khi làm, hãy **copy mẫu từ file đã có trong repo**.

**Quy ước đặt tên cột tùy biến** 📘: khi tùy biến bảng chuẩn của IFS, đặt prefix **`C_`** cho cột, ví dụ `C_CREATED_BY`.

---

## 8. Source control và Build Place

> 💡 **Nói đơn giản**
> - **Build Place** = nơi IFS cấp cho dự án, gồm các repo Git trên **Azure DevOps** và các môi trường dev/test.
> - Cách làm việc giống Git thông thường: mỗi việc một **branch** → code → **Pull Request** → merge → pipeline build bản giao (delivery) → cài lên môi trường test/production.

### 8.1 Build Place 📘
- **Build Place** là "workspace để cấu hình toàn bộ code customization ở một chỗ".
- Gồm **2 repo Git trên Azure DevOps**:

| Repo | Nội dung | Có sửa không |
|---|---|---|
| **Customer Baseline** | Code chuẩn của IFS theo đúng phiên bản / Service Update đang dùng | Chỉ để tham chiếu |
| **Customer Solution** | Code tùy biến của khách hàng (layer Cust…) và những cấu hình không làm được trong ứng dụng | **Nơi làm việc** |

- Build Place cũng dùng để **tạo môi trường dev/test** và tham gia quy trình áp dụng **Service Update / Release Update**.

### 8.2 Git workflow
- Mỗi developer làm trên **topic branch** riêng, và nên **push/pull thường xuyên** để không lệch xa code của người khác 📘.
- Quy ước tên branch 📘 (tài liệu 21r2): `topic/<user-id>/M-<issue-id>-<description>`.

```bash
git checkout <branch chính>    && git pull
git checkout -b topic/<user-id>/M-<issue-id>-<mo-ta-ngan>
#   ... code trong Developer Studio, deploy lên DB dev, tự test ...
#   ... Static Code Analysis + MCT: không còn blocker/critical ...
git add <chỉ các file mình sửa>          # KHÔNG add file trong Generated Files
git commit -m "M-<issue-id>: <mô tả>"
git push -u origin HEAD
#   → Pull Request trên Azure DevOps → review → merge
#   → pipeline build delivery → test env → UAT → PROD   🧠
```
- 📘 Có thể dựng **môi trường riêng từ topic branch** để test trước khi merge.

---

## 9. Quality gates

> 💡 **Nói đơn giản**
> - **Quality gate** = "cổng kiểm tra" tự động trước khi code được đi tiếp, giống ESLint/Prettier đang chạy trong CI của dự án FE.
> - IFS có 2 công cụ:
>   - **Static Code Analyzer**: soi code.
>   - **Model Compliance Test**: soi model.
> - Lỗi mức **blocker/critical** sẽ **chặn deploy**. Mức thấp hơn là cảnh báo, nên sửa.

### 9.1 Công cụ 📘
- **Static Code Analyzer**:
  - Kết quả hiện **ngay trong editor dưới dạng hint**.
  - Có thể chạy cho cả project từ **menu chuột phải project**.
  - Nhiều hint có **quick-fix**, ví dụ RefactorRename, MissingElseNull.
- **Model Compliance Test (MCT)**:
  - Chạy từ menu chuột phải project.
  - 🧠 Kiểm tra **model** có đúng chuẩn kiến trúc và đặt tên không. Static Code Analyzer thì kiểm tra **code**.

### 9.2 Mức độ nghiêm trọng
📘 Các mức severity: *blocker, critical, major, minor, info*. 🧠 Tương ứng với Priority 1–5 trong tài liệu 26r1:

| Priority | Severity | Tác động |
|---|---|---|
| 1 | blocker | Error, **chặn generate/deploy** |
| 2 | critical | Error, **chặn** |
| 3 | major | Warning, nên sửa |
| 4 | minor | Warning, nên sửa |
| 5 | info | Tham khảo |

### 9.3 Rule đáng nhớ
**PL/SQL** 📘 (5 nhóm, khoảng 40 rule):

| Nhóm | Rule | Mức (nếu biết) |
|---|---|---|
| Performance | Câu SQL có gọi hàm PL/SQL | |
| Security | Dynamic statement must be approved | |
| Security | `General_SYS.Init_Method` không bao giờ được viết trong `.plsql` | |
| Installability | Tránh `@DynamicComponentDependency` trên method public/private/protected | |
| Installability | Dùng tính năng chỉ có ở Oracle Enterprise Edition | |
| Maintainability | IFS naming standard | minor |
| Maintainability | Tên `END` khác tên method; tên dài quá 30 ký tự; method quá dài; method rỗng | |
| Maintainability | Private method access in a different package | info |
| Maintainability | Framework method access restriction | critical |
| Maintainability | Tham số không dùng; khai báo không dùng; method hoặc view trùng signature | |
| Functionality | **Method overtakes should be avoided** | **major** |
| Functionality | **Translation standards** (format `KEY: text`) | **critical** |
| Functionality | **Transactional statement approval** | **critical** |
| Functionality | **Conditional compilation thiếu `$ELSE`** | **blocker** |
| Functionality | So sánh với NULL; prefix `IFSAPP.`; global variable/constant; `count(1)`; ký tự ngoài ASCII; `$NULL` dùng với `$SEARCH` | |

**Client/fragment** 📘 (4 nhóm):

| Nhóm | Ví dụ |
|---|---|
| Performance | Nhiều lần gọi server liên tiếp |
| Maintainability | Fragment trùng; tham số không dùng; property deprecated |
| Functionality | `Record` là từ khóa dành riêng; timezone chỉ dùng cho kiểu Timestamp |
| Usability | Thiết lập chiều cao không phù hợp với component |

### 9.4 Trước khi commit hoặc tạo PR
- Static Code Analysis **không còn blocker/critical**.
- **MCT pass**.
- Đã deploy và test trên môi trường dev.

---

# Phần II — Entity & Business Logic (DEV-02)

> 📖 **Tóm tắt cả phần bằng một câu chuyện**
> Khách hàng yêu cầu: *"quản lý danh sách Phim: mỗi phim có tên (bắt buộc), thể loại, quốc gia, ngân sách không được âm, và đi qua các bước Lên kế hoạch → Sản xuất → Phát hành"*.
> 1. Bạn viết **một file `.entity`** mô tả Phim (mục 10–11).
> 2. Mỗi cột gắn **5 công tắc** để IFS tự kiểm tra "bắt buộc", "không được sửa"… (mục 12).
> 3. "Quốc gia phải có thật" → khai báo **reference** (mục 13). "Thể loại" → **enumeration** (mục 14). "Các bước" → **state machine** (mục 15).
> 4. IFS sinh sẵn đủ thêm/sửa/xóa (mục 16). Riêng "ngân sách không âm" thì bạn **chen một đoạn code** vào đúng bước kiểm tra (mục 17), viết đúng chuẩn của IFS (mục 18).

## 10. Business object gồm những gì

> 💡 **Nói đơn giản**
> - Một "business object" (ví dụ **Phim**) trong IFS = **1 file `.entity`** mô tả dữ liệu + **1 file `.plsql`** chứa luật riêng.
> - Từ đó IFS sinh ra 3 thứ: **bảng** `MOVIE_TAB`, **view** `MOVIE` và **package** `MOVIE_API` (chứa sẵn thêm/sửa/xóa/đọc).
> - Toàn bộ DEV-02 xoay quanh câu hỏi: **khai báo gì trong `.entity`**, và **viết gì trong `.plsql`**.

```
            ┌───────────────── Movie.entity (model) ──────────────────┐
            │ attributes  → cột của bảng                               │
            │ associations→ khóa ngoại + kiểm tra tồn tại / xóa        │
            │ states      → máy trạng thái (rowstate/objstate)          │
            └──────────────────────────┬───────────────────────────────┘
                                       │ generate
       ┌───────────────────────────────┼───────────────────────────────┐
       ▼                               ▼                               ▼
 MOVIE_TAB (bảng)              MOVIE (view cơ sở)             Movie_API (package)
                                                               ├─ CRUD: New__/Modify__/Remove__
                                                               ├─ Get / Exist / Get_<Attr>
                                                               └─ Check_*___ , Insert___ ...
                                                                       ▲
                                         Movie.plsql (code tay) ───────┘  @Override các method trên
 Genre.enumeration ──generate──► Genre_API (Encode/Decode/Exist…)
```

Ba nguyên tắc:
1. **Khai báo bằng model**, không viết tay bảng, view hay CRUD.
2. **Logic nghiệp vụ viết trong `.plsql`**, bằng cách `@Override` các method được sinh ra (mục 5.2).
3. **Mọi thay đổi dữ liệu đều đi qua `<Entity>_API`** (mục 2.1).

---

## 11. Entity

> 💡 **Nói đơn giản**
> - **Entity** = một loại đối tượng nghiệp vụ có lưu dữ liệu, ví dụ Đơn hàng, Khách hàng, Phim.
> - File `.entity` giống **bản thiết kế bảng có kèm luật**: gồm các cột (`attributes`), quan hệ với bảng khác (`associations`) và vòng đời trạng thái (`states`).
> - Khi sinh code, IFS tự thêm vài **cột kỹ thuật** (`OBJID`, `OBJVERSION`…), giống `Id`, `RowVersion` mà EF hay dùng.

### 11.1 Khái niệm
- **Entity** (đời cũ gọi là **LU, Logical Unit**) là một đối tượng nghiệp vụ có dữ liệu lưu trữ, ví dụ `CustomerOrder`, `InventoryPart`.
- Mỗi entity thuộc một **component**.

### 11.2 Cú pháp đầy đủ 📘
```
[@Final] Name Component [Layer] [BasedOn|Permits|Extend]
[BasedOnEntities] [Description] [Validity] [CodeGenProperties]
Attributes [SearchDomains] [Associations] [States] [ObjectConnections]
```

Ví dụ (ghép từ các ví dụ trong reference 📘):
```
entityname Movie;
component  APPS8;

codegenproperties {
   DbObjversionStyle "number";
}

attributes {
   key        MovieId        NUMBER(10)         KMI-L;
   public     Title          TEXT(100)          AMIUL;
   public     ReleaseDate    DATE               A-IUL;
   public     Genre          ENUMERATION(Genre) AMIUL;
   public     CountryCode    TEXT(2)            A-IUL;
}

associations {
   reference  CountryRef  IsoCountry(CountryCode);     -- 🧠 minh họa
}

states {
   startstate { always transitionTo Planned; }         -- 🧠 minh họa
   state Planned {
      on GoAhead [HasFunds AND HasProducer] transitionTo PreProduction;
   }
   state PreProduction { on Release transitionTo Released; }
   endstate Released { }
}
```

### 11.3 Keyword 📘

| Keyword | Ý nghĩa |
|---|---|
| `entityname`, `component`, `layer` | Tên, component, layer của file |
| `@Final` | Không cho layer trên mở rộng |
| `attributes` / `key` / `parentkey` / `public` / `private` | Thuộc tính và loại thuộc tính |
| `associations` / `parent` / `reference` / `viewreference` | Quan hệ |
| `states` / `startstate` / `state` / `endstate` / `superstate` / `substate` | Máy trạng thái |
| `basedOn`, `basedOnEntities`, `extends`, `permits` | Dựa trên hoặc mở rộng entity khác |
| `validity` | Cách xác định bản ghi còn hiệu lực |
| `searchDomains` | Cột dùng cho tìm kiếm |
| `objectConnections` | Kết nối Object Connection Service (đính kèm tài liệu, ghi chú…) |
| `codegenproperties` | Điều khiển việc sinh code |

### 11.4 Code generation properties hay gặp 📘

| Mức | Property | Dùng để |
|---|---|---|
| Entity | `DbTableName`, `DbViewName`, `DbPackageName` | Đặt tên bảng, view, package khác mặc định |
| Entity | `DbObjversionStyle`, `DbObjkeyStyle`, `DbObjstateStyle` | Cách sinh cột kỹ thuật |
| Entity | `TitleText`, `DeprecateEntity`, `DbViewRowLevelSecurity` | Tiêu đề; đánh dấu sắp bỏ; row-level security |
| Attribute | `DbColumnName`, `DbColumnType` | Tên và kiểu cột thật |
| Attribute | `DbTableColumnDefaultValue`, `DbTableColumnNullable` | Giá trị mặc định, cho phép null |
| Attribute | `LabelText`, `DbBasicDataTranslation` | Nhãn hiển thị; dữ liệu được dịch đa ngôn ngữ |
| Attribute | `ExcludeGetMethod`, `DbGetMethodName` | Không sinh hoặc đổi tên `Get_<Attr>` |
| Association | `DbReferenceKeys` | Chỉ định cột khóa tham chiếu |
| State | `ConstantName`, `ClientStateName` | Tên hằng và tên hiển thị của state |

### 11.5 Đối tượng database được sinh 🧠

| Đối tượng | Tên mặc định | Ghi chú |
|---|---|---|
| Bảng | `MOVIE_TAB` (25R2+ có thể là `_RTB` + editioning view, mục 7.2) | Có thêm cột kỹ thuật `ROWVERSION`, `ROWKEY`, `ROWSTATE` (nếu có state) |
| View cơ sở | `MOVIE` | Lộ ra `OBJID`, `OBJVERSION`, `OBJKEY`, `OBJSTATE`. Cột enum có cả client value và db value (`..._DB`) |
| Package | `MOVIE_API` | CRUD + Get/Exist + state machine |

Ý nghĩa các cột kỹ thuật:
- `OBJID`: định danh dòng.
- `OBJVERSION`: **optimistic locking**, báo lỗi nếu bản ghi đã bị người khác sửa.
- `OBJKEY`: khóa kỹ thuật duy nhất.
- `OBJSTATE`: trạng thái hiện tại.

---

## 12. Attribute

> 💡 **Nói đơn giản**
> - **Attribute** = một cột của entity.
> - Điểm đặc biệt là **chuỗi 5 ký tự** sau mỗi cột, ví dụ `AMIUL`. Đó là **5 công tắc bật/tắt**, đọc lần lượt từ trái sang:
>   1. **Loại**: khóa / thường
>   2. **Bắt buộc** không?
>   3. **Nhập khi tạo** được không?
>   4. **Sửa** được không?
>   5. **Hiện trong danh sách chọn** không?
> - Đặt đúng công tắc là IFS **tự kiểm tra hộ** bạn, không cần viết code. Ví dụ `KMI-L` = cột khóa, bắt buộc, nhập khi tạo, **không cho sửa**, có trong danh sách chọn.

### 12.1 Cú pháp 📘
```
public  Name Datatype [Format] AttributeFlags ( PropertySet | ; )
private Name Datatype [Format] AttributeFlags ( PropertySet | ; )
```

### 12.2 Loại attribute 📘🧠

| Keyword | Ý nghĩa |
|---|---|
| `key` | Thuộc khóa chính |
| `parentkey` | Thuộc khóa chính **và** là khóa của entity cha (master–detail) |
| `public` | Thuộc tính thường, có sinh `Get_<Attr>` public 🧠 |
| `private` | Chỉ dùng nội bộ, không lộ method Get public 🧠 |

### 12.3 Attribute flags (5 ký tự) 📘

| Vị trí | 1. Loại | 2. Bắt buộc | 3. Insert | 4. Update | 5. LOV |
|---|---|---|---|---|---|
| Giá trị | `K` = Key, `P` = Parent key, `A` = Attribute | `M` = Mandatory, `-` = không bắt buộc | `I` = nhập khi tạo, `-` = không | `U` = sửa được, `N` = chỉ sửa khi đang null, `-` = không sửa | `L` = hiện trong LOV, `-` = không |

| Flag | Đọc là |
|---|---|
| `KMI-L` | Khóa, bắt buộc, nhập khi tạo, **không sửa được**, hiện trong LOV. Flag tiêu chuẩn cho cột khóa |
| `PMI-L` | Parent key, tương tự như trên |
| `AMIUL` | Thuộc tính bắt buộc, nhập và sửa được, hiện trong LOV |
| `A-IUL` | Không bắt buộc, nhập và sửa được |
| `A-IN-` | Chỉ sửa được khi giá trị đang null |
| `A-I--` 🧠 | Chỉ nhập khi tạo, sau đó khóa |
| `A----` 🧠 | Server tự set (ngày tạo, người tạo…) |

> Code sinh ra **tự kiểm tra theo flag** 🧠, ví dụ thiếu giá trị `M` hoặc sửa cột không có `U` thì báo lỗi. Nhiều rule đơn giản **không cần viết code**, chỉ cần đặt flag đúng.

### 12.4 Kiểu dữ liệu 📘🧠

| Kiểu | Ghi chú |
|---|---|
| `TEXT(n)` | VARCHAR2 |
| `NUMBER(p)` / `NUMBER` | Số |
| `INTEGER` 🧠 | Số nguyên |
| `DATE` | Có thể kèm Format: ngày, ngày giờ 🧠 |
| `BOOLEAN` 🧠 | Lưu `'TRUE'/'FALSE'` |
| `ENUMERATION(X)` | Liên kết tới enumeration `X` |
| LOB 🧠 | CLOB/BLOB. Kiểm tra tên kiểu chính xác trong reference |

### 12.5 Thêm attribute ở layer Cust 🧠
1. Tạo `<Entity>-Cust.entity` có `layer Cust;` và khai báo attribute mới.
2. Thêm cột `C_...` bằng `.ddlsource` hoặc `.cdb` (mục 7).

> Trước khi làm, cân nhắc **Custom Attribute (Configuration)** vì cách đó không cần code.

---

## 13. Reference / Association

> 💡 **Nói đơn giản**
> - Đây là cách khai báo **quan hệ giữa các bảng**:
>   - `reference` = **khóa ngoại**: "mã quốc gia phải tồn tại trong bảng quốc gia". IFS tự kiểm tra hộ.
>   - `parent` = quan hệ **cha–con**: "dòng chi tiết thuộc về một đơn hàng".
> - **Delete behaviour** quyết định khi xóa bản ghi cha thì sao:
>   - Mặc định là **không cho xóa** (RESTRICT).
>   - Hoặc **xóa luôn các con** (CASCADE).
> - Giống `HasForeignKey(...).OnDelete(DeleteBehavior.Restrict/Cascade)` trong EF.

### 13.1 Ba loại 📘

| Keyword | Ý nghĩa | Ví dụ |
|---|---|---|
| `parent` | Quan hệ **cha–con** (master–detail). Khóa của cha là một phần khóa của con (`parentkey`) | Order header – Order line |
| `reference` | **Khóa ngoại**: giá trị phải tồn tại ở entity đích | Movie.CountryCode → IsoCountry |
| `viewreference` | Tham chiếu ở **mức view**, không kiểm tra khi lưu 🧠 | Join thêm thông tin để hiển thị |

Cú pháp 📘:
```
reference Name ToEntity(Attributes) [DeleteBehaviour] ( { [PropertyArray] [DbReferenceKeys] [UseDefinitions] } | ; )
parent    Name ToEntity(Attributes) [DeleteBehaviour] ( { ... } | ; )
```
```
associations {
   parent     IsoCountry IsoCountry(CountryCode)/CASCADE { }
   reference  ItemIdRef  MovieItem(MovieId)/NOCHECK { }
}
```

### 13.2 Delete behaviour 📘
Phần này do system service `Reference_SYS` điều khiển. Nó quy định chuyện gì xảy ra với các bản ghi đang tham chiếu khi bản ghi **đích** bị xóa.

| Giá trị | Hành vi |
|---|---|
| *(mặc định)* **RESTRICT** | Không cho xóa nếu còn bản ghi tham chiếu, sẽ báo lỗi |
| **CASCADE** | Xóa luôn các bản ghi tham chiếu. Hay dùng cho `parent` |
| **NOCHECK** | Tắt kiểm tra ngầm định |
| **CUSTOM** | Dùng method kiểm tra hoặc xử lý riêng (chkPL / doPL) |

### 13.3 Kiểm tra tồn tại khi lưu 🧠
Với `reference`, code sinh ra tự gọi `<TargetEntity>_API.Exist(...)` khi insert/update, nên **không cần viết tay**.

---

## 14. Enumeration

> 💡 **Nói đơn giản**
> - **Enumeration** = danh sách giá trị cố định, giống `enum` trong C#. Ví dụ Thể loại phim: Action, Comedy, Drama.
> - Mỗi giá trị có **2 "bộ mặt"**:
>   - **db value**: thứ lưu trong bảng, cố định, ví dụ `DRAMA`.
>   - **client value**: chữ hiển thị cho người dùng, có thể được dịch sang ngôn ngữ khác.
> - Trong code luôn so sánh bằng **db value**, vì chữ hiển thị sẽ đổi theo ngôn ngữ.

### 14.1 Cú pháp 📘
```
enumerationname Season;
component       APPS8;

codegenproperties {
   TitleText "Yearly season";
}

values {
   value Spring;
   value Summer;
   value Autumn;
   value Winter;
}

subsets {
   subset Warm (Spring,Summer,Autumn);
}
```
- `values`: danh sách đầy đủ các giá trị.
- `subsets` (tùy chọn): nhóm con của các giá trị.
- Dùng trong entity: `public Season ENUMERATION(Season) AMIUL;`

### 14.2 Db value và Client value 🧠

| Dạng | Ví dụ | Dùng ở đâu |
|---|---|---|
| **Db value** | `SPRING` (cần xác nhận cách viết hoa/thường thật) | Lưu trong bảng. **Code PL/SQL luôn so sánh bằng db value** |
| **Client value** | `Spring`, có thể được dịch theo ngôn ngữ | Hiển thị cho người dùng |

- Package sinh ra (`Season_API`) có các hàm như `Decode` (db sang client), `Encode` (client sang db), `Exist`/`Exist_Db`.
- View có cả cột `SEASON` (client) và `SEASON_DB` (db).

> ⚠️ **Không** so sánh với client value, vì client value thay đổi theo ngôn ngữ.

---

## 15. State machine

> 💡 **Nói đơn giản**
> - **State machine** = **vòng đời** của một bản ghi, ví dụ Phim: *Lên kế hoạch → Đang sản xuất → Đã phát hành*.
> - Bạn khai báo:
>   - Có những **trạng thái** nào.
>   - **Sự kiện** nào chuyển từ trạng thái này sang trạng thái kia (ví dụ bấm "Phát hành").
>   - **Điều kiện** để được chuyển.
> - Luật: **không được sửa thẳng cột trạng thái**. Phải "bấm sự kiện", để các điều kiện và hành động đi kèm được chạy. Giống bắt buộc gọi `order.Release()` thay vì gán `order.Status = Released`.

### 15.1 Khái niệm 📘
- Entity có thể có **máy trạng thái hữu hạn**, gồm các state và các **event** chuyển từ state này sang state khác.
- State lưu ở cột **`ROWSTATE`** trong bảng, và hiện là **`OBJSTATE`** trong view.
- Event thường được sinh thành **method trong package**. Bộ máy xử lý thực sự là method **`Finite_State_Machine___`**.

### 15.2 Cú pháp 📘
```
states {
   startstate {
      always transitionTo ForHire;            -- state khởi tạo khi insert
   }
   state ForHire {
      on BadRating transitionTo Retired;      -- event BadRating
   }
   endstate Retired { }                        -- state cuối
}
```
- State đầy đủ: `state Name { PropertyArray EntryActions Transitions ExitActions }`.
- Transition có điều kiện: `on GoAhead [HasFunds AND HasProducer] transitionTo PreProduction;`

| Thành phần | Ý nghĩa |
|---|---|
| `on <Event>` | Tên event |
| `[Điều kiện]` | Nối bằng `AND`. 🧠 Mỗi điều kiện ứng với một **function boolean viết trong `.plsql`** |
| `transitionTo <State>` | State đích |
| Entry/Exit actions | Logic chạy khi vào hoặc ra khỏi state. 🧠 Là các procedure trong `.plsql` |
| `superstate` / `substate` | State lồng nhau, dùng khi nhiều state chung event |

### 15.3 Dùng trong code 🧠
- Event sinh ra method dạng `Go_Ahead__(info_, objid_, objversion_, attr_, action_)`. Client gọi event qua action của projection.
- Lấy state hiện tại: `Movie_API.Get_Objstate(movie_id_)`.
- ⚠️ **Không UPDATE thẳng cột `ROWSTATE`**. Luôn đi qua event để điều kiện và entry/exit action được chạy.
- Rule "chỉ được sửa khi đang ở state X": viết trong `Check_Update___` và kiểm tra `oldrec_.rowstate`.

---

## 16. CRUD: code sinh ra và luồng xử lý

> 💡 **Nói đơn giản**
> - Package `<Entity>_API` sinh ra có sẵn đầy đủ thêm/sửa/xóa/đọc. Bên trong, mỗi thao tác đi qua **một dây chuyền các bước cố định**:
>   - **Thêm:** nhận dữ liệu → kiểm tra (`Check_Insert___`) → ghi (`Insert___`)
>   - **Sửa:** kiểm tra (`Check_Update___`) → ghi (`Update___`)
> - Bạn muốn thêm luật thì **chen vào đúng một bước** của dây chuyền bằng `@Override`, thay vì viết lại cả dây chuyền.
> - Đuôi gạch dưới cho biết **ai được gọi**: không gạch = ai cũng gọi được; `__` = dành cho framework; `___` = chỉ dùng nội bộ package.

### 16.1 Quy ước hậu tố method 📘🧠

| Hậu tố | Mức truy cập | Ví dụ |
|---|---|---|
| (không có) | **Public**: package khác gọi được | `Get`, `Exist`, `Get_Title` |
| `_` | **Protected** | |
| `__` | **Private**: framework/client gọi. 📘 Static Code Analyzer cảnh báo nếu **package khác** gọi | `New__`, `Modify__`, `Remove__` |
| `___` | **Implementation**: chỉ dùng trong package body. **Đây là các điểm thường `@Override`** | `Check_Insert___`, `Insert___` |

### 16.2 Các method sinh ra trong `<Entity>_API` 🧠

| Nhóm | Method | Mục đích |
|---|---|---|
| Public: đọc | `Get(key)` → `Public_Rec` | Đọc cả bản ghi |
| | `Get_<Attr>(key)` | Đọc một cột |
| | `Exist(key)` | **Báo lỗi** nếu không tồn tại |
| | `Get_Objstate(key)` | Đọc state |
| Private: ghi | `New__(info_, objid_, objversion_, attr_, action_)` | Tạo mới |
| | `Modify__(...)` / `Remove__(...)` | Sửa / Xóa |
| Implementation | `Prepare_Insert___` | Gán giá trị mặc định |
| | `Unpack___` | Chuyển `attr_` thành `newrec_` + `indrec_` |
| | `Check_Common___` | Validate **chung** cho insert và update |
| | `Check_Insert___` / `Check_Update___` / `Check_Delete___` | Validate riêng từng thao tác |
| | `Insert___` / `Update___` / `Delete___` | Thực thi DML |
| | `Check_Exist___` | Kiểm tra tồn tại, trả về boolean |
| | `Lock_By_Keys___` / `Get_Object_By_Keys___` | Khóa dòng, đọc record nội bộ |

### 16.3 Tham số `action_` 🧠

| Giá trị | Ý nghĩa |
|---|---|
| `'PREPARE'` | Chỉ lấy giá trị mặc định (gọi `Prepare_Insert___`) |
| `'CHECK'` | Chỉ validate, không ghi |
| `'DO'` | Validate và ghi |

### 16.4 Luồng xử lý 🧠
```
INSERT:  New__ ─► Unpack___ ─► Check_Insert___ ─► (Check_Common___) ─► Insert___
                                   ▲ flag M/I, reference Exist, enum Exist được kiểm tra ở đây

UPDATE:  Modify__ ─► Lock ─► Unpack___ ─► Check_Update___ ─► (Check_Common___) ─► Update___
                                              ▲ flag U, OBJVERSION (optimistic lock)

DELETE:  Remove__ ─► Lock ─► Check_Delete___ (Reference_SYS: RESTRICT/CASCADE…) ─► Delete___
```

### 16.5 `attr_` và `indrec_` 🧠
- **`attr_`**: chuỗi chứa các cặp tên = giá trị. Thao tác bằng `Client_SYS`:
  ```sql
  Client_SYS.Clear_Attr(attr_);
  Client_SYS.Add_To_Attr('TITLE', 'Inception', attr_);
  title_ := Client_SYS.Get_Item_Value('TITLE', attr_);
  ```
- **`indrec_`** (Indicator record): mỗi attribute có một cờ boolean cho biết attribute đó **có được truyền hoặc thay đổi** trong lần gọi này không. Dùng để chỉ validate khi field thật sự thay đổi:
  ```sql
  IF indrec_.release_date THEN ... END IF;
  ```

### 16.6 Ví dụ tạo bản ghi 🧠
> Đoạn này dùng được trong **test block / SQL script**. Nếu viết trong **package khác**, gọi `New__` sẽ bị cảnh báo. Khi đó nên viết một method public trong package của entity đích để bọc lời gọi.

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

---

## 17. Business rules: viết ở đâu, viết thế nào

> 💡 **Nói đơn giản**
> - Trước khi viết code cho một luật, hãy tự hỏi theo thứ tự:
>   1. Dùng **công tắc** (flag) được không?
>   2. Dùng **khóa ngoại** (reference) được không?
>   3. Dùng **enum** hoặc **state** được không?
> - Chỉ khi cả ba đều không được mới viết code `@Override`. Ví dụ "ngày kết thúc ≥ ngày bắt đầu" thì viết trong `Check_Common___`.
> - Báo lỗi luôn theo dạng `'MÃLỖI: Nội dung'` để hệ thống dịch được, giống việc API của dự án trả `messageKey` cho FE dịch.

### 17.1 Chọn chỗ đặt rule

| Loại rule | Cách làm | Cần code? |
|---|---|---|
| Bắt buộc nhập, không được sửa | **Flag** `M`, `U`/`-` | Không |
| Giá trị phải tồn tại ở bảng khác | **reference** | Không |
| Giá trị trong danh sách cố định | **enumeration** | Không |
| Không cho xóa khi còn dữ liệu con | Delete behaviour **RESTRICT** (mặc định) | Không |
| Thứ tự trạng thái, điều kiện chuyển | **state machine** + condition function | Ít |
| Ràng buộc giữa các field, áp dụng cho cả tạo và sửa | `@Override Check_Common___` | Có |
| Chỉ khi tạo | `@Override Check_Insert___` | Có |
| Chỉ khi sửa (ví dụ chỉ sửa khi state = Planned) | `@Override Check_Update___` | Có |
| Giá trị mặc định cho form | `@Override Prepare_Insert___` | Có |
| Tác động phụ sau khi lưu | `@Override Insert___`/`Update___`, viết **sau** `super(...)` | Có |
| Logic dùng chung, không gắn bảng | **Utility** | Có |

**Nguyên tắc:** cái gì khai báo được bằng model thì **đừng viết code**.

### 17.2 Mẫu `@Override` 🧠
> ⚠️ Signature dưới đây chỉ để minh họa. **Hãy copy chính xác từ package Core đã sinh.**

```sql
@Override
PROCEDURE Check_Common___ (
   oldrec_ IN     movie_tab%ROWTYPE,
   newrec_ IN OUT movie_tab%ROWTYPE,
   indrec_ IN OUT Indicator_Rec,
   attr_   IN OUT VARCHAR2 )
IS
BEGIN
   super(oldrec_, newrec_, indrec_, attr_);   -- để framework kiểm tra flag/reference trước
   IF indrec_.budget AND newrec_.budget < 0 THEN
      Error_SYS.Record_General(lu_name_, 'NEGBUDGET: Budget cannot be negative.');
   END IF;
END Check_Common___;

@Override
PROCEDURE Check_Update___ (
   oldrec_ IN     movie_tab%ROWTYPE,
   newrec_ IN OUT movie_tab%ROWTYPE,
   indrec_ IN OUT Indicator_Rec,
   attr_   IN OUT VARCHAR2 )
IS
BEGIN
   IF oldrec_.rowstate != 'Planned' AND indrec_.title THEN
      Error_SYS.Record_General(lu_name_, 'TITLELOCKED: Title can only be changed in state Planned.');
   END IF;
   super(oldrec_, newrec_, indrec_, attr_);
END Check_Update___;
```

### 17.3 Báo lỗi đúng chuẩn
- Dùng **`Error_SYS`**, không dùng `RAISE_APPLICATION_ERROR` trực tiếp 🧠:
  - `Error_SYS.Record_General(lu_name_, 'KEY: message :P1', p1_)`
  - `Error_SYS.Check_Not_Null(lu_name_, 'COLUMN', value_)`
- 📘 Message phải theo dạng **`KEY: text`** (label, dấu `:`, rồi text) để translation scanner nhận ra. Sai format là lỗi **critical**. Ví dụ: `'NEWDISTR: No valid members in distributionlist.'`
- `KEY` viết hoa và duy nhất trong entity. `:P1`, `:P2`… là tham số 🧠.
- Thông báo không chặn (warning/info): dùng `Client_SYS.Add_Info(...)` 🧠.

---

## 18. Chuẩn code PL/SQL và annotation

> 💡 **Nói đơn giản**
> - IFS có **quy ước viết code** riêng, giống ESLint rule của dự án. Static Code Analyzer sẽ bắt lỗi nếu bạn vi phạm. Ví dụ:
>   - Tên biến có `_` ở cuối.
>   - Không tự `COMMIT`.
>   - Không gọi thẳng SQL động khi chưa được duyệt.
> - **Annotation** (các dòng bắt đầu bằng `@`) là "nhãn dán" lên method, để báo cho framework biết cách xử lý method đó. Ví dụ `@Override` = mở rộng method gốc; `@UncheckedAccess` = không cần kiểm tra quyền.

### 18.1 Chuẩn bắt buộc

| Chuẩn | Quy tắc | Ví dụ | Nguồn |
|---|---|---|---|
| Tên biến, tham số | chữ thường + **`_` ở cuối** | `order_no_`, `limit_` | 📘 |
| Hằng số | CHỮ HOA, không có `_` ở cuối | `SATURDAY` | 📘 |
| Độ dài tên | ≤ 30 ký tự | | 📘 |
| `END` của method | Trùng tên method | `END Check_Insert___;` | 📘 |
| Gọi method `__` của package khác | ❌ | | 📘 |
| Prefix `IFSAPP.` khi gọi DB | ❌ | `IFSAPP.Movie_API.Get(...)` | 📘 |
| So sánh NULL | Dùng `IS NULL`, không dùng `= NULL` | | 📘 |
| Đếm dòng | Dùng `count(*)`, không dùng `count(1)` | | 📘 |
| Chuỗi có ký tự ngoài ASCII trong code | ❌ (phải đi qua translation) | | 📘 |
| `COMMIT` / `ROLLBACK` | ❌, trừ khi có `@ApproveTransactionStatement(<ngày>,<chữ ký>)` | | 📘 |
| SQL động | Phải có `@ApproveDynamicStatement` | | 📘 |
| `General_SYS.Init_Method` | ❌ **không bao giờ** viết trong `.plsql` (framework tự sinh) | | 📘 |
| Biến hoặc hằng global | Tránh. Nếu cần phải được approve | | 📘 |
| Gọi method framework dành cho model inheritance | ❌ (critical) | | 📘 |

```sql
@ApproveTransactionStatement(2026-10-06,nmin)     -- 📘 rất hiếm khi cần (ví dụ background job)
COMMIT;
```

### 18.2 Danh sách annotation 📘

| Nhóm | Annotation |
|---|---|
| **LayerControl** | `@Final`, `@Override`, `@Overtake`, `$SEARCH` |
| **Security** | `@SecurityCheck`, `@SecurityCheckIfNotNull`, `@UncheckedAccess`, `@ReadOnlyAccess`, `@ServerOnlyAccess`, `@ApproveDynamicStatement`, `@ProjectAccessCheck`, `@ProjectAccessFilter`, `@RmcomAccessCheck` |
| **UsageControl** | `@Deprecated`, `@DynamicComponentDependency`, `@DynamicDependency`, `@ApproveGlobalVariable`, `@ApproveTransactionStatement`, `@AllowTableOrViewAccess`, `@IgnoreTableOrViewAccess`, `@IgnoreCursorWhereClause`, `@IgnoreMissingMethodDef`, `@IgnoreMissingSysInit`, `@ExcludeValidityViewComment`, `@UpdateAnalyzer` |

### 18.3 Gọi sang component có thể chưa được cài 📘
```sql
-- Cách 1: annotation trên cả method (hỗ trợ AND / OR / NOT / ngoặc)
@DynamicComponentDependency PROJ AND INVENT
PROCEDURE My_New_Dependent_Code (...) IS ...

-- Cách 2 (🧠): conditional compilation trong thân method. BẮT BUỘC có $ELSE (thiếu là blocker 📘)
$IF Component_Proj_SYS.INSTALLED $THEN
   Project_API.Exist(project_id_);
$ELSE
   NULL;
$END
```
⚠️ 📘 **Không** đặt `@DynamicComponentDependency` trên method public, private hay protected, vì có thể gây lỗi deploy và làm build rất chậm.

### 18.4 Bảo mật trên method 📘
```sql
@SecurityCheck Company.UserAuthorized(company_)   -- lọc theo quyền company của user
FUNCTION Get_Balance (company_ IN VARCHAR2, ...) RETURN NUMBER IS ...

@UncheckedAccess                                    -- dùng trong view/SELECT, nơi gọi tự kiểm tra quyền
FUNCTION Decode (potential_no_ IN NUMBER) RETURN VARCHAR2 IS ...
```
- Các check có sẵn: `Company.UserAuthorized`, `Site.UserAuthorized`, `Employee.UserAuthorized`, `Component.ActiveCrud`, `Component.ActiveRead`…
- Projection là **đơn vị phân quyền**: Permission Set cấp quyền theo projection.

### 18.5 Unit test PL/SQL 📘
- Chuột phải file `.plsql`/`.plsvc` → **Create PL/SQL test file**. Lệnh này tạo file `.pltst`; một file chứa được nhiều test.
- Mock các phụ thuộc trong phần `USING`: `@Mock`, `@MockPackage`, `@MockTable`, `@MockCursor`, `@MockPassThrough`.
- Test **pass** khi biểu thức trong `ASSERT` ở phần `BEGIN` là TRUE.
- Chạy bằng chuột phải → **Run Test**.

---

## 19. Utility và Dbchange

> 💡 **Nói đơn giản**
> - **Utility** = package chỉ có hàm, **không có bảng**, giống một static helper class.
> - **Dbchange** = model dùng để khai báo thay đổi cấu trúc database khi nâng cấp, gần giống EF migration.

### 19.1 Utility 📘
Package **chỉ có logic, không có bảng**.
```
utilityname CalculationUtil;
component   APPS8;

codegenproperties {
   TitleText "Collection of calculation methods";
}
```
🧠 Sinh ra `Calculation_Util_API`. Logic viết trong `CalculationUtil.plsql`.

### 19.2 Dbchange 📘
- Cú pháp gồm 3 phần: `DbchangeName`, `DbchangeComponent` và `DbchangeLayerSpecification`.
- Dùng để khai báo thay đổi cấu trúc DB khi nâng cấp. Đây cũng là một trong các model mà `.ddlsource` có thể gắn vào (mục 7.2).

---

# Phần III — Projection & OData (DEV-03)

> 📖 **Tóm tắt cả phần bằng một câu chuyện**
> Entity Phim đã nằm trong database (Phần II), nhưng **màn hình web và hệ thống bên ngoài chưa dùng được**.
> 1. Bạn viết **một file `.projection`** để "mở cửa" Phim ra ngoài: cho xem, thêm, sửa, nhưng không cho xóa (mục 20–22).
> 2. Cần thêm **nút nghiệp vụ** "Phát hành phim", "Tính tổng ngân sách" → action và function (mục 24). Phần code của các nút này đặt trong `.plsvc` (mục 25).
> 3. IFS **tự sinh REST API** chuẩn OData. Bạn chỉ cần biết cách gõ URL để đọc, lọc, tạo, sửa (mục 26).
> 4. Cuối cùng là **cấp quyền** cho người dùng gọi API (mục 27).

> **Năng lực cần đạt:** Expose và thao tác business capability qua projection/API.
> Nói dễ hiểu: **biến entity (DEV-02) thành API** để màn hình web và hệ thống bên ngoài gọi được, rồi **gọi thử API đó** để đọc, tạo, sửa, xóa dữ liệu và chạy nghiệp vụ.

## 20. Projection là gì

> 💡 **Nói đơn giản**
> - Ở DEV-02 bạn đã có entity: bảng + package `Movie_API` nằm **trong database**. Nhưng trình duyệt hay hệ thống bên ngoài **không gọi thẳng PL/SQL được**.
> - **Projection = lớp API** đứng giữa. Nó quyết định **lộ ra những gì** (entity nào, cột nào, có được sửa/xóa không, có những nút nghiệp vụ nào), rồi IFS **tự sinh ra REST API chuẩn OData** cho phần đó.
> - So với .NET: projection ≈ **Controller + DTO**, nhưng bạn **khai báo** thay vì viết code. Framework tự sinh endpoint GET/POST/PATCH/DELETE.

### 20.1 Vị trí trong kiến trúc
```
 Trình duyệt (IFS Cloud Web, .client)      Hệ thống ngoài (tích hợp)
              │                                     │
              └──────────── HTTP / OData (REST) ────┘
                                   │
                 ┌─────────────────▼─────────────────┐
                 │ PROJECTION  MovieHandling          │  ← .projection (khai báo) + .plsvc (code tay)
                 │  entityset Movies, action, function│     sinh ra package MOVIE_HANDLING_SVC 🧠
                 └─────────────────┬─────────────────┘
                                   │ gọi
                 ┌─────────────────▼─────────────────┐
                 │ ENTITY  Movie_API (DEV-02)         │  ← business logic + validation
                 └─────────────────┬─────────────────┘
                                   ▼
                              MOVIE_TAB
```
- Projection thuộc sub-tier **Composite Services** (mục 2.1).
- **Một entity có thể nằm trong nhiều projection.** Mỗi projection phục vụ một mục đích, ví dụ một cái cho màn hình nhập liệu, một cái cho tích hợp.
- **Validation vẫn nằm ở entity.** Projection không lặp lại rule; mọi ghi dữ liệu qua projection vẫn chạy qua `Check_Insert___`… của entity.

### 20.2 Projection gồm 2 file

| File | Chứa gì | Giống .NET |
|---|---|---|
| `<Tên>.projection` | Khai báo: entityset, entity được lộ ra, cột, CRUD, action, function… | Định nghĩa Controller/route + DTO |
| `<Tên>.plsvc` | Code PL/SQL tay cho **action, function, virtual** | Thân method của controller/service |

Nếu projection chỉ dùng CRUD chuẩn thì **không cần `.plsvc`**.

### 20.3 Quy tắc đặt tên 📘

| Đối tượng | Quy tắc | Ví dụ |
|---|---|---|
| Projection | PascalCase, tối đa 80 ký tự, tránh viết tắt | `MovieHandling`, `CustomerOrderHandling` |
| Entityset | **Số nhiều**. Nếu số nhiều trùng số ít thì thêm `Set` | `Movies`, `ShopOrders`, `InvoiceSeriesSet` |
| Entity, query, entityset | **Không** thêm tiền tố/hậu tố `LOV`, `Query`, `Entity`, `Qry` | |
| Reference | Kết thúc bằng `Ref` | `CountryRef` |
| Array | Số nhiều, không thêm hậu tố `Arr` | `Actors`, `History` |
| Action | Động từ mô tả việc nó làm | `ReleaseMovie` |
| Function | Nói rõ nó trả về thông tin gì | `GetTotalBudget` |

---

## 21. Cấu trúc file `.projection`

> 💡 **Nói đơn giản**: file `.projection` gồm 3 phần, đọc từ trên xuống:
> 1. **Header**: tên, component, layer, mô tả. Giống `namespace` + `[Route]`.
> 2. **Main entry points**: các `entityset`. Đây là **"cửa vào"** mà URL trỏ tới, ví dụ `/Movies`.
> 3. **Chi tiết**: mỗi entity lộ ra những cột nào, có quan hệ gì, cho CRUD nào, có action/function nào.

### 21.1 Ví dụ đầy đủ (🧠 ghép từ các ví dụ trong reference; vị trí từng khối nên đối chiếu với projection Core thật)

```
projection MovieHandling;
component  <COMP>;
layer      Core;
description "Manage movies and their actors";
category   Users;                                -- 🧠 Users = dùng cho màn hình; Integration = dùng cho tích hợp

include fragment IsoCountryLovSelector;          -- 🧠 dùng lại fragment có sẵn (ví dụ một LOV)

------------------------------ MAIN ENTRY POINTS ------------------------------
entityset Movies for Movie;                      -- cửa vào: /Movies
entityset ReleasedMovies for Movie {             -- cửa vào thứ 2, chỉ lấy phim đã phát hành
   where = "objstate = 'Released'";
}

------------------------------- ENTITY DETAILS --------------------------------
@Override
entity Movie {
   crud = Create, Read, Update;                  -- KHÔNG cho Delete qua API này
   exclude attributes = CreatedBy;               -- 🧠 ẩn cột khỏi API (xem cú pháp ở mục 22.2)

   reference CountryRef(CountryCode) to IsoCountry(CountryCode);   -- quan hệ n-1 → $expand=CountryRef
   array     Actors(MovieId)        to MovieActor(MovieId);        -- quan hệ 1-n → $expand=Actors

   action ReleaseMovie {                          -- action BOUND: gắn với một dòng Movie
      enabled = [Objstate = "InProduction"];      -- 🧠 chỉ bật khi đang InProduction
   }
}

@Override
entity MovieActor {
   crud = Create, Read, Update, Delete;
}

---------------------------------- QUERIES ------------------------------------
query MovieGenreSummary {                          -- dữ liệu chỉ đọc, từ một câu SELECT/view
   from = "movie_genre_summary";
   keys = Genre;
   attribute Genre      Text;
   attribute MovieCount Number;
}

--------------------------------- FUNCTIONS -----------------------------------
function GetTotalBudget Number {                   -- function UNBOUND: chỉ đọc, trả về 1 số
   parameter Genre Text;
}

---------------------------------- ACTIONS ------------------------------------
action CopyMovie Number {                          -- action UNBOUND: thay đổi dữ liệu, trả về MovieId mới
   initialcheck implementation;                    -- 🧠 bắt buộc kiểm tra quyền cho action unbound
   parameter SourceMovieId Number;
   parameter NewTitle      Text;
}
```

### 21.2 Header 📘

| Dòng | Ý nghĩa |
|---|---|
| `projection Tên;` | Tên projection, cũng là tên trong URL |
| `component X;` | Component chứa projection |
| `layer Core;` / `layer Cust;` | Layer (mục 5) |
| `description "..."` | Mô tả |
| `category ...;` | Phân loại: dùng cho UI hay cho tích hợp (mục 27) |
| `include fragment X;` | Dùng lại một fragment |
| `@ApiDocProjection`, `@NotOverridable` | Annotation tùy chọn ở đầu file |

### 21.3 Các loại "nguồn dữ liệu" có thể khai báo 📘

| Khối | Dùng khi | Ghi/sửa được? | So với .NET |
|---|---|---|---|
| `entityset X for Entity` | Cửa vào cho một entity | Theo `crud` | Một route `api/movies` |
| `@Override entity X` | Chỉnh entity khi lộ qua projection (cột, CRUD, quan hệ, action) | Theo `crud` | DTO + quy tắc map |
| `entity X using Y` | Một "biến thể" của entity Y với tên khác, có thêm `where` | Theo `crud` | DTO thứ hai cho cùng entity |
| `singleton` | Cửa vào trả về **đúng một** bản ghi | | `GET api/settings` |
| `query` | Dữ liệu **chỉ đọc** từ SELECT/view (LOV, báo cáo nhỏ) | ❌ | Read model / view |
| `summary` | Tổng hợp chỉ đọc | ❌ | |
| `virtual` | Dữ liệu **tạm**, do developer tự xử lý ở server (dialog, assistant nhiều bước) | ✅ (tự code) | ViewModel lưu tạm trong session |
| `structure` | **Kiểu dữ liệu phức hợp** dùng làm tham số hoặc kết quả trả về | — | Class DTO thuần (không có bảng) |
| `enumeration` | Enum riêng của projection | — | `enum` |
| `function` | Thao tác **chỉ đọc**, trả về kết quả | ❌ | `GET` method có tham số |
| `action` | Thao tác **thay đổi dữ liệu** | ✅ | `POST` method |

---

## 22. EntitySet và entity trong projection

> 💡 **Nói đơn giản**
> - `entityset Movies for Movie;` nghĩa là "mở cửa `/Movies` cho entity `Movie`". Chỉ một dòng là có ngay API danh sách, xem chi tiết, tạo, sửa, xóa.
> - `@Override entity Movie { ... }` dùng để **chỉnh** entity đó **khi đi qua cửa này**: bớt cột, khóa không cho xóa, thêm quan hệ để lấy kèm dữ liệu liên quan, thêm nút nghiệp vụ.
> - Bản thân entity trong database **không bị đổi**. Chỉ "góc nhìn" qua API thay đổi.

### 22.1 Entityset 📘
```
entityset Activities for BusinessActivity;

entityset CompletedActivities for BusinessActivity {
   where = "completion_date IS NOT NULL";       -- điều kiện SQL, lọc sẵn ở server
}
```
- Một entity có thể có **nhiều entityset**, mỗi cái lọc khác nhau.
- `where` viết bằng **tên cột database** (snake_case), không phải tên attribute PascalCase.

### 22.2 Chỉnh entity: `@Override entity` 📘
```
@Override
entity IsoUnit {
   crud = Read;                          -- chỉ cho đọc
   exclude attributes = Description;     -- ẩn cột Description
}

@Override
entity ActiveIsoUnit using IsoUnit {     -- biến thể tên khác của IsoUnit
   where = "used_in_appl = TRUE";
}
```

### 22.3 `crud` — cho phép thao tác nào 📘

| Giá trị | Ý nghĩa |
|---|---|
| *(mặc định của entity)* | `Create, Read, Update, Delete` |
| *(mặc định của query/summary)* | `Read` |
| `crud = Read;` | Chỉ đọc |
| `crud = Create, Read, Update;` | Không cho xóa |

> ⚠️ `crud` chỉ **giới hạn thêm** ở mức API. Rule của entity (flag `U`, RESTRICT…) **vẫn luôn chạy**. Ví dụ `crud` cho Update nhưng attribute có flag không có `U` thì vẫn không sửa được cột đó.

### 22.4 Attribute trong projection 🧠📘
Có thể khai báo lại hoặc thêm attribute để đổi nhãn, bắt buộc, cho sửa hay không, hoặc tạo **cột tính toán**:
```
attribute Budget Number {
   label    = "Budget (USD)";
   required = [true];
   editable = [false];
}
attribute GenreDescription Text {
   fetch = "Movie_Genre_API.Decode(genre)";     -- 🧠 cột tính toán: giá trị lấy từ biểu thức SQL
}
```
- Kiểu dữ liệu trong projection 📘: `Text`, `Number`, `Integer`, `Date`, `Timestamp`, `Boolean`, `Enumeration(X)`…
- Cột `fetch` là cột **chỉ đọc**, không sửa được qua API.

### 22.5 Quan hệ: `reference` và `array` 📘

| Khai báo | Quan hệ | Ví dụ | Dùng trong OData |
|---|---|---|---|
| `reference XRef(cột) to Entity(cột)` | **n–1**: dòng này trỏ tới **một** dòng khác | `reference UnitcodeRef(Unitcode) to IsoUnit(UnitCode);` | `$expand=UnitcodeRef` để lấy kèm |
| `array Xs(cột) to Entity(cột)` | **1–n**: dòng này có **nhiều** dòng con | `array History(ActivityNo) to BusinessActivityHistory(ActivityNo);` | `$expand=History`, hoặc URL `/Movies(1)/Actors` |

> So với EF: `reference` ≈ navigation property đơn (`movie.Country`), `array` ≈ collection (`movie.Actors`), `$expand` ≈ `.Include()`.

---

## 23. Query, Virtual và Structure

> 💡 **Nói đơn giản**
> - **Query** = "cửa sổ chỉ để xem". Dữ liệu lấy từ một câu SELECT hoặc view, ví dụ danh sách để chọn (LOV) hoặc một bảng tổng hợp nhỏ. Không ghi được.
> - **Virtual** = "bảng nháp tạm". Dùng cho dialog hoặc assistant nhiều bước: người dùng nhập dần, khi bấm xác nhận thì code của bạn mới ghi thật vào entity.
> - **Structure** = "gói dữ liệu". Một kiểu gom nhiều trường để làm tham số hoặc kết quả trả về của action/function. Không có bảng.

### 23.1 Query 📘
```
query MaintenanceObject {
   from = "maintenance_object_lov";   -- view hoặc bảng nguồn
   keys = Contract, MchCode;          -- khóa (bắt buộc để OData định danh từng dòng)
   attribute Contract Text;
   attribute MchCode  Text;
   attribute MchName  Text;
}
```
- Query **chỉ đọc**.
- Với các entity được tham chiếu (`reference`), IFS **thường tự sinh** query. Chỉ cần tự viết khi muốn đổi thuộc tính.

### 23.2 Virtual 📘
```
virtual DraftSheet {
   keys = SheetId;
   attribute SheetId   Text;
   attribute SheetName Text;
   attribute Status    Text;
}

virtual DraftSheet extends CustomerOrder {      -- virtual dựa trên entity có sẵn, thêm cột
   attribute ExpectedRevenue Number;
}
```
- Hành vi của virtual do **developer tự viết ở server** (trong `.plsvc`).
- Bản `extends` còn sinh thêm các method PL/SQL hỗ trợ chuyển dữ liệu qua lại giữa virtual và entity.
- 🧠 Hay dùng cho **assistant** (màn hình nhiều bước) và **dialog**. Phần này sẽ gặp lại ở DEV-05.

### 23.3 Structure 📘
```
structure DiaryDay {
   attribute DayDate        Date;
   attribute ScheduledHours Number;
   attribute IsConfirmed    Boolean;
}
```
- Dùng làm **kiểu trả về** (`function GetDiary List<Structure(DiaryDay)>` 🧠) hoặc **kiểu tham số** của action.
- Có thể chứa `reference` và dữ liệu chi tiết.

---

## 24. Action và Function

> 💡 **Nói đơn giản**
> - CRUD chuẩn chỉ là "lưu bản ghi". Nhưng nghiệp vụ thật còn có **các nút bấm** như "Phát hành", "Sao chép", "Tính tổng"… Đó là action và function.
> - **Function = câu hỏi**: chỉ **đọc và trả lời**, không bao giờ sửa dữ liệu. Gọi bằng **GET**.
> - **Action = mệnh lệnh**: **làm thay đổi** dữ liệu. Gọi bằng **POST**. Chạy xong, IFS **tự commit** (hoặc tự rollback nếu lỗi).
> - **Bound** = gắn với **một dòng cụ thể** ("phát hành phim số 1"). **Unbound** = đứng độc lập ("sao chép phim X thành phim mới").

### 24.1 So sánh

| | Function | Action |
|---|---|---|
| Thay đổi dữ liệu | ❌ Không bao giờ | ✅ Có |
| HTTP | GET | POST |
| Transaction | Không ghi | **Tự động commit hoặc rollback** sau khi chạy 📘. ⚠️ Không viết `COMMIT`/`ROLLBACK` trong code |
| Ví dụ | `GetTotalBudget`, kiểm tra tồn kho | `ReleaseMovie`, `CopyMovie` |
| Giống .NET | `[HttpGet]` | `[HttpPost]` |

### 24.2 Bound và Unbound 📘

| | Bound | Unbound |
|---|---|---|
| Khai báo | **Bên trong** khối `entity` | Ở phần chính của projection |
| Gắn với | Một bản ghi (khóa là tham số đầu tiên, **không cần khai báo**) | Không gắn bản ghi nào |
| Bảo mật | Dùng lại kiểm tra quyền đọc của framework | **Phải có `initialcheck`** |
| Khuyến nghị | ✅ **Ưu tiên dùng** | Chỉ khi thật sự không gắn được với một bản ghi |

### 24.3 Cú pháp 📘
```
-- Action bound (bên trong entity)
action ReleaseAllDetails {
   enabled = [ObjState != "Released"];     -- điều kiện để nút được bật trên UI
}

-- Function unbound trả về danh sách
function ListDays List<Date> {
   parameter UseWeekdays Boolean;
}
```

| Thành phần | Ý nghĩa |
|---|---|
| `action Tên [KiểuTrảVề]` / `function Tên KiểuTrảVề` | Kiểu trả về có thể là `Number`, `Text`, `Structure(X)`, `Entity(X)`, `List<...>`… 🧠 |
| `parameter Tên Kiểu;` | Tham số. 📘 Với bound, **khóa entity luôn là tham số đầu tiên và không khai báo** |
| `initialcheck ...;` | Kiểm tra quyền trước khi chạy. Bắt buộc với unbound 📘 |
| `enabled = [...]` | Điều kiện bật/tắt |
| `supportwarnings = [true];` | 🧠 Cho phép action trả cảnh báo để người dùng xác nhận |
| `ludependencies = X;` | 🧠 Khai báo entity bị thay đổi, để UI biết cần làm mới dữ liệu |

---

## 25. Viết code trong `.plsvc`

> 💡 **Nói đơn giản**: file `.projection` chỉ **khai báo tên nút**. Còn bấm nút thì làm gì, bạn viết trong `.plsvc`. Mỗi action/function/virtual có code tay sẽ là **một procedure/function trong `.plsvc`**, tên được Developer Studio quy định.
> Quy tắc vàng: **`.plsvc` mỏng, entity dày.** `.plsvc` chỉ nhận tham số rồi **gọi sang method public của entity**. Nghiệp vụ thật nằm ở `Movie_API` (DEV-02), để màn hình nào hay API nào gọi cũng dùng chung một logic.

### 25.1 Ví dụ 🧠
> ⚠️ Tên và signature chính xác do Developer Studio sinh ra. Khi tạo action/function mới, hãy để Developer Studio **báo thiếu method** hoặc **sinh stub**, rồi copy đúng signature. Ví dụ dưới chỉ minh họa ý tưởng.

```sql
-- MovieHandling.plsvc

-- Action BOUND ReleaseMovie: tham số đầu là key của entity
PROCEDURE Release_Movie___ (
   key_ IN Movie_Key )
IS
BEGIN
   Movie_API.Release(key_.movie_id);          -- gọi method PUBLIC của entity (viết trong Movie.plsql)
END Release_Movie___;

-- Function UNBOUND GetTotalBudget
FUNCTION Get_Total_Budget___ (
   genre_ IN VARCHAR2 ) RETURN NUMBER
IS
BEGIN
   RETURN Movie_API.Get_Total_Budget(genre_);
END Get_Total_Budget___;

-- Action UNBOUND CopyMovie (có initialcheck implementation → tự kiểm tra quyền)
PROCEDURE Copy_Movie___ ... ;
```

Vì sao gọi method **public** (`Movie_API.Release`) mà không gọi thẳng `Movie_API.Release__`? Vì `.plsvc` là **package khác**, gọi method private `__` sẽ bị Static Code Analyzer cảnh báo (mục 16.1).

### 25.2 Quy tắc khi viết `.plsvc`
- ❌ Không `COMMIT`/`ROLLBACK`. Framework tự làm sau mỗi action 📘.
- ❌ Không lặp lại validation đã có ở entity.
- ✅ Báo lỗi bằng `Error_SYS` như ở entity (mục 17.3). Lỗi sẽ được trả về client dạng **HTTP 400** kèm message.
- ✅ Action custom bắt buộc phải có code trong `.plsvc`. Thiếu thì khi gọi sẽ **lỗi lúc chạy** 📘.
- ✅ Projection Core muốn thêm code thì dùng `<Tên>-Cust.plsvc` + `@Override` / `@Overtake`, giống entity (mục 5).

---

## 26. OData: gọi projection qua REST API

> 💡 **Nói đơn giản**
> - **OData** là một **chuẩn đặt URL cho REST API**. Thay vì mỗi API tự đặt tham số kiểu `?page=1&sort=...`, OData quy định sẵn: lọc dùng `$filter`, chọn cột dùng `$select`, lấy kèm quan hệ dùng `$expand`…
> - IFS tự sinh API OData cho **mọi projection**. Bạn **không viết** Controller nào; chỉ cần biết **cách gõ URL**.
> - Muốn biết một projection có những gì, mở **`$metadata`**. Đó là "bản mô tả API" giống `swagger.json`.

### 26.1 Cấu trúc URL 📘🧠
```
https://<host>/main/ifsapplications/projection/v1/<Projection>.svc/<EntitySet>(<Khóa>)/<Array>?<tham số>
               └─┬─┘                                └────┬────┘     └───┬───┘ └──┬──┘
            main hoặc int (26.6)                  MovieHandling     Movies  (MovieId=1)
```

| Mục đích | URL |
|---|---|
| Danh sách cửa vào | `.../MovieHandling.svc/` |
| Mô tả API (giống swagger) | `.../MovieHandling.svc/$metadata` |
| Danh sách | `.../MovieHandling.svc/Movies` |
| Một bản ghi | `.../Movies(MovieId=1)` (khóa chuỗi để trong nháy đơn: `(OrderNo='A001')`; khóa nhiều cột: `(Key1='a',Key2=2)`) 📘 |
| Danh sách con | `.../Movies(MovieId=1)/Actors` |
| Danh sách mọi projection | `.../AllProjections.svc/Projections?$format=json` 📘 |

### 26.2 Tham số truy vấn (query options) 📘

| Tham số | Ý nghĩa | Ví dụ | Giống SQL/EF |
|---|---|---|---|
| `$filter` | Lọc | `$filter=Budget gt 1000 and Genre eq 'Drama'` | `WHERE` / `.Where()` |
| `$select` | Chọn cột | `$select=MovieId,Title` | `SELECT cột` / `.Select()` |
| `$expand` | Lấy kèm quan hệ | `$expand=Actors,CountryRef` | `JOIN` / `.Include()` |
| `$orderby` | Sắp xếp | `$orderby=Title desc` | `ORDER BY` |
| `$top`, `$skip` | Phân trang | `$top=50&$skip=100` | `LIMIT/OFFSET` / `.Take().Skip()` |

Phép so sánh trong `$filter`: `eq` (=), `ne` (≠), `gt` (>), `ge` (≥), `lt` (<), `le` (≤), `and`, `or`, `contains(Title,'abc')` 🧠.

> ⚠️ 📘 Không phải tính năng OData v4 nào cũng được hỗ trợ (`$count`, `$search`…), và không phải lúc nào cũng có `@odata.nextLink`. Nên phân trang bằng `$top/$skip`, và dừng khi trang trả về ít bản ghi hơn `$top`. Hãy thử trước trong API Explorer.
>
> ⚠️ 🧠 Giá trị enumeration trong OData có thể là identifier/client value, **không phải** db value (mục 14.2). Hãy kiểm tra trong `$metadata` và dữ liệu trả về.

### 26.3 CRUD bằng HTTP 📘

| Thao tác | HTTP | URL | Body |
|---|---|---|---|
| Đọc | `GET` | `/Movies`, `/Movies(MovieId=1)` | — |
| Tạo | `POST` | `/Movies` | JSON các cột. **Không** gửi khóa tự sinh |
| Sửa một phần | `PATCH` | `/Movies(MovieId=1)` | Chỉ các cột thay đổi + header `If-Match` |
| Thay toàn bộ | `PUT` | `/Movies(MovieId=1)` | Toàn bộ bản ghi |
| Xóa | `DELETE` | `/Movies(MovieId=1)` | Header `If-Match`. Chỉ được khi `crud` cho phép |

```http
POST /main/ifsapplications/projection/v1/MovieHandling.svc/Movies
Authorization: Bearer <token>
Content-Type: application/json

{ "MovieId": 2, "Title": "Interstellar", "Genre": "SciFi", "CountryCode": "US" }
```

### 26.4 ETag và If-Match: chống ghi đè 🧠📘

> 💡 **Nói đơn giản**: hai người cùng mở một bản ghi. Người A lưu trước. Nếu người B lưu sau mà không biết A đã sửa, B sẽ **ghi đè mất** thay đổi của A. ETag ngăn chuyện này: mỗi lần đọc, server trả kèm một "số phiên bản". Khi sửa phải gửi lại số đó; nếu đã cũ thì server từ chối.

- Mỗi bản ghi đọc về có trường `@odata.etag`. Giá trị này gắn với `OBJVERSION` của entity (mục 11.5).
- Khi `PATCH`/`DELETE`, gửi header `If-Match: <giá trị @odata.etag>`.
- ETag đã cũ thì server trả **412 Precondition Failed** 📘. Khi đó đọc lại bản ghi, gộp thay đổi rồi thử lại.

```http
PATCH .../MovieHandling.svc/Movies(MovieId=2)
If-Match: W/"Vy8iQUFBQ...=="
Content-Type: application/json

{ "Budget": 5000 }
```

### 26.5 Gọi action và function 📘🧠

| Loại | HTTP | URL |
|---|---|---|
| Action **unbound** | `POST` | `.../MovieHandling.svc/CopyMovie` + body JSON chứa tham số |
| Action **bound** | `POST` | `.../Movies(MovieId=1)/<tên action đầy đủ>` + body `{}` hoặc tham số |
| Function | `GET` | `.../MovieHandling.svc/GetTotalBudget(Genre='Drama')` |
| Nhiều thao tác một lần | `POST` | `.../MovieHandling.svc/$batch` (multipart) |

🧠 Với action bound, tên trong URL thường có dạng đầy đủ kèm namespace, ví dụ `IfsApp.MovieHandling.Movie_ReleaseMovie`. **Luôn lấy đúng tên trong `$metadata` hoặc API Explorer**, đừng tự đoán.

### 26.6 Xác thực, `/main` và `/int` 📘🧠
- IFS Cloud xác thực bằng **OAuth 2.0 / OpenID Connect** qua **IFS IAM**.
  - Tích hợp server-to-server: dùng **Client Credentials** với một service account.
  - Người dùng thật: dùng **Authorization Code**.
- Token endpoint lấy từ `/auth/realms/<Realm>/.well-known/openid-configuration` (🧠 nguồn thứ cấp). Token thường sống 1–2 giờ.
- Có 2 đường dẫn, **danh sách projection ở hai bên khác nhau**:
  - **`/main/`**: phục vụ UI.
  - **`/int/`**: phục vụ tích hợp. 🧠 Basic Auth chỉ dùng được ở `/int/` cho projection thuộc category Integration.
  - 📘 Gọi một projection UI qua `/int/` sẽ bị lỗi `MI_METADATA_NOTFOUND`.
- Debug: thêm `&odata-debug=json` vào URL để xem trace 📘.

### 26.7 Mã lỗi thường gặp 📘

| Mã | Nghĩa | Thường do | Cách xử lý |
|---|---|---|---|
| 400 | Dữ liệu không hợp lệ | Rule của entity (`Error_SYS`), sai kiểu dữ liệu | Đọc message lỗi trong body |
| 401 | Chưa xác thực | Thiếu token hoặc token hết hạn | Lấy token mới |
| 403 | Không có quyền | Token đúng nhưng user **chưa được grant projection** | Grant trong Permission Set (mục 27.1) |
| 404 | Không tìm thấy | Sai tên projection/entityset/khóa; gọi nhầm `/int/` | Kiểm tra `$metadata`, API Explorer |
| 412 | Xung đột phiên bản | ETag cũ | Đọc lại rồi thử lại |
| 429 | Gọi quá nhiều | Bị giới hạn tốc độ | Chờ rồi thử lại (theo `Retry-After`) |
| 500 | Lỗi server | Lỗi PL/SQL, DB | Xem log server |

---

## 27. Bảo mật, phân loại và tùy biến projection

> 💡 **Nói đơn giản**
> - **Projection là đơn vị cấp quyền.** Deploy xong, chỉ admin gọi được. User thường gọi sẽ bị **403** cho tới khi projection được **grant** vào Permission Set của họ.
> - Projection có **"độ ổn định" khác nhau**. Loại cho UI có thể đổi giữa các bản release. Loại cho tích hợp được IFS cam kết giữ ổn định. Khi tích hợp với hệ thống ngoài, hãy chọn loại ổn định.
> - Muốn **thêm cột hoặc nút** vào projection có sẵn của IFS: dùng file `-Cust.projection`, giống cách tùy biến entity ở DEV-02.

### 27.1 Cấp quyền 📘🧠
1. Mở **Permission Sets** trong Solution Manager.
2. Thêm projection vào permission set (🧠 có thể grant **toàn bộ** hoặc **chỉ đọc**, và grant từng action).
3. Gán permission set cho user hoặc service account.

Dấu hiệu quen thuộc của việc **quên grant**: admin gọi được nhưng user thường bị 403 📘.

### 27.2 Phân loại projection 📘

| Phân loại | Ý nghĩa | Dùng cho |
|---|---|---|
| **Standard** (projection cho UI) | Có thể **thay đổi giữa các release** mà không báo trước. Đây là phần lớn trong khoảng 5.800 projection | Màn hình IFS Cloud Web |
| **Integration** (category) | Endpoint ổn định cho tích hợp | Hệ thống ngoài |
| **Premium** (API class) | Ổn định, **có cam kết tương thích ngược** | Tích hợp quan trọng |

Xem trong **API Explorer** (Solution Manager → Integration → API Explorer). Thêm cột "API Class" để lọc. Phần này học kỹ ở DEV-04.

### 27.3 Tùy biến projection ở layer Cust 📘🧠
```
-- MovieHandling-Cust.projection   (hoặc <ProjectionCore>-Cust.projection)
@Override
entity Movie {
   attribute CPriority Number;                                  -- lộ thêm cột tùy biến từ Lab 02.6
   action    RecalculatePriority;                               -- thêm nút mới
}
```
- 📘 **Custom field chỉ xuất hiện trong OData nếu được khai báo trong `-Cust.projection`.** Thêm cột vào entity (DEV-02) thôi là chưa đủ.
- Code cho action mới viết ở `<Tên>-Cust.plsvc`.
- 📘 Từ 23R1, Solution Manager có trợ lý **Custom Projection** (low-code). Cân nhắc dùng trước khi viết code (DEV-07).

### 27.4 Tóm tắt: từ entity đến API dùng được

```
1. Entity đã deploy (DEV-02)
2. Viết .projection (entityset + @Override entity + action/function)
3. Viết .plsvc nếu có action/function/virtual
4. Generate → Deploy projection
5. Grant projection vào Permission Set
6. Gọi thử: $metadata → GET → POST → PATCH (If-Match) → action
7. Static Code Analysis + commit
```

---

# Phần IV — API Explorer & Integration (DEV-04)

> **Năng lực cần đạt:** Discover API và tích hợp hệ thống ngoài.
>
> 📖 **Tóm tắt cả phần bằng một câu chuyện**
> Một công ty có hệ thống web bán hàng riêng và muốn **đẩy đơn hàng vào IFS** mỗi khi có khách đặt.
> 1. Việc đầu tiên: **tìm xem IFS có sẵn API nào** để tạo đơn hàng. Bạn mở **API Explorer** (mục 29).
> 2. Tìm được rồi, bạn **tải bản mô tả API** (OpenAPI) để biết gửi gì, nhận gì (mục 30).
> 3. Hệ thống web cần **một "tài khoản máy"** để đăng nhập vào IFS mà không cần người gõ mật khẩu. Đó là **IAM client + service user** (mục 31).
> 4. Có lúc gọi API sẽ lỗi: dữ liệu sai, hết hạn token, IFS đang bảo trì… Bạn phải **đọc được lỗi** (mục 32) và biết **lỗi nào nên thử lại, lỗi nào không** (mục 33).
> 5. Khi có sự cố, bạn cần **log** để biết chuyện gì đã xảy ra (mục 34).
> 6. Đôi khi chiều ngược lại: **IFS cần gọi ra hệ thống ngoài** (mục 35).
>
> DEV-03 dạy **tạo** API. DEV-04 dạy **tìm, hiểu và dùng** API một cách an toàn, ổn định từ hệ thống bên ngoài.

## 28. Tích hợp với IFS: bức tranh chung

> 💡 **Nói đơn giản**: tích hợp có **2 chiều**.
> - **Chiều vào (inbound)**: hệ thống ngoài gọi **vào** IFS, qua **REST API của projection** (DEV-03). Đây là trọng tâm của DEV-04.
> - **Chiều ra (outbound)**: IFS gọi **ra** hệ thống ngoài, qua **IFS Connect**, Workflow hoặc Event Action.
> - So với dự án .NET: inbound giống việc FE gọi BE API; outbound giống việc BE dùng `HttpClient` gọi sang dịch vụ bên thứ ba.

```
                   CHIỀU VÀO (inbound)                                CHIỀU RA (outbound)
 Hệ thống ngoài ── OAuth2 token ──► /main hoặc /int ──► Projection     IFS ──► IFS Connect (REST/File/FTP/Mail…) ──► Hệ thống ngoài
 (web shop, CRM,     (mục 31)        (mục 26.6)          (DEV-03)          (mục 35)
  middleware…)
```

### 28.1 Các cách tích hợp 📘🧠

| Cách | Chiều | Dùng khi | Học ở |
|---|---|---|---|
| **REST/OData qua projection** | Vào | Hệ thống ngoài đọc/ghi dữ liệu IFS theo thời gian thực | DEV-03, DEV-04 |
| **IFS Connect** (connector REST, File, FTP, SFTP, Mail, HTTP) | Ra (và vào) | Gửi hoặc nhận message, file theo luồng có routing rule | mục 35 |
| **Workflow / Event Action** | Ra | Khi có sự kiện trong IFS thì gọi một API ngoài | DEV-06 |
| **Data Migration** | Vào | Nạp dữ liệu số lượng lớn một lần | ngoài phạm vi |

### 28.2 Chọn projection nào để tích hợp
- ⚠️ Projection **Standard** (dùng cho màn hình) có thể **đổi giữa các bản release** 📘. Tích hợp viết dựa trên nó có thể **vỡ sau khi nâng cấp**.
- Ưu tiên theo thứ tự:
  1. **API Class Premium**: có cam kết tương thích ngược 📘.
  2. **Category Integration** 📘.
  3. Projection tự viết, đặt category Integration (DEV-03).
- Ghi lại trong tài liệu tích hợp: **dùng projection nào, thuộc class gì, kiểm tra lại sau mỗi lần nâng cấp release.**

---

## 29. API Explorer: "danh bạ" API của IFS

> 💡 **Nói đơn giản**: IFS có khoảng **5.800 projection** 📘. Không ai nhớ hết. **API Explorer** là màn hình trong IFS giúp **tìm, đọc tài liệu và thử gọi** các API này. Giống **Swagger UI** của dự án, nhưng chứa toàn bộ API của IFS.

### 29.1 Mở API Explorer 📘
- Đường dẫn: **Solution Manager → Integration → API Explorer**.
- Mỗi dòng là **một projection**.
- Dùng **Column Chooser** để thêm các cột như **API Class**.
- Có thể lọc, ví dụ `Categories eq 'Integration'` hoặc `API Class eq 'Premium'`.

### 29.2 Trong API Explorer làm được gì 📘🧠

| Việc | Cách làm | Kết quả |
|---|---|---|
| Tìm projection | Lọc theo tên, category, API class | Biết tên projection để đưa vào URL |
| Đọc tài liệu | Chọn projection → **Documentation → API Doc** 📘 | Trang mô tả từng endpoint: tham số, body, response (giống Swagger UI) |
| Tải OpenAPI | Nút **OpenAPI v3** 📘 | File JSON, import được vào Postman (mỗi lần **một** projection) 📘 |
| Tìm realm/URL đăng nhập | API Doc → một endpoint → **AUTHORIZATIONS** → Connect URL 📘 | `.../auth/realms/<realm>/protocol/openid-connect/auth` |
| Thử gọi | 🧠 Từ trang API Doc, gọi bằng chính user đang đăng nhập | Xem response thật |

### 29.3 Từ một màn hình, tìm ra projection nó dùng 📘
Thường gặp: người dùng nói "tôi muốn làm qua API giống hệt việc tôi làm trên màn hình X".
1. Mở màn hình X trong IFS Cloud Web.
2. Bật **debug console**: bấm vào tên user ở góc phải → **Debug** → **Enable debug console**.
3. Tab **Page Info**: xem **projection và entity** của màn hình.
4. Tab **Server invokes**: xem **các lời gọi OData** mà màn hình gửi đi (URL, body), và **câu SQL** tương ứng.
5. Hoặc dùng tab **Network** trong Chrome DevTools: lọc theo `projection/v1`.
6. Đưa tên projection vào API Explorer để đọc tài liệu.

> 💡 Mẹo: **thao tác một lần trên màn hình rồi copy đúng request** trong Server invokes/Network là cách nhanh nhất để biết API cần gửi gì.

---

## 30. Metadata và OpenAPI

> 💡 **Nói đơn giản**: mỗi projection có **2 bản mô tả** cùng một nội dung, chỉ khác "ngôn ngữ":
> - **`$metadata`** (OData, dạng XML): **chi tiết nhất**. Có đủ kiểu dữ liệu, khóa, quan hệ, action/function, enum.
> - **OpenAPI** (JSON): định dạng phổ biến mà **Postman, Swagger, các công cụ sinh code** đều đọc được.
>
> So với dự án: `swagger.json` của bsn-sale-api chính là một file OpenAPI.

### 30.1 Lấy ở đâu 📘🧠

| Bản mô tả | Cách lấy |
|---|---|
| `$metadata` | `GET .../<Projection>.svc/$metadata` |
| OpenAPI | Nút **OpenAPI v3** trong API Explorer 📘, hoặc 🧠 endpoint `.../<Projection>.svc/$openapi` |
| Danh sách projection | `GET .../AllProjections.svc/Projections` 📘 |

### 30.2 Đọc `$metadata`: tìm 5 thứ 🧠
```xml
<EntityType Name="Movie">                                     ← 1. Entity và các cột (Property)
  <Key><PropertyRef Name="MovieId"/></Key>                     ← 2. Khóa: dùng trong URL Movies(MovieId=1)
  <Property Name="Title" Type="Edm.String" MaxLength="100"/>
  <NavigationProperty Name="Actors" Type="Collection(...)"/>   ← 3. Quan hệ: dùng cho $expand
</EntityType>
<EnumType Name="MovieGenre"> <Member Name="SciFi" .../> </EnumType>   ← 4. Enum: giá trị hợp lệ
<Action Name="Movie_ReleaseMovie" IsBound="true"> ... </Action>      ← 5. Action/Function: tên ĐẦY ĐỦ để gọi
<EntityContainer> <EntitySet Name="Movies" .../> </EntityContainer>  ← cửa vào
```
Mục đích của việc đọc `$metadata`: **đừng đoán tên cột, khóa, tên action**. Mọi thứ cần đúng đều nằm ở đây.

### 30.3 Dùng OpenAPI 📘🧠
- **Import vào Postman** → có sẵn collection gồm mọi endpoint, chỉ cần điền token và giá trị.
- 🧠 **Sinh code client** (openapi-generator…). 📘 Có người dùng báo kết quả sinh ra bị lỗi cú pháp, nên phải kiểm tra trước khi dùng.
- Lưu file OpenAPI **vào repo của hệ thống tích hợp**. Sau khi IFS nâng cấp, so sánh bản cũ với bản mới để phát hiện API thay đổi.

---

## 31. Xác thực cho hệ thống ngoài: IAM client và service user

> 💡 **Nói đơn giản**
> - Người dùng thật đăng nhập IFS bằng **tài khoản + mật khẩu**. Hệ thống máy không thể ngồi gõ mật khẩu, nên được cấp **"thẻ ra vào cho máy"**: đó là **IAM client** gồm **client id + client secret**.
> - Máy dùng thẻ đó để xin một **access token** (thời hạn ngắn, thường 1–2 giờ 📘), rồi gửi token đó kèm mỗi request.
> - IAM client được gắn với một **service user**. **Quyền của service user** (permission set) quyết định máy được gọi những API nào.
> - So với dự án: giống Keycloak client của bsn-sale (dự án cũng dùng Keycloak). IFS IAM cũng là một máy chủ OpenID Connect.

### 31.1 Các luồng OAuth2 📘

| Luồng | Dùng khi | Ghi chú |
|---|---|---|
| **Client Credentials** | **Máy gọi máy**: tích hợp chạy nền, không có người | ✅ Khuyến nghị cho tích hợp. Quyền lấy theo **service user** |
| **Authorization Code** | Ứng dụng gọi **thay mặt một người dùng thật** | Quyền theo user đăng nhập. Làm mới token cần scope `offline_access` |
| Password (ROPC) | Gửi thẳng user/mật khẩu để lấy token | ❌ Không khuyến khích: không hỗ trợ MFA |
| Basic Auth | 🧠 Chỉ dùng ở `/int/` cho projection category Integration | Dùng khi middleware không hỗ trợ OAuth |

### 31.2 Tạo IAM client cho Client Credentials 📘
1. **Solution Manager → Access Control → Identity and Access Manager → IAM Clients** → **+**.
2. Nhập **Client ID**, bật **Enabled**, bật **Service Accounts**.
3. Gắn **service user**. Nếu chưa có thì tạo mới, tên thường trùng Client ID, và bật **Active**.
4. Copy **Client Secret**. ⚠️ Lưu vào **kho bí mật** (vault, biến môi trường), **không** ghi vào code hay Git.
5. **Grant permission set cho service user**:
   - Một permission set chứa **các projection cần gọi** (DEV-03 mục 27.1).
   - 🧠 Các quyền nền tảng mà nguồn bên thứ ba nhắc tới: `FND_WEBENDUSER_MAIN`/`FND_WEBRUNTIME`, privilege `CONNECT`. Hãy hỏi admin của dự án.
   - 📘 Service user **không đăng nhập được** giao diện IFS Cloud Web.

### 31.3 Lấy token 📘🧠
```http
GET https://<host>/auth/realms/<realm>/.well-known/openid-configuration
    → đọc trường "token_endpoint"

POST <token_endpoint>
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id=<id>&client_secret=<secret>&scope=openid
    → { "access_token": "...", "expires_in": 3600, ... }
```
- **Realm**: tìm theo mục 29.2. Phần nằm giữa `/realms/` và `/protocol/` trong Connect URL chính là realm 📘.
- **Không hardcode** token endpoint. Hãy đọc từ `openid-configuration` 📘.
- **Cache token** và dùng lại cho tới gần lúc hết hạn. Đừng xin token mới cho mỗi request.

### 31.4 Nguyên tắc bảo mật
- **Mỗi hệ thống tích hợp một IAM client riêng**, để khi cần có thể khóa riêng từng hệ thống và biết ai đã gọi.
- **Quyền tối thiểu**: service user chỉ được grant đúng các projection nó cần.
- Định kỳ **đổi client secret**.
- **Test bằng service user thật**, không test bằng admin 📘. Admin gọi được không có nghĩa là service user gọi được (403).

---

## 32. Đọc hiểu lỗi trả về

> 💡 **Nói đơn giản**: khi lỗi, IFS trả về 2 thông tin.
> - **Mã HTTP** (400, 401, 403…) cho biết **loại lỗi**: lỗi do bạn gửi sai, do quyền hay do server.
> - **Body JSON** chứa `code` và `message` cho biết **lỗi cụ thể**: thiếu header, sai khóa, vi phạm rule nghiệp vụ…
>
> Phải đọc **cả hai**, vì 📘 lỗi nghiệp vụ đôi khi trả 40x, đôi khi trả 50x.

### 32.1 Cấu trúc body lỗi 📘
```json
{
  "error": {
    "code": "ODP_DESERIALIZATION_ERROR",
    "message": "Error while de-serializing contents.",
    "details": [ { "code": "...", "message": "..." } ]
  }
}
```

### 32.2 Mã thành công 📘

| Mã | Khi nào |
|---|---|
| 200 | Đọc dữ liệu (GET), function |
| 201 | Tạo mới (POST entity) |
| 204 | Sửa/xóa, hoặc action thành công nhưng không có nội dung trả về |

### 32.3 Các `code` lỗi hay gặp 📘

| `code` | Nghĩa | Cách xử lý | Thử lại được không? |
|---|---|---|---|
| `ODP_MISSING_PRECONDITION` | Thiếu header bắt buộc, thường là **`If-Match`** khi sửa | Thêm header (DEV-03 mục 26.4) | ❌ Sửa request trước |
| `ODP_DESERIALIZATION_ERROR` | Thiếu `Content-Type: application/json`, hoặc body không phải JSON hợp lệ | Sửa header hoặc body | ❌ |
| `ODP_RESOURCE_NOTFOUND` | Không có bản ghi với khóa đó | Kiểm tra khóa | ❌ |
| `ODP_NOT_IMPLEMENTED` | Thao tác có trong spec nhưng IFS chưa hỗ trợ (ví dụ một kiểu `$filter`) | Đổi cách gọi | ❌ |
| `MI_MODIFIED_ERROR` (HTTP 500) | Projection vừa được deploy lại, cache metadata bị cũ. IFS tự xóa cache | **Gọi lại đúng request đó** | ✅ Thử lại 1 lần |
| `MI_METADATA_NOTFOUND` | Gọi nhầm `/int/` cho projection UI, hoặc sai tên projection | Dùng `/main/`, kiểm tra tên | ❌ |
| `ONLY_FOR_TYPED_PARTS` | Dùng `$select` ở chỗ không hỗ trợ | Bỏ `$select` | ❌ |
| *(code nghiệp vụ)* | Message từ `Error_SYS` của entity, ví dụ `NEGBUDGET: ...` (DEV-02 mục 17.3) | Báo lại cho người dùng hoặc hệ thống nguồn sửa dữ liệu | ❌ |

### 32.4 Bảng mã HTTP đầy đủ
Xem DEV-03 mục 26.7. Tóm tắt: **400** dữ liệu sai · **401** token · **403** quyền · **404** không tìm thấy · **412** ETag cũ · **429** gọi quá nhiều · **5xx** lỗi server.

---

## 33. Retry: thử lại thế nào cho an toàn

> 💡 **Nói đơn giản**
> - Mạng chập chờn, IFS bảo trì, bị giới hạn tốc độ… nên **gọi lại** là cần thiết.
> - Nhưng **gọi lại sai cách** sẽ gây hại. Ví dụ request "tạo đơn hàng" thực ra **đã thành công**, chỉ là response bị mất trên đường về. Nếu gọi lại sẽ **tạo ra 2 đơn hàng**.
> - Quy tắc: **chỉ thử lại lỗi "tạm thời"**, mỗi lần thử **chờ lâu hơn lần trước**, và **thao tác ghi phải được thiết kế để gọi lại vẫn an toàn**.

### 33.1 Lỗi nào thử lại, lỗi nào không

| Lỗi | Thử lại? | Lý do |
|---|---|---|
| Timeout, mất kết nối, **502/503/504** | ✅ Có, có backoff | Lỗi tạm thời |
| **429** Too Many Requests | ✅ Có. Chờ đúng `Retry-After` nếu có 📘 | Bị giới hạn tốc độ |
| **500 `MI_MODIFIED_ERROR`** | ✅ 1 lần 📘 | Cache metadata vừa được làm mới |
| **500** khác | ⚠️ Tối đa 1–2 lần, sau đó báo lỗi | Có thể là lỗi PL/SQL, gọi lại vẫn lỗi |
| **401** | ✅ Sau khi **lấy token mới** | Token hết hạn |
| **412** | ✅ Sau khi **đọc lại** bản ghi, lấy ETag mới, **gộp** thay đổi | Người khác đã sửa |
| **400, 403, 404** | ❌ Không | Gọi lại vẫn lỗi, phải sửa dữ liệu, quyền hoặc URL |

### 33.2 Backoff (chờ tăng dần)
```
Lần 1 lỗi → chờ  1s (+ ngẫu nhiên 0–500ms)
Lần 2 lỗi → chờ  2s
Lần 3 lỗi → chờ  4s
Lần 4 lỗi → chờ  8s → vẫn lỗi thì DỪNG, ghi log, đưa vào hàng đợi xử lý tay
```
- Phần **ngẫu nhiên** (jitter) giúp nhiều client không cùng lúc dồn vào IFS.
- 🧠 IFS không công bố giới hạn tốc độ cụ thể 📘. Nên chủ động giới hạn số request đồng thời.

### 33.3 Làm cho thao tác ghi "gọi lại vẫn an toàn" (idempotent)

| Thao tác | Gọi lại có an toàn không | Cách làm cho an toàn |
|---|---|---|
| `GET` | ✅ | — |
| `PATCH`/`DELETE` có `If-Match` | ✅ Gần như an toàn | Lần 2 sẽ nhận 412 nếu lần 1 đã thành công → đọc lại để xác nhận |
| `POST` tạo mới | ❌ **Có thể tạo trùng** | **Trước khi gọi lại**, `GET` theo **mã của hệ thống nguồn** (ví dụ số đơn web lưu ở một cột tham chiếu) để kiểm tra đã tạo chưa. Hoặc dùng khóa do client tự đặt |
| Action | ❌ Tùy action | Thiết kế action tự kiểm tra trạng thái. Ví dụ `ReleaseMovie` khi phim đã `Released` thì coi như xong, không báo lỗi |

### 33.4 Gửi nhiều thao tác: `$batch` 🧠
- `POST .../<Projection>.svc/$batch` cho phép gửi nhiều request trong một lần gọi 📘.
- 🧠 Theo chuẩn OData, các request trong cùng một *changeset* thành công hoặc thất bại **cùng nhau**. Hãy kiểm tra hành vi thực tế trên IFS trước khi dựa vào.

### 33.5 Phân trang an toàn 📘
- Dùng `$top` + `$skip`, **sắp xếp theo khóa** (`$orderby`) để không bỏ sót hoặc lặp bản ghi.
- **Dừng khi trang trả về ít hơn `$top` bản ghi**, vì IFS không luôn trả `@odata.nextLink`.
- Luôn dùng `$select` chỉ những cột cần, để giảm dữ liệu truyền tải.

---

## 34. Logging và theo dõi

> 💡 **Nói đơn giản**: khi tích hợp lỗi lúc 2 giờ sáng, bạn cần trả lời được: **request nào, gửi gì, nhận gì, lúc nào, lỗi gì**. Muốn vậy phải log ở **cả hai phía**: phía hệ thống của bạn (bạn tự log) và phía IFS (dùng công cụ của IFS).

### 34.1 Phía hệ thống tích hợp (bạn tự làm)
Mỗi lời gọi IFS, ghi lại:

| Nên log | Không được log |
|---|---|
| Thời điểm, method, URL (bỏ phần nhạy cảm), mã HTTP, thời gian chạy | ❌ `client_secret`, `access_token`, header `Authorization` |
| `error.code` và `error.message` khi lỗi | ❌ Dữ liệu cá nhân nhạy cảm trong body (nếu chính sách không cho) |
| **Mã tham chiếu nghiệp vụ** (số đơn web, mã khách) để tra cứu | |
| Số lần thử lại, lý do thử lại | |
| **Correlation id** (một id riêng cho mỗi giao dịch, xuyên suốt các lần gọi) | |

### 34.2 Phía IFS 📘

| Công cụ | Xem được gì | Ai dùng được |
|---|---|---|
| **Debug console** (Server invokes, Page Info) | Các lời gọi OData từ màn hình, SQL tương ứng | Developer, trên UI |
| **Chrome DevTools → Network** | Request/response đầy đủ của màn hình | Developer |
| **`&odata-debug=json`** thêm vào URL | Trace chi tiết của một request | Developer khi test |
| **Log pod `ifsapp-odata`** | Lời gọi trực tiếp vào projection | Người quản trị hạ tầng (🧠 với IFS Cloud do IFS vận hành, thường phải nhờ IFS hoặc người quản trị) |
| **Log pod `ifsapp-connect`** | Lời gọi qua IFS Connect (chiều ra) | Như trên |
| **Application Messages** (IFS Connect) | Message vào/ra, trạng thái, **chạy lại message lỗi** 🧠 | Admin tích hợp |
| **History Log** | Ai đổi dữ liệu gì, lúc nào (khi đã bật cho entity) | Admin |

> 📘 Lời gọi projection **bên trong workflow** không hiện trong trace của DevTools.

---

## 35. Chiều ra: IFS gọi hệ thống ngoài

> 💡 **Nói đơn giản**: ngược với các mục trước, ở đây **IFS là bên chủ động gọi đi**. Ví dụ: khi đơn hàng được duyệt thì gửi thông tin sang hệ thống kho bên ngoài. IFS có sẵn bộ **IFS Connect** để làm việc này, nên không cần tự viết code gọi HTTP.

### 35.1 IFS Connect gồm những gì 📘🧠

| Thành phần | Vai trò | Giống .NET |
|---|---|---|
| **Transport connector**: REST, HTTP, File, FTP, SFTP, Mail | **Cách** gửi/nhận | `HttpClient`, FTP client, SMTP |
| **Routing rule** | **Khi nào và message nào** đi đâu | Rule trong message broker |
| **Routing address** | **Đích đến** (URL, thư mục, email) | Cấu hình endpoint |
| **Message queue** | Hàng đợi xử lý message | Queue (RabbitMQ…) |
| **Application Messages** | Theo dõi message, xem lỗi, chạy lại | Dashboard của queue |

### 35.2 Các cách kích hoạt gọi ra 🧠
- **Event Action** hoặc **Workflow** (DEV-06): khi có sự kiện (đổi state, lưu bản ghi) thì gọi REST ra ngoài. **Không cần code**, ưu tiên dùng cách này.
- **PL/SQL**: gọi các API REST sender của framework để gửi message qua IFS Connect. Chỉ dùng khi cách trên không đủ.
- ⚠️ Gọi ra ngoài **đồng bộ trong transaction** của người dùng làm màn hình chậm, và lỗi bên ngoài làm hỏng cả thao tác. Nên gửi **bất đồng bộ** qua hàng đợi.

---

## 36. Checklist thiết kế một tích hợp

> 💡 **Nói đơn giản**: trước khi viết dòng code tích hợp đầu tiên, trả lời đủ các câu dưới đây. Đây cũng chính là nội dung của **tài liệu thiết kế tích hợp**.

| # | Câu hỏi | Liên quan |
|---|---|---|
| 1 | Chiều nào? Inbound (gọi vào IFS) hay outbound (IFS gọi ra)? | mục 28 |
| 2 | Dùng **projection nào**? Có loại **Premium/Integration** không, hay phải tự viết? | mục 28.2, 29 |
| 3 | Cần **entityset, action, function** nào? Đã đọc `$metadata` chưa? | mục 30 |
| 4 | Xác thực bằng luồng nào? **IAM client** nào? Service user được grant **những projection nào**? | mục 31 |
| 5 | Lưu secret ở đâu? Ai được xem? | mục 31.4 |
| 6 | Mỗi lỗi xử lý thế nào? Lỗi nào thử lại, thử mấy lần? | mục 32, 33 |
| 7 | Thao tác ghi đã **an toàn khi gọi lại** chưa (chống tạo trùng)? | mục 33.3 |
| 8 | Dữ liệu nhiều thì **phân trang** thế nào? Có giới hạn tốc độ không? | mục 33.5 |
| 9 | **Log** những gì? Có correlation id chưa? Ai nhận cảnh báo khi lỗi? | mục 34 |
| 10 | Sau khi IFS **nâng cấp release**, kiểm tra lại tích hợp thế nào (so sánh OpenAPI cũ và mới)? | mục 28.2, 30.3 |

---

# Phần V — IFS Cloud Web Development (DEV-05)

> **Năng lực cần đạt:** Xây được page/client sử dụng projection.
>
> 📖 **Tóm tắt cả phần bằng một câu chuyện**
> API `MovieHandling` đã chạy (Phần III), nhưng người dùng cuối **không gọi API bằng Postman**. Họ cần **màn hình**.
> 1. Bạn viết **một file `.client`** gắn với projection `MovieHandling` (mục 37–38).
> 2. Thêm một **mục menu** để người dùng mở được màn hình (mục 39).
> 3. Làm **trang danh sách** phim. Bấm vào một phim thì mở **trang chi tiết**: phía trên chọn phim, giữa là form thông tin, dưới là danh sách diễn viên (mục 40–41).
> 4. Trên form: ô chọn quốc gia từ danh sách (LOV), ô chỉ cho sửa khi đang "Planned"… (mục 42).
> 5. Thêm **nút** "Phát hành", và **hộp thoại** "Sao chép phim" hỏi tên mới (mục 43–44).
> 6. Thêm, sửa, xóa ngay trên màn hình. IFS lo phần này, nhưng bạn quyết định được tắt hay bật (mục 45).
> 7. Thêm field tùy biến vào màn hình có sẵn của IFS mà **không sửa file gốc** (mục 46).
>
> **Ghi nhớ:** client **chỉ là giao diện**. Mọi luật nghiệp vụ thật vẫn nằm ở entity (Phần II). Client chỉ giúp người dùng thao tác dễ hơn.

## 37. Client là gì

> 💡 **Nói đơn giản**
> - **Client** = **màn hình** trong IFS Cloud Web (trước đây gọi là Aurena), mô tả bằng file **`.client`**.
> - Giống projection, bạn **khai báo** màn hình chứ không viết HTML/CSS/JS. Bạn viết "trang này có một danh sách gồm các cột A, B, C", và IFS tự vẽ giao diện, tự gọi API, tự xử lý lưu.
> - **Mỗi client gắn với đúng một projection.** Client chỉ hiển thị và thao tác được những gì projection cho phép.
> - So với Angular: `.client` ≈ template + component, nhưng không có code TypeScript. Projection ≈ service gọi API mà component dùng.

### 37.1 Client, projection và entity liên quan thế nào

```
 ┌──────────── MovieHandling.client ─────────────┐   ← bạn viết: giao diện
 │ navigator  → mục menu "Movies"                 │
 │ page Form  → selector + group + list           │
 │ command    → nút "Release"                     │
 └───────────────────┬────────────────────────────┘
                     │ projection MovieHandling;    (client tự gọi OData, bạn KHÔNG viết lời gọi HTTP)
 ┌───────────────────▼────────────────────────────┐
 │ MovieHandling.projection  (Phần III)            │   ← entityset Movies, action ReleaseMovie…
 └───────────────────┬────────────────────────────┘
 ┌───────────────────▼────────────────────────────┐
 │ Movie.entity + Movie.plsql  (Phần II)           │   ← luật nghiệp vụ thật
 └────────────────────────────────────────────────┘
```

| Câu hỏi | Trả lời ở đâu |
|---|---|
| Có những cột nào? Được sửa/xóa không? | **Projection** (cái gì được lộ ra) + **entity** (flag, rule) |
| Cột nào hiện trên màn hình, ở vị trí nào, nhãn gì? | **Client** |
| Nút này bấm được khi nào? | **Client** (`enabled`) cho giao diện. Nhưng **entity/action vẫn phải tự kiểm tra lại** |
| "Ngân sách không được âm" | **Entity**. Client có thể nhắc sớm, nhưng không thay được entity |

⚠️ Điều kiện ở client (`enabled`, `editable`, `visible`) **chỉ ảnh hưởng giao diện**. Ai đó gọi thẳng API (DEV-04) sẽ **bỏ qua** client. Vì vậy mọi luật thật phải nằm ở entity hoặc projection.

### 37.2 Configuration hay code?
Trước khi viết `.client`, kiểm tra xem **Page Designer** (Configuration) đã làm được chưa:
- Ẩn/hiện field, đổi nhãn, đổi thứ tự cột.
- Thêm Custom Field vào màn hình có sẵn.

Những việc này **không cần code** và an toàn khi nâng cấp (DEV-07). Chỉ viết `.client` khi cần **màn hình mới** hoặc **hành vi** mà Page Designer không làm được.

---

## 38. Cấu trúc file `.client`

> 💡 **Nói đơn giản**: file `.client` đọc từ trên xuống như một **mục lục màn hình**:
> 1. **Header**: tên client, component, layer, **projection dùng**.
> 2. **Navigator**: mục menu để mở màn hình.
> 3. **Pages**: các trang. Mỗi trang ráp từ các "khối":
>    - **list** = bảng nhiều dòng
>    - **group** = form các ô nhập
>    - **selector** = ô chọn bản ghi
> 4. **Commands**: các nút.
> 5. **Định nghĩa từng khối**: list nào có cột gì, group nào có ô gì.
>
> Ý tưởng chính: **khai báo khối một lần, đặt khối vào trang bằng tên**. Giống tạo Angular component rồi dùng tag của nó trong nhiều template.

### 38.1 Cú pháp 📘
```
[ ClientName ClientComponent ] LayerSpecification [ ProjectionName ] [ Description ] ( IncludeFragment )*
( NavigatorDefinition | PageDefinition | ListDefinition | SelectorDefinition | GroupDefinition
| DialogDefinition | AssistantDefinition | CardDefinition | CommandDefinition | TabsDefinition…
| các loại biểu đồ, calendar, tree, kanban… )*
```

### 38.2 Ví dụ đầy đủ: `MovieHandling.client` 🧠
> Các mẫu nhỏ trong reference là 📘. Ví dụ ghép dưới đây là 🧠, nên **đối chiếu với một `.client` Core thật** (Lab 05.1) trước khi copy.

```
client MovieHandling;
component <COMP>;
layer Core;
projection MovieHandling;                           -- client này dùng projection nào
description "Manage movies";

include fragment IsoCountryLovSelector;            -- 🧠 dùng lại LOV quốc gia có sẵn

--------------------------------- NAVIGATOR ----------------------------------
navigator {
   entry MovieNavEntry toplevel at index 100 {      -- mục menu
      label = "Movies";
      page List;                                     -- bấm vào thì mở page List
   }
}

----------------------------------- PAGES ------------------------------------
page List using Movies {                            -- trang danh sách, dữ liệu từ entityset Movies
   label = "Movies";
   list MovieList;
}

page Form using Movies {                            -- trang chi tiết (master–detail)
   label = "Movie";
   selector MovieSelector;                           -- chọn phim (phía trên)
   group MovieGroup;                                 -- form của phim đang chọn
   list ActorList(Actors);                           -- danh sách con theo array Actors của projection
   command ReleaseCommand;
   command CopyCommand;
}

--------------------------------- COMMANDS -----------------------------------
command ReleaseCommand for Movie {
   label   = "Release";
   enabled = [Objstate = "InProduction"];
   execute {
      call ReleaseMovie();                           -- gọi action bound của projection
   }
}

command OpenFormCommand for Movie {
   label = "Details";
   execute {
      navigate "page/MovieHandling/Form?$filter=MovieId eq $[MovieId]";
   }
}

--------------------------------- SELECTORS ----------------------------------
selector MovieSelector for Movie {
   label = "${MovieId} - ${Title}";
   static MovieId;
   static Title;
}

----------------------------------- GROUPS -----------------------------------
group MovieGroup for Movie {
   label = "General";
   field MovieId;
   field Title;
   field Genre;
   field ReleaseDate;
   field Budget {
      editable = [Objstate = "Planned"];             -- chỉ cho sửa khi đang Planned (chỉ là giao diện)
   }
   lov CountryRef with ReferenceIsoCountrySelector;   -- 🧠 tên selector do fragment/hệ thống sinh
}

----------------------------------- LISTS ------------------------------------
list MovieList for Movie {
   field MovieId;
   field Title;
   field Genre;
   field Budget;
   command OpenFormCommand;
}

list ActorList for MovieActor {
   field ActorId;
   field RoleName;
}
```

### 38.3 Bảng "khối" giao diện 📘

| Khối | Hình dạng trên màn hình | Khi dùng | Giống Angular/UI quen thuộc |
|---|---|---|---|
| `page` | Một trang (có URL riêng) | Mọi màn hình | Một route + page component |
| `list` | Bảng nhiều dòng | Danh sách, chi tiết con | Data grid |
| `group` | Form gồm các ô | Xem/sửa một bản ghi | Form group |
| `selector` | Thanh chọn bản ghi ở đầu trang | Trang chi tiết: chuyển qua lại giữa các bản ghi | Dropdown/record switcher |
| `singleton` | Một bản ghi duy nhất | Trang cấu hình | |
| `card` | Thẻ tóm tắt | Hiển thị gọn, thường dùng trên mobile | Card |
| `tabs` / `tab` | Các tab | Chia trang dài thành nhiều phần | Tab component |
| `fieldset` | Nhóm field dùng lại | Lặp lại cùng các field ở nhiều chỗ | Partial template |
| `dialog` | Hộp thoại | Hỏi người dùng trước khi làm gì đó | Modal |
| `assistant` | Trình hướng dẫn nhiều bước | Nghiệp vụ nhiều bước | Wizard/stepper |
| `command` | Nút bấm | Chạy action, mở trang, mở dialog | Button + click handler |
| Biểu đồ, calendar, tree, kanban, gantt… | | Màn hình đặc biệt | Thư viện chart/calendar |

---

## 39. Navigator: mục menu

> 💡 **Nói đơn giản**: viết page xong mà **không có mục menu** thì người dùng không biết đường mở. `navigator` khai báo mục menu: tên hiển thị, đặt ở đâu trong cây menu, bấm vào thì mở page nào.

### 39.1 Cú pháp 📘
```
navigator {
   entry MyTopMenu toplevel at index 67 {     -- mục ở cấp cao nhất, vị trí 67
      label = "At the top";
      entry MainPage;                          -- các mục con
      entry MySubMenu;
   }
}
```

| Thành phần | Ý nghĩa |
|---|---|
| `entry Tên` | Tên mục menu (định danh) |
| `toplevel` / `parent <Model>.<Menu>` 🧠 | Đặt ở cấp cao nhất, hoặc dưới một menu có sẵn |
| `at index N` | Thứ tự sắp xếp |
| `label` | Chữ hiển thị |
| `page X;` | Bấm vào thì mở page X. Ngoài page, mục menu còn có thể mở assistant, lobby, report, link ngoài 📘 |
| `visible`, `count`, `icon` | Ẩn/hiện có điều kiện, hiện số đếm, icon 📘 |

> ⚠️ Người dùng chỉ thấy mục menu khi **có quyền trên projection** của client đó (DEV-03 mục 27.1).

---

## 40. Page

> 💡 **Nói đơn giản**: **page = một màn hình có URL riêng**. Trang thường gặp nhất có 2 kiểu:
> - **Trang danh sách**: chỉ có một `list`.
> - **Trang chi tiết (master–detail)**: `selector` để chọn bản ghi + `group` hiện form của bản ghi đó + `list` các bản ghi con.
>
> Chữ `using Movies` nghĩa là "trang này lấy dữ liệu từ entityset `Movies` của projection".

### 40.1 Cú pháp 📘
```
page ActivityOverview {
   label = 'List of activities';
   list ActivityList using Activities;
}
```
Trong page có thể khai báo: `label`/`title`, các khối nội dung (list, group, selector, tabs…), command, biến của trang, bộ lọc mặc định, `crudactions`, `editmode`, trường tìm kiếm mặc định… 📘

### 40.2 Hai kiểu page hay gặp

**Trang danh sách**
```
page List using Movies {
   label = "Movies";
   list MovieList;
}
```

**Trang chi tiết (master–detail)** 🧠
```
page Form using Movies {
   label = "Movie";
   selector MovieSelector;        -- 1. chọn bản ghi master
   group    MovieGroup;           -- 2. form của master
   list     ActorList(Actors);    -- 3. danh sách con: lấy theo array "Actors" khai báo trong projection
}
```
- `list ActorList(Actors)` 📘: phần trong ngoặc là **tên array** (quan hệ 1–n trong projection, DEV-03 mục 22.5). Đổi phim trên selector thì danh sách diễn viên tự đổi theo.
- Có thể ghi rõ list con gắn với selector nào bằng `bind`: `list X(DetailArray) bind MySelector` 📘.

### 40.3 URL của page 📘
```
page/<ProjectionName>/<PageName>?$filter=<điều kiện>
ví dụ: page/MovieHandling/Form?$filter=MovieId eq 1
```
URL này dùng để mở page từ command (`navigate`), từ link bên ngoài hoặc từ email.

---

## 41. List, Group và Selector

> 💡 **Nói đơn giản**: đây là 3 viên gạch dùng nhiều nhất.
> - **list** = bảng. Mỗi `field` là một **cột**.
> - **group** = form. Mỗi `field` là một **ô nhập**.
> - **selector** = thanh chọn bản ghi ở đầu trang chi tiết. `label` quyết định chữ hiển thị, ví dụ "1 - Inception".
>
> Cả ba đều khai báo `for <Entity>`. Entity ở đây là entity **trong projection**, nên chỉ dùng được những cột projection cho phép.

### 41.1 List 📘
```
list ActivityList for BusinessActivity {
   label = "Remaining activities";
   static ActivityNo;       -- static = chỉ hiển thị, không cho sửa
   static Description;
   static StartDate;
   static EndDate;
}
```
- Khai báo **một lần**, dùng ở nhiều page bằng `list ActivityList;`.
- Thiết lập hay dùng 📘: `label`, `editmode` (sửa ngay trên dòng hay không), `multiselect`, `orderby`, `defaultfilter`, `card` (hiện chi tiết dạng thẻ), `summary` (tổng cuối bảng), `crudactions`.
- `clone` 📘: tạo một list mới từ list có sẵn rồi chỉnh tiếp, thay vì chép lại.

### 41.2 Group 📘
```
group MovieGroup for Movie {
   label = "General";
   field MovieId;
   field Title;
   field Budget;
}
```
- Thiết lập 📘: `label`, `collapsed` (thu gọn mặc định), `visible`.
- Một page có thể có **nhiều group**, ví dụ "Thông tin chung" và "Tài chính".

### 41.3 Selector 📘🧠
```
selector MovieSelector for Movie {
   label = "${MovieId} - ${Title}";     -- 🧠 ${...} chèn giá trị field vào chuỗi
   static MovieId;
   static Title;
}
```
Thiết lập 📘: `label`, `title`, `orderby`, `crudactions`, `selectionchanged` (chạy gì khi đổi bản ghi).

### 41.4 `field` và `static` 📘🧠

| Từ khóa | Ý nghĩa |
|---|---|
| `field X;` | Hiển thị cột/ô X. Sửa được nếu projection, entity và các điều kiện cho phép |
| `static X;` | Chỉ hiển thị, không cho sửa |
| `lov XRef with YSelector;` | Ô chọn từ danh sách (mục 42) |

Thuộc tính của field 📘: `label`, `editable`, `required`, `visible`, `size`, `format`, `validate` (chạy logic khi giá trị thay đổi).

---

## 42. Điều kiện động và LOV

> 💡 **Nói đơn giản**
> - Mọi thứ đặt trong **`[ ... ]`** là **biểu thức**, được tính lại liên tục theo dữ liệu đang hiển thị. Ví dụ `editable = [Objstate = "Planned"]` nghĩa là "chỉ cho sửa khi bản ghi đang ở trạng thái Planned".
> - **LOV** (List Of Values) = ô có nút "chọn từ danh sách", ví dụ chọn quốc gia. LOV dựa trên `reference` đã khai báo trong projection.

### 42.1 Biểu thức điều kiện 📘🧠
```
field LastName {
   editable = [FirstName != null];          -- 📘 chỉ cho sửa LastName khi đã có FirstName
}
command Release {
   enabled = [ObjState != "Released"];       -- 📘 nút chỉ bật khi chưa Released
}
field Budget {
   visible  = [Genre = "SciFi"];             -- 🧠 chỉ hiện khi thể loại là SciFi
   required = [true];
}
```
| Thuộc tính | Dùng cho | Ý nghĩa |
|---|---|---|
| `editable = [...]` | field | Cho sửa hay không |
| `required = [...]` | field | Bắt buộc nhập trên giao diện |
| `visible = [...]` | field, command, group | Hiện hay ẩn |
| `enabled = [...]` | command | Nút bấm được hay không |

⚠️ Đây đều là **điều kiện giao diện**. Luật thật phải nằm ở entity (mục 37.1).

### 42.2 Chèn giá trị vào chuỗi 📘🧠
| Cú pháp | Dùng ở | Ví dụ |
|---|---|---|
| `${Field}` 🧠 | `label`, chuỗi hiển thị | `label = "${MovieId} - ${Title}";` |
| `$[Field]` 📘 | Chuỗi filter/URL trong `navigate` | `navigate "page/MovieHandling/Form?$filter=MovieId eq $[MovieId]";` |

### 42.3 LOV 📘
```
lov MainContact with PersonSelector using People;
```
- `lov <Reference> with <Selector>`: tham chiếu (`reference` trong projection) + selector quyết định danh sách chọn hiển thị những gì.
- Thuộc tính hay dùng: `label`, `description` (hiện thêm tên bên cạnh mã) 🧠, `freeinput` (cho nhập giá trị không có trong danh sách) 📘, `lovswitch` (đổi LOV theo điều kiện) 📘.
- `multilov`: chọn **nhiều** giá trị 📘.
- 🧠 Các LOV dùng chung thường có sẵn trong **fragment**: chỉ cần `include fragment ...` rồi dùng selector của nó.

---

## 43. Command: nút bấm

> 💡 **Nói đơn giản**: **command = nút bấm**. Bên trong `execute { ... }` là **kịch bản** chạy khi bấm nút: gọi action ở server, mở trang khác, mở hộp thoại, gán giá trị, làm mới màn hình…
> Giống `(click)="onRelease()"` trong Angular, nhưng hàm xử lý viết bằng các lệnh có sẵn của IFS.

### 43.1 Cú pháp 📘
```
command Release {
   enabled = [ObjState != "Released"];
   execute {
      alert("This record is old");
   }
}
```
Thuộc tính 📘: `label`, `icon`, `style`, `mode` (chạy cho một bản ghi hay cho các bản ghi đã chọn) 🧠, `enabled`, `visible`, `variable` (biến tạm trong command), `execute` / `bulkexecute`.

### 43.2 Các lệnh trong `execute` 📘

| Lệnh | Làm gì | Ví dụ |
|---|---|---|
| `call X(...)` | Gọi **action/function** của projection. `into` lưu kết quả | `call GetTotalBudget(Genre) into TotalVar;` |
| `navigate` | Mở trang khác hoặc quay lại | `navigate OrderSummary(OrderNo);` · `navigate "lobby/ProjectStatus";` · `navigate back;` |
| `dialog X(...)` | Mở hộp thoại, xử lý theo nút người dùng bấm | mục 44 |
| `assistant X` | Mở trình hướng dẫn nhiều bước | |
| `set X = ...` | Gán giá trị cho field/biến | |
| `refresh` | Tải lại dữ liệu | |
| `save` | Lưu | |
| `alert("...")` | Hiện thông báo | |
| `bulkcall` / `bulkset` / `bulknavigate` | Như trên, cho **nhiều bản ghi đã chọn** | |

📘 Function bị giới hạn **độ dài URL** khi truyền tham số, vì gọi bằng GET. Tham số dài thì dùng action.

### 43.3 Gọi action và xử lý kết quả 🧠
```
command CopyCommand for Movie {
   label = "Copy";
   variable NewIdVar Number;
   execute {
      call CopyMovie(MovieId, "Copy of ${Title}") into NewIdVar {
         when SUCCESS {
            navigate "page/MovieHandling/Form?$filter=MovieId eq $[NewIdVar]";
         }
         when FAIL {
            error("Copy failed");
         }
      }
   }
}
```
📘 `call` có thể kết thúc bằng khối `{ when ... }` để xử lý khi thành công hoặc thất bại. 🧠 Tên chính xác của các nhánh (`SUCCESS`/`FAIL`) và lệnh `error` cần đối chiếu với code Core.

---

## 44. Dialog và Assistant

> 💡 **Nói đơn giản**
> - **Dialog** = hộp thoại **một bước**, ví dụ "Nhập tên cho phim mới → OK / Cancel".
> - **Assistant** = **nhiều bước**, ví dụ: bước 1 chọn phim gốc → bước 2 nhập thông tin → bước 3 xác nhận.
> - Cả hai cần **dữ liệu tạm** cho các ô nhập. Dữ liệu đó thường là một **`virtual` hoặc `structure`** trong projection (DEV-03 mục 23), không phải entity thật.

### 44.1 Dialog 📘🧠
Cú pháp 📘: `dialog Tên for <Datasource> { label; [size]; [input(...)]; [output(...)]; nội dung; command... }`

```
dialog CopyMovieDialog for CopyMovieStructure {     -- 🧠 datasource: structure/virtual trong projection
   label = "Copy movie";
   input(SourceMovieId);                             -- giá trị truyền vào
   output(NewTitle);                                 -- giá trị trả ra khi bấm OK
   group CopyMovieGroup;                             -- các ô nhập
   command Ok;                                       -- 🧠 command xác nhận (exit OK)
   command Cancel;
}
```
Mở dialog từ command 📘🧠:
```
execute {
   dialog CopyMovieDialog(MovieId) into(NewTitleVar) {
      when OK {
         call CopyMovie(MovieId, NewTitleVar);
      }
   }
}
```
📘 Các nhánh có thể bắt: `when OK`, `when CANCEL`, `when YES`, `when NO`, và nhánh "other".

### 44.2 Assistant 📘
- Khai báo: `assistant Tên for <Datasource> { label = ...; steps { step {...} step {...} } final {...} cancelled {...} }`. Có thể dùng `singlestep` cho trường hợp một bước.
- Thường đi kèm **virtual** trong projection, để giữ dữ liệu tạm giữa các bước, và **action** để ghi thật ở bước cuối.
- Mở bằng `assistant X` trong command, hoặc từ menu (`entry` dẫn tới assistant) 📘.

---

## 45. CRUD trên màn hình

> 💡 **Nói đơn giản**: bạn **không phải viết** nút Thêm/Sửa/Xóa/Lưu. IFS **tự có**, dựa trên `crud` của projection. Việc của bạn chỉ là **tắt** những gì không muốn cho dùng, hoặc **thêm điều kiện**.
>
> Thứ tự quyết định, từ ngoài vào trong:
> 1. **Entity**: flag, rule.
> 2. **Projection**: `crud`.
> 3. **Client**: `crudactions`.
>
> Lớp ngoài **chỉ được hẹp hơn** lớp trong. Ví dụ projection không cho Delete thì client không thể bật lại Delete.

### 45.1 Tắt hoặc thêm điều kiện cho nút CRUD 📘
```
crudactions {
   new {
      enabled = [false];        -- tắt nút "Thêm mới"
   }
}
```
Các nút điều chỉnh được 📘: `new`, `edit`, `delete`, `copy`, `paste`, `create`, `update`, cùng các mốc `before` / `after`.

### 45.2 Kiểu sửa trên list 📘🧠
- `editmode`: sửa **trực tiếp trên dòng** (giống Excel) hay mở form riêng.
- `savemode` 🧠: lưu từng dòng ngay, hay lưu cả loạt.

### 45.3 Lỗi khi lưu hiện thế nào 🧠
Khi lưu, client gọi OData giống hệt DEV-03. Nếu entity báo lỗi (`Error_SYS`), **message của entity hiện ngay trên màn hình**. Đây là lý do message phải viết rõ ràng và đúng format `KEY: text` (DEV-02 mục 17.3).

---

## 46. Fragment và tùy biến màn hình có sẵn

> 💡 **Nói đơn giản**
> - **Fragment** = "mảnh ghép dùng chung", chứa **cả phần projection lẫn phần client**. Ví dụ LOV "Chọn quốc gia" dùng ở hàng trăm màn hình: viết một lần trong fragment, các màn hình chỉ cần `include fragment`.
> - Muốn **thêm field vào màn hình có sẵn của IFS**: dùng file **`-Cust.client`** và `@Override` khối cần sửa, giống cách tùy biến entity và projection.

### 46.1 Fragment 📘🧠
- File `.fragment` chứa cả khai báo projection (entity, query, reference…) và khai báo client (selector, list, dialog…).
- Dùng bằng `include fragment Tên;` ở **cả** `.projection` **và** `.client` 🧠.
- Static Code Analyzer có rule bắt **fragment bị include trùng** 📘 (DEV-01 mục 9.3).

### 46.2 Thêm field vào màn hình Core ở layer Cust 🧠
Nối tiếp Lab 02.6 và Lab 03.6 (cột `C_PRIORITY`):
```
-- <ClientCore>-Cust.client
@Override
group <TênGroupCore> {
   field CPriority {
      label = "Priority";
   }
}
```
Đủ chuỗi 3 file để cột tùy biến hiện được trên màn hình:

| Layer | File | Làm gì |
|---|---|---|
| Entity | `<Entity>-Cust.entity` + `.ddlsource`/`.cdb` | Thêm cột vào bảng (DEV-02) |
| Projection | `<Projection>-Cust.projection` | Lộ cột ra API (DEV-03) |
| Client | `<Client>-Cust.client` | Đặt cột lên màn hình (DEV-05) |

> Nhắc lại: trước khi làm đủ 3 file trên, hãy kiểm tra **Custom Field + Page Designer** (Configuration). Cách đó thường làm được việc này mà **không cần code**.

### 46.3 Tìm tên khối cần override 📘
Bật **debug console → Page Info** trên màn hình cần sửa (DEV-04 mục 29.3). Tại đó xem được **projection và các thành phần** của trang, rồi mở file `.client` Core tương ứng trong source để biết tên chính xác của group/list.

---

## 47. Tóm tắt: từ projection đến màn hình dùng được

```
1. Projection đã deploy và có quyền (Phần III)
2. Viết .client: header (projection ...) → navigator → page → list/group/selector → command
3. (nếu cần) dialog/assistant + virtual/structure trong projection
4. Generate → Deploy client
5. Grant: người dùng có quyền trên projection thì mới thấy menu
6. Mở IFS Cloud Web → menu → kiểm tra: xem, thêm, sửa, xóa, bấm nút, mở dialog
7. Debug console: Page Info + Server invokes để xem client gọi API nào
8. Static Code Analysis (rule cho client/fragment, DEV-01 mục 9.3) + commit
```

---

# Phần VI — Workflow Development (DEV-06)

> **Năng lực cần đạt:** Triển khai workflow liên quan validation/automation/API.
>
> ⚠️ **Về nguồn của phần này:** chưa đọc được trang tài liệu chính thức về Workflow (docs.ifs.com bắt CAPTCHA). Các đoạn 📘 trong Phần VI đến từ **blog chuyên môn và IFS Community** (link ở cuối file), không phải reference chính thức. Hãy đối chiếu với tài liệu 26r1 và môi trường thật, nhất là tên menu và tên các loại task.
>
> 📖 **Tóm tắt cả phần bằng một câu chuyện**
> Khách hàng có thêm 3 yêu cầu:
> - (a) "Phim có ngân sách trên 1 triệu thì **bắt buộc** nhập người phê duyệt, nếu không thì **không cho lưu**."
> - (b) "Khi phim được phát hành thì **tự động** tạo một ghi chú và **gửi thông tin** sang hệ thống quảng cáo bên ngoài."
> - (c) "Khi sao chép phim thì **hỏi người dùng** có muốn chép luôn danh sách diễn viên không."
>
> Bạn có thể viết code PL/SQL như ở Phần II–V. Nhưng IFS có cách nhẹ hơn: **vẽ một sơ đồ quy trình (workflow)** trong trình duyệt, **gắn vào** thao tác lưu hoặc nút bấm, và **không cần deploy code**.
> 1. Workflow là gì, khi nào nên dùng (mục 48).
> 2. Ba loại workflow, ứng với ba yêu cầu (a), (b), (c) (mục 49).
> 3. Gắn workflow vào **lúc nào**: trước hoặc sau khi lưu, khi bấm nút… (mục 50).
> 4. Các "viên gạch" để vẽ: gọi API của IFS, gọi REST ra ngoài, rẽ nhánh, script, form hỏi người dùng (mục 51–55).
> 5. Đưa workflow lên chạy, theo dõi, và chuyển sang môi trường khác (mục 56).
> 6. Khi nào dùng workflow, khi nào viết code (mục 57).

## 48. Workflow là gì

> 💡 **Nói đơn giản**
> - **Workflow** = một **sơ đồ quy trình** vẽ bằng chuẩn **BPMN** (các ô, mũi tên, hình thoi rẽ nhánh), được IFS **chạy tự động** khi có sự kiện, ví dụ người dùng bấm lưu hoặc bấm một nút.
> - Bạn **vẽ** trong **Workflow Designer** ngay trên trình duyệt, **không viết** PL/SQL và **không deploy** qua Developer Studio.
> - Bên trong mỗi ô có thể: **gọi một API (projection) của IFS**, **gọi REST ra ngoài**, chạy một **đoạn script nhỏ**, **hiện form hỏi người dùng**, hoặc **chặn lại kèm thông báo lỗi**.
> - So với .NET: giống **Power Automate / Logic Apps / một workflow engine** (thực ra bên dưới IFS dùng engine BPMN dựa trên **Camunda**).

### 48.1 Đặc điểm chính 📘

| Đặc điểm | Ý nghĩa |
|---|---|
| Chuẩn **BPMN 2.0**, engine **BPA** (Business Process Automation) | Sơ đồ chuẩn quốc tế, IFS chạy bằng engine BPA |
| Là **cấu hình**, không phải code biên dịch | Ít bị ảnh hưởng khi nâng cấp ("clean core"). Không sửa code Core |
| **Không vượt qua bảo mật** | Workflow gọi projection thì người chạy vẫn phải **có quyền** trên projection đó |
| Chuyển môi trường bằng **ACP** (Application Configuration Package) | Giống các cấu hình khác. Không đi qua Git/Build Place như code |

### 48.2 Workflow nằm ở đâu trong kiến trúc

```
 Người dùng bấm Lưu / bấm nút  ──►  Projection (DEV-03)  ──►  Entity (DEV-02)
                                        │  ▲
                     Projection Action  │  │  workflow gọi lại các API của IFS
                     Configuration      ▼  │
                                  ┌───────────────┐        ┌─────────────────┐
                                  │   WORKFLOW    │ ─REST─►│ Hệ thống ngoài  │
                                  │ (sơ đồ BPMN)  │        └─────────────────┘
                                  └───────────────┘
```
- Workflow **chen vào** lời gọi projection: chạy **trước** hoặc **sau** thao tác chính, hoặc chạy **sau đó** ở chế độ bất đồng bộ (mục 50).
- Bên trong workflow, mọi thao tác dữ liệu đều đi qua **API của IFS** (projection), **không** sửa thẳng bảng (giống nguyên tắc ở mục 2.1).

---

## 49. Ba loại workflow

> 💡 **Nói đơn giản**: mỗi yêu cầu (a), (b), (c) trong câu chuyện ứng với một loại:
> - **Validation** = "**người gác cổng**": kiểm tra, sai thì **chặn lại** kèm thông báo.
> - **Process Enrichment** = "**người làm hộ**": tự động làm thêm việc, như tạo bản ghi liên quan, cập nhật dữ liệu, gọi hệ thống khác.
> - **User Interaction** = "**người hỏi ý**": hiện **form** để hỏi người dùng rồi dùng câu trả lời ở các bước sau.

| Loại | Mục đích | Ví dụ | Thời điểm thường dùng | Lưu ý |
|---|---|---|---|---|
| **Validation** 📘 | Chặn thao tác khi vi phạm luật, dùng **IFS Failure Event** với thông báo theo ngôn ngữ | (a) Ngân sách > 1 triệu mà thiếu người duyệt thì không cho lưu | **Before** (có khi After) | Chỉ để chặn, không phải để gửi thông báo |
| **Process Enrichment** 📘 | Đọc, tạo, sửa dữ liệu; gọi projection; gọi REST | (b) Phát hành thì tạo ghi chú và gửi sang hệ thống quảng cáo | After hoặc **Asynchronous** | Giữ thao tác nhỏ và **an toàn khi chạy lại** |
| **User Interaction** 📘 | Hiện form IFS Cloud Web cho **chính người đang thao tác**, dùng giá trị họ nhập | (c) Hỏi "chép cả diễn viên?" | **After**, hoặc mở từ **nút bấm** | Không phải hộp thư phê duyệt cho người khác |

---

## 50. Gắn workflow vào đâu và lúc nào (trigger và timing)

> 💡 **Nói đơn giản**: vẽ xong workflow thì nó **chưa chạy**. Phải **gắn** nó vào một sự kiện. Có 4 cách gắn:
> 1. Khi có thao tác trên **projection**: lưu, sửa, xóa, hoặc gọi một action. Đây là cách hay dùng nhất.
> 2. Khi có **sự kiện** (Event Action).
> 3. Khi người dùng **bấm một nút** do bạn thêm.
> 4. Do **hệ thống ngoài gọi** qua REST.
>
> Với cách 1, còn phải chọn **chạy lúc nào**: **trước**, **sau**, hay **"để sau"** (bất đồng bộ).

### 50.1 Các cách kích hoạt 📘

| Cách | Cấu hình | Dùng khi |
|---|---|---|
| **Projection Action Configuration** | Chọn projection → loại **`DATA`** (CRUD trên một entityset: insert/update/delete) hoặc **`CALL`** (một action/function cụ thể) → timing → loại workflow → **Enable** | Gắn vào lưu dữ liệu hoặc vào action như `ReleaseMovie` |
| **Event Action** (loại **Workflow**) | Custom Event → event action kiểu Workflow | Gắn vào sự kiện của entity |
| **Workflow Command** | Thêm command **ExecuteWorkflow** vào trang bằng **Page Designer**, truyền khóa của bản ghi vào workflow | Nút bấm chủ động, thường đi kèm form hỏi người dùng |
| **REST (engine-rest)** | `POST .../main/ifsapplications/projection/engine-rest/process-definition/key/<ProcessKey>/start` với body `variables` 📘 | Hệ thống ngoài muốn chạy một chuỗi nghiệp vụ trong một lời gọi |

> 📘 Workflow **được kích hoạt bởi projection** sẽ chạy **bất kể ai gọi projection**: màn hình, hay hệ thống ngoài qua API (DEV-04). Đây là điểm khác với điều kiện ở client (DEV-05 mục 37.1).

### 50.2 Timing: Before, After, Asynchronous 📘

| Timing | Chạy khi nào | Transaction | Lỗi thì sao |
|---|---|---|---|
| **Before** | **Trước** thao tác chính (trước khi entity lưu) | **Cùng** transaction | Workflow lỗi thì **rollback cả thao tác** |
| **After** | **Sau** thao tác chính | **Cùng** transaction | Workflow lỗi thì **rollback cả thao tác** (dữ liệu vừa lưu cũng bị hủy) |
| **Asynchronous** | **Ghi nhận lại**, chạy **sau đó** | **Transaction riêng** | Thao tác chính **đã lưu**. Lỗi của workflow phải **tự thiết kế cách xử lý** |

So với .NET:
- Before/After ≈ code chạy **trong cùng** `SaveChanges()` / transaction.
- Asynchronous ≈ **đẩy vào queue** cho background job xử lý.

⚠️ Quy tắc chọn timing 📘:
- **Validation** → Before.
- **Gọi hệ thống ngoài, việc tốn thời gian** → **Asynchronous**. Đừng để người dùng chờ, và đừng để lỗi của hệ thống ngoài làm hỏng thao tác lưu.
- **Không** gọi REST ra ngoài hay chạy vòng lặp khó đoán trong workflow **Before** đồng bộ.

---

## 51. Các "viên gạch" để vẽ workflow

> 💡 **Nói đơn giản**: một workflow là chuỗi các **ô** nối bằng **mũi tên**.
> - Mỗi ô làm một việc: đọc dữ liệu, kiểm tra, gọi API, hỏi người dùng…
> - **Hình thoi** (gateway) là chỗ **rẽ nhánh** theo điều kiện, giống `if/else`.
> - Mọi đường đi đều phải **kết thúc** ở một nút End.

### 51.1 Các phần tử thường dùng 📘

| Phần tử | Hình | Làm gì | Giống code |
|---|---|---|---|
| **Start event** | ○ | Điểm bắt đầu | Đầu hàm |
| **End event** | ◉ | Kết thúc. **Mọi nhánh đều phải có End** | `return` |
| **Exclusive gateway** | ◇ | Rẽ nhánh theo điều kiện. **Đặt nhãn cho mọi nhánh**, và luôn có nhánh mặc định | `if / else` |
| **IFS API task** (projection) | ▭ | Gọi một **thao tác của projection** (đọc, tạo, sửa, xóa, gọi action/function), chọn từ API Explorer | Gọi service/API |
| **IFS REST Call task** | ▭ | Gọi **REST API bên ngoài** | `HttpClient` |
| **Script task** | ▭ | Đoạn **script ngắn** biến đổi dữ liệu, tính toán | Hàm tiện ích |
| **User task / IFS user form** | ▭ | Hiện **form** cho người dùng nhập | Modal/dialog |
| **IFS Failure Event** | ⊗ | Kết thúc bằng **lỗi** kèm thông báo đa ngôn ngữ, khiến thao tác bị **rollback** | `throw new BusinessException(...)` |

### 51.2 Ví dụ sơ đồ: yêu cầu (a) 📘
```
 ○ Start
   │
 ▭ IFS API task: đọc Movie (Budget, ApproverId)
   │
 ◇ "Budget > 1.000.000 VÀ ApproverId trống?"
   ├── Không ──► ◉ End  (cho lưu bình thường)
   └── Có ─────► ⊗ IFS Failure Event: "MOVIE_APPROVER_REQUIRED"  (chặn, rollback)
```

---

## 52. Biến, biểu thức và script

> 💡 **Nói đơn giản**
> - Workflow có **biến** (variable) để truyền dữ liệu giữa các ô. Ví dụ ô 1 đọc `Budget` vào biến, ô 2 dùng biến đó để so sánh.
> - Chỗ nào cần **dùng giá trị của biến** thì viết **`${TênBiến}`**.
> - Logic nhỏ (ghép chuỗi, xử lý JSON, đổi định dạng) thì viết **script ngắn bằng JavaScript** trong Script task.

### 52.1 Biến đến từ đâu 📘🧠

| Nguồn | Ví dụ |
|---|---|
| Dữ liệu của thao tác kích hoạt (projection) 🧠 | Các attribute của bản ghi đang lưu, khóa của bản ghi, ví dụ `MovieId`, `Budget` |
| Tham số truyền vào từ **command** 📘 | Nút truyền `TaskSeq` vào workflow |
| Kết quả của **IFS API task** 📘 | Bản ghi đọc được, **ETag** để dùng khi sửa |
| Kết quả của **REST task**, lọc bằng **JSONPath** 📘 | `_apiResponse` ← `$.apiResponse` |
| Biến tự đặt trong **script** 🧠 | `execution.setVariable("isValid", true)` |
| 📘 Biến hệ thống, ví dụ `ifsBpaProjectionOperation` | Cho biết thao tác projection đang chạy |

⚠️ Đặt tên biến **có ý nghĩa** (`requiresApprover`, `movieBudget`), không dùng `Variable_1` 📘.

### 52.2 Biểu thức 📘
- Các ô cấu hình dùng **`${...}`** để lấy giá trị biến, ví dụ tham số `CustomerId = ${CustomerId}`, body REST `{"CustomerId": "${CustomerId}"}`.
- 📘 Có nhiều loại cú pháp tùy chỗ: **JUEL** cho trường biểu thức, **JavaScript/Camunda expression** ở gateway, **JavaScript** trong script task. Dùng đúng loại mà ô đó hỗ trợ, và **test trên đúng release**.

### 52.3 Script task 🧠
```javascript
// Kiểm tra kết quả đọc được có dữ liệu không, rồi lưu vào biến dùng cho gateway
var rows = execution.getVariable("GetObjConnResultSet");
execution.setVariable("isValid", rows != null && rows.size() > 0);
```
- 📘 Giữ script **ngắn, dễ đọc, có thể review**. Đừng viết lại nghiệp vụ ERP trong script.
- 📘 Có lỗi tương thích kiểu dữ liệu khi xử lý JSON. Ví dụ có trường hợp phải bọc giá trị bằng `String(...)` thì mới gọi `prop()` được. Hãy test kỹ.

---

## 53. Validation workflow

> 💡 **Nói đơn giản**: validation workflow là **"luật kiểm tra không cần code"**. Nó chạy **trước** khi lưu (Before). Thấy vi phạm thì kết thúc bằng **Failure Event**: IFS **không lưu**, và hiện thông báo lỗi cho người dùng, hoặc trả lỗi cho hệ thống gọi API.

### 53.1 Cách làm 📘
1. Vẽ: Start → (đọc dữ liệu cần thiết) → Gateway điều kiện → End **hoặc** **IFS Failure Event**.
2. Failure Event: đặt **Error ID**, ví dụ `SC_PR_EXCEPTION_REF_REQUIRED`, và **message cho từng ngôn ngữ** người dùng sử dụng.
3. Gắn bằng Projection Action Configuration:
   - Loại `DATA` (insert/update) hoặc `CALL` (một action).
   - Timing **Before**.
   - Loại **Validation**.
   - **Enable**.
4. Test cả qua **giao diện** lẫn qua **API** (Postman). Cả hai đều phải bị chặn 📘.

### 53.2 Validation workflow hay code ở entity?

| | Validation workflow | `Check_Insert___` / `Check_Common___` (DEV-02) |
|---|---|---|
| Ai làm được | Người cấu hình (consultant/admin) có quyền BPA | Developer có Developer Studio |
| Triển khai | Vẽ, deploy trong trình duyệt, chuyển bằng ACP | Code → Git → build → delivery |
| Phạm vi | Theo **projection** được cấu hình (`DATA`/`CALL`) | **Mọi** đường ghi qua `<Entity>_API`, kể cả code PL/SQL khác |
| Hiệu năng | Thêm một vòng xử lý của engine | Chạy thẳng trong package |
| Phù hợp | Luật riêng của khách hàng, hay thay đổi, ít logic | Luật **cốt lõi**, bắt buộc mọi nơi, logic phức tạp |

⚠️ 🧠 Workflow gắn với **một projection** cụ thể. Nếu cùng entity còn được ghi qua **projection khác** hoặc qua PL/SQL khác, luật trong workflow có thể **không chạy**. Luật **bắt buộc tuyệt đối** thì đặt ở entity.

---

## 54. User Interaction: hỏi người dùng bằng form

> 💡 **Nói đơn giản**: workflow có thể **dừng lại hiện một form**, ví dụ "Chép cả diễn viên? Có / Không", rồi **dùng câu trả lời** ở các bước sau. Form này được vẽ ngay trong workflow, không cần viết `.client`.

### 54.1 Cách dùng 📘
- Thêm **User Task** và thiết kế form: tiêu đề, các field, nhãn theo ngôn ngữ, field chỉ đọc, nút Cancel.
- Thường kích hoạt bằng **Workflow Command** (nút trên trang), hoặc bằng Projection Action timing **After**.

### 54.2 Giới hạn cần biết 📘

| Giới hạn | Ý nghĩa |
|---|---|
| **Transaction bị chia ở form** | Các bước **trước** form commit cùng nhau. Form là một transaction riêng. Các bước **sau** form ở transaction khác. Lỗi ở bước sau **không** rollback được các bước trước form |
| **Không có LOV của IFS** trong form | Chỉ có danh sách giá trị **tĩnh** định nghĩa trong form |
| **Không dùng form trong workflow bất đồng bộ** | Kết quả là workflow chạy nền bị treo dở |
| Field ID **không có dấu cách** | Dùng camelCase hoặc dấu gạch dưới |
| Không có thông báo dạng toast | Muốn báo kết quả thì dùng một form chỉ đọc |

> Khi cần giao diện phức tạp (LOV, master–detail, nhiều bước có kiểm tra) thì dùng **dialog/assistant** của `.client` (DEV-05 mục 44).

---

## 55. Gọi API trong workflow

> 💡 **Nói đơn giản**: workflow hay phải gọi API theo 2 hướng.
> - **Vào trong IFS**: dùng **IFS API task** gọi projection. Đó chính là các API bạn đã học ở DEV-03/04, chọn bằng API Explorer.
> - **Ra ngoài IFS**: dùng **IFS REST Call task**. Đây là một cách làm "chiều ra" (DEV-04 mục 35) mà không cần IFS Connect.

### 55.1 IFS API task (gọi projection) 📘

| Thiết lập | Ví dụ |
|---|---|
| Action | `READ`, `CALL` (gọi action/function), tạo, sửa… 🧠 |
| Projection | `CustomerHandling` |
| Entity set | `CustomerInfoSet` |
| Tham số | `CustomerId = ${CustomerId}` |
| Kết quả | Lưu vào biến; với READ có thể lưu **ETag** để sửa sau |

- 📘 Tìm tên projection, entityset, action và tham số bằng **API Explorer** (DEV-04 mục 29). Có thể bắt chước đúng lời gọi mà màn hình đang gửi (debug console → Server invokes).
- 📘 Chỉ truyền **các giá trị mà thao tác cần**. **Không** dùng IFS API task để "giả" lệnh SQL lên bảng.
- 📘 Mẹo: đọc lại chính entity đang lưu bằng IFS API task trong workflow, thay vì đọc trong event action, để tránh lỗi *table mutating*.

### 55.2 IFS REST Call task (gọi ra ngoài) 📘

| Thiết lập | Ví dụ |
|---|---|
| Method, URL | `POST https://partner.example.com/api/movies` |
| Header | `Content-Type: application/json` |
| Body (template) | `{"MovieId": "${MovieId}", "Title": "${Title}"}` |
| Output | JSONPath `$.apiResponse` → biến `_apiResponse`; toàn bộ response → `_Response` |
| Mã HTTP | Lưu lại để gateway rẽ nhánh theo thành công hoặc lỗi |

- **IFS REST Task Configurations** (24R2 trở đi) 📘:
  - **Tham số hóa URL** và đặt giá trị cho từng môi trường (CFG/UAT/PRD) ở một trang riêng, ngoài Designer.
  - Hỗ trợ **OAuth** (24R2).
  - Header bí mật đặt bằng kiểu "Free Text".
- ⚠️ Giới hạn 📘:
  - **Không có log có sẵn** cho request/response REST.
  - Bản cũ không hỗ trợ xác thực hay đọc header của response.
  - Hệ thống ngoài có thể chặn theo **IP**.
- Khi chuyển môi trường bằng ACP, **thông tin xác thực không đi kèm** 📘. Phải cấu hình lại secret ở môi trường đích.
- Các nguyên tắc của DEV-04 vẫn áp dụng: **timeout**, **retry có kiểm soát**, **an toàn khi gọi lại** (mục 33), và **quyền tối thiểu**.
- 📘 Tích hợp phức tạp, khối lượng lớn, cần theo dõi message tốt thì dùng **IFS Connect** (DEV-04 mục 35). Workflow hợp với tích hợp **nhỏ, thời gian thực**.

### 55.3 Gọi workflow khác 📘
- *Call activity* (gọi workflow con) **không dùng được** trên IFS.
- Cách thay thế:
  - Workflow 1 gọi một **action "trung gian"** của projection; workflow 2 được gắn vào action đó (khuyến nghị).
  - Hoặc gọi REST `engine-rest/.../start`. Nhưng cách này chạy ở transaction riêng, chạy bằng service user và chậm hơn, nên **không khuyến khích**.
- 📘 Tránh workflow "ôm tất cả" (*God workflow*). Hãy chia thành nhiều workflow nhỏ.

---

## 56. Vòng đời: version, deploy, quyền, theo dõi, chuyển môi trường

> 💡 **Nói đơn giản**: workflow cũng có "vòng đời" giống code, chỉ là làm trong trình duyệt:
> - **Vẽ** một version → **kiểm tra** → **deploy**. Version đã deploy bị **khóa**, muốn sửa thì tạo version mới.
> - **Gắn** vào trigger và **bật** lên.
> - **Theo dõi** lúc chạy.
> - **Đóng gói** chuyển sang môi trường khác.

### 56.1 Version và deploy 📘
- Nơi quản lý: **Solution Manager → Workflow Manager → Workflow** (danh sách workflow và các version).
- **Process Key**: dưới 200 ký tự, ngắn gọn và **cố định**. Ví dụ `SC_PR_POLICY_EXCEPTION_GUARD`.
- Tạo version mới: đặt nhãn version, **upload file `.bpmn`**, hoặc **clone** version cũ.
- Version **chưa deploy** thì sửa được. **Đã deploy** thì thành **Active** và **bị khóa vĩnh viễn**.
- Mỗi workflow chỉ có **một version Active**. Các version cũ giữ lại ở trạng thái inactive, dùng để **quay lui** khi cần.
- ⚠️ **Deploy thôi thì chưa chạy.** Version Active còn cần một trigger (projection action, event action hoặc command) **đang được Enable**.

### 56.2 Kiểm tra trước khi deploy 📘
- **Validate BPMN Diagram**: kiểm tra lỗi của sơ đồ.
- **Inspect BPMN Diagram**: **chạy thử** với dữ liệu đầu vào tự nhập, xem từng bước. Có thể lưu bộ dữ liệu test.
  - Inspect **không chứng minh** tích hợp thật chạy đúng, nên vẫn phải test trên môi trường.
  - Đừng tăng timeout debug quá cao, vì sẽ làm transaction dài và tốn tài nguyên.

### 56.3 Quyền 📘
- `FND_BPA_AUTHOR_FNDWF`: **thiết kế** workflow.
- `FND_BPA_ADMIN_FNDWF`: **quản trị** workflow.
- Người dùng cuối: quyền chạy workflow, **và** quyền trên **các projection mà workflow gọi**. Workflow không vượt qua bảo mật.

### 56.4 Theo dõi và debug 📘
- **IFS Cloud Web DevTools**: xem **trace** của workflow (Process Key, loại, timing, trigger, thứ tự chạy).
  - Với workflow **Asynchronous**, trace chỉ hiện tiền tố `POSTED` (đã xếp hàng), không có chi tiết lúc chạy → phải theo dõi **kết quả nghiệp vụ** riêng.
- **Workflow Status lobbies**: các instance đang chạy, user task đang mở, số liệu deploy và chạy.
- Lời gọi projection **bên trong** workflow không hiện trong trace mạng của DevTools (DEV-04 mục 34.2).

### 56.5 Chuyển môi trường 📘
- Đóng gói **workflow cùng cấu hình trigger** vào **ACP** (Application Configuration Package).
- Workflow Active khi import qua ACP sẽ được **tự deploy** ở môi trường đích.
- REST Task chỉ mang theo tên, mô tả và loại. **Thông tin xác thực không đi kèm**.
- ⚠️ Rủi ro đã biết: workflow deploy **lỗi** khi import, nhưng cấu hình projection action vẫn được cài và **đang bật** → gây lỗi lúc chạy. Luôn **kiểm tra sau khi import**.
- Sau **mỗi lần nâng cấp release**: kiểm tra lại metadata của projection, tham số event, quyền, deploy, quay lui và xử lý bất đồng bộ.

---

## 57. Khi nào dùng workflow, khi nào viết code

> 💡 **Nói đơn giản**: workflow **nhanh, không cần code, dễ đổi**. Nhưng nó không phải chỗ để **viết lại nghiệp vụ ERP**. Quy tắc: luật **cốt lõi và phức tạp** thì đặt ở entity; luật **riêng của khách, hay đổi, ít logic** thì làm bằng workflow. (Cách chọn giữa các kiểu tùy biến được học kỹ ở [DEV-07, mục 61](#61-chọn-cách-tùy-biến-cây-quyết-định).)

| Yêu cầu | Nên dùng | Vì sao |
|---|---|---|
| Kiểm tra đơn giản, riêng của khách hàng, có thể đổi sau | **Validation workflow** (Before) | Không code, không cần delivery |
| Luật bắt buộc ở **mọi** đường ghi dữ liệu, logic phức tạp, cần hiệu năng | **Entity** `Check_*___` (DEV-02) | Chạy ở mọi nơi, nhanh, test được bằng unit test |
| Sau khi lưu thì tạo hoặc cập nhật vài bản ghi liên quan | **Process Enrichment** (After/Async) | Ít logic |
| Gửi dữ liệu nhỏ sang hệ thống ngoài, gần thời gian thực | Enrichment **Asynchronous** + REST task | Không làm chậm người dùng |
| Tích hợp khối lượng lớn, cần hàng đợi và chạy lại message | **IFS Connect** (DEV-04 mục 35) | Có công cụ theo dõi message |
| Hỏi người dùng vài câu đơn giản | **User Interaction** + command | Không cần `.client` |
| Màn hình phức tạp (LOV, master–detail, nhiều bước có kiểm tra) | **Dialog/Assistant** trong `.client` (DEV-05) | Form workflow không có LOV |
| Quy trình phê duyệt nhiều người, nhiều cấp | 🧠 Tính năng phê duyệt chuẩn của IFS (authorization), workflow chỉ bổ trợ | User form không phải hộp thư phê duyệt 📘 |

**Checklist trước khi deploy một workflow** 📘:
1. Process Key rõ nghĩa và cố định. Biến đặt tên có ý nghĩa.
2. Mọi nhánh gateway đều có **nhãn** và có nhánh **mặc định**. Mọi đường đi đều có **End**.
3. Timing đúng: **Before** cho validation; **Async** cho REST và việc tốn thời gian. Không gọi REST trong Before.
4. Message của Failure Event có đủ **mọi ngôn ngữ** đang dùng.
5. Đã **Validate + Inspect**. Đã test qua **UI** và qua **API**, bằng **user không phải admin**.
6. Thao tác ghi và REST **an toàn khi chạy lại**. Workflow async có cách **phát hiện và xử lý lỗi**.
7. Đóng gói **cả trigger** vào ACP, ghi lại cấu hình secret cần tạo ở môi trường đích.

---

# Phần VII — Tailoring Decision (DEV-07)

> **Năng lực cần đạt:** Biết khi nào không nên customize.
>
> **Về nguồn của phần này:** các đoạn 📘 lấy từ **Tailoring Guide 26r1** trên docs.ifs.com: Tailoring Overview, Tailoring Lifecycle, Configuration Best Practices, Customization Best Practices, Restrict LAA, Discouraged Customization Areas, ACP Known Limitations. Nội dung được **diễn đạt lại** bằng tiếng Việt, không phải bản dịch nguyên văn. Trước khi trích dẫn cho khách hàng, hãy mở lại trang gốc (link ở cuối file).
>
> 📖 **Tóm tắt cả phần bằng một câu chuyện**
> Khách hàng yêu cầu: "Thêm ô **Người duyệt** vào màn hình Movie. Phim có ngân sách trên 1 triệu thì bắt buộc nhập ô này."
> Sau DEV-02 đến DEV-06, bạn biết ít nhất **4 cách** làm:
> - **Không code**: Custom Attribute + Page Designer + validation workflow (DEV-05, DEV-06).
> - **Code**: `-Cust.entity` + `-Cust.projection` + `-Cust.client` + `Check_Common___` (DEV-02, 03, 05).
> - **Bên ngoài**: một app riêng (Power Apps, .NET…) gọi API của IFS (DEV-04).
> - **Không làm gì**: đổi quy trình nghiệp vụ cho khớp với chức năng chuẩn của IFS.
>
> Cách nào cũng "chạy được". Câu hỏi của DEV-07 là: **cách nào rẻ nhất trong suốt vòng đời hệ thống**, nhất là khi IFS ra bản cập nhật vài tháng một lần.
> 1. Ba **loại** tailoring: làm ở trong, ở ngoài hay chỉ cấu hình (mục 58).
> 2. Ba **mức** tailoring, và mức càng cao thì nâng cấp càng đắt (mục 59).
> 3. Những gì làm được **không cần code** (mục 60).
> 4. **Cây quyết định** chọn cách làm (mục 61).
> 5. Luật khi kết hợp các cách, và những điều **cấm** (mục 62).
> 6. Những vùng IFS khuyên **đừng customize** (mục 63).
> 7. Thiết kế an toàn khi nâng cấp, và cách **ghi lại quyết định** (mục 64).

## 58. Tailoring là gì: ba loại tailoring

> 💡 **Nói đơn giản**
> - **Tailoring** = mọi cách "may đo" IFS chuẩn cho vừa với khách hàng.
> - IFS chia tailoring thành 3 loại, theo **chỗ đặt thay đổi**:
>   - **Configuration**: chỉnh **trên ứng dụng đang chạy** bằng các designer (Page Designer, Workflow Designer…). Không có code biên dịch.
>   - **Extend on the outside**: xây **bên ngoài** IFS (Power Apps, Boomi, app .NET của bạn) và nói chuyện với IFS **chỉ qua API**.
>   - **Extend on the inside** (còn gọi là **Customization**): sửa **bên trong** bằng Developer Studio và layer Cust. Đây chính là những gì bạn học ở DEV-02, 03, 05.
> - So với .NET:
>   - Configuration ≈ đổi cấu hình qua màn hình admin, feature flag.
>   - Outside ≈ một microservice riêng gọi REST API.
>   - Inside ≈ sửa source của một thư viện bên thứ ba. Layer Cust giúp merge dễ hơn, nhưng vẫn là sửa source.

### 58.1 So sánh ba loại 📘

| | Extend on the outside | Configuration | Extend on the inside (Customization) |
|---|---|---|---|
| **Dùng khi** | App hoặc tự động hóa trải qua **nhiều hệ thống**; cần giao diện bên ngoài | Thay đổi **nhỏ hoặc tạm thời**; power user hoặc consultant tự làm được | Thêm **năng lực lớn**, **ghi đè business logic**, cần quản lý và truy vết chặt nhất |
| **Ai làm** | Integration developer | Power user, application consultant | Developer |
| **Công cụ** | Power Apps, OutSystems, Mendix, Boomi, Logic Apps, SnapLogic, webMethods… | Lobby, Page, Workflow, Report Designer; công cụ cấu hình trong Solution Manager | IFS Developer Studio |
| **Làm ở đâu** | Ngoài IFS Cloud | Build Place **hoặc** Use Place (DEV-08 mục 65) | **Chỉ** Build Place |
| **Lưu ở đâu** | Ngoài Customer Solution repo | Export ra file, lưu trong Customer Solution repo | Model và code trong Customer Solution repo |
| **Đi sang môi trường khác bằng** | Tự quản, ngoài Lifecycle Experience | Publish trên môi trường, export, đưa vào delivery hoặc import (DEV-08 mục 67) | Commit → build → **delivery** (DEV-08 mục 66) |
| **Mức tailoring tương ứng** (mục 59) | Core, Configured, Customized | Configured, Customized | Customized |

### 58.2 Tailoring type khác CRIM 📘
- **CRIM** = **C**onfigurations, **R**eports, **I**ntegrations, **M**odifications. Đây là cách dự án gọi **kết quả mong muốn**, thường thấy trong danh sách gap mà BA lập.
- **Tailoring type** = **cách làm** để đạt kết quả đó.
- Một CRIM thường cần **nhiều** tailoring item. 🧠 Ví dụ CRIM "Báo cáo phim theo đạo diễn" = Custom Attribute (config) + Query Designer (config) + layout báo cáo.

---

## 59. Ba mức tailoring: Core, Configured, Customized

> 💡 **Nói đơn giản**: mức càng cao thì càng **"xâm lấn"** vào hệ thống, và **mỗi lần nâng cấp càng tốn công**. Nguyên tắc của IFS: **giữ mức thấp nhất có thể**, nhưng **đừng ép** yêu cầu vào một công cụ không hợp với nó.

| | **Core** | **Configured** | **Customized** |
|---|---|---|---|
| Ý nghĩa 📘 | Gần chuẩn nhất. Chỉ có personalization và cấu hình liên quan đến điều hướng | Gần chuẩn. Được dùng **mọi** configuration và mọi API | Thêm **toàn bộ** công cụ của developer |
| Người làm 📘 | End user, integration developer | Power user, application consultant, integration developer | Application developer (low-code DSL hoặc full code) |
| Khi nâng cấp 📘 | **Tự động** | Có impact analysis, cập nhật dữ liệu tự động, hỗ trợ cập nhật configuration | Có hướng dẫn cho developer, hỗ trợ merge/uplift phần override và phần thêm mới |

- 📘 Hiện tại các mức này mới là **guideline**. IFS dự kiến sẽ làm rõ hơn dần.
- 🧠 **Personalization** = người dùng tự chỉnh cách **mình** nhìn dữ liệu: lưu bộ lọc, đổi thứ tự cột… Nó không ảnh hưởng người khác, nên không cần quản lý như tailoring.
- ⚠️ 🧠 Mức của **cả hệ thống** = **mức cao nhất** đang dùng. Chỉ cần **một** file `-Cust.plsql` là dự án đã ở mức Customized. Từ đó, mỗi lần Service Update hoặc Release Update đều phải có developer kiểm tra và uplift code (DEV-08 mục 71).

---

## 60. Bộ công cụ Configuration: làm được gì mà không cần code

> 💡 **Nói đơn giản**: trước khi mở Developer Studio, hãy **duyệt qua danh sách này**. Phần lớn yêu cầu kiểu "thêm ô, ẩn ô, đổi nhãn, thêm nút, kiểm tra thêm, gửi thông tin đi" đều làm được ở đây.

| Công cụ 📘 | Làm được gì | Đã gặp ở |
|---|---|---|
| **Page Designer** | Thêm, ẩn, đổi nhãn field; Commands; Computed Fields; Conditional Fields; Conditional Field Validations; Conditional Default Values; Required Attribute; Translations; Rebase Client Configurations | DEV-05 mục 37.2, 46 |
| **Navigator Designer** | Sửa menu | DEV-05 mục 39 |
| **Entity Configurations** | **Custom Attributes** (thêm cột vào entity chuẩn), **Custom Entities** (bảng mới), **Custom Enumerations** | DEV-02 mục 12.5 |
| **Projection Configurations** | Lộ custom attribute/entity qua API; tạo API mới bằng cấu hình | DEV-03 mục 27 |
| **Custom Events + Event Actions** | Phản ứng khi dữ liệu thay đổi: gửi email, chạy workflow… | DEV-06 mục 50 |
| **Workflows (BPA)** | Validation, Process Enrichment, User Interaction | DEV-06 |
| **Query Designer** | Nguồn dữ liệu mới cho page, lobby, tích hợp | |
| **Lobby Configuration** | Trang tổng quan: data source, element | |
| **Report Designer / Quick Report** | Báo cáo | |
| Object Connections, Configuration Context, Appearance Designer | Liên kết đối tượng; cấu hình theo ngữ cảnh 🧠 (company, nhóm người dùng…); giao diện | |
| **Application Configuration Package (ACP)** | Đóng gói configuration để chuyển môi trường | DEV-06 mục 56.5, DEV-08 mục 67 |

**Best practice khi cấu hình** 📘:
- **ACP là tập con trỏ** (pointer) tới các configuration item, **không phải ảnh chụp**. Chỉ khi export ra file thì trạng thái lúc đó mới được chụp lại.
- Đưa **mọi** configuration item vào một ACP, để không sót cái nào. Mỗi item chỉ thuộc **một** ACP.
- Có thể chia mỗi khối chức năng một ACP. Khi đã ổn định thì gộp lại thành ít ACP lớn hơn.
- Đặt **prefix** cho tên ACP: `IFS`, tên partner, hoặc tên người tạo.
- **Commit ACP vào Customer Solution repo** để làm được impact analysis khi nâng cấp.
- Projection Configuration: đặt tên association thể hiện rõ quan hệ cha–con.
- Tránh khối code lớn trong configuration. Chú ý hiệu năng. Theo chuẩn đặt tên. Ghi lại mục đích và phụ thuộc.
- 🧠 IFS Community: trang có hơn 15–20 custom attribute đôi khi bị chậm.

---

## 61. Chọn cách tùy biến: cây quyết định

> 💡 **Nói đơn giản**: đi từ trên xuống, và **dừng ở bậc đầu tiên** đáp ứng được yêu cầu.

```
Yêu cầu mới
 │
 ├─ 0. Chuẩn IFS đã có chưa? (tính năng, tham số, quy trình tương đương)   → Dùng chuẩn, đổi quy trình   🧠
 ├─ 1. Chỉ là cách MỘT người nhìn dữ liệu?                                 → Personalization
 ├─ 2. Làm được bằng Configuration (mục 60)?                               → Configuration
 ├─ 3. App/tự động hóa qua nhiều hệ thống, UX bên ngoài, tích hợp?         → Extend on the outside (API Premium)
 ├─ 4. Phải đổi/ghi đè business logic, năng lực lớn, cần governance cao?   → Extend on the inside
 │       ├─ Tính năng mới, ít dính tới Core  → component MỚI của dự án
 │       ├─ Sửa tính năng Core               → layer Cust trong CÙNG module, @Override
 │       └─ Không còn đường nào khác         → @Overtake, ghi rõ lý do
 │
 └─ Rơi vào vùng "discouraged" (mục 63) hoặc component @Final (mục 62.4)?  → DỪNG. Quay lại bậc 0–3,
                                                                              hoặc thương lượng lại yêu cầu
```
📘 Nguyên tắc chính thức: giữ mức tailoring **thấp nhất** có thể, nhưng không ép yêu cầu vào sai loại.

### 61.1 Các câu hỏi giúp quyết định 🧠

| Câu hỏi | Nếu "có" thì nghiêng về |
|---|---|
| Luật phải đúng ở **mọi** đường ghi dữ liệu (mọi projection, PL/SQL khác, migration dữ liệu)? | **Inside** (entity), vì workflow chỉ gắn với một projection (DEV-06 mục 53.2) |
| Người bảo trì là consultant hoặc power user? Luật **hay đổi**? | **Configuration** |
| Cần tạo **bảng, view, package** PL/SQL? | **Inside**. Cấm làm trong configuration (mục 62.1) |
| Khối lượng dữ liệu lớn, cần hiệu năng hoặc hàng đợi? | **Inside**, hoặc **outside** (IFS Connect, middleware) (DEV-04 mục 35) |
| Cần giao diện khác hẳn, mobile, hoặc trải qua nhiều hệ thống? | **Outside** |
| Cần LOV, master–detail, nhiều bước có kiểm tra? | `.client` (**inside**). Form của workflow không đủ (DEV-06 mục 54.2) |
| Code cần **đọc/ghi** dữ liệu do configuration tạo ra? | Đưa dữ liệu đó vào **customization** (mục 62.1) |

### 61.2 Tình huống thường gặp 📘

| Yêu cầu | Nên làm | Không nên |
|---|---|---|
| Thêm field vào trang hoặc báo cáo có sẵn, **chỉ để hiển thị và lưu** | **Custom Attribute** + Page Designer / Report Designer | Override entity và page bằng `-Cust.*`: làm được nhưng không khuyến nghị cho trường hợp này |
| Chuyển menu PL/SQL tùy biến từ Enterprise Explorer cũ sang IFS Cloud Web | Customize projection của trang, thêm **action** mới, rồi gắn vào trang bằng **Custom Command** trong Page Designer. Hoặc tạo utility package mới có custom action | |
| Event action kiểu **Execute Online SQL** | Thay bằng **Workflow** hoặc **Query Designer**; hoặc chuyển thành customization | Tiếp tục dùng: IFS đang loại bỏ dần |

### 61.3 Áp dụng cho các yêu cầu Movie 🧠

| Yêu cầu | Chọn | Vì sao |
|---|---|---|
| Thêm ô "Người duyệt" để hiển thị và nhập | Custom Attribute + Page Designer | Chỉ lưu và hiển thị |
| Bắt buộc "Người duyệt" khi ngân sách > 1 triệu; chỉ nhập qua màn hình này; khách hay đổi ngưỡng | Validation workflow (Before) | Luật riêng của khách, hay đổi, ít logic |
| Ngân sách không được âm, ở **mọi** nơi | `Check_Common___` (inside) | Luật cốt lõi, phải đúng ở mọi đường ghi |
| Phim phát hành thì báo sang hệ thống quảng cáo (vài chục lần/ngày) | Workflow Async + REST task | Nhỏ, gần thời gian thực |
| Đồng bộ toàn bộ danh mục phim sang data warehouse mỗi đêm | Outside (middleware) hoặc IFS Connect | Khối lượng lớn, cần chạy lại khi lỗi |
| App mobile cho đạo diễn duyệt lịch quay | Outside, gọi API Premium hoặc custom projection | Giao diện ngoài IFS |
| Đổi công thức tính giá trên Customer Order | **Dừng**: vùng discouraged (mục 63) | Tìm tham số chuẩn trước, hoặc thương lượng lại yêu cầu |

---

## 62. Luật kết hợp và những điều cấm

> 💡 **Nói đơn giản**: có 3 luật vàng.
> 1. **Customization không được phụ thuộc configuration.** Chiều ngược lại thì được.
> 2. **Không tạo đối tượng database** (bảng, view, package) trong configuration.
> 3. **Không đụng vào platform/framework** của IFS.

### 62.1 Luật kết hợp 📘

```
 Configuration ──dựa trên──► Customization ──dựa trên──► Core     ✅ được phép
 Customization ──dựa trên──► Configuration                        ⛔ lỗi khi deploy/cài đặt
```
- **Không** để customization phụ thuộc configuration, vì sẽ gây **lỗi deploy hoặc cài đặt**.
  - Ví dụ sai: code `-Cust.plsql` đọc hoặc ghi một **Custom Attribute**.
  - Cách đúng: cần cột trong code thì thêm cột **trong customization** (`-Cust.entity` + `.ddlsource`).
  - Customization cũng không được dùng **Custom Enumeration**, **Custom Entity**, **Custom Event**.
  - 🧠 Lý do kỹ thuật: customization đến môi trường đích bằng delivery. Configuration thường được import **sau khi** delivery đã cài xong (DEV-08 mục 67). Nên lúc cài delivery, custom attribute mà code cần **chưa tồn tại**.
  - IFS dự kiến sẽ **chặn hẳn** việc deploy customization phụ thuộc configuration trong các bản sau.
- **Configuration dựa trên customization** thì được. Customization có thể đóng vai "interface" để người khác cấu hình tiếp lên trên.
- **Hạn chế SQL/PL/SQL trong configuration.** Khối code lớn thì đặt trong customization, rồi configuration gọi tới.
- **Không bao giờ** phát triển bảng, view, package PL/SQL như một phần của configuration.
- Nếu phần lớn một tính năng đã customize, hãy cân nhắc customize nốt phần còn lại. Trừ những thứ chỉ làm được bằng configuration, ví dụ layout.

### 62.2 Mẫu xấu cần loại bỏ: Execute Online SQL và utility package "lai" 📘
- Event action kiểu **Execute Online SQL** đã **deprecated**. Khi nâng cấp hoặc sau đó, xem từng cái và chọn: thay bằng Workflow, thay bằng outside, thay bằng inside, hoặc **xóa** nếu tính năng chuẩn mới đã đáp ứng.
- **Utility package/view** viết bằng Developer Studio để **đọc/ghi Custom Attribute**, được gọi từ Custom Event hoặc Custom Command:
  - Đây là customization phụ thuộc configuration, vi phạm luật 62.1.
  - Hậu quả: khó deploy bản cập nhật, khó support, khó giữ hệ thống ở bản mới nhất (Evergreen).
  - Utility package viết đúng quy trình và **không** phụ thuộc configuration thì không sao.
- Thay thế khuyến nghị:
  - **Workflow**: làm giàu dữ liệu, validation kèm cảnh báo/lỗi, hỏi người dùng; đọc được cả attribute chuẩn lẫn custom attribute.
  - **Query Designer**: nguồn dữ liệu mới cho page, lobby, tích hợp.

### 62.3 Điều cấm khi Extend on the inside 📘
- Chỉ sửa file layer **`-Cust`**, không bao giờ sửa file Core.
- Tạo ở **DEV trong Build Place**, commit vào repo, đi qua build pipeline. Đến Use Place **chỉ** bằng delivery.
- **Không** customize component platform, và tôn trọng component/model có `@Final` (mục 62.4).
- **Không** đánh dấu projection do customization tạo hoặc sửa là **Premium API**. Nhãn này dành riêng cho IFS.
- **Không** include fragment của layer Core vào model file của customization.
- **Không** customize hoặc phát triển chức năng cho **IFS.ai Copilot**.
- Đối tượng **mới** đặt trong **component mới** của dự án, theo chuẩn đặt tên.
  - Tính năng gắn chặt với Core (ví dụ layout báo cáo) thì để cùng module.
  - Sửa tính năng Core thì đặt ở layer Cust trong cùng module.
  - Tính năng mới, ít dính tới Core thì đặt ở module mới.
- `@Override` bất cứ khi nào có thể. `@Overtake` chỉ là **lựa chọn cuối cùng**, vì nó tạo ra một bản sao mà bạn phải tự bảo trì (mục 5.2).

### 62.4 Component bị khóa (`@Final`) 📘
- Từ **22R1**, các component platform/framework được đánh dấu **final**:
  - Không customize được model nào trong đó, và không thêm model custom mới vào đó.
  - **Code generation bị chặn** nếu có model trong component final đã bị customize. Muốn lên 22R1 trở đi thì phải gỡ các customization đó trước.
- Cách đánh dấu: cả component thì thêm một đoạn vào `deploy.ini` của component; một entity/projection thì đặt `@Final` ở đầu file `.entity`/`.projection`.
- Danh sách component final:

| Nhóm | Component |
|---|---|
| Development and Extensibility | FNDCOB, FNDDEV |
| Experience Framework | FNDTST |
| Infrastructure and Framework | FNDADM, FNDBAS, FNDDSS, FNDREM, FNDSCM |
| IoT, Workflow, Data | FNDCAT, FNDMIG, FNDRPL, FNDWF |
| Mobile Experience | FNDMOB |
| Automation | FNDSCH |
| Business Modeling, Reporting and Analytics | FNDRRE, BISERV, BRBASE, ISTOOL, BIAXSV, TABMFW, UCFONT, BUSMOD, CRYSTL, TMCRM, TMEAM, TMEMPA, TMGC, TMGL, TMINMA, TMPROC, TMPROJ, TMPRPE, TMSALE, TABMDL, PBIES |

So với C#: `@Final` ≈ `sealed`.

### 62.5 Extend on the outside cho đúng 📘
- Chỉ dùng **OData API**, **Information Sources** và **Events**. Không đọc thẳng database.
- Ưu tiên **Premium API**: tài liệu đầy đủ hơn, ổn định hơn qua các release (DEV-04 mục 28.2).
- **Ghi lại** đang dùng những API nào, để đánh giá ảnh hưởng khi nâng cấp. Thay các API đã deprecated.
- API chuẩn không đủ thì tạo API mới bằng **projection configuration** hoặc **customized projection**.
- Phần outside nằm **ngoài** Lifecycle Experience: không lưu trong Customer Solution repo, không deploy lên Build Place/Use Place. Bạn **tự quản** vòng đời của nó.

---

## 63. Những vùng không nên customize

📘 Nguồn: trang *Discouraged Customization Areas* (26r1).

> 💡 **Nói đơn giản**: IFS công bố danh sách các **"vùng khó"**. Về kỹ thuật vẫn customize được, nhưng rủi ro cao: logic phức tạp, khó đoán ảnh hưởng, nhạy về hiệu năng, hoặc không có source. Gặp yêu cầu rơi vào vùng này thì **mặc định trả lời "không"**: tìm tham số chuẩn hoặc làm bên ngoài. Nếu vẫn phải làm, ghi rõ rủi ro và để kiến trúc sư duyệt.

**Lý do bị xếp vào danh sách:**
- **Deprecated**: sẽ được viết lại hoặc bỏ.
- **Platform nature**: nền tảng không khuyến khích customize.
- **Complexity**: cần hiểu rất sâu code; khó đoán ảnh hưởng; sửa nhỏ cũng có thể làm chậm hệ thống.
- **Security**: dễ tạo lỗ hổng bảo mật.
- **Source Code**: không có source, hoặc không mở rộng được.

| Mảng | Vùng không khuyến khích customize | Loại rủi ro |
|---|---|---|
| Asset Management | VB macro (DOCMAN…); MWO Maintenance | Complexity |
| Experience | Tích hợp vào Web Client | Complexity |
| FSM | Schedule Board; File Import/Export; Warranty Calculation | Complexity |
| FSM | Contract Generation | Source Code |
| HCM | Position Structure; Time and Attendance; Time Reporting trên Web Client; logic phân quyền HCM; Time Registration & Expense Reporting | Complexity |
| Manufacturing | **Master Scheduling / MRP**; Shop Floor Workbench | Complexity |
| Manufacturing | CBS/APB (chương trình riêng ngoài framework ở bản cũ) | Source Code |
| Project | Application For Payment, Valuation Summary, Project Forecast (và Snapshot Matching, Spreading), Sub Contracting | Complexity |
| Service Management | MWO Service | Complexity |
| Supply Chain | Campaign; **MRP/CRP**; Customer/Supplier Statement Reports; Demand Planner; WADACO; Configure to Order; **Inventory Put away Logic** | Complexity |
| Supply Chain | **Price logic on Customer Order**; **Lead time calculations**; Supplier Invoice Matching; Transaction Based Supplier Invoice Consideration | Complexity (functional) |
| Framework | **IFS.ai Copilot** | Platform Nature |

- Danh sách này **còn được cập nhật** và **chưa đầy đủ**. Kiểm tra lại bản mới nhất trước khi tư vấn.
- Ngoài danh sách này, **mọi** component platform/framework đều **không** customize được (mục 62.4).

---

## 64. Thiết kế an toàn khi nâng cấp và ghi lại quyết định

> 💡 **Nói đơn giản**
> - IFS Cloud ra **Service Update (SU)** thường xuyên, và **Release Update (RU)** theo từng release (25R1, 25R2, 26R1…). **Evergreen** = luôn ở gần bản mới nhất.
> - 📘 Build Place hiện **banner cảnh báo** khi dự án chậm từ **3 SU** trở lên.
> - Mỗi tailoring là một khoản **"nợ"** phải trả lại **mỗi lần nâng cấp**. DEV-07 là để **vay ít nợ nhất** có thể.

### 64.1 Chi phí nâng cấp theo loại tailoring 🧠📘

| Tailoring | Khi có SU/RU phải làm gì |
|---|---|
| Configuration | Phân tích ảnh hưởng bằng Configuration Analyzer, Page Rebase, Lobby Analyzer 📘 (DEV-08 mục 71) |
| Inside, dùng `@Override` | Generate lại. Thường tự nhận bản sửa của Core. Impact Analyzer chỉ ra chỗ chồng lấn 📘 |
| Inside, dùng `@Overtake` | Phải **so sánh tay** với code Core mới, rồi merge lại |
| Workflow | Workflow Impact Analysis chỉ ra workflow gọi API có thay đổi không tương thích 📘 |
| Outside | Tự kiểm tra API đã deprecated hoặc đổi. Premium API ít đổi hơn 📘 |

⚠️ 🧠 "**Còn nguyên sau nâng cấp**" **không có nghĩa** là "**vẫn chạy đúng sau nâng cấp**". Configuration có thể không bị mất, nhưng hành vi của Core bên dưới đã đổi. Luôn **chạy lại bộ test**.

### 64.2 Mười nguyên tắc thiết kế an toàn khi nâng cấp
1. Giữ mức tailoring **thấp nhất** có thể (mục 59) 📘.
2. `@Override` thay vì `@Overtake`. Không đổi signature; thêm tham số mới ở cuối và có `DEFAULT` (mục 5.2) 📘.
3. Tính năng mới, ít dính tới Core thì đặt trong **component mới** 📘.
4. Không ghi thẳng bảng Core; luôn đi qua `<Entity>_API` (mục 2, 16).
5. Outside chỉ dùng API chính thức, ưu tiên **Premium**, và có danh sách API đang dùng 📘.
6. Không customize platform/framework, tránh vùng discouraged (mục 62.4, 63) 📘.
7. **Customization không phụ thuộc configuration** (mục 62.1) 📘.
8. **Mọi** tailoring nằm trong repo: code commit, configuration export thành ACP. Có tên, có prefix, có ghi lại mục đích và phụ thuộc 📘.
9. Tailoring không còn dùng thì **gỡ đi**, bằng cách **obsolete** chứ không xóa file (DEV-08 mục 68.4) 📘.
10. Có **bộ test lưu lại**: unit test PL/SQL, test API, test UI, để chạy lại sau mỗi SU/RU 🧠.

### 64.3 Ghi lại quyết định: Tailoring Decision Record 🧠
Giống **ADR** (Architecture Decision Record) trong dự án phần mềm. Mỗi yêu cầu có tailoring thì ghi một bản ngắn:

```markdown
## TDR-<số>: <tên yêu cầu>   (CRIM: <mã>)
- Yêu cầu nghiệp vụ:
- Đã kiểm tra chuẩn IFS: <tính năng/tham số đã xem> → vì sao chưa đủ
- Phương án đã xem xét (mỗi phương án 1–2 dòng ưu/nhược):
  - Configuration:
  - Extend on the outside:
  - Extend on the inside:
- Quyết định: <loại>. Mức tailoring của hệ thống sau thay đổi: Core / Configured / Customized
- Lý do (theo bảng mục 61.1):
- Có rơi vào vùng discouraged hoặc component @Final không?
- Phụ thuộc: <configuration nào dựa trên customization nào…>
- Ảnh hưởng khi nâng cấp, và cách kiểm tra lại sau SU/RU:
- Người duyệt:
```

---

# Phần VIII — Build / Deploy / Debug (DEV-08)

> **Năng lực cần đạt:** Hiểu flow DEV → TEST → UAT → PROD và cách xử lý lỗi.
>
> **Về nguồn của phần này:**
> - Đường đi của code và cấu hình: **IFS Lifecycle Experience Guide** (`docs.ifs.com/techdocs/ale/en/…`): Build Place, môi trường, Delivery, Configuration Management, Service Update, Release Update.
> - Debug: **Development 26r1** (Tracing and Diagnostics, Error Handling, Application Logger, IFS Cloud Web debugging) và IFS Community.
> - Trang chi tiết về **PL/SQL debugger** của Developer Studio bị CAPTCHA, chưa đọc được. Phần đó đánh dấu 🧠.
> - Nội dung được diễn đạt lại, không phải bản dịch nguyên văn.
>
> ⚠️ **Về tên môi trường:** Excel ghi "DEV → TEST → UAT → PROD". IFS dùng tên khác: **Build Place** (DEV, TOP, QAS, DEL, BAS) và **Use Place** (CFG, UAT, PRD). Mục 65.3 có bảng đối chiếu.
>
> 📖 **Tóm tắt cả phần bằng một câu chuyện**
> Màn hình Movie đã chạy tốt trên DB dev của bạn. Giờ cần đưa nó tới tay người dùng thật. Một tuần sau go-live, người dùng báo: "Bấm Phát hành phim thì báo lỗi."
> 1. Code và cấu hình **sống ở đâu**: Build Place và Use Place (mục 65).
> 2. Code đi từ branch tới production thế nào: **delivery** (mục 66).
> 3. Cấu hình (custom field, page, workflow) đi thế nào: **ACP qua Git** (mục 67).
> 4. Lỗi trên production thì **không rollback được**. Phải sửa tiến bằng **corrective delivery** (mục 68).
> 5. Tìm ra lỗi: công cụ debug theo từng tầng (mục 69).
> 6. Quy trình xử lý lỗi từ lúc nhận báo cáo đến lúc đóng (mục 70).
> 7. Khi IFS ra bản cập nhật: Service Update và Release Update (mục 71).

## 65. Bức tranh môi trường: Build Place và Use Place

> 💡 **Nói đơn giản**
> - IFS chia làm **2 nơi**:
>   - **Build Place** = **xưởng**: có repo Git, chỗ build, các môi trường để code và thử. **Không** chứa dữ liệu production.
>   - **Use Place** = **nơi khách hàng dùng**: CFG, UAT, PRD.
> - Code đi từ xưởng sang nơi dùng **chỉ bằng một gói delivery** đã build và đã duyệt.
> - So với dự án .NET: Build Place ≈ GitLab + CI + các môi trường dev/review; delivery ≈ release artifact có version; Use Place ≈ staging + production.

```
                 BUILD PLACE  (xưởng)                                   USE PLACE  (khách hàng dùng)
 ┌───────────────────────────────────────────────────────┐         ┌──────────────────────────────┐
 │ Azure DevOps                                          │         │ CFG  làm cấu hình            │
 │   Customer Baseline repo  (code chuẩn IFS, chỉ đọc)   │         │ UAT  người dùng nghiệm thu   │
 │   Customer Solution repo  (master + topic branch)     │ ──────► │ PRD  production              │
 │ Môi trường: TOP · DEV · QAS · DEL · BAS               │delivery │                              │
 │ (không có dữ liệu production)                         │         │                              │
 └───────────────────────────────────────────────────────┘         └──────────────────────────────┘
```

### 65.1 Môi trường trong Build Place 📘

| Loại | Dựng từ | Dùng để | Tối đa | Thời hạn mặc định |
|---|---|---|---|---|
| **DEV** | master của Customer Solution repo | Developer deploy code trực tiếp từ Developer Studio | Không giới hạn | 30 ngày (gia hạn tới 45) |
| **TOP** | Một **topic branch** | Kiểm tra một branch **trước khi merge** | Không giới hạn | 7 ngày (tới 45) |
| **QAS** | master | Kiểm tra master **trước khi tạo delivery** | 1 | 7 ngày (tới 45) |
| **DEL** | master, dựng từ delivery trước đó + Sanity Tag ổn định | Kiểm tra **ứng viên delivery** | 1 | 7 ngày (tới 45) |
| **BAS** | master của **Customer Baseline** repo, theo một Service Update | Kiểm tra lỗi có nằm sẵn trong code chuẩn của IFS không | Không giới hạn | 7 ngày (tới 45) |

- Mỗi Build Place có sẵn **2** môi trường, mua thêm được tối đa 6.
- Hết hạn thì môi trường **tự bị xóa**. Thẻ môi trường chuyển **vàng** khi còn ≤ 72 giờ, **đỏ** khi còn ≤ 24 giờ.
- Mọi môi trường **tự tắt hằng ngày** theo giờ cấu hình (giờ UTC). Bật/tắt tay mất khoảng 5–20 phút.
- Truy cập DB của Build Place phải qua **VPN** (Azure VPN). VPN **mất hiệu lực sau 15 ngày** không dùng, phải tạo lại. Mỗi lúc chỉ một kết nối.
- Thông tin **IFSSYS** chỉ có ở môi trường **DEV**: dùng trong Developer Studio để phát triển service layer, container, Java.

### 65.2 Môi trường trong Use Place 📘
- Mặc định có 3: **CFG** (làm cấu hình), **UAT** (người dùng nghiệm thu), **PRD** (production). Có thể mua thêm môi trường để demo hoặc test.
- CFG **không gắn** với delivery chặt như UAT.
- Delivery **phải lên UAT trước** rồi mới được lên PRD. Form áp delivery **chặn** việc bỏ qua UAT.
- IFS khuyên giữ CFG, UAT và PRD **càng giống nhau càng tốt**.
- 📘 IFS Community: với Use Place do IFS quản lý trên cloud, khách hàng thường chỉ có user **IFSINFO** (**chỉ đọc**). Không compile hay sửa code trực tiếp trên UAT/PRD được.

### 65.3 Đối chiếu DEV → TEST → UAT → PROD 🧠

| Tên trong Excel | Trong IFS | Ai dùng | Dữ liệu |
|---|---|---|---|
| DEV | Build Place **DEV** (và **TOP** cho từng branch) | Developer | Dữ liệu test |
| TEST | Build Place **QAS** (kiểm master) và **DEL** (kiểm ứng viên delivery) | Developer, tester nội bộ | Dữ liệu test |
| *(cấu hình)* | Use Place **CFG** | Consultant | Gần giống PRD |
| UAT | Use Place **UAT** | Key user của khách | Gần giống PRD |
| PROD | Use Place **PRD** | Người dùng thật | Thật |

⚠️ Dự án **Remote** (khách tự host) có thể đặt tên và chia môi trường khác. Hỏi team.

### 65.4 Ai được làm gì 📘

| Việc | Vai trò |
|---|---|
| Tạo, xóa delivery | Technician |
| Duyệt (Approve) delivery | Mọi vai trò |
| Quản lý deployment | Build Studio Admin, Technician |
| Tạo, xóa môi trường Build Place | Mọi vai trò |
| Đặt lịch áp delivery, clone môi trường Use Place | Environment Studio Admin |

---

## 66. Luồng code: từ topic branch đến production

> 💡 **Nói đơn giản**: mục 8 đã nói về Git. Đây là bức tranh **đầy đủ**, từ lúc bạn tạo branch đến lúc code chạy trên PRD:

```
① topic branch ─► ② môi trường TOP ─► ③ Pull Request (≥ 1 approve) ─► ④ merge vào master
      ─► ⑤ Sanity Build trên master → Sanity Tag  (kiểm trên QAS)
      ─► ⑥ Order Delivery ─► ⑦ môi trường DEL, tag repo "<id>-PENDING"
      ─► ⑧ Approve → tag "<id>-OK" ─► ⑨ áp lên UAT ─► ⑩ áp lên PRD
```

### 66.1 Từng bước 📘
1. **①–③** như mục 8.2. Master **chỉ** nhận merge qua Pull Request, cần **ít nhất 1 approve**; reviewer được gán tự động.
2. **⑤ Sanity Build** trên master tạo ra **Sanity Tag**, tức ứng viên cho delivery. QAS dùng để kiểm master.
3. **⑥ Order Delivery** trong Build Studio, chọn 2 thứ:
   - **Delivery Baseline**: delivery ban đầu (initial) hoặc delivery gần nhất.
   - **Target Commit/Branch**: một Sanity Tag **mới hơn** baseline. Nên chọn tag đã được QA duyệt.
   - Sanity Tag đã dùng làm baseline thì **không dùng lại** cho delivery khác.
4. **⑦** Build thành công thì:
   - Tạo một môi trường **DEL**.
   - Gắn tag `<delivery-id>-PENDING` vào repo.
   - Package và log tải được ở mục Deliveries.
5. **⑧** Tester kiểm trên DEL rồi bấm **Approve Delivery**. Trạng thái thành Approved, tag đổi từ `-PENDING` sang **`-OK`**.
6. **⑨–⑩ Áp lên Use Place:**
   - IFS Cloud, delivery từ **25R2**: dùng **Environment Studio** (Delivery Scheduling) trong Lifecycle Experience Center.
   - IFS Cloud, delivery từ **25R1 trở về trước**: dùng form **Use Place Management** trên Customer Support Portal.
   - **Remote**: tự tải delivery về (Build Place Deliveries / Manage Deployments) và tự cài.
   - Luôn **UAT trước, PRD sau**.

### 66.2 Delivery ID và số version 📘
- Định dạng: `del-ifs-cloud-<version tag>-<build place id>-<delivery version>-<thời gian UTC>-OK`
- Delivery version có dạng **A.B.C**:
  - **A**: đổi khi version tag (release) đổi.
  - **B**: tăng mỗi **normal delivery**. Delivery ban đầu là 1.0.0, lần sau là 1.1.0.
  - **C**: chỉ tăng với **corrective delivery** (mục 68.2), ví dụ 1.11.0 → 1.11.1.

### 66.3 Luật áp delivery 📘
- Mỗi delivery dựa trên một **Baseline Delivery**. Baseline đó phải **đã có** trên môi trường đích, nếu không thì không áp được.
- Áp **tuần tự**: có 10 delivery nối nhau thì mỗi môi trường phải cài **đủ 10, đúng thứ tự**. Có thể áp theo lô nhỏ, nhưng đừng dồn quá nhiều.
- **Không hạ cấp** được: đã cài delivery cao hơn thì không quay về delivery thấp hơn.
- Giữ mọi môi trường ở **cùng mức delivery** nếu có thể.
- **Thời gian đặt lịch**: lấy build time, làm tròn lên giờ, rồi cộng **1 giờ dự phòng**. Ví dụ dưới 59 phút → đặt 2 giờ; từ 1 giờ đến 1 giờ 59 → đặt 3 giờ. Nhiều delivery thì cộng thời gian lại, làm tròn, rồi cộng 1 giờ.
- **Clone** môi trường: môi trường đích có cùng mức delivery với nguồn.
- **Merge Deliveries** (từ 25R2): gộp từ 2 delivery **đã approve** trở lên thành một gói (loại "Bundled"). Điều kiện: cùng release track, cùng kiểu **Online/Offline**. Không gộp được delivery ban đầu, Recreate Build Home, hoặc corrective.
- Không thấy form Use Place Management thì xin vào nhóm "**Use Place Management**" qua Support Portal.
- 🧠 Kiểu **Online/Offline** liên quan tới zero-downtime (FNDNZD, mục 7.2): delivery Offline cần khung giờ downtime.

### 66.4 Developer làm gì ở mỗi bước 🧠

| Bước | Developer cần làm | Xong khi |
|---|---|---|
| Trước PR | Deploy lên DEV, tự test; Static Code Analysis + MCT sạch (mục 9); không commit `Generated Files` | Không còn blocker/critical |
| TOP | Test branch trên môi trường độc lập, có cả script `.ddlsource`/`.sql` | Chạy được từ trạng thái "sạch" |
| PR | Mô tả thay đổi, link issue, ghi rõ configuration đi kèm (mục 67) | Có approve |
| Sanity Build | Kiểm tra build pass. Nếu fail thì đọc log và sửa ngay trên master | Có Sanity Tag |
| DEL | Test ứng viên delivery, **cài đè lên dữ liệu cũ** (kiểm script nâng cấp) | Approve |
| UAT | Hỗ trợ key user, ghi nhận lỗi, chuẩn bị bản sửa | Key user ký nhận |
| PRD | Theo dõi sau go-live | Không có lỗi mới |

---

## 67. Luồng cấu hình: configuration đi qua các môi trường thế nào

> 💡 **Nói đơn giản**
> - Code đi bằng **delivery**.
> - Configuration (custom field, page, workflow, lobby…) được tạo **trực tiếp trên môi trường đang chạy**, thường là CFG. Muốn đưa đi đâu thì phải **export** ra file, **lưu vào Git**, rồi **import** vào UAT và PRD.
> - ⚠️ Đừng sửa thẳng trên PRD rồi **quên đưa về repo**. Lần import sau sẽ ghi đè mất.

### 67.1 Vòng đời trong và vòng đời ngoài 📘
- **Vòng đời trong** (inner): bên trong **một** môi trường. Tạo (thường ở dạng **draft**) → **publish** cho mọi người hoặc cho một nhóm.
- **Vòng đời ngoài** (outer): đi **giữa** các môi trường. Đây là phần cần quy trình.

### 67.2 Quy trình khuyến nghị 📘

```
 CFG (Use Place)  hoặc  DEV (Build Place): tạo/sửa configuration, publish
   │  export ACP  (cùng với lobby element, page… không nằm trong ACP)
   ▼
 topic branch, thư mục  <component>/nobuild/appconfig/<tên ACP>/      ← mỗi tính năng một topic branch
   │  (tùy chọn) import tay vào UAT để thử
   ▼  Pull Request → master
 nếu configuration phụ thuộc code: order + áp delivery chứa commit đó
   ▼
 import tay vào UAT  (SAU KHI delivery đã cài)  → test → import tay vào PRD
```
- **Repo là bản lưu duy nhất** (single source of truth). Có sửa trực tiếp trên UAT/PRD thì phải **export và commit lại**.
- Nên tạo configuration ở **CFG**. DEV cũng được. Workflow, Query, Lobby khó test nếu không có dữ liệu giống PRD, nên CFG hợp hơn.
- **Cách khác: tự import qua delivery.**
  - Đặt file export vào `<component>/server/appconfig`.
  - Từ **25R1**, tham số hệ thống "*Import Application Configuration Packages (ACP) from Installer*" (mặc định **ON**) sẽ tự import ACP khi cài delivery.
  - "*Import Page Configurations from Installer*" mặc định **OFF**.
  - Hợp với configuration **đã ổn định**. Nhược điểm: muốn chuyển configuration phải chờ một delivery, có thể cần downtime.
  - Delivery của Release Update thường **không** chứa configuration.
- Lobby: để ở `<component>/server/lobby` thì được cài theo delivery; để ở `<component>/nobuild/lobby` thì phải import tay.

### 67.3 Giới hạn của ACP cần nhớ 📘
- **Loại item ACP hỗ trợ**: Custom Attribute, Custom Enumeration, Custom Entity, Custom Page, Projection Configuration, Custom Event, Custom Event Action, Quick Report (kiểu SQL), Mobile Application, Navigator Configuration, Configuration Context, Query (Query Designer), Workflow.
- **Import chỉ thêm và sửa, không xóa.** Item đã bị bỏ khỏi package vẫn còn ở môi trường đích, phải **xóa tay**. Ghi chú việc này vào Export Comment.
- Custom Entity/Enumeration **đã publish** thì import không chuyển được về "Not Approved". Phải unpublish ở môi trường đích trước.
- Một item chỉ thuộc **một** ACP.
- Item được nhận diện bằng **ROWKEY**, không phải bằng tên. Nếu tạo **cùng tên** một cách độc lập ở hai môi trường thì import sẽ bị **xung đột** ("đã có object cùng tên nhưng khác ROWKEY"). ⇒ Chỉ tạo ở **một** nơi rồi chuyển đi.
- Thứ tự publish (ví dụ enumeration trước, field dùng nó sau) thì import **tự xử lý**.
- 📘 IFS Community:
  - Custom field kiểu **Local** không đưa vào ACP được.
  - Một custom field muốn dùng được ở môi trường đích cần đi kèm cả **page configuration** và **projection configuration**, và phải **publish** ở đích.
- Workflow có REST task: thông tin xác thực **không đi kèm** ACP (DEV-06 mục 56.5).

---

## 68. Rollback và sửa lỗi sau khi đã lên môi trường

> 💡 **Nói đơn giản**
> - IFS **không có nút "quay về delivery cũ"**. Delivery được cài tuần tự và không hạ cấp được (mục 66.3).
> - Lỗi sau khi đã lên UAT/PRD được sửa bằng cách **đi tiếp**: tạo một delivery mới **chỉ chứa bản sửa**, gọi là **corrective delivery**.
> - Giống **hotfix theo kiểu roll-forward**, thay vì rollback.

### 68.1 Cái gì quay lui được, cái gì không

| Thứ | Quay lui được không? | Cách làm |
|---|---|---|
| Delivery (code) | **Không** hạ cấp 📘 | Corrective delivery, sửa tiến (mục 68.2) |
| Workflow | **Có** 📘 | Deploy lại version cũ, hoặc tắt trigger (DEV-06 mục 56.1) |
| Configuration khác | 🧠 Gián tiếp | Import lại bản ACP cũ từ Git. Nhưng import **không xóa** item mới, phải xóa tay (mục 67.3); hoặc unpublish |
| Service Update đã áp vào repo | **Hạn chế** 📘 | Revert commit trên Azure DevOps (tạo revert PR). Chỉ được **trước khi** order Sanity Build, và chỉ với SU gần nhất. Đối chiếu trang gốc trước khi làm |
| Dữ liệu bị sai do lỗi | Không tự động | Script sửa dữ liệu đi kèm delivery (`.sql` + `deploy.ini`, mục 7.2). 📘 Tài liệu delivery có nhắc tới **repair script** cho từng môi trường, xem trang Troubleshooting của Lifecycle Experience |

**Giảm thiệt hại tạm thời trong lúc chờ bản sửa** 🧠:
- Tắt trigger của workflow hoặc event action gây lỗi.
- Ẩn command bằng Page Designer.
- Tạm gỡ quyền projection trong permission set.

### 68.2 Corrective delivery 📘
1. **Sửa trên master trước**, để các delivery sau không bị mất bản sửa.
2. Tìm **Delivery Tag** của delivery đang chạy trên môi trường bị lỗi: Azure DevOps → Repos → Tags.
3. Tạo **topic branch từ tag đó**. Cherry-pick bản sửa (hoặc làm lại), rồi push.
4. Tạo **delivery branch** có **tên đúng bằng tag**. Mở PR từ topic branch vào delivery branch.
5. Từ 22R2: Corrective Deliveries → **Impact Analysis** (chọn Delivery Baseline và Target Service Update) → **Order Delivery**. Target Branch được tự điền nếu đã có branch khớp tên.
6. Version tăng **số cuối**: 1.11.0 → **1.11.1**. Áp lên UAT, rồi PRD.

So với Git flow: giống tạo **hotfix branch từ release tag**, sửa, phát hành bản vá, rồi đưa bản sửa về `main`.

### 68.3 Corrective hay chờ delivery thường? 🧠

| Tình huống | Chọn |
|---|---|
| Lỗi **chặn nghiệp vụ** trên PRD, mà master đã có nhiều thay đổi **chưa test xong** | **Corrective**: chỉ mang đúng bản sửa |
| Lỗi nhỏ, có cách đi vòng, delivery tiếp theo sắp có | Chờ **normal delivery** |
| Master sạch, chỉ có bản sửa | Normal delivery cũng được |

### 68.4 Gỡ một customization đã cài: dùng "obsolete", đừng xóa file 📘
- ⚠️ **Đừng xóa** file customization khỏi repo. Delivery build **không nhận** file bị xóa, và file cũ trong Sanity build home **không bị thay**. Kết quả: môi trường vẫn giữ code cũ.
- Cách đúng: trong Developer Studio, chuột phải → **Make Model Obsolete** / **Make File Obsolete**.
  - Obsolete luôn các file hiện thực đi kèm (`.views`, `.storage`, `.plsql`, `.plsvc`…), để tránh tác dụng phụ.
  - Có thể để lại ghi chú ngắn (dưới 20 ký tự). Commit các file rỗng này.
  - File Java của projection: xóa các method nhưng **giữ class chính**, để không lỗi build.
  - Script insert/delete dữ liệu: xóa nội dung rồi commit.
- Nếu file đã bị obsolete trong một Release Update thì xóa được.

---

## 69. Debug: công cụ theo từng tầng

> 💡 **Nói đơn giản**: lỗi nằm ở tầng nào thì dùng công cụ của tầng đó. Đi **từ ngoài vào trong**: nhìn **màn hình** → nhìn **lời gọi API** → nhìn **trace PL/SQL** → khi cần mới **debug từng dòng**, **SQL trace** hoặc **profile**.

| Tầng | Công cụ | Thấy được gì | Mục |
|---|---|---|---|
| Client | F12 của trình duyệt (Console, Network); **IFS Cloud Web DevTools** | Lỗi JavaScript, request/response, metadata, state của trang | 69.1 |
| Projection / OData | DevTools → Network → **Trace**; tham số `odata-debug=json`; Postman | Trace phía server, câu SQL được sinh | 69.1 |
| Business logic PL/SQL | `Log_SYS`, `Application_Logger_API`, PL/SQL debugger | Luồng method, giá trị biến | 69.2–69.5 |
| Database | SQL Trace (`tkprof`), Profiling | Câu lệnh chậm | 69.6 |
| Workflow | Trace trong DevTools, Workflow Status lobby | Workflow nào chạy, lúc nào | DEV-06 mục 56.4 |
| Tích hợp | Application Messages, log OData/Connect | Message vào/ra | DEV-04 mục 34.2 |
| Build / delivery | Log của Sanity Build và delivery trong Build Studio, Jobs | Lỗi build, lỗi cài | 70.3 |

### 69.1 IFS Cloud Web DevTools 📘
- Là extension Chrome tên **IFS Cloud Web DevTools**. 📘 IFS Community: từ 24R1, công cụ này thay cho debug console và log window cũ.
- **Bật:** User Profile → **Debug** → **Enable devtools link**, rồi tải lại trang. Trong F12 sẽ có thêm tab **IFS Cloud**.
- Các phần chính:
  - **Logs → Network**: Headers, Payload, Response, **Trace** (bảng Type, Text, Time, Level; copy được câu SQL), Server.
  - **Logs → Client Logs**: log phía client, lọc được.
  - **State**: Records, **Metadata** (projection, field, kiểu, validation), View States, Selections.
  - **Pages / Dialogs / Assistants**: **Page Info** cho biết view, projection, entity, field (DEV-04 mục 29, DEV-05 mục 46.3).
  - **Export**: tạo file zip gồm `.ifscloud` (ảnh chụp state) và `.har` (ảnh chụp network). **Gửi file này kèm báo lỗi.** Import chỉ đọc lại được file `.ifscloud`.
- **Hộp thoại lỗi** có nút **Report** để xem chi tiết và copy log, cùng 2 lựa chọn "Return Home" và "Continue (Unstable)". Lỗi nghiệp vụ luôn hiện dạng toast.
- Thêm **`odata-debug=json`** vào URL của entityset thì response có mảng `ifs-trace`, chứa trace của DB và câu SQL được sinh.
- 🧠 IFS Community: lỗi SQL/PL/SQL còn xem được ở **Server Log**, bật category **Server Error**. Tên menu cần đối chiếu với môi trường thật.

### 69.2 Trace phía server: `Log_SYS` 📘

| Mức (level) | Nhãn (label) |
|---|---|
| 1 `error_` | ERROR |
| 2 `warning_` | WARNING |
| 3 `info_` | INFORMATION |
| 4 `trace_` | TRACE |
| 5 `debug_` | DEBUG |

- **Category**:
  - **Framework**: `Fnd_Trace_`
  - **Bootstrap**: `Init_Trace_`, trước khi framework khởi động
  - **Stack**: mỗi method có `Log_SYS.Init_Method`, ghi lại call stack
  - **Installation**: `Installation_Trace_`
  - **Application**: `App_Trace`
  - Có thể tạo category riêng.
- **Bật trace**: `Set_Log_Level_`. Tham số format để **FALSE** khi xem qua DevTools (client tự format). Để **TRUE** khi chạy trong SQL*Plus hay PL/SQL Developer, để có định dạng dễ đọc.
- Developer có thể thêm lời gọi `Log_SYS.Fnd_Trace_` trong `.plsql`/`.plsvc`, rồi xem ở tab Trace của DevTools.
- 🧠 IFS Community còn gợi ý `Trace_SYS.Message` thay cho `dbms_output`. Kiểm tra signature trong package spec của release đang dùng trước khi viết.
- So với .NET: giống `ILogger` với `LogLevel` (Error, Warning, Information, Trace, Debug).

### 69.3 `Application_Logger_API`: nhật ký cho một lời gọi 📘
- Lưu log cho **một lời gọi** từ client xuống DB, trong session (qua `App_Context_API`). **Độc lập** với `Log_SYS` và `Trace_SYS`. Kết quả trả về client hoặc ghi vào bảng.
- Category: `INFORMATION`, `WARNING`, `ERROR`.
- `Log(application_name_, category_, in_text_, indent_on_call_depth_ DEFAULT FALSE, indent_offset_ DEFAULT 3)`
- `Get_All(output_ IN OUT NOCOPY CLOB, application_name_, mark_info_, mark_warning_, mark_error_)`: lấy toàn bộ log đã định dạng, rồi xóa khỏi context.
- Khuyến nghị: bọc trong một package riêng của bạn, ví dụ `My_App_Logger_API`.
- 🧠 Dùng khi một action xử lý nhiều bước và cần trả lại "nhật ký xử lý" cho người dùng.

### 69.4 Hiểu lỗi: `Error_SYS`, soft error và hard error 📘
- **Soft error**: lỗi nghiệp vụ, message đã được dịch, có `KEY:` (mục 17.3).
- **Hard error**: lỗi kỹ thuật, thường là `ORA-…`.
- **Mọi** lỗi tới người dùng đều đi qua `Error_SYS`. **Không** gọi `raise_application_error` trực tiếp. Mã ORA **-20100 đến -20150** đã được dùng, không dùng lại.
- Các hàm thường gặp: `Record_General`, `Record_Not_Exist`, `Record_Exist`, `Record_Locked`, `Item_Insert`, `State_General`, `Appl_General`, `System_General`, `Component_Not_Exist`.
- Error tag tối đa **40 ký tự**.
- Bắt lỗi:
  - Dùng các exception **public** của `Error_SYS`.
  - Dùng `PRAGMA EXCEPTION_INIT` cho mã Oracle.
  - **Tránh** `WHEN OTHERS` mà không raise lại.
- Context của exception có `ERROR_CALL_STACK`, `ERROR_FORMATTED_KEY`, `ERROR_KEY_MESSAGE`. Dùng để lần ra **method nào** gây lỗi.

### 69.5 Debug từng dòng PL/SQL trong Developer Studio 🧠📘
- Trang Debug 26r1 📘 liệt kê 2 cách:
  - Debug từ một **test block** trong Developer Studio (giống Lab 02.2).
  - **Remote debug**: Developer Studio mở một port, DB kết nối ngược lại khi màn hình gọi xuống.
- 📘 Remote debug cần cấu hình **ACL** trên DB (Oracle 12c trở lên). IFS Community ghi nhận lỗi thường gặp là thiếu quyền trên `DBMS_DEBUG_JDWP`.
- Chỉ làm được trên DB mà bạn có quyền: **DEV trong Build Place** (qua VPN). UAT/PRD trên cloud chỉ có IFSINFO chỉ đọc (mục 65.2), nên phải **tái hiện lỗi trên DEV**.
- 🧠 Tên menu, cách đặt breakpoint và cấu hình chi tiết cần đối chiếu trong Developer Studio thật (trang tài liệu chi tiết bị CAPTCHA).

### 69.6 Hiệu năng: SQL Trace và Profiling 📘
- **SQL Trace** (trace của Oracle):
  - Bật từ debug console (Advanced → SQL trace).
  - Hoặc gửi request OData kèm header **`X-IFS-Trace-Id`** (5 ký tự chữ/số). Response trả về header **`X-IFS-Client-Id`** để tìm đúng file trace.
  - File trace nằm trên **DB server**, tên dạng `..._IFS.trc`.
  - Gộp file bằng `trcsess`, định dạng bằng `tkprof`:
    ```
    trcsess output=movie.trc clientid=<X-IFS-Client-Id> *IFS.trc
    tkprof  movie.trc movie.txt sys=n sort=exeela
    ```
- **Profiling**:
  - Chạy `proftab.sql` bằng SYS để tạo bảng profiler.
  - Bật system parameter profiling = **ON**.
  - Debug console → Advanced → **Profile Server Invokes** → Start/Stop.
  - Xem kết quả bằng PL/SQL Developer, hoặc truy vấn bảng profiler.
- ⚠️ 🧠 Cả hai cần quyền trên DB server. Thường chỉ làm được ở Build Place hoặc môi trường Remote. Trên Use Place cloud thì nhờ IFS Support.

---

## 70. Quy trình xử lý lỗi

> 💡 **Nói đơn giản**: khi có báo lỗi, làm theo thứ tự:
> 1. **Tái hiện** và **ghi lại** đủ thông tin.
> 2. Xác định lỗi ở **tầng nào**.
> 3. Xác định **môi trường đang ở phiên bản nào**: delivery nào, ACP nào, workflow version nào.
> 4. Sửa trên **DEV**, rồi đi lại **đúng luồng** (mục 66, 67).
> 5. **Không bao giờ sửa tay trên PRD** để rồi repo và môi trường lệch nhau.

### 70.1 Các bước 🧠
1. **Thu thập**: màn hình, user, thời điểm, dữ liệu đã nhập, **file export DevTools** (mục 69.1), error key (`KEY:`), correlation id nếu là tích hợp (DEV-04 mục 34).
2. **Phân loại** theo bảng 70.2.
3. **Gần đây đã thay đổi gì?** Delivery mới nhất trên môi trường đó? ACP nào vừa import? Workflow version nào vừa deploy? Có SU mới không? So sánh mức delivery giữa UAT và PRD (mục 66.3).
4. **Tái hiện trên DEV/TOP** ở cùng mức delivery. Nếu cần dữ liệu giống thật, nhờ admin clone hoặc refresh môi trường; 📘 clone giữ nguyên mức delivery của nguồn.
5. **Sửa**:
   - Code: topic branch → luồng mục 66, hoặc corrective delivery (mục 68.2).
   - Configuration: sửa ở CFG → export → repo (mục 67).
6. **Giảm thiệt hại tạm thời** nếu chưa sửa ngay được (mục 68.1).
7. **Chống tái phát**: thêm unit test (`.pltst`, Lab 02.7) hoặc test case UAT.

### 70.2 Triệu chứng → tầng → công cụ 🧠

| Triệu chứng | Thường do | Xem ở đâu |
|---|---|---|
| Toast lỗi có message nghiệp vụ | Rule ở entity hoặc validation workflow | Lấy `KEY` → tìm trong source (`git grep`); DevTools Trace; trace workflow |
| Hộp lỗi server, có `ORA-…` | Hard error trong PL/SQL | DevTools Trace, call stack của `Error_SYS`, Server Log |
| 401 / 403 | Token, hoặc thiếu quyền projection | DEV-03 mục 26.7, 27.1 |
| Trang trống, thiếu field | Projection chưa deploy hoặc chưa grant; page config chưa publish | Page Info, State → Metadata |
| Chậm | SQL kém, gọi server quá nhiều lần | SQL Trace, Profiling, tab Network |
| Chỉ lỗi trên PRD, UAT thì bình thường | Khác mức delivery; ACP chưa import; khác dữ liệu | So sánh delivery level và ACP giữa 2 môi trường |
| Workflow không chạy hoặc chạy sai | Trigger, timing, version | DEV-06 mục 56.4 |
| Tích hợp lỗi | Token, quyền, retry | DEV-04 mục 32–34 |

### 70.3 Lỗi thường gặp khi build và deploy

| Lỗi | Nguyên nhân | Xử lý |
|---|---|---|
| Code generation/Sanity Build lỗi trên component platform | Đã customize component `@Final` 📘 | Gỡ customization đó (mục 62.4) |
| Không áp được delivery lên môi trường | Baseline delivery chưa có trên môi trường đó 📘 | Áp các delivery trước theo đúng thứ tự (mục 66.3) |
| Không áp được lên PRD | Chưa áp lên UAT 📘 | Áp UAT trước |
| Delivery cài lỗi vì thiếu cột hoặc đối tượng | Customization phụ thuộc configuration 📘 | Đưa cột vào customization (mục 62.1) |
| Đã xóa file custom nhưng môi trường vẫn chạy code cũ | Xóa file thay vì obsolete 📘 | Make File Obsolete (mục 68.4) |
| Import ACP báo trùng tên | Cùng tên nhưng khác ROWKEY 📘 | Tạo ở một nơi duy nhất; xóa bản tạo tay ở đích (mục 67.3) |
| Sau import vẫn còn item đã bỏ | Import không xóa 📘 | Xóa tay ở môi trường đích |
| Deploy entity mới mà không có bảng | `.cre` không tự deploy 📘 | Mục 6, 7 |
| Không kết nối được DB của Build Place | VPN hết hạn (15 ngày), môi trường đang tắt theo lịch, hoặc đã hết hạn 📘 | Tạo lại VPN; bật môi trường; gia hạn (mục 65.1) |
| Merge delivery thất bại | Không đủ điều kiện gộp 📘 | Xem email lỗi; kiểm tra điều kiện (mục 66.3) |

---

## 71. Cập nhật phiên bản: Service Update và Release Update

> 💡 **Nói đơn giản**
> - **Service Update (SU)**: bản sửa lỗi và vá bảo mật **trong cùng một release**, ví dụ 25.2.1 → 25.2.2.
> - **Release Update (RU)**: lên **release mới**, ví dụ 25R2 → 26R1.
> - Mỗi lần như vậy, **mọi tailoring** phải được kiểm tra lại. Đây là lúc các quyết định ở DEV-07 "đòi nợ".
> - So với .NET: SU ≈ nâng bản patch của framework; RU ≈ nâng major version.

### 71.1 Áp Service Update khi dự án có customization 📘
1. **Áp SU vào Customer Baseline repo**: nút Service Update trong Build Place → chọn Target Service Update → Apply → theo dõi trong Jobs. Nên commit hết customization trước.
2. **Impact Analysis** trên baseline mới (mục 71.3).
3. **Áp SU vào Customer Solution repo**: hệ thống tự tạo topic branch (ví dụ `topic/automation/SU-…`) và cập nhật `version.txt`.
   - Developer **uplift** customization trên branch đó.
   - Test bằng môi trường TOP → PR → merge → Sanity Build → tạo delivery.
- Dự án **không** có customization (repo chỉ có `version.txt`, `solutionset.yaml`, `translationusage.json`): một lần xác nhận là hệ thống tự chạy hết, mất vài giờ.
- Bản vá bảo mật cũng đến dưới dạng SU.
- Banner **Evergreen** hiện khi Build Place chậm từ 3 SU trở lên.

### 71.2 Release Update 📘
- Các bước: **Impact Analysis** → **Request Release Update** (qua báo giá) → **Apply RU to Customer Baseline** → uplift customization, dựng môi trường baseline/topic, Sanity Build → **RU delivery** → cập nhật dữ liệu test → **Complete RU**.
- Khi apply RU vào baseline: chọn một **Delivery Tag đã approve** (không chọn delivery Recreate Build Home), và Target SU là một trong 3 SU mới nhất của release đích.
- IFS khuyên **giảm customization** trong thời gian RU.
- **Configuration trong RU**:
  1. Đảm bảo CFG đang có bản configuration mới nhất từ repo.
  2. Áp RU delivery lên CFG.
  3. Phân tích ảnh hưởng bằng Configuration Analyzer, **Page Rebase**, Lobby Analyzer.
  4. Export lại các configuration đã sửa vào repo.
  5. Đi tiếp theo luồng ở mục 67.2.

### 71.3 Impact Analyzer 📘
- Có 2 loại phân tích:
  - **Customization Impact**: tìm chỗ customization **chồng lấn** với thay đổi của RU/SU đích.
  - **Workflow Impact**: tìm workflow và projection action gọi các API có **thay đổi không tương thích**.
- Có thể chạy hơn 30 phút. Kết quả được lưu, muốn chạy lại thì bấm **Force Analysis**.
- Báo cáo tải về dạng JSON, PDF, Excel, kèm Source Zip. File JSON mở được trong Developer Studio để so sánh code.

### 71.4 Checklist sau mỗi SU/RU 🧠
- [ ] Impact Analyzer không còn mục chưa xử lý. Mọi `@Overtake` đã được so sánh với code Core mới.
- [ ] Page configuration đã rebase. Lobby đã kiểm tra.
- [ ] Workflow Impact sạch. API mà phần outside dùng không bị deprecated.
- [ ] Chạy lại bộ test UI, API và workflow, bằng **user không phải admin**.
- [ ] Delivery lên UAT trước, key user ký nhận, rồi mới lên PRD.

---

# Phần IX — Tra cứu và ôn tập

## 72. Bảng thuật ngữ

| Thuật ngữ | Nghĩa ngắn |
|---|---|
| Component | Module chức năng (ORDER, INVENT…) |
| Entity / LU | Đối tượng nghiệp vụ, có bảng và package `_API` |
| Utility | Package chỉ có logic, không có bảng |
| Enumeration | Tập giá trị cố định, có db value và client value |
| Projection | API OData cho client/tích hợp; đơn vị phân quyền |
| Client | Model giao diện web |
| Fragment | Mảnh projection + client dùng lại |
| plsvc | Code PL/SQL cho projection |
| Layer (Core/Cust) | Lớp code chồng nhau để tùy biến mà không sửa code gốc |
| `Layers.ini` | File khai báo thứ tự layer |
| @Override / @Overtake | Mở rộng / thay thế method của layer dưới |
| Attribute flags | 5 ký tự: Loại, Bắt buộc, Insert, Update, LOV |
| `parent` / `reference` | Quan hệ cha–con / khóa ngoại |
| RESTRICT / CASCADE | Không cho xóa / xóa theo |
| `ROWSTATE` / `OBJSTATE` | Cột state trong bảng / trong view |
| `OBJVERSION` | Optimistic locking |
| `attr_` / `indrec_` | Chuỗi dữ liệu truyền vào / cờ attribute nào thay đổi |
| `.cre` | Script tạo bảng được sinh ra, **không tự deploy** |
| `.cdb` / `.ddlsource` | Script cấu trúc DB: cách cũ / cách từ 25R2 |
| FNDNZD, EBR | Zero-downtime; Edition-Based Redefinition (`_RTB` + editioning view) |
| Build Place | Workspace Azure DevOps chứa repo Baseline + Solution |
| Customer Solution repo | Repo chứa code tùy biến |
| Topic branch | Branch làm việc theo từng issue |
| Static Code Analyzer | Kiểm tra code; blocker/critical chặn deploy |
| MCT | Model Compliance Test, kiểm tra model |
| Configuration vs Customization | Tùy biến trên ứng dụng (không code) vs viết code ở Developer Studio |
| **DEV-03** | |
| Entityset | "Cửa vào" của projection cho một entity, cũng là một đoạn trong URL (`/Movies`) |
| `@Override entity` (trong projection) | Chỉnh cách entity lộ ra qua API: cột, CRUD, quan hệ, action |
| `crud` | Các thao tác được phép qua API: Create/Read/Update/Delete |
| `reference` / `array` (projection) | Quan hệ n–1 / 1–n, lấy kèm bằng `$expand` |
| Query | Nguồn dữ liệu chỉ đọc từ SELECT/view |
| Virtual | Dữ liệu tạm do developer tự xử lý (dialog, assistant) |
| Structure | Kiểu dữ liệu phức hợp làm tham số/kết quả, không có bảng |
| Function | Thao tác chỉ đọc, gọi bằng GET |
| Action | Thao tác thay đổi dữ liệu, gọi bằng POST, tự commit/rollback |
| Bound / Unbound | Gắn với một bản ghi / đứng độc lập (unbound cần `initialcheck`) |
| OData | Chuẩn REST quy định cách đặt URL và tham số (`$filter`, `$select`, `$expand`…) |
| `$metadata` | Bản mô tả API của projection (giống swagger.json) |
| ETag / `If-Match` | Số phiên bản bản ghi, gửi kèm khi sửa/xóa để chống ghi đè (412 nếu cũ) |
| `/main` / `/int` | Đường dẫn cho UI / cho tích hợp |
| Permission Set | Nhóm quyền; projection phải được grant vào đây, nếu không sẽ bị 403 |
| API Class Premium / Category Integration | Projection ổn định cho tích hợp |
| **DEV-04** | |
| Inbound / Outbound | Hệ thống ngoài gọi vào IFS / IFS gọi ra hệ thống ngoài |
| API Explorer | Màn hình tìm, đọc tài liệu và thử API của IFS (Solution Manager → Integration) |
| OpenAPI | Bản mô tả API dạng JSON, import được vào Postman (giống swagger.json) |
| Debug console | Công cụ trong IFS Cloud Web: xem projection của màn hình (Page Info) và các lời gọi OData (Server invokes) |
| IAM client | "Thẻ ra vào cho máy": client id + secret để hệ thống ngoài xin token |
| Service user | User gắn với IAM client; quyền của nó quyết định máy được gọi API nào |
| Client Credentials | Luồng OAuth2 cho máy gọi máy, không có người dùng |
| Realm | "Không gian" đăng nhập trong IAM, nằm trong URL `/auth/realms/<realm>/…` |
| Retry + backoff | Thử lại lỗi tạm thời, mỗi lần chờ lâu hơn |
| Idempotent | Gọi lại nhiều lần vẫn cho cùng kết quả, không tạo trùng |
| Correlation id | Mã riêng cho mỗi giao dịch, ghi vào log để lần theo |
| IFS Connect | Bộ công cụ tích hợp chiều ra: connector, routing rule, message queue |
| Application Messages | Màn hình theo dõi và chạy lại message của IFS Connect |
| **DEV-05** | |
| Client | Màn hình trong IFS Cloud Web, mô tả bằng file `.client`, gắn với một projection |
| Navigator / entry | Cây menu / một mục menu dẫn tới page |
| Page | Một màn hình có URL riêng `page/<Projection>/<Page>` |
| List | Bảng nhiều dòng |
| Group | Form gồm các ô của một bản ghi |
| Selector | Thanh chọn bản ghi ở đầu trang chi tiết |
| Master–detail | Trang gồm selector + group (master) + list con theo array |
| `field` / `static` | Ô có thể sửa / chỉ hiển thị |
| LOV | Ô chọn từ danh sách, dựa trên `reference` của projection |
| Command | Nút bấm; kịch bản đặt trong `execute { }` (`call`, `navigate`, `dialog`, `set`…) |
| `[ ... ]` | Biểu thức điều kiện động (`enabled`, `editable`, `visible`, `required`) |
| Dialog / Assistant | Hộp thoại một bước / trình hướng dẫn nhiều bước |
| `crudactions` | Bật/tắt, đặt điều kiện cho các nút Thêm/Sửa/Xóa trên client |
| Page Designer | Công cụ Configuration chỉnh màn hình không cần code |
| **DEV-06** | |
| Workflow / BPA | Sơ đồ quy trình BPMN do engine Business Process Automation của IFS chạy |
| BPMN | Chuẩn vẽ quy trình: event, task, gateway, mũi tên |
| Workflow Designer | Công cụ vẽ workflow trên trình duyệt |
| Validation / Process Enrichment / User Interaction | Chặn khi sai / làm thêm việc tự động / hỏi người dùng bằng form |
| Projection Action Configuration | Gắn workflow vào thao tác projection: `DATA` (CRUD) hoặc `CALL` (action/function) |
| Before / After / Asynchronous | Chạy trước / sau (cùng transaction) / để sau (transaction riêng) |
| Exclusive gateway | Ô rẽ nhánh theo điều kiện (if/else) |
| IFS API task | Ô gọi một thao tác của projection |
| IFS REST Call task | Ô gọi REST API bên ngoài |
| IFS Failure Event | Kết thúc bằng lỗi kèm message đa ngôn ngữ, gây rollback |
| Process Key | Mã định danh cố định của workflow |
| Inspect BPMN Diagram | Chạy thử workflow với dữ liệu tự nhập |
| ACP | Application Configuration Package, gói chuyển cấu hình sang môi trường khác |
| **DEV-07** | |
| Tailoring | Mọi cách "may đo" IFS chuẩn cho vừa khách hàng |
| Configuration / Extend on the outside / Extend on the inside | Cấu hình trên ứng dụng / xây bên ngoài và gọi API / customize bằng Developer Studio |
| Tailoring level: Core / Configured / Customized | Mức "xâm lấn" của hệ thống; mức càng cao thì nâng cấp càng tốn công |
| CRIM | Configurations, Reports, Integrations, Modifications: cách gọi yêu cầu/kết quả mong muốn |
| Personalization | Người dùng tự chỉnh cách mình nhìn dữ liệu, không ảnh hưởng người khác |
| Custom Attribute / Custom Entity / Custom Enumeration | Cột / bảng / enum thêm bằng configuration |
| Query Designer | Công cụ tạo nguồn dữ liệu mới bằng cấu hình |
| Execute Online SQL | Loại event action chạy SQL, đã deprecated |
| `@Final` | Đánh dấu component/entity/projection không cho customize |
| Discouraged Customization Areas | Danh sách vùng IFS khuyên không customize |
| Premium API | API ổn định, tài liệu tốt; chỉ IFS được gắn nhãn này |
| Evergreen | Luôn ở gần bản cập nhật mới nhất |
| TDR | Tailoring Decision Record: ghi lại vì sao chọn cách tùy biến |
| **DEV-08** | |
| Build Place | "Xưởng": repo, build, các môi trường DEV/TOP/QAS/DEL/BAS, không có dữ liệu production |
| Use Place | Môi trường khách hàng dùng: CFG, UAT, PRD |
| DEV / TOP / QAS / DEL / BAS | Môi trường code / thử branch / thử master / thử ứng viên delivery / thử code chuẩn |
| CFG / UAT / PRD | Môi trường cấu hình / nghiệm thu / production |
| Lifecycle Experience Center (LEC) | Cổng quản lý Build Studio, Environment Studio… |
| Sanity Build / Sanity Tag | Build trên master / tag đánh dấu bản build làm ứng viên delivery |
| Delivery | Gói code đã build, có version A.B.C, dùng để cài lên Use Place |
| Baseline Delivery | Delivery mà delivery mới dựa trên, phải có sẵn ở môi trường đích |
| Normal / Corrective / Merge delivery | Delivery thường / chỉ chứa bản sửa (tăng số C) / gộp nhiều delivery |
| `-PENDING` / `-OK` | Tag của delivery chưa duyệt / đã duyệt |
| Inner / outer lifecycle | Vòng đời configuration trong một môi trường / giữa các môi trường |
| ROWKEY | Khóa nhận diện configuration item khi import ACP |
| Make File Obsolete | Cách gỡ file customization (không xóa file) |
| IFS Cloud Web DevTools | Extension Chrome xem trace, metadata, state, Page Info |
| `odata-debug=json` | Tham số URL trả kèm trace DB và SQL |
| `Log_SYS` | Trace phía server theo mức error/warning/info/trace/debug |
| `Application_Logger_API` | Nhật ký cho một lời gọi client → DB |
| Soft / hard error | Lỗi nghiệp vụ có message dịch / lỗi kỹ thuật `ORA-` |
| SQL Trace, `tkprof`, `X-IFS-Trace-Id` | Trace Oracle để tìm câu chậm; header bật trace cho request OData |
| Service Update / Release Update | Bản vá trong cùng release / lên release mới |
| Impact Analyzer | Công cụ tìm chỗ customization/workflow bị ảnh hưởng bởi SU/RU |

---

## 73. Đối chiếu với stack .NET/Angular

Phép so sánh để dễ nhớ, **không tương đương 1-1**.

| IFS Cloud | Tương tự ở .NET/Angular (dự án BSNIPA01) |
|---|---|
| `.entity` → bảng + `_API` package | EF entity + `IEntityTypeConfiguration` + migration + repository/domain service |
| Attribute flag `M` | `[Required]` / `IsRequired()` |
| Flag `U` = `-` | Property chỉ set khi tạo (`init`), validate "không cho sửa" |
| `reference` | Foreign key + kiểm tra tồn tại master trước khi lưu |
| `parent ... /CASCADE` / RESTRICT mặc định | `DeleteBehavior.Cascade` / `DeleteBehavior.Restrict` |
| Enumeration (db value / client value) | C# `enum` + resource đa ngôn ngữ cho label |
| `OBJVERSION` | `RowVersion` / concurrency token |
| `.plsql`: `Check_Common___` / `Check_Insert___` | Validator (FluentValidation) / logic trong service trước `SaveChanges` |
| `Error_SYS.Record_General('KEY: …')` | Trả `messageKey` cho FE dịch (giống Sale API) |
| State machine | Enum status + bảng transition hợp lệ trong service |
| Utility | Static helper / domain service không gắn bảng |
| `.cdb` / `.ddlsource` / Dbchange | EF migration (có xử lý dữ liệu) |
| `.projection` + `.plsvc` | Controller + DTO + application service |
| OData qua projection | REST API (Swagger) |
| `entityset Movies for Movie` | `[Route("api/movies")]` + các action CRUD sinh sẵn |
| `crud = Read;` | Controller chỉ có `[HttpGet]` |
| `$filter` / `$select` / `$expand` / `$orderby` / `$top` | `.Where()` / `.Select()` / `.Include()` / `.OrderBy()` / `.Take()` |
| Function / Action | `[HttpGet]` method / `[HttpPost]` method |
| Structure | DTO class thuần |
| `$metadata` | `swagger.json` |
| ETag + `If-Match` → 412 | Concurrency token → `DbUpdateConcurrencyException` |
| Grant projection vào Permission Set | `[Authorize(Policy=...)]` + phân quyền role |
| API Explorer + API Doc | Swagger UI |
| OpenAPI v3 của projection | `swagger.json` của bsn-sale-api |
| IAM client (Client Credentials) | Keycloak client confidential của dự án |
| Debug console → Server invokes | Chrome DevTools → Network |
| Retry + backoff | Polly retry policy với exponential backoff |
| IFS Connect (outbound) | `HttpClient` + background job/queue gọi dịch vụ ngoài |
| `.client` (`projection X;`) | Angular component + template, dùng service gọi API |
| `navigator` / `entry` | Cấu hình menu + `RouterModule` routes |
| `page Form using Movies` | Route + page component đọc dữ liệu từ `api/movies` |
| `list` / `group` / `selector` | Data grid / reactive form / record switcher |
| `command { execute { call X } }` | `<button (click)="...">` gọi `service.x()` |
| `enabled = [Objstate = "Planned"]` | `[disabled]="status !== 'Planned'"` |
| `dialog` / `assistant` | `MatDialog` / stepper |
| `-Cust.client` + `@Override group` | Mở rộng component có sẵn mà không sửa file gốc |
| Workflow (BPMN) | Power Automate / Logic Apps / Camunda / Elsa workflow |
| Validation workflow (Before) | Validator chạy trong pipeline trước `SaveChanges()` |
| Process Enrichment (Async) | Domain event → background job/queue |
| IFS Failure Event | `throw new BusinessException(messageKey)` |
| IFS REST Call task | `HttpClient` gọi dịch vụ ngoài |
| Version Active bị khóa + version mới | Release bất biến; sửa thì tạo phiên bản mới |
| `.client` | Angular component/page |
| `.fragment` | Shared Angular component + API dùng chung |
| Layer Cust + `@Override` | Kế thừa class và gọi `base.Method()` |
| `@Overtake` | Viết lại hẳn method, không gọi `base` |
| Static Code Analyzer | Analyzer/SonarQube với quality gate chặn build |
| `.pltst` | Unit test (xUnit + mock) |
| Build Place + topic branch + PR | GitLab/Azure repo + feature branch + MR/PR |
| Configuration / Extend on the outside / Extend on the inside | Cấu hình qua admin UI, feature flag / microservice riêng gọi REST / sửa source của thư viện bên thứ ba |
| `@Final` | `sealed class` |
| Tailoring Decision Record | ADR (Architecture Decision Record) |
| Customization không phụ thuộc configuration | Code không được phụ thuộc dữ liệu cấu hình do người dùng tạo trên production |
| Build Place / Use Place | GitLab CI + môi trường dev/review / staging + production |
| Sanity Build + Sanity Tag | CI build trên `main` + tag release candidate |
| Delivery (A.B.C) | Release artifact có version |
| Delivery cài tuần tự, không hạ cấp | EF migration chỉ chạy tiến, không dùng `Down()` |
| Corrective delivery | Hotfix branch tạo từ release tag (git flow) |
| ACP export → Git → import | Export dữ liệu cấu hình thành file JSON, commit vào repo, seed vào môi trường khác |
| IFS Cloud Web DevTools | Angular DevTools + tab Network |
| `Log_SYS` level | `ILogger` + `LogLevel` |
| `Error_SYS` soft/hard error | `BusinessException` có `messageKey` / exception kỹ thuật 500 |
| SQL Trace + `tkprof` | Log SQL của EF Core + execution plan |
| Service Update / Release Update | Nâng bản patch / nâng major version của framework |

---

## 74. Câu hỏi tự kiểm tra

**Phần I — DEV-01**
1. Vì sao IFS gọi là "model-driven"? Kể 3 thứ được sinh ra từ một file `.entity`.
2. Phân biệt `.projection` và `.plsvc`; `.entity` và `.plsql`.
3. Nêu 3 tier và 2 sub-tier của business logic. Projection thuộc sub-tier nào?
4. Vì sao không được `UPDATE` thẳng vào bảng `*_TAB` từ code khác?
5. `CustomerOrder-Cust.plsql` khác gì `CustomerOrder.plsql`? Khi có Service Update thì file nào bị thay?
6. Khi nào dùng `@Override`, khi nào buộc phải dùng `@Overtake`? Rủi ro của `@Overtake` là gì?
7. Muốn thêm tham số cho method khi override thì phải theo quy tắc gì?
8. Tạo entity mới, Generate rồi Deploy nhưng không thấy bảng. Vì sao?
9. Khi nào phải dùng `.ddlsource` thay cho `.cdb`?
10. Repo Customer Baseline và Customer Solution khác nhau thế nào? Code của mình commit vào đâu?
11. Đặt tên branch cho issue 5678 "fix tax rounding".
12. Lỗi Static Code Analysis mức critical có deploy được không? Còn mức minor?
13. Code có `EXECUTE IMMEDIATE` cần annotation gì?
14. Viết `$IF Component_Proj_SYS.INSTALLED $THEN ... $END` thì sai ở đâu?

**Phần II — DEV-02**

15. Một `.entity` sinh ra những đối tượng DB nào? `OBJVERSION` dùng để làm gì?
16. Giải thích flag `KMI-L`, `AMIUL`, `A-IN-`.
17. `key` khác `parentkey` thế nào? `parent` khác `reference` thế nào?
18. Mặc định khi xóa bản ghi đang bị tham chiếu thì chuyện gì xảy ra? Làm sao để xóa cascade?
19. Db value và client value khác nhau thế nào? Trong PL/SQL so sánh bằng cái nào?
20. State lưu ở cột nào? Vì sao không được UPDATE thẳng cột đó?
21. Giải thích từng phần của `on GoAhead [HasFunds AND HasProducer] transitionTo PreProduction`.
22. Kể luồng method khi gọi `New__` với `action_ = 'DO'`.
23. Rule "EndDate ≥ StartDate" cho cả tạo và sửa thì viết ở đâu? `indrec_` dùng để làm gì?
24. Hậu tố `__` và `___` khác nhau thế nào? Package khác có được gọi `Movie_API.New__` không?
25. Message lỗi `'Budget is negative'` sai ở đâu?
26. Thêm cột vào entity Core thì cần những file nào? Tên cột theo quy ước nào?

**Phần III — DEV-03**

27. Projection là gì? Vì sao không cho client gọi thẳng package `Movie_API`?
28. `.projection` và `.plsvc` khác nhau thế nào? Khi nào không cần `.plsvc`?
29. Viết khai báo để có API `/ReleasedMovies` chỉ trả các phim có `objstate = 'Released'`.
30. Muốn API không cho xóa Movie thì khai báo thế nào? Nếu `crud` cho Update mà attribute không có cờ `U` thì có sửa được không?
31. `reference` và `array` trong projection khác nhau thế nào? Lấy kèm danh sách diễn viên khi đọc phim bằng tham số gì?
32. Function khác action ở điểm nào (3 điểm)? Bound khác unbound thế nào? Loại nào phải có `initialcheck`?
33. Vì sao trong `.plsvc` nên gọi method public của entity thay vì viết nghiệp vụ trực tiếp? Có được `COMMIT` trong action không?
34. Viết URL: lấy 20 phim thể loại Drama, chỉ 2 cột `MovieId`, `Title`, sắp xếp theo `Title`.
35. Gọi `PATCH` bị 412. Nghĩa là gì và xử lý thế nào? Bị 403 thì sao?
36. Đã thêm cột `C_PRIORITY` vào entity Core nhưng gọi API không thấy cột này. Thiếu gì?

**Phần IV — DEV-04**

37. Inbound và outbound khác nhau thế nào? Mỗi chiều dùng công cụ gì của IFS?
38. Vì sao không nên tích hợp dựa trên projection Standard? Nên chọn loại nào?
39. Người dùng muốn "làm qua API giống hệt màn hình X". Làm sao biết màn hình đó gọi projection nào, gửi gì?
40. `$metadata` và OpenAPI khác nhau thế nào? Mỗi loại dùng vào việc gì?
41. Tích hợp chạy nền lúc nửa đêm thì dùng luồng OAuth2 nào? Cần tạo những gì trong IFS?
42. Admin test API thành công, nhưng hệ thống tích hợp bị 403. Nguyên nhân thường gặp?
43. Nhận lỗi 500 `MI_MODIFIED_ERROR`. Nên làm gì? Còn `ODP_MISSING_PRECONDITION`?
44. Liệt kê 3 lỗi nên thử lại và 3 lỗi không nên thử lại.
45. Gọi `POST` tạo đơn hàng bị timeout. Vì sao không được gọi lại ngay? Nên làm gì?
46. Khi log lời gọi API, những gì **không được** ghi vào log?

**Phần V — DEV-05**

47. Client, projection và entity: mỗi thứ quyết định điều gì? Luật "ngân sách không âm" đặt ở đâu, vì sao không đặt ở client?
48. Viết khung một trang master–detail: chọn phim, form thông tin phim, danh sách diễn viên. `ActorList(Actors)` lấy `Actors` từ đâu?
49. `list`, `group`, `selector` khác nhau thế nào? `field` khác `static` ở điểm nào?
50. Viết page xong, deploy xong nhưng người dùng không thấy màn hình trong menu. Hai nguyên nhân thường gặp?
51. Viết điều kiện để ô `Budget` chỉ sửa được khi phim đang `Planned`. Người dùng gọi thẳng API thì điều kiện này có tác dụng không?
52. Nút "Phát hành" gọi action `ReleaseMovie`. Viết command, gồm cả điều kiện bật nút.
53. Khi nào dùng dialog, khi nào dùng assistant? Dữ liệu tạm của chúng thường đặt ở đâu?
54. Projection không cho Delete. Client có bật lại nút Xóa được không? Muốn tắt nút "Thêm mới" trên client thì viết gì?
55. Muốn thêm cột `C_PRIORITY` vào một màn hình Core thì cần những file nào ở mỗi layer? Có cách nào không cần code?
56. Làm sao biết một màn hình Core dùng projection nào và tên group nào để override?

**Phần VI — DEV-06**

57. Kể 3 loại workflow, mỗi loại cho một ví dụ.
58. Có 4 cách kích hoạt workflow. Đó là những cách nào? `DATA` khác `CALL` ở điểm nào?
59. Before, After và Asynchronous khác nhau thế nào về transaction và khi lỗi? Gọi REST ra ngoài thì nên chọn timing nào?
60. Vẽ (bằng lời) một validation workflow chặn lưu phim ngân sách > 1 triệu mà không có người duyệt. Kết thúc bằng phần tử gì?
61. Validation workflow và `Check_Common___` ở entity: khi nào dùng cái nào? Rủi ro khi chỉ dùng workflow là gì?
62. Một workflow có user form: lỗi ở bước sau form có rollback được bước trước form không? Có dùng form trong workflow async được không?
63. Workflow cần đọc dữ liệu IFS và gửi sang hệ thống ngoài. Dùng 2 loại task nào? Lấy tên projection/action ở đâu?
64. Đã deploy workflow nhưng nó không chạy. Nguyên nhân thường gặp?
65. Muốn sửa một workflow đang Active thì làm thế nào? Làm sao quay lại bản cũ?
66. Chuyển workflow có REST task sang môi trường UAT bằng ACP: cái gì không đi kèm, cần làm thêm gì?

**Phần VII — DEV-07**

67. Kể 3 loại tailoring. Mỗi loại làm ở đâu, lưu ở đâu, sang môi trường khác bằng cách nào?
68. Kể 3 mức tailoring. Vì sao chỉ một file `-Cust.plsql` đã đưa cả hệ thống lên mức Customized?
69. Khách muốn thêm ô "Mã dự án nội bộ" vào màn hình Customer Order, chỉ để hiển thị và lọc. Nên làm cách nào? Cách nào không khuyến nghị?
70. Vì sao customization không được phụ thuộc configuration? Chiều ngược lại thì sao? Cho một ví dụ vi phạm.
71. Dự án có nhiều event action "Execute Online SQL" gọi utility package để sửa custom attribute. Có vấn đề gì? Thay bằng gì?
72. Component `@Final` là gì? Chuyện gì xảy ra nếu dự án đã customize một model trong FNDBAS rồi lên 22R1?
73. Khách yêu cầu "đổi logic tính giá trên đơn bán hàng". Bạn trả lời thế nào trước khi bắt tay vào code?
74. Kể 5 nguyên tắc thiết kế an toàn khi nâng cấp.

**Phần VIII — DEV-08**

75. Build Place khác Use Place thế nào? Kể các loại môi trường của mỗi nơi.
76. Đối chiếu DEV → TEST → UAT → PROD sang tên môi trường của IFS.
77. Kể các bước từ topic branch đến PRD. Tag `-PENDING` và `-OK` nghĩa là gì?
78. Delivery 1.11.1 là loại delivery gì? Vì sao không áp được delivery 1.12.0 lên môi trường đang ở 1.10.0?
79. PRD lỗi nghiêm trọng sau khi cài delivery 1.11.0. Có quay về 1.10.0 được không? Làm gì?
80. Một bộ configuration (custom field + page + workflow) đi từ CFG tới PRD thế nào? Nếu ai đó sửa trực tiếp trên PRD thì phải làm gì thêm?
81. Import vào PRD một ACP mới, trong đó đã bỏ một custom enumeration. Enumeration đó có bị xóa không? Lỗi "cùng tên nhưng khác ROWKEY" do đâu?
82. Muốn bỏ một file customization. Vì sao không được xóa nó khỏi repo?
83. Người dùng báo lưu Movie bị lỗi. Kể các công cụ debug theo thứ tự từ client xuống DB.
84. Vì sao không debug hay compile trực tiếp trên UAT/PRD cloud được? Tái hiện lỗi ở đâu?
85. Service Update khác Release Update thế nào? Impact Analyzer có mấy loại phân tích?

<details>
<summary>Gợi ý đáp án</summary>

1. Developer viết model, code được sinh tự động: bảng, view, package `<Entity>_API` (CRUD).
2. projection = khai báo API, plsvc = code cho action/function của API; entity = khai báo dữ liệu, plsql = code nghiệp vụ.
3. Presentation / Business Logic (Application Core + Composite Services) / Storage. Projection thuộc Composite Services.
4. Database chỉ cho truy cập qua business logic; ghi thẳng sẽ bỏ qua validation.
5. `-Cust` là layer tùy biến, được merge lên trên Core. Service Update thay file Core, file Cust giữ nguyên.
6. Override khi chỉ thêm logic trước/sau `super`; Overtake khi phải sửa logic bên trong. Overtake làm mất bản sửa lỗi của Core và khó nâng cấp.
7. Đặt tham số mới ở cuối và có `DEFAULT`; không đổi tham số cũ.
8. `.cre` không tự deploy; phải tạo `.cdb`/`.ddlsource` và deploy trước.
9. Từ 25R2, khi bật FNDNZD / Delivery Continuity.
10. Baseline = code chuẩn để tham chiếu; Solution = code tùy biến, commit vào Solution.
11. `topic/<user-id>/M-5678-fix-tax-rounding`
12. Critical bị chặn. Minor là warning, vẫn deploy được nhưng nên sửa.
13. `@ApproveDynamicStatement`.
14. Thiếu `$ELSE` (blocker). Đúng: `$IF ... $THEN ... $ELSE NULL; $END`.
15. `<X>_TAB`, view `<X>`, package `<X>_API`. `OBJVERSION` dùng cho optimistic locking.
16. `KMI-L`: key, bắt buộc, nhập khi tạo, không sửa, có trong LOV. `AMIUL`: bắt buộc, nhập và sửa được, có trong LOV. `A-IN-`: không bắt buộc, nhập khi tạo, chỉ sửa khi đang null, không có trong LOV.
17. `parentkey` là phần khóa lấy từ entity cha. `parent` là quan hệ cha–con, thường cascade; `reference` là khóa ngoại thường, mặc định restrict.
18. RESTRICT báo lỗi. Muốn cascade thì khai báo `/CASCADE`.
19. Db value lưu trong bảng và cố định; client value để hiển thị và được dịch. So sánh bằng db value.
20. `ROWSTATE` (bảng) / `OBJSTATE` (view). Phải đi qua event để chạy điều kiện và entry/exit action.
21. Event `GoAhead`; điều kiện `HasFunds` và `HasProducer` (function boolean); state đích `PreProduction`.
22. `New__` → `Unpack___` → `Check_Insert___` (gồm `Check_Common___`) → `Insert___`.
23. `Check_Common___`. `indrec_` cho biết attribute nào được truyền hoặc thay đổi, để chỉ validate khi cần.
24. `__` = private (framework/client gọi), `___` = implementation (chỉ dùng trong package). Package khác gọi `New__` sẽ bị Static Code Analyzer cảnh báo.
25. Thiếu `KEY:` nên không đúng chuẩn translation (critical). Đúng: `'NEGBUDGET: Budget cannot be negative.'`
26. `<Entity>-Cust.entity` (+ `-Cust.plsql` nếu có rule) + `.ddlsource`/`.cdb` thêm cột. Tên cột có prefix `C_`. Trước đó nên cân nhắc Custom Attribute.
27. Projection là lớp API (OData) đứng giữa client và entity, quyết định lộ ra những gì. Client là trình duyệt hoặc hệ thống ngoài, không gọi được PL/SQL; ngoài ra phân quyền và kiểm soát dữ liệu đều đi qua projection.
28. `.projection` = khai báo; `.plsvc` = code tay cho action/function/virtual. Projection chỉ có CRUD chuẩn thì không cần `.plsvc`.
29. `entityset ReleasedMovies for Movie { where = "objstate = 'Released'"; }`
30. `@Override entity Movie { crud = Create, Read, Update; }`. Không sửa được: `crud` chỉ giới hạn thêm, flag của entity vẫn luôn được kiểm tra.
31. `reference` = n–1 (trỏ tới một bản ghi), `array` = 1–n (danh sách con). Dùng `$expand=Actors`.
32. Function chỉ đọc / GET / không ghi; action thay đổi dữ liệu / POST / tự commit hoặc rollback. Bound gắn với một bản ghi (khóa là tham số ngầm), unbound đứng độc lập. Unbound phải có `initialcheck`.
33. Để mọi màn hình và API dùng chung một logic, và vì gọi method private `__` từ package khác sẽ bị cảnh báo. Không được `COMMIT`, framework tự commit/rollback.
34. `.../MovieHandling.svc/Movies?$filter=Genre eq 'Drama'&$select=MovieId,Title&$orderby=Title&$top=20` (🧠 giá trị enum trong `$filter` cần kiểm tra trong `$metadata`).
35. 412: ETag cũ, bản ghi đã bị người khác sửa → đọc lại, lấy `@odata.etag` mới, rồi gửi lại. 403: token đúng nhưng user chưa được grant projection → thêm vào Permission Set.
36. Chưa khai báo cột trong `-Cust.projection` (`@Override entity` + `attribute CPriority`). Sau đó generate, deploy lại projection.
37. Inbound: hệ thống ngoài gọi vào IFS qua REST/OData của projection. Outbound: IFS gọi ra qua IFS Connect, Workflow hoặc Event Action.
38. Projection Standard có thể đổi giữa các release, nên tích hợp dễ vỡ sau nâng cấp. Ưu tiên API Class Premium, rồi category Integration, hoặc projection tự viết.
39. Bật debug console: Page Info cho biết projection, Server invokes cho thấy các lời gọi OData. Hoặc xem tab Network của Chrome. Sau đó tra projection trong API Explorer.
40. Cùng mô tả một API. `$metadata` (XML OData) chi tiết nhất, dùng để tra khóa, quan hệ, enum, tên đầy đủ của action. OpenAPI (JSON) dùng cho công cụ: import Postman, sinh code, so sánh phiên bản.
41. Client Credentials. Cần tạo IAM client (bật Service Accounts), service user, và grant permission set chứa các projection cần gọi cho service user đó.
42. Service user chưa được grant projection (hoặc thiếu quyền nền tảng). Admin có quyền rộng hơn nên không phát hiện ra. Luôn test bằng service user thật.
43. `MI_MODIFIED_ERROR`: cache metadata vừa được làm mới, gọi lại đúng request đó một lần. `ODP_MISSING_PRECONDITION`: thiếu header (thường là `If-Match`), phải sửa request, gọi lại y nguyên sẽ vẫn lỗi.
44. Nên thử lại: timeout/503, 429 (theo `Retry-After`), 401 (sau khi lấy token mới), `MI_MODIFIED_ERROR`. Không nên: 400, 403, 404.
45. Có thể lần đầu đã tạo thành công, chỉ là mất response. Gọi lại sẽ tạo trùng. Trước khi gọi lại, `GET` theo mã tham chiếu của hệ thống nguồn để kiểm tra đã tạo chưa.
46. `client_secret`, `access_token`, header `Authorization`, và dữ liệu cá nhân nhạy cảm (nếu chính sách không cho phép).
47. Entity: dữ liệu và luật nghiệp vụ. Projection: lộ ra cái gì, cho CRUD nào, có action nào. Client: hiển thị cái gì, ở đâu, nút nào. Luật nghiệp vụ đặt ở entity, vì gọi thẳng API (bỏ qua client) vẫn phải bị chặn.
48. `page Form using Movies { selector MovieSelector; group MovieGroup; list ActorList(Actors); }`. `Actors` là `array` khai báo trong `@Override entity Movie` của projection.
49. list = bảng nhiều dòng; group = form một bản ghi; selector = thanh chọn bản ghi ở đầu trang. `field` có thể sửa (nếu các lớp cho phép); `static` chỉ hiển thị.
50. Thiếu `navigator`/`entry` trỏ tới page; hoặc user chưa có quyền trên projection của client.
51. `field Budget { editable = [Objstate = "Planned"]; }`. Không có tác dụng: đây chỉ là điều kiện giao diện, phải có rule ở entity (ví dụ `Check_Update___`).
52. `command ReleaseCommand for Movie { label = "Release"; enabled = [Objstate = "InProduction"]; execute { call ReleaseMovie(); } }`
53. Dialog: một bước (hỏi xác nhận, nhập vài giá trị). Assistant: nhiều bước. Dữ liệu tạm thường là `virtual` hoặc `structure` trong projection.
54. Không: lớp ngoài chỉ được hẹp hơn lớp trong. Tắt "Thêm mới": `crudactions { new { enabled = [false]; } }`.
55. `-Cust.entity` + `.ddlsource`/`.cdb` (entity), `-Cust.projection` (projection), `-Cust.client` với `@Override group` (client). Nên thử Custom Field + Page Designer (Configuration) trước.
56. Bật debug console → Page Info để xem projection và thành phần của trang; sau đó mở file `.client` Core tương ứng trong source để lấy tên group/list.
57. Validation (chặn lưu khi thiếu người duyệt), Process Enrichment (phát hành thì tự tạo ghi chú, gửi sang hệ thống ngoài), User Interaction (hiện form hỏi người dùng).
58. Projection Action Configuration, Event Action (loại Workflow), Workflow Command (nút bấm), REST `engine-rest/.../start`. `DATA` gắn vào CRUD trên một entityset; `CALL` gắn vào một action/function cụ thể.
59. Before và After chạy cùng transaction với thao tác chính, lỗi thì rollback cả thao tác. Asynchronous chạy sau ở transaction riêng, thao tác chính đã lưu, lỗi phải tự xử lý. Gọi REST ra ngoài thì chọn Asynchronous.
60. Start → IFS API task đọc Budget/Approver → Exclusive gateway "Budget > 1 triệu và thiếu người duyệt?" → Không: End; Có: IFS Failure Event (Error ID + message đa ngôn ngữ). Gắn: Projection Action, `DATA` insert/update, Before, loại Validation, Enable.
61. Workflow cho luật riêng của khách, hay đổi, ít logic. Entity cho luật cốt lõi, bắt buộc ở mọi nơi, phức tạp. Rủi ro: workflow chỉ gắn với projection đã cấu hình, ghi qua projection khác hoặc PL/SQL khác thì luật không chạy.
62. Không: form chia transaction, các bước trước form đã commit. Không được dùng form trong workflow async (sẽ treo dở).
63. IFS API task (gọi projection) và IFS REST Call task (gọi ra ngoài). Tên projection/entityset/action lấy từ API Explorer, hoặc từ debug console → Server invokes.
64. Deploy thôi chưa đủ: chưa có trigger (projection action/event action/command), hoặc trigger chưa được Enable; hoặc user thiếu quyền.
65. Version Active bị khóa: tạo version mới (clone), sửa, Validate/Inspect rồi deploy. Version cũ vẫn được giữ ở trạng thái inactive, dùng để quay lui.
66. Thông tin xác thực của REST task không đi kèm: cấu hình lại secret và URL (IFS REST Task Configurations) ở UAT. Kiểm tra workflow đã deploy thành công và trigger đang bật đúng.
67. Configuration: làm trên môi trường đang chạy (Build Place hoặc Use Place), export ACP lưu vào repo, đi bằng delivery hoặc import. Outside: làm ngoài IFS, tự quản, chỉ gọi API. Inside: làm ở DEV trong Build Place, commit vào repo, đi bằng delivery.
68. Core, Configured, Customized. Mức của hệ thống là mức cao nhất đang dùng; có code Cust thì mỗi lần SU/RU đều cần developer kiểm tra và uplift.
69. Custom Attribute + Page Designer (configuration). Không khuyến nghị override entity và page bằng `-Cust.*` chỉ để hiển thị và lưu.
70. Customization đi bằng delivery, configuration thường được import sau, nên lúc cài delivery có thể chưa có custom attribute → lỗi deploy/cài đặt. Configuration dựa trên customization thì được. Ví dụ vi phạm: code trong `-Cust.plsql` đọc hoặc ghi giá trị của một Custom Attribute.
71. Execute Online SQL đã deprecated, và utility package sửa custom attribute là customization phụ thuộc configuration. Thay bằng Workflow hoặc Query Designer; hoặc chuyển cả cột lẫn logic vào customization.
72. Component bị khóa, không cho customize và không cho thêm model custom. Code generation bị chặn, phải gỡ customization trước khi lên 22R1+.
73. "Price logic on Customer Order" nằm trong vùng discouraged. Trước hết tìm tham số/tính năng chuẩn, thử cấu hình, hoặc thương lượng lại yêu cầu. Nếu vẫn phải làm: ghi TDR có rủi ro, kiến trúc sư duyệt.
74. Ví dụ: mức tailoring thấp nhất; `@Override` thay `@Overtake`; tính năng mới đặt ở component mới; customization không phụ thuộc configuration; mọi tailoring nằm trong repo; dùng Premium API; obsolete thay vì xóa; có bộ test chạy lại.
75. Build Place: xưởng có repo, build, môi trường DEV/TOP/QAS/DEL/BAS, không có dữ liệu production. Use Place: CFG/UAT/PRD, nơi khách hàng dùng.
76. DEV ≈ DEV (+ TOP); TEST ≈ QAS + DEL; UAT ≈ UAT; PROD ≈ PRD; thêm CFG để làm cấu hình.
77. Topic branch → TOP → PR → master → Sanity Build/Tag → Order Delivery → DEL (`-PENDING`) → Approve (`-OK`) → UAT → PRD. `-PENDING` = delivery chưa duyệt; `-OK` = đã duyệt.
78. Corrective delivery (số cuối tăng). Delivery phải cài tuần tự, baseline của 1.12.0 là 1.11.x nên phải cài 1.11.x trước.
79. Không, delivery không hạ cấp được. Giảm thiệt hại tạm thời (tắt trigger, ẩn command…), sửa trên master, rồi tạo corrective delivery 1.11.1 từ tag của 1.11.0.
80. Tạo ở CFG → export ACP → commit vào `nobuild/appconfig` trên topic branch → PR → (delivery nếu cần) → import vào UAT → test → import vào PRD. Sửa trên PRD thì phải export và commit lại vào repo.
81. Không, import không xóa; phải xóa tay. Do item được tạo độc lập ở hai môi trường nên khác ROWKEY.
82. Delivery build không nhận file bị xóa và file cũ trong build home không bị thay, nên môi trường vẫn chạy code cũ. Dùng Make File Obsolete.
83. Toast/hộp lỗi + Report → F12 + IFS Cloud Web DevTools (Network, Trace, Page Info) → `odata-debug=json` → `Log_SYS` trace / call stack của `Error_SYS` → PL/SQL debugger trên DEV → SQL Trace/Profiling nếu chậm.
84. Use Place cloud chỉ cho user IFSINFO chỉ đọc. Tái hiện trên DEV/TOP ở cùng mức delivery, với dữ liệu tương tự.
85. SU: bản vá trong cùng release. RU: lên release mới. Impact Analyzer có Customization Impact và Workflow Impact.
</details>

---

## Nguồn

**IFS Developer Studio Reference (developer.ifs.com, bản sinh 2026-06-02)**
- Entity: [Model Syntax](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/default.htm) · [Keywords](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/100_keywords/default.htm) · [Code Generation Properties](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/200_properties/default.htm) · [attributes](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/100_keywords/100_keywords_itd/100_attributes.htm) · [public](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/100_keywords/100_keywords_itd/100_attribute_public.htm) · [private](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/100_keywords/100_keywords_itd/100_attribute_private.htm) · [reference](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/100_keywords/100_keywords_itd/100_association_reference.htm) · [parent](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/100_keywords/100_keywords_itd/100_association_parent.htm) · [state](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/100_keywords/100_keywords_itd/100_state_state.htm)
- [Enumeration](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/030_enumeration_syntax/default.htm) · [Utility](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/040_utility_syntax/default.htm) · [Dbchange](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/050_dbchange_syntax/default.htm)
- Annotations: [list](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/700_annotations/default.htm) · [@Override](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/700_annotations/100_override.htm) · [@Overtake](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/700_annotations/100_overtake.htm) · [@DynamicComponentDependency](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/700_annotations/100_dynamic_component_dependency.htm) · [@SecurityCheck](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/700_annotations/100_security_check.htm) · [@UncheckedAccess](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/700_annotations/100_unchecked_access.htm)
- Static analysis: [PL/SQL rules](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/600_hints/default.htm) · [Client rules](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/200_hints/default.htm) · [Naming standard](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/600_hints/100_naming_standard.htm) · [Private method access](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/600_hints/100_private_method_access.htm) · [Framework method access](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/600_hints/100_framework_method_access.htm) · [Transaction statement](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/600_hints/100_transaction_statement.htm) · [Translation format](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/600_hints/100_translatable_format.htm) · [Missing $ELSE](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/120_plsql_source/600_hints/100_missing_else_null.htm) · [Overtake avoided](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/200_hints/100_overtake.htm)

- **Projection (DEV-03):** [Model Syntax for Projection](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/030_projection_source/default.htm) · [Keywords](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/030_projection_source/100_keywords/default.htm) · [entityset](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/030_projection_source/100_keywords/100_keywords_itd/100_entity_set_definition.htm) · [entity (datasource)](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/030_projection_source/100_keywords/100_keywords_itd/100_datasource_definition.htm) · [crud](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/030_projection_source/100_keywords/100_keywords_itd/100_crud_definition.htm) · [reference](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/030_projection_source/100_keywords/100_keywords_itd/100_aggregate_definition.htm) · [array](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/030_projection_source/100_keywords/100_keywords_itd/100_array_definition.htm) · [query](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/030_projection_source/100_keywords/100_keywords_itd/100_query_definition.htm) · [virtual](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/030_projection_source/100_keywords/100_keywords_itd/100_virtual_definition.htm) · [structure](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/030_projection_source/100_keywords/100_keywords_itd/100_complextype_definition.htm) · [action](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/030_projection_source/100_keywords/100_keywords_itd/100_action_definition.htm) · [function](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/030_projection_source/100_keywords/100_keywords_itd/100_function_definition.htm) · [parameter](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/030_projection_source/100_keywords/100_keywords_itd/100_parameter_definition.htm)

- **Integration (DEV-04), nguồn bên thứ ba/cộng đồng, 🧠 cần đối chiếu:** [Workato — IFS connector (tạo IAM client, realm)](https://docs.workato.com/connectors/ifs.html) · [Novacura — Errors from IFS](https://docs.novacura.com/flow-ifs-cloud-development-guidelines/flow-development-with-odata/implementation/response-status-handling/errors-from-ifs) · [Novacura — Response status handling](https://docs.novacura.com/flow-ifs-cloud-development-guidelines/flow-development-with-odata/implementation/response-status-handling) · [Novacura — IFS debug console](https://docs.novacura.com/flow-ifs-cloud-development-guidelines/flow-development-with-odata/debugging-and-testing/aurena-debugging/ifs-debug-console) · [Crosser — Authenticating with IFS](https://crosser.io/knowledgebase/authenticating-with-ifs/) · [Omnibyte — Creating an IAM client](https://help.omnibyte.com/knowledge/creating-an-iam-client)

- **Client (DEV-05):** [Model Syntax for Client](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/default.htm) · [Keywords](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/default.htm) · [page](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_page_definition.htm) · [list](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_list_definition.htm) · [list reference (detail/bind)](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_list_reference.htm) · [group](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_group_definition.htm) · [selector](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_selector_definition.htm) · [field](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_field_reference.htm) · [lov](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_lookup_reference.htm) · [command](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_command_definition.htm) · [call](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_execute_db_action.htm) · [navigate](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_execute_navigate_action.htm) · [dialog](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_dialog_definition.htm) · [dialog (execute)](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_execute_dialog_action.htm) · [assistant](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_assistant_definition.htm) · [navigator](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_navigator_definition.htm) · [entry](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_menu_definition.htm) · [crudactions](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_crud_actions_definition.htm) · [tabs](https://developer.ifs.com/assets/pages/devstudioreference/generated/aurena/010_client_source/100_keywords/100_keywords_itd/100_tabs_definition.htm)

- **Workflow (DEV-06), nguồn thứ cấp/cộng đồng:** [Syrett — IFS Cloud Workflows (BPA): A Practical Guide](https://syrettconsultancy.com/blog/ifs-cloud-native-workflows-bpa) · [IFS Cloud Workflows: Types, Designer and Best Practices](https://ifs-erp.consulting/ifs-cloud/ifs-cloud-workflows) · [dsj23 — Send data to a REST API using IFS Workflow](https://dsj23.me/2024/02/23/send-data-to-a-rest-api-using-ifs-workflow/) · [dsj23 — Start IFS Cloud Workflow using REST API](https://dsj23.me/2024/09/04/start-ifs-cloud-workflow-using-rest-api/) · [dsj23 — Workflow example: weather forecast](https://dsj23.me/2025/07/22/ifs-cloud-workflow-example-checking-the-weather-forecast-%F0%9F%8C%A4%EF%B8%8F/) · [dsj23 — IFS Workflows: think big, start small](https://dsj23.me/2024/02/05/ifs-workflows-think-big-start-small/) · [Novacura — Trigger flows via BPA using commands](https://docs.novacura.com/flow-ifs-cloud-development-guidelines/flow-development-with-odata/trigger-flows-from-ifs-cloud/trigger-machine-flows-via-bpa-using-commands)
- IFS Community (workflow): [Calling external REST APIs via workflows (24R1/24R2)](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/ifs-cloud-24r1-calling-external-rest-apis-via-workflows-54334) · [Create a JSON in a workflow](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/create-a-json-in-a-workflow-54587) · [Execute a different workflow inside a workflow](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/is-it-possible-to-execute-a-different-workflow-inside-a-workflow-51253) · [Elevated security through BPA workflow](https://community.ifs.com/ifs-cloud-new-customers-365/elevated-security-through-bpa-workflow-58107)

- **Tailoring (DEV-07), docs.ifs.com 26r1:** [Tailoring Guide](https://docs.ifs.com/techdocs/26r1/040_tailoring/) · [Tailoring Overview](https://docs.ifs.com/techdocs/26r1/040_tailoring/100_tailoring_overview/) · [Tailoring Lifecycle](https://docs.ifs.com/techdocs/26r1/040_tailoring/110_tailoring_lifecycle/) · [Configuration](https://docs.ifs.com/techdocs/26r1/040_tailoring/225_configuration/) · [Configuration Best Practices](https://docs.ifs.com/techdocs/26r1/040_tailoring/225_configuration/150_config_best_practice/) · [ACP Known Limitations](https://docs.ifs.com/techdocs/26r1/040_tailoring/225_configuration/850_configuration_lifecycle_management/070_known_limitations/) · [Customization](https://docs.ifs.com/techdocs/26r1/040_tailoring/400_customization/) · [Customization Best Practices](https://docs.ifs.com/techdocs/26r1/040_tailoring/400_customization/010_customization_best_practices/) · [Restrict LAA / Extend on the inside](https://docs.ifs.com/techdocs/26r1/040_tailoring/400_customization/020_restrict_laa/) · [Discouraged Customization Areas](https://docs.ifs.com/techdocs/26r1/040_tailoring/400_customization/040_discouraged_customization_areas/) · [Obsolete Customization files](https://docs.ifs.com/techdocs/26r1/040_tailoring/400_customization/050_obsolete_customization_files/)
- IFS Community (DEV-07): [ACP limitations](https://community.ifs.com/ifs-cloud-new-customers-365/acp-limitations-61595) · [Transfer custom fields across environments](https://community.ifs.com/service-touch-apps-mwo-mro-43/how-to-transfer-mwo-custom-fields-across-different-ifs-environments-68021)

- **Lifecycle (DEV-08), IFS Lifecycle Experience Guide:** [Overview](https://docs.ifs.com/techdocs/ale/en/010_getting_started/010_overview/) · [Build Place Deliveries](https://docs.ifs.com/techdocs/ale/en/020_build_studio/040_build_place_deliveries/) · [Normal deliveries](https://docs.ifs.com/techdocs/ale/en/020_build_studio/040_build_place_deliveries/010_ordering-deliveries/010_normal_deliveries/) · [Corrective deliveries](https://docs.ifs.com/techdocs/ale/en/020_build_studio/040_build_place_deliveries/010_ordering-deliveries/020_corrective_deliveries/) · [Merge deliveries](https://docs.ifs.com/techdocs/ale/en/020_build_studio/040_build_place_deliveries/010_ordering-deliveries/030_merge_deliveries/) · [After the delivery creation](https://docs.ifs.com/techdocs/ale/en/020_build_studio/040_build_place_deliveries/030_after-the-delivery-creation/) · [Applying the delivery to Use Place](https://docs.ifs.com/techdocs/ale/en/020_build_studio/040_build_place_deliveries/040_applying-the-delivery-to-use-place/) · [Delivery best practices](https://docs.ifs.com/techdocs/ale/en/020_build_studio/040_build_place_deliveries/020_delivery-best-practices/) · [Working with environments](https://docs.ifs.com/techdocs/ale/en/020_build_studio/050_working_with_environments/) · [Configuration management](https://docs.ifs.com/techdocs/ale/en/020_build_studio/035_configuration_management/) · [Applying Service Updates](https://docs.ifs.com/techdocs/ale/en/020_build_studio/060_applying_service_updates/) · [SU with customizations](https://docs.ifs.com/techdocs/ale/en/020_build_studio/060_applying_service_updates/030_beyond_22R2/010_apply_su_with_customizations/) · [Release Update Studio](https://docs.ifs.com/techdocs/ale/en/020_build_studio/080_release_update_studio/) · [RU impact analysis](https://docs.ifs.com/techdocs/ale/en/020_build_studio/080_release_update_studio/010_impact_anlaysis/)
- **Debug (DEV-08), docs.ifs.com 26r1:** [Tracing and Diagnostics](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/110_tracing-and-diagnostics/) · [Server Trace](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/110_tracing-and-diagnostics/010_server_trace/) · [Debug](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/110_tracing-and-diagnostics/020_debug/) · [SQL Trace](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/110_tracing-and-diagnostics/030_sql_trace/) · [Profiling](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/110_tracing-and-diagnostics/040_profiling/) · [Error Handling](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/040_framework-services/001_error_handling/) · [Application Logger](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/040_framework-services/070_application_logger/) · [IFS Cloud Web debugging](https://docs.ifs.com/techdocs/26r1/060_development/022_user_interface/030_aurena_dev/100_how_to_develop_aurena_pages/050_debugging/) · [PL/SQL debugger: remote debug (23r2, bị CAPTCHA)](https://docs.ifs.com/techdocs/23r2/060_development/050_development_tools/002_developer_studio/030_reference/320_pl_sql_debugger/010_debug_from_e_e_client)
- IFS Community (DEV-08): [Debugging PL/SQL in IFS Cloud](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/debugging-pl-sql-in-ifs-cloud-58085) · [Debug console in IFS Cloud 25R1](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/debug-console-in-ifs-cloud-25r1-63097) · [Deploy from DEV to UAT (Remote)](https://community.ifs.com/getting-started-with-ifs-132/clean-process-to-deploy-from-dev-to-uat-on-ifs-cloud-remote-57198)

**Tài liệu IFS khác**
- [IFS Applications Architecture (tiers)](http://wssifshelp.sol.wilhelmsen.com/ifsdoc/f1doc/Foundation1/010_overview/100_architecture/) — đời Foundation1, nguyên tắc vẫn áp dụng
- [Attributes — bảng flag](https://docs.ifs.com/techdocs/Foundation1/050_development/040_core_server/027_base_server_dev/010_model/020_entities/050_attributes/) · [Associations — delete behaviour](https://docs.ifs.com/techdocs/Foundation1/050_development/040_core_server/027_base_server_dev/010_model/020_entities/060_associations/default.htm) · [State Machine (25r1)](https://docs.ifs.com/techdocs/25r1/060_development/027_base_server_dev/010_model/020_entities/066_state_machine/)
- [Setup Databases](https://docs.ifs.com/techdocs/Foundation1/050_development/050_development_tools/002_developer_studio/020_project_setup/090_wizard/120_setup_databases.htm) · [PL/SQL Unit Tests](https://ifstechdocs21r1.azurewebsites.net/Foundation1/050_development/050_development_tools/002_developer_studio/030_reference/330_pl_sql_tester/010_unit_tests.htm) · [Migrating CDBs (25r2)](https://docs.ifs.com/techdocs/25r2/060_development/027_base_server_dev/225_reduced_downtime_delivery/020_code_changes/020_uptime_changes/010_migrating_cdbs/)
- [About Build Place (26r1)](https://docs.ifs.com/ifsclouddocs/26r1/LifecycleExperience/AboutBuildPlace.htm)
- [IFS Cloud Development Kit (VS Code, preview)](https://marketplace.visualstudio.com/items?itemName=IFS.ifsclouddevelopmentkit)

- REST/OData (nguồn thứ cấp, 🧠 cần đối chiếu): [IFS Cloud REST API: OData Projections](https://knowledgelib.io/business/erp-integration/ifs-rest-api/2026) · [IFS Aurena Extensibility](https://knowledgelib.io/business/erp-integration/ifs-aurena-extensibility/2026) · [Writing your first IFS Cloud projection](https://syrettconsultancy.com/blog/writing-first-ifs-cloud-projection)

**IFS Community**
- [IFS API documentation (API Explorer, OpenAPI → Postman)](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/ifs-api-documentation-workflow-12605) · [How to find all REST API in IFS](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/how-to-find-all-rest-api-in-ifs-27077) · [REST API logs (ifsapp-odata / ifsapp-connect)](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/rest-api-logs-39517) · [Custom entity OData error](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/custom-entity-odata-error-36043)
- [metadata not found (/main vs /int, AllProjections.svc, odata-debug)](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/metadata-not-found-955) · [REST API call metadata error](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/rest-api-call-metadata-error-13614)
- [Overtake trong Cust layer / lỗi super call](https://community.ifs.com/service-touch-apps-mwo-mro-43/error-invalid-super-call-incorrect-arguments-specified-error-when-overtaking-offline-core-procedure-in-cust-layer-68933)
- [Create an entity and deploy it with error (.cre → .cdb)](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/create-an-entity-and-deploy-it-with-error-62638) · [CDB cho custom attribute](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/after-the-custom-attribute-cdb-file-65256?postid=217601)
- [CDB files in 25R2](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/cdb-files-in-25r2-when-the-custom-is-not-opting-for-zero-down-time-67817) · [Customization uplift 25R2](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/customization-uplift-steps-for-25r2-63952)
- [Build Place repository](https://community.ifs.com/ifs-cloud-new-customers-365/ifs-cloud-build-place-repository-58599) · [Parallel developments](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/parallel-developments-in-ifs-cloud-16413) · [Developer Studio với 22R2+](https://community.ifs.com/framework-experience-infrastructure-cloud-integration-dev-tools-50/ifs-developer-studio-connect-to-ifs-22r2-35953)
- Các link 26r1 trong [DEV-01_Developer_Studio_Architecture.md](DEV-01_Developer_Studio_Architecture.md): mở bằng trình duyệt để đối chiếu các phần 🧠.
