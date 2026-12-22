# DEV-01 Developer Studio & Architecture — Tài liệu học

- **Năng lực cần đạt:** Setup được development environment và hiểu kiến trúc phát triển IFS
- **Kiến thức/Kỹ năng:** Developer Studio; project types; Base Server; layered architecture; source control; quality gates
- **Nguồn chính:** Developer Studio / Quick Guide

Ký hiệu:
- ✅ đã kiểm tra trang tồn tại ở bản **26r1**
- ⚠️ chỉ tìm thấy ở bản cũ hơn hoặc ở hệ tài liệu khác

---

## 1. Developer Studio (cài đặt, làm quen IDE)

| Trạng thái | Tài liệu | Ghi chú |
|---|---|---|
| ✅ | [Development Tools](https://docs.ifs.com/techdocs/26r1/060_development/050_development_tools/) | Tổng quan các tool; Developer Studio tải từ Developer Portal (developer.ifs.com) |
| ✅ | [IFS Developer Studio](https://docs.ifs.com/techdocs/26r1/060_development/050_development_tools/002_developer_studio/) | Trang gốc: cài đặt, project setup, reference |
| ✅ | [Base Server Quick Guide](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/001_quick_guide/) | Hướng dẫn nhanh dùng Developer Studio (chính là "Quick Guide" ở cột Nguồn chính) |

## 2. Project types (setup development environment)

| Trạng thái | Tài liệu | Ghi chú |
|---|---|---|
| ✅ | [Project Setup and Configuration](https://docs.ifs.com/techdocs/26r1/060_development/050_development_tools/002_developer_studio/020_project_setup/) | Link đang có trong file Excel |

Nội dung chính:
- Các loại project: R&D Core, R&D Extension, Local Extension, Customization
- Mục con: Technologies (Database / Services Layer / Web Client), Wizard tạo project, Setup from CIF/CIFX, Try Sample Project

## 3. Base Server

| Trạng thái | Tài liệu | Ghi chú |
|---|---|---|
| ✅ | [Business Logic (Base Server) Development](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/) | Trang gốc phần Base Server |
| ✅ | [Quick Guide](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/001_quick_guide/) | Dùng chung với mục 1 |

## 4. Layered architecture

Phần này có 2 tầng, nên học theo thứ tự.

**Kiến trúc hệ thống**

| Trạng thái | Tài liệu | Ghi chú |
|---|---|---|
| ✅ | [Architectural Overview](https://docs.ifs.com/techdocs/26r1/010_overview/) | Fundamentals, High Level, Logical, Physical Architecture |
| ✅ | [Logical Architecture](https://docs.ifs.com/techdocs/26r1/010_overview/030_logical_architecture/) | Architectural Tiers, Layered Application Architecture (LAA), Components |

**Code layers khi phát triển**

| Trạng thái | Tài liệu | Ghi chú |
|---|---|---|
| ✅ | [Code Layers](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/007_concepts/080_layers/) | Layers.ini, các layer Core/Cust… |
| ✅ | [Developing in Code Layers](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/007_concepts/080_layers/200_layered-development/) | Override / overtake ở layer trên |

## 5. Source control (Git)

Bộ techdocs 26r1 không còn mục Lifecycle/Git; phần này đã chuyển sang tài liệu Lifecycle Experience.

| Trạng thái | Tài liệu | Ghi chú |
|---|---|---|
| ✅ | [About Build Place (26r1)](https://docs.ifs.com/ifsclouddocs/26r1/LifecycleExperience/AboutBuildPlace.htm) | Repo Customer Baseline và Customer Solution trên Azure DevOps |
| ⚠️ | [Git Naming Standards (21r2)](https://docs.ifs.com/techdocs/21r2/047_lifecycle/030_customer_solution_development/010_working_with_git/010_git_naming_standards/) | Đặt tên branch `topic/<user-id>/M-<issue-id>-<description>` và commit message; bản cũ nhưng quy ước vẫn dùng |
| ⚠️ | [Git Workflow Examples (21r2)](https://docs.ifs.com/techdocs/21r2/047_lifecycle/030_customer_solution_development/010_working_with_git/020_git_workflow_examples/) | Minh họa Git workflow bằng các tool khác nhau |
| ⚠️ | [Environments created from a topic branch (22r2)](https://docs.ifs.com/techdocs/22r2/020_lifecycle/050_working_with_environments/010_environments_topic_branch/) | Tạo môi trường từ topic branch |

## 6. Quality gates

| Trạng thái | Tài liệu | Ghi chú |
|---|---|---|
| ✅ | [Static Code Analyzer](https://docs.ifs.com/techdocs/26r1/060_development/050_development_tools/002_developer_studio/030_reference/800_static_code_analyzer/) | Quality gate chính: Priority 1–2 = Error, **chặn generate/deploy code**; Priority 3–4 = Warning; Priority 5 = Info |
| ✅ | [Quick Guide](https://docs.ifs.com/techdocs/26r1/060_development/027_base_server_dev/001_quick_guide/) | Model Compliance Test và Static Code Analysis trên menu chuột phải của project |

---

## Thứ tự học gợi ý

1. Mục 4 — kiến trúc hệ thống (Architectural Overview, Logical Architecture)
2. Mục 1 — Developer Studio
3. Mục 2 — Project types
4. Mục 3 — Base Server
5. Mục 4 — code layers
6. Mục 6 — Quality gates
7. Mục 5 — Source control

## Lưu ý

- Link Project Setup trong file Excel chỉ phủ phần **Developer Studio** và **project types**; các phần Base Server, layered architecture, source control, quality gates cần các link bổ sung ở trên.
- Cột "Nguồn chính" ghi "Developer Studio / Quick Guide" nhưng link lại trỏ vào Project Setup; Quick Guide thực tế nằm ở `027_base_server_dev/001_quick_guide/`.
- docs.ifs.com có thể yêu cầu xác minh CAPTCHA khi mở lần đầu.
- Source control và Quality gates thường cần tài khoản IFS (Lifecycle Experience / Build Place) để thực hành; nếu chỉ học lý thuyết thì các tài liệu trên là đủ.
