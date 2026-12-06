# SKILLS.md: quy tắc xây dựng longpeoo.io.vn

Tài liệu này là **luật** cho mọi thay đổi trên website, dù do người hay AI thực hiện.
Đọc hết trước khi thêm trang, section hay component mới. Khi một quy tắc cần đổi, sửa file này trước rồi mới sửa code.

Skill tham khảo đã cài trong `.claude/skills/`:
- `shadcn` (shadcn/ui): quy tắc dùng component, styling, CLI. **Áp dụng đầy đủ.**
- `frontend-design` (Anthropic): nguyên tắc chung về typography, câu chữ, chất lượng tối thiểu.
  Danh sách "dấu hiệu AI" trong skill này **không áp dụng** cho các yếu tố đã chốt ở mục 1
  (chính skill ghi: yêu cầu của chủ dự án luôn thắng).

Plugin Claude Code (cài ở phạm vi người dùng, không nằm trong repo): `taste-skill` của Leonxlnx (`/plugin install taste-skill@taste-skill`).
Skill này viết cho việc dựng **website mới** bằng bộ khung riêng của nó, nên ở đây chỉ dùng phần hợp với thiết kế đã chốt:
- **Áp dụng:** luật câu chữ (nói thẳng sản phẩm là gì; nút = động từ + thứ nhận được; không số liệu, khách hàng, lời khen tự bịa;
  không từ sáo như "đột phá", "mạnh mẽ", "seamless"; mỗi thủ pháp tu từ dùng một lần), thẻ "hai tầng, không ba"
  (thẻ → khung hình → nội dung), lề thẻ ≥ 24px, mọi hàng thẻ đầy và thẳng hàng, vùng bấm ≥ 44px,
  công cụ `scripts/copy-lint.mjs` (soát chữ tiếng Anh trên trang đã build) và `scripts/shoot.mjs` (chụp cả trang).
- **Không áp dụng:** bảng màu/font "chia bài", khung `starter.html` + `system.css`, luật "mỗi section một màn hình",
  cấm hiện dần khi cuộn, cấm chú thích ảnh, cổng `gate.mjs` (nó chấm theo bộ khung của skill, không phải Mission Log).

---

## 1. Thiết kế đã chốt: "Mission Log"

Chủ dự án đã chọn và yêu cầu **giữ nguyên** thiết kế này. Không tự ý thiết kế lại. Muốn đổi hướng thì phải hỏi trước.

**Ý tưởng:** nhật ký sứ mệnh, kết hợp bảng điều khiển phóng tàu (kỹ sư vũ trụ) với sổ tay du lịch (travel vlogger).
Dễ thương, năng động nhưng vẫn nghiêm túc.

**Các yếu tố nhận diện phải giữ:**
- Nhãn telemetry chữ mono in hoa: mã + tên mục, ví dụ `MSN-00 · Bệ phóng`, `MSN-99 · Gửi tín hiệu`, toạ độ `21.03°N · 105.85°E`.
  Mã (`MSN-xx`, `P1`, `T+00`, `PL-01`, `ALT`, `UTC`) giữ nguyên ở mọi ngôn ngữ; phần chữ lấy từ `src/i18n/` (xem mục 5).
- Logo góc trái: Orbi + chữ **Longpeoo** (`public/brand/longpeoo-wordmark.webp`, dùng làm CSS mask nên tự đổi màu theo sáng/tối; rê chuột chuyển cam).
- Thanh menu "Mission Control": số thứ tự `01–05`, chấm "quỹ đạo" dưới mục đang mở, cụm **người đang xem** kiểu livestream (chấm trạng thái nhấp nháy + icon mắt + con số, chữ "đang xem" chỉ dành cho trình đọc màn hình; không hiện đồng hồ), nút **đổi ngôn ngữ VI / EN** cạnh nút nhạc nền, nút đổi giao diện.
- Hero: "Xin chào, tôi là", tên cực lớn kèm dấu chấm cam nảy (cỡ chữ tự co theo độ dài tên, luôn một dòng), chip nghề nghiệp, chip xanh "● n người đang ghé thăm" ngay sau lời chào (hiện ở mọi cỡ màn hình),
  **Orbi bay theo quỹ đạo elip quanh Trái Đất**, vệt cam chạy theo, sao lấp lánh.
  - Trái Đất: WebGL (`src/scripts/earth.ts`), ảnh NASA, nghiêng 23,4°, tự quay, ghim cam ở Hà Nội, quầng khí quyển.
  - Giao diện sáng: **Mặt Trời** góc trên phải (vẽ bằng shader: rìa tối dần, hạt sáng, vết đen, nhật hoa; SVG chỉ là bản dự phòng) chiếu sáng Trái Đất. Giao diện tối: nửa đêm có đèn thành phố, **Mặt Trăng** sáng quay quanh, bị che khi đi ra sau.
  - Hành tinh lưới SVG là bản dự phòng (trước khi ảnh tải xong, hoặc máy không có WebGL).
- Linh vật **Orbi** (vệ tinh tròn đeo máy ảnh): vui (header, hero), ngủ trên Mặt Trăng / sạc pin cạnh Mặt Trời (footer), bối rối và trôi lơ lửng (404).
- Footer: email lớn, menu 3 cột × 2 dòng, "bầu trời của Orbi" (tối: Mặt Trăng thật, ảnh NASA dùng chung với hero; sáng: Mặt Trời vẽ bằng CSS), nút **tên lửa** lên đầu trang. Ba khối căn giữa theo chiều dọc, cách đều vạch trên và vạch dưới; khoảng trống hai bên menu bằng nhau; nhãn "Kết trang" và "Điều hướng" thẳng hàng (subgrid). Dưới 1280px menu xuống dưới email.
- Lớp hạt nhiễu (grain) nhẹ trên toàn trang.

---

## 2. Token: màu, chữ, bố cục

Tất cả token nằm trong `src/styles/global.css`. **Không** viết mã màu trực tiếp trong component.

### Màu

| Biến | Hex | Vai trò |
|---|---|---|
| `--c-paper` | `#F4EEE1` | nền chế độ sáng ("Day Travel") |
| `--c-paper-2` | `#EBE2CF` | nền phụ, footer |
| `--c-ink` | `#1B1B2F` | chữ, bóng đổ nút |
| `--c-signal` | `#FF6A3D` | **`primary`**: nút chính, dấu chấm, vệt quỹ đạo, focus |
| `--c-aurora` / `--c-aurora-deep` | `#3CCFB4` / `#12806F` | trạng thái "Nominal" (`ok`), tấm pin Orbi |
| `--c-sun` | `#FFC94D` | điểm nhấn nhỏ (lửa tên lửa, ống kính, màu bôi đen chữ) |
| `--c-space` / `--c-space-2` | `#0B1026` / `#151C3D` | nền chế độ tối ("Night Sky") |

Ba tầng biến:
1. **Bảng màu** `--c-*`: chỉ sửa ở đây khi muốn đổi màu thương hiệu.
2. **Token shadcn** (`--background`, `--primary`, `--muted-foreground`, `--border`…): trỏ vào bảng màu, component shadcn dùng tầng này.
3. **Tên rút gọn** (`--bg`, `--fg`, `--fg-muted`, `--line`, `--bg-elev`, `--bg-sunken`): trỏ về token shadcn, dùng trong `<style>` của các component tự vẽ.

Chế độ tối bật bằng class `.dark` trên `<html>` (chuẩn shadcn). Không dùng `data-theme`.

### Chữ

| Vai trò | Font | Ghi chú |
|---|---|---|
| Tiêu đề, tên, email lớn | **Archivo Variable** (`--font-display`, `font-heading`) | weight 700–800, `font-stretch` 112–125% |
| Chữ thường, nút, menu, form | **Be Vietnam Pro** (`--font-body`, `font-sans`) | 400/500/600/700, có italic 400 |
| Nhãn telemetry, đồng hồ, số thứ tự | **JetBrains Mono** (`--font-mono`, class `.mono`) | in hoa, giãn chữ 0.08em |

Thang cỡ chữ: `--fs-mono`, `--fs-sm`, `--fs-base`, `--fs-lg`, `--fs-h3`, `--fs-h2`, `--fs-h1` (đều dùng `clamp`, tự co giãn theo màn hình).

### Bố cục

- Đầu trang (`PageHeader`, `ComingSoon`, trang Liên hệ): **căn giữa**, tiêu đề tối đa 24ch (`text-wrap: balance`), mô tả tối đa 68ch. Riêng trang Về tôi căn trái (`align="start"`) vì nền vũ trụ nằm bên phải.
- Khung nội dung: class `.container` (max 1320px, lề `--gutter` = 16–48px).
- Header cố định cao `--header-h` (68px). Section đầu trang cần `padding-top` cộng thêm khoảng này.
- Khoảng cách dọc giữa các section: `--section-y`.
- Hero trang chủ: khối quỹ đạo giới hạn theo chiều cao màn hình (`100svh − header − 240px`), hero cao theo nội dung: chữ và nút luôn nằm trong màn hình đầu, phần kế tiếp ló lên ở mép dưới.
- Lưới thẻ có nhiều phần (nhãn, tiêu đề, thanh đo…) dùng **CSS subgrid** (`grid-template-rows: subgrid`) để các thẻ cùng hàng thẳng hàng dù tiêu đề dài ngắn khác nhau (xem `.subsystem` ở `SkillGrid.astro`).

---

## 3. Chuyển động (phải giữ nguyên)

| Nơi | Chuyển động |
|---|---|
| Hero | Orbi bay theo quỹ đạo (SVG `animateMotion`, 16 giây/vòng), vệt cam chạy theo, sao lấp lánh, dấu chấm sau tên nảy. Trái Đất quay 90 giây/vòng, ghim Hà Nội phát sóng; Mặt Trời bề mặt sôi lăn tăn + nhật hoa toả tia (sáng); Mặt Trăng 36 giây/vòng (tối); đổi giao diện thì ánh sáng chuyển mượt |
| Orbi | chớp mắt, đèn ăng-ten nhấp nháy, tấm pin vẫy, bay bồng bềnh (`float`), trôi (`lost`), chữ zZz (`sleep`) |
| Menu | chấm quỹ đạo phóng to theo spring; chấm trạng thái "ping"; header mờ nền khi cuộn |
| Nút nhạc nền | nốt nhạc ↔ cột sóng cam nhảy theo nhịp khi đang phát; âm lượng tăng dần ~0,8 giây khi bật |
| Menu mobile | mở dạng **vòng tròn** từ nút menu (`.menu-sheet` trong `global.css`), các mục bay vào lần lượt |
| Nút `launch` | nảy lò xo khi rê chuột, bóng đổ dài ra, mũi tên nhích chéo |
| Nút mạng xã hội | nảy lên, nghiêng, đổi màu cam |
| Liên hệ | sóng tín hiệu lan ra quanh Orbi khi rê chuột vào email. Hộp thư: nền cam trượt theo spring giữa "Hỏi ẩn danh" / "Để lại lời nhắn"; gửi xong Orbi bật lên giữa hai vòng sóng |
| Bộ đếm người xem | số mới "nảy" và loé cam; chip ở hero hiện dần khi có số (chỗ chừa sẵn, không xô nội dung) |
| Nút đổi ngôn ngữ | `LanguageSwitch.astro`: viên thuốc VI / EN, nền mực trượt theo spring sang lựa chọn mới (cùng `transition:name` ở hai trang → View Transitions nội suy). Mobile (≤ 860px): một nút tròn bằng nút nhạc, chỉ ghi ngôn ngữ sẽ chuyển sang; < 360px chỉ còn trong menu toàn màn hình |
| Footer | tên lửa phụt lửa khi rê chuột, phóng vút lên khi bấm. **Tối:** Mặt Trăng tự quay, Orbi ngủ đung đưa trên đỉnh, sao lấp lánh, sao băng; rê chuột → Orbi thức dậy nhảy lên. **Sáng:** Mặt Trời có vết đen trôi, nhật hoa xoay, hạt năng lượng bay vào tấm pin Orbi (pin sáng nhịp); rê chuột → Orbi nhào lộn. Đổi giao diện: Mặt Trời lặn, Mặt Trăng mọc, Orbi bay sang |
| Trang chờ | Orbi trong vòng tròn đứt nét quay chậm ở trên, chữ căn giữa bên dưới, chip "Đang lắp ráp" nhấp nháy; nút phụ (vd. Tải CV) truyền qua slot |
| **Màn đếm ngược** (P3) | T-3 → 1, Orbi cưỡi tên lửa cất cánh; chỉ lần đầu mỗi phiên, bấm/gõ phím để bỏ qua, tự ẩn sau 3 giây nếu script lỗi |
| **Bảng lật chữ** (P3) | hero: các nghề trong `site.yaml > roles` lật kiểu bảng giờ bay (ẩn dưới 900px) |
| **Đồng hồ độ cao** (P3) | thanh bên phải: cuộn trang = ALT 0 → 408 km (ẩn dưới 1180px; ẩn ở trang Về tôi vì đã có số đo của nền vũ trụ) |
| **Cuộn mượt** (P3) | Lenis (chỉ chuột/touchpad; tắt khi đang mở menu/lightbox) |
| **Hiện dần khi cuộn** (P3) | phần tử có `data-reveal` (chỉ áp cho khối dưới màn hình đầu) |
| **Quỹ đạo phóng** (P3) | trang Về tôi: `data-trajectory` tự vẽ theo cuộn, `data-stage` bật ra. Trang Vũ trụ: `data-gauge` thanh kỹ năng đầy dần (`SkillGrid.astro`) |
| **Nền vũ trụ** | trang Về tôi: canvas cố định phủ kín màn hình, nằm sau nội dung (`CosmosBackdrop.astro` + `src/scripts/cosmos.ts`, tải động từ `initCosmos()` trong `motion.ts`). Cuộn hết câu chuyện + timeline (`data-cosmos-track`) = camera lùi theo thang đo thật, 6 bậc L0–L5: Trái Đất (ghim Hà Nội, ngày/đêm) → Trái Đất–Mặt Trăng → hành tinh đá → Hệ Mặt Trời (Kuiper, Oort, Voyager 1) → sao lân cận → Dải Ngân Hà ("Bạn ở đây"). Tối: vũ trụ thật; sáng: bản đồ sao in mực trên giấy. Lớp nền mờ sau cột chữ để chữ luôn đọc được; số đo L/FOV/ZOOM ở góc dưới phải. Không có tác vụ > 50ms (dựng Ngân Hà chia nhiều lượt). Giảm chuyển động: nhảy thẳng tới từng bậc, hình đứng yên |
| Thẻ dự án | rê chuột: lưới bản vẽ kỹ thuật, 4 góc ngắm, đèn trạng thái sáng; trang chi tiết có album ảnh (`gallery`) và nút "Tất cả dự án" kiểu `launch-outline` |
| Thẻ sản phẩm đã triển khai | `ProductGrid.astro`: đèn trạng thái xanh nhấp nháy chậm (sản phẩm đang chạy). Rê chuột / focus: thẻ nhấc 4px, 4 góc ngắm vẽ ra, nút mũi tên đổi cam và nhích chéo, **màn hình quan sát chạy** (`ProductScope.astro`): vệ tinh bay qua quét xuống ba lớp dữ liệu (`platform`), tia radar quay + vòng sóng quanh con tàu không phát tín hiệu (`maritime`), thanh so sánh trước/sau trượt qua lại (`land`). Rời chuột thì dừng tại chỗ. Trang chi tiết: màn hình luôn chạy. Giảm chuyển động: đứng yên ở tư thế nghỉ |
| Thẻ chuyến đi | rê chuột: con dấu hộ chiếu đóng "cộp"; trang chi tiết: con dấu đóng một lần khi mở; nút "Tất cả hành trình" là `launch-outline` cỡ `pill`, mũi tên nhích trái khi rê chuột |
| Sắp xếp hành trình | `JourneyGrid.astro`: Gần nhất (mặc định) / Xa nhất / A → Z / Z → A; nền cam trượt theo spring tới nút đang chọn, thẻ trượt sang chỗ mới bằng View Transitions (giảm chuyển động: đổi ngay). Hành trình `ongoing` (Việt Nam) luôn trên cùng, chuyến chưa có ngày xếp cuối. Lựa chọn lưu ở `?sort=` |
| Ảnh polaroid | dán băng keo, xoay nhẹ; rê chuột thì thẳng lại và nhấc lên. Lưới đọc trái → phải: 2 cột (< 480px) → 3 → 4 (≥ 768px) → 5 (≥ 1024px). Trang chủ tối đa 2 dòng đầy |
| Vlog (`/vlogs`, đường dẫn cũ `/videos` chuyển hướng 301) | khung CRT có vạch quét, nhấp nháy khi rê chuột; nút play nảy |
| Dải cờ | "Từ [cờ nhà] đến [các nước đã đến]" (bản tiếng Anh: "From … to …", chữ lấy từ `flagsFrom`/`flagsTo`) (trang Hành trình, khối "Mình đã đến" ở trang chủ). Cờ nhà (`site.yaml > homeCountry`) to hơn, viền cam, quầng vàng phập phồng; rê chuột: cờ nảy lên, nghiêng, viền cam |
| Địa cầu Missions | Trái Đất thật (WebGL, ảnh NASA dùng chung với hero: `src/scripts/globe.ts`), sáng: chiếu chính diện; tối: phía khuất có đèn thành phố. Tự xoay chậm (dừng khi giảm chuyển động), kéo để xoay (chuột: ngang + dọc, cảm ứng: chỉ ngang), rê vào tên chuyến đi → xoay tới đó; đường bay nối các chuyến có ngày theo thời gian; **ghim là cờ tròn** của nước đó, tên nơi chỉ hiện khi rê chuột/đang chọn (điểm gần nhau không chồng chữ); chuyến có trang riêng thì bấm ghim để mở (ẩn khi quay ra sau); rê chuột lên địa cầu thì ngừng quay. **Phóng to** tới ×8 (`MAX_ZOOM` trong `globe.ts`); phóng quá ×1.5 thì tải ảnh nét `day-8k.webp` (1,2 MB, máy tính) hoặc `day-4k.webp` (0,4 MB, điện thoại), hiện dần lên — không tải nếu người xem không phóng to: cuộn chuột trên địa cầu (phóng vào đúng chỗ con trỏ; trang vừa cuộn < 300 ms hoặc đã chạm giới hạn ×1/×6 thì cú cuộn thuộc về trang, không "kẹt"), nút +/−/cả địa cầu, chụm 2 ngón, bấm đúp; khi phóng to bề mặt cắt theo "ống kính" tròn, ngừng tự quay, chạm một ngón xoay mọi hướng. Rê vào một nơi trong danh sách → phóng tới ×3. Ghim gần nhau < 22px gom thành cụm có số "+n", rê hiện tên các nơi, bấm → phóng ×2,5 vào giữa cụm. Danh sách bên cạnh (trang Hành trình) cao tối đa bằng địa cầu, tự cuộn bên trong (`data-lenis-prevent`) |
| Thẻ trò chơi (`/play`) | `GameCard.astro`: bìa "hộp quà giữa vũ trụ"; rê chuột: ruy băng tuột ra, nơ bật lên, Orbi bay khỏi hộp, đèn LIVE nhấp nháy |
| Secret Santa | Bệ quay nền đêm (cả hai giao diện): tên lật kiểu bảng giờ bay, chậm dần ~2,6 giây rồi khoá vào người được tặng (viền cam phát sáng, hai vòng sóng, sao bắn). Vòng quay chỉ dùng tên **mọi người trừ mình**, không phải "tên còn lại" (tránh lộ ai đã bị chọn). Mở lại trang: tên ẩn sẵn (mờ), bấm "Hiện tên". Giảm chuyển động: hiện kết quả ngay |
| Trứng phục sinh | gõ `launch` ở bất kỳ đâu → mưa sao băng |

Quy tắc kỹ thuật:
- Đường cong chuẩn: `--ease-spring` (nảy) và `--ease-out` (mượt). Thời lượng: `--dur-fast`, `--dur`, `--dur-slow`.
- Luôn tôn trọng `prefers-reduced-motion`: đã có reset toàn cục. Animation SMIL phải dừng thủ công bằng `pauseAnimations()` (xem `Hero.astro`).
- Script chạy theo sự kiện `astro:page-load` (vì có View Transitions). Listener gắn vào `window`/`document` phải gỡ khi chuyển trang (dùng `AbortController`, xem `MissionBar.astro`).
- Logic chuyển động toàn trang nằm ở `src/scripts/motion.ts`. **GSAP chỉ được tải động** khi trang có `[data-reveal]`, `[data-trajectory]` hoặc `[data-gauge]`. Không import GSAP tĩnh ở nơi khác.
- Thêm hiệu ứng cuộn mới: gắn thuộc tính `data-*` vào phần tử rồi xử lý trong `motion.ts`, không viết script riêng trong từng component.
- Trái Đất hero (`earth.ts` + ảnh `src/assets/earth/`, ~190KB) **chỉ tải động sau sự kiện `load`**, không tính vào JS tải ngay. Dừng vẽ khi ra khỏi màn hình; giảm chuyển động thì vẽ một khung tĩnh.

---

## 4. Component: shadcn/ui

Cấu hình: `components.json` (style `radix-nova`, base **radix**, icon **lucide**). Component nằm ở `src/components/ui/`.

**Quy trình thêm component:**
```bash
npx shadcn@latest search -q "tên"        # tìm trước khi tự viết
npx shadcn@latest docs <component>        # đọc docs + ví dụ
npx shadcn@latest add <component> -y      # cài
```
Sau khi `add`, đọc lại file vừa thêm.

### Variant riêng của dự án

Phong cách Mission Log được đưa vào component shadcn bằng **variant** (theo đúng cách skill shadcn khuyên), không đè bằng class tuỳ tiện:

| Component | Variant | Dùng cho |
|---|---|---|
| `Button` | `launch` + size `pill` | nút chính: viên thuốc cam, bóng đổ nét mực |
| `Button` | `launch-outline` + size `pill` | nút phụ: viền theo màu chữ, đảo màu khi rê chuột |
| `Button` | `ink` | nút "Liên hệ" trên thanh menu |
| `Button` | `social` + size `icon-lg` | nút icon mạng xã hội |
| `Badge` | `telemetry`, `telemetry-solid` | chip nghề nghiệp ở hero |
| `Badge` | `signal` | chip "Đang lắp ráp" |
| `Badge` | `nominal`, `active`, `queued` | đèn trạng thái (`nominal` dùng ở thẻ kỹ năng trang Vũ trụ) |

Cần kiểu mới thì thêm variant vào `cva` trong `button.tsx` / `badge.tsx`, rồi ghi vào bảng này.

### Chọn component

| Cần | Dùng |
|---|---|
| Nút, link trông như nút | `Button`. Trong file `.astro`: `<a class={cn(buttonVariants({...}))}>`, **bắt buộc bọc `cn()`** để class mặc định không đè variant |
| Chip, nhãn trạng thái | `Badge` |
| Menu mobile, panel bên | `Sheet` (bắt buộc có `SheetTitle`, có thể `sr-only`) |
| Danh sách link có icon (mạng xã hội…) | `Item` + `ItemGroup` (`SocialList.tsx`) |
| Trạng thái trống, lỗi 404 | `Empty` |
| Thông báo, chú thích | `Alert` |
| Đường kẻ phân cách | `Separator` |
| Thẻ dự án | `Card` (`ProjectCard.astro`) |
| Thẻ sản phẩm đã triển khai | `Card` + `ProductScope` (`ProductGrid.astro`): lưới theo container query, ≥ 1040px các thẻ thẳng hàng bằng subgrid. Lề thẻ 24px (`[--card-spacing:--spacing(6)]`) |
| Lưới tính năng, bảng "phần việc của mình" (trang chi tiết dự án) | ô tự vẽ kiểu `.subsystem` (subgrid) và `<dl>` nét đứt như bảng Vai trò / Thời gian, trong `space/[slug].astro` |
| Xem ảnh phóng to, phát video | `Dialog` (`PhotoGallery.tsx`, `VideoGrid.tsx`) |
| Lọc video theo nhóm | `Tabs` (`VideoGrid.tsx`) |
| Sắp xếp danh sách tĩnh (chuyến đi) | nút `aria-pressed` + script thuần (`JourneyGrid.astro`), không hydrate React |
| Form (hộp thư Liên hệ) | `FieldGroup` + `Field` + `Input`/`Textarea` + `Alert`, render tĩnh, script thuần (`MessageForm.astro`); chọn chế độ bằng radio gốc kiểu viên thuốc, không hydrate React |
| Nhập mã ngắn (mã phòng, mã cá nhân) | `InputOTP` qua `CodeInput` (`play/santa/parts.tsx`): tự viết hoa, dán cả link vẫn lấy được mã |
| Xác nhận thao tác khó hoàn tác | `AlertDialog` (nhận tên, gỡ tên, chia lại, xoá phòng) |
| Chọn 1 trong vài phương án có mô tả | `RadioGroup` + "choice card" (`FieldLabel` bọc `Field`), xem chế độ vào phòng ở `CreateForm.tsx` |
| Bật/tắt một luật | `Field orientation="horizontal"` + `Switch` |
| Ô chỉ đọc có nút sao chép | `InputGroup` + `InputGroupButton` (`CopyField`) |
| Bảng tiến độ | `Table` + `Badge` `nominal/active/queued`; tiến độ chung: `Progress` |
| Đang tải | `Skeleton` (khung), `Spinner` trong nút (kèm `disabled`) |

### Luật bắt buộc (từ skill shadcn)

- Ưu tiên variant và token ngữ nghĩa. `className` chủ yếu để bố cục.
- Dùng `flex flex-col gap-*`, **không** dùng `space-y-*` hay `space-x-*`. Dùng `size-10` thay cho `w-10 h-10`.
- Ghép class bằng `cn()`.
- Icon trong nút dùng `data-icon="inline-start|inline-end"`, không thêm class kích thước.
- Không tự đặt `z-index` cho Dialog, Sheet, Popover. Header dùng `z-index: 40` để nằm dưới các lớp phủ (z-50).

### Astro và React

- Component React **không có** `client:*` sẽ render thành HTML tĩnh, không tốn JS. Đây là mặc định.
- Chỉ thêm `client:*` khi cần tương tác, và chọn chỉ thị nhẹ nhất:

  | Island | Chỉ thị | Lý do |
  |---|---|---|
  | `MobileNav` | `client:media="(max-width: 860px)"` | desktop không tải React |
  | `MissionsGlobe`, `PhotoGallery`, `VideoGrid`, `VideoPlayer` | `client:visible` | chỉ tải khi cuộn tới |
  | `ThemeToggle` | **không hydrate** | render tĩnh, click gắn bằng script thuần trong `MissionBar.astro` |
  | `SantaApp` (trò chơi ở `/play/*`) | `client:load` | cả trang là ứng dụng; ngân sách 30 KB chỉ áp cho trang chủ. Linh vật Orbi truyền vào qua slot `orbi` (HTML tĩnh), không viết lại bằng React |
| Bộ đếm người xem (`src/scripts/live.ts`) | không phải island | một WebSocket cho cả phiên (script module), mở sau `load` + lúc rảnh, ~1 KB gzip |
| `LanguageSwitch.astro` | không phải island | link thật tới cùng trang ở ngôn ngữ kia (`hreflang`, `lang`); script trong `MissionBar.astro` ghi nhớ lựa chọn + giữ `?query`/`#hash` |
| `MusicToggle.astro` | không phải island | script thuần; `Audio` sống trong script module nên chuyển trang nhạc vẫn phát. `preload="none"`: không tải byte nhạc nào trước khi bấm. Mặc định tắt (trình duyệt chặn tự phát có tiếng). Danh sách trống = không render nút |

  **Không dùng `client:load`** cho component chỉ cần một sự kiện click: render tĩnh rồi gắn sự kiện bằng `<script>`.
- **Ngân sách JS:** JS tải ngay ở trang chủ (desktop) ≤ 30 KB gzip (hiện khoảng 15 KB). Kiểm tra sau mỗi lần thêm thư viện.
- `asChild` của Radix **không nhận** phần tử viết trong file `.astro`. Muốn `asChild` với `<a>`, viết component bằng `.tsx`.
- Icon React (lucide) đặt trong file `.astro`: muốn style bằng `<style>` scoped thì phải dùng `:global(.ten-class)`.
- Icon thương hiệu (YouTube, Instagram…) render thành chuỗi SVG lúc build bằng `brandIconSvg()` trong `src/lib/site.ts`, để không đẩy cả bộ icon xuống trình duyệt.
- Island React **không import `@/lib/i18n`** (kéo cả yaml + zod xuống trình duyệt): nhận chữ qua `labels`, điền chỗ trống bằng `fmt` từ `@/lib/utils`.
- Khối luôn nền tối ở cả hai giao diện (vd. bệ quay Secret Santa): **đặt lại token trong phạm vi khối** (`--foreground`, `--card`, `--muted-foreground`, `--border`… trong `.santa-pad`), không đè màu component bằng class.
- `npx shadcn add` hỏi ghi đè `button.tsx` (có variant riêng) thì **luôn trả lời không**: `yes n | npx shadcn@latest add <component>`.

---

## 5. Nội dung và câu chữ

- Ngôi thứ nhất "tôi", giọng thân thiện, câu ngắn.
- **Không viết chữ hiển thị trực tiếp trong component.** Mọi nhãn, tiêu đề mục, chữ trên nút nằm ở `src/i18n/ui.yaml` (tiếng Việt) và `src/i18n/ui.en.yaml` (tiếng Anh), đọc qua `const { t } = getI18n(Astro.url)` (`src/lib/i18n.ts`).
  Thêm chữ mới: thêm khoá vào **cả hai** file yaml + schema zod trong `i18n.ts` + trường (có `i18n: true`) trong `public/admin/config.yml` (collection `ui`). Island React nhận chữ qua prop `labels`.

### Song ngữ (tiếng Việt ở gốc, tiếng Anh dưới `/en`)

- **Định tuyến**: mọi trang nằm trong `src/pages/[...locale]/`, `getStaticPaths` trả `localeParams()` (trang chi tiết: ghép thêm `slug`) → mỗi file sinh cả `/about` lẫn `/en/about`. Trang 404 có hai file tĩnh `src/pages/404.astro` và `src/pages/en/404.astro` (cùng dùng `sections/NotFound.astro`; Cloudflare phát `404.html` gần nhất).
- **Trong component**: `const { t, locale, intl, path } = getI18n(Astro.url)`; thông tin chung `getSite(locale)`, kỹ năng `getSkills(locale)`; nội dung `getProjects(locale)`, `getJourneys(locale)`, `getPage(id, locale)`, định dạng `formatRange(…, locale)`. **Link nội bộ luôn bọc `path('/journeys')`** (đường dẫn trong `site.yaml > nav` để không tiền tố). Không dùng `Astro.currentLocale`.
- **Nhận diện ngôn ngữ** (script đầu `<head>` trong `BaseLayout.astro`, chạy trước khi vẽ trang): trang đầu tiên của phiên, nếu người xem đã bấm VI/EN thì theo lựa chọn đó (`localStorage.lang`), không thì theo `navigator.languages` (gặp `vi` hay `en` trước thì dùng, không có cả hai → tiếng Anh); lệch thì `location.replace` sang bản kia. Bỏ qua bot/Lighthouse. Không chuyển hướng phía máy chủ (Worker chỉ chạy cho `/api/*`).
- **SEO**: mỗi trang có `canonical` của chính nó + `<link rel="alternate" hreflang="vi|en|x-default">` (x-default = bản tiếng Anh) + `og:locale:alternate`; sitemap ghi hreflang (`@astrojs/sitemap` `i18n`).
- **Nội dung tiếng Anh**: `index.en.md` / `about.en.md` cạnh bản tiếng Việt, nạp ở collection `projectsEn`, `journeysEn`, `pagesEn` (`content.config.ts`) và **chỉ đè các trường chữ** (tiêu đề, tóm tắt, vai trò, địa điểm, thẻ, alt/chú thích ảnh theo đúng thứ tự album, nhãn link, nội dung). Ngày, toạ độ, ảnh, trạng thái luôn lấy từ bản tiếng Việt. Thiếu file / ô trống → dùng tiếng Việt. Link trong bài tiếng Anh viết `/en/...`. `skills.en.yaml` ghép theo thứ tự, mức độ dùng chung.
- **Dịch**: sát nghĩa, giữ giọng văn (kể cả "hehe", "kkk" → "lol"), thuật ngữ chuẩn ngành (SAR, land subsidence, atmospheric correction, Earth observation…), tên tổ chức theo tên tiếng Anh chính thức (Vietnam National Space Center, Vietnam International Defense Expo), chính tả kiểu Anh (colour, programme) cho khớp định dạng ngày `en-GB`. Tên người giữ dấu tiếng Việt; địa danh Việt Nam bỏ dấu (Nui Coc Lake, Can Tho).

- **Quy ước file** (theo `i18n` của Sveltia CMS: `multiple_files`, bỏ mã ngôn ngữ mặc định khỏi tên file):
  tiếng Việt là file gốc (`index.md`, `about.md`, `site.yaml`, `ui.yaml`), tiếng Anh nằm cạnh với hậu tố `.en` (`index.en.md`, `about.en.md`, `site.en.yaml`, `ui.en.yaml`).
- **Trường cần dịch** (tiêu đề, mô tả, nội dung, alt ảnh, nghề nghiệp, tên menu…) đánh `i18n: true` trong CMS; **trường dùng chung** (ngày, toạ độ, ảnh, link, trạng thái) đánh `i18n: duplicate`.
- Bản dịch thiếu khoá nào thì **tự dùng bản tiếng Việt** (`withFallback` trong `i18n.ts`), nên dịch dở không làm vỡ build.
- Ngày/số định dạng bằng `intl` từ `i18n.ts` (đừng viết cứng `'vi-VN'`); `<html lang>` và `og:locale` lấy từ `LOCALES`.
- Tên riêng, mã kỹ thuật, tên thương hiệu (YouTube, Travel vlogger…) có thể giữ nguyên trong bản tiếng Việt nếu đó là cách gọi quen thuộc.
- Ẩn dụ vũ trụ được phép, miễn không làm khó hiểu: "Về trạm phóng", "Gửi một tín hiệu".
- Nút nói rõ việc sẽ xảy ra: "Xem hành trình", "Kênh YouTube".
- **Không bịa thông tin cá nhân** (trường, công ty, số liệu). Chưa có dữ liệu thật thì giữ `ComingSoon`.

**Nơi sửa nội dung** (cũng sửa được qua giao diện **`/admin`**, tức Sveltia CMS, cấu hình ở `public/admin/config.yml`):

| Nội dung | File |
|---|---|
| Tên, nghề nghiệp, câu giới thiệu, vị trí, menu, mạng xã hội, email, file CV (nút tải ở trang Vũ trụ) | `src/data/site.yaml` (kiểm tra bằng zod trong `src/lib/site.ts`) |
| Chữ cố định trên giao diện (nhãn MSN-xx, tiêu đề mục, nút, bảng tiến độ) | `src/i18n/ui.yaml`, `src/i18n/ui.en.yaml` (zod trong `src/lib/i18n.ts`) |
| Bản tiếng Anh của tên nghề, câu giới thiệu, menu | `src/data/site.en.yaml` (chỉ các trường cần dịch) |
| Dự án kỹ thuật, sự kiện, hội thảo | `src/content/projects/<ten-khong-dau>/index.md` + ảnh cùng thư mục, tên ảnh `<tiền-tố>_NN.webp` (bìa `_00`). `date` bắt buộc, `endDate` tuỳ chọn (dự án `Nominal` không có `endDate` hiện "… – nay"), `gallery` như chuyến đi. Chỉ ghi thông tin đã công khai (báo chí, băng rôn sự kiện); dự án cho đơn vị quốc phòng/nhà nước chưa công bố thì không ghi tên đơn vị |
| Sản phẩm đã triển khai (mục riêng ở trang Vũ trụ, trên lưới dự án) | cùng thư mục `src/content/projects/`, thêm `kind: product`. `visual` (`platform` / `maritime` / `land`) = hình minh hoạ vẽ sẵn khi chưa có ảnh bìa; `capabilities` (tên + mô tả, 3 dòng đầu hiện trên thẻ) và `contributions` (phần việc của tôi) hiện thành lưới và bảng ở trang chi tiết; link đầu tiên trong `links` là nút chính + tên miền trên thẻ. **Chỉ ghi điều trang công khai của sản phẩm đã ghi, không ghi công nghệ bên trong** (ngôn ngữ, framework, hạ tầng); thẻ `tags` là lĩnh vực, không phải công nghệ. Sản phẩm luôn xếp trước dự án nên mang mã PL-01, PL-02… |
| Chuyến đi (kèm toạ độ cho địa cầu, album, video) | `src/content/journeys/<ten-khong-dau>/index.md` + ảnh cùng thư mục. Tối thiểu: `place`, `countryCode` (ISO 2 chữ → cờ tròn `circle-flags` + tên nước tự động qua `Intl.DisplayNames`, `src/lib/flags.ts`), `lat`, `lng` → chỉ là ghim + cờ trên địa cầu. Có `cover` → thêm thẻ, trang riêng, ảnh ở trang Ảnh (`getStories()` trong `content.ts`). Tên ảnh `<địa-danh>_NN.webp`, ảnh bìa `_00`. `ongoing: true` = hành trình chưa kết thúc (Việt Nam): hiện "… – nay" và `T+n ngày` (`formatElapsed`), số ngày tăng theo mỗi lần build lại (6 giờ/lần) |
| Trang Về tôi (câu chuyện, timeline) | `src/content/pages/about.md` |
| Nhạc nền (2–3 bài, phát lần lượt) | `src/data/music.yaml` (zod trong `src/lib/music.ts`), file nhạc ở `public/music/`. CMS: Cài đặt → Nhạc nền |
| Kênh YouTube, video nổi bật, ghim, ẩn, nhóm, bật/tắt Shorts | `src/data/videos.yaml` (Shorts nhận biết qua playlist tự động `UUSH…` của kênh) |
| Màu, font, khoảng cách | `src/styles/global.css` |
| Khoá công khai: token Web Analytics, site key Turnstile | `src/lib/services.ts` (khoá bí mật để ở Cloudflare, xem mục 9) |
| Chữ của hộp thư (form Liên hệ) | nhóm `inbox` trong `src/i18n/ui.yaml`; luật kiểm tra (độ dài, email, số điện thoại) ở `src/lib/message.ts`, dùng chung cho form và Worker |
| Sân chơi `/play` và trò Secret Santa | chữ: nhóm `play`, `santa` trong `ui.yaml`; danh mục trò: `src/lib/play/games.ts`; luật + thuật toán chia cặp: `src/lib/play/santa.ts` (dùng chung form và Worker). Xem mục 10 |

- Schema của nội dung nằm ở `src/content.config.ts`. Thêm trường thì cập nhật cả schema lẫn `public/admin/config.yml`.
- `draft: true` = chỉ hiện khi `npm run dev`.
- Trang chưa có nội dung tự hiện `ComingSoon`; khối trang chủ chưa có dữ liệu thì tự ẩn.
- Ảnh luôn đi qua `astro:assets` (`<Image>` hoặc `toGalleryPhotos()` trong `src/lib/photos.ts`) để tự nén WebP và tạo nhiều kích thước.
- **Ảnh gốc lưu trong repo**, cạnh bài viết (`src/content/<bài>/`), **không** để trong `public/` (ảnh ở `public/` không được Astro nén, phát nguyên file gốc).
  CMS tự đổi ảnh tải lên sang WebP, cạnh dài ≤ 2560px, chất lượng 85, đồng thời xoá EXIF/GPS (`media_libraries` trong `config.yml`), chặn file > 20 MB.
  Chép ảnh thẳng vào thư mục thì chạy `npm run photos` trước khi commit (cùng thông số, tự sửa đường dẫn trong `.md`/`.yaml`; `-- --dry` để xem trước). Lệnh đổi được cả **DNG** (iPhone ProRAW: dùng ảnh đã xử lý full-size nhúng sẵn trong file, không cần bộ đọc RAW; DNG chỉ có ảnh xem trước nhỏ < 1600px thì bỏ qua, báo xuất JPEG) và TIFF. HEIC, RAW riêng của hãng (CR2, NEF, ARW…) phải xuất JPEG trước.
  `prebuild` chạy `photos.mjs --check`: dừng build nếu còn ảnh DNG/TIFF/RAW/HEIC hoặc file trong `public/` > 25 MiB (giới hạn của Cloudflare Workers).
  Không nhúng ảnh từ Google Drive/Photos (không phải CDN, link hay hỏng, Astro không tối ưu được). Video để trên YouTube.
  Khi repo vượt khoảng 1 GB thì chuyển album lớn sang kho ảnh ngoài (Cloudflare R2 hoặc Cloudinary), hỏi chủ dự án trước.
- Video lấy bằng **YouTube Data API v3** lúc build (`src/lib/youtube.ts`, biến môi trường `YOUTUBE_API_KEY`). Không đọc trang YouTube trái phép.

---

## 6. Cấu trúc thư mục

```
src/
├── components/
│   ├── ui/          ← shadcn (CLI quản lý; chỉ sửa bằng cách thêm variant)
│   ├── brand/       ← Orbi (linh vật, SVG thuần)
│   ├── layout/      ← MissionBar, Footer, ThemeToggle, MusicToggle, LanguageSwitch, MobileNav (island)
│   ├── media/       ← island React: MissionsGlobe, PhotoGallery, VideoGrid, VideoPlayer
│   ├── play/        ← GameCard.astro (thẻ ở /play), santa/ (island SantaApp + các màn, api.ts, santa.css)
│   └── sections/    ← Hero, HomeSections, PageHeader, SectionHead, ProjectCard, ProductGrid, ProductScope, JourneyCard,
│                       CosmosBackdrop, FlagStrip, JourneyGrid, SkillGrid, ComingSoon, SocialList, NotFound
├── content/         ← projects/, journeys/, pages/ (Markdown + ảnh)
├── assets/earth/    ← ảnh NASA cho Trái Đất (day, night, moon .webp; day-8k/day-4k chỉ tải khi phóng to địa cầu Hành trình)
├── content.config.ts← schema nội dung
├── data/            ← site.yaml (+ site.en.yaml), videos.yaml, music.yaml, skills.yaml
├── i18n/            ← ui.yaml (vi), ui.en.yaml (en): chữ trên giao diện
├── layouts/BaseLayout.astro  ← SEO, JSON-LD, theme, preloader, altimeter, header/footer
├── lib/             ← site.ts, skills.ts, i18n.ts, content.ts, photos.ts, youtube.ts, utils.ts (cn, cleanPath),
│                       message.ts (luật hộp thư, dùng chung với Worker), services.ts (khoá công khai Cloudflare),
│                       play/ (games.ts danh mục trò, santa.ts luật + chia cặp dùng chung với Worker)
├── pages/           ← [...locale]/ (mỗi file = một URL ở cả vi và /en; [slug].astro = trang chi tiết), 404.astro + en/404.astro
├── scripts/         ← motion.ts (chuyển động toàn trang), earth.ts (Trái Đất WebGL ở hero), globe.ts (địa cầu chuyến đi), cosmos.ts (nền vũ trụ ở Về tôi), live.ts (số người đang xem)
└── styles/global.css
worker/              ← Cloudflare Worker cho /api/*: index.ts (định tuyến), presence.ts (đếm người xem), message.ts + inbox.ts (hộp thư),
                        play/ (index.ts định tuyến trò chơi, http.ts đồ dùng chung, santa.ts Durable Object SantaRoom)
public/admin/        ← Sveltia CMS
.github/workflows/refresh.yml ← build lại mỗi 6 giờ (video mới)
```

---

## 7. Chất lượng tối thiểu (mọi thay đổi)

- **Responsive**: kiểm tra ở 320, 390, 768 và 1440px, không có thanh cuộn ngang (kể cả khi đang mở Dialog / phát video).
  - `DialogContent` chứa ảnh/video phải có `grid-cols-[minmax(0,1fr)]`, nếu không tiêu đề `truncate` sẽ đẩy khung rộng quá màn hình.
  - Animation phóng to (`scale` > 1) gần mép màn hình: dùng `animation-fill-mode: backwards` (không `both`/`forwards`) và đặt `overflow-x: clip` ở khối cha (xem con dấu ở `journeys/[slug].astro`).
- **Hai chế độ sáng/tối** đều đọc được.
- **Hai ngôn ngữ**: chữ tiếng Anh thường dài hơn, kiểm tra cả `/en` (tiêu đề, nút, menu không tràn); thêm chữ mới phải có bản dịch.
- **Bàn phím**: mọi thứ bấm được đều focus được (viền đứt nét màu cam).
- **Ảnh**: dùng `<Image>`/`<Picture>` của Astro, luôn có `alt` (ảnh trang trí: `alt=""`, SVG trang trí: `aria-hidden`).
- **Tương phản**: chữ nhỏ màu cam dùng token `--signal-ink` / `text-signal-ink` (đậm hơn `--primary`) để đạt 4.5:1 trên nền giấy.
- **Hiệu năng**: xem ngân sách JS ở mục 4. Đo bằng PageSpeed Insights trên web thật sau mỗi đợt thay đổi lớn.
- **SEO**: mỗi trang truyền `title` và `description` riêng cho `BaseLayout`. Trang chi tiết truyền thêm `image` (ảnh bìa) và `schema` (JSON-LD `Article` / `CreativeWork`).
- **Đường dẫn**: URL không có `/` cuối (`trailingSlash: 'never'`, `build.format: 'file'`). So sánh đường dẫn trang hiện tại thì dùng `cleanPath()`.
- **Tiếng Việt**: kiểm tra dấu hiển thị đúng ở cả 3 font.

**Trước khi commit:**
```bash
npm run check    # 0 lỗi type
npm run build    # build sạch
```
Rồi chụp màn hình (sáng/tối, desktop/mobile), so với thiết kế ở mục 1 và các chuyển động ở mục 3.

---

## 8. Thêm một trang mới

1. Tạo `src/pages/[...locale]/<ten>.astro` (có `export function getStaticPaths() { return localeParams(); }`) dùng `BaseLayout` với `title` và `description` lấy từ `t`.
2. Mở đầu trang bằng nhãn telemetry `MSN-xx · Tên` (đánh số tiếp theo menu) và tiêu đề `h1`.
3. Ghép từ `sections/`. Khối mới thì tạo trong `sections/`, dựng từ component shadcn và variant ở mục 4.
4. Thêm vào `nav` trong `site.yaml` nếu cần hiện trên menu.
5. Chạy checklist mục 7.

---

## 9. Deploy

- Push lên nhánh `main` (kể cả commit do CMS tạo) → Cloudflare Workers tự build (`npm run build`) và phát thư mục `dist/` (`wrangler.jsonc`, tên worker `portfolio`).
- Biến môi trường `YOUTUBE_API_KEY` phải có ở: Cloudflare (Worker → Settings → **Build** → Variables and secrets; *không phải* mục Variables lúc chạy), GitHub Secrets (cho `refresh.yml`) và file `.env` trên máy.
  Thiếu key thì web thử RSS, nhưng YouTube hay chặn RSS từ máy chủ build → trang Vlog trống, log build có dòng `[youtube] Thiếu biến môi trường YOUTUBE_API_KEY`.
- `refresh.yml` build và deploy lại mỗi 6 giờ (cần secret `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`). Thiếu secret thì workflow tự bỏ qua.
- Node 24 (file `.node-version`). Trên máy dùng `fnm use`.
- Tên miền `longpeoo.io.vn` (DNS ở Cloudflare). `www` chuyển hướng 301 về tên miền chính.

### Worker, bộ đếm người xem, hộp thư

Web vẫn là trang tĩnh. Worker (`worker/`, `main` trong `wrangler.jsonc`) **chỉ chạy cho `/api/*`** (`assets.run_worker_first`), trang tĩnh phát thẳng không tốn lượt chạy.

| Đường dẫn | Việc | Ghi chú |
|---|---|---|
| `/api/live` | WebSocket → Durable Object `Presence` (một bản duy nhất, tên `site`) | Hibernation API: không có ai vào/ra thì object ngủ. Ping 30 giây do Cloudflare tự trả lời. Nhiều tab cùng trình duyệt = 1 người (mã ngẫu nhiên trong `localStorage`, không lưu phía máy chủ). Tab ẩn > 60 giây thì ngắt |
| `/api/play/<trò>/…` | Trò chơi ở `/play` (`worker/play/`). Secret Santa: mỗi phòng một Durable Object `SantaRoom` (SQLite, tên = mã phòng) | Lệnh ghi kiểm tra Origin; mọi lệnh qua `PLAY_LIMIT` (120/60 giây/IP, đủ cho ~30 người chung mạng văn phòng); tạo phòng thêm `PLAY_CREATE` (5/60 giây/IP). Chi tiết ở mục 10 |
| `/api/message` | POST lời nhắn → lưu vào Durable Object `Inbox` (SQLite) + email báo tin | Kiểm tra theo thứ tự: Origin, ≤ 16 KB, ô bẫy `website`, giới hạn 3 tin/60 giây/IP (`MESSAGE_LIMIT`), Turnstile, luật `src/lib/message.ts`. Email có `Reply-To` = email người gửi → bấm Trả lời là trả lời thẳng. **Không lưu IP, user agent, vị trí**; chế độ ẩn danh không bao giờ gửi tên/số điện thoại (ô bị `disabled`, Worker cũng bỏ) |

- Durable Object khai báo bằng `exports` (SQLite) trong `wrangler.jsonc`, không cần tạo tài nguyên trước.
- Xem/xoá lời nhắn đã lưu: Cloudflare → Workers & Pages → Durable Objects → `Inbox` → **Data Studio**, nhập tên `inbox`. Cột `mailed = 0` = email báo tin bị lỗi, cần xem ở đây.
- Xem một phòng Secret Santa: Durable Objects → `SantaRoom` → Data Studio, nhập mã phòng (vd. `K7QM2X`).
- Chạy trên máy: `cp .dev.vars.example .dev.vars`, `npm run build`, rồi `npm run dev:api` (cổng 8787, mô phỏng Durable Object và email: thư lưu thành file trong `.wrangler/tmp/email/`). `npm run dev` tự chuyển `/api` sang cổng này nếu đang bật; không bật thì bộ đếm tự ẩn.
- Sửa `wrangler.jsonc` thì chạy `npm run cf-typegen` để cập nhật kiểu `Env` (`worker/worker-configuration.d.ts`). `npm run check` kiểm tra cả Worker (`tsc -p worker`).

**Cài đặt một lần trên Cloudflare** (thiếu bước nào thì phần đó tự tắt, web không vỡ):
1. **Email Routing** của `longpeoo.io.vn`: bật, thêm và xác minh email nhận thư ở mục Destination addresses. Địa chỉ gửi đi là `MAIL_FROM` (`orbi@longpeoo.io.vn`) trong `wrangler.jsonc`.
2. **Turnstile** → Add widget: hostname `longpeoo.io.vn`, chế độ Managed. Site key dán vào `src/lib/services.ts`; secret key đặt làm secret `TURNSTILE_SECRET`. Chưa đặt secret thì Worker bỏ qua Turnstile (vẫn có giới hạn tần suất + ô bẫy).
3. Worker `portfolio` → Settings → **Variables and Secrets** (biến lúc chạy, *không phải* mục Build), loại **Secret**: `CONTACT_INBOX` (email nhận thư, đã xác minh ở bước 1), `TURNSTILE_SECRET`. Dùng loại Secret để `wrangler deploy` không ghi đè (`keep_vars: true` giữ cả biến thường).
4. **Web Analytics** (thống kê lượt truy cập, không cookie): đã bật cho `longpeoo.io.vn` ở chế độ **Automatic setup** (Cloudflare tự chèn script), nên `ANALYTICS_TOKEN` trong `src/lib/services.ts` để trống. Chỉ điền token khi tắt Automatic setup, kẻo đếm trùng. Xem số liệu tại Cloudflare → Web Analytics → longpeoo.io.vn.

---

## 10. Sân chơi (`/play`) và trò chơi

`/play` (`src/pages/[...locale]/play.astro`) là lưới thẻ trò chơi, **không nằm trong menu 01–05** (thiết kế đã chốt); vào bằng link trực tiếp. Mỗi trò có trang riêng `/play/<slug>`, nhãn `G-xx` (mã giữ nguyên mọi ngôn ngữ).

### Kiến trúc chung (áp cho mọi trò)

| Tầng | Nơi | Ghi chú |
|---|---|---|
| Danh mục trò | `src/lib/play/games.ts` | một dòng = một thẻ ở `/play` (slug, mã, icon, chữ lấy từ nhóm i18n của trò) |
| Luật + kiểu dữ liệu | `src/lib/play/<trò>.ts` | TypeScript thuần, **dùng chung trình duyệt và Worker** (thêm vào `include` của `worker/tsconfig.json`) |
| Giao diện | `src/components/play/<trò>/` | island React, chữ qua `labels`, gọi API qua `api.ts` |
| Máy chủ | `worker/play/<trò>.ts` + một dòng trong `GAMES` ở `worker/play/index.ts` | đồ dùng chung (`reply`, `readJson`, `bearer`, `sha256`, `sealer`…) ở `worker/play/http.ts` |
| Lưu trữ | **mỗi phòng một Durable Object** (SQLite riêng, tên = mã phòng) | không có bảng chung phình to, phòng đông không làm chậm phòng khác, xử lý tuần tự nên không tranh chấp. Trò thời gian thực (bingo, đố vui) dùng WebSocket ngủ đông như `presence.ts` |
| Trình duyệt | `localStorage`: `play:<trò>:<MÃ>`, `play:recent` (phòng gần đây, dùng chung mọi trò) | luôn bọc try/catch; bí mật trong URL đặt sau `#` (không gửi lên máy chủ, đọc xong xoá khỏi thanh địa chỉ) |

Quy tắc máy chủ cho mọi trò:
- Bảng chỉ tạo trong lệnh "tạo phòng"; lệnh khác gặp phòng chưa có thì chỉ đọc (`sqlite_master`) → tra mã sai không tạo dữ liệu rác.
- Kiểm tra-rồi-ghi phải chạy liền một mạch: làm mọi `await` (băm, mã hoá) **trước**, rồi mới đọc + ghi SQL.
- Token / mã bí mật chỉ lưu dạng SHA-256 có muối (mã phòng + mục đích). Thứ cần đọc lại thì mã hoá AES-GCM bằng token của người được phép (`sealer`).
- Tự xoá bằng `alarm` + `deleteAll()`; người tạo xoá được bất cứ lúc nào. Không lưu IP, user agent, email.
- Phản hồi luôn `Cache-Control: no-store`. Mã lỗi chung trong `ApiErrorCode`.
- Cần thống kê chung hoặc "phòng của tôi" trên nhiều máy → thêm **D1** làm chỉ mục (mã, trò, ngày tạo), hỏi chủ dự án trước. Gói miễn phí: 100.000 lượt gọi/ngày, một phòng Secret Santa 30 người ≈ 300 lượt.

**Thêm một trò mới:** (1) chữ: nhóm mới trong cả hai `ui*.yaml` + zod `i18n.ts` + CMS; (2) `src/lib/play/<trò>.ts`; (3) Durable Object + handler trong `worker/play/`, khai báo binding + `exports` trong `wrangler.jsonc`, export class ở `worker/index.ts`, `npm run cf-typegen`; (4) trang `src/pages/[...locale]/play/<slug>.astro` + island; (5) một dòng trong `games.ts`; (6) checklist mục 7 + chạy thử với `npm run dev:api`.

### Secret Santa (`/play/secret-santa`, G-01)

- **Chia cặp một lần lúc tạo phòng** (như DrawNames/Elfster), không bốc tuần tự từ "rổ còn lại" (người cuối có thể kẹt với chính mình). Nút Quay chỉ mở kết quả đã chia; quay lại vẫn ra người cũ. Thuật toán `drawPairs`: kiểm tra ghép cặp hoàn hảo (Hall) → xáo trộn ngẫu nhiên đều → luật quá chặt thì quay lui. Worker dùng ngẫu nhiên mật mã; form chạy cùng hàm để báo "luật chia được" ngay khi gõ.
- Luật: không tự tặng mình (luôn bật), cặp không bốc trúng nhau (hai chiều), tuỳ chọn không tặng chéo. 3–100 người, tên không trùng (so không phân biệt hoa thường).
- **Nhận diện người chơi** (người tạo chọn): *Mã chung*: ai có mã tự chọn tên, mỗi tên một lần. *Link riêng*: mỗi người một mã cá nhân 8 ký tự trong link `?code=…#join=…`, dùng **một lần** (ai mở trộm trước thì chủ link thấy "đã được dùng"); người tạo xem lại link bằng token quản lý (mã hoá AES-GCM). Nhận tên xong: token thiết bị + **mã xem lại** để mở trên máy khác.
- **Không bao giờ lộ ai đã bị chọn**: trang phòng chỉ có "đã nhận tên / đã quay" của người tặng; vòng quay dùng tên mọi người trừ mình. Người tạo phòng cũng không xem được cặp.
- Người tạo: link quản lý `#admin=…` (lưu vào máy rồi xoá khỏi thanh địa chỉ), xem tiến độ, gỡ tên (người mất máy + mất mã), chia lại cặp (chỉ khi chưa ai quay), xoá phòng. Phòng tự xoá 60 ngày sau ngày trao quà (không ghi ngày: 90 ngày sau khi tạo).
- Gợi ý quà: mỗi người ghi một dòng, Santa của họ đọc được khi mở kết quả.
