# LAB 5 - HÀM BĂM – CHỨNG CHỈ SỐ – BCRYPT

- **Họ và tên:** Vũ Bá Lực
- **MSSV:** 1150080104
- **Lớp:** 11-ĐH-THMT
- **Học phần:** An toàn và Bảo mật thông tin

---

## 1. Cấu trúc thư mục

- `pom.xml`: Cấu hình Maven (JDK 17, Oracle JDBC `ojdbc11`, BouncyCastle `bcprov-jdk18on` & `bcpkix-jdk18on`, `jbcrypt`, lớp chính `week_05.frm_Menu`).
- `03_ORACLE/`:
  - `01_Tao_User_Oracle.sql`: Tạo tài khoản `lab5_user` trong Oracle PDB `FREEPDB1`.
  - `02_Tao_Bang_Oracle.sql`: Tạo 3 bảng `HashHistory`, `PasswordUsers` và `CertificateHistory` trong schema `lab5_user`.
  - `03_Kiem_Tra_Oracle.sql`: Kiểm tra dữ liệu đã lưu trong cả 3 bảng.
- `src/main/java/week_05/`:
  - Dùng chung & CSDL: `HashUtil.java`, `FileTextIO.java`, `DbConfig.java`, `HistoryDao.java`, `UserDao.java`.
  - Thuật toán & Chứng chỉ: `MD5Util.java` (Bài 5.1), `SHAUtil.java` (Bài 5.2), `FileHashUtil.java` (Bài 5.3), `SSLUtil.java` (Bài 5.4), `BCryptUtil.java` (Bài 5.5).
  - Giao diện Swing: `frm_Menu.java`, `frm_KetNoiSQL.java`, `frm_LichSu.java`, `frm_MD5.java`, `frm_SHA.java`, `frm_FileHash.java`, `frm_SSL.java`, `frm_BCrypt.java`.

---

## 2. Yêu cầu môi trường

- **JDK 17** trở lên
- **Apache NetBeans** (bản 20 trở lên)
- **Oracle Database** (đang chạy PDB `FREEPDB1`, cổng `1521`) + SQL Developer hoặc SQL*Plus

---

## 3. Hướng dẫn chuẩn bị cơ sở dữ liệu Oracle

1. Mở SQL Developer (hoặc SQL*Plus), kết nối vào PDB `FREEPDB1` bằng tài khoản quản trị (`SYS` / `SYSTEM`).
2. Mở và chạy script `03_ORACLE/01_Tao_User_Oracle.sql` (bấm **F5 - Run Script**) để tạo user `lab5_user` với mật khẩu `LabUser@2026`.
3. Tạo kết nối mới bằng tài khoản `lab5_user` (Hostname: `127.0.0.1`, Port: `1521`, Service Name: `FREEPDB1`, Password: `LabUser@2026`).
4. Mở và chạy script `03_ORACLE/02_Tao_Bang_Oracle.sql` (bấm **F5**) để tạo 3 bảng `HashHistory`, `PasswordUsers` và `CertificateHistory`.

---

## 4. Hướng dẫn chạy chương trình Java (NetBeans)

1. Mở NetBeans → **File → Open Project...** → chọn thư mục `LAB5_HamBam`.
2. Nhấp phải tên project → **Clean and Build (`Shift + F11`)** để Maven tải các thư viện (`ojdbc11`, `bcprov-jdk18on`, `bcpkix-jdk18on`, `jbcrypt`) rồi biên dịch.
3. Nhấp phải tên project → **Run (`F6`)** để mở cửa sổ chính `frm_Menu`.
4. Trên `frm_Menu`:
   - Bấm **Kết nối Oracle** → nhập Password `LabUser@2026` → **Test Connection** (thông báo thành công là có thể lưu lịch sử và dùng BCrypt Register/Login).
   - **5.1 MD5**: Băm `abc` (`900150983cd24fb0d6963f7d28e17f72`), thử hiệu ứng tuyết lở với `abd` và chuỗi rỗng.
   - **5.2 SHA**: Băm `abc` bằng `SHA-1`, `SHA-256`, `SHA-512`.
   - **5.3 File Hash**: Chọn tệp (ví dụ `hopdong.txt`), bấm **File Hash** → **Save Hash** (tạo `.sha256`) → **Verify Hash** (`MATCH`), sửa tệp rồi bấm **Verify Hash** (`MISMATCH`).
   - **5.4 Chứng chỉ X.509**: Nhập thông tin chủ thể → **Generate Certificate** → **Save Certificate** để lưu chứng chỉ PEM.
   - **5.5 BCrypt**: Băm mật khẩu (tối thiểu 8 ký tự), **Verify Password**, **Register SQL** và **Login SQL**.
   - Bấm **Xem lịch sử băm** (hoặc chạy `03_ORACLE/03_Kiem_Tra_Oracle.sql`) để kiểm tra dữ liệu lưu trong Oracle.
