# 🚀 Vibe Coder Go Pro

**Vibe code có phương pháp: dùng AI build app thật, kiểm chứng được, không lộ dữ liệu, không cháy túi.**

Khóa học miễn phí bằng tiếng Việt, dành cho người không chuyên lập trình.

> Code do AI viết gần như lúc nào cũng *chạy được*, nhưng chỉ khoảng **56%** qua được kiểm tra bảo mật (Veracode, 2026).
> Khóa học này dạy bạn xử lý phần còn lại.

---

## Vì sao có khóa học này?

- **Hầu hết khóa vibe coding hiện nay chỉ dạy "build nhanh".** Rất ít khóa dạy bạn kiểm tra xem app có thật sự chạy đúng và an toàn hay không, nhất là khi bạn không đọc được code.
- **Tài liệu tốt nhất lại viết cho lập trình viên.** Các quy trình chuẩn của Anthropic, OpenAI, GitHub, Cursor và các bộ công cụ mạnh như Superpowers hay Spec Kit đều nhắm tới dev.
- **Khóa học này chuyển tất cả những thứ đó sang ngôn ngữ của người thường, bằng tiếng Việt.** Mọi số liệu đều có nguồn.

## 🎬 Bạn sẽ build được gì?

Học xong khóa này, bạn đi qua 3 level, từ dễ đến khó.

### Level 1 — Landing page có gu, không "nhìn ra AI làm"

- Một trang giới thiệu cho chính bạn hoặc công việc của bạn, tương tự [devxin.tech](https://devxin.tech/).
- Giao diện làm bằng skill [Hallmark](https://github.com/Nutlope/hallmark), chạy tốt trên điện thoại.
- Đưa lên mạng miễn phí bằng GitHub Pages, không cần mua domain.

### Level 2 — Đóng gói kinh nghiệm thành skill

- Gom gu thiết kế, checklist và các bước đã làm ở Level 1 thành một skill.
- Lần sau agent tự làm theo đúng cách đó, bạn không phải dặn lại.
- Cài được bằng một lệnh, chạy được trên Claude Code và Codex.

### Level 3 — Agentic coding workflow trên một hệ thống thật

- Tác giả thêm tính năng cho AI Video Studio, hệ thống có đăng nhập, credit và dữ liệu khách hàng.
- Mỗi tính năng đi qua [Spec Kit](https://github.com/github/spec-kit): spec → plan → task → code → test tự động → deploy qua checklist.
- Bạn áp dụng cùng quy trình lên dự án của mình.

Tài nguyên demo của cả 3 level nằm trong thư mục `demo/` của repo này.

## Bạn sẽ học được gì?

- ✅ Chọn đúng công cụ, cài đặt môi trường và hiểu các khái niệm nền tảng: LLM, MCP, skill, plugin, hook, GitHub…
- ✅ Quy trình làm việc với AI, từ ý tưởng đến một trang web chạy thật trên mạng.
- ✅ Đóng gói kinh nghiệm thành skill, plugin và hook để AI làm đúng cách bạn muốn và không làm bậy.
- ✅ Để agent code trên hệ thống thật bằng một quy trình có spec, plan và task.
- ✅ Nhận diện và tránh các sai lầm kinh điển, kèm sự cố có thật.
- ✅ Bắt AI đưa bằng chứng: test tự động mà không cần đọc code.
- ✅ Deploy an toàn lên Google AI Studio, Vercel, VPS hoặc Cloudflare.

## 🗺️ Lộ trình

| Phần | Nội dung | Trạng thái |
|---|---|---|
| 1 | [Vì sao vibe code cần phương pháp](lessons/01-vi-sao-can-phuong-phap.md) | ✅ Đã có |
| 2 | Chọn công cụ, cài đặt và hiểu khái niệm nền tảng | 🚧 Đang viết |
| 3 | Quy trình làm việc với AI: làm landing page (Level 1) | 🚧 Đang viết |
| 4 | Đóng gói kinh nghiệm thành skill, plugin, hook (Level 2) | 🚧 Đang viết |
| 5 | Agentic coding workflow trên hệ thống thật (Level 3) | 🚧 Đang viết |
| 6 | Các sai lầm thường gặp | 🚧 Đang viết |
| 7 | Test tự động và bắt AI đưa bằng chứng | 🚧 Đang viết |
| 8 | Deploy ứng dụng: Google AI Studio, Vercel, VPS, Cloudflare | 🚧 Đang viết |

Xem đề cương chi tiết tại [`SYLLABUS.md`](SYLLABUS.md).

## Khóa học dành cho ai?

- Người không biết code nhưng muốn tự build app hoặc công cụ bằng AI.
- Founder, PM, chủ shop, nhân viên văn phòng muốn tự động hóa công việc.
- Người đã từng vibe code nhưng hay gặp lỗi, hay rơi vào cảnh "sửa 1 chỗ hỏng 2 chỗ", hoặc lo app của mình không an toàn.

**Không dành cho** người muốn học lập trình bài bản từ cú pháp. Khóa này dạy cách *làm việc với AI*, không dạy cách viết code.

## Cách học

1. **Học theo thứ tự.** Mỗi phần dựa trên phần trước.
2. **Xem video tư duy, rồi làm theo các video lab.** Mỗi lab quay màn hình từng bước: lệnh nào, nhắn agent thế nào, kết quả ra sao. Đầu vào và kết quả mẫu của từng lab nằm trong thư mục `demo/` của repo này để bạn làm theo và tự đối chiếu.
3. **Làm bài tập cuối mỗi phần.** Hãy build thật, đừng chỉ đọc.
4. **Áp dụng checklist cho dự án thật của bạn.**
5. **Luôn tự hỏi:** "Bằng chứng đâu?"

## 📚 Nghiên cứu nền tảng

Toàn bộ số liệu, sự cố và nhận định trong khóa học đều có nguồn. Xem bản tổng hợp tại [`research/vibe-coding-landscape-2026-10.md`](research/vibe-coding-landscape-2026-10.md).

## License

- Nội dung khóa học (bài học, đề cương, kịch bản, hình minh họa do tác giả làm) dùng [CC BY-NC-SA 4.0](LICENSE). Bạn được chia sẻ và chỉnh sửa, miễn là ghi nguồn, không dùng vào mục đích thương mại, và chia sẻ bản chỉnh sửa theo cùng license.
- Code mẫu trong `demo/` và Go-Pro Kit dùng [MIT](LICENSE-CODE).
- Trích dẫn, ảnh chụp màn hình và công cụ của bên thứ ba thuộc về chủ sở hữu của chúng và theo license riêng của từng nguồn.
