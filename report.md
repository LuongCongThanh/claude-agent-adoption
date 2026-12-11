# Claude Agent Adoption Report

> Dùng report này để audit một project trước khi áp dụng Claude Agent.

## Project

- Tên project: `{{PROJECT_NAME}}`
- Repository: `{{REPOSITORY_PATH}}`
- Stack: `{{STACK}}`
- Ngày audit: `{{DATE}}`

## Executive summary

- Mục tiêu:
- Trạng thái hiện tại:
- Khoảng trống lớn nhất:
- Khuyến nghị:

## Inventory

| Thành phần | Vị trí | Trạng thái | Ghi chú |
|---|---|---|---|
| CLAUDE.md | `{{PATH}}` | `{{STATUS}}` | |
| AGENTS.md | `{{PATH}}` | `{{STATUS}}` | |
| Project skills | `{{PATH}}` | `{{STATUS}}` | |
| Rules/instructions | `{{PATH}}` | `{{STATUS}}` | |
| Hooks/settings | `{{PATH}}` | `{{STATUS}}` | |
| MCP servers | `{{PATH}}` | `{{STATUS}}` | |
| Task tracker | `{{PATH}}` | `{{STATUS}}` | |
| Verification scripts | `{{PATH}}` | `{{STATUS}}` | |

## Findings

### High

1. **Tên finding**
   - Vị trí:
   - Vấn đề:
   - Tác động:
   - Đề xuất sửa:

### Medium

1. **Tên finding**
   - Vị trí:
   - Vấn đề:
   - Tác động:
   - Đề xuất sửa:

### Low

1. **Tên finding**
   - Vị trí:
   - Vấn đề:
   - Tác động:
   - Đề xuất sửa:

## Skill gap analysis

| Quy trình lặp lại | Skill hiện có | Khoảng trống | Khuyến nghị |
|---|---|---|---|
| `{{WORKFLOW}}` | `{{SKILL}}` | `{{GAP}}` | `{{ACTION}}` |

## Subagent decision

Chỉ đề xuất subagent khi audit chứng minh có một trong các nhu cầu:

- Context riêng.
- Tool access khác biệt.
- Quy trình review độc lập.
- Tác vụ tạo nhiều output trung gian.

| Role | Cần thiết? | Lý do | Tools | Skills | Model |
|---|---|---|---|---|---|
| implementer | `{{YES_OR_NO}}` | | | | |
| spec-reviewer | `{{YES_OR_NO}}` | | | | |
| code-quality-reviewer | `{{YES_OR_NO}}` | | | | |

## Verification

| Loại thay đổi | Command thực tế | Exit code | Evidence | Kết quả | Lý do skip |
|---|---|---|---|---|---|
| Config sync | `{{COMMAND}}` | `{{EXIT_CODE}}` | `{{EVIDENCE}}` | `{{PASS_FAIL_NOT_RUN}}` | `{{SKIP_REASON}}` |
| Type | `{{COMMAND}}` | `{{EXIT_CODE}}` | `{{EVIDENCE}}` | `{{PASS_FAIL_NOT_RUN}}` | `{{SKIP_REASON}}` |
| Lint | `{{COMMAND}}` | `{{EXIT_CODE}}` | `{{EVIDENCE}}` | `{{PASS_FAIL_NOT_RUN}}` | `{{SKIP_REASON}}` |
| Unit/integration test | `{{COMMAND}}` | `{{EXIT_CODE}}` | `{{EVIDENCE}}` | `{{PASS_FAIL_NOT_RUN}}` | `{{SKIP_REASON}}` |
| Build | `{{COMMAND}}` | `{{EXIT_CODE}}` | `{{EVIDENCE}}` | `{{PASS_FAIL_NOT_RUN}}` | `{{SKIP_REASON}}` |
| E2E/API | `{{COMMAND}}` | `{{EXIT_CODE}}` | `{{EVIDENCE}}` | `{{PASS_FAIL_NOT_RUN}}` | `{{SKIP_REASON}}` |

## Recommended roadmap

1. Chuẩn hóa entrypoint.
2. Xóa rule trùng lặp hoặc mâu thuẫn.
3. Tái sử dụng skill hiện có.
4. Tạo skill mới nếu còn khoảng trống.
5. Pilot subagent nếu có tác vụ phù hợp.
6. Rollout có metric và cổng xác nhận.
