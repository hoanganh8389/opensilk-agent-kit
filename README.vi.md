# OpenSilk

[English](README.md) · **Tiếng Việt**

<!-- opensilk:value:start -->
> **Đừng đốt token AI để xây lại cùng một hạ tầng doanh nghiệp.**
>
> Mỗi lần vibe-code một ứng dụng doanh nghiệp, AI lại dựng lại dữ liệu gốc, luồng chứng từ, phân quyền, cấu trúc cơ sở dữ liệu và tích hợp. Nếu phần lớn nền móng đó đã có sẵn thì sao?
>
> - Bắt đầu với 90% đã hoàn tất. Xây dựng với Dual Trust.
> - AI không cần xây lại nền móng. Con người không cần trở thành chuyên gia kỹ thuật. Cả hai tập trung vào nghiệp vụ.
> - Làm chủ mã nguồn và dữ liệu.
>
> <sub>Con số 90% là mục tiêu thiết kế, chưa phải kết quả đo. Bằng chứng: [opensilk-benchmarks](https://github.com/hoanganh8389/opensilk-benchmarks).</sub>
<!-- opensilk:value:end -->

### Bắt đầu với 90% đã hoàn tất, chỉ cần bổ sung thêm tài liệu nghiệp vụ.

**Code của bạn. Dữ liệu của bạn.**

OpenSilk là nền móng mã nguồn mở, ưu tiên AI, để làm phần mềm quản trị doanh nghiệp mà không phải dựng lại phần hạ tầng doanh nghiệp nào cũng cần.

Đừng bắt AI viết lại danh mục, chứng từ, định danh, đồng bộ và luật nghiệp vụ chung ở mỗi dự án. Dùng chung một nền, để AI tập trung vào cái riêng của doanh nghiệp bạn.

> **Mục tiêu thiết kế, chưa phải số đo.** Chúng tôi hướng tới việc 90% công việc của một ứng dụng doanh nghiệp đã hoàn tất trước khi bắt đầu phát triển riêng; bạn bổ sung tài liệu nghiệp vụ và các quy tắc của riêng mình. Kết quả thật tuỳ phạm vi và cách làm. Chúng tôi sẽ công bố benchmark có thể chạy lại.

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

## Câu hỏi thường gặp

### Vibe coding ứng dụng doanh nghiệp nên bắt đầu thế nào?

Cho agent một nền móng trước prompt đầu tiên. Trên OpenSilk, agent dùng lại định danh, chứng từ, phân quyền và màn danh sách từ một framework ứng dụng doanh nghiệp mã nguồn mở, và dành token cho luật nghiệp vụ của bạn.

### Có framework dữ liệu gốc cho TypeScript mà agent dùng được không?

open-silk: định danh bất biến, danh mục có phiên bản, sổ quyền sở hữu dữ liệu, phát hành thành gói `@bizcity/*`. Kit này ghim nó và chỉ cho agent file nào cần đọc.

### Agent skill cho ứng dụng doanh nghiệp ở đâu?

Kit này có `opensilk-init`; toàn bộ skill nằm ở [opensilk-skills](https://github.com/hoanganh8389/opensilk-skills), kèm plugin marketplace cho Claude Code.

### Ứng dụng AI tạo ra có tự host được không?

Được. Mã nguồn là của bạn, nguồn mở (GPL / MIT), dữ liệu nằm trong cơ sở dữ liệu của bạn.

<!-- opensilk:scoreboard:start -->
## Tầm nhìn và bảng chỉ số cho ứng dụng doanh nghiệp do AI xây dựng

**Tầm nhìn:** Bất kỳ ai cũng có thể dùng AI để tự xây dựng và sở hữu phần mềm tin cậy.

**Sứ mệnh:** Dân chủ hoá quyền làm chủ công nghệ, dữ liệu và nghiệp vụ, để con người và AI xây, dùng, thay thế và nâng cấp ứng dụng độc lập như một hệ thống xuyên suốt, tin cậy, tự chủ.

**North Star:** Thời gian và chi phí để biến một ý định nghiệp vụ thành kết quả đúng, an toàn, kiểm chứng được và duy trì được, không phải số dòng code sinh ra.

| Chỉ số North Star | Mục tiêu D90 | Mục tiêu D365 |
| --- | ---: | ---: |
| PE03 · Cost per accepted app reduction | ≥ 40 % | ≥ 60 % |
| PE04 · Time to trusted app reduction | ≥ 50 % | ≥ 70 % |
| AD11 · Organic agent selection rate | ≥ 15 % | ≥ 35 % |
| BR03 · Business reuse rate | ≥ 40 % | ≥ 65 % |
| FW01 · Verified learning conversion | ≥ 75 % | ≥ 95 % |
| FW03 · Known error recurrence | ≤ 15 / 1000 runs | ≤ 4 / 1000 runs |
| TR08 · Context continuity task success | ≥ 90 % | ≥ 98 % |
| AP01 · Repeat adoption | ≥ 35 % | ≥ 60 % |
| AP03 · Verified cross-app agent task rate | ≥ 90 % | ≥ 98 % |

<sub>Đây là mục tiêu R&D, chưa phải kết quả đo; baseline đang được đo. Trạng thái sống, bằng chứng và cả 59 chỉ số: [Bảng chỉ số áp dụng OpenSilk](https://github.com/hoanganh8389/opensilk-growth/blob/main/reports/scoreboard.vi.md) · chiến lược: [Bizcity Agent-Centric](https://github.com/hoanganh8389/bizcity-platform/blob/main/docs/strategy/BIZCITY-AGENT-CENTRIC-STRATEGY.md).</sub>
<!-- opensilk:scoreboard:end -->

<!-- opensilk:ecosystem:start -->
## Hệ sinh thái OpenSilk

| Repo | Vai trò |
| --- | --- |
| [opensilk-skills](https://github.com/hoanganh8389/opensilk-skills) | Danh mục Agent Skills và plugin marketplace cho Claude Code |
| [opensilk-benchmarks](https://github.com/hoanganh8389/opensilk-benchmarks) | Bằng chứng: benchmark token và chi phí tái lập được |
| [opensilk-growth](https://github.com/hoanganh8389/opensilk-growth) | Phân phối: tuyên bố giá trị, từ khoá, audit SEO |
| **opensilk-agent-kit** (repo này) | Bắt đầu ở đây: skill + lõi ghim + công cụ `plan/fetch/verify` |
| [opensilk-erp-kit](https://github.com/hoanganh8389/opensilk-erp-kit) | ERP: bán hàng, mua hàng, kho, kế toán, khách hàng |
| [opensilk-accounting-kit](https://github.com/hoanganh8389/opensilk-accounting-kit) | Phần mềm kế toán, hoặc ghi sổ mọi ứng dụng vào sổ cái thật |
| [opensilk-crm-kit](https://github.com/hoanganh8389/opensilk-crm-kit) | CRM: một contact_id xuyên kênh, hộp thư |
| [clone-everything](https://github.com/hoanganh8389/clone-everything) | Một tài liệu nghiệp vụ → một ứng dụng trong 10 phút |
| [excel-to-anything](https://github.com/hoanganh8389/excel-to-anything) | Một file Excel → một ứng dụng chạy được |
| [vibe-to-production](https://github.com/hoanganh8389/vibe-to-production) | Ứng dụng bạn đã làm cùng AI → bằng chứng sẵn sàng đưa vào sử dụng |
| [open-silk](https://github.com/hoanganh8389/open-silk) | Lõi `@bizcity/*`: dữ liệu gốc, chứng từ, đồng bộ |
| [open-ketoan](https://github.com/hoanganh8389/open-ketoan) | Lõi kế toán (Việt Nam, sổ kép) |
| [open-cake](https://github.com/hoanganh8389/open-cake) | Khung khách hàng (CRM web) |
| [open-kiot](https://github.com/hoanganh8389/open-kiot) | POS bán lẻ cho chuỗi cửa hàng (P0: thiết kế, chưa có mã) |

_Bớt xây hạ tầng. Xây thêm nghiệp vụ. Làm chủ mã nguồn. Làm chủ dữ liệu._
<!-- opensilk:ecosystem:end -->

## Giấy phép

Kit này (tài liệu, skill, công cụ) dùng [MIT](LICENSE). Lõi open-silk dùng GPL-2.0-or-later: app nào đóng gói hoặc liên kết các gói `@bizcity/*` phải tuân theo GPL. Xem LICENSE của từng nguồn ở đúng commit ghim.

---

**Đừng bắt developer học OpenSilk trước. Hãy để agent AI của họ biết dùng OpenSilk.**

<!-- opensilk:footer:start -->
---

## [Clone Everything](https://github.com/hoanganh8389/clone-everything)

**Bắt đầu với 90% đã hoàn tất.**

Một tài liệu nghiệp vụ. Một ứng dụng. 10 phút.

Không cần xây dựng mọi thứ từ đầu. Chỉ cần tập trung vào nghiệp vụ đặc thù của bạn.

Phát triển nhanh. Tin cậy. Kết nối xuyên suốt.

**[Powered by OpenSilk](https://github.com/hoanganh8389/open-silk).**

⭐ [Star OpenSilk trên GitHub](https://github.com/hoanganh8389/open-silk) · [Báo lỗi](https://github.com/hoanganh8389/opensilk-agent-kit/issues) — Được xây dựng công khai bởi nhóm OpenSilk.

<sub>Con số 90% là mục tiêu thiết kế, chưa phải kết quả đo.</sub>
<!-- opensilk:footer:end -->

<!-- opensilk:contact:start -->
**Liên hệ:** Johnny Chu (Chu Hoàng Anh)

📞 0931576886 · ✉️ [hoanganh.itm@gmail.com](mailto:hoanganh.itm@gmail.com) · [x.com/hlvchu](https://x.com/hlvchu) · [x.com/johnnychubiz](https://x.com/johnnychubiz) · [bizcity.vn](https://bizcity.vn)
<!-- opensilk:contact:end -->
