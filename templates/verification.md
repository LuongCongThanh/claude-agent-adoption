# Verification Matrix

Chọn command theo loại thay đổi. Chỉ chạy command thực sự tồn tại trong project.

## Standard

| Loại | Command | Khi nào dùng |
|---|---|---|
| Config sync | `{{CONFIG_CHECK}}` | Thay đổi skill, hooks, settings hoặc mirror |
| Type check | `{{TYPECHECK}}` | Thay đổi TypeScript hoặc type contract |
| Lint | `{{LINT}}` | Mọi thay đổi code |
| Unit/integration test | `{{TEST}}` | Thay đổi behavior hoặc logic |
| Build | `{{BUILD}}` | Thay đổi code hoặc dependency |

## Conditional

| Loại | Command | Khi nào dùng |
|---|---|---|
| E2E | `{{E2E}}` | Thay đổi API hoặc user flow |
| API contract | `{{API_CHECK}}` | Thay đổi endpoint, DTO hoặc OpenAPI |
| Database migration | `{{DB_CHECK}}` | Thay đổi schema hoặc migration |
| Convention | `{{CONVENTION_CHECK}}` | Thay đổi structure hoặc convention |
| Security | `{{SECURITY_CHECK}}` | Thay đổi auth, authorization hoặc secret handling |
| Documentation | `{{DOC_CHECK}}` | Thay đổi docs có validation riêng |

## Completion rule

Không báo hoàn thành nếu:

- Không chạy command phù hợp.
- Không đọc kết quả thực tế.
- Chỉ dựa vào hook hoặc output của agent.
- Có command bị skip nhưng không nêu lý do.
