# Lab01: Kiểm thử đơn vị với JUnit

- **Họ tên:** Trương Kiến Phi
- **MSSV:** 1250080141
- **Lớp:** 12_ĐH_CNPM2

## 1. Môi trường

| Thành phần | Phiên bản |
|---|---|
| Hệ điều hành | Windows 11 |
| JDK | 21.0.12.1 (`maven.compiler.release` = 21) |
| IDE | NetBeans |
| Build tool | Maven |
| JUnit | 6.1.1 (Jupiter) |
| Maven Surefire Plugin | 3.5.3 |

## 2. Cấu trúc thư mục

```
Lab01/
├── Lab01_Junit/        # Bài 1-3
├── Lab01_ThucHanh/     # TH1-TH3
├── Lab01_JUnit_Lab01_ThucHanh_MinhChung.docx
└── README.md
```

## 3. Nội dung đã thực hiện

| Bài | Nội dung | File test |
|---|---|---|
| Bài 1 | Tạo project Maven, thêm thư viện JUnit | `pom.xml` |
| Bài 2 | Viết test đầu tiên, chạy trường hợp đúng và sai | `TestJUnit.java` |
| Bài 3 | Kiểm thử `App.isEvenNumber` với nhiều dữ liệu | `AppTest.java` |
| TH1 | Kiểm thử lớp `MayTinh` bằng `@Test` | `MayTinhTest.java` |
| TH2 | Kiểm thử phép cộng bằng `@CsvSource` | `MayTinhCsvTest.java` |
| TH3 | Kiểm thử lớp `ChuoiTienIch` | `ChuoiTienIchTest.java` |

## 4. Kết quả

| Project | Lớp test | Số test | Fail | Error |
|---|---|---|---|---|
| Lab01_Junit | `TestJUnit` | 1 | 0 | 0 |
| Lab01_Junit | `AppTest` | 2 | 0 | 0 |
| Lab01_ThucHanh | `MayTinhTest` | 4 | 0 | 0 |
| Lab01_ThucHanh | `MayTinhCsvTest` | 5 | 0 | 0 |
| Lab01_ThucHanh | `ChuoiTienIchTest` | 9 | 0 | 0 |
| **Tổng** | | **21** | **0** | **0** |

Ảnh minh chứng nằm trong file `.docx`.

## 5. Lỗi gặp phải và cách khắc phục

### 5.1. Test sai ở Bài 2 (cố ý)
- **Lỗi:** `expected: <Junit is working not fine> but was: <Junit is working fine>`
- **Nguyên nhân:** chuỗi mong đợi khác chuỗi thực tế.
- **Khắc phục:** sửa chuỗi mong đợi thành `Junit is working fine`.

### 5.2. Test fail khi dữ liệu là số lẻ (Bài 3)
- **Lỗi:** `expected: <true> but was: <false>` với đầu vào `3`.
- **Nguyên nhân:** test dùng `assertTrue`, trong khi 3 là số lẻ. Hàm `isEvenNumber` trả về đúng.
- **Khắc phục:** chỉ đưa số chẵn vào test này. Số lẻ cần kiểm tra bằng `assertFalse`.

### 5.3. Cảnh báo của Surefire trong file `.dumpstream`
- **Cảnh báo:** `Boot Manifest-JAR contains absolute paths in classpath`, kèm `'other' has different root`.
- **Nguyên nhân có thể:** project và thư viện Maven nằm ở hai ổ đĩa khác nhau.
- **Ảnh hưởng:** các test vẫn pass.
- **Cách xử lý (chưa áp dụng):** thêm `-Djdk.net.URLClassPath.disableClassPathURLCheck=true` vào `argLine` trong `pom.xml`.

## 6. Hướng dẫn chạy lại

**Yêu cầu:** JDK 21, Maven 3.9 trở lên (hoặc NetBeans có sẵn Maven), có mạng ở lần chạy đầu để tải thư viện.

### Cách 1: Dòng lệnh

```bash
git clone https://github.com/CuBin22/Lab_KiemThuPhanMem.git
cd Lab_KiemThuPhanMem/Lab01/Lab01_Junit
mvn clean test

cd ../Lab01_ThucHanh
mvn clean test
```

### Cách 2: NetBeans
1. **File → Open Project**, chọn `Lab01_Junit` hoặc `Lab01_ThucHanh`.
2. Chuột phải vào project, chọn **Test**.

**Kết quả mong đợi:** `BUILD SUCCESS`, với 3 test ở `Lab01_Junit` và 18 test ở `Lab01_ThucHanh`.
