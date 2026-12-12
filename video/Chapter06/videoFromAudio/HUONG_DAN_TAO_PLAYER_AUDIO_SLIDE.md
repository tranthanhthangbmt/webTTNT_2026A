# Hướng dẫn chi tiết quy trình tạo Trình phát Video Ảnh Tĩnh HTML5 đồng bộ Audio & Slide (Audio-Synced Slide Player)

Tài liệu này mô tả đầy đủ kiến trúc, công cụ, lệnh xử lý và mã nguồn đã dùng để xây dựng trình phát đồng bộ **1 file Audio Podcast liên tục** + **ảnh Slide tĩnh** + **Phụ đề tiếng Việt** cho **Chương 10: Biểu diễn Tri thức** tại thư mục `video/Chapter10/videoFromAudio/`.

Bạn có thể tái sử dụng đúng quy trình 6 bước dưới đây để tạo trình phát tương tự cho các chương khác (Chương 11, 12, ...) từ audio NotebookLM Deep Dive và bộ slide bài giảng.

---

## 1. So sánh hai cách tiếp cận trong Chương 10

| Tiêu chí | Cách cũ (`video/Chapter10/index.html`) | Cách mới (`video/Chapter10/videoFromAudio/index.html`) |
| :--- | :--- | :--- |
| **Nguồn âm thanh** | `39` file MP3 tách rời (`audio/slide-1.mp3` ... `slide-39.mp3`) | **1 file MP3 liên tục duy nhất** (`Ai_Ch_10_Cách_AI_hiểu_thế_giới_thực.mp3`, `16:17.75`) |
| **Thứ tự trình bày** | Tuyến tính cố định từ Slide `1 -> 39` | **Phi tuyến theo mạch kể chuyện** của podcast (nhảy qua `20` phân cảnh, phủ `19` slide khác nhau) |
| **Cơ chế đồng bộ** | Kết thúc file MP3 của slide `i` thì chuyển sang slide `i + 1` | Dùng `audio.currentTime` + tìm kiếm nhị phân trên `window.TIMELINE_DATA` (`scenes[]` & `captions[]`) |
| **Phụ đề & Mục lục** | Kịch bản gắn theo từng slide | Phụ đề chạy từng câu (`108` câu từ `scriptAudio.txt`), hỗ trợ bật/tắt `CC` và Drawer tua thẳng theo phân cảnh hoặc theo từng câu thoại |
| **Chế độ chỉnh mốc** | Sửa tay từng file audio | Hỗ trợ chế độ ẩn `?edit=1` để nghe, bấm gắn slide ngay tại giây hiện tại và xuất lại `timeline_data.js` |

---

## 2. Cấu trúc thư mục hiện tại (`video/Chapter10/videoFromAudio/`)

```text
video/Chapter10/videoFromAudio/
├── Ai_Ch_10_Cách_AI_hiểu_thế_giới_thực.m4a   # File audio gốc từ NotebookLM (31,468,438 bytes)
├── Ai_Ch_10_Cách_AI_hiểu_thế_giới_thực.mp3   # File MP3 CBR 160kbps đã chuyển đổi (19,556,447 bytes)
├── scriptAudio.txt                           # Kịch bản hội thoại đầy đủ (108 dòng)
├── images/
│   ├── slide-1.png ... slide-39.png          # 39 ảnh slide PNG độ phân giải 3823x2134
├── timeline_data.js                          # Dữ liệu căn chỉnh 20 scenes & 108 captions
├── index.html                                # Trình phát HTML5/CSS/JS độc lập (+ ?edit=1)
└── HUONG_DAN_TAO_PLAYER_AUDIO_SLIDE.md       # Tài liệu hướng dẫn chi tiết này
```

---

## 3. Công cụ yêu cầu trên Windows

Đã kiểm chứng hoạt động ổn định trên môi trường Windows PowerShell 5.1:
1. **FFmpeg build có hỗ trợ `whisper.cpp`** (ví dụ: `ffmpeg version 8.0-full_build-www.gyan.dev` có cờ cấu hình `--enable-whisper`).
   - Kiểm tra nhanh bằng lệnh:
     ```powershell
     ffmpeg -hide_banner -h filter=whisper
     ```
2. **Model Whisper tiếng Việt (dạng GGML của `whisper.cpp`)**:
   - Đã sử dụng model `ggml-base.bin` (`147,951,465` bytes) đặt tại `C:\Users\thanh\.cache\whisper\ggml-base.bin`.
3. **Python 3.10+** (dùng thư viện chuẩn: `os`, `re`, `json`, `unicodedata`, `difflib`, không cần cài thêm package bên ngoài).

---

## 4. Quy trình 6 bước thực hiện chi tiết

### Bước 1: Chuyển đổi `.m4a` sang `.mp3` CBR ổn định khi tua

Podcast gốc `.m4a` (AAC/DASH container) có dung lượng lớn (`31,468,438` bytes) và đôi khi bị lệch mốc khi trình duyệt tua nhanh (`audio.currentTime = ...`). Nên chuyển về **MP3 Constant Bitrate (CBR) 160 kbps, 44.1 kHz stereo**:

```powershell
ffmpeg -y -i "video\Chapter10\videoFromAudio\Ai_Ch_10_Cách_AI_hiểu_thế_giới_thực.m4a" -vn -c:a libmp3lame -b:a 160k -ar 44100 "video\Chapter10\videoFromAudio\Ai_Ch_10_Cách_AI_hiểu_thế_giới_thực.mp3"
```

**Kết quả thực tế sau chuyển đổi:**
- Kích thước giảm từ `31,468,438` bytes xuống `19,556,447` bytes (~18.65 MiB, giảm ~37.8%).
- Thời lượng chính xác: `00:16:17.75` (`977.75` giây), CBR `160 kb/s`, `44100 Hz`, stereo.
- CBR giúp trình duyệt tính chính xác vị trí byte khi người dùng bấm tua trên thanh tiến trình mà không bị trễ hay giật mốc.

---

### Bước 2: Đối chiếu nội dung `scriptAudio.txt` với bộ ảnh Slide (`SCENE_RULES`)

Do kịch bản podcast được viết theo mạch kể chuyện tự nhiên (không đi tuần tự `Slide 1 -> Slide 39`), cần đối chiếu nội dung từng cụm dòng trong `scriptAudio.txt` (`108` dòng) với tiêu đề/hình ảnh thực tế của `39` slide PNG (tham khảo thêm `video/Chapter10/script.txt`).

Với Chương 10, toàn bộ 108 dòng thoại được chia thành **20 phân cảnh (`SCENE_RULES`)** như sau:

| STT | Khoảng dòng (`scriptAudio.txt`) | Slide | Tiêu đề phân cảnh | Mốc thời gian đã căn chỉnh |
| :-: | :---: | :-: | :--- | :---: |
| 1 | 1 – 3 | **16** | Mở đầu: Cắt đôi con lợn đất vs. Tảng bơ (Things vs. Stuff) | `0.00s -> 37.03s` |
| 2 | 4 – 5 | **2** | Tổng quan Chương 10: Biểu diễn Thế giới Thực (AIMA 4e) | `37.03s -> 50.25s` |
| 3 | 6 – 8 | **3** | 10.1 Kỹ nghệ Bản thể luận (Ontological Engineering) | `50.25s -> 85.23s` |
| 4 | 9 – 15 | **7** | 10.2 Danh mục & Đối tượng (Categories & Robot quản gia) | `85.23s -> 134.15s` |
| 5 | 16 – 18 | **8** | Kỹ thuật Cụ thể hóa Danh mục (Reification) | `134.15s -> 155.92s` |
| 6 | 19 – 28 | **13** | Loại tự nhiên (Natural Kinds) & Nguyên mẫu điển hình | `155.92s -> 235.51s` |
| 7 | 29 – 31 | **16** | Phân biệt Vật thể (Things) và Chất liệu (Stuff) | `235.51s -> 264.25s` |
| 8 | 32 – 36 | **17** | Thuộc tính Ngoại lai (Extrinsic) vs. Nội tại (Intrinsic) | `264.25s -> 306.42s` |
| 9 | 37 – 44 | **4** | Bản thể luận Cấp cao: Things, Stuff, Chất lỏng & Năng lượng | `306.42s -> 371.32s` |
| 10 | 45 – 51 | **19** | 10.3 Phép tính Sự kiện (Event Calculus) & Trạng thái Fluents | `371.32s -> 424.80s` |
| 11 | 52 – 54 | **18** | Vật chất hóa sự kiện (Reifying Events — Chuyến bay) | `424.80s -> 449.01s` |
| 12 | 55 – 63 | **21** | Đối tượng 4D & Sự kiện khái quát hóa (Generalized Events) | `449.01s -> 538.51s` |
| 13 | 64 – 66 | **20** | Khoảng thời gian (Intervals) & Đại số thời gian Allen | `538.51s -> 554.11s` |
| 14 | 67 – 77 | **22** | 10.4 Thái độ mệnh đề & Nghịch lý Lois Lane / Superman | `554.11s -> 650.95s` |
| 15 | 78 – 84 | **23** | Mô hình niềm tin cục bộ & Thế giới khả dĩ (Modal Logic) | `650.95s -> 718.47s` |
| 16 | 85 – 89 | **26** | 10.5 Hệ thống suy luận & Mạng Ngữ nghĩa (Semantic Networks) | `718.47s -> 786.35s` |
| 17 | 90 – 95 | **30** | Logic Mô tả (Description Logics) & Kiểm tra Bao hàm | `786.35s -> 835.04s` |
| 18 | 96 – 99 | **39** | Liên hệ LLM hiện đại: Mạng ngữ nghĩa vs. Logic kiểm chứng | `835.04s -> 886.47s` |
| 19 | 100 – 103 | **37** | Tổng kết Chương 10: Các cơ chế Biểu diễn Tri thức | `886.47s -> 912.32s` |
| 20 | 104 – 108 | **27** | Kết luận: Bản thể luận qua lăng kính AI & Con người | `912.32s -> 977.75s` |

---

### Bước 3: Phát hiện các điểm ngắt khoảng lặng âm thanh (`silencedetect`)

Mục đích của bước này là lấy danh sách các thời điểm người nói ngừng nghỉ giữa các câu (`silence_end`) để căn chỉnh mốc chuyển phụ đề/slide không bị cắt ngang giữa chữ đang nói.

```powershell
ffmpeg -hide_banner -i "video\Chapter10\videoFromAudio\Ai_Ch_10_Cách_AI_hiểu_thế_giới_thực.mp3" -vn -af "silencedetect=noise=-32dB:d=0.35" -f null - 2> ch10_silence.txt
```

**Giải thích tham số:**
- `noise=-32dB`: ngưỡng âm lượng được coi là khoảng lặng.
- `d=0.35`: khoảng lặng tối thiểu 0.35 giây mới ghi nhận.
- Kết quả ghi nhận được **284 điểm ngắt khoảng lặng** có dạng:
  ```text
  [silencedetect @ ...] silence_start: 1.822313
  [silencedetect @ ...] silence_end: 2.210862 | silence_duration: 0.388549
  ```
- **Lưu ý trên Windows PowerShell 5.1:** toán tử `2>` tạo file mã hóa **UTF-16LE**, nên khi đọc trong Python cần fallback qua `("utf-16", "utf-8", "cp1252")`.

---

### Bước 4: Nhận dạng giọng nói tiếng Việt kèm mốc thời gian bằng FFmpeg Whisper

Chạy filter `whisper` tích hợp sẵn trong FFmpeg để xuất transcript từng đoạn kèm mốc thời gian (miligiây).

#### Lỗi cần tránh trên Windows khi cấu hình `AVFilterGraph`
Filtergraph của FFmpeg dùng dấu hai chấm `:` để phân tách key=value, nên nếu truyền đường dẫn tuyệt đối có ổ đĩa như `model=C:\Users\...` sẽ bị lỗi cú pháp filter. **Cách xử lý chuẩn** là chuyển thư mục làm việc (`cwd`) vào thư mục chứa model `ggml-base.bin` rồi truyền đường dẫn tương đối cho `model` và `destination`:

```powershell
# Chuyển vào thư mục chứa model Whisper
Push-Location "C:\Users\thanh\.cache\whisper"

ffmpeg -hide_banner -y `
  -i "I:\Course_UDA\Trí tuệ nhân tạo_UDA_2025\webTTNT_2026\video\Chapter10\videoFromAudio\Ai_Ch_10_Cách_AI_hiểu_thế_giới_thực.mp3" `
  -vn `
  -af "whisper=model=ggml-base.bin:language=vi:queue=10:format=json:destination=ch10_whisper.json" `
  -f null -

Pop-Location
```

**Tham số Whisper đã dùng:**
- `model=ggml-base.bin`: model Whisper đa ngôn ngữ cỡ `base` (~148 MB), xử lý ~1.05x real-time trên CPU (~15 phút 33 giây cho toàn bộ 16 phút 17 giây audio).
- `language=vi`: chỉ định tiếng Việt để nhận dạng đúng âm vị và dấu thanh.
- `queue=10`: gom tối đa 10 giây âm thanh mỗi lần suy luận để giữ ngữ cảnh câu tốt hơn mặc định (`3` giây).
- `format=json` & `destination=ch10_whisper.json`: xuất dạng **JSONL** (mỗi dòng 1 object), thu được **284 đoạn** (từ `0 ms` đến `977.72s`).

**Ví dụ đầu ra thực tế trong `ch10_whisper.json`:**
```json
{"start":0,"end":9760,"text":"Mọi người thử tượng tượng điều này nhá, nếu chúng ta lấy một con lận đất và dùng cưa cách nó da làm đôi. Ngày hơi gie một chút, nhưng chắc chắn chúng ta sẽ không có 2 con lận đất."}
{"start":9979,"end":12539,"text":"Chắc chắn là mất luôn còn đất rồi."}
{"start":12539,"end":13539,"text":"Đúng không?"}
```

**Lưu ý khi parse `ch10_whisper.json`:** FFmpeg Whisper đôi lúc không escape dấu ngoặc kép `"` nằm bên trong nội dung `text` (ví dụ `"Chương Mười"`). Vì vậy, thay vì gọi `json.loads(line)` trực tiếp (dễ lỗi `JSONDecodeError`), ta parse bằng regex chuẩn cho cấu trúc cố định của từng dòng:
```python
re.match(r'^\{"start":(\d+),"end":(\d+),"text":"(.*)"\}$', raw)
```

---

### Bước 5: Chạy script Python căn chỉnh kịch bản `scriptAudio.txt` với Whisper & Silence

Vì Whisper tiếng Việt có thể sai chính tả cục bộ (ví dụ: `"tượng tượng"`, `"con lận đất"`, `"cách nó da"`, `"chi tuyệt nhân tạo"`), **ta không hiển thị text của Whisper ra giao diện** mà chỉ mượn **trục thời gian** của Whisper để gắn cho văn bản chuẩn trong `scriptAudio.txt`.

#### Thuật toán căn chỉnh (5 pha)
1. **Chuẩn hóa không dấu & tách từ:** Chuyển chữ thường, đổi `đ/Đ -> d/D`, chuẩn hóa Unicode `NFKD` và loại bỏ dấu thanh (`combining characters`). Nhờ vậy, từ sai dấu hoặc lệch âm nhẹ của Whisper vẫn giữ nguyên phần chữ cái gốc để khớp.
2. **Nội suy mốc thời gian cấp độ từ:** Với mỗi đoạn Whisper `[st, en]` chứa `N` từ, chia đều thời gian cho từng từ để gán cặp `(w_st, w_en)`.
3. **So khớp chuỗi toàn cục (`SequenceMatcher`):** Chạy `difflib.SequenceMatcher(None, s_words, w_words, autojunk=False)` giữa mảng `3,967` từ của `scriptAudio.txt` và `3,828` từ của Whisper.
   - Với Chương 10, kết quả đạt **3,273 / 3,967 từ khớp chính xác (82.5%)**.
4. **Lọc đơn điệu & nội suy theo số ký tự:**
   - Ép chuỗi điểm neo `cleaned` phải tăng chặt tối thiểu `0.35s` giữa các điểm neo hợp lệ.
   - Các câu ngắn/chuyển ý ở giữa không có từ neo trực tiếp được nội suy tỷ lệ theo độ dài ký tự (`line_char_counts`) giữa 2 điểm neo gần nhất.
5. **Bám sát khoảng lặng có chặn biên (`Snap to silence_end`):**
   - Dịch nhẹ mốc bắt đầu `starts[i]` tới điểm `silence_end` gần nhất trong bán kính `+/- 0.45s`, với điều kiện bắt buộc giữ nguyên thứ tự tăng chặt:
     `starts[i - 1] + 0.4 < st < starts[i + 1] - 0.3`
   - Cuối cùng gom 108 câu thành `captions[]` và gộp theo `SCENE_RULES` thành `scenes[]`, ghi ra `timeline_data.js`.

#### Mã nguồn Python hoàn chỉnh (có thể lưu thành `align_script_audio.py` để tái sử dụng)

```python
import os
import re
import json
import unicodedata
from difflib import SequenceMatcher

# Đổi các đường dẫn dưới đây theo chương bạn muốn tạo
WHISPER_JSON = "ch10_whisper.json"
SILENCE_TXT = "ch10_silence.txt"
SCRIPT_TXT = "scriptAudio.txt"
OUT_JS = "timeline_data.js"

AUDIO_FILENAME = "Ai_Ch_10_Cách_AI_hiểu_thế_giới_thực.mp3"
AUDIO_DURATION = 977.75  # Kiểm tra bằng ffprobe trước khi điền
TOTAL_SLIDES = 39

# Quy tắc ánh xạ cụm dòng trong scriptAudio.txt (đánh số từ 1) -> số Slide & tiêu đề
SCENE_RULES = [
    (1,   3,   16, "Mở đầu: Cắt đôi con lợn đất vs. Tảng bơ (Things vs. Stuff)"),
    (4,   5,   2,  "Tổng quan Chương 10: Biểu diễn Thế giới Thực (AIMA 4e)"),
    (6,   8,   3,  "10.1 Kỹ nghệ Bản thể luận (Ontological Engineering)"),
    (9,   15,  7,  "10.2 Danh mục & Đối tượng (Categories & Robot quản gia)"),
    (16,  18,  8,  "Kỹ thuật Cụ thể hóa Danh mục (Reification)"),
    (19,  28,  13, "Loại tự nhiên (Natural Kinds) & Nguyên mẫu điển hình"),
    (29,  31,  16, "Phân biệt Vật thể (Things) và Chất liệu (Stuff)"),
    (32,  36,  17, "Thuộc tính Ngoại lai (Extrinsic) vs. Nội tại (Intrinsic)"),
    (37,  44,  4,  "Bản thể luận Cấp cao: Things, Stuff, Chất lỏng & Năng lượng"),
    (45,  51,  19, "10.3 Phép tính Sự kiện (Event Calculus) & Trạng thái Fluents"),
    (52,  54,  18, "Vật chất hóa sự kiện (Reifying Events — Chuyến bay)"),
    (55,  63,  21, "Đối tượng 4D & Sự kiện khái quát hóa (Generalized Events)"),
    (64,  66,  20, "Khoảng thời gian (Intervals) & Đại số thời gian Allen"),
    (67,  77,  22, "10.4 Thái độ mệnh đề & Nghịch lý Lois Lane / Superman"),
    (78,  84,  23, "Mô hình niềm tin cục bộ & Thế giới khả dĩ (Modal Logic)"),
    (85,  89,  26, "10.5 Hệ thống suy luận & Mạng Ngữ nghĩa (Semantic Networks)"),
    (90,  95,  30, "Logic Mô tả (Description Logics) & Kiểm tra Bao hàm"),
    (96,  99,  39, "Liên hệ LLM hiện đại: Mạng ngữ nghĩa vs. Logic kiểm chứng"),
    (100, 103, 37, "Tổng kết Chương 10: Các cơ chế Biểu diễn Tri thức"),
    (104, 108, 27, "Kết luận: Bản thể luận qua lăng kính AI & Con người"),
]


def strip_accents(s: str) -> str:
    s = s.replace("đ", "d").replace("Đ", "D")
    nfkd = unicodedata.normalize("NFKD", s)
    return "".join(ch for ch in nfkd if not unicodedata.combining(ch))


def tokenize(text: str):
    return re.findall(r"[0-9a-zA-ZÀ-ỹ]+", text.lower())


def parse_whisper_jsonl(path: str):
    segs = []
    with open(path, "r", encoding="utf-8", errors="replace") as f:
        for raw in f:
            raw = raw.strip()
            if not raw:
                continue
            m = re.match(r'^\{"start":(\d+),"end":(\d+),"text":"(.*)"\}$', raw)
            if not m:
                continue
            st = int(m.group(1)) / 1000.0
            en = int(m.group(2)) / 1000.0
            txt = m.group(3).replace('\\"', '"').replace('\\\\', '\\')
            if en > st and txt.strip():
                segs.append((st, en, txt.strip()))
    return segs


def parse_silences(path: str):
    ends = []
    if not os.path.exists(path):
        return ends
    content = ""
    for enc in ("utf-16", "utf-8", "cp1252"):
        try:
            with open(path, "r", encoding=enc) as f:
                content = f.read()
            break
        except UnicodeError:
            continue
    for m in re.finditer(r"silence_end:\s*([0-9.]+)\s*\|\s*silence_duration:\s*([0-9.]+)", content):
        ends.append((float(m.group(1)), float(m.group(2))))
    return ends


def main():
    with open(SCRIPT_TXT, "r", encoding="utf-8") as f:
        script_lines = [line.strip() for line in f if line.strip()]

    segs = parse_whisper_jsonl(WHISPER_JSON)
    silences = parse_silences(SILENCE_TXT)

    # 1. Tạo danh sách từ từ Whisper kèm mốc thời gian nội suy tuyến tính trong từng đoạn
    w_words, w_times = [], []
    for st, en, txt in segs:
        toks = tokenize(txt)
        if not toks:
            continue
        dur = en - st
        for k, tok in enumerate(toks):
            w_words.append(strip_accents(tok))
            w_times.append((st + (k / len(toks)) * dur, st + ((k + 1) / len(toks)) * dur))

    # 2. Tạo danh sách từ từ script chuẩn
    s_words, s_line_idx = [], []
    line_char_counts = [max(len(l), 1) for l in script_lines]
    for idx, line in enumerate(script_lines):
        toks = tokenize(line) or ["x"]
        for tok in toks:
            s_words.append(strip_accents(tok))
            s_line_idx.append(idx)

    # 3. So khớp toàn cục
    sm = SequenceMatcher(None, s_words, w_words, autojunk=False)
    line_matched_times = {i: [] for i in range(len(script_lines))}
    matched_tokens = 0
    for i0, j0, size in sm.get_matching_blocks():
        for k in range(size):
            line_matched_times[s_line_idx[i0 + k]].append(w_times[j0 + k])
            matched_tokens += 1

    print(f"Matched words: {matched_tokens}/{len(s_words)} ({100*matched_tokens/len(s_words):.1f}%)")

    # 4. Ép mốc tăng chặt & nội suy cho các câu chưa có điểm neo
    raw_starts = [None] * len(script_lines)
    for i in range(len(script_lines)):
        pts = line_matched_times[i]
        if pts:
            pts_sorted = sorted(pts, key=lambda x: x[0])
            raw_starts[i] = pts_sorted[0][0]

    raw_starts[0] = 0.0
    anchors = [(i, raw_starts[i]) for i in range(len(script_lines)) if raw_starts[i] is not None]
    cleaned = []
    for i, t in anchors:
        if not cleaned or t >= cleaned[-1][1] + 0.35:
            cleaned.append((i, t))
    if cleaned[-1][0] != len(script_lines) - 1:
        cleaned.append((len(script_lines) - 1, max(cleaned[-1][1] + 2.0, AUDIO_DURATION - 4.0)))

    starts = [0.0] * len(script_lines)
    for idx_a in range(len(cleaned) - 1):
        i1, t1 = cleaned[idx_a]
        i2, t2 = cleaned[idx_a + 1]
        starts[i1] = t1
        if i2 - i1 > 1:
            total_c = sum(line_char_counts[i1:i2])
            acc = 0.0
            for k in range(i1 + 1, i2):
                acc += line_char_counts[k - 1]
                starts[k] = t1 + (t2 - t1) * (acc / total_c)
    starts[-1] = cleaned[-1][1]

    # 5. Bám khoảng lặng gần nhất (+/- 0.45s) mà không phá vỡ thứ tự tăng chặt
    silence_ts = [s[0] for s in silences]
    for i in range(1, len(starts)):
        best_s, best_d = None, 0.45
        upper_bound = starts[i + 1] - 0.3 if i + 1 < len(starts) else AUDIO_DURATION - 1.0
        for st in silence_ts:
            if abs(st - starts[i]) < best_d and st > starts[i - 1] + 0.4 and st < upper_bound:
                best_d = abs(st - starts[i])
                best_s = st
        if best_s is not None:
            starts[i] = best_s

    line_to_slide = {
        lnum - 1: (slide_num, title)
        for l1, l2, slide_num, title in SCENE_RULES
        for lnum in range(l1, l2 + 1)
    }

    captions = [
        {
            "start": round(starts[i], 2),
            "end": round(starts[i + 1] if i + 1 < len(script_lines) else AUDIO_DURATION, 2),
            "slide": line_to_slide[i][0],
            "text": line,
        }
        for i, line in enumerate(script_lines)
    ]

    scenes = [
        {
            "start": round(starts[l1 - 1], 2),
            "end": round(starts[l2] if l2 < len(script_lines) else AUDIO_DURATION, 2),
            "slide": slide_num,
            "title": title,
        }
        for l1, l2, slide_num, title in SCENE_RULES
    ]

    payload = {
        "audio": AUDIO_FILENAME,
        "duration": AUDIO_DURATION,
        "totalSlides": TOTAL_SLIDES,
        "scenes": scenes,
        "captions": captions,
    }

    with open(OUT_JS, "w", encoding="utf-8") as f:
        f.write("// Generated by Whisper + scriptAudio alignment\n")
        f.write("window.TIMELINE_DATA = ")
        json.dump(payload, f, ensure_ascii=False, indent=2)
        f.write(";\n")


if __name__ == "__main__":
    main()
```

#### Cấu trúc dữ liệu `timeline_data.js` sinh ra

```javascript
// Generated by Whisper + scriptAudio alignment
window.TIMELINE_DATA = {
  "audio": "Ai_Ch_10_Cách_AI_hiểu_thế_giới_thực.mp3",
  "duration": 977.75,
  "totalSlides": 39,
  "scenes": [
    {
      "start": 0.0,
      "end": 37.03,
      "slide": 16,
      "title": "Mở đầu: Cắt đôi con lợn đất vs. Tảng bơ (Things vs. Stuff)"
    }
    // ... tổng cộng 20 scenes
  ],
  "captions": [
    {
      "start": 0.0,
      "end": 9.9,
      "slide": 16,
      "text": "Mọi người thử tưởng tượng điều này nhé. Nếu chúng ta lấy một con lợn đất và dùng cưa cắt nó ra làm đôi..."
    }
    // ... tổng cộng 108 captions
  ]
};
```

> **Vì sao dùng `.js` gán `window.TIMELINE_DATA` thay vì `.json`?**
> Nhúng qua `<script src="timeline_data.js"></script>` giúp `index.html` chạy ngay cả khi giảng viên/sinh viên mở trực tiếp từ ổ đĩa (`file://`) mà không bị trình duyệt chặn CORS như khi dùng `fetch('timeline.json')`.

---

### Bước 6: Kiến trúc Trình phát HTML5 (`index.html`), Sync Editor & Tích hợp Docsify

#### A. Cơ chế cốt lõi của `video/Chapter10/videoFromAudio/index.html`
1. **Đồng bộ tìm kiếm nhị phân $O(\log N)$ (`findIndexByTime` & `syncByTime(t)`):**
   - Mỗi lần sự kiện `timeupdate` của `<audio id="lecture-audio">` kích hoạt, trình phát tìm chỉ số `sIdx` trong `scenes` và `cIdx` trong `captions` sao cho `arr[idx].start <= t` là lớn nhất.
   - Khi chuyển sang phân cảnh mới (`sIdx !== activeSceneIdx`), trình phát đổi ảnh (`setSlideImage(sc.slide)`), cập nhật badge `Slide ...` + tiêu đề phân cảnh ở thanh HUD trên cùng, cập nhật bộ đếm `Cảnh X / 20`, tải trước ảnh của **3 phân cảnh kế tiếp** (`preloadSlide`), và đánh dấu nổi bật mục tương ứng trong ngăn bên (`highlightDrawerItem`).
2. **Chống giật ảnh khi tua nhanh (Race-condition guard) & Bảo mật XSS:**
   - Trong `setSlideImage(slideNum)`, hàm `tmp.onload` kiểm tra `if (activeSlideDisplayed !== slideNum) return;` trước khi gán `slideImage.src` để đảm bảo ảnh cũ tải chậm không đè lên slide mới vừa tua tới.
   - Văn bản tiêu đề phân cảnh và 108 dòng kịch bản đều được đi qua `escapeHtml(...)` trước khi chèn vào DOM Drawer.
3. **Thanh tiến trình & Tương tác tiện ích:**
   - Hiển thị vạch chia phân cảnh (`.chapter-tick`) ngay trên thanh progress bar; khi rê chuột qua sẽ bật `.seek-tooltip` báo trước `<Thời gian> • Slide <Số>`.
   - Hỗ trợ nút bật/tắt phụ đề (`CC`), đổi tốc độ phát (`1.0x -> 1.25x -> 1.5x -> 0.75x`), chuyển chế độ hiển thị ảnh vừa khung/cuộn dọc (`⛶` / `↕️`), tự ẩn HUD/bottom-bar sau `3` giây không tương tác khi đang phát (`inactive`).
   - Hỗ trợ bàn phím: `Space` (Phát/Tạm dừng), `←` / `→` (Nhảy phân đoạn Slide trước/sau), `C` (Bật/Tắt phụ đề).
   - Hỗ trợ thiết bị di động: tự phát hiện màn hình dọc để xoay ngang `.force-landscape` (`rotate(90deg)`), kèm fallback `.pseudo-fullscreen` nếu trình duyệt/iOS không cấp quyền Fullscreen API trong iframe.

#### B. Cách dùng trình chỉnh sửa mốc thủ công ẩn (`?edit=1`)
Nếu cần tinh chỉnh lại thời điểm đổi slide theo ý muốn:
1. Mở đường dẫn `video/Chapter10/videoFromAudio/index.html?edit=1`.
2. Thanh công cụ `#editor-bar` sẽ hiện ở cạnh dưới cùng.
3. Phát audio tới đúng giây muốn chuyển trang -> nhập **Slide #** và **Tiêu đề** -> bấm **`+ Gắn Slide tại giây hiện tại`**.
4. Bấm **`⬇️ Tải timeline_data.js`** để trình duyệt tải xuống file `timeline_data.js` mới, sau đó chép đè vào thư mục `video/Chapter10/videoFromAudio/`.

#### C. Tích hợp vào trang Chương 10 (`chapters/chapter_10_knowledge_representation.md`)
Trong tab `#### **Video**` của `chapters/chapter_10_knowledge_representation.md`, trình phát cũ được giữ nguyên, đồng thời bổ sung nút mở tab mới toàn màn hình và khung `<iframe>` thứ hai với `loading="lazy"` để tiết kiệm băng thông khi mới mở trang:

```html
<div style="margin: 8px 0 14px 0; padding: 12px 16px; background: #eff6ff; border: 1px solid #bfdbfe; border-radius: 10px; display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap;">
  <div style="font-size: 0.94rem; color: #1e3a8a; line-height: 1.5;">
    <strong>🎧 Nghe Podcast phân tích sâu đồng bộ Slide (16 phút):</strong> Trình phát đồng bộ file audio thảo luận với từng trang slide và phụ đề tiếng Việt.
  </div>
  <a href="video/Chapter10/videoFromAudio/index.html" target="_blank" rel="noopener noreferrer" ...>
    ▶ Mở trình phát Podcast + Slide
  </a>
</div>

<div class="pdf-container" style="margin-bottom: 20px;">
  <iframe src="video/Chapter10/index.html" width="100%" height="100%"></iframe>
</div>

<h5 style="margin: 22px 0 10px; font-weight: 600; color: #0f172a;">🎙️ Video Podcast đồng bộ Slide &amp; Audio (NotebookLM Deep Dive)</h5>

<div class="pdf-container" style="margin-bottom: 20px;">
  <iframe src="video/Chapter10/videoFromAudio/index.html" width="100%" height="100%" loading="lazy" allowfullscreen allow="fullscreen"></iframe>
</div>
```

---

## 5. Checklist kiểm chứng kỹ thuật đã đạt ở Chương 10

- [x] Chuyển đổi `.m4a -> .mp3` CBR 160 kbps (`19,556,447` bytes, `977.75` giây) qua `ffmpeg`.
- [x] Chạy Whisper (`ggml-base.bin`, tiếng Việt) + `silencedetect`, đạt tỷ lệ khớp từ **`82.5%` (`3273/3967` từ)**.
- [x] Sinh `timeline_data.js` gồm **`20` phân cảnh** (`0.00s -> 977.75s`) và **`108` phụ đề**, không có khoảng thời gian nào bị rỗng hoặc đảo ngược (`end <= start`).
- [x] Kiểm tra tồn tại đủ toàn bộ `19` ảnh slide duy nhất được tham chiếu trong `images/slide-*.png` và file `.mp3`.
- [x] Kiểm tra cú pháp CSS/JS của `index.html` và mô phỏng `timeupdate` qua điểm giữa của tất cả `20` phân cảnh bằng Node VM: chuyển đúng chuỗi `Slide 16 -> Slide 2 -> Slide 3 -> ... -> Slide 37 -> Slide 27`.

---

## 6. Áp dụng nhanh cho một Chương mới (ví dụ Chương 11)

1. Chuẩn bị thư mục `video/Chapter11/videoFromAudio/` chứa file `.m4a`, `scriptAudio.txt` (mỗi lượt thoại 1 dòng), và thư mục `images/slide-1.png ... slide-N.png`.
2. Đổi `.m4a -> .mp3` bằng `ffmpeg -c:a libmp3lame -b:a 160k -ar 44100`.
3. Chạy `ffmpeg silencedetect` -> file `silence.txt` và `ffmpeg whisper` (trong thư mục chứa `ggml-base.bin`) -> file `whisper.json`.
4. Sửa `AUDIO_FILENAME`, `AUDIO_DURATION`, `TOTAL_SLIDES` và bảng `SCENE_RULES` trong script Python ở Bước 5 rồi chạy để sinh `timeline_data.js`.
5. Sao chép `video/Chapter10/videoFromAudio/index.html` sang thư mục chương mới (cập nhật `<title>` và nút kịch bản nếu muốn), sau đó test nhanh với `?edit=1` để rà soát độ khớp và nhúng `<iframe>` vào file markdown của chương tương ứng.
