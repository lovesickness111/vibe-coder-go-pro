# Kế hoạch sản xuất video — Vibe Coder Go Pro

> **Bản v0.3, ngày 2026-12-15.** File này đi kèm mục [Video và lab trong SYLLABUS.md](../SYLLABUS.md#-video-và-lab). Từ bản này khóa học có 8 phần theo 3 level, và mã video, mã lab đã đánh lại theo số phần mới.

## Ba cách làm video

| Ký hiệu | Cách làm | Dùng cho |
|---|---|---|
| 🟦 **Có sẵn** | Dùng lại clip đã có, cập nhật số liệu nếu cần | Video tư duy đã làm trước đây |
| 🟪 **AI** | Skill `agent-video` (repo `ai-video-pipeline`): giọng clone, cảnh HTML động, ảnh chụp nguồn thật | Video tư duy: khái niệm, so sánh, sự cố |
| 🟥 **Quay** | Quay màn hình kèm giọng thật, sau đó dùng `video-workflow-kit` để edit (video-use cắt khoảng lặng, motion-broll thêm chú thích) | Mọi lab, tức là các thao tác thật |

### Quy tắc chung
- **Khổ hình:** video bài giảng dùng 16:9, 1920×1080. Short quảng bá dùng 9:16, cắt từ video tư duy.
- **Không dùng avatar AI trong lab.** Video tư duy cũng ưu tiên giọng clone kèm hình minh họa, hạn chế dùng avatar.
- **Tính năng phần mềm thật phải có hình thật.** Quy tắc của `agent-video` cấm vẽ giả giao diện. Khi lời đọc nói về một tính năng có thể nhìn thấy, phải chèn ảnh chụp hoặc đoạn quay thật, với `origin: screenshot/recording`. Nếu dùng cảnh dựng lại, phải ghi rõ là "minh họa".
- **Kiểm tra lệnh cài đặt và giá ngay trước khi quay,** vì công cụ thay đổi nhanh.

### Khi làm 🟪 AI với `agent-video`
- Mỗi video là một lần chạy riêng (`init --run-dir`), vì skill không hỗ trợ series.
- Có 3 cổng duyệt: nội dung → sản xuất (trước khi gọi API trả phí) → render. Agent không được tự duyệt.
- Bạn phải tự nghe audio nháp, vì agent không nghe được.
- Đoạn quay chèn vào sẽ bị tắt tiếng, rồi bị cắt hoặc đứng hình cho vừa lời đọc. Chỉ nên chèn đoạn ngắn.
- Video không có phụ đề.
- Máy 8GB thì chạy `--jobs 1` và chạy foreground.

### Khi làm 🟥 Quay
- **Quay:** OBS ở 1920×1080, 30 fps.
  - VS Code phóng to 150%, chữ terminal cỡ 18 trở lên.
  - Tắt thông báo hệ điều hành.
- **An toàn:**
  - chỉ dùng tài khoản và key dành cho test;
  - dùng `.env` mẫu, không bao giờ mở `.env` thật trên màn hình;
  - che email và ID cá nhân.
- **Riêng Level 3 (quay trên code của studio):**
  - chỉ quay trên máy phát triển, với dữ liệu test;
  - không để lộ đường dẫn admin, cấu hình tunnel, port của database hay dữ liệu khách thật;
  - nhánh cài sẵn lỗi cho Phần 6 không bao giờ được merge hay deploy.
- **Thứ tự:** quay đúng theo thứ tự build trong thư mục `demo/` (xem [bên dưới](#thư-mục-demo)).
- **Phần chạy trên trình duyệt** có thể để Playwright tự quay, giống script `capture-github-scrolls.mjs` trong run `ai-video-edit-skills`.
- **Edit bằng video-workflow-kit:**
  1. Cắt khoảng lặng và chỗ vấp.
  2. Thêm chú thích động.
  3. Duyệt toàn bộ bản MP4.
  4. Xuất file.

---

## Thư mục demo

Toàn bộ tài nguyên để quay nằm ngay trong repo khóa học:

```
demo/
  level-1-landing/    start/: nội dung, ảnh, brief của nhân vật giả · final/: trang mẫu hoàn chỉnh
  level-2-skill/      start/: ghi chép kinh nghiệm từ Level 1 · final/: skill đã đóng gói
  level-3-workflow/   studio/: constitution, spec, plan, task, test mẫu, báo cáo bằng chứng (đã ẩn chi tiết nhạy cảm)
                      form-dang-ky/: bài thực hành của học viên, form đăng ký nhận tin cho landing page Level 1 (start/ và final/)
labs/                 trang hướng dẫn từng lab, theo mẫu ở cuối file này
```

- Level 1 và Level 2 có cả đầu vào lẫn kết quả mẫu, học viên làm lại được từ đầu.
- Level 3 không chứa code của studio. Thư mục `studio/` chỉ giữ các file quy trình mà Spec Kit sinh ra, sau khi đã rà để bỏ thông tin nhạy cảm. Thư mục `form-dang-ky/` là bài học viên tự làm lại được từ đầu.

---

## Danh sách video

### Phần 1 — Vì sao vibe code cần phương pháp
| Mã | Video | Cách làm | Nguồn và tình trạng |
|---|---|---|---|
| V1 | Vì sao vibe code cần phương pháp | 🟪 AI | Viết từ `lessons/01-...`. Đoạn METR lấy từ run `ai-prompt-strategy`. Phải sửa cảnh 6 và 7 theo 3 level mới (xem bên dưới) |

### Phần 2 — Công cụ, cài đặt, khái niệm
| Mã | Video | Cách làm | Cần có trước |
|---|---|---|---|
| V2 | Bản đồ công cụ AI coding 2026 và các khái niệm nền tảng | 🟪 AI | — |
| V2b | Tăng reasoning effort có làm AI thông minh hơn? *(short)* | 🟦 + 🟪 | Run `reasoning-effort`: mới có research. Dùng cho mục 2.5, nối sang 3.8 |
| L2.1 | Cài Git, Node.js LTS, VS Code trên Windows | 🟥 Quay | Máy sạch hoặc máy ảo |
| L2.2 | Cài Claude Code, đăng nhập, giao việc đầu tiên | 🟥 Quay | L2.1 |
| L2.3 | GitHub: tạo repo, agent commit và push lần đầu | 🟥 Quay | L2.2 |
| L2.4 | Cài skill Hallmark và plugin `frontend-design`, chạy thử trên trang nháp | 🟥 Quay | L2.3 |

### Phần 3 — Quy trình làm việc với AI (Level 1: landing page)
| Mã | Video | Cách làm | Cần có trước |
|---|---|---|---|
| V3 | Bạn là PM, AI là dev: quy trình 5 bước | 🟪 AI | — |
| V3.8 | Quản lý context và tiết kiệm token | 🟦 + 🟪 | Dùng lại kịch bản run `claude-code-optimize-token`, làm lại phần hình (xem việc cần làm bên dưới) |
| L3.1 | Agent phỏng vấn để viết `SPEC.md` cho landing page | 🟥 Quay | L2.4, `demo/level-1-landing/start/` |
| L3.2 | Plan mode để có `plan.md` | 🟥 Quay | L3.1 |
| L3.3 | Dựng rào chắn: git, `CLAUDE.md`, `.gitignore`, quyền | 🟥 Quay | L3.2 |
| L3.4 | Vòng lặp nhỏ để dựng khung trang, quay lại bản trước bằng git | 🟥 Quay | L3.3 |
| L3.5 | Làm giao diện bằng Hallmark, soi đến khi sạch, kiểm tra trên điện thoại | 🟥 Quay | L3.4 |
| L3.6 | Quản lý context khi làm thật | 🟥 Quay | L3.5 |
| L3.7 | Đưa trang lên GitHub Pages | 🟥 Quay | L3.5 |

### Phần 4 — Skill, plugin, hook (Level 2: đóng gói kinh nghiệm)
| Mã | Video | Cách làm | Cần có trước |
|---|---|---|---|
| V4 | Lời dặn và sự ép buộc: skill, plugin, hook | 🟪 AI | — |
| V4b | Đừng trả tiền mua skill edit video *(bonus)* | 🟦 Có sẵn | Run `ai-video-edit-skills`: storyboard đã duyệt, chưa đăng. Cập nhật giá trước khi đăng |
| V4c | Case study `video-workflow-kit` | 🟥 Quay | L4.6 |
| L4.1 | Gom những điều đã dặn đi dặn lại ở Level 1 thành `references/` và checklist | 🟥 Quay | L3.7 |
| L4.2 | Viết `SKILL.md` và `description`, thử ở phiên mới | 🟥 Quay | L4.1 |
| L4.3 | Tự viết hook: chặn lệnh phá hủy, quét key, thử để chắc hook chặn được | 🟥 Quay | L4.2 |
| L4.4 | Phát hành qua marketplace GitHub, cài trên máy sạch, chạy trên Codex | 🟥 Quay | L4.3 |
| L4.5 | Combo công cụ theo mức rủi ro 🟢 → 🟡 → 🔴 | 🟥 Quay | L4.2 |
| L4.6 | Nâng `video-workflow-kit` lên plugin có hook | 🟥 Quay | Kit 0.2.0 đã chạy trọn vẹn trên máy sạch |
| L4.7 | Kiểm tra một skill lạ trước khi cài | 🟥 Quay | — |

### Phần 5 — Agentic coding workflow (Level 3: studio)
| Mã | Video | Cách làm | Cần có trước |
|---|---|---|---|
| V5 | Agentic coding workflow: để agent code trên hệ thống thật mà không phá | 🟪 AI | — |
| L5.1 | Cài uv và Spec Kit, kiểm tra đã cài xong | 🟥 Quay | Python 3.11+, PowerShell 7 |
| L5.2 | `specify init --here` trên nhánh mới của studio, viết constitution | 🟥 Quay | L5.1 |
| L5.3 | Một tính năng mới: specify → plan → tasks | 🟥 Quay | L5.2. Chốt tính năng trước khi quay |
| L5.4 | Implement → converge đến khi `Converged`, mỗi task một commit | 🟥 Quay | L5.3 |
| L5.5 | Sửa một lỗi thật bằng quy trình Bug fixing | 🟥 Quay | L5.2 |
| L5.6 | *(Tùy chọn)* Làm một tính năng nhỏ bằng Superpowers hoặc poteto-mode để so sánh | 🟥 Quay | L5.4 |

### Phần 6 — Sai lầm thường gặp
| Mã | Video | Cách làm | Cần có trước |
|---|---|---|---|
| V6 | Những sai lầm kinh điển khi vibe code | 🟪 AI | Ảnh chụp các sự cố thật trong `research/` |
| L6.1 | Tìm key bị lộ phía trình duyệt bằng DevTools | 🟥 Quay | Nhánh studio cài sẵn lỗi, chỉ chạy trên máy phát triển |
| L6.2 | Đổi ID trên URL để xem dữ liệu của khách khác | 🟥 Quay | Nhánh cài sẵn lỗi |
| L6.3 | Vượt credit, vào admin công khai, gọi API liên tục khi không có rate limit | 🟥 Quay | Nhánh cài sẵn lỗi |
| L6.4 | Nhờ agent sửa bằng Bug fixing, chạy `/security-review`, đòi bằng chứng | 🟥 Quay | L6.1–L6.3 |

### Phần 7 — Test và bằng chứng
| Mã | Video | Cách làm | Cần có trước |
|---|---|---|---|
| V7 | [Kiểm thử với AI — từ Unit đến End-to-end](https://youtu.be/rTDa7X56ujU) | 🟦 Có sẵn | Đã đăng. Kiểm tra video đã nói về stranger test và review độc lập chưa |
| V7b | Review code do AI viết mà không cần đọc hết | 🟦 + 🟪 | Run `review-code-ai`: mới có research. Dùng cho mục 7.1, 7.7 và 7.8 |
| L7.1 | Cài Playwright, chạy test mẫu, mở báo cáo, cài Playwright MCP/CLI cho agent | 🟥 Quay | L5.4 |
| L7.2 | Từ mục "Xong khi" ra test, agent giải thích test, Playwright Test Agents | 🟥 Quay | L7.1 |
| L7.3 | TDD đỏ → xanh, luật cấm sửa test | 🟥 Quay | L7.2 |
| L7.4 | Test hồi quy: chạy lại toàn bộ test, hook chặn báo xong khi test còn đỏ, thêm test cho lỗi cũ | 🟥 Quay | L7.3 |
| L7.5 | Bằng chứng: chụp ảnh, trace viewer, báo cáo bằng chứng | 🟥 Quay | L7.4 |
| L7.6 | Stranger test với 2 tài khoản | 🟥 Quay | L7.1, 2 tài khoản test của studio |
| L7.7 | *(Tùy chọn)* Test tự chạy trên GitHub Actions | 🟥 Quay | L7.4 |

### Phần 8 — Deploy
| Mã | Video | Cách làm | Cần có trước |
|---|---|---|---|
| V8 | Chọn đường deploy và tách app theo vai trò | 🟪 AI | — |
| L8.1 | Deploy nhanh với Google AI Studio | 🟥 Quay | — |
| L8.2 | Vercel: GitHub, biến môi trường, bản preview | 🟥 Quay | Dự án Level 3 |
| L8.3 | VPS: Docker Compose, HTTPS, firewall, user non-root | 🟥 Quay | Dự án Level 3 |
| L8.4 | Cloudflare: Pages/Workers, D1, R2, Tunnel, Access | 🟥 Quay | Dự án Level 3 |
| L8.5 | Ship-check, backup và thử khôi phục | 🟥 Quay | L8.2–L8.4 |
| L8.6 | Sentry và cảnh báo ngân sách | 🟥 Quay | L8.5 |

**Tổng cộng:** 10 video tư duy, 1 short, 1 video bonus, 1 video case study và 41 lab.

---

## Việc cần làm với clip có sẵn

### V1 — run `vcgp-p1-phuong-phap`
- **Hiện trạng:** cổng nội dung đã duyệt ngày 25/10, 9 panel B-roll đã render, chưa quay nhép môi.
- **Phải sửa vì sản phẩm đầu ra đã đổi (15/12):**
  - cảnh 6 (giới thiệu series): kể lại 7 phần sau video mở đầu theo thứ tự mới;
  - cảnh 7 (sản phẩm): thay 2 sản phẩm cũ bằng 3 level.
- **Làm:** viết lại lời 2 cảnh, duyệt lại cổng nội dung, lồng tiếng lại 2 đoạn, làm lại 2 panel. Các cảnh khác giữ nguyên.

### V2b — run `reasoning-effort`
- **Hiện trạng:** mới xong research (26/10), chưa có kịch bản. Video gốc là một short tiếng Việt dài khoảng 2 phút.
- **Ý chính:** tăng reasoning effort giúp model chia nhỏ vấn đề, cân nhắc nhiều hướng và rà lại giả định kỹ hơn. Nhưng nó không thêm kiến thức hay năng lực nền, tức là AI làm kỹ hơn chứ không thông minh hơn.
- **Làm:** short 9:16, khoảng 1–2 phút. Bài 2.5 nhúng short này khi giải thích khái niệm.
- **Nối sang 3.8:** effort càng cao thì càng tốn token và thời gian, nên chỉ bật mức cao cho việc khó.
- **Cần kiểm tra lại:** tên và các mức effort hiện có trong Claude Code và Codex, vì giao diện đổi nhanh.

### V3.8 — run `claude-code-optimize-token`
- **Hiện trạng:** chưa đăng. Kịch bản cuối có 949 từ, khoảng 6 phút, khổ 9:16, có dải người dẫn.
- **Vấn đề:** storyboard và preview vẫn theo bản nháp cũ ("80%", "200k", `.claudeignore`), nên **lệch với kịch bản cuối**. Phải làm lại phần hình.
- **Số liệu cần kiểm tra lại:**
  - Caveman 8,5% / 65% (JetBrains);
  - RTK 70%;
  - Ponytail 22%;
  - context window 200k.
- **Cần xác minh:** `.claudeignore` có được Claude Code hỗ trợ chính thức không.
- **Làm 2 bản:** 16:9 cho bài 3.8, và short 9:16 cho kênh.
- **Bổ sung:** 4 lỗi context của IBM (Poisoning, Distraction, Confusion, Clash).

### V4b — run `ai-video-edit-skills`
- **Hiện trạng:** chưa đăng. Kịch bản 1.300 từ, khoảng 8,5 phút, khổ 3:4, chỉ có giọng đọc. Storyboard đã duyệt ngày 22/10.
- **Kiểm tra lại các giá trong `research/claim_ledger.json` trước khi đăng:**
  - GPT-6 Luna và GPT-6.1 Sol;
  - gpt-transcribe;
  - Codex credit;
  - license miễn phí của Remotion;
  - Zernio;
  - số người đăng ký kênh Nate Herk;
  - SHA của các repo.
- **Sửa thêm:** cảnh 22 đang bảo người xem xuất 16:9, cần kiểm tra lại cho khớp khổ hình.

### V7 — "Kiểm thử với AI"
- **Hiện trạng:** đã đăng.
- **Việc cần làm:** đối chiếu nội dung video với 7.1–7.8. Phần nào video chưa nói tới thì lab L7.x sẽ bổ sung, không làm lại video.

### V7b — run `review-code-ai`
- **Hiện trạng:** mới xong research (27/10), chưa có kịch bản. Video gốc dài khoảng 4,5 phút.
- **Ý chính:**
  - không cần đọc hết từng dòng, nhưng phải đọc kỹ phần lõi: đăng nhập, thanh toán, kết nối database;
  - tính năng mới thì bật bằng feature flag;
  - bắt AI đưa bằng chứng: unit test, ảnh chụp màn hình;
  - không để AI tự review code của chính nó.
- **Nối với khóa:** thang bằng chứng (7.1), review độc lập (7.7), mẫu báo cáo bằng chứng (7.8).
- **Cần viết lại cho người không đọc code:** các ví dụ trong video gốc dành cho dev, ví dụ lỗi `=` thay vì `===`. Bản cho khóa nên đổi sang câu hỏi giao cho agent và bằng chứng cần đòi.
- **Làm 2 bản:** 16:9 cho bài giảng, và short 9:16 cho kênh.

### V4c / L4.6 — `video-workflow-kit`
- **Hiện trạng:** kit đang ở bản 0.2.0 prerelease. Chưa chạy trọn vẹn trên máy sạch, chưa có bài đăng thử, chưa phải plugin Claude Code, chưa có hook.
- **Việc cần làm:** hoàn thiện các điểm trên trước khi quay.

### Không đưa vào khóa: run `orca-agent-ide`
- Orca là app mã nguồn mở để chạy nhiều coding agent song song. Đây là kỹ thuật nâng cao, người học không đọc code chưa cần tới.
- Run này dùng làm video cho kênh. Bài 2.1 có thể nhắc tên Orca một dòng.

---

## Thứ tự sản xuất (theo thứ tự build)

1. **Đợt 1, môi trường:** V1 (sau khi sửa cảnh 6 và 7), V2, V2b, L2.1–L2.4.
2. **Đợt 2, Level 1:** V3, V3.8, L3.1–L3.7. Chuẩn bị `demo/level-1-landing/start/` trước khi quay.
3. **Đợt 3, Level 2:** V4, V4b, L4.1–L4.7, V4c.
4. **Đợt 4, Level 3:** V5, L5.1–L5.6.
5. **Đợt 5, săn lỗi và test:** V6. Tạo nhánh studio cài sẵn lỗi, rồi quay L6.1–L6.4. Sau đó V7, V7b, L7.1–L7.7.
6. **Đợt 6, deploy:** V8, L8.1–L8.6.

---

## Mẫu trang lab

Mỗi lab có một trang `labs/LX.Y-<ten-ngan>.md` trong repo khóa học:

```markdown
# LX.Y — <Tên lab>

**Mục tiêu:** <một kết quả kiểm chứng được>
**Video:** <link> · **Thời lượng:** <phút>
**Bắt đầu từ:** `demo/level-N-<ten>/start/`, hoặc kết quả của lab trước

## Chuẩn bị
- ...

## Các bước
1. Lệnh: `...`
2. Nhắn agent (copy nguyên văn):
   > ...
3. Kiểm tra: ...

## Kết quả mong đợi
<ảnh chụp, hoặc mô tả "xong khi">

## Lỗi thường gặp
| Dấu hiệu | Cách xử lý |
|---|---|

## Đối chiếu
So kết quả của bạn với `demo/level-N-<ten>/final/`.
```
