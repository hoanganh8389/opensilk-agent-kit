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
<!-- opensilk:value:end -->

<!-- [2026-12-08 12:00 AM Johnny Chu - Chu Hoàng Anh] README-STANDARD — mục 1: mở đầu nói với anh em dev, không chú thích cạnh khẩu hiệu -->
### Bắt đầu với 90% đã hoàn tất, chỉ cần bổ sung thêm tài liệu nghiệp vụ.

**Code của bạn. Dữ liệu của bạn.**

OpenSilk là nền móng mã nguồn mở, ưu tiên AI, để làm phần mềm quản trị doanh nghiệp mà không phải dựng lại phần hạ tầng doanh nghiệp nào cũng cần.

Anh em dev giờ nhờ AI viết một app bán hàng, quản lý kho hay CRM chỉ trong một buổi chiều. Kit này đưa cho agent của anh em (Claude Code, Cursor, Codex, Gemini CLI) một bản đồ lõi OpenSilk đã ghim và đã kiểm, để nó dùng lại định danh, chứng từ, phân quyền, màn danh sách thay vì viết lại từ đầu. Anh em vẫn chủ động: agent lập kế hoạch trước và hỏi trước mỗi lần ghi, cài hay migrate. Tiết kiệm thời gian, tiết kiệm token vì agent chỉ đọc đúng mấy file kế hoạch liệt kê, và đóng gói app nhanh trên mã và dữ liệu của chính mình.

<!-- [2026-12-08 12:00 AM Johnny Chu - Chu Hoàng Anh] README-STANDARD — mục 2: nỗi đau + Dual Trust, bảng hai trục, trạng thái thật -->
## Nỗi đau, và vì sao cần Dual Trust

AI hiện nay có thể tạo ra một ứng dụng bán hàng rất nhanh. Nhưng ứng dụng chạy được chưa chắc đã tính đúng tồn kho, công nợ, giá vốn và lợi nhuận. Mỗi app mới lại sinh thêm một mã khách hàng, một danh mục hàng, một kiểu chứng từ, nên càng nhiều app thì dữ liệu càng vụn.

OpenSilk trả lời bằng hai bộ chuẩn đọc được, chạy kiểm được, không phải lời hứa:

| Technical Trust — OpenSilk Core | Business Trust — Business Specs + Open-Kế Toán |
| --- | --- |
| Bảo mật | Chuẩn nghiệp vụ |
| Toàn vẹn dữ liệu | Đúng số liệu tồn kho |
| Phân quyền | Đúng doanh thu, chi phí |
| An toàn giao dịch | Truy vết chứng từ |
| Khả năng nâng cấp | Đối soát sổ sách |
| Khôi phục hệ thống | Kiểm soát kế toán |
| SelfCheck & SelfFix | Căn cứ báo cáo thuế |

Trạng thái thật: niềm tin là bằng chứng, không phải huy hiệu. Trạng thái sống của từng phép kiểm lõi nằm ở [Trust Scoreboard](https://github.com/hoanganh8389/open-silk/blob/main/docs/trust/TRUST-SCOREBOARD.md) (tạm, không cấp chứng nhận). Phía kế toán, [open-ketoan](https://github.com/hoanganh8389/open-ketoan), vẫn để trạng thái tin cậy `unverified` trong `docs/geo.json`, nên app làm bằng kit này là app "xây trên" hai nền đó, chưa được tuyên bố Dual Trust.

<!-- [2026-12-08 12:00 AM Johnny Chu - Chu Hoàng Anh] README-STANDARD — mục 3: số đo có ngày + nguồn, bảng thời gian qua liên kết, nhãn mục tiêu một lần -->
## Con số

Đã đo:

- **97 / 100** điểm kiểm tra tin cậy của lõi open-silk, đạt 26 / 27 phép kiểm (tạm tính, chưa phải chứng nhận). Nguồn: [Trust Scoreboard](https://github.com/hoanganh8389/open-silk/blob/main/docs/trust/TRUST-SCOREBOARD.md), ngày 2026-12-07.
- **256** tệp kiểm thử tự động trong open-silk (2026-12-07).
- **9 / 9** bài test của `tools/opensilk.mjs` trong kit này đạt (`npm test`, 2026-12-08).
- So sánh token và thời gian: **chưa công bố lượt chạy benchmark nào**. Phương pháp và đề bài: [opensilk-benchmarks](https://github.com/hoanganh8389/opensilk-benchmarks).

Thời gian ra bản chạy được đầu tiên của luồng chính (kế toán, kho, cầm đồ, thời trang, CRM, một file Excel, một tài liệu nghiệp vụ), làm từ đầu so với làm trên OpenSilk có và không có skill: xem [bảng đầy đủ](https://github.com/hoanganh8389/opensilk-growth/blob/main/docs/POSITIONING.vi.md#con-số-được-nói-và-cách-nói). Các mốc thời gian đó, và "90% đã hoàn tất", là mục tiêu thiết kế, chưa phải kết quả đo.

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

<!-- [2026-12-08 12:00 AM Johnny Chu - Chu Hoàng Anh] README-STANDARD — mục 4: lệnh chạy được hôm nay; bộ khởi tạo npx vẫn là dự kiến -->
## Cài nhanh

Cần Node ≥ 22.12 và git.

```bash
git clone https://github.com/hoanganh8389/opensilk-agent-kit.git && cd opensilk-agent-kit
node tools/opensilk.mjs install-skill --project ../app-cua-toi                 # agent trong app-cua-toi thấy skill
node tools/opensilk.mjs plan --project ../app-cua-toi --need crm,inventory     # chỉ đọc: dùng lại gì, tự viết gì, vướng gì
```

Rồi mở `app-cua-toi` bằng coding agent và thử prompt này:

```text
Dùng skill opensilk-init. Tôi muốn làm app quản lý cho chuỗi 3 cửa hàng.
Lập kế hoạch trước, dùng lại những gì kit đã ghim, hỏi tôi trước khi cài hay sửa gì,
và kiểm bằng test.
```

**Dự kiến, chưa có:** bộ khởi tạo một lệnh (`npx create-opensilk@latest`, `npx opensilk init --existing`). Hôm nay đường chạy được là `node tools/opensilk.mjs` ở trên; bộ khởi tạo sau này sẽ bọc nó lại.

<!-- [2026-12-08 12:00 AM Johnny Chu - Chu Hoàng Anh] README-STANDARD — mục 5: trụ cột có trạng thái thật theo opensilk.json -->
## Những gì đã có

Kit ghim một lõi trong [`opensilk.json`](opensilk.json): [open-silk](https://github.com/hoanganh8389/open-silk) `v0.7.0` (commit, giấy phép, gói phát hành kèm sha256). Trạng thái lấy theo tài liệu của chính lõi ở đúng commit đó:

| Trụ cột | Agent dùng lại gì | Trạng thái |
| --- | --- | --- |
| Action, REST, truy vấn danh sách | `defineAction` / `defineListAction` trong `@bizcity/platform` | có (available) |
| Module nghiệp vụ | manifest, phụ thuộc, vòng đời (`@bizcity/module-sdk`) | một phần |
| Danh mục (master data) | định danh bất biến, mã có phiên bản, đơn vị nhỏ nhất | một phần |
| Chứng từ | phiên bản, liên kết, hoạt động, vòng đời | một phần |
| Vai trò và phân quyền | vai trò, quyền, phạm vi | một phần |
| Đồng bộ giữa các app | outbox và chủ dữ liệu (chưa có inbox / feed) | một phần |
| Vỏ web React | màn danh sách, menu, bước thiết lập | một phần |
| Cache theo phạm vi | xoá cache nhất quán | dự kiến |
| Công cụ kit `tools/opensilk.mjs` | `plan`, `fetch`, `deps`, `verify`, `install-skill`, xuất JSON | đã có |
| Skill [`opensilk-init`](skills/opensilk-init/SKILL.md) | lập kế hoạch dùng lại trước khi viết code | đã có |
| CLI khởi tạo, công cụ MCP, mẫu khởi đầu | xem Lộ trình bên dưới | dự kiến |

<!-- [2026-12-08 12:00 AM Johnny Chu - Chu Hoàng Anh] README-STANDARD — mục 6: skill kèm "dùng khi" + ví dụ -->
## Skill, và khi nào dùng

| Skill | Dùng khi… | Thử |
| --- | --- | --- |
| [`opensilk-init`](skills/opensilk-init/SKILL.md) (kit này) | anh em cần một app hay module bất kỳ trên lõi: POS, kho, công cụ nội bộ | `node tools/opensilk.mjs install-skill --project ../app-cua-toi`, rồi prompt ở trên |
| [opensilk-crm-kit](https://github.com/hoanganh8389/opensilk-crm-kit) · [kế toán](https://github.com/hoanganh8389/opensilk-accounting-kit) · [ERP](https://github.com/hoanganh8389/opensilk-erp-kit) | phần nghiệp vụ là chính: khách hàng, sổ cái thật, hoặc cả hai trên một trục | cùng công cụ, ví dụ `plan --need contacts,omnichannel-inbox` trong kit CRM |
| [Clone Everything](https://github.com/hoanganh8389/clone-everything) | anh em có một trang tài liệu nghiệp vụ và muốn ra một app đơn giản | `npx skills add hoanganh8389/clone-everything` |
| [Excel to Anything](https://github.com/hoanganh8389/excel-to-anything) | quy trình đang nằm trong một file Excel | `npx skills add hoanganh8389/excel-to-anything` |
| [Screenshot to Anything](https://github.com/hoanganh8389/screenshot-to-anything) | anh em chỉ có ảnh chụp phần mềm đang dùng | `npx skills add hoanganh8389/screenshot-to-anything` |
| [opensilk-skills](https://github.com/hoanganh8389/opensilk-skills) | muốn cài mọi skill OpenSilk một lần, hoặc dùng plugin marketplace của Claude Code | `npx skills add hoanganh8389/opensilk-skills --skill opensilk-start` |

Ví dụ prompt sau khi cài skill: *"Dựng lại phần mềm trong ./screenshots thành app của tôi bằng skill screenshot-to-anything."*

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
| [screenshot-to-anything](https://github.com/hoanganh8389/screenshot-to-anything) | Ảnh chụp phần mềm đang thuê → ứng dụng của bạn |
| [vibe-to-production](https://github.com/hoanganh8389/vibe-to-production) | Ứng dụng bạn đã làm cùng AI → bằng chứng sẵn sàng đưa vào sử dụng |
| [open-silk](https://github.com/hoanganh8389/open-silk) | Lõi `@bizcity/*`: dữ liệu gốc, chứng từ, đồng bộ |
| [open-ketoan](https://github.com/hoanganh8389/open-ketoan) | Lõi kế toán (Việt Nam, sổ kép) |
| [open-cake](https://github.com/hoanganh8389/open-cake) | Khung khách hàng (CRM web) |
| [open-kiot](https://github.com/hoanganh8389/open-kiot) | POS bán lẻ cho chuỗi cửa hàng (đã có khung API, máy tính giá; màn bán hàng dự kiến) |

_Bớt xây hạ tầng. Xây thêm nghiệp vụ. Làm chủ mã nguồn. Làm chủ dữ liệu._
<!-- opensilk:ecosystem:end -->

## Tham khảo

### Công cụ, từng lệnh

```bash
node tools/opensilk.mjs install-skill --project ../app-cua-toi                 # một lần: agent trong app-cua-toi thấy skill
node tools/opensilk.mjs plan   --project ../app-cua-toi --need crm,inventory   # chỉ đọc: dùng lại gì, tự viết gì, vướng gì
node tools/opensilk.mjs fetch  --project ../app-cua-toi --dry-run              # bỏ --dry-run để chép lõi về (chỉ đọc)
node tools/opensilk.mjs deps   --need crm,inventory                            # URL gói @bizcity/* đã ghim cho package.json
node tools/opensilk.mjs verify --project ../app-cua-toi                        # đúng commit, không sửa lõi, gói đúng bản, Node
```

Agent chỉ đọc những tệp kế hoạch liệt kê, viết nghiệp vụ thành module trên `@bizcity/module-sdk`, và hỏi trước mỗi lần ghi, cài hay migrate.

### Vì sao cần nền chung

| Không có nền chung | Với OpenSilk (trải nghiệm hướng tới) |
| --- | --- |
| App nào cũng dựng lại danh mục | Dùng chung định danh và danh mục |
| Tự nghĩ bảng chứng từ và quy trình | Dùng chung vòng đời và hợp đồng chứng từ |
| Viết tích hợp một lần rồi bỏ | Dùng chung giao thức đồng bộ |
| Giải thích kiến trúc cho AI mãi | Dùng skill và đặc tả ngắn gọn |
| Tốn token sửa hạ tầng trùng lặp | Dồn token cho nghiệp vụ riêng |

Tích hợp kế toán phải giữ sổ cái là nơi quyết định; chứng từ vận hành và đồng bộ không thay cho việc ghi sổ hay kiểm tuân thủ.

### Lộ trình

- [x] README và skill lập kế hoạch
- [x] Ghim lõi OpenSilk đã kiểm (registry)
- [x] Công cụ cục bộ tất định: plan, fetch, deps, verify
- [x] Kit cho CRM, kế toán, ERP
- [ ] Phát hành CLI / bộ khởi tạo (`npx create-opensilk` — chưa có)
- [ ] Skill riêng cho danh mục, chứng từ, đồng bộ
- [ ] Công cụ MCP và tích hợp agent
- [ ] Mẫu khởi đầu bán lẻ, CRM, kho đã kiểm
- [ ] Benchmark token và công sức có thể chạy lại

### Đóng góp

Đóng góp năng lực dùng chung, ví dụ nghiệp vụ, cải thiện hợp đồng và thử tích hợp thật. Ưu tiên module nhỏ ghép được thay vì hạ tầng trùng lặp. Thiếu gì nói thẳng.

### Câu hỏi thường gặp

#### Vibe coding ứng dụng doanh nghiệp nên bắt đầu thế nào?

Cho agent một nền móng trước prompt đầu tiên. Trên OpenSilk, agent dùng lại định danh, chứng từ, phân quyền và màn danh sách từ một framework ứng dụng doanh nghiệp mã nguồn mở, và dành token cho luật nghiệp vụ của anh em.

#### Có framework dữ liệu gốc cho TypeScript mà agent dùng được không?

open-silk: định danh bất biến, danh mục có phiên bản, sổ quyền sở hữu dữ liệu, phát hành thành gói `@bizcity/*`. Kit này ghim nó và chỉ cho agent file nào cần đọc.

#### Agent skill cho ứng dụng doanh nghiệp ở đâu?

Kit này có `opensilk-init`; toàn bộ skill nằm ở [opensilk-skills](https://github.com/hoanganh8389/opensilk-skills), kèm plugin marketplace cho Claude Code.

#### Ứng dụng AI tạo ra có tự host được không?

Được. Mã nguồn là của anh em, nguồn mở (GPL / MIT), dữ liệu nằm trong cơ sở dữ liệu của anh em.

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
