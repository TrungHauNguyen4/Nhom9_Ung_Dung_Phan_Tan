# Kế Hoạch Thực Hiện Dự Án Cuối Kỳ – Nhóm 9

**Môn học:** IN4151 – Xây dựng ứng dụng phân tán (Năm học 2026–2027)  
**Miền bài toán:** Miền B – Quản lý học bạ học sinh các trường phổ thông trong tỉnh Đồng Tháp  
**Đề tài Nhóm 9:** **Phúc khảo, sửa điểm**  
**Mô hình triển khai:** **Mức 2 (cộng điểm)** – 3 máy thật (3 instance SQL Server Developer độc lập) kết nối qua **VPN**  
**Quy mô nhóm:** 4 thành viên (3 thành viên chính phụ trách 3 máy chủ/instance + 1 thành viên phụ trách ứng dụng C# và kiểm thử)

---

## 1. Tổng Quan Yêu Cầu Nghiệp Vụ & Kiến Trúc Hệ Thống

### 1.1. Yêu cầu cốt lõi của Đề tài 9
| Hạng mục | Nội dung bắt buộc |
| --- | --- |
| **Giao tác phân tán bắt buộc** | **Sửa điểm ở trạm (cụm trường), ghi nhật ký phê duyệt ở Sở GD&ĐT** |
| **Quy tắc không được vi phạm** | **Không có điểm bị sửa mà thiếu nhật ký phê duyệt** (đồng thời không có nhật ký duyệt nhưng điểm chưa sửa, không duyệt trùng 1 đơn phúc khảo 2 lần) |
| **Nguyên lý CAP áp dụng** | Khi mất kết nối tới Sở GD&ĐT, hệ thống **tạm ngừng phê duyệt sửa điểm** (chọn **Nhất quán – C** thay vì Sẵn sàng – A), nhưng các thao tác cục bộ tại trạm (xem/thêm học sinh, nộp đơn phúc khảo chờ duyệt) vẫn hoạt động bình thường |

### 1.2. Kiến trúc 3 trạm trên 3 máy chủ thật
Ba trạm đặt theo gợi ý của đề bài, mỗi trạm chạy một instance **SQL Server 2022/2025 Developer** riêng trên một máy tính thật:

| Trạm | Vai trò & Địa bàn | Mã trạm | Tên máy đề xuất | Instance SQL Server | Dữ liệu nắm giữ chính |
| --- | --- | --- | --- | --- | --- |
| **Trạm 1** | **Cụm trường Cao Lãnh kiêm Sở GD&ĐT (Trụ sở)** | `CL` | `TRAM1-CL` | `TRAM1-CL\CL` (cổng 1433) | Mảnh dữ liệu cụm Cao Lãnh + **Bảng gốc `MonHoc` (Publisher)** + **Bảng tập trung `NhatKyPheDuyet` của toàn tỉnh** |
| **Trạm 2** | **Cụm trường Sa Đéc** | `SD` | `TRAM2-SD` | `TRAM2-SD\SD` (cổng 1433) | Mảnh dữ liệu cụm Sa Đéc + Bản sao `MonHoc` (Subscriber) |
| **Trạm 3** | **Cụm trường Hồng Ngự** | `HN` | `TRAM3-HN` | `TRAM3-HN\HN` (cổng 1433) | Mảnh dữ liệu cụm Hồng Ngự + Bản sao `MonHoc` (Subscriber) |

### 1.3. Phần được dùng lại vs. Phần phải tự làm (bắt buộc ghi rõ trong báo cáo)
* **Được dùng lại từ bài mẫu `BanVePhanTan_v2`:** Cách cài SQL Server Developer, cấu trúc script cấu hình Linked Server và MSDTC, mẫu lớp kết nối (`KetNoi.cs`), cơ chế tệp cấu hình ngoài (`CauHinhTram.json`).
* **Phải tự thiết kế và xây dựng 100% theo đề tài Nhóm 9:** Lược đồ quan hệ, phương án phân mảnh (ngang nguyên thủy, ngang dẫn xuất, dọc), ràng buộc `CHECK`, thủ tục lưu trữ, giao tác phân tán `sp_PheDuyetPhucKhao_SuaDiem`, các View toàn tỉnh, giao diện C# WinForms và bộ kịch bản kiểm thử.

---

## 2. Đề Xuất Giải Pháp VPN & Cấu Hình Mạng Cho 3 Máy Thật

### 2.1. Nên chọn VPN nào?
1. **Khuyên dùng số 1: Radmin VPN** *(trùng với khuyến nghị trực tiếp trong tài liệu hướng dẫn của giảng viên)*
   * **Ưu điểm:** Miễn phí 100%, không cần đăng ký tài khoản, cài đặt trong 2 phút, tạo mạng LAN ảo **Layer-2** (dải IP `26.x.x.x`). Hỗ trợ rất ổn định cho **SQL Server TCP/IP, Windows RPC, NetBIOS và MSDTC (2-Phase Commit)** giữa các máy Windows ở xa nhau hoặc khác mạng Wi-Fi.
   * **Cách dùng:** 1 người tạo mạng riêng (ví dụ `IN4151_Nhom9` + mật khẩu) → 2 máy còn lại Join vào mạng đó.
2. **Phương án dự phòng: ZeroTier**
   * Dùng trong trường hợp Wi-Fi trường học/ký túc xá chặn Radmin VPN. ZeroTier cũng tạo mạng LAN ảo Layer-2 (cần đăng ký tài khoản miễn phí, tạo Network ID và duyệt 3 máy).
3. **Không khuyến nghị Tailscale cho bài này:** Tailscale hoạt động ở Layer-3 thuần, thường phát sinh rắc rối với Windows NetBIOS/RPC khi chạy **MSDTC 2-Phase Commit** qua nhiều máy nếu không cấu hình chuyên sâu.

### 2.2. Checklist cấu hình mạng bắt buộc trên CẢ 3 MÁY (làm trước Bài 2)
> [!IMPORTANT]
> Cả 3 máy phải hoàn thành đủ 6 bước dưới đây thì Linked Server, MSDTC và Replication qua VPN mới hoạt động ổn định.

1. **Đặt tên máy trước khi cài SQL Server:** Đổi tên máy lần lượt là `TRAM1-CL`, `TRAM2-SD`, `TRAM3-HN` (và khởi động lại).
2. **Map IP VPN với Tên máy trong file `hosts`** (`C:\Windows\System32\drivers\etc\hosts`, mở bằng Notepad quyền Administrator) trên **cả 3 máy** — *bắt buộc để MSDTC và Replication tìm thấy nhau bằng tên máy thay vì IP*:
   ```text
   26.x.x.1   TRAM1-CL
   26.x.x.2   TRAM2-SD
   26.x.x.3   TRAM3-HN
   ```
   *(Thay `26.x.x.1/2/3` bằng IP thực tế của từng máy trong Radmin VPN; sau đó `ping TRAM1-CL`, `ping TRAM2-SD`, `ping TRAM3-HN` để kiểm tra thông mạng.)*
3. **Cài SQL Server Developer** trên mỗi máy với:
   * Tick **Database Engine Services** + **SQL Server Replication**.
   * Đặt **Mixed Mode** và thống nhất **1 mật khẩu `sa` mạnh** cho nhóm (không dùng mật khẩu ví dụ `Sa@123456`).
   * Đặt **SQL Server Agent** = `Automatic` và `Running`.
4. **Bật TCP/IP + Cổng cố định 1433 + SQL Server Browser:**
   * Mở `SQLServerManager16.msc` (SQL 2022) hoặc `SQLServerManager17.msc` (SQL 2025) → *SQL Server Network Configuration* → bật **TCP/IP** → tab *IP Addresses* → mục *IPAll* đặt **TCP Port = `1433`**, xóa trống *TCP Dynamic Ports*.
   * Bật dịch vụ **SQL Server Browser** (`Automatic` → `Start`) → **Restart** dịch vụ SQL Server.
5. **Mở tường lửa Windows (chạy PowerShell quyền Administrator trên cả 3 máy, để mạng VPN ở chế độ Private):**
   ```powershell
   New-NetFirewallRule -DisplayName "SQL TCP 1433" -Direction Inbound -Protocol TCP -LocalPort 1433 -Action Allow
   New-NetFirewallRule -DisplayName "SQL Browser 1434" -Direction Inbound -Protocol UDP -LocalPort 1434 -Action Allow
   Enable-NetFirewallRule -DisplayGroup "Distributed Transaction Coordinator"
   ```
6. **Bật MSDTC trên cả 3 máy:**
   * `Win + R` → `dcomcnfg` → *Component Services* → *Computers* → *My Computer* → *Distributed Transaction Coordinator* → chuột phải **Local DTC** → *Properties* → tab **Security**:
   * Tick: **Network DTC Access**, **Allow Inbound**, **Allow Outbound**, chọn **No Authentication Required** → OK.
   * Kiểm tra trong `services.msc` dịch vụ **Distributed Transaction Coordinator** đang `Running` (`Automatic`).

---

## 3. Phân Công Công Việc Cho 4 Thành Viên

> [!NOTE]
> Theo yêu cầu đề bài: **Mỗi thành viên đều phải hiểu toàn bộ hệ thống và sẽ bị hỏi vấn đáp cá nhân khi demo** (điểm cá nhân có thể cao hơn hoặc thấp hơn điểm nhóm theo mức đóng góp). Ba thành viên chính nắm 3 máy chủ SQL Server thật; thành viên 4 nắm ứng dụng C# & kiểm thử và phối hợp chạy app kết nối vào cả 3 máy qua VPN.

| Thành viên | Vai trò & Máy phụ trách | Nhiệm vụ chính xuyên suốt 3 giai đoạn |
| --- | --- | --- |
| **Thành viên 1 (Nhóm trưởng)** | **Chủ Máy 1 – Trạm 1 (`TRAM1-CL`, Cao Lãnh kiêm Sở GD&ĐT)** | • Cài đặt & vận hành SQL Server Trạm 1 (Sở GD&ĐT).<br>• **Bài 1:** Chủ trì thiết kế lược đồ 7 bảng, phân mảnh (ngang nguyên thủy, dẫn xuất, dọc), chứng minh 3 tiêu chí, bảng cấp phát; tổng hợp báo cáo PDF Bài 1.<br>• **Bài 2:** Viết script tạo CSDL Trạm 1 + bảng `NhatKyPheDuyet` tại Sở, tạo View toàn tỉnh, viết script đối soát nhất quán `30_KiemTra_NhatQuan_SoGD.sql`, nhập dữ liệu mẫu Trạm 1.<br>• **Bài 3:** Tổng hợp báo cáo cuối kỳ (PDF), điều phối ghép nối & diễn tập demo. |
| **Thành viên 2** | **Chủ Máy 2 – Trạm 2 (`TRAM2-SD`, Sa Đéc)** | • Cài đặt & vận hành SQL Server Trạm 2 (Sa Đéc).<br>• **Bài 1:** Tham gia mô tả nghiệp vụ phúc khảo, vẽ sơ đồ trạm & mảnh dữ liệu, kiểm tra ràng buộc khóa chính/khóa ngoại.<br>• **Bài 2:** Chủ trì thiết lập **Radmin VPN**, file `hosts`, Firewall, **Linked Server** 2 chiều giữa cả 3 máy và cấu hình **MSDTC** trên cả 3 máy; viết script tạo CSDL Trạm 2 + nhập dữ liệu mẫu Trạm 2.<br>• **Bài 2–3:** Chủ trì viết thủ tục giao tác phân tán `sp_PheDuyetPhucKhao_SuaDiem` (có khóa chống tranh chấp + cờ giả lập lỗi rollback) và kiểm thử trực tiếp trên SSMS trước khi nối C#. |
| **Thành viên 3** | **Chủ Máy 3 – Trạm 3 (`TRAM3-HN`, Hồng Ngự)** | • Cài đặt & vận hành SQL Server Trạm 3 (Hồng Ngự).<br>• **Bài 1:** Viết biểu thức đại số quan hệ cho các mảnh, đặc tả ≥ 5 chức năng hệ thống.<br>• **Bài 2:** Viết script tạo CSDL Trạm 3 + nhập dữ liệu mẫu Trạm 3; **chủ trì cấu hình Transactional Replication** bảng `MonHoc` từ Trạm 1 (Sở) sang Trạm 2 & Trạm 3 (`C:\ReplData`, script `40_Replication_MonHoc_SoGD.sql`, đo độ trễ tracer token); vẽ sơ đồ đồng bộ & chụp ảnh kiểm tra Bài 2.<br>• **Bài 3:** Phụ trách kịch bản kiểm thử đồng bộ & kịch bản tắt trạm (chịu lỗi/CAP) khi demo. |
| **Thành viên 4** | **Phát triển Ứng dụng C# (.NET 8) & Kiểm thử (QA)** | • Tham gia mạng Radmin VPN chung của nhóm để kết nối app trực tiếp tới cả 3 máy chủ.<br>• **Bài 1:** Phối hợp rà soát nghiệp vụ & thiết kế wireframe các màn hình ứng dụng.<br>• **Bài 2:** Hỗ trợ tạo bộ dữ liệu mẫu chuẩn hóa (≥ 10 dòng/bảng giao dịch mỗi trạm, tiền tố mã chống trùng), kiểm thử câu truy vấn phân tán.<br>• **Bài 3:** **Chủ trì lập trình ứng dụng .NET 8 WinForms** (chạy trực tiếp bằng `dotnet run` / đóng gói `.exe` qua Antigravity IDE), dùng `CauHinhTram.json` và `SqlParameter`; lập **bảng kịch bản kiểm thử** (đồng bộ, rollback, tranh chấp đồng thời, mất trạm); làm slide & kịch bản demo. |

---

## 4. Chi Tiết Thực Hiện Từng Giai Đoạn

### Giai Đoạn 1 – Bài 1: Xác Định Bài Toán Và Phân Mảnh Dữ Liệu
* **Hạn nộp dự kiến:** **23:00 thứ Tư 23/12/2026**
* **Thư mục làm việc:** `Bai1_PhanTich/`
* **Sản phẩm nộp:** Báo cáo phân tích (**PDF**) + Sơ đồ trạm và mảnh dữ liệu.

#### Nội dung kỹ thuật cần hoàn thành:
1. **Mô tả nghiệp vụ & ≥ 5 chức năng hệ thống:**
   * *Nghiệp vụ nền (Miền B):* Quản lý hồ sơ học sinh, môn học, bảng điểm học bạ của các trường THPT theo 3 cụm khu vực (Cao Lãnh, Sa Đéc, Hồng Ngự) trực thuộc Sở GD&ĐT Đồng Tháp.
   * *Nghiệp vụ riêng (Đề tài 9):* Học sinh nộp đơn phúc khảo bài thi/điểm môn học tại cụm trường của mình → Hội đồng chấm lại và đề xuất điểm mới → Chuyên viên/Lãnh đạo phê duyệt sửa điểm → Hệ thống đồng thời cập nhật điểm tại bảng điểm ở cụm trường và ghi nhận bất biến vào `NhatKyPheDuyet` tại Sở GD&ĐT.
   * *Tối thiểu 6 chức năng:*
     1. Đăng nhập & chọn trạm làm việc (Cao Lãnh/Sở, Sa Đéc, Hồng Ngự).
     2. Quản lý hồ sơ học sinh & xem bảng điểm cục bộ tại trạm.
     3. Quản lý danh mục môn học tại Sở và đồng bộ tự động xuống các trạm.
     4. Tiếp nhận & tra cứu đơn phúc khảo tại trạm.
     5. **Phê duyệt phúc khảo & sửa điểm (giao tác phân tán 2 pha giữa Trạm và Sở).**
     6. Tra cứu, thống kê tình hình phúc khảo & đối soát nhật ký sửa điểm toàn tỉnh.

2. **Lược đồ quan hệ toàn cục (7 bảng – vượt mức tối thiểu 6 bảng, đủ PK/FK):**
   * `TruongHoc(MaTruong PK, TenTruong, DiaChi, MaTram)`
   * `MonHoc(MaMon PK, TenMon, HeSo)`
   * `CanBo(MaCB PK, HoTen, ChucVu, MaTram)`
   * `HocSinh(MaHS PK, HoTen, NgaySinh, GioiTinh, MaTruong FK, CCCD, SoDienThoaiPH, DiaChi, MaTram)`
   * `BangDiem(MaDiem PK, MaHS FK, MaMon FK, NamHoc, HocKy, DiemSo, TrangThai, MaTram)`
   * `DonPhucKhao(MaDon PK, MaDiem FK, MaHS FK, MaCBTiepNhan FK, LoaiYeuCau, DiemCu, DiemDeNghi, LyDo, NgayNop, TrangThai, MaTram)` — bao gồm cả `PhucKhao` và `SuaDiemNhapSai`, trạng thái `ChoDuyet` / `DaDuyet` / `GiuNguyen` / `TuChoi`
   * `NhatKyPheDuyet(MaNK PK, MaDon UNIQUE, MaDiem, MaTram, DiemCu, DiemMoi, NguoiPheDuyet, NgayPheDuyet, GhiChu)`

3. **Phương án phân mảnh (đáp ứng đủ cả 3 loại đề bài yêu cầu):**
   * **Phân mảnh ngang nguyên thủy:**
     * `TruongHoc`, `CanBo`, `HocSinh` phân mảnh theo `MaTram ∈ {'CL', 'SD', 'HN'}`:
       * $HocSinh_{CL} = \sigma_{MaTram='CL'}(HocSinh)$, tương tự $HocSinh_{SD}$, $HocSinh_{HN}$.
   * **Phân mảnh dọc (trên bảng `HocSinh` tại mỗi trạm):**
     * Tách thông tin học vụ (truy cập thường xuyên) và thông tin liên hệ/nhạy cảm (ít truy cập hơn), giữ chung khóa chính `MaHS` và `MaTram`:
       * $HocSinh\_HocVu = \pi_{MaHS, HoTen, NgaySinh, GioiTinh, MaTruong, MaTram}(HocSinh)$
       * $HocSinh\_LienHe = \pi_{MaHS, CCCD, SoDienThoaiPH, DiaChi, MaTram}(HocSinh)$
   * **Phân mảnh ngang dẫn xuất:**
     * `BangDiem` phân mảnh dẫn xuất theo `HocSinh`: $BangDiem_i = BangDiem \ltimes HocSinh_i$.
     * `DonPhucKhao` phân mảnh dẫn xuất theo `BangDiem`: $DonPhucKhao_i = DonPhucKhao \ltimes BangDiem_i$.
   * **Nhân bản & Đặt tập trung:**
     * `MonHoc`: **Nhân bản toàn phần** từ Sở (`CL`) xuống `SD` và `HN` (dữ liệu danh mục ít thay đổi, mọi trạm đều cần đọc nhanh để nhập/xem điểm).
     * `NhatKyPheDuyet`: **Đặt tập trung duy nhất tại Sở GD&ĐT (`CL`)** để làm nguồn sự thật duy nhất (Single Source of Truth) chống sửa điểm chui và chống duyệt trùng đơn (`UNIQUE(MaDon)`).

4. **Chứng minh 3 tiêu chí phân mảnh đúng:**
   * *Đầy đủ (Completeness):* Mọi `MaTram` chỉ thuộc tập `{'CL', 'SD', 'HN'}` (ràng buộc `CHECK`), mọi thuộc tính của `HocSinh` đều xuất hiện trong `HocSinh_HocVu` hoặc `HocSinh_LienHe`.
   * *Tái tạo được (Reconstruction):*
     * Với phân mảnh dọc: $HocSinh_i = HocSinh\_HocVu_i \bowtie_{MaHS} HocSinh\_LienHe_i$.
     * Với phân mảnh ngang: $HocSinh = HocSinh_{CL} \cup HocSinh_{SD} \cup HocSinh_{HN}$ (tương tự `BangDiem`, `DonPhucKhao`).
   * *Tách biệt (Disjointness):* Các mảnh ngang rời nhau đôi một ($MaTram = 'CL' \cap MaTram = 'SD' = \emptyset$); mảnh dọc chỉ trùng duy nhất khóa chính `MaHS` (và `MaTram`).

5. **Quy ước tiền tố khóa chính (chống trùng mã giữa 3 trạm):**
   * Học sinh: `CLHS0001`, `SDHS0001`, `HNHS0001`
   * Bảng điểm: `CLBD0001`, `SDBD0001`, `HNBD0001`
   * Đơn phúc khảo: `CLPK0001`, `SDPK0001`, `HNPK0001`
   * Nhật ký phê duyệt (tại Sở): `NK000001` (hoặc `IDENTITY`)

---

### Giai Đoạn 2 – Bài 2: Thiết Kế Mô Hình Vật Lý Và Đồng Bộ
* **Hạn nộp dự kiến:** **23:00 thứ Hai 28/12/2026**
* **Thư mục làm việc:** `Bai2_SQL/` (chia theo 3 thư mục trạm)
* **Sản phẩm nộp:** Bộ script SQL theo từng trạm có đánh số thứ tự chạy + Sơ đồ đồng bộ + Ảnh chụp kết quả kiểm tra.

#### Thứ tự chạy bộ script SQL (mỗi máy chạy đúng phần của mình):
| Thứ tự | Tên file dự kiến | Máy / Instance chạy | Nội dung chính | Người phụ trách |
| --- | --- | --- | --- | --- |
| 1 | `11_Buoc1_CL_TaoCSDL.sql` | `TRAM1-CL\CL` | Tạo CSDL `QLHocBa`, tạo các mảnh Trạm 1 (`CHECK MaTram='CL'`), bảng `MonHoc` (gốc), bảng `NhatKyPheDuyet` (có `UNIQUE(MaDon)`), thủ tục cục bộ ghi nhật ký tại Sở `sp_SoGD_GhiNhatKy`, nhập ≥ 10 dòng dữ liệu mẫu mỗi bảng giao dịch | Thành viên 1 |
| 2 | `12_Buoc1_SD_TaoCSDL.sql` | `TRAM2-SD\SD` | Tạo CSDL `QLHocBa`, tạo các mảnh Trạm 2 (`CHECK MaTram='SD'`), bảng `MonHoc` (bản sao), nhập ≥ 10 dòng dữ liệu mẫu mỗi bảng giao dịch | Thành viên 2 |
| 3 | `13_Buoc1_HN_TaoCSDL.sql` | `TRAM3-HN\HN` | Tạo CSDL `QLHocBa`, tạo các mảnh Trạm 3 (`CHECK MaTram='HN'`), bảng `MonHoc` (bản sao), nhập ≥ 10 dòng dữ liệu mẫu mỗi bảng giao dịch | Thành viên 3 |
| 4 | `21_Buoc2_CL_LinkedServer_ThuTuc.sql` | `TRAM1-CL\CL` | Tạo Linked Server `LINK_SD`, `LINK_HN` (bật `rpc out`), View toàn tỉnh (`v_HocSinh_ToanTinh`, `v_DonPhucKhao_ToanTinh`, `v_BangDiem_ToanTinh`), thủ tục `sp_PheDuyetPhucKhao_SuaDiem` tại Trạm 1 | Thành viên 1 + 2 |
| 5 | `22_Buoc2_SD_LinkedServer_ThuTuc.sql` | `TRAM2-SD\SD` | Tạo Linked Server `LINK_CL`, `LINK_HN`, thủ tục giao tác phân tán `sp_PheDuyetPhucKhao_SuaDiem` (cập nhật cục bộ tại Sa Đéc + gọi `LINK_CL` ghi `NhatKyPheDuyet` ở Sở trong `BEGIN DISTRIBUTED TRANSACTION`) | Thành viên 2 |
| 6 | `23_Buoc2_HN_LinkedServer_ThuTuc.sql` | `TRAM3-HN\HN` | Tạo Linked Server `LINK_CL`, `LINK_SD`, thủ tục giao tác phân tán `sp_PheDuyetPhucKhao_SuaDiem` tương tự Trạm 2 | Thành viên 3 + 2 |
| 7 | `30_KiemTra_NhatQuan_SoGD.sql` | `TRAM1-CL\CL` | Đối soát tất cả đơn `DaDuyet` từ cả 3 trạm với bảng `NhatKyPheDuyet` tại Sở → báo `"KHOP"` hoặc `"LECH"` | Thành viên 1 |
| 8 | `40_Replication_MonHoc_SoGD.sql` | `TRAM1-CL\CL` | Cấu hình Transactional Replication cho bảng `MonHoc` từ `TRAM1-CL\CL` đẩy sang `TRAM2-SD\SD` và `TRAM3-HN\HN` + lệnh kiểm thử thêm môn học & tracer token | Thành viên 3 |

#### Logic chuẩn của giao tác phân tán `sp_PheDuyetPhucKhao_SuaDiem`:
1. `SET XACT_ABORT ON; SET NOCOUNT ON;`
2. `BEGIN DISTRIBUTED TRANSACTION;`
3. Đọc và **khóa dòng** trên `DonPhucKhao` (`WITH (UPDLOCK, HOLDLOCK)`) tại trạm hiện tại:
   * Nếu không tồn tại đơn hoặc `TrangThai <> N'ChoDuyet'` → `ROLLBACK; RAISERROR(N'Đơn phúc khảo đã được xử lý hoặc không tồn tại!', 16, 1); RETURN;`
4. Kiểm tra điểm mới hợp lệ (`0 <= @DiemMoi <= 10`).
5. `UPDATE BangDiem SET DiemSo = @DiemMoi, TrangThai = N'DaSuaDiem' WHERE MaDiem = @MaDiem;`
6. `UPDATE DonPhucKhao SET TrangThai = N'DaDuyet' WHERE MaDon = @MaDon;`
7. Gọi sang Sở GD&ĐT (`EXEC LINK_CL.QLHocBa.dbo.sp_SoGD_GhiNhatKy ...`, hoặc gọi cục bộ nếu đang ở Trạm 1) để chèn dòng vào `NhatKyPheDuyet` (có `UNIQUE(MaDon)` làm chốt chặn thứ 2 chống duyệt trùng).
8. Nếu `@GiaLapLoi = 1` → chủ động ném lỗi `RAISERROR(N'Giả lập sự cố giữa chừng để kiểm tra Rollback 2PC!', 16, 1);`
9. `COMMIT TRANSACTION;` (trong `BEGIN CATCH`: `IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION; THROW;`).

#### Tiêu chí nghiệm thu Bài 2:
* [ ] Chạy `OPENQUERY` kiểm tra kết nối 2 chiều giữa cả 3 máy qua Radmin VPN thành công.
* [ ] Chạy thử `INSERT` sai `MaTram` bị ràng buộc `CHECK` chặn.
* [ ] Thêm 1 môn học mới ở `TRAM1-CL` → tự đồng bộ sang `TRAM2-SD` và `TRAM3-HN` sau vài giây.
* [ ] Chạy thử `sp_PheDuyetPhucKhao_SuaDiem` trên SSMS ở Máy 2 (`Sa Đéc`): thành công khi `@GiaLapLoi = 0`, rollback sạch cả 2 máy khi `@GiaLapLoi = 1`; file `30_KiemTra_NhatQuan_SoGD.sql` báo `"KHOP"`.

---

### Giai Đoạn 3 – Bài 3: Xây Dựng Ứng Dụng Phân Tán, Kiểm Thử & Demo
* **Hạn nộp dự kiến:** **Demo thứ Năm 31/12/2026** · **Báo cáo cuối kỳ (PDF) trước 07/01/2027**
* **Thư mục làm việc:** `Bai3_App/` và `BaoCao_Demo/`
* **Môi trường phát triển:** Dùng **.NET 8 WinForms** chạy trực tiếp qua Antigravity IDE (`dotnet build` / `dotnet run` / `dotnet publish`), không bắt buộc Visual Studio.

#### 1. Cấu trúc ứng dụng C# (`Bai3_App/`)
* `CauHinhTram.json`: Lưu chuỗi kết nối của 3 máy (`TRAM1-CL\CL`, `TRAM2-SD\SD`, `TRAM3-HN\HN`) dùng tài khoản `sa` (hoặc tài khoản SQL riêng của nhóm), `Connect Timeout=5;TrustServerCertificate=True`. Không hardcode chuỗi kết nối trong mã nguồn.
* Toàn bộ câu lệnh SQL dùng **`SqlParameter`** (tuyệt đối không nối chuỗi).
* Giao diện gồm **Form Đăng nhập** (chọn 1 trong 3 trạm) và **Form Chính 5 Tab**:
  1. **Tab 1 – Hồ sơ & Điểm tại trạm:** CRUD học sinh (tự ghép 2 mảnh dọc `HocSinh_HocVu` và `HocSinh_LienHe`), xem bảng điểm cục bộ, mã tự sinh kèm tiền tố trạm.
  2. **Tab 2 – Tra cứu & Thống kê toàn tỉnh:** Tìm học sinh / thống kê số lượng đơn phúc khảo theo 3 trạm (ứng dụng truy vấn song song 3 trạm, tổng hợp tại trạm, bắt lỗi riêng từng trạm để chịu lỗi khi 1 trạm tắt).
  3. **Tab 3 – Phúc khảo & Phê duyệt sửa điểm:** Lập đơn phúc khảo tại trạm; danh sách đơn `ChoDuyet`; nút **Phê duyệt & Sửa điểm** (gọi `sp_PheDuyetPhucKhao_SuaDiem`) kèm checkbox **"Giả lập lỗi giữa chừng (Test Rollback)"**.
  4. **Tab 4 – Nhật ký Sở & Đối soát:** Đọc `NhatKyPheDuyet` từ Sở (`TRAM1-CL`) và chạy nút **Đối soát nhất quán toàn tỉnh** (kiểm tra quy tắc không có điểm sửa thiếu nhật ký).
  5. **Tab 5 – Trạng thái 3 trạm:** Kiểm tra ping/kết nối thực tế tới 3 máy chủ qua VPN + tùy chọn giả lập mất kết nối.

#### 2. Bộ 4 kịch bản kiểm thử bắt buộc khi Demo (31/12/2026)
| Kịch bản | Cách thực hiện trực tiếp trên 3 máy thật qua VPN | Kết quả kỳ vọng (Chứng minh lý thuyết) |
| --- | --- | --- |
| **KB1 – Đồng bộ (Replication)** | Trên Máy 1 (Sở), thêm môn học mới (ví dụ `TIN_NC` – Tin học nâng cao). Đợi 5–10 giây, mở app ở Máy 2 (Sa Đéc) & Máy 3 (Hồng Ngự) tải lại danh sách môn | Cả 3 máy đều thấy môn học mới (**Nhất quán cuối cùng – Transactional Replication**) |
| **KB2 – Giao tác phân tán & Rollback** | Trên Máy 2 (Sa Đéc):<br>1. Duyệt đơn `SDPK0001` bình thường → thành công.<br>2. Tick **Giả lập lỗi giữa chừng**, duyệt đơn `SDPK0002` → báo lỗi | Lần 1: Điểm ở Sa Đéc đổi + Sở có dòng nhật ký.<br>Lần 2: Điểm ở Sa Đéc **không đổi**, đơn vẫn `ChoDuyet`, Sở **không có** dòng nhật ký (**2PC Rollback**). Tab 4 đối soát báo **KHỚP 100%** |
| **KB3 – Thao tác đồng thời (Concurrency)** | Mở 2 cửa sổ ứng dụng cùng đăng nhập Trạm 2 (hoặc Máy 2 & Máy 4 cùng trỏ vào Trạm 2), cùng chọn đơn `SDPK0003` và bấm **Phê duyệt** liên tiếp | Chỉ **1 yêu cầu thành công**, yêu cầu còn lại bị từ chối (*"Đơn đã được xử lý"*). Không sinh 2 nhật ký, không ghi đè sai điểm |
| **KB4 – Mất 1 trạm & Mất Sở (CAP)** | 1. Tắt dịch vụ SQL Server trên Máy 3 (Hồng Ngự) → ở Máy 2 chạy Tra cứu toàn tỉnh và Duyệt phúc khảo.<br>2. Bật lại Máy 3, sau đó tắt SQL Server Máy 1 (Sở) → ở Máy 2 thử Duyệt phúc khảo và thử thêm học sinh mới | 1. Tắt Máy 3: Máy 1 & 2 vẫn tra cứu (ghi log Máy 3 lỗi) và vẫn duyệt phúc khảo bình thường (**Chịu lỗi cục bộ**).<br>2. Tắt Sở: Máy 2 **không duyệt sửa điểm được** (bảo vệ quy tắc bất biến – chọn **C**), nhưng vẫn thêm/xem học sinh tại chỗ được |

---

## 5. Lịch Trình Gợi Ý Từ 22/12/2026 Đến 07/01/2027

| Thời gian | Mốc công việc | Trạng thái / Đầu ra |
| --- | --- | --- |
| **22/12 – 23/12/2026** | Hoàn thành **Bài 1** (phân tích, lược đồ 7 bảng, phân mảnh ngang + dẫn xuất + dọc, chứng minh 3 tiêu chí, sơ đồ) | Nộp PDF Bài 1 trước **23:00 ngày 23/12** |
| **24/12 – 25/12/2026** | Cả 3 máy cài Radmin VPN, cấu hình `hosts`, cài SQL Server Developer (`CL`, `SD`, `HN`), bật TCP/IP 1433, Firewall, MSDTC | Thông mạng & `ping` + kết nối SSMS chéo 3 máy |
| **26/12 – 28/12/2026** | Hoàn thành **Bài 2**: chạy bộ script `11..13`, `21..23`, `30`, `40`; kiểm thử Replication và `sp_PheDuyetPhucKhao_SuaDiem` trên SSMS | Nộp Script SQL + Sơ đồ + Ảnh kiểm tra trước **23:00 ngày 28/12** |
| **29/12 – 30/12/2026** | Hoàn thành **Bài 3**: code & ghép nối app .NET 8 WinForms với 3 máy qua VPN, đóng gói `.exe`, chạy thử đủ 4 kịch bản demo & ôn vấn đáp cả 4 thành viên | Sẵn sàng demo Mức 2 (3 máy thật qua VPN) |
| **31/12/2026** | **Demo trực tiếp trước giảng viên** | Bảo vệ thành công + hỏi đáp cá nhân |
| **01/01 – 06/01/2027** | Hoàn thiện **Báo cáo cuối kỳ (PDF)** (ghi rõ phần dùng lại vs tự làm, ảnh chụp kết quả 4 kịch bản) | Nộp trước **07/01/2027** |
