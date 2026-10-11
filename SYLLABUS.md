# Đề cương chi tiết — Vibe Coder Go Pro

> **Bản nháp v0.2, ngày 2026-10-10**
> - **Đã viết:** ✅ Phần 1.
> - **Mới có đề cương:** 📝 Phần 2–7. Phần 3 (💡) là phần Claude đề xuất.
> - **Đã chốt:** dự án mẫu gồm 2 cấp (xem ngay bên dưới).
> - **Đang giả định, chờ xác nhận:** công cụ chính là Claude Code. Skill được viết theo chuẩn Agent Skills nên chạy được cả trên Codex.
> - **Còn chờ chốt:** định dạng đầu ra của Cấp 1, license, và có dùng hệ thống thật làm case study hay không.

---

## 🎬 Cam kết với người học: bạn sẽ build được gì

### Cấp 1 — Skill "Video minh họa" (cho chính bạn dùng)

Đây là một skill dành cho AI agent như Claude Code hoặc Codex. Bạn đưa vào một chủ đề bất kỳ, hoặc một link YouTube hay bài viết. Skill trả về một **bộ minh họa video hoàn chỉnh**, gồm:

- **Kịch bản để đọc (teleprompter).** Viết cho tai người nghe, có phần hook đo được độ dài.
- **Storyboard.** Mỗi cảnh minh họa điều gì, và chuyển cảnh ở câu nào.
- **Các cảnh hoạt hình HTML khung dọc 9:16.** Chuyển động theo nhịp lời đọc. Phía trên là hình minh họa, phía dưới chừa chỗ cho người dẫn đặt camera.
- **Trang preview** để duyệt và quay màn hình.
- *(Bản nâng cao)* Tự xuất file MP4 có giọng đọc AI.

Mỗi bước đều có **cổng duyệt**: AI trình bày kết quả, bạn duyệt xong thì AI mới làm tiếp. Đây đúng là tinh thần "bạn là PM, AI là dev". Skill này dựa trên `prepare-to-new-content`, skill mà tác giả đang dùng thật để làm video.

### Cấp 2 — Web app "Studio video minh họa" cho nhiều khách hàng

Ở cấp này, skill được biến thành sản phẩm. Người dùng đăng ký tài khoản, nhập chủ đề và nhận video minh họa ngay trên web. App gồm:

- **Đăng nhập.** Mỗi khách hàng chỉ thấy dự án của mình.
- **AI chạy ở server.** Key bí mật không bao giờ lộ ra trình duyệt.
- **Credit (hạn mức sử dụng).** Trừ credit trước khi chạy, hoàn lại nếu lỗi, và chống lạm dụng.
- **Hàng đợi render.** Có thanh tiến độ, file kết quả được lưu ở chế độ riêng tư.
- **Trang quản trị** dành cho bạn, người chủ app.
- **Đưa lên mạng** với domain riêng, có backup và theo dõi lỗi.

App này dựa trên hệ thống AI Video Studio mà tác giả đang vận hành thật.

### Mức rủi ro của 2 dự án (theo bảng ở Phần 1)

- **Cấp 1 là 🟢 hoặc 🟡.** Chỉ mình bạn dùng, nhưng sẽ thành 🟡 nếu skill gọi API trả phí. Khi đó cần giữ key cẩn thận và kiểm soát chi phí.
- **Cấp 2 là 🔴.** App có đăng nhập, credit (tức là tiền) và dữ liệu khách hàng, nên phải làm đủ cả quy trình lẫn ship-check.

### Lộ trình các phiên bản

| Phiên bản | Nội dung | Học ở |
|---|---|---|
| **Skill v0.1** | Nhập chủ đề → AI viết kịch bản ngắn và chia cảnh → mỗi cảnh là một trang HTML tĩnh → xem preview bằng nút Next/Prev | Phần 3 |
| **Skill v0.2** | Thêm các cổng duyệt: dàn ý → kịch bản → storyboard → dựng cảnh. Các file kết quả là "nguồn sự thật". Thêm script tự kiểm tra cấu trúc | Phần 3, 5 |
| **Skill v0.3** | Thêm animation theo nhịp lời đọc, đúng khung 9:16. AI tự mở trình duyệt, chụp ảnh từng cảnh làm bằng chứng. Thêm test tự động | Phần 5 |
| **Skill v1.0** | Đóng gói thành skill/plugin cài bằng một lệnh, chạy được trên Claude Code và Codex. *Nâng cao:* nghiên cứu nguồn kèm kiểm chứng sự thật, xuất MP4 có giọng đọc AI | Phần 6 |
| **App v1** | Web app cho một người dùng: nhập chủ đề → backend gọi AI, key nằm ở server → xem và tải kết quả | Phần 3 (spec), 4 |
| **App v2** | Đăng nhập và nhiều khách hàng: mỗi khách một không gian riêng, file lưu riêng tư. "Xong khi" vượt qua được stranger test | Phần 5 |
| **App v3** | Credit (trừ trước, hoàn khi lỗi), hàng đợi render, trang quản trị | Phần 5, 6 |
| **App v4** | Đưa lên mạng: domain, HTTPS, backup, theo dõi lỗi, cảnh báo chi phí | Phần 7 |

---

## Nguyên tắc thiết kế khóa học

- **Viết cho người không đọc code.** Mọi kỹ thuật đều quy về ba câu hỏi: hỏi AI cái gì, đòi bằng chứng gì, cài rào chắn ở đâu.
- **Mọi phần dùng cùng một khung:** Mục tiêu → Bài học → Thực hành (Cấp 1 và Cấp 2) → Checklist → Tóm tắt 1 phút → Nguồn.
- **Có số liệu và sự cố thật làm bằng chứng**, kèm nguồn (xem thư mục `research/`).
- **Không phụ thuộc một công cụ duy nhất.** Hướng dẫn chính dùng Claude Code, có ghi chú cho Codex, Cursor và Antigravity.
- **Mức cẩn thận đi theo mức rủi ro** 🟢🟡🔴, xuyên suốt cả khóa.

---

## Phần 1 — Vì sao vibe code cần phương pháp ✅

File: [`lessons/01-vi-sao-can-phuong-phap.md`](lessons/01-vi-sao-can-phuong-phap.md)

- **Mở đầu:** câu chuyện Leo. Ngày đầu khoe "không có dòng code nào viết tay", hai ngày sau "tôi đang bị tấn công".
- **1.1** Định nghĩa vibe coding của Karpathy (2/2025), và ông nhìn lại năm 2026.
- **1.2** Những con số biết nói: Veracode 56%, SusVibes 61% và 10,5%, UpGuard 16.326…
- **1.3** Sáu sự cố có thật kèm bài học, cộng một ngoại lệ là vụ Tea app.
- **1.4** Bảy nguyên nhân gốc, mỗi nguyên nhân chỉ sang phần sẽ dạy cách phòng.
- **1.5** Sơ đồ phương pháp 9 bước.
- **1.6** Tự xếp mức rủi ro cho dự án: 🟢 / 🟡 / 🔴.
- **1.7** Bạn sẽ build gì trong khóa học: Cấp 1 và Cấp 2.

## Phần 2 — Chọn công cụ, cài đặt và các khái niệm nền tảng 📝

**Mục tiêu:** chọn được bộ công cụ hợp túi tiền và trình độ, cài xong môi trường, và hiểu khoảng 25 khái niệm cốt lõi.

- **2.1 Bản đồ công cụ AI coding năm 2026**, chia làm 3 nhóm:
  - App builder chạy trên web: Lovable, Replit, Bolt, v0, Google AI Studio.
  - IDE có AI: Cursor, Windsurf, Google Antigravity, VS Code + GitHub Copilot.
  - Coding agent: Claude Code, OpenAI Codex, Gemini CLI, Copilot CLI.
- **2.2 Bảng so sánh** theo các tiêu chí:
  - giá;
  - độ dễ dùng;
  - mức kiểm soát;
  - có hỗ trợ skill, plugin, hook không;
  - cách deploy;
  - mức độ bị khóa vào một nền tảng;
  - hợp với ai.
- **2.3 Chọn theo tình huống:** chưa từng cài gì / có ngân sách $20 một tháng / muốn miễn phí / đã quen ChatGPT.
- **2.4 Cài đặt từng bước trên Windows và macOS:**
  - Git, Node.js LTS, Python, VS Code, Claude Code, tài khoản GitHub.
  - *Tùy chọn nâng cao:* ffmpeg, dùng để xuất MP4.
  - Checklist tự kiểm tra xem đã cài xong chưa.
  - Các lỗi thường gặp: PATH, quyền truy cập, `python3` trên Windows…
- **2.5 Từ điển khái niệm cho người mới:**
  - LLM, token, context window, prompt, agent, hallucination.
  - Tool, MCP, skill, plugin, hook, subagent, workflow.
  - Repo, Git, commit, branch, GitHub, pull request.
  - Frontend, backend, database, API, API key, `.env`, localhost.
  - Deploy, hosting, domain, HTTPS, VPS, serverless, container.
- **2.6 Mổ xẻ hai dự án mẫu**, để biết sẽ gặp những khái niệm nào ở đâu:
  - Một skill gồm những gì: `SKILL.md`, `references/`, `scripts/`, `assets/`, `tests/`.
  - Một app nhiều khách hàng gồm những gì: web, API, database, nơi lưu file, render, gateway.

**Thực hành Cấp 1:** cài đặt môi trường, chạy thử một skill có sẵn, rồi commit lần đầu lên GitHub.

## Phần 3 — Quy trình làm việc với AI: từ ý tưởng đến tính năng chạy được 💡

**Mục tiêu:** nắm vững vòng làm việc hằng ngày với AI. Đây là quy trình mà Anthropic, OpenAI, Cursor, GitHub, Lovable và Replit cùng khuyên dùng.

- **3.1 Tư duy:** bạn là PM kiêm người kiểm thử, AI là dev. Bạn quyết định *làm gì* và *thế nào là xong*. AI lo *làm thế nào*, và phải chứng minh cho bạn thấy.
- **3.2 Bước 1 — Từ ý tưởng đến SPEC.md:**
  - AI phỏng vấn bạn, mỗi lần một câu.
  - Dùng mẫu SPEC tiếng Việt: dành cho ai, làm gì, KHÔNG làm gì, có dữ liệu gì và ai được xem, mức rủi ro, "Xong khi…".
- **3.3 Bước 2 — Lập plan:**
  - Bật plan mode.
  - Chia thành các task nhỏ, mỗi task kèm cách kiểm tra.
  - Lưu ra file `plan.md`.
- **3.4 Bước 3 — Dựng rào chắn trước khi code:**
  - Bật git.
  - Viết `CLAUDE.md` hoặc `AGENTS.md` thật ngắn.
  - Thêm `.gitignore` và `.env`.
  - Tách dữ liệu test khỏi dữ liệu thật.
  - Giới hạn quyền của agent.
- **3.5 Bước 4 — Vòng lặp nhỏ:**
  - Mỗi lần một thay đổi → kiểm tra → commit.
  - Mỗi task mới mở một chat mới.
  - Sửa 2 lần vẫn không được thì quay lại bản trước.
  - Dùng `/clear` và `/compact` để dọn ngữ cảnh.
- **3.6 Công thức prompt 4 phần:** Mục tiêu / Bối cảnh / Ràng buộc / Xong khi. Kèm 10 prompt mẫu tiếng Việt.
- **3.7 Khi AI bí hoặc đi sai hướng:**
  - mô tả lỗi rõ ràng;
  - gửi kèm ảnh chụp màn hình hoặc log;
  - yêu cầu AI giải thích bằng ngôn ngữ thường;
  - quay lại bản trước.

**Thực hành Cấp 1 (skill v0.1 → v0.2):**
- Viết `SPEC.md` cho skill "Video minh họa": đầu vào, đầu ra, các cổng duyệt, và mục "Xong khi" có thể kiểm tra được.
- Lập plan, dựng rào chắn.
- Build v0.1, sau đó thêm các cổng duyệt để thành v0.2.

**Thực hành Cấp 2:**
- Viết `SPEC.md` và plan cho web app. App ở mức 🔴, nên spec phải nêu rõ: dữ liệu của ai, ai được xem gì, credit tính thế nào.
- Dựng khung App v1.

## Phần 4 — Các sai lầm thường gặp 📝

**Mỗi sai lầm được trình bày theo 5 ý:**
1. Dấu hiệu nhận biết.
2. Vì sao nguy hiểm.
3. Cách phòng.
4. Prompt hoặc lệnh để khắc phục.
5. Sự cố thật đã xảy ra.

**Các nhóm sai lầm:**
- **4.1 Quy trình:**
  - "build cả app trong một prompt";
  - vá chồng lên vá;
  - chat dài vô tận;
  - không commit;
  - để AI tự quyết thiết kế;
  - AI nói "xong rồi" là tin ngay.
- **4.2 Bảo mật:**
  - database ai cũng đọc được, do thiếu RLS hoặc rules;
  - key nằm ở frontend, ví dụ để trong biến `NEXT_PUBLIC_*`;
  - đăng nhập và thanh toán chỉ chặn trên giao diện;
  - dán key vào chat;
  - để dự án ở chế độ công khai.
- **4.3 Vận hành:**
  - cho AI quyền vào hệ thống thật;
  - để AI tự duyệt lệnh phá hủy;
  - không có backup, hoặc chưa từng thử khôi phục;
  - tưởng "undo" khôi phục được cả dữ liệu;
  - tự động deploy mỗi lần merge vào `main` mà không có checklist.
- **4.4 Chi phí:**
  - không đặt hạn mức cho API;
  - để agent chạy vòng lặp không giới hạn;
  - gói tính tiền theo mức dùng mà không có cảnh báo ngân sách;
  - gọi lại AI nhiều lần cho cùng một nội dung thay vì dùng cache.
- **4.5 Thư viện và công cụ:** package do AI bịa ra; tài liệu đã lỗi thời; cài skill hoặc plugin lạ mà không kiểm tra.
- **4.6 Niềm tin:** tin AI tự báo cáo; AI sửa hoặc xóa test cho "pass"; thấy scanner báo "xanh" là tin luôn.
- **4.7 Sai lầm riêng của dự án video:**
  - AI bỏ qua cổng duyệt;
  - kịch bản bịa số liệu, do không có bảng nguồn để kiểm chứng (claim ledger);
  - dùng ảnh hoặc video không rõ bản quyền;
  - dùng ảnh do AI vẽ thay cho ảnh chụp màn hình thật;
  - file preview và kịch bản lệch nhau.

**Thực hành Cấp 2:** "săn lỗi" trong một bản App v1 được cài sẵn lỗi:
- khách A xem được video của khách B;
- key nằm trong bundle phía trình duyệt;
- vượt được giới hạn credit;
- trang admin để công khai;
- không giới hạn tần suất gọi (rate limit).

## Phần 5 — Test tự động và bắt AI đưa bằng chứng 📝

- **5.1 Thang bằng chứng:** lời AI nói < kết quả test < ảnh chụp màn hình hoặc video < bạn tự tay thử.
- **5.2** Biến mục "Xong khi…" trong SPEC thành kế hoạch test viết bằng ngôn ngữ thường.
- **5.3 Cho AI tự mở trình duyệt để kiểm tra**, bằng Claude in Chrome, Playwright MCP hoặc Chrome DevTools MCP.
- **5.4 Test end-to-end với Playwright Test Agents:** planner lập kế hoạch → generator sinh test → healer tự sửa test.
- **5.5 TDD red/green với AI:** viết test trước, rồi mới viết code. Cấm AI sửa hoặc xóa test để cho qua.
- **5.6 Stranger test:** dùng 2 tài khoản và cửa sổ ẩn danh để thử truy cập dữ liệu của người khác.
- **5.7 Review độc lập:** `/code-review`, `/security-review`, nhờ một subagent hoặc một model khác review.
- **5.8 Mẫu "báo cáo bằng chứng"** mà AI phải nộp sau mỗi task.

**Thực hành Cấp 1 (skill v0.3):**
- Script tự kiểm tra cấu trúc các file kết quả.
- Test "kịch bản trong preview khớp 100% với kịch bản đã duyệt".
- AI tự chụp ảnh từng cảnh 9:16 và ghép thành một lưới ảnh để bạn duyệt bằng mắt.

**Thực hành Cấp 2 (App v2 → v3):** dùng các test sau làm điều kiện "Xong khi":
- stranger test giữa hai khách hàng;
- test end-to-end cho luồng tạo video;
- test credit: bị trừ đúng, và được hoàn lại khi lỗi.

## Phần 6 — Đóng gói skill, plugin và hook để không phạm sai lầm 📝

- **6.1 Lời dặn và sự ép buộc:** `CLAUDE.md` chỉ là lời khuyên, còn hook thì luôn chạy.
- **6.2 Các bộ nổi bật:**
  - Superpowers;
  - Spec Kit và OpenSpec;
  - skill của Matt Pocock;
  - Karpathy guidelines;
  - plugin chính thức của Anthropic;
  - Context7.
- **6.3 Combo theo mức rủi ro:**
  - 🟢: Karpathy guidelines, Context7, git.
  - 🟡: thêm grill-me hoặc Superpowers, playwright, code-review.
  - 🔴: thêm Spec Kit hoặc OpenSpec, security-guidance, và hook chặn lệnh phá hủy.
- **6.4** Cài đặt và kiểm tra xem đã hoạt động chưa.
- **6.5 Hook tự viết** (dùng hookify, luật viết bằng ngôn ngữ thường):
  - chặn lệnh phá hủy;
  - chặn AI báo "xong" khi chưa chạy test;
  - quét key bí mật trước khi commit.
- **6.6 Đóng gói skill của chính bạn:**
  - cấu trúc chuẩn Agent Skills;
  - viết phần `description` sao cho agent tự gọi đúng lúc;
  - tách `references/` để tiết kiệm token;
  - đưa test vào trong skill;
  - phát hành qua marketplace trên GitHub để người khác cài bằng một lệnh.
- **6.7 "Go-Pro Kit" của khóa học:** `CLAUDE.md` mẫu, SPEC mẫu, bộ hook và checklist.
- **6.8 An toàn khi cài skill hoặc plugin lạ:** 13,4% skill trên các chợ công khai có lỗi nghiêm trọng.

**Thực hành Cấp 1 (skill v1.0):**
- Đóng gói skill "Video minh họa".
- Chạy thử trên cả Claude Code lẫn Codex.
- Phát hành lên GitHub.

**Thực hành Cấp 2:** cài combo 🔴 trước khi làm phần credit và hàng đợi render (App v3).

## Phần 7 — Deploy ứng dụng 📝

- **7.1 Chọn đường deploy.** So sánh bốn lựa chọn theo: giá, độ khó, hợp với loại app nào, rủi ro chi phí, và **chạy được việc render nặng hay không**.
  - Google AI Studio;
  - Vercel;
  - VPS thuê;
  - toàn bộ trên Cloudflare.
- **7.2 Tách app theo vai trò:** web, API, worker render, database, nơi lưu file. Phần nào nên đặt ở đâu, và vì sao không nên dồn tất cả lên một chỗ.
- **7.3 Checklist trước khi ra mắt (ship-check):**
  - stranger test;
  - key bí mật;
  - phân quyền dữ liệu;
  - credit được tính ở server;
  - cảnh báo ngân sách;
  - backup và đã thử khôi phục;
  - deploy bản preview trước;
  - domain và HTTPS;
  - trang admin không để công khai.
- **7.4 Google AI Studio:** dựng và deploy giao diện nhanh ngay trên trình duyệt, kèm các giới hạn của nó.
- **7.5 Vercel:** kết nối GitHub, khai báo biến môi trường, có bản preview cho mỗi lần push. Worker render phải đặt ở chỗ khác.
- **7.6 VPS thuê:**
  - Docker Compose;
  - Coolify, hoặc reverse proxy kèm HTTPS;
  - firewall;
  - cập nhật bảo mật;
  - chạy với user non-root.
- **7.7 Toàn bộ trên Cloudflare:**
  - Workers hoặc Pages, D1, R2, Queues;
  - Cloudflare Tunnel để đưa máy chủ riêng lên mạng mà không cần mở port;
  - Cloudflare Access để khóa trang admin.
- **7.8 Sau khi ra mắt:** Sentry, log, backup định kỳ, theo dõi chi phí, quy trình deploy an toàn với checklist trước khi merge.

**Thực hành Cấp 2 (App v4):**
- Deploy app lên ít nhất một lựa chọn.
- Chạy ship-check.
- Nộp link kèm báo cáo bằng chứng.

## Phụ lục (đề xuất)

- **A.** Bộ prompt mẫu tiếng Việt.
- **B.** Checklist in ra một trang.
- **C.** Từ điển thuật ngữ Anh–Việt.
- **D.** Xử lý sự cố thường gặp.
- **E.** Khi nào nên thuê dev hoặc chuyên gia review.
- **F.** *(Chờ chốt)* Case study: kiến trúc và quy trình deploy của hệ thống AI Video Studio thật, đã ẩn các chi tiết nhạy cảm.

---

## ❓ Còn chờ chốt

1. **Đầu ra của Cấp 1.**
   - **Khuyên:** phần lõi là các cảnh HTML kèm preview để quay màn hình, giống skill hiện tại. Phần này miễn phí, không cần API key.
   - **Bản nâng cao:** xuất MP4 có giọng đọc AI. Phần này cần API key TTS, nên tiện dạy luôn cách giữ key và kiểm soát chi phí.
2. **License.**
   - **Khuyên:** nội dung dùng CC BY-NC-SA 4.0, code mẫu và Go-Pro Kit dùng MIT.
3. **Case study hệ thống thật (Phụ lục F).** Có đưa vào không? Nếu có, sẽ ẩn các chi tiết nhạy cảm như đường dẫn admin, cấu hình tunnel và port của database.
