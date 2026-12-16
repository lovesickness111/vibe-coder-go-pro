# Đánh giá nguồn: "Context Engineering for AI Agents: 4 Failure Modes to Avoid"

- **Kênh:** IBM Technology. **Người trình bày:** Martin Keen. **Độ dài:** 10:20.
- **Ngày đăng:** 2026-10-15. Khoảng 70K lượt xem vào ngày 16/10.
- **Link:** https://www.youtube.com/watch?v=BwXremQ-i6I
- **Transcript:** `ai-video-pipeline/data/creator-runs/yt-BwXremQ-i6I/research/full_transcript.md`.
- **Kết luận:** ✅ rất phù hợp, nhưng cần chuyển sang ngôn ngữ và thao tác của vibe coder.

## Video nói gì

1. Context window ngày càng lớn (từ 1 triệu token trở lên), nhưng không vì thế mà agent làm tốt hơn. Hiện tượng này gọi là **context rot**: một nghiên cứu trên 18 model cho thấy càng nhiều token thì model càng kém tin cậy.
2. Context của một agent thường chứa những phần sau. Prompt giao việc chỉ chiếm vài dòng; phần lớn còn lại là thứ agent tự gom vào trong lúc chạy.
   - system prompt;
   - task prompt (vài dòng);
   - hướng dẫn dự án, ví dụ `AGENTS.md`;
   - mô tả tool;
   - lịch sử hội thoại;
   - kết quả tool, phần lớn nhất.
3. Model không "tra cứu" context như database. Mọi token phải tranh nhau một **ngân sách chú ý** (attention budget) có hạn.
4. **Bốn lỗi context và bốn cách sửa:**

| Lỗi | Nghĩa | Cách sửa |
|---|---|---|
| **Poisoning** (đầu độc) | Một kết luận sai lọt vào context rồi được coi như sự thật. Trong video, agent đọc nhầm tài liệu và ghi "driver tự retry", sau đó xóa hết code retry | **Validate**: kiểm chứng với thực tế trước khi ghi kết luận |
| **Distraction** (xao nhãng) | Lịch sử quá dài lấn át những gì model đã học, khiến agent lặp lại việc cũ | **Compact**: tóm tắt lịch sử, chuyển thông tin ra file và chỉ nạp khi cần (lưu ý: tóm tắt nhiều lần sẽ sai lệch dần) |
| **Confusion** (rối) | Quá nhiều tool khiến model khó chọn đúng | **Curate**: chỉ đưa đúng số tool mà việc đó cần |
| **Clash** (xung đột) | Context chứa hai thông tin mâu thuẫn, ví dụ ghi chú sai và ghi chú sửa cùng tồn tại | **Prune**: xóa bản cũ, hoặc mở cửa sổ mới chỉ với trạng thái đã sửa |

5. **Bài học chính:** agent làm việc dài tốt hơn khi giữ *ít* context hơn.

## Kiểm chứng nguồn

- **"Nghiên cứu 18 model"** là báo cáo *Context Rot* của Chroma, ngày 14/7/2025. Nguồn: https://research.trychroma.com/context-rot
- **Tên 4 lỗi** lấy từ bài *How Long Contexts Fail* của Drew Breunig (22/6/2025). Bài tiếp theo của ông, *How to Fix Your Context*, liệt kê thêm các cách: tool loadout, quarantine, pruning, summarization, offloading. Nguồn: https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html
- **⚠️ Ví dụ "46 tool thì fail, 19 tool thì pass"** được đo trên **Llama 3.1 8B bản nén** (model nhỏ), với benchmark GeoEngine (arXiv 2411.15399).
  - Video không nói rõ đây là model nhỏ.
  - Model lớn chịu được nhiều tool hơn, nhưng nguyên tắc vẫn đúng.
  - Khi trích dẫn, cần ghi rõ là model nhỏ.

## Vì sao phù hợp với khóa học

- **Giải thích "vì sao" cho các quy tắc đã có:**
  - task mới thì mở chat mới;
  - sửa 2 lần không được thì quay lại bản trước;
  - `CLAUDE.md` phải ngắn;
  - chỉ cài ít plugin/MCP;
  - luôn đòi bằng chứng.
- **Nguồn uy tín, nội dung mới, cấu trúc dễ nhớ:** 4 lỗi đi với 4 cách sửa, nên làm được một checklist ngắn.
- **Khớp với dự án mẫu Cấp 1.** Skill `prepare-to-new-content` áp dụng đúng các kỹ thuật này:
  - các file kết quả là nguồn sự thật (compact/offload);
  - cổng duyệt có hash (validate);
  - `references/` chỉ nạp khi cần (curate);
  - cache không tạo lại những gì đã có (prune).

## Hạn chế

- Video viết cho người **build agent** (ví dụ: migrate một codebase), không có thao tác cụ thể nào cho vibe coder.
- **Bản quyền:** không dùng lại hình hoặc clip của IBM. Chỉ trích dẫn kèm link, và tự làm minh họa riêng.

## Đề xuất: thêm bài 3.8 "Quản lý context: vì sao chat càng dài AI càng 'ngu'"

| Lỗi | Triệu chứng vibe coder hay gặp | Cách sửa trong Claude Code |
|---|---|---|
| Poisoning | AI tin một điều sai ("đã test rồi", "thư viện tự xử lý") rồi cứ xây tiếp trên đó | **Validate:** bắt AI chạy thử hoặc đưa bằng chứng trước khi ghi kết luận (Phần 5). Sửa ngay ghi chú sai trong `CLAUDE.md`/`plan.md` |
| Distraction | Chat dài, AI lặp lại cách sửa cũ, rơi vào cảnh "sửa 1 hỏng 2" | **Compact:** dùng `/compact`. Tốt hơn: ghi tiến độ vào `progress.md`, rồi `/clear` và mở phiên mới từ file đó |
| Confusion | Cài quá nhiều MCP, plugin, skill "cho chắc", khiến AI chọn sai công cụ và tốn token | **Curate:** chỉ bật những gì dự án cần, dùng `/context` để xem cái gì đang chiếm chỗ (liên kết với các combo theo mức rủi ro ở Phần 6) |
| Clash | Yêu cầu cũ và mới cùng nằm trong chat hoặc `CLAUDE.md`, AI làm theo bản cũ | **Prune:** sửa thẳng vào `SPEC.md` thay vì viết thêm, xóa luật cũ, mở phiên mới với trạng thái hiện tại |

**Liên kết với các phần khác:**
- Phần 2: khái niệm context window, token, tool.
- Phần 4: sai lầm "chat dài vô tận", "cài skill lạ".
- Phần 5: validate chính là đòi bằng chứng.
- Phần 6: curate là chọn đúng combo plugin.

**Thêm:** video này cũng hợp để làm một video tiếng Việt cho kênh Dev Xịn bằng `prepare-to-new-content`, dùng để quảng bá khóa học. Transcript đã có sẵn.
