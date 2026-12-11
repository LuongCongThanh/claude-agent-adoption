# Claude Agent Adoption Plan

> Copy file này vào project, thay các placeholder và xóa phần không áp dụng.

## Destination

Áp dụng Claude Agent vào `{{PROJECT_NAME}}` để:

- Tăng tính nhất quán giữa các agent và developer.
- Tăng khả năng tự kiểm chứng.
- Giảm việc lặp lại hướng dẫn.
- Cô lập tác vụ cần context hoặc tool access riêng.
- Giữ con người xác nhận thay đổi có rủi ro.

## Current state

- Repository: `{{REPOSITORY_PATH}}`
- Ngôn ngữ/framework: `{{STACK}}`
- Entrypoint hiện có:
  - `CLAUDE.md`: `{{YES_OR_NO}}`
  - `AGENTS.md`: `{{YES_OR_NO}}`
  - Project skills: `{{YES_OR_NO}}`
  - Rules/instructions: `{{YES_OR_NO}}`
  - Hooks/settings: `{{YES_OR_NO}}`
- Task tracker: `{{TASK_TRACKER}}`
- Chuỗi kiểm chứng hiện có: `{{VERIFICATION_COMMANDS}}`

## Decisions

| # | Câu hỏi | Quyết định |
|---|---|---|
| 01 | Mục tiêu | `{{GOAL}}` |
| 02 | Chiến lược | Tối ưu hệ thống hiện có trước |
| 03 | Skills | Audit và tái sử dụng trước khi tạo mới |
| 04 | Subagents | Chỉ tạo khi có tác vụ cần context/tool access riêng |
| 05 | MCP | Không cấp mặc định |
| 06 | Commit | Agent không commit nếu chưa được xác nhận |
| 07 | Verification | Dùng chuỗi kiểm chứng theo loại thay đổi |

## Phase 1 — Audit

Kiểm tra:

- `CLAUDE.md`, `AGENTS.md` và entrypoint của agent.
- Rules, instructions và convention.
- Skills hiện có và trigger của từng skill.
- Hooks, settings và permissions.
- MCP servers.
- Task tracker và workflow hiện có.
- Package scripts và command kiểm chứng.

Kết quả:

- Mapping `cần làm -> skill/workflow hiện có -> khoảng trống`.
- Danh sách rule trùng lặp hoặc mâu thuẫn.
- Danh sách skill/subagent cần tạo hoặc bỏ.
- Quyết định có nên dùng subagent.

## Phase 2 — Chuẩn hóa entrypoint

- `CLAUDE.md` chỉ là entrypoint ngắn.
- `AGENTS.md` chứa shared policy và convention.
- Rules theo file scope được đặt ở vị trí phù hợp.
- Không duplicate quy tắc trong nhiều file.
- Cập nhật workflow và command theo repository thật.

## Phase 3 — Skills

Tái sử dụng skill hiện có trước.

Chỉ tạo skill mới khi:

- Có quy trình lặp lại.
- Skill hiện có không bao phủ.
- Có trigger rõ.
- Có đầu ra hoặc checklist có thể kiểm chứng.

## Phase 4 — Subagents

Chỉ tạo subagent khi:

- Tác vụ cần context riêng.
- Tác vụ cần tool access khác biệt.
- Tác vụ lặp lại và có output contract rõ.
- Skill/workflow hiện có không đủ để cô lập công việc.

Đề xuất role tối thiểu:

- `implementer`: triển khai task đã đặc tả.
- `spec-reviewer`: kiểm tra implementation đáp ứng spec.
- `code-quality-reviewer`: rà soát chất lượng và convention.

Quy tắc:

- Reviewer không sửa file.
- Subagent không commit mặc định.
- Không cấp MCP mặc định.
- Dùng output contract cố định.

## Phase 5 — Pilot

Chọn một task:

- Có spec rõ.
- Phạm vi nhỏ.
- Không chạm production.
- Không cần migration hoặc thay đổi schema nếu chưa cần.

Ghi metric:

- Latency.
- Cost.
- Rework.
- Spec gaps.
- Quality findings.
- Verification pass rate.
- False delegation rate.

Chỉ rollout nếu pilot chứng minh giá trị.

## Verification

Xem `{{VERIFICATION_PATH}}` hoặc copy `templates/verification.md` vào path bạn đã chọn.

Chuỗi chuẩn chỉ dùng khi command tồn tại:

```bash
{{VERIFY_COMMANDS}}
```

Không báo hoàn thành nếu chưa chạy command phù hợp và đọc kết quả.

## Out of scope

- Không sửa code trong giai đoạn plan.
- Không tạo skill/subagent trước khi audit.
- Không thay đổi hook, MCP hoặc settings ngoài phạm vi xác nhận.
- Không commit, push, merge hoặc mở PR nếu chưa được xác nhận.
- Không tự động hóa production.
