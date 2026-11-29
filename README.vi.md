# OpenSilk

[English](README.md) · **Tiếng Việt**

### Làm phần mềm quản trị doanh nghiệp. Bắt đầu khi đã xong 90% phần nền.

**Nhanh gấp 10 lần. Hướng tới giảm 90% token AI. Code của bạn. Dữ liệu của bạn.**

OpenSilk là nền móng mã nguồn mở, ưu tiên AI, để làm phần mềm quản trị doanh nghiệp mà không phải dựng lại phần hạ tầng doanh nghiệp nào cũng cần.

Đừng bắt AI viết lại danh mục, chứng từ, định danh, đồng bộ và luật nghiệp vụ chung ở mỗi dự án. Dùng chung một nền, để AI tập trung vào cái riêng của doanh nghiệp bạn.

> **Mục tiêu thiết kế, chưa phải số đo.** Chúng tôi hướng tới việc 90% phần nền chung đã có sẵn trước khi bắt đầu phát triển riêng, và giảm tới 90% token AI so với cách làm từ đầu trong quy trình tương đương. Kết quả thật tuỳ phạm vi và cách làm. Chúng tôi sẽ công bố benchmark có thể chạy lại.

## Vì sao cần OpenSilk?

Vibe coding giúp viết phần mềm dễ hơn, nhưng không tự làm cho dữ liệu doanh nghiệp nhất quán, truy được nguồn và đáng tin.

Mỗi app mới lại sinh thêm một mã khách hàng, một danh mục hàng, một kiểu chứng từ, một đường tích hợp. Nhiều app không nên đồng nghĩa với dữ liệu vụn vặt.

| Không có nền chung | Với OpenSilk (trải nghiệm hướng tới) |
| --- | --- |
| App nào cũng dựng lại danh mục | Dùng chung định danh và danh mục |
| Tự nghĩ bảng chứng từ và quy trình | Dùng chung vòng đời và hợp đồng chứng từ |
| Viết tích hợp một lần rồi bỏ | Dùng chung giao thức đồng bộ |
| Giải thích kiến trúc cho AI mãi | Dùng skill và đặc tả ngắn gọn |
| Tốn token sửa hạ tầng trùng lặp | Dồn token cho nghiệp vụ riêng |

## Nền móng

- **Danh mục (Master Data):** định danh bất biến, mã có phiên bản, đơn vị nhỏ nhất, chủ dữ liệu rõ ràng.
- **Chứng từ (Document):** vòng đời, phiên bản, liên kết chứng từ để truy từ đầu tới cuối.
- **Đồng bộ (Sync):** outbox, luồng thay đổi, chủ ghi giữa các app.

Trạng thái thật của từng phần ghi trong [`opensilk.json`](opensilk.json): `available` (có), `partial` (một phần), `planned` (kế hoạch).

## AI làm việc với lõi thế nào

Kit ghim một lõi đã kiểm trong [`opensilk.json`](opensilk.json): [open-silk](https://github.com/hoanganh8389/open-silk) `v0.7.0` (commit, giấy phép, gói phát hành kèm sha256), cùng bảng **nhu cầu nghiệp vụ → năng lực lõi** và các mảng lõi cố ý để app tự làm.

Cần Node ≥ 22.12 và git.

```bash
git clone https://github.com/hoanganh8389/opensilk-agent-kit.git
cd opensilk-agent-kit
node tools/opensilk.mjs install-skill --project ../app-cua-toi                 # một lần: agent trong app-cua-toi thấy skill
node tools/opensilk.mjs plan   --project ../app-cua-toi --need crm,inventory   # chỉ đọc: dùng lại gì, tự viết gì, vướng gì
node tools/opensilk.mjs fetch  --project ../app-cua-toi --dry-run              # bỏ --dry-run để chép lõi về (chỉ đọc)
node tools/opensilk.mjs deps   --need crm,inventory                            # URL gói @bizcity/* đã ghim cho package.json
node tools/opensilk.mjs verify --project ../app-cua-toi                        # đúng commit, không sửa lõi, gói đúng bản, Node
```

Rồi mở `app-cua-toi` bằng Claude Code, Cursor, Codex hay Gemini CLI và nói:

```text
Dùng skill opensilk-init. Tôi muốn làm app quản lý cho chuỗi 3 cửa hàng.
Lập kế hoạch trước, dùng lại những gì kit đã ghim, hỏi tôi trước khi cài hay sửa gì,
và kiểm bằng test.
```

Agent chỉ đọc những tệp kế hoạch liệt kê, viết nghiệp vụ thành module trên `@bizcity/module-sdk`, và hỏi trước mỗi lần ghi, cài hay migrate.

## Kit theo nghiệp vụ

Cùng công cụ, cùng luật, đã ghim sẵn tầng nghiệp vụ:

| Kit | Dựa trên | Dùng cho |
| --- | --- | --- |
| [opensilk-crm-kit](https://github.com/hoanganh8389/opensilk-crm-kit) | open-silk + [open-cake](https://github.com/hoanganh8389/open-cake) | khách hàng, hộp thư đa kênh, chăm sóc khách |
| [opensilk-accounting-kit](https://github.com/hoanganh8389/opensilk-accounting-kit) | open-silk + [open-ketoan](https://github.com/hoanganh8389/open-ketoan) | phần mềm kế toán; POS / shop / CRM ghi sổ |
| [opensilk-erp-kit](https://github.com/hoanganh8389/opensilk-erp-kit) | open-silk + open-ketoan + open-cake | bán hàng, mua hàng, kho, kế toán, khách hàng trong một hệ |

## Lộ trình

- [x] README và skill lập kế hoạch
- [x] Ghim lõi OpenSilk đã kiểm (registry)
- [x] Công cụ cục bộ tất định: plan, fetch, deps, verify
- [x] Kit cho CRM, kế toán, ERP
- [ ] Phát hành CLI / bộ khởi tạo (`npx create-opensilk` — chưa có)
- [ ] Skill riêng cho danh mục, chứng từ, đồng bộ
- [ ] Công cụ MCP và tích hợp agent
- [ ] Mẫu khởi đầu bán lẻ, CRM, kho đã kiểm
- [ ] Benchmark token và công sức có thể chạy lại

## Đóng góp

Đóng góp năng lực dùng chung, ví dụ nghiệp vụ, cải thiện hợp đồng và thử tích hợp thật. Ưu tiên module nhỏ ghép được thay vì hạ tầng trùng lặp. Thiếu gì nói thẳng.

## Giấy phép

Kit này (tài liệu, skill, công cụ) dùng [MIT](LICENSE). Lõi open-silk dùng GPL-2.0-or-later: app nào đóng gói hoặc liên kết các gói `@bizcity/*` phải tuân theo GPL. Xem LICENSE của từng nguồn ở đúng commit ghim.

---

**Đừng bắt developer học OpenSilk trước. Hãy để agent AI của họ biết dùng OpenSilk.**
