# Đề cương chi tiết — Vibe Coder Go Pro

> **Bản nháp v0.4, ngày 2026-12-16**
> - **Đã viết:** ✅ Phần 1.
> - **Mới có đề cương:** 📝 Phần 2–8. Phần 3 (💡) là phần Claude đề xuất.
> - **Đã chốt:**
>   - Sản phẩm đầu ra gồm 3 level (xem ngay bên dưới), thay cho 2 cấp cũ. Khóa học xếp lại thành 8 phần theo 3 level này (chốt ngày 2026-12-15).
>   - Mỗi phần có 1 video tư duy và nhiều video lab quay màn hình (xem [Video và lab](#-video-và-lab)).
>   - Video bài giảng dùng khổ 16:9, short quảng bá dùng 9:16. Lab không dùng avatar AI.
>   - Công cụ chính là Claude Code (chốt ngày 2026-12-15). Skill được viết theo chuẩn Agent Skills nên chạy được cả trên Codex.
>   - Quy trình chính của Level 3 là [Spec Kit](https://github.com/github/spec-kit). Khóa học bỏ bộ addyosmani/agent-skills.
>   - Mọi tài nguyên demo nằm ngay trong repo này, ở thư mục `demo/`.
>   - Thêm bài 3.8 "Quản lý context".
>   - Bài thực hành Level 3 của học viên là thêm form đăng ký nhận tin cho landing page ở Level 1 (chốt ngày 2026-12-16).
>   - License: nội dung dùng CC BY-NC-SA 4.0, code mẫu và Go-Pro Kit dùng MIT (chốt ngày 2026-12-16, xem README).

---

## 🎬 Cam kết với người học: bạn sẽ build được gì

### Level 1 — Landing page có gu, không "nhìn ra AI làm"

Bạn làm một trang giới thiệu (landing page) cho chính mình hoặc cho công việc của mình, tương tự [devxin.tech](https://devxin.tech/) của tác giả. Trang có:

- giao diện có gu riêng, không dính những mẫu giao diện mà AI hay lặp lại;
- bố cục chạy tốt trên điện thoại;
- hiệu ứng khi cuộn trang *(tùy chọn)*;
- địa chỉ miễn phí trên mạng, dạng `ten-ban.github.io`, không cần mua domain.

Công cụ dùng ở level này:
- skill [Hallmark](https://github.com/Nutlope/hallmark) (Together AI, license MIT). Skill có 50 theme và tự soi trang trong trình duyệt để tìm những chi tiết "nhìn ra AI làm";
- plugin `frontend-design` của Anthropic;
- engine cuộn trang [ScrollCraft](https://github.com/nateherkai/scroll-craft) (license MIT);
- GitHub Pages để đưa trang lên mạng. Phương án khác là Cloudflare Pages, với địa chỉ dạng `*.pages.dev`.

Trang mẫu trong khóa là trang của một nhân vật giả, để repo công khai không chứa thông tin cá nhân thật. Bạn thay bằng thông tin của mình.

**Mức rủi ro: 🟢.** Đây là trang tĩnh, không có đăng nhập và không lưu dữ liệu của ai. Bạn chỉ cần cân nhắc thông tin cá nhân nào sẽ để công khai.

### Level 2 — Đóng gói kinh nghiệm thành skill

Những gì bạn rút ra khi làm Level 1 được gom lại thành một skill, gồm gu thiết kế, checklist soi lỗi giao diện và các bước đưa trang lên mạng. Lần sau chỉ cần nhắn "làm landing page cho X", agent sẽ tự làm theo đúng cách bạn đã làm, bạn không phải dặn lại từ đầu. Skill có:

- `SKILL.md`, với phần `description` viết sao cho agent tự gọi skill đúng lúc;
- `references/` chứa gu thiết kế và checklist, để agent chỉ đọc khi cần;
- `scripts/` để tự kiểm tra kết quả;
- hook chặn những việc bạn không cho agent làm;
- cài được bằng một lệnh qua marketplace trên GitHub, chạy được trên Claude Code và Codex.

Kinh nghiệm khác cũng đóng gói theo cách này được: quy trình viết bài, làm báo cáo, edit video… Case study của level này là `video-workflow-kit`, bộ kit tác giả đóng gói từ chính quy trình edit video của mình.

**Mức rủi ro: 🟢.** Mức này chuyển sang 🟡 nếu skill gọi API trả phí. Khi đó bạn sẽ học cách giữ key an toàn và kiểm soát chi phí.

### Level 3 — Agentic coding workflow trên một hệ thống thật

Ở level này, tác giả thêm tính năng mới cho AI Video Studio (studio.devxin.tech). Đây là hệ thống tác giả đang vận hành: có đăng nhập, mỗi khách một không gian riêng, có credit, hàng đợi render và trang quản trị. Mỗi tính năng đi qua cùng một quy trình:

1. Spec Kit: viết constitution (bộ nguyên tắc của dự án) một lần, rồi với mỗi tính năng đi qua các bước specify → plan → tasks → implement → converge.
2. Agent sinh code theo từng task.
3. Test tự động, review bảo mật, và bằng chứng cho từng tiêu chí "Xong khi…".
4. Deploy qua checklist.

Mục tiêu là code an toàn và dễ bảo trì. Mỗi tính năng để lại spec, plan, test và báo cáo bằng chứng trong repo, nên người sau, hay agent ở phiên sau, đọc vào là hiểu. Khóa học cũng giới thiệu [Superpowers](https://github.com/obra/superpowers) và poteto-mode (bộ [pstack](https://github.com/cursor/plugins/tree/main/pstack)) để so sánh.

Code của studio không nằm trong repo này. Repo chỉ giữ spec, plan, task, test mẫu và báo cáo bằng chứng, đã ẩn các chi tiết nhạy cảm như đường dẫn admin, cấu hình tunnel và port của database.

Bạn áp dụng cùng quy trình đó lên chính landing page ở Level 1: thêm form đăng ký nhận tin có lưu dữ liệu, kèm trang quản trị để xem danh sách đăng ký. Dự án nhỏ, nhưng đủ chỗ để học spec, test và các lỗi bảo mật như lộ key, xem được dữ liệu người khác, spam form. Bản mẫu của form này nằm trong `demo/level-3-workflow/`.

**Mức rủi ro: 🔴.** Hệ thống có đăng nhập, có tiền (credit) và có dữ liệu khách hàng, nên phải làm đủ cả quy trình lẫn ship-check.

### Lộ trình theo level

| Mốc | Nội dung | Học ở |
|---|---|---|
| **L1 v0.1** | SPEC cho trang: dành cho ai, cần nói gì, thứ tự các mục, gu thiết kế, "Xong khi…". Dựng khung trang chạy ở máy | Phần 3 |
| **L1 v1.0** | Làm giao diện bằng Hallmark, soi sạch các chi tiết "nhìn ra AI làm", chạy tốt trên điện thoại, đưa lên GitHub Pages | Phần 3 |
| **L2 v0.1** | Gom kinh nghiệm Level 1 thành skill: `SKILL.md`, `references/`, checklist | Phần 4 |
| **L2 v1.0** | Thêm script kiểm tra và hook, đóng gói thành plugin cài bằng một lệnh, chạy trên Claude Code và Codex | Phần 4, 7 |
| **L3 bước 1** | Cài Spec Kit vào studio, viết constitution từ những nguyên tắc code hiện tại đang theo | Phần 5 |
| **L3 bước 2** | Một tính năng mới đi trọn specify → plan → tasks → implement → converge | Phần 5 |
| **L3 bước 3** | Săn lỗi bảo mật trên một nhánh cài sẵn lỗi, sửa kèm bằng chứng | Phần 6 |
| **L3 bước 4** | Test tự động: end-to-end, stranger test, test credit, test hồi quy | Phần 7 |
| **L3 bước 5** | Deploy tính năng mới: ship-check, backup, theo dõi lỗi, cảnh báo chi phí | Phần 8 |

---

## Nguyên tắc thiết kế khóa học

- **Viết cho người không đọc code.** Mọi kỹ thuật đều quy về ba câu hỏi: hỏi AI cái gì, đòi bằng chứng gì, cài rào chắn ở đâu.
- **Mọi phần dùng cùng một khung:** Mục tiêu → Bài học → Thực hành (theo level của phần đó) → Checklist → Tóm tắt 1 phút → Nguồn.
- **Có số liệu và sự cố thật làm bằng chứng**, kèm nguồn (xem thư mục `research/`).
- **Không phụ thuộc một công cụ duy nhất.** Hướng dẫn chính dùng Claude Code, có ghi chú cho Codex, Cursor và Antigravity.
- **Mức cẩn thận đi theo mức rủi ro** 🟢🟡🔴, xuyên suốt cả khóa.
- **Một quy trình xuyên suốt cho code thật:** Spec Kit của GitHub (license MIT). Các bước constitution → specify → plan → tasks → implement → converge khớp với quy trình 5 bước ở Phần 3. Spec Kit chạy được trên Claude Code, Codex, Copilot và nhiều agent khác.

## 🎥 Video và lab

Mỗi phần có hai loại video:

- **Video tư duy (5–10 phút):** giải thích *vì sao* và *khi nào*. Video này dùng lại clip đã có, hoặc làm bằng AI với skill `agent-video` (giọng đọc clone, hình minh họa, ảnh chụp nguồn thật).
- **Video lab (5–15 phút mỗi video):** quay màn hình, giọng thật, chỉ *gõ lệnh gì, nhắn agent thế nào, kết quả trông ra sao*. Sau khi quay, video được video-workflow-kit cắt khoảng lặng và thêm chú thích động.

Quy ước cho lab:

- Lab được quay **trong lúc build sản phẩm thật**, theo đúng thứ tự trong khóa, trên máy phát triển của tác giả.
- Tài nguyên của từng level nằm trong thư mục `demo/` của repo này. Mỗi level có `start/` là đầu vào (nội dung, ảnh, brief) và `final/` là kết quả mẫu để bạn tự đối chiếu. Level 3 thì chỉ có spec, plan, task, test và báo cáo bằng chứng, vì code của studio không công khai.
- Mỗi lab có một trang markdown trong thư mục `labs/`, gồm: mục tiêu, điểm bắt đầu, prompt nguyên văn, lệnh, kết quả mong đợi, lỗi thường gặp.
- Các lệnh cài đặt được kiểm tra lại với tài liệu chính thức ngay trước khi quay.

Kế hoạch sản xuất chi tiết, gồm video nào dùng lại, video nào làm bằng AI và video nào cần quay, nằm ở [`videos/PLAN.md`](videos/PLAN.md).

---

## Phần 1 — Vì sao vibe code cần phương pháp ✅

File: [`lessons/01-vi-sao-can-phuong-phap.md`](lessons/01-vi-sao-can-phuong-phap.md)

- **Mở đầu:** câu chuyện Leo. Ngày đầu khoe "không có dòng code nào viết tay", hai ngày sau "tôi đang bị tấn công".
- **1.1** Định nghĩa vibe coding của Karpathy (2/2025), và ông nhìn lại năm 2026.
- **1.2** Những con số biết nói: Veracode 56%, SusVibes 57% và 11,8%, UpGuard 16.326…
- **1.3** Sáu sự cố có thật kèm bài học, cộng một ngoại lệ là vụ Tea app.
- **1.4** Bảy nguyên nhân gốc, mỗi nguyên nhân chỉ sang phần sẽ dạy cách phòng.
- **1.5** Sơ đồ phương pháp 9 bước.
- **1.6** Tự xếp mức rủi ro cho dự án: 🟢 / 🟡 / 🔴.
- **1.7** Bạn sẽ build gì trong khóa học: 3 level.

**🎥 Video:**
- *Tư duy:* "Vì sao vibe code cần phương pháp". Làm bằng AI, dùng ảnh chụp bài báo và sự cố thật. Đoạn về nghiên cứu METR (cảm thấy nhanh hơn 20% nhưng thực tế chậm hơn 19%) lấy lại từ clip "AI viết code nhanh, vì sao sản phẩm vẫn đến tay người dùng chậm?".
- *Lab:* không có. Phần này chỉ có bài tự xếp mức rủi ro cho dự án.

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
  - Git, Node.js LTS, VS Code, Claude Code, tài khoản GitHub.
  - *Cho Level 3:* Python 3.11+, uv, và PowerShell 7 trên Windows. Spec Kit cần cả ba.
  - Checklist tự kiểm tra xem đã cài xong chưa.
  - Các lỗi thường gặp: PATH, quyền truy cập, `python3` trên Windows…
- **2.5 Từ điển khái niệm cho người mới:**
  - LLM, token, context window, prompt, agent, hallucination, reasoning effort.
  - Tool, MCP, skill, plugin, hook, subagent, workflow.
  - Repo, Git, commit, branch, GitHub, pull request.
  - Frontend, backend, database, API, API key, `.env`, localhost.
  - Deploy, hosting, domain, HTTPS, VPS, serverless, container.
- **2.6 Mổ xẻ 3 level**, để biết sẽ gặp những khái niệm nào ở đâu:
  - Một landing page gồm những gì: HTML, CSS, ảnh, font, và nơi host trang tĩnh.
  - Một skill gồm những gì: `SKILL.md`, `references/`, `scripts/`, `assets/`, `tests/`.
  - Một hệ thống nhiều khách hàng như AI Video Studio gồm những gì: web, API, database, nơi lưu file, worker render, gateway.

**Thực hành Level 1:** cài đặt môi trường, cài skill Hallmark và chạy thử trên một trang nháp, rồi commit lần đầu lên GitHub.

**🎥 Video:**
- *Tư duy:*
  - "Bản đồ công cụ AI coding 2026 và các khái niệm nền tảng". Làm bằng AI.
  - Short "Tăng reasoning effort có làm AI thông minh hơn?" cho bài 2.5.
- *Lab:*
  - **L2.1** Cài Git, Node.js LTS và VS Code trên Windows, rồi tự kiểm tra bằng `git --version` và `node -v`. Bài viết có ghi chú cho macOS.
  - **L2.2** Cài Claude Code, đăng nhập, và giao việc đầu tiên. Có ghi chú cho Codex.
  - **L2.3** Tạo tài khoản và repo GitHub, nhờ agent commit rồi push lần đầu, sau đó tự kiểm tra trên web.
  - **L2.4** Cài skill Hallmark và plugin `frontend-design`, chạy thử trên một trang nháp.

## Phần 3 — Quy trình làm việc với AI: làm Level 1 💡

**Mục tiêu:** nắm vững vòng làm việc hằng ngày với AI, và dùng nó để làm xong landing page Level 1. Đây là quy trình mà Anthropic, OpenAI, Cursor, GitHub, Lovable và Replit cùng khuyên dùng.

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
- **3.8 Quản lý context:** vì sao chat càng dài thì AI càng kém (*context rot*).
  - Bốn lỗi context và cách sửa tương ứng:
    - **Poisoning** (một kết luận sai lọt vào và bị coi là sự thật) → **Validate:** kiểm chứng trước khi ghi kết luận.
    - **Distraction** (lịch sử quá dài lấn át việc chính) → **Compact:** tóm tắt, chuyển thông tin ra file.
    - **Confusion** (quá nhiều tool) → **Curate:** chỉ bật đúng tool và MCP mà việc đó cần.
    - **Clash** (hai thông tin mâu thuẫn cùng nằm trong context) → **Prune:** xóa bản cũ, mở phiên mới chỉ với trạng thái đã sửa.
  - Thao tác:
    - dùng `/context`, `/compact`, `/clear`;
    - lưu trạng thái ra file (`SPEC.md`, `plan.md`) rồi mở phiên mới cho mỗi task;
    - giới hạn những file agent được đọc;
    - lọc bớt output dài của terminal.
  - Nguồn: [`research/source-reviews/2026-10-ibm-context-engineering.md`](research/source-reviews/2026-10-ibm-context-engineering.md).
- **3.9 Giao diện có gu, không "nhìn ra AI làm":**
  - vì sao trang do AI làm hay giống nhau;
  - đưa gu của bạn vào SPEC: trang mẫu bạn thích, màu, font có đủ dấu tiếng Việt, giọng văn;
  - dùng Hallmark: chọn theme, để skill tự soi trang trong trình duyệt, sửa đến khi sạch;
  - kiểm tra bằng mắt trên điện thoại và máy tính.
- **3.10 Đưa trang lên mạng miễn phí, không cần mua domain:**
  - GitHub Pages, địa chỉ dạng `ten-ban.github.io`;
  - phương án khác: Cloudflare Pages;
  - trước khi công khai, rà lại xem trang có lộ số điện thoại, email riêng hay file nháp nào không.

**Thực hành Level 1 (v0.1 → v1.0):**
- Viết `SPEC.md` cho landing page, có mục "Xong khi" kiểm tra được.
- Lập plan, dựng rào chắn.
- Dựng khung trang, làm giao diện bằng Hallmark, rồi đưa lên GitHub Pages.

**🎥 Video:**
- *Tư duy:*
  - "Bạn là PM, AI là dev: quy trình 5 bước". Làm bằng AI.
  - "Quản lý context và tiết kiệm token" cho bài 3.8. Dùng lại kịch bản clip tối ưu token, nhưng làm lại phần hình và cập nhật số liệu.
- *Lab* (Level 1):
  - **L3.1** Để agent phỏng vấn bạn rồi viết `SPEC.md` cho landing page.
  - **L3.2** Bật plan mode để có `plan.md`, mỗi task kèm cách kiểm tra.
  - **L3.3** Dựng rào chắn: git, `CLAUDE.md` thật ngắn, `.gitignore`, giới hạn quyền của agent.
  - **L3.4** Vòng lặp nhỏ để dựng khung trang: mỗi mục → kiểm tra → commit. Khi agent đi sai thì quay lại bản trước bằng git.
  - **L3.5** Làm giao diện bằng Hallmark: chọn theme, cho skill soi trang, sửa đến khi sạch, kiểm tra trên điện thoại.
  - **L3.6** Quản lý context khi làm thật: xem `/context`, dùng `/compact`, lưu trạng thái, `/clear` rồi mở phiên mới.
  - **L3.7** Đưa trang lên GitHub Pages, mở thử trên điện thoại và trong cửa sổ ẩn danh.

## Phần 4 — Đóng gói kinh nghiệm thành skill, plugin và hook: làm Level 2 📝

- **4.1 Lời dặn và sự ép buộc:** `CLAUDE.md` chỉ là lời khuyên, còn hook thì luôn chạy.
- **4.2 Kinh nghiệm nào đáng đóng gói:** việc bạn làm đi làm lại, đã làm đúng ít nhất một lần, và có cách kiểm tra kết quả. Với Level 1, đó là gu thiết kế, checklist soi giao diện và các bước đưa trang lên mạng.
- **4.3 Đóng gói skill của chính bạn:**
  - cấu trúc chuẩn Agent Skills;
  - viết phần `description` sao cho agent tự gọi đúng lúc;
  - tách `references/` để tiết kiệm token;
  - đưa script kiểm tra và test vào trong skill;
  - phát hành qua marketplace trên GitHub để người khác cài bằng một lệnh.
- **4.4 Hook tự viết** (dùng hookify, luật viết bằng ngôn ngữ thường):
  - chặn lệnh phá hủy;
  - quét key bí mật trước khi commit.
- **4.5 Các bộ nổi bật:**
  - plugin chính thức của Anthropic: `frontend-design`, `code-review`, `security-guidance`, `hookify`;
  - Hallmark;
  - skill của Matt Pocock;
  - Karpathy guidelines;
  - Context7.
- **4.6 Combo theo mức rủi ro:**
  - 🟢: Karpathy guidelines, Context7, git.
  - 🟡: thêm grill-me hoặc Superpowers, playwright, code-review.
  - 🔴: thêm Spec Kit (Phần 5), security-guidance, và hook chặn lệnh phá hủy.
- **4.7 "Go-Pro Kit" của khóa học:** `CLAUDE.md` mẫu, SPEC mẫu, bộ hook và checklist.
- **4.8 An toàn khi cài skill hoặc plugin lạ:** 13,4% skill trên các chợ công khai có lỗi nghiêm trọng.

**Thực hành Level 2 (v0.1 → v1.0):**
- Đóng gói skill "landing page theo gu của bạn" từ những gì đã làm ở Level 1.
- Mở phiên mới, nhờ agent làm trang cho một người khác, xem agent có tự gọi skill và làm ra đúng gu không.
- Chạy thử trên cả Claude Code lẫn Codex, rồi phát hành lên GitHub.

**🎥 Video:**
- *Tư duy:* "Lời dặn và sự ép buộc: skill, plugin và hook". Làm bằng AI.
- *Bonus:* dùng lại clip "Đừng trả tiền mua skill edit video". Clip này nói về cách chọn và kiểm tra skill của người khác (4.5, 4.8) và về chi phí AI (6.4).
- *Case study:* video mới về `video-workflow-kit`, bộ kit có một skill điều phối gọi 3 skill con, có các cổng duyệt, khóa phiên bản bằng SHA256, và các lệnh `doctor`, `update`, `rollback`.
- *Lab:*
  - **L4.1** Nhờ agent đọc lại các phiên làm Level 1, liệt kê những điều bạn đã dặn đi dặn lại, rồi gom thành `references/` và checklist.
  - **L4.2** Viết `SKILL.md` và phần `description`, mở phiên mới để thử xem agent có tự gọi skill không.
  - **L4.3** Tự viết hook: chặn lệnh phá hủy, quét key bí mật trước khi commit. Thử để chắc hook chặn được thật.
  - **L4.4** Phát hành qua marketplace trên GitHub, cài thử bằng một lệnh trên máy sạch, chạy thử trên Codex.
  - **L4.5** Cài combo công cụ theo mức rủi ro: 🟢 → 🟡 → 🔴.
  - **L4.6** Nâng `video-workflow-kit` lên plugin có hook. Lab này quay chung với video case study.
  - **L4.7** Kiểm tra một skill lạ trước khi cài.

## Phần 5 — Agentic coding workflow trên hệ thống thật: làm Level 3 📝

**Mục tiêu:** dùng một quy trình có cấu trúc để agent thêm tính năng vào hệ thống đang chạy mà không làm hỏng chỗ khác, và để lại đủ tài liệu cho người sau bảo trì.

- **5.1 Vì sao code càng lớn càng cần workflow:** agent không nhớ gì giữa các phiên, nên spec, plan, task và bằng chứng của mỗi tính năng phải nằm trong repo. Phần này nối tiếp quy trình 5 bước ở Phần 3.
- **5.2 Spec Kit, quy trình chính của khóa:**
  - cài `specify-cli` bằng uv;
  - với dự án đã có code: tạo nhánh mới, rồi chạy `specify init --here` kèm integration cho Claude Code;
  - viết constitution một lần cho mỗi dự án;
  - mỗi tính năng: specify → plan → tasks → implement → converge. Duyệt kết quả từng bước rồi mới chạy bước sau, lặp implement và converge đến khi Spec Kit báo `Converged`.
- **5.3 Constitution cho hệ thống có sẵn:** chỉ ghi những nguyên tắc code hiện tại đã theo, như giữ tương thích API, cách test, quy tắc bảo mật. Đừng bắt agent mô tả lại cả hệ thống ngay từ đầu.
- **5.4 Sửa lỗi và cân nhắc ý tưởng:** quy trình Bug fixing của Spec Kit (tìm nguyên nhân → sửa gọn → ghi lại bằng chứng) và Idea assessment (nên làm, cần làm rõ thêm, hay dừng).
- **5.5 So sánh với Superpowers và poteto-mode:** mỗi bộ mạnh ở đâu, khi nào nên dùng thay Spec Kit.
- **5.6 Bảo mật và dễ bảo trì ngay từ spec:**
  - spec nêu rõ dữ liệu của ai, ai được xem gì;
  - agent chỉ làm trên máy phát triển, không chạm vào database hay server thật;
  - mỗi task một commit, để dễ xem lại và dễ quay lại.

**Thực hành Level 3:** tác giả cài Spec Kit vào AI Video Studio trên máy phát triển, viết constitution, rồi đưa một tính năng mới đi trọn quy trình. Bạn làm theo trên landing page của mình: thêm form đăng ký nhận tin, đi trọn specify → plan → tasks → implement → converge.

**🎥 Video:**
- *Tư duy:* "Agentic coding workflow: để agent code trên hệ thống thật mà không phá". Làm bằng AI.
- *Lab* (Level 3, trên máy phát triển của tác giả):
  - **L5.1** Cài uv và Spec Kit, rồi tự kiểm tra là đã cài xong.
  - **L5.2** Tạo nhánh mới trong studio, chạy `specify init --here`, viết constitution từ những nguyên tắc đang có.
  - **L5.3** Một tính năng mới: specify → plan → tasks, duyệt từng file trước khi đi tiếp.
  - **L5.4** Implement → converge đến khi báo `Converged`, mỗi task một commit.
  - **L5.5** Sửa một lỗi thật bằng quy trình Bug fixing.
  - **L5.6** *(Tùy chọn)* Làm một tính năng nhỏ bằng Superpowers hoặc poteto-mode để so sánh.

## Phần 6 — Các sai lầm thường gặp 📝

**Mỗi sai lầm được trình bày theo 5 ý:**
1. Dấu hiệu nhận biết.
2. Vì sao nguy hiểm.
3. Cách phòng.
4. Prompt hoặc lệnh để khắc phục.
5. Sự cố thật đã xảy ra.

**Các nhóm sai lầm:**
- **6.1 Quy trình:**
  - "build cả app trong một prompt";
  - vá chồng lên vá;
  - chat dài vô tận;
  - không commit;
  - để AI tự quyết thiết kế;
  - AI nói "xong rồi" là tin ngay.
- **6.2 Bảo mật:**
  - database ai cũng đọc được, do thiếu RLS hoặc rules;
  - key nằm ở frontend, ví dụ để trong biến `NEXT_PUBLIC_*`;
  - đăng nhập và thanh toán chỉ chặn trên giao diện;
  - dán key vào chat;
  - để dự án ở chế độ công khai.
- **6.3 Vận hành:**
  - cho AI quyền vào hệ thống thật;
  - để AI tự duyệt lệnh phá hủy;
  - không có backup, hoặc chưa từng thử khôi phục;
  - tưởng "undo" khôi phục được cả dữ liệu;
  - tự động deploy mỗi lần merge vào `main` mà không có checklist.
- **6.4 Chi phí:**
  - không đặt hạn mức cho API;
  - để agent chạy vòng lặp không giới hạn;
  - gói tính tiền theo mức dùng mà không có cảnh báo ngân sách;
  - gọi lại AI nhiều lần cho cùng một nội dung thay vì dùng cache.
- **6.5 Thư viện và công cụ:** package do AI bịa ra; tài liệu đã lỗi thời; cài skill hoặc plugin lạ mà không kiểm tra.
- **6.6 Niềm tin:** tin AI tự báo cáo; AI sửa hoặc xóa test cho "pass"; thấy scanner báo "xanh" là tin luôn.
- **6.7 Sai lầm riêng của hệ thống làm video:**
  - AI bỏ qua cổng duyệt;
  - kịch bản bịa số liệu, do không có bảng nguồn để kiểm chứng (claim ledger);
  - dùng ảnh hoặc video không rõ bản quyền;
  - dùng ảnh do AI vẽ thay cho ảnh chụp màn hình thật;
  - file preview và kịch bản lệch nhau.

**Thực hành Level 3:** "săn lỗi" trên một nhánh của studio được cài sẵn lỗi. Nhánh này chỉ chạy trên máy phát triển và không bao giờ được merge. Các lỗi gồm:
- khách A xem được video của khách B;
- key nằm trong bundle phía trình duyệt;
- vượt được giới hạn credit;
- trang admin để công khai;
- không giới hạn tần suất gọi (rate limit).

Với form đăng ký của mình, bạn tự kiểm tra 3 lỗi: key có lộ ra trình duyệt không, người lạ có xem được danh sách đăng ký không, và gửi form liên tục có bị chặn không.

**🎥 Video:**
- *Tư duy:* "Những sai lầm kinh điển khi vibe code". Làm bằng AI, dùng ảnh chụp các sự cố thật.
- *Lab* (trên nhánh studio cài sẵn lỗi):
  - **L6.1** Tìm key bị lộ trong code phía trình duyệt bằng DevTools.
  - **L6.2** Đổi ID trên URL để xem được dữ liệu của khách khác.
  - **L6.3** Vượt giới hạn credit, vào trang admin công khai, gọi API liên tục khi không có rate limit.
  - **L6.4** Nhờ agent sửa từng lỗi bằng quy trình Bug fixing, chạy `/security-review`, và bắt agent đưa bằng chứng là lỗi đã hết.

## Phần 7 — Test tự động và bắt AI đưa bằng chứng 📝

- **7.1 Thang bằng chứng:** lời AI nói < kết quả test < ảnh chụp màn hình hoặc video < bạn tự tay thử.
- **7.2** Biến mục "Xong khi…" trong SPEC thành kế hoạch test viết bằng ngôn ngữ thường.
- **7.3 Cho AI tự mở trình duyệt để kiểm tra**, bằng Claude in Chrome, Playwright MCP hoặc Chrome DevTools MCP.
- **7.4 Test end-to-end với Playwright Test Agents:** planner lập kế hoạch → generator sinh test → healer tự sửa test.
- **7.5 TDD red/green với AI:** viết test trước, rồi mới viết code. Cấm AI sửa hoặc xóa test để cho qua.
- **7.6 Stranger test:** dùng 2 tài khoản và cửa sổ ẩn danh để thử truy cập dữ liệu của người khác.
- **7.7 Review độc lập:** `/code-review`, `/security-review`, nhờ một subagent hoặc một model khác review.
- **7.8 Mẫu "báo cáo bằng chứng"** mà AI phải nộp sau mỗi task.

**Thực hành Level 2:** thêm test cho skill landing page:
- script kiểm tra link hỏng và ảnh thiếu;
- cho Hallmark soi lại trang mỗi lần skill làm xong;
- AI tự chụp ảnh trang ở khổ điện thoại và máy tính để bạn duyệt bằng mắt.

**Thực hành Level 3:** dùng các test sau làm điều kiện "Xong khi" cho tính năng mới của studio:
- stranger test giữa hai khách hàng;
- test end-to-end cho luồng tạo video;
- test credit: bị trừ đúng, và được hoàn lại khi lỗi.

Với form đăng ký của bạn: test gửi form thành công, test người lạ không xem được trang quản trị, test gửi quá nhiều lần thì bị chặn.

**🎥 Video:**
- *Tư duy:*
  - dùng lại video đã đăng [Kiểm thử với AI — Quy trình dùng AI viết Test từ Unit đến End-to-end](https://youtu.be/rTDa7X56ujU);
  - "Review code do AI viết mà không cần đọc hết" cho bài 7.1, 7.7 và 7.8.
- *Lab:*
  - **L7.1** Cài Playwright:
    - chạy `npm init playwright@latest`;
    - cài trình duyệt;
    - chạy test mẫu và mở báo cáo bằng `npx playwright show-report`;
    - cài để agent dùng được Playwright (Playwright MCP hoặc Playwright CLI).
  - **L7.2** Từ mục "Xong khi" ra test:
    - đưa SPEC cho agent, nhắn "viết test cho từng tiêu chí, chưa sửa code";
    - bắt agent giải thích từng test bằng lời thường;
    - cách khác: dùng Playwright Test Agents (planner → generator → healer).
  - **L7.3** TDD đỏ → xanh:
    - chạy test và thấy fail;
    - cho agent code đến khi test pass;
    - cài luật cấm agent sửa test cho qua, bằng `CLAUDE.md` và hook.
  - **L7.4** Test hồi quy:
    - sau mỗi thay đổi, chạy lại toàn bộ bộ test;
    - ghi vào `CLAUDE.md`: "chưa chạy test thì chưa được báo xong";
    - thêm hook Stop chặn agent báo xong khi test còn đỏ;
    - khi sửa xong một lỗi, thêm test cho lỗi đó để nó không quay lại.
  - **L7.5** Bằng chứng:
    - agent tự mở trình duyệt và chụp ảnh;
    - khi test fail, mở trace viewer để xem lại từng bước;
    - agent nộp "báo cáo bằng chứng" theo mẫu.
  - **L7.6** Stranger test: dùng 2 tài khoản, test tự động rằng khách A không xem được dữ liệu của khách B.
  - **L7.7** *(Tùy chọn)* Cho test tự chạy trên GitHub Actions mỗi lần push. Lab này nối sang Phần 8.

## Phần 8 — Deploy ứng dụng 📝

Trang tĩnh của Level 1 đã lên GitHub Pages ở Phần 3. Phần này dành cho hệ thống có backend như studio ở Level 3.

- **8.1 Chọn đường deploy.** So sánh bốn lựa chọn theo: giá, độ khó, hợp với loại app nào, rủi ro chi phí, và **chạy được việc render nặng hay không**.
  - Google AI Studio;
  - Vercel;
  - VPS thuê;
  - toàn bộ trên Cloudflare.
- **8.2 Tách app theo vai trò:** web, API, worker render, database, nơi lưu file. Phần nào nên đặt ở đâu, và vì sao không nên dồn tất cả lên một chỗ.
- **8.3 Checklist trước khi ra mắt (ship-check):**
  - stranger test;
  - key bí mật;
  - phân quyền dữ liệu;
  - credit được tính ở server;
  - cảnh báo ngân sách;
  - backup và đã thử khôi phục;
  - deploy bản preview trước;
  - domain và HTTPS;
  - trang admin không để công khai.
- **8.4 Google AI Studio:** dựng và deploy giao diện nhanh ngay trên trình duyệt, kèm các giới hạn của nó.
- **8.5 Vercel:** kết nối GitHub, khai báo biến môi trường, có bản preview cho mỗi lần push. Worker render phải đặt ở chỗ khác.
- **8.6 VPS thuê:**
  - Docker Compose;
  - Coolify, hoặc reverse proxy kèm HTTPS;
  - firewall;
  - cập nhật bảo mật;
  - chạy với user non-root.
- **8.7 Toàn bộ trên Cloudflare:**
  - Workers hoặc Pages, D1, R2, Queues;
  - Cloudflare Tunnel để đưa máy chủ riêng lên mạng mà không cần mở port;
  - Cloudflare Access để khóa trang admin.
- **8.8 Sau khi ra mắt:** Sentry, log, backup định kỳ, theo dõi chi phí, quy trình deploy an toàn với checklist trước khi merge.

**Thực hành Level 3:**
- Deploy tính năng mới lên ít nhất một lựa chọn. Với bạn, đó là landing page kèm form đăng ký.
- Chạy ship-check.
- Nộp link kèm báo cáo bằng chứng.

**🎥 Video:**
- *Tư duy:* "Chọn đường deploy và tách app theo vai trò". Làm bằng AI.
- *Lab:*
  - **L8.1** Deploy nhanh với Google AI Studio.
  - **L8.2** Vercel: kết nối GitHub, khai báo biến môi trường, xem bản preview cho mỗi lần push.
  - **L8.3** VPS: Docker Compose, reverse proxy có HTTPS, firewall, chạy với user non-root.
  - **L8.4** Cloudflare: Pages/Workers, D1, R2, dùng Tunnel đưa máy chủ riêng lên mạng, dùng Access khóa trang admin.
  - **L8.5** Chạy ship-check trước khi ra mắt, backup rồi thử khôi phục.
  - **L8.6** Sau khi ra mắt: Sentry và cảnh báo ngân sách.

## Phụ lục (đề xuất)

- **A.** Bộ prompt mẫu tiếng Việt.
- **B.** Checklist in ra một trang.
- **C.** Từ điển thuật ngữ Anh–Việt.
- **D.** Xử lý sự cố thường gặp.
- **E.** Khi nào nên thuê dev hoặc chuyên gia review.
- **F.** Case study: kiến trúc và quy trình deploy của AI Video Studio, hệ thống dùng ở Level 3, đã ẩn các chi tiết nhạy cảm.

---

## ❓ Còn chờ chốt

Hiện không còn quyết định nào treo. Các lựa chọn đã chốt nằm ở đầu file.
