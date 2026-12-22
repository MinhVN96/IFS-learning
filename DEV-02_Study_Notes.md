# DEV-02 — Ghi chú học: Entity & Business Logic (IFS Cloud)

> Học tiếp sau [DEV-01_Study_Notes.md](DEV-01_Study_Notes.md). Phần thực hành để đạt năng lực: [IFS_Practice.md](IFS_Practice.md).
>
> - **Năng lực cần đạt:** Thiết kế được business object và logic cơ bản
> - **Kiến thức/Kỹ năng:** Entity; Attribute; Reference; Enumeration; State; CRUD; business rules
> - **Nguồn chính:** Base Server Development — https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/
>
> **Độ tin cậy:** giống DEV-01.
> - 📘 **Có nguồn**: lấy từ IFS Developer Studio Reference (developer.ifs.com) hoặc tài liệu IFS, link ở cuối file.
> - 🧠 **Kiến thức chung**: cách IFS thường vận hành, cần đối chiếu với trang 26r1. docs.ifs.com bắt xác minh CAPTCHA nên không đọc tự động được.

---

## Mục lục

0. [Bức tranh tổng thể](#0-bức-tranh-tổng-thể)
1. [Entity](#1-entity)
2. [Attribute](#2-attribute)
3. [Reference / Association](#3-reference--association)
4. [Enumeration](#4-enumeration)
5. [State machine](#5-state-machine)
6. [CRUD — code sinh ra và luồng xử lý](#6-crud--code-sinh-ra-và-luồng-xử-lý)
7. [Business rules — viết logic ở đâu, viết thế nào](#7-business-rules--viết-logic-ở-đâu-viết-thế-nào)
8. [Utility và Dbchange](#8-utility-và-dbchange)
9. [Bài tập thực hành](#9-bài-tập-thực-hành)
10. [Đối chiếu với .NET/EF](#10-đối-chiếu-với-netef)
11. [Câu hỏi tự kiểm tra](#11-câu-hỏi-tự-kiểm-tra)

---

## 0. Bức tranh tổng thể

Một **business object** trong IFS gồm các phần sau:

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

Ba nguyên tắc cần nhớ:
1. **Khai báo bằng model, không viết tay** phần bảng, view và CRUD.
2. **Logic nghiệp vụ viết trong `.plsql`**, bằng cách `@Override` các method được sinh ra (xem DEV-01 mục 4B.2).
3. **Mọi thay đổi dữ liệu đều đi qua `<Entity>_API`**, không `INSERT/UPDATE` thẳng vào bảng (DEV-01 mục 4A.1).

---

## 1. Entity

### 1.1 Entity là gì
- **Entity** (đời cũ gọi là **LU, Logical Unit**) là một đối tượng nghiệp vụ có dữ liệu lưu trữ, ví dụ `CustomerOrder`, `InventoryPart`.
- Mỗi entity thuộc một **component**, ví dụ `ORDER`, `INVENT`.

### 1.2 Cú pháp đầy đủ 📘
```
[@Final] Name Component [Layer] [BasedOn|Permits|Extend]
[BasedOnEntities] [Description] [Validity] [CodeGenProperties]
Attributes [SearchDomains] [Associations] [States] [ObjectConnections]
```

Ví dụ hoàn chỉnh, ghép từ các ví dụ trong reference 📘:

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

### 1.3 Các keyword chính của entity 📘

| Keyword | Ý nghĩa |
|---|---|
| `entityname` | Tên entity |
| `component` | Component chứa entity |
| `layer` | Layer của file (Core, Cust…) |
| `@Final` | Không cho layer trên mở rộng entity |
| `attributes` | Danh sách thuộc tính (cột) |
| `key` / `parentkey` / `public` / `private` | Loại attribute |
| `associations` | Danh sách quan hệ sang entity khác (`parent`, `reference`, `viewreference`) |
| `states`, `startstate`, `state`, `endstate`, `superstate`, `substate` | Máy trạng thái |
| `basedOn`, `basedOnEntities`, `extends`, `permits` | Entity dựa trên hoặc mở rộng entity khác |
| `validity` | Cách xác định một bản ghi còn hiệu lực hay không |
| `searchDomains` | Cột dùng cho tìm kiếm (search domain) |
| `objectConnections` | Kết nối Object Connection Service (đính kèm tài liệu, ghi chú…) |
| `codegenproperties` | Thuộc tính điều khiển việc sinh code |

### 1.4 Code generation properties hay gặp 📘

| Mức | Property | Dùng để |
|---|---|---|
| Entity | `DbTableName`, `DbViewName`, `DbPackageName` | Đặt tên bảng, view, package khác mặc định |
| Entity | `DbObjversionStyle`, `DbObjkeyStyle`, `DbObjstateStyle` | Cách sinh cột kỹ thuật (objversion, objkey, objstate) |
| Entity | `TitleText` | Tiêu đề hiển thị |
| Entity | `DeprecateEntity` | Đánh dấu entity sắp bỏ |
| Entity | `DbViewRowLevelSecurity` | Row-level security trên view |
| Attribute | `DbColumnName`, `DbColumnType` | Tên và kiểu cột thật |
| Attribute | `DbTableColumnDefaultValue`, `DbTableColumnNullable` | Giá trị mặc định, cho phép null |
| Attribute | `LabelText` | Nhãn hiển thị |
| Attribute | `DbBasicDataTranslation` | Dữ liệu cột được dịch đa ngôn ngữ |
| Attribute | `ExcludeGetMethod`, `DbGetMethodName` | Không sinh hoặc đổi tên `Get_<Attr>` |
| Association | `DbReferenceKeys` | Chỉ định cột khóa tham chiếu |
| State | `ConstantName`, `ClientStateName` | Tên hằng và tên hiển thị của state |

### 1.5 Đối tượng database được sinh 🧠

| Đối tượng | Tên mặc định | Ghi chú |
|---|---|---|
| Bảng | `MOVIE_TAB` | Có thêm cột kỹ thuật: `ROWVERSION`, `ROWKEY`, `ROWSTATE` (nếu có state) |
| View cơ sở | `MOVIE` | Lộ ra `OBJID` (= rowid), `OBJVERSION`, `OBJKEY`, `OBJSTATE`, các cột enum có cả client value và db value (`..._DB`) |
| Package | `MOVIE_API` | Toàn bộ CRUD + Get/Exist + state machine |

Bốn cột `OBJID / OBJVERSION / OBJKEY / OBJSTATE` có vai trò rất quan trọng:
- `OBJID`: định danh dòng.
- `OBJVERSION`: dùng cho **optimistic locking**; nếu bản ghi đã bị người khác sửa thì báo lỗi.
- `OBJKEY`: khóa kỹ thuật duy nhất (GUID).
- `OBJSTATE`: trạng thái hiện tại.

---

## 2. Attribute

### 2.1 Cú pháp 📘
```
public  Name Datatype [Format] AttributeFlags ( PropertySet | ; )
private Name Datatype [Format] AttributeFlags ( PropertySet | ; )
```

### 2.2 Loại attribute 📘🧠

| Keyword | Ý nghĩa |
|---|---|
| `key` | Thuộc khóa chính |
| `parentkey` | Thuộc khóa chính **và** là khóa của entity cha (master–detail) |
| `public` | Thuộc tính bình thường, có sinh `Get_<Attr>` public 🧠 |
| `private` | Thuộc tính chỉ dùng nội bộ, không lộ method Get public 🧠 |

### 2.3 Attribute flags (5 ký tự) 📘
Mỗi attribute có một chuỗi 5 ký tự. **Mỗi vị trí có một ý nghĩa riêng**:

| Vị trí | 1. Loại | 2. Bắt buộc | 3. Insert | 4. Update | 5. LOV |
|---|---|---|---|---|---|
| Giá trị | `K` = Key, `P` = Parent key, `A` = Attribute | `M` = Mandatory, `-` = không bắt buộc | `I` = được nhập khi tạo, `-` = không | `U` = được sửa, `N` = chỉ sửa được khi đang null, `-` = không sửa | `L` = hiện trong LOV, `-` = không |

Đọc ví dụ:
- `KMI-L`: là khóa, bắt buộc, nhập khi tạo, **không sửa được**, hiện trong LOV. Đây là flag tiêu chuẩn cho cột khóa.
- `AMIUL`: thuộc tính thường, bắt buộc, nhập và sửa được, hiện trong LOV.
- `A-IUL`: không bắt buộc, nhập và sửa được.
- `A-I--` 🧠: chỉ nhập khi tạo, sau đó không sửa được.
- `A----` 🧠: chỉ do server tự set (ví dụ ngày tạo, người tạo).

> Flag không chỉ để tài liệu: code sinh ra sẽ **tự kiểm tra** theo flag. Ví dụ thiếu giá trị bắt buộc hoặc sửa cột không có `U` thì sẽ báo lỗi ngay trong `Check_Insert___`/`Check_Update___` 🧠. Vì vậy nhiều rule đơn giản **không cần viết code**, chỉ cần đặt flag đúng.

### 2.4 Kiểu dữ liệu 📘🧠

| Kiểu | Ví dụ | Ghi chú |
|---|---|---|
| `TEXT(n)` | `TEXT(100)` | VARCHAR2 |
| `NUMBER(p)` / `NUMBER` | `NUMBER(10)` | Số |
| `INTEGER` 🧠 | | Số nguyên |
| `DATE` | `DATE` | Có thể kèm Format như ngày, ngày giờ 🧠 |
| `BOOLEAN` 🧠 | | Lưu `'TRUE'/'FALSE'` |
| `ENUMERATION(X)` | `ENUMERATION(Genre)` | Liên kết tới enumeration `X` (mục 4) |
| LOB (`LONG_TEXT`, `BINARY`) 🧠 | | CLOB/BLOB, nên kiểm tra tên kiểu chính xác trong reference |

### 2.5 Thêm attribute ở layer Cust 🧠
Tạo `Movie-Cust.entity` với `layer Cust;` rồi khai báo attribute mới. Attribute này được merge vào entity Core khi generate. Cần đi kèm **dbchange/upgrade script** để thêm cột vào bảng trên môi trường đã có dữ liệu (mục 8).

> Nếu chỉ cần thêm field để hiển thị hoặc nhập liệu đơn giản, cân nhắc **Custom Attribute (Configuration)** trước, vì không cần code (DEV-07 Tailoring).

---

## 3. Reference / Association

### 3.1 Ba loại association 📘

| Keyword | Ý nghĩa | Khi dùng |
|---|---|---|
| `parent` | Quan hệ **cha–con** (master–detail). Khóa của cha là một phần khóa của con (`parentkey`) | Order header với Order line |
| `reference` | **Khóa ngoại**: giá trị phải tồn tại ở entity đích | Movie.CountryCode tham chiếu IsoCountry |
| `viewreference` | Tham chiếu chỉ dùng ở **mức view**, không kiểm tra khi lưu 🧠 | Join thêm thông tin để hiển thị |

Cú pháp 📘:
```
reference Name ToEntity(Attributes) [DeleteBehaviour] ( { [PropertyArray] [DbReferenceKeys] [UseDefinitions] } | ; )
parent    Name ToEntity(Attributes) [DeleteBehaviour] ( { ... } | ; )
```
Ví dụ 📘:
```
associations {
   parent     IsoCountry IsoCountry(CountryCode)/CASCADE { }
   reference  ItemIdRef  MovieItem(MovieId)/NOCHECK { }
}
```

### 3.2 Delete behaviour 📘
Khi xóa bản ghi **đích** (ví dụ xóa một IsoCountry), hệ thống xử lý các bản ghi đang tham chiếu tới nó như sau. Phần này do system service `Reference_SYS` điều khiển.

| Giá trị | Hành vi |
|---|---|
| *(mặc định)* **RESTRICT** | Không cho xóa nếu còn bản ghi tham chiếu, báo lỗi "không được xóa". Phải xóa các bản ghi tham chiếu trước |
| **CASCADE** | Xóa luôn các bản ghi tham chiếu, rất thường dùng cho `parent` (xóa header thì xóa luôn line) |
| **NOCHECK** | Tắt kiểm tra ngầm định |
| **CUSTOM** | Dùng method kiểm tra hoặc xử lý riêng (chkPL / doPL) |

### 3.3 Kiểm tra tồn tại khi lưu 🧠
Với `reference`, code sinh ra sẽ gọi `<TargetEntity>_API.Exist(...)` khi insert/update. Nếu giá trị không tồn tại thì báo lỗi, **không cần viết tay**.

---

## 4. Enumeration

### 4.1 Khái niệm và cú pháp 📘
Enumeration định nghĩa **một tập giá trị cố định** cho một thuộc tính.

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
- `subsets` (tùy chọn): nhóm con của các giá trị. Ví dụ một field chỉ cho chọn các mùa "ấm".

Dùng trong entity: `public Season ENUMERATION(Season) AMIUL;`

### 4.2 Db value và Client value 🧠
Mỗi giá trị enumeration có **2 dạng**. Đây là điểm người mới hay nhầm:

| Dạng | Ví dụ | Dùng ở đâu |
|---|---|---|
| **Db value** | `SPRING` | Lưu trong bảng. **Code PL/SQL luôn so sánh bằng db value** |
| **Client value** | `Spring` / có thể được dịch theo ngôn ngữ | Hiển thị cho người dùng |

Package sinh ra (`Season_API`) có các hàm chuyển đổi và kiểm tra, ví dụ `Decode` (db value thành client value), `Encode` (ngược lại), `Exist`/`Exist_Db`. View có cả cột `SEASON` (client) và `SEASON_DB` (db).

> ⚠️ Quy tắc: trong logic, dùng `rec_.season = 'SPRING'` hoặc hằng do package sinh ra. **Không** so sánh với client value, vì client value đổi theo ngôn ngữ.

---

## 5. State machine

### 5.1 Khái niệm 📘
- Entity có thể có **máy trạng thái hữu hạn**: danh sách state, và các **event** chuyển từ state này sang state khác.
- State lưu ở cột **`ROWSTATE`** trong bảng, và hiện là **`OBJSTATE`** trong view cơ sở.
- **Event** là hành động chuyển trạng thái. Thường được sinh thành **method trong package của entity**.
- Bộ máy xử lý thực sự là method sinh ra **`Finite_State_Machine___`**.

### 5.2 Cú pháp 📘
```
states {
   startstate {
      always transitionTo ForHire;            -- state khởi tạo khi insert
   }
   state ForHire {
      on BadRating transitionTo Retired;      -- event BadRating
   }
   endstate Retired { }                        -- state cuối, không đi tiếp
}
```
State đầy đủ: `state Name { PropertyArray EntryActions Transitions ExitActions }`.

Transition có **điều kiện**:
```
state Planned {
   on GoAhead [HasFunds AND HasProducer] transitionTo PreProduction;
}
```
- `on <Event>`: tên event.
- `[Điều kiện]`: các điều kiện, nối bằng `AND`. 🧠 Mỗi điều kiện ứng với một **function trả về boolean viết trong `.plsql`**, ví dụ `Has_Funds___`.
- `transitionTo <State>`: state đích.
- **Entry/Exit actions**: logic chạy khi vào hoặc ra khỏi state. 🧠 Mỗi action là một procedure viết trong `.plsql`, ví dụ khi vào `Released` thì gửi thông báo.
- `superstate` / `substate`: state lồng nhau, dùng khi nhiều state con có chung event.

### 5.3 Cách dùng trong code 🧠
- Mỗi event sinh ra method public hoặc protected, dạng `Go_Ahead__(info_, objid_, objversion_, attr_, action_)`. Client gọi qua action của projection.
- Lấy state hiện tại: `Movie_API.Get_Objstate(movie_id_)`. Kết quả là **db value** của state, ví dụ `'Planned'`.
- **Không UPDATE thẳng cột `ROWSTATE`.** Luôn đi qua event để điều kiện và entry/exit action được thực thi.
- Rule thường gặp: "chỉ được sửa khi đang ở state X". Viết trong `Check_Update___` bằng cách kiểm tra `rec_.rowstate`.

---

## 6. CRUD — code sinh ra và luồng xử lý

### 6.1 Các method sinh ra trong `<Entity>_API` 🧠

| Nhóm | Method | Mục đích |
|---|---|---|
| **Public: đọc** | `Get(key)` → `Public_Rec` | Đọc cả bản ghi (các cột public) |
| | `Get_<Attr>(key)` | Đọc một cột |
| | `Exist(key)` | **Báo lỗi** nếu không tồn tại (dùng để validate) |
| | `Get_Objstate(key)` | Đọc state |
| **Private: ghi** (đuôi `__`, package khác không được gọi) | `New__(info_, objid_, objversion_, attr_, action_)` | Tạo mới |
| | `Modify__(...)` | Sửa |
| | `Remove__(...)` | Xóa |
| **Implementation** (đuôi `___`) | `Prepare_Insert___` | Gán giá trị mặc định cho form tạo mới |
| | `Unpack___` | Chuyển `attr_` (chuỗi) thành record `newrec_` + `indrec_` |
| | `Check_Common___` | Validate **chung** cho insert và update |
| | `Check_Insert___` / `Check_Update___` / `Check_Delete___` | Validate riêng từng thao tác |
| | `Insert___` / `Update___` / `Delete___` | Thực thi DML vào bảng |
| | `Check_Exist___` | Kiểm tra tồn tại, trả về boolean (không báo lỗi) |
| | `Lock_By_Keys___` / `Get_Object_By_Keys___` | Khóa dòng, đọc record nội bộ |

### 6.2 Tham số `action_` của New__/Modify__/Remove__ 🧠

| `action_` | Ý nghĩa |
|---|---|
| `'PREPARE'` | Chỉ lấy giá trị mặc định (gọi `Prepare_Insert___`) |
| `'CHECK'` | Chỉ validate, không ghi |
| `'DO'` | Validate và ghi thật |

### 6.3 Luồng xử lý 🧠

```
INSERT:  New__ ─► Unpack___ ─► Check_Insert___ ─► (Check_Common___) ─► Insert___
                                   ▲ flag M/I, reference Exist, enum Exist được kiểm tra ở đây

UPDATE:  Modify__ ─► Lock ─► Unpack___ ─► Check_Update___ ─► (Check_Common___) ─► Update___
                                              ▲ flag U, OBJVERSION (optimistic lock)

DELETE:  Remove__ ─► Lock ─► Check_Delete___ (Reference_SYS: RESTRICT/CASCADE…) ─► Delete___
```

### 6.4 `attr_` và `indrec_` 🧠
- **`attr_`**: chuỗi chứa các cặp tên=giá trị, là định dạng truyền dữ liệu truyền thống của IFS. Thao tác bằng `Client_SYS`:
  ```sql
  Client_SYS.Clear_Attr(attr_);
  Client_SYS.Add_To_Attr('TITLE', 'Inception', attr_);
  title_ := Client_SYS.Get_Item_Value('TITLE', attr_);
  ```
- **`indrec_`** (Indicator record): mỗi attribute có một cờ boolean, cho biết attribute đó **có được truyền hoặc thay đổi** trong lần gọi này hay không. Dùng để chỉ validate khi field thực sự đổi:
  ```sql
  IF indrec_.release_date THEN ... END IF;
  ```

### 6.5 Ví dụ tạo bản ghi từ code khác 🧠
> Đoạn dưới dùng được trong **test block / SQL script**. Nếu viết trong **package khác**, gọi `New__` (private) sẽ bị Static Code Analyzer cảnh báo (rule *Private method access in a different package*). Khi đó, nên viết một method public trong package của entity đích để bọc lời gọi này.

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

## 7. Business rules — viết logic ở đâu, viết thế nào

### 7.1 Chọn chỗ đặt rule

| Loại rule | Cách làm | Có cần code không |
|---|---|---|
| Bắt buộc nhập, không được sửa | **Flag** `M`, `U`/`-` (mục 2.3) | Không |
| Giá trị phải tồn tại ở bảng khác | **reference** (mục 3) | Không |
| Giá trị trong danh sách cố định | **enumeration** (mục 4) | Không |
| Không cho xóa khi còn dữ liệu con | Delete behaviour **RESTRICT** (mặc định) | Không |
| Thứ tự trạng thái, điều kiện chuyển trạng thái | **state machine** + condition function | Ít |
| Ràng buộc giữa các field (ngày A ≤ ngày B…), áp dụng cả insert lẫn update | `@Override Check_Common___` | Có |
| Chỉ áp dụng khi tạo | `@Override Check_Insert___` | Có |
| Chỉ áp dụng khi sửa (ví dụ chỉ sửa khi state = Planned) | `@Override Check_Update___` | Có |
| Gán giá trị mặc định cho form | `@Override Prepare_Insert___` | Có |
| Tác động phụ sau khi lưu (cập nhật entity khác) | `@Override Insert___`/`Update___`, viết **sau** `super(...)` | Có |
| Logic dùng chung nhiều entity, không gắn bảng | **Utility** (mục 8) | Có |

**Nguyên tắc:** cái gì khai báo được bằng model thì **đừng viết code**. Chỉ dùng `@Override` cho phần model không biểu diễn được.

### 7.2 Mẫu `@Override` cho rule 🧠

```sql
-- Movie.plsql (hoặc Movie-Cust.plsql nếu ở layer Cust)

@Override
PROCEDURE Check_Common___ (
   oldrec_ IN     movie_tab%ROWTYPE,
   newrec_ IN OUT movie_tab%ROWTYPE,
   indrec_ IN OUT Indicator_Rec,
   attr_   IN OUT VARCHAR2 )
IS
BEGIN
   super(oldrec_, newrec_, indrec_, attr_);   -- để framework kiểm tra flag/reference trước

   IF indrec_.release_date AND newrec_.release_date < TO_DATE('1888-01-01','YYYY-MM-DD') THEN
      Error_SYS.Record_General(lu_name_, 'INVRELDATE: Release date :P1 is not valid.',
                               newrec_.release_date);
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

> ⚠️ Signature trên chỉ để minh họa. **Hãy copy chính xác signature từ package Core đã sinh**, vì khác signature sẽ lỗi khi deploy (DEV-01 mục 4B.2).

### 7.3 Báo lỗi đúng chuẩn 🧠
- Dùng **`Error_SYS`**, không dùng `RAISE_APPLICATION_ERROR` trực tiếp:
  - `Error_SYS.Record_General(lu_name_, 'KEY: message :P1', p1_)`: lỗi nghiệp vụ chung.
  - `Error_SYS.Check_Not_Null(lu_name_, 'COLUMN', value_)`: kiểm tra bắt buộc.
- Message có dạng **`KEY: text`**:
  - `KEY` viết hoa và duy nhất trong entity.
  - `:P1`, `:P2`… là tham số.
  - Text tiếng Anh sẽ được đưa vào hệ thống **translation** để dịch.

  Static Code Analyzer có rule kiểm tra chuẩn translation này (DEV-01 mục 6).
- Muốn trả **thông báo không chặn** (cảnh báo hoặc info) về client: dùng `Client_SYS.Add_Info(...)` 🧠.

---

## 8. Utility và Dbchange

### 8.1 Utility 📘
Utility là package **chỉ có logic, không có bảng**. Dùng cho tính toán và xử lý dùng chung.
```
utilityname CalculationUtil;
component   APPS8;

codegenproperties {
   TitleText "Collection of calculation methods";
}
```
🧠 Sinh ra package `Calculation_Util_API`. Logic viết trong `CalculationUtil.plsql`.

### 8.2 Dbchange 📘🧠
- Model **Dbchange** dùng để khai báo **thay đổi cấu trúc database** khi nâng cấp: thêm hoặc đổi cột, chuyển dữ liệu.
- Lý do: entity chỉ mô tả trạng thái **cuối**. Môi trường đã có dữ liệu cần script **upgrade** để đi từ cấu trúc cũ sang mới.
- Khi thêm attribute vào entity đã chạy thật, phải có dbchange hoặc upgrade script đi kèm. Nếu không, deploy lên môi trường test/prod sẽ thiếu cột.

---

## 9. Bài tập thực hành

Làm trên project mẫu (**Try Sample Project**, DEV-01 mục 2.3) hoặc môi trường dev được cấp.

1. **Enumeration**: tạo `MovieGenre` gồm `Action, Comedy, Drama, SciFi`, có subset `Serious (Drama, SciFi)`.
2. **Entity** `Movie`:
   - Key `MovieId` (`KMI-L`).
   - `Title` bắt buộc.
   - `ReleaseDate` không bắt buộc.
   - `Genre ENUMERATION(MovieGenre)`.
   - `CountryCode` tham chiếu `IsoCountry`.
3. **Entity con** `MovieActor`:
   - `parent` là Movie, dùng `/CASCADE`.
   - Key gồm `MovieId` (`parentkey`) và `ActorId`.
4. **State machine** cho Movie:
   - `Planned` → (`GoAhead` [HasBudget]) → `InProduction` → (`Release`) → `Released` (endstate).
   - Viết function điều kiện `Has_Budget___`.
5. **Business rule**:
   - `ReleaseDate` không được nằm trong quá khứ khi tạo mới (`Check_Insert___`).
   - Chỉ được đổi `Title` khi đang `Planned` (`Check_Update___`).
6. Generate → Deploy → chạy Static Code Analysis.
7. Thử tạo, sửa, xóa bằng PL/SQL (mẫu mục 6.5) và kiểm tra:
   - [ ] Thiếu `Title` thì bị báo lỗi
   - [ ] `CountryCode` sai thì bị báo lỗi
   - [ ] Xóa Movie thì MovieActor bị xóa theo
   - [ ] Sửa Title khi đã `Released` thì bị báo lỗi
   - [ ] Gọi event `GoAhead` khi không có budget thì không chuyển được state

---

## 10. Đối chiếu với .NET/EF

| IFS | Tương tự ở .NET/EF (dự án BSNIPA01) |
|---|---|
| `.entity` | Class entity + `IEntityTypeConfiguration` + migration |
| Attribute flag `M` | `[Required]` / `IsRequired()` |
| Flag `U` = `-` | Property chỉ set khi tạo (`init`), validate "không cho sửa" |
| `reference` | Foreign key + kiểm tra tồn tại master trước khi lưu |
| `parent ... /CASCADE` | `OnDelete(DeleteBehavior.Cascade)` |
| Mặc định RESTRICT | `DeleteBehavior.Restrict` |
| Enumeration (db value / client value) | C# `enum` + resource đa ngôn ngữ cho label |
| `OBJVERSION` | `RowVersion` / concurrency token |
| `Check_Common___` / `Check_Insert___` | Validator (FluentValidation) / logic trong service trước `SaveChanges` |
| `Error_SYS.Record_General('KEY: …')` | Trả `messageKey` cho FE dịch (giống cách Sale API trả message key) |
| State machine | Enum status + bảng transition hợp lệ trong service |
| Utility | Static helper / domain service không gắn bảng |
| Dbchange | EF migration có xử lý dữ liệu |

---

## 11. Câu hỏi tự kiểm tra

1. Một file `.entity` sinh ra những đối tượng database nào? Cột `OBJVERSION` dùng để làm gì?
2. Giải thích flag `KMI-L`, `AMIUL`, `A-IN-`.
3. Khác nhau giữa `key` và `parentkey`? Giữa `parent` và `reference`?
4. Mặc định khi xóa bản ghi đang bị tham chiếu thì chuyện gì xảy ra? Làm sao để xóa cascade?
5. Db value và client value của enumeration khác nhau thế nào? Trong PL/SQL so sánh bằng cái nào, vì sao?
6. State được lưu ở cột nào trong bảng và trong view? Vì sao không được UPDATE thẳng cột đó?
7. Trong `on GoAhead [HasFunds AND HasProducer] transitionTo PreProduction`, mỗi phần có ý nghĩa gì?
8. Kể luồng method khi gọi `New__` với `action_ = 'DO'`.
9. Rule "EndDate ≥ StartDate" áp dụng cho cả tạo và sửa: viết ở method nào?
10. `indrec_` dùng để làm gì?
11. Vì sao trong `Check_Common___` nên gọi `super(...)` trước logic của mình?
12. Thêm một cột mới vào entity đang chạy production thì ngoài sửa `.entity` còn cần gì?

<details>
<summary>Gợi ý đáp án</summary>

1. Bảng `<X>_TAB`, view `<X>`, package `<X>_API`. `OBJVERSION` dùng cho optimistic locking, phát hiện bản ghi đã bị người khác sửa.
2. `KMI-L`: key, bắt buộc, nhập khi tạo, không sửa, có trong LOV. `AMIUL`: attribute bắt buộc, nhập và sửa được, có trong LOV. `A-IN-`: không bắt buộc, nhập được khi tạo, chỉ sửa được khi giá trị đang null, không có trong LOV.
3. `parentkey` là phần khóa lấy từ entity cha. `parent` là quan hệ cha–con, thường cascade. `reference` là khóa ngoại thường, mặc định restrict.
4. RESTRICT: báo lỗi không cho xóa. Muốn xóa cascade thì khai báo `/CASCADE` trên association.
5. Db value (ví dụ `SPRING`) lưu trong bảng và cố định. Client value để hiển thị và có thể được dịch. Code so sánh bằng db value vì nó không đổi theo ngôn ngữ.
6. `ROWSTATE` trong bảng, `OBJSTATE` trong view. Phải đi qua event để chạy điều kiện và entry/exit action.
7. Event `GoAhead`, điều kiện `HasFunds` và `HasProducer` (function boolean), state đích `PreProduction`.
8. `New__` → `Unpack___` → `Check_Insert___` (gồm `Check_Common___`) → `Insert___`.
9. `Check_Common___`.
10. Cho biết attribute nào được truyền hoặc thay đổi trong lần gọi, để chỉ validate khi cần.
11. Để framework kiểm tra flag, reference, enum trước. Dữ liệu đã hợp lệ cơ bản rồi mới chạy rule riêng.
12. Dbchange hoặc upgrade script để thêm cột trên DB đã có dữ liệu. Ngoài ra cập nhật projection/client nếu cần hiển thị.
</details>

---

## Nguồn đã dùng

- [Model Syntax for Entity](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/default.htm) — cú pháp, ví dụ attributes/associations/states
- [Entity — Keyword Overview](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/100_keywords/default.htm)
- [Entity — Code Generation Properties](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/200_properties/default.htm)
- [attributes](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/100_keywords/100_keywords_itd/100_attributes.htm), [public](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/100_keywords/100_keywords_itd/100_attribute_public.htm), [private](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/100_keywords/100_keywords_itd/100_attribute_private.htm)
- [Attributes — IFS Documentation (bảng flag)](https://docs.ifs.com/techdocs/Foundation1/050_development/040_core_server/027_base_server_dev/010_model/020_entities/050_attributes/)
- [reference](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/100_keywords/100_keywords_itd/100_association_reference.htm), [parent](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/100_keywords/100_keywords_itd/100_association_parent.htm), [Associations — delete behaviour](https://docs.ifs.com/techdocs/Foundation1/050_development/040_core_server/027_base_server_dev/010_model/020_entities/060_associations/default.htm)
- [state](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/020_entity_syntax/100_keywords/100_keywords_itd/100_state_state.htm), [State Machine (25r1)](https://docs.ifs.com/techdocs/25r1/060_development/027_base_server_dev/010_model/020_entities/066_state_machine/)
- [Model Syntax for Enumeration](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/030_enumeration_syntax/default.htm)
- [Model Syntax for Utility](https://developer.ifs.com/assets/pages/devstudioreference/generated/base/server/040_utility_syntax/default.htm)
- Trang gốc [Base Server Development (26r1)](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/): **mở bằng trình duyệt** để đối chiếu các phần 🧠, nhất là mục 6 (tên và signature method sinh ra) và mục 4.2 (các hàm của enumeration).
