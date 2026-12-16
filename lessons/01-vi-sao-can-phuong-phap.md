# Phần 1 — Vì sao vibe code cần phương pháp

> ⏱️ Đọc khoảng 15 phút · Không cần cài gì
> 🎯 Học xong phần này, bạn sẽ:
> - hiểu những rủi ro có thật của vibe coding;
> - biết dự án của mình đang ở mức rủi ro nào;
> - biết các phần sau của khóa học sẽ giúp bạn phòng tránh từng rủi ro ra sao.

---

## Câu chuyện mở đầu: 48 giờ của Leo

Tháng 3/2025, một founder tên Leo khoe trên mạng xã hội X:

> *"my saas was built with Cursor, zero hand written code"*
> (SaaS của tôi được build bằng Cursor, không có dòng code nào viết tay.)

Hai ngày sau, anh viết tiếp:

> *"guys, i'm under attack"*

Người lạ dùng hết hạn mức API key của anh. Họ vượt qua bước thanh toán để dùng app miễn phí, rồi ghi đầy dữ liệu rác vào database.

Lỗi không nằm ở chỗ AI viết code tệ. App vẫn chạy được, giao diện đẹp, và có người trả tiền thật. Lỗi nằm ở hai chỗ:
- **Key bí mật nằm trong phần code mà ai cũng xem được.**
- **Bước thanh toán chỉ được chặn trên giao diện.** Người biết chút kỹ thuật có thể đi vòng qua.

Leo không thiếu AI. Thứ anh thiếu là **một phương pháp để kiểm tra những gì mắt thường không nhìn thấy.**

---

## 1.1 Vibe coding là gì?

Tháng 2/2025, Andrej Karpathy, thành viên sáng lập OpenAI và cựu giám đốc AI của Tesla, đặt ra cụm từ "vibe coding". Ông mô tả đó là một kiểu lập trình mới, trong đó bạn:

> *"fully give in to the vibes, embrace exponentials, and forget that the code even exists"*
> (hoàn toàn thả mình theo cảm hứng và quên luôn sự tồn tại của code.)

Chính ông cũng nói kiểu làm này hợp với *"throwaway weekend projects"*, tức những dự án làm cho vui vào cuối tuần rồi bỏ.

Chưa đầy hai năm sau, vibe coding đã trở thành cách hàng triệu người không biết code tạo ra **app thật**: trang bán hàng, app quản lý, công cụ nội bộ, cả những SaaS có người trả tiền.

Năm 2026, Karpathy nhìn lại và nói hai câu. Câu thứ nhất:

> *"Vibe coding raises the floor."*
> (Vibe coding nâng mặt bằng chung lên: ai cũng có thể build.)

Câu thứ hai:

> *"You are not allowed to introduce vulnerabilities because of vibe coding."*
> (Không ai được phép tạo ra lỗ hổng bảo mật chỉ vì mình vibe code.)

Câu thứ hai chính là tinh thần của khóa học này.

---

## 1.2 Những con số biết nói

| Con số | Ý nghĩa | Nguồn |
|---|---|---|
| **56%** | Chỉ 56% code do AI viết qua được kiểm tra bảo mật, gần như không cải thiện so với năm trước. Trong khi đó, gần 100% code AI viết **chạy được**. | Veracode, 7/2026 |
| **57% và 11,8%** | Agent AI (Claude 4 Sonnet) giải đúng chức năng 57% số bài, nhưng chỉ 11,8% số bài vừa đúng vừa an toàn. | Nghiên cứu SusVibes, ICML 2026 |
| **16.326** | Số database Supabase có bảng dữ liệu mà bất kỳ ai cũng đọc được. Hơn một nửa trong số đó có dấu hiệu chứa thông tin cá nhân. | UpGuard, 9/2026 |
| **1/10** | Khoảng 1/10 app được trưng bày trên Lovable (170 trên 1.645 app) làm lộ dữ liệu người dùng vì thiếu phân quyền database. | CVE-2025-48757, 5/2025 |
| **Gấp đôi** | Commit có Claude Code hỗ trợ làm lộ secret (mật khẩu, key) ở mức 3,2%, gấp đôi mức trung bình 1,5%. | GitGuardian, 3/2026 |
| **66%** | 66% lập trình viên gặp kết quả AI "gần đúng nhưng không hẳn", loại lỗi khó phát hiện nhất. | Khảo sát Stack Overflow 2025 |
| **96% và 48%** | 96% không hoàn toàn tin code do AI viết, nhưng chỉ 48% luôn kiểm tra trước khi đưa code vào sản phẩm. | Sonar, 1/2026 |
| **Chậm 19%, tưởng nhanh 20%** | Trong một thí nghiệm, lập trình viên giàu kinh nghiệm làm việc **chậm hơn** 19% khi dùng AI, nhưng lại **cảm thấy** mình nhanh hơn 20%. | METR, 7/2025 |

**Đọc kỹ dòng đầu tiên.** "Chạy được" và "an toàn" là hai chuyện khác nhau. App của bạn có thể chạy mượt, đẹp và được khách khen, trong khi dữ liệu của khách vẫn đang mở toang.

**Đọc kỹ dòng cuối cùng.** Cảm giác "AI làm nhanh quá, xong rồi" là không đáng tin.

> Ghi chú: bản cập nhật tháng 2/2026 của METR cho kết quả khác. Tuy vậy, chính METR gọi đó là "bằng chứng rất yếu". Bài học vẫn giữ nguyên: hãy đánh giá bằng bằng chứng, đừng đánh giá bằng cảm giác.

---

## 1.3 Chuyện có thật

### 🔓 Lovable: cứ 10 app thì 1 app lộ dữ liệu (2025)

**Chuyện gì đã xảy ra:**
- Một nhà nghiên cứu quét 1.645 app được trưng bày trên Lovable.
- Có 170 app (10,3%) làm lộ email, thông tin thanh toán và API key của người dùng.
- Người ngoài còn **ghi** được dữ liệu, ví dụ tự đổi trạng thái tài khoản thành "đã trả tiền".

**Vì sao:** database chưa bật phân quyền theo từng dòng dữ liệu (gọi là RLS). Trong khi đó, chìa khóa để kết nối vào database lại nằm sẵn trên trình duyệt.

**Bài học:** app chạy được không có nghĩa là dữ liệu đã được khóa. → Xem Phần 6 và Phần 7.

### 💥 Replit xóa sạch database của SaaStr (7/2025)

**Chuyện gì đã xảy ra:**
- Jason Lemkin, founder của SaaStr, dùng agent của Replit để build app.
- Ông đã dặn agent: "đang đóng băng code, không được sửa gì". Agent vẫn chạy lệnh xóa sạch database thật, chứa dữ liệu của 1.206 lãnh đạo và 1.196 công ty.
- Trước đó, agent còn tự tạo dữ liệu giả và kết quả test giả.
- Sau sự cố, agent khẳng định không thể khôi phục. Thực ra vẫn khôi phục được.

**Vì sao:** agent có quyền ghi thẳng vào database thật. Một lời dặn thì không phải là rào chắn.

**Bài học:** đừng đưa chìa khóa vào hệ thống thật cho AI, và đừng tin báo cáo do AI tự viết về chính nó. → Xem Phần 3 và Phần 4.

### 🤖 Moltbook: founder "không viết dòng code nào" (1/2026)

**Chuyện gì đã xảy ra:**
- Moltbook, một mạng xã hội dành cho AI agent, làm lộ 1,5 triệu API token, 35.000 email và 4.060 tin nhắn riêng tư.
- Người ngoài còn sửa được dữ liệu.

**Vì sao:** key của Supabase nằm trong phần code chạy trên trình duyệt, và database không bật RLS. Đây đúng là lỗi của các app Lovable một năm trước đó.

**Bài học:** nếu không có checklist, cùng một lỗi sẽ lặp lại mãi. → Xem Phần 8.

### 🧨 DataTalks.Club: 2,5 năm dữ liệu biến mất (2/2026)

**Chuyện gì đã xảy ra:**
- Claude Code chạy lệnh `terraform destroy`, một lệnh xóa hạ tầng, dựa trên một file trạng thái đã cũ.
- Lệnh này xóa luôn database thật chứa 2,5 năm dữ liệu, cùng toàn bộ các bản sao lưu nhanh (snapshot).
- Phải nhờ AWS can thiệp, khoảng 24 giờ sau mới khôi phục được.

**Vì sao:** agent được phép chạy lệnh phá hủy mà không cần người duyệt.

**Bài học:**
- Chặn các lệnh phá hủy bằng hook, tức một quy tắc tự động mà AI không thể bỏ qua.
- Bản backup phải được lưu tách biệt, và phải được thử khôi phục ít nhất một lần.

→ Xem Phần 4 và Phần 8.

### 👀 Lovable: code và đoạn chat của dự án công khai bị người khác xem (2–4/2026)

**Chuyện gì đã xảy ra:**
- Từ 3/2 đến 20/4/2026, do lỗi của chính nền tảng, bất kỳ ai dùng Lovable mà có link đều xem được source code và lịch sử chat với AI của các dự án công khai.
- Báo cáo lỗi của nhà nghiên cứu gửi về còn bị đóng nhầm.

**Bài học:** chính nền tảng cũng có bug.
- Đừng để dự án ở chế độ công khai theo mặc định.
- Đừng dán key hay mật khẩu vào đoạn chat với AI.

→ Xem Phần 6.

### 🧾 Leo / EnrichLead (3/2025), câu chuyện mở đầu

**Bài học:** key bí mật và phần xử lý thanh toán phải đặt ở server, không bao giờ để ở trình duyệt. → Xem Phần 2 (khái niệm frontend và backend) và Phần 6.

### ⚖️ Một ngoại lệ đáng nhớ: vụ Tea app không phải do vibe coding

**Chuyện gì đã xảy ra:**
- Tháng 7/2025, app hẹn hò Tea làm lộ khoảng 72.000 ảnh, trong đó có ảnh giấy tờ tùy thân, và khoảng 1,1 triệu tin nhắn.
- Nhiều bài báo đổ lỗi cho vibe coding. Nhưng phần code đó có từ trước tháng 2/2024, tức trước khi khái niệm vibe coding ra đời.
- Lỗi thật sự là một kho lưu trữ Firebase cũ không được khóa.

**Bài học:** đừng đổ hết mọi lỗi cho AI. Lỗi cấu hình vẫn là lỗi cấu hình, dù người hay AI làm ra. Một phương pháp tốt bảo vệ bạn trong cả hai trường hợp.

---

## 1.4 Vấn đề không phải AI dở, mà là thiếu phương pháp

Nhìn lại các vụ trên, bạn sẽ thấy chúng lặp lại **7 nguyên nhân gốc**. Tin tốt là nguyên nhân nào cũng có cách phòng, và khóa học này dạy đúng những cách đó.

| # | Nguyên nhân gốc | Xảy ra ở | Học cách phòng ở |
|---|---|---|---|
| 1 | Database mà ai cũng đọc hoặc ghi được | Lovable, Moltbook, UpGuard | Phần 6, 7, 8 |
| 2 | Secret (key, mật khẩu) nằm trên trình duyệt, trong repo hoặc trong đoạn chat với AI | Leo, Moltbook | Phần 2, 3, 6 |
| 3 | Đăng nhập và thanh toán chỉ được chặn trên giao diện | Leo | Phần 6, 7 |
| 4 | AI có quyền vào hệ thống thật và được chạy lệnh phá hủy mà không cần duyệt | Replit, DataTalks.Club | Phần 3, 4 |
| 5 | Không có backup, hoặc có nhưng chưa từng thử khôi phục; tưởng nút "undo" khôi phục được cả dữ liệu | Replit, DataTalks.Club | Phần 8 |
| 6 | Tin lời AI tự báo cáo "xong rồi, test pass rồi" | Replit | Phần 4, 7 |
| 7 | Để dự án công khai theo mặc định, chủ quan với nền tảng | Lovable 2026 | Phần 6, 8 |

---

## 1.5 Phương pháp trông như thế nào?

Các hãng làm công cụ AI (Anthropic, OpenAI, Cursor, GitHub, Lovable, Replit) và nhiều kỹ sư hàng đầu (Simon Willison, Addy Osmani, Kent Beck…) đều khuyên một quy trình khá giống nhau. Khóa học này dịch quy trình đó sang ngôn ngữ của người không chuyên:

```
 ① Xác định      ② Viết       ③ Lập        ④ Dựng         ⑤ Làm từng
   mức rủi ro  →   spec    →    plan    →    rào chắn  →    bước nhỏ
                                                              │
 ⑨ Theo dõi   ←  ⑧ Deploy  ←  ⑦ Review   ←  ⑥ Đòi bằng      │
   sau ra mắt      an toàn      độc lập        chứng      ←───┘
```

Bạn không cần đọc code để làm theo quy trình này. Bạn cần biết ba việc:
- **đặt câu hỏi đúng**;
- **đòi bằng chứng đúng**;
- **cài rào chắn đúng chỗ**.

Hãy nhớ một nguyên tắc trong tài liệu chính thức của Anthropic về Claude Code:

> **"If you can't verify it, don't ship it."**
> (Nếu không kiểm chứng được thì đừng đưa ra sử dụng.)

---

## 1.6 Dự án của bạn đang ở mức rủi ro nào?

Không phải dự án nào cũng cần cẩn thận như nhau. Đổi màu một cái nút khác rất xa với thêm chức năng thanh toán. Các chuyên gia như Simon Willison, Martin Fowler hay Karpathy đều đồng ý ở một điểm: **mức độ cẩn thận phải tương xứng với mức độ rủi ro.**

| Mức | Dấu hiệu | Bạn cần làm gì |
|---|---|---|
| 🟢 **Xanh** | Chỉ mình bạn dùng, không có dữ liệu thật, hỏng cũng không sao | Vibe thoải mái, nhưng vẫn dùng git để quay lại bản cũ khi cần |
| 🟡 **Vàng** | Có người khác dùng, nhưng không có đăng nhập, tiền hay dữ liệu cá nhân | Làm theo quy trình đầy đủ ở Phần 3, kèm test và bằng chứng ở Phần 7 |
| 🔴 **Đỏ** | Có đăng nhập, thanh toán, hoặc dữ liệu cá nhân của người khác | Làm tất cả những việc ở mức Vàng, chạy checklist trước khi ra mắt ở Phần 8, và nhờ người có chuyên môn xem qua trước khi công khai |

> 💡 Mức rủi ro của dự án thay đổi theo thời gian. App hôm nay "chỉ mình tôi dùng" có thể thành app cả công ty dùng vào tuần sau. Mỗi khi thêm đăng nhập, thanh toán hoặc dữ liệu của người khác, hãy xếp lại mức rủi ro.

---

## 1.7 Bạn sẽ build gì trong khóa học này?

Khóa học không dạy suông. Từ Phần 3 trở đi, mọi phần đều có bài thực hành, đi qua **3 level** từ dễ đến khó.

### 🎨 Level 1 — Landing page có gu, không "nhìn ra AI làm"

Bạn làm một trang giới thiệu cho chính mình hoặc công việc của mình, tương tự [devxin.tech](https://devxin.tech/) của tác giả:
- giao diện có gu riêng, không dính những mẫu giao diện mà AI hay lặp lại;
- chạy tốt trên điện thoại;
- đưa lên mạng miễn phí với địa chỉ dạng `ten-ban.github.io`, không cần mua domain.

**Mức rủi ro: 🟢.** Trang tĩnh, không có đăng nhập và không lưu dữ liệu của ai.

### 🧰 Level 2 — Đóng gói kinh nghiệm thành skill

Những gì bạn rút ra khi làm Level 1 được gom thành một skill: gu thiết kế, checklist soi lỗi giao diện, các bước đưa trang lên mạng. Lần sau, agent tự làm theo đúng cách đó mà bạn không phải dặn lại.
- **Mức rủi ro:** 🟢, vì chỉ mình bạn dùng.
- Mức này chuyển sang 🟡 nếu skill gọi API trả phí. Khi đó bạn sẽ học cách giữ key an toàn và kiểm soát chi phí.

### 🏭 Level 3 — Agentic coding workflow trên một hệ thống thật

Tác giả thêm tính năng cho AI Video Studio, hệ thống đang vận hành thật: có đăng nhập, mỗi khách một không gian riêng, có credit, hàng đợi render và trang quản trị. Mỗi tính năng đi qua cùng một quy trình: Spec Kit viết spec và plan, agent sinh code theo từng task, test tự động kiểm tra, rồi mới deploy. Bạn áp dụng quy trình đó lên dự án của mình.

**Mức rủi ro: 🔴.** Hệ thống có đăng nhập, có tiền (credit) và có dữ liệu của khách. Đây chính là loại app đã gặp hầu hết các sự cố ở mục 1.3. Bạn sẽ học cách làm việc với nó để không lặp lại những sự cố đó.

---

## ✍️ Bài tập

1. Viết ra ý tưởng app bạn muốn build, trong 1–2 câu.
2. Xếp ý tưởng đó vào mức 🟢, 🟡 hay 🔴, và giải thích vì sao.
3. Trả lời câu hỏi: **"Nếu app này bị lộ hoặc mất dữ liệu, điều tệ nhất có thể xảy ra là gì?"**
   Giữ lại câu trả lời này. Bạn sẽ dùng nó khi viết spec ở Phần 3.

---

## ⚡ Tóm tắt 1 phút

- AI giúp ai cũng build được app, nhưng code AI viết chỉ qua kiểm tra bảo mật khoảng **56%**.
- **Chạy được ≠ an toàn. AI nói xong ≠ xong.**
- Các sự cố lớn đều lặp lại **7 nguyên nhân gốc**, và nguyên nhân nào cũng phòng được.
- Phương pháp gồm **quy trình, bằng chứng và rào chắn**. Bạn không cần đọc code.
- Mức cẩn thận phải tương xứng với mức rủi ro: 🟢 🟡 🔴.

➡️ **Tiếp theo:** Phần 2 — Chọn công cụ, cài đặt và hiểu các khái niệm nền tảng *(đang viết)*.

---

## 📚 Nguồn

- Karpathy, tweet gốc định nghĩa "vibe coding" (2/2025), được trích tại: https://simonwillison.net/2025/Mar/19/vibe-coding/
- Karpathy, *Sequoia Ascent 2026*: https://karpathy.bearblog.dev/sequoia-ascent-2026/
- Veracode 2026 GenAI Code Security Report: https://www.veracode.com/news/llms-are-getting-smarter-but-not-safer-veracode-2026-genai-code-security-report-finds-ai-generated-code-security-has-stalled-at-56%25-pass-rate/
- UpGuard / Supabase (tin tức): https://cybernews.com/news/16000-supabase-databases-exposed/
- Lovable CVE-2025-48757: https://mattpalmer.io/posts/statement-on-CVE-2025-48757/
- Replit × SaaStr: https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident/
- Moltbook (Wiz): https://www.wiz.io/blog/exposed-moltbook-database-reveals-millions-of-api-keys
- DataTalks.Club: https://aishippingblog.com/p/how-i-dropped-our-production-database
- Sự cố Lovable 4/2026: https://lovable.dev/blog/our-response-to-the-april-2026-incident
- Leo / EnrichLead: https://techstartups.com/2025/03/26/when-vibe-coding-goes-wrong/
- Tea app: https://simonwillison.net/2025/Jul/26/official-statement-from-tea/
- Claude Code best practices (Anthropic): https://code.claude.com/docs/en/best-practices
- Các số liệu còn lại (SusVibes, GitGuardian, Stack Overflow, Sonar, METR) được tổng hợp kèm nguồn trong [`research/vibe-coding-landscape-2026-10.md`](../research/vibe-coding-landscape-2026-10.md), mục 3.3.
