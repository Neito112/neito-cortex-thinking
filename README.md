# Neito Cortex Thinking

## Tiếng Việt

Neito Cortex là tư duy về một **bộ luật vận hành công việc cho agent**: từ khi nhận yêu cầu đến khi có kết quả kiểm chứng được. Cortex không chỉ là ghi chú hay tra cứu kiến thức. Nó kết hợp bộ nhớ dài hạn, phân vai bắt buộc, sinh tool chuyên gia nhỏ, vòng phản xạ, bộ gia tốc tìm kiếm theo mốc và cơ chế ép sửa liên tục tới khi qua kiểm chứng.

Repo này **không kèm code và không chứa secret**. Mục đích là để người đọc hiểu nguyên lý, còn agent đọc tài liệu chính bằng tiếng Anh rồi tự thiết kế hệ thống riêng theo cùng tư duy.

### Đọc gì trước?

- Người dùng: đọc phần giới thiệu này.
- Agent: đọc [CORTEX-OPERATING-BRAIN.md](CORTEX-OPERATING-BRAIN.md) — tài liệu vận hành đầy đủ bằng tiếng Anh, viết để agent áp dụng trực tiếp.

### Ý tưởng cốt lõi

- Bộ nhớ là sản phẩm chính; thẻ hiển thị chỉ là cầu nối.
- Không bao giờ tự làm tự duyệt: Researcher/Manager, Worker swarm, Verifier và CodeChecker là bốn vai khác nhau.
- Giám sát và checker ép nhân viên sửa liên tục tới khi qua kiểm chứng; không dừng ở trạng thái blocked, không đầu việc nào bị bỏ quên.
- Lớp vận hành qua Cortex dùng Rust toàn bộ: recall, ghi nhớ, sinh tool, thực thi nhiệm vụ và check code.
- Kiến thức sinh thành mốc; mỗi mốc kèm tool rẽ nhánh, nở ra vô hạn có kiểm soát. Tìm kiếm hai chiều trả đường dẫn liền mạch tới đích.
- Mode chuyên ngành chỉ cho mượn có hạn và stream chỉ đọc; bộ nhớ lõi offline đầy đủ, không bao giờ bị khóa.
- Setup tự động: đăng nhập GitHub/Hugging Face bằng trình duyệt, đặt passphrase, còn lại hệ thống tự cấu hình và đồng bộ snapshot mã hóa.

## English

Neito Cortex is a way of thinking about an **operating law for agent work**: from receiving a request to producing a verified result. Cortex is not merely notes or knowledge search. It combines long-term memory, mandatory role separation, small specialist tool generation, reflex loops, milestone-accelerated search, and a repair loop that keeps workers fixing until verification passes.

This repository contains **no code and no secrets**. Humans can read this introduction to understand the idea; agents should read the main English operating document and design their own implementation from the same principles.

### What to read first

- Humans: read this introduction.
- Agents: read [CORTEX-OPERATING-BRAIN.md](CORTEX-OPERATING-BRAIN.md) — the full English operating document, written for direct agent application.

### Core ideas

- Memory is the main product; the display card is only a bridge.
- Never self-build and self-approve: Researcher/Manager, Worker swarm, Verifier, and CodeChecker are four distinct roles.
- The supervisor and checker force continuous repair until verification passes; work never stops at “blocked,” and no task is forgotten.
- The Cortex operating layer is Rust end to end: recall, memory writes, tool generation, task execution, and code checking.
- Knowledge grows as milestones; each milestone carries a branching tool and expands indefinitely under quality control. Bidirectional search returns one continuous path to the target.
- Specialist modes are lent for a limited time and streamed read-only; core memory works fully offline and is never locked.
- Setup is automatic: sign in to GitHub/Hugging Face in the browser, set a passphrase, and the system configures itself and syncs encrypted snapshots.
