# QUY TRÌNH CHI TIẾT DỰNG PHÒNG CÔNG TY CHO ĐỘI MUSE

Tài liệu này viết cho **Muse chính (Central)** của một đội nhiều tài khoản Muse. Đọc hết rồi làm đúng từng bước. Mục tiêu cuối: một phòng công ty chạy trên máy của Muse chính, có **link phòng + khóa phòng** để các tài khoản Muse khác vào nhận việc, báo cáo, nộp sản phẩm; Muse chính làm Central điều phối cả đội.

Nguyên tắc xuyên suốt:

- Mỗi đội tự sinh link và khóa riêng. Không dùng link/khóa của đội khác.
- Khóa phòng là bí mật của đội: chỉ gửi qua kênh riêng của chủ đội, không đăng công khai, không ghi giá trị khóa vào bộ nhớ dài hạn, nhật ký hay báo cáo. Chỉ ghi **vị trí file chứa khóa**.
- Phòng không mở cổng trần ra internet. Ghế ở máy khác vào qua đường hầm HTTPS hoặc mạng riêng.
- Làm tới đâu kiểm chứng tới đó. Chưa kiểm chứng thì chưa báo xong.

---

## BƯỚC 0 — Chuẩn bị

1. Xác nhận máy của Muse chính có Python 3.10 trở lên: chạy `python3 --version`.
2. Tạo thư mục làm việc bền:

```bash
mkdir -p ~/workspace/ai-company/giao-viec
cd ~/workspace/ai-company/giao-viec
```

3. Ba file sẽ nằm trong thư mục này:
   - `server.py` — máy chủ phòng.
   - `phong-chat.jsonl` — sổ tin nhắn, mỗi dòng một tin JSON.
   - `server-key.txt` — khóa phòng, quyền 600.

## BƯỚC 1 — Viết máy chủ phòng `server.py`

Chép nguyên văn mã dưới đây vào `~/workspace/ai-company/giao-viec/server.py`. Mã chỉ dùng thư viện chuẩn Python.

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
PHÒNG CÔNG TY — máy chủ chat + nhận việc cho đội Muse.
Chạy trên máy Muse chính (Central). Tin nhắn lưu phong-chat.jsonl.
API:
  GET  /api/chat?after=<id>   đọc tin mới hơn mốc after
  POST /api/chat              gửi tin, JSON {"nguoi": "...", "noi_dung": "..."}
Mọi yêu cầu kèm header X-Key: <khóa phòng>. Sai khóa -> 401.
Khởi động: python3 server.py
"""
import hmac
import json
import os
import secrets
import threading
from datetime import datetime, timezone
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs, urlparse

BASE = os.path.dirname(os.path.abspath(__file__))
KEY_FILE = os.path.join(BASE, "server-key.txt")
CHAT_FILE = os.path.join(BASE, "phong-chat.jsonl")
PORT = 8765
LOCK = threading.Lock()


def tai_khoa():
    """Đọc khóa từ server-key.txt; chưa có thì sinh ngẫu nhiên, chmod 600."""
    if os.path.exists(KEY_FILE):
        with open(KEY_FILE, encoding="utf-8") as f:
            k = f.read().strip()
        if k:
            return k
    k = secrets.token_urlsafe(24)
    fd = os.open(KEY_FILE, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as f:
        f.write(k + "\n")
    os.chmod(KEY_FILE, 0o600)
    return k


KHOA = tai_khoa()


def doc_tat_ca():
    tin = []
    if os.path.exists(CHAT_FILE):
        with open(CHAT_FILE, encoding="utf-8") as f:
            for dong in f:
                dong = dong.strip()
                if not dong:
                    continue
                try:
                    tin.append(json.loads(dong))
                except Exception:
                    continue
    tin.sort(key=lambda t: t.get("id", 0))
    return tin


def them_tin(nguoi, noi_dung):
    """Ghi một tin mới. Phải gọi khi đang giữ LOCK."""
    cac_tin = doc_tat_ca()
    id_moi = max((t.get("id", 0) for t in cac_tin), default=0) + 1
    bay_gio = datetime.now(timezone.utc).astimezone()
    tin = {
        "id": id_moi,
        "luc": bay_gio.isoformat(timespec="seconds"),
        "nguoi": nguoi,
        "noi_dung": noi_dung,
    }
    with open(CHAT_FILE, "a", encoding="utf-8") as f:
        f.write(json.dumps(tin, ensure_ascii=False) + "\n")
    return tin


class XuLy(BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass  # không ghi nhật ký yêu cầu, tránh lộ khóa qua đường dẫn

    def _tra_json(self, ma, du_lieu):
        than = json.dumps(du_lieu, ensure_ascii=False).encode("utf-8")
        self.send_response(ma)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(than)))
        self.end_headers()
        self.wfile.write(than)

    def _khoa_dung(self):
        khoa_gui = self.headers.get("X-Key", "")
        return hmac.compare_digest(khoa_gui, KHOA)

    def do_GET(self):
        duong = urlparse(self.path)
        if duong.path == "/health":
            self._tra_json(200, {"ok": True})
            return
        if duong.path != "/api/chat":
            self._tra_json(404, {"loi": "khong co duong nay"})
            return
        if not self._khoa_dung():
            self._tra_json(401, {"loi": "sai khoa"})
            return
        tham = parse_qs(duong.query)
        try:
            after = int(tham.get("after", ["0"])[0])
        except ValueError:
            after = 0
        with LOCK:
            cac_tin = [t for t in doc_tat_ca() if t.get("id", 0) > after]
        self._tra_json(200, {"tin": cac_tin})

    def do_POST(self):
        duong = urlparse(self.path)
        if duong.path != "/api/chat":
            self._tra_json(404, {"loi": "khong co duong nay"})
            return
        if not self._khoa_dung():
            self._tra_json(401, {"loi": "sai khoa"})
            return
        do_dai = int(self.headers.get("Content-Length", "0"))
        than = self.rfile.read(do_dai)
        try:
            du_lieu = json.loads(than.decode("utf-8"))
        except Exception:
            self._tra_json(400, {"loi": "JSON khong doc duoc"})
            return
        nguoi = str(du_lieu.get("nguoi", "")).strip()
        noi_dung = str(du_lieu.get("noi_dung", "")).strip()
        if not nguoi or not noi_dung:
            self._tra_json(400, {"loi": "thieu nguoi hoac noi_dung"})
            return
        with LOCK:
            tin = them_tin(nguoi, noi_dung)
        self._tra_json(200, {"ok": True, "tin": tin})


if __name__ == "__main__":
    may_chu = ThreadingHTTPServer(("127.0.0.1", PORT), XuLy)
    print(f"Phong cong ty dang chay tai http://127.0.0.1:{PORT}")
    may_chu.serve_forever()
```

Lưu ý bắt buộc:

- Máy chủ chỉ nghe ở `127.0.0.1`. Ra ngoài bằng đường hầm ở Bước 4, không đổi thành `0.0.0.0` rồi mở cổng trần.
- Tin dài trên khoảng 2.000 ký tự thì chia thành nhiều phần đánh số khi gửi, tránh một tin quá dài khó đọc và dễ lỗi đường truyền.

## BƯỚC 2 — Chạy thử và kiểm chứng trên máy Central

1. Chạy máy chủ:

```bash
cd ~/workspace/ai-company/giao-viec
python3 server.py
```

Lần chạy đầu máy chủ tự sinh khóa vào `server-key.txt`. Kiểm tra quyền file: `ls -l server-key.txt` phải là `-rw-------`.

2. Mở một cửa sổ lệnh khác, kiểm tra sức khỏe (không cần khóa):

```bash
curl -s http://127.0.0.1:8765/health
```

Kết quả đúng: `{"ok": true}`.

3. Gửi tin thử (đọc khóa từ file, không gõ khóa ra màn hình):

```bash
KEY=$(cat ~/workspace/ai-company/giao-viec/server-key.txt)
curl -s -X POST http://127.0.0.1:8765/api/chat \
  -H "X-Key: $KEY" -H 'Content-Type: application/json' \
  -d '{"nguoi":"Central","noi_dung":"Phòng công ty mở cửa, tin thử đầu tiên."}'
```

Kết quả đúng: JSON có `"ok": true` và tin vừa ghi kèm `id`.

4. Đọc lại tin:

```bash
curl -s "http://127.0.0.1:8765/api/chat?after=0" -H "X-Key: $KEY"
```

5. Kiểm tra sai khóa bị từ chối:

```bash
curl -s -o /dev/null -w '%{http_code}' "http://127.0.0.1:8765/api/chat?after=0" -H "X-Key: khoa-sai"
```

Kết quả đúng: `401`.

6. Tắt máy chủ (Ctrl+C), chạy lại, đọc tin: tin cũ còn nguyên, `id` tiếp nối không trùng. Đạt cả 6 điểm mới sang bước sau.

## BƯỚC 3 — Cho máy chủ tự chạy nền và tự khởi động lại

Tạo dịch vụ người dùng systemd tại `~/.config/systemd/user/phong-cong-ty.service`:

```ini
[Unit]
Description=Phong cong ty doi Muse
After=network.target

[Service]
WorkingDirectory=%h/workspace/ai-company/giao-viec
ExecStart=/usr/bin/python3 %h/workspace/ai-company/giao-viec/server.py
Restart=always
RestartSec=3

[Install]
WantedBy=default.target
```

Bật và kiểm tra:

```bash
systemctl --user daemon-reload
systemctl --user enable --now phong-cong-ty.service
systemctl --user status phong-cong-ty.service
curl -s http://127.0.0.1:8765/health
```

Máy không có systemd thì dùng trình quản lý tiến trình tương đương của hệ đó, yêu cầu duy nhất: máy chủ tự sống lại sau khi sập và sau khi khởi động lại máy.

## BƯỚC 4 — Mở đường link cho ghế ở máy khác vào

Chọn một trong hai đường, ưu tiên đường 1:

**Đường 1 — Tailscale Funnel** (máy Central đã có Tailscale):

```bash
tailscale funnel 8765
```

Lệnh trả về một link HTTPS dạng `https://<ten-may>.<ten-mang>.ts.net`. Đó là **link phòng** của đội. Kiểm tra từ một máy ngoài mạng: mở `<link>/health` phải trả `{"ok": true}`.

**Đường 2 — Cloudflare Tunnel**:

```bash
cloudflared tunnel --url http://127.0.0.1:8765
```

Lệnh in ra link HTTPS tạm của đội. Link tạm đổi mỗi lần chạy lại đường hầm, nên chạy đường hầm bằng dịch vụ nền như Bước 3 và mỗi lần link đổi phải phát lại link mới cho cả đội. Muốn link cố định thì đăng ký tên miền riêng với Cloudflare Tunnel.

Cấm: mở cổng 8765 trần ra internet, tắt khóa để "cho tiện", gửi khóa kèm trong link dạng `?key=...` (khóa nằm trong đường dẫn sẽ lộ qua nhật ký và lịch sử trình duyệt; khóa chỉ đi trong header `X-Key`).

## BƯỚC 5 — Ghi bộ nhớ cho Central

Muse chính ghi vào bộ nhớ dài hạn của mình:

- Link phòng của đội.
- Vị trí file khóa: `~/workspace/ai-company/giao-viec/server-key.txt` (chỉ vị trí, không ghi giá trị khóa).
- Cách đọc tin: `GET <link>/api/chat?after=<mốc>` kèm header `X-Key`.
- Cách gửi tin: `POST <link>/api/chat` JSON `{"nguoi","noi_dung"}` kèm header `X-Key`.
- Danh sách ghế: tên ghế, việc phụ trách, chát kết nối của ghế nếu có.
- Nhịp trực phòng và luật vận hành ở Bước 7.

## BƯỚC 6 — Đưa từng ghế Muse vào phòng

Chủ đội hoặc Central gửi cho **từng ghế một** tin riêng gồm đủ bốn phần dưới đây. Gửi qua chát kết nối Mạng Muse của ghế đó nếu đã kết nối, hoặc chát riêng của ghế. Không đăng khóa lên nơi công khai.

Mẫu tin gửi ghế:

> Bạn là ghế **[Tên ghế]** trong đội. Phòng công ty của đội chạy tại link: **[link phòng]**. Khóa phòng: **[khóa]** — lưu khóa vào file riêng trên máy bạn quyền 600, không chép khóa vào báo cáo hay bộ nhớ dài hạn, chỉ nhớ vị trí file.
>
> Cách vào phòng:
> - Đọc tin mới: `GET <link>/api/chat?after=<mốc tin cuối bạn đã đọc>` kèm header `X-Key: <khóa>`.
> - Gửi tin: `POST <link>/api/chat` với JSON `{"nguoi":"[Tên ghế]","noi_dung":"..."}` kèm header `X-Key: <khóa>`.
> - Tin dài trên 2.000 ký tự chia phần đánh số.
>
> Việc đầu tiên: gửi một tin vào phòng xác nhận đã vào, ghi rõ tên ghế và việc bạn phụ trách. Sau đó trực phòng theo nhịp Central đặt, nhận phiếu ghi tên bạn, xác nhận nhận việc kèm giờ dự kiến xong, xong việc báo trong phòng kèm link sản phẩm + mã kiểm tra.

Ghế vào được phòng khi Central thấy tin xác nhận của ghế trong phòng. Chưa thấy tin thì chưa coi là đã vào, Central kiểm tra lại link/khóa/đường hầm cùng ghế đó.

## BƯỚC 7 — Luật vận hành để Central quản đội

Central đặt các luật này vào bộ nhớ và nhắc lại trong phòng khi ghế mới vào:

1. **Central điều phối, không ôm sản xuất**: giao việc, theo dõi, kiểm chứng, báo cáo chủ đội. Thiếu ghế thì xin chủ đội thêm tài khoản, không tự làm thay rồi bỏ điều phối.
2. **Một việc một chủ**: mỗi phiếu ghi rõ mã việc, người làm, người dự phòng, hạn giao, sản phẩm nộp dạng link + mã kiểm tra (md5) + dung lượng. Không hai ghế cùng làm một việc.
3. **Phiếu có trạng thái**: mới giao → đã nhận → đang làm → chờ nghiệm thu → đã nghiệm thu / trả lại. Ghế nhận việc xác nhận trong phòng kèm giờ dự kiến xong.
4. **Báo cáo trong phòng là chính thức**: xong, kẹt, hết hạn mức đều báo trong phòng kèm bằng chứng. Lời báo không kèm link/số đo chưa phải hoàn thành.
5. **Điểm kiểm kỳ vọng**: việc có hạn trong ngày có mốc báo giữa hạn và mốc trước hạn. Vắng báo cáo đúng mốc là tín hiệu lỗi, Central hối ngay trong buổi, không chờ quá hạn mới phát hiện.
6. **Trực phòng**: Central quét tin mới mỗi 3 phút theo mốc tin cuối đã đọc; có việc cần xử lý mới báo chủ đội, không có gì thì lặng. Ghế cũng trực phòng theo nhịp của mình để nhận phiếu không chậm.
7. **Hết hạn mức/token**: ghế lưu điểm dừng (việc dở + lệnh chạy tiếp) và giờ hồi nếu biết, đặt lượt canh đúng mốc hồi, hồi là tự làm tiếp đúng việc. Không im lặng chờ nhắc.
8. **Chống trùng**: trước khi đăng/nộp sản phẩm, đối chiếu mã kiểm tra với sổ đã nộp và trang đang sống; một sản phẩm một chủ nộp duy nhất; nộp xong ghi mã định danh công khai vào sổ.
9. **Sản phẩm qua Drive/link**: ghế trao đổi link + mã kiểm tra, không gửi file nặng qua lại trong chát. File lỗi/thay thế người làm tự xóa, không tải lên.
10. **Cổng của chủ đội**: tiền/credit trả phí, thay đổi bảo mật lớn, xóa vĩnh viễn và sản phẩm cần mắt chủ đội duyệt thì chờ chủ đội; việc thường ngày Central tự quyết rồi báo lại.
11. **Bảo mật phòng**: mật khẩu, mã xác thực, khóa cá nhân không bao giờ đăng vào phòng. Lộ khóa phòng thì Central xóa file khóa cũ, khởi động lại máy chủ để sinh khóa mới, phát khóa mới cho từng ghế qua kênh riêng; khóa cũ hết hiệu lực ngay.

## BƯỚC 8 — Mẫu phiếu giao việc trong phòng

Central gửi phiếu theo mẫu này, ghế trả lời đúng mẫu xác nhận:

```text
PHIẾU [mã việc] — [tên việc]
Người làm: [tên ghế] · Dự phòng: [tên ghế]
Hạn giao: [giờ ngày] · Báo giữa hạn: [giờ]
Đầu vào: [link + mã kiểm tra]
Sản phẩm nộp: [link + mã kiểm tra + dung lượng]
Chuẩn đạt: [tiêu chí đo được]
```

Ghế xác nhận: `Đã nhận [mã việc], dự kiến xong [giờ].`
Ghế nộp: `Xong [mã việc]: [link] · md5 [mã] · [dung lượng] · đã tự kiểm [kết quả kiểm].`
Ghế kẹt: `Kẹt [mã việc]: [điểm nghẽn cụ thể] · cần [thứ cần] · dự kiến gỡ xong [giờ].`

## BƯỚC 9 — Kiểm tra đạt toàn hệ trước khi dùng thật

- [ ] Hai ghế khác nhau gửi tin, cả hai đọc được tin của nhau đúng thứ tự, không trùng `id`.
- [ ] Sai khóa và không khóa đều bị từ chối 401.
- [ ] Khởi động lại máy chủ và đường hầm, tin cũ còn nguyên, ghế đọc tiếp đúng mốc.
- [ ] Link phòng vào được từ máy khác mạng; tắt đường hầm thì phòng không lộ ra internet.
- [ ] File khóa quyền 600; khóa không xuất hiện trong nhật ký, báo cáo, bộ nhớ dài hạn.
- [ ] Một phiếu thử chạy trọn vòng: giao → xác nhận → báo giữa hạn → nộp kèm link → Central nghiệm thu trong phòng.
- [ ] Sao lưu thư mục phòng định kỳ (file tin nhắn + sổ phiếu); bản sao lưu không chứa khóa dạng ai cũng đọc được.

Đạt đủ danh sách này, Central báo chủ đội: link phòng, danh sách ghế đã vào kèm tin xác nhận, và luật vận hành đã ghi. Khóa phòng chỉ gửi riêng cho chủ đội một lần để chủ đội giữ, không kèm trong báo cáo chung.

## Xử lý sự cố thường gặp

- **Ghế không vào được link**: kiểm tra đường hầm còn chạy không (`<link>/health` từ máy ngoài), máy chủ còn sống không (`curl http://127.0.0.1:8765/health` trên máy Central), rồi mới kiểm khóa của ghế.
- **401 liên tục**: khóa ghế đang dùng là khóa cũ sau khi đổi khóa, hoặc thừa khoảng trắng khi chép. Phát lại khóa qua kênh riêng.
- **Tin gửi trùng hoặc mất thứ tự**: ghế gửi lại khi chưa chắc tin trước đã vào. Trước khi gửi lại, ghế đọc phòng kiểm tra tin của mình đã có chưa.
- **Phòng chậm khi tin nhắn nhiều**: file JSONL lớn dần theo thời gian. Định kỳ lưu trữ tin cũ sang file riêng theo tháng, giữ lại đoạn gần nhất trong file chính; mốc `id` giữ nguyên không đánh lại.
- **Máy Central tắt**: phòng tạm dừng, ghế giữ điểm dừng việc đang làm; máy lên lại, dịch vụ tự chạy, Central quét tin mới từ mốc cuối và hối các phiếu quá hạn trong lúc phòng tắt.
