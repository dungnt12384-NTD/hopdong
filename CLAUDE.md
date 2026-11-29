# Quản lý Hợp đồng & Nhà thầu — ghi chú cho Claude

> Repo này **công khai** (GitHub Pages). Không bao giờ ghi vào đây mật khẩu, khóa bí mật, client secret hay dữ liệu hợp đồng thật.

## Đây là gì
Web app cá nhân, **một file `index.html`** (HTML + CSS + JS thuần, không build), do vợ của chủ repo dùng để quản lý hợp đồng, nhà thầu, thanh toán.
- Chạy trên GitHub Pages: `https://hopdong.dungsi.io.vn/` (nhánh `main`, tự cập nhật 1–2 phút sau khi push). Tên miền khai bằng file `CNAME` ở gốc repo (không xóa; `quay-lai.ps1` hoàn tác commit thêm file này sẽ mất tên miền) và bản ghi CNAME ở Cloudflare (DNS only). Địa chỉ `dungnt12384-ntd.github.io/hopdong/` tự chuyển sang địa chỉ này (từ 29/11/2026).
- Dùng trên máy tính (Chrome/Edge) và điện thoại (cài PWA: `manifest.webmanifest`, `sw.js`, `icon-*.png`).
- `huong-dan-quy-trinh.html`: tài liệu hướng dẫn quy trình cho người dùng (tiếng Việt).

## Dữ liệu nằm ở đâu
- Không có máy chủ. Trình duyệt gọi thẳng Google Drive API bằng Google Identity Services (quyền `drive.file`, chỉ thấy file do chính app tạo).
- Dữ liệu ở thư mục **`QuanLyHopDong`** (gốc My Drive của tài khoản đăng nhập): `du-lieu-hop-dong.json` + thư mục `SaoLuu/` (sao lưu tự động theo lịch trong Cài đặt).
- File được **mã hóa AES-GCM 256** (khóa PBKDF2-SHA256; file mới 600000 vòng, file cũ 310000 vòng vẫn đọc được theo trường `kdf`) bằng mật khẩu người dùng đặt; quên mật khẩu = mất dữ liệu. Tuyệt đối không phá định dạng `{enc:'aes-gcm-v1',kdf,salt,iv,data}`.
- Mỗi thay đổi gọi `save()` → `syncNow()` ghi ngay lên Drive; đồng bộ lại mỗi ~20 giây và khi trang lấy lại focus.
- Khi chạy ở `localhost`/`127.0.0.1`, app tự dùng thư mục **`QuanLyHopDong-Test`** (xem `GCFG.folder`) để không đụng dữ liệu thật.
- Phiên Google giữ trong `sessionStorage` (`hd_tok`, tối đa 1 giờ) để F5 không phải đăng nhập lại; khóa mã hóa có thể "Ghi nhớ" trong IndexedDB (khóa không xuất được).
- Client ID OAuth nằm trong `GCFG` (công khai theo thiết kế). **Không dùng client secret.** Các origin được phép: `https://hopdong.dungsi.io.vn`, `https://dungnt12384-ntd.github.io` và `http://localhost:8765`. Ứng dụng Google ở chế độ Testing, chỉ tài khoản trong danh sách Test users đăng nhập được.

## Cấu trúc code chính trong `index.html`
- Trạng thái `S` gồm `vendors, contracts, payments, log, settings, tomb`; gộp theo từng bản ghi (`mergeData`, `stamp`, `snap`, `canon`).
- Lớp `GDir`/`GFile` giả lập giao diện File System Access API bằng Drive REST, nên phần còn lại (`syncNow`, `bkWrite`, …) dùng như thư mục thường.
- Khối đăng nhập/mã hóa: `GD` (Google), `CR` (crypto), `gStart/gAfterAuth/gUnlock/gFinish/lockApp/gSignOut`, `encText/decText`.
- Có CSP trong thẻ `<meta>` ở đầu file; thêm nguồn ngoài thì phải cập nhật CSP.
- Tự khóa sau 15 phút không thao tác (trừ máy đã chọn "Ghi nhớ").

## Cách chạy thử (không bắt buộc — dùng khi cần thử kỹ)
Chạy trong thư mục repo, rồi mở `http://localhost:8765`:
- Windows: `powershell -ExecutionPolicy Bypass -File chay-thu.ps1` (dừng bằng Ctrl+C hoặc đóng cửa sổ)
- Mac: `python3 -m http.server 8765 --bind 127.0.0.1`

Phải chạy lệnh **trong thư mục repo**, nếu không server sẽ phục vụ nhầm thư mục khác. Sau khi sửa, nhấn Ctrl+Shift+R để tránh bản cache cũ. Không có Node, không có bộ test tự động: kiểm tra bằng trình duyệt và xem Console có lỗi không.

## Quy trình làm việc
1. Pull trước khi sửa (mỗi máy có một bản clone riêng: máy bàn `D:\github\hopdong`, MacBook `~/Documents/GitHub/hopdong`; **không** đặt repo trong Google Drive/OneDrive).
2. **Sửa xong là đẩy thẳng lên bản thật** (quyết định của chủ repo ngày 21/11/2026): backup → sửa → Claude tự kiểm tra nhanh (tải trang, Console không lỗi, chạy thử hàm vừa sửa trên localhost nếu được) → commit + push lên `main` luôn, **không cần chờ chủ repo test trên localhost và không cần hỏi trước khi push**. Sau khi push: chờ GitHub Pages cập nhật, kiểm tra web thật tải được bản mới, rồi báo lại commit nào vừa lên.
3. **Rollback khi bản mới lỗi**: chạy trong Terminal `powershell -ExecutionPolicy Bypass -File .\quay-lai.ps1` (hoàn tác commit mới nhất bằng `git revert` rồi push — lịch sử giữ nguyên, có thể làm lại); hoàn tác commit cụ thể: thêm `-Commit <mã>`. Ngoài ra còn zip ở `G:\My Drive\github-backup\hopdong\` (Google Drive của chủ repo). Không `push --force`, không xóa nhánh. Thay đổi dữ liệu thật (sửa hợp đồng trong app) vẫn chỉ làm khi chủ repo yêu cầu.
4. **Bản git chính thức duy nhất trên máy bàn công ty: `D:\github\hopdong`.** Mọi sửa đổi/commit/push làm ở đây. Không dùng `.git` trong Google Drive. Thư mục `G:\My Drive\QuanLyHopDong` cũ đã xóa (25/11/2026); tài liệu hợp đồng thật (scan, CV) nằm ở **`tai_lieu\`** trong repo — thư mục này **bị `.gitignore` chặn, tuyệt đối không được push** (repo công khai). Trước khi `sync-git`, nếu thấy `tai_lieu` xuất hiện trong `git status` thì DỪNG. Đồng bộ với MacBook (push lên/pull xuống) chỉ khi chủ repo nói.
5. Windows: git của GitHub Desktop nằm ở `%LOCALAPPDATA%\GitHubDesktop\app-*\resources\app\git\cmd\git.exe` (git chưa có trong PATH).

## Quy ước
- Giao tiếp và giao diện bằng **tiếng Việt**. Giữ nguyên phong cách code gọn, một file.
- Không đưa vào repo: `client_secret*`, `*.key`, `*.pem`, `.env`, `du-lieu-hop-dong*.json`, `SaoLuu/` (đã có trong `.gitignore`).
- Không thay đổi định dạng dữ liệu hay mã hóa theo cách làm hỏng khả năng đọc dữ liệu hiện có; nếu cần đổi, phải có đường nâng cấp và sao lưu trước.
- **MỌI lệnh shell phải chạy trong cửa sổ Terminal của app** (`run_in_terminal`) để chủ repo nhìn thấy và kiểm soát: git (kể cả `status`, `log`, `stash`), xóa/di chuyển file, chạy script, test. **CẤM tự chạy ngầm bất kỳ lệnh nào bằng công cụ Bash/PowerShell, không có ngoại lệ** (kể cả lệnh "ngắn" hay chỉ để đọc); mọi lệnh phải hiện trên Terminal để chủ repo kiểm soát. Sau khi chạy phải mở/chỉ cho chủ repo thấy tab Terminal (panel không tự mở). Lệnh xóa hoặc phá hủy thì còn phải hỏi trước. Lệnh phải 1 dòng; việc phức tạp thì viết vào file script rồi chạy file đó. Dùng lại cùng một tab, đọc kết quả bằng `read_terminal` rồi báo cáo. Không cần chủ repo nhắc lại.
- **Backup trước mỗi việc sửa đổi** để rollback khi lỗi: trước khi sửa bất kỳ file nào, chạy trong Terminal `powershell -ExecutionPolicy Bypass -File .\backup-truoc-sua.ps1 -Note "mo-ta-ngan"` → tạo zip ở `G:\My Drive\github-backup\<tên dự án>\` (ở đây là `...\hopdong\`; `github-backup` là thư mục chung cho MỌI dự án trong `D:\github`, mỗi dự án một thư mục con theo tên thư mục repo; Google Drive, ngoài repo, không bị push, giữ 30 bản mới nhất; zip không chứa `.git` và `tai_lieu`; script còn copy `tai_lieu` sang `...\hopdong\tai_lieu`; nếu ổ G chưa sẵn sàng thì tạm lưu `D:\github\hopdong-backup\` và cảnh báo). Script dùng chung được cho dự án khác (copy sang repo đó, tên dự án lấy từ tên thư mục). Trên Mac: `bash ./backup-truoc-sua.sh "mo-ta-ngan"` (đặt biến `GDRIVE_BACKUP` trỏ tới thư mục `github-backup` trên Drive; mặc định `~/Documents/GitHub/<tên dự án>-backup/`). Khi lỗi: giải nén zip đè lại repo hoặc dùng `git checkout`/`git restore`. Không cần chủ repo nhắc lại.
- **Backup đầy đủ cả `.git` (mọi dự án trong `D:\github`)**: `powershell -ExecutionPolicy Bypass -File .\backup-day-du.ps1` (thêm `-Project chiatien` để chỉ một dự án) → `G:\My Drive\github-backup\<dự án>\day-du\<dự án>-day-du-<ngày-giờ>.zip`, giữ 6 bản mới nhất mỗi dự án, không gồm `tai_lieu`, tự kiểm tra zip có `.git`. **Đã đặt lịch tự động** (25/11/2026, tác vụ Windows `BackupGitHubDayDu` do `dat-lich-backup.ps1` tạo): mỗi Chủ nhật 20:00 (bỏ lỡ thì chạy khi máy bật lại, cần đã đăng nhập Windows và Google Drive đang chạy), script chỉ backup thật khi bản gần nhất quá 28 ngày (`-MinDays 28`) → thực tế mỗi tháng một lần; nhật ký ở `G:\My Drive\github-backup\backup-log.txt`. Xem lịch: `schtasks /Query /TN "BackupGitHubDayDu" /FO LIST`; gỡ: `schtasks /Delete /TN "BackupGitHubDayDu" /F`. Vẫn chạy tay được và nên chạy trước thay đổi lớn. Script nằm trong repo hopdong nhưng tự quét các thư mục con có `.git` của `D:\github`. Khôi phục: giải nén zip ra thư mục MỚI rồi `git status`. Lưu ý: zip của `backup-truoc-sua.ps1` không có `.git`, chỉ bản `day-du` mới có.
- Đồng bộ git trên Mac: `bash ./sync-git.sh "noi dung commit"` (cùng logic: commit → pull --rebase → push).
- Đồng bộ git trên Windows: `sync-git.bat` (hoặc `powershell -ExecutionPolicy Bypass -File .\sync-git.ps1 [-Message "..."]`) = commit → pull --rebase → push. Theo Quy trình mục 2, Claude chạy luôn sau khi sửa, không cần hỏi.
- Hạn chế đã biết: đính kèm tài liệu/xuất Excel vào thư mục máy chỉ có trên Chrome/Edge máy tính; không dùng offline cho dữ liệu; mỗi phiên mới cần một lần bấm đăng nhập Google sau khi hết 1 giờ hoặc đóng tab.
