# Claude Agent Adoption Kit

Bộ tài liệu dùng lại để áp dụng Claude Agent vào bất kỳ dự án phần mềm nào.

Mục tiêu:

- Tối ưu cấu hình agent hiện có thay vì tạo hệ thống song song.
- Chuẩn hóa quy tắc, skill, subagent và kiểm chứng.
- Giữ con người xác nhận thay đổi, commit và rollout.
- Đảm bảo mọi thay đổi có bằng chứng kiểm chứng.

## Cấu trúc

```text
claude-agent-adoption/
├── README.md
├── plan.md
├── report.md
└── templates/
    ├── CLAUDE.md
    ├── AGENTS.md
    ├── skill.md
    ├── subagent.md
    └── verification.md
```

## Cách sử dụng

1. Sao chép toàn bộ folder `claude-agent-adoption` vào project hoặc giữ nguyên folder này làm source kit.
2. Chạy audit theo `report.md`.
3. Dùng `templates/CLAUDE.md` và `templates/AGENTS.md` để chuẩn hóa entrypoint.
4. Chỉ tạo skill hoặc subagent khi audit xác nhận có quy trình lặp lại cần đóng gói.
5. Dùng `templates/verification.md` để chọn kiểm chứng theo loại thay đổi; nếu copy riêng từng file, cập nhật mọi tham chiếu path.
6. Pilot trên một task nhỏ trước khi rollout.

## Thứ tự triển khai

1. Audit `CLAUDE.md`, `AGENTS.md`, rules, skills, hooks và settings.
2. Xác định quy trình lặp lại và khoảng trống.
3. Chuẩn hóa entrypoint và shared policy.
4. Tái sử dụng skill hiện có.
5. Chỉ tạo skill mới khi có quy trình chưa được bao phủ.
6. Chỉ tạo subagent khi cần context hoặc tool access riêng.
7. Pilot, đo metric và quyết định giữ, sửa hoặc bỏ.

## Nguyên tắc

- Không duplicate quy tắc giữa `CLAUDE.md`, `AGENTS.md` và skills.
- Không tạo subagent chỉ để tạo cảm giác “có AI”.
- Không cấp MCP hoặc quyền commit mặc định.
- Không để reviewer sửa file.
- Không báo hoàn thành khi chưa chạy kiểm chứng phù hợp.
