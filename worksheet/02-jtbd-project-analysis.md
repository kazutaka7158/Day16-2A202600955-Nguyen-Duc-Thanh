---
artifact: 02 — JTBD Project Analysis
bai-tap: Lab 2 — Dùng JTBD để soi lại dự án nhóm
format: Theo nhóm dự án → share trong bàn → chốt hypothesis cuối
time: 25 phút trên lớp
nop-cuoi: Có — đây là file nộp cuối của Lab 2
companion-reference: Strategyn_JTBD_Playbook.pdf (giảng viên gửi kèm)
---

# Lab 2 — JTBD Project Analysis / Dùng JTBD để soi lại dự án nhóm

**Tên dự án / sản phẩm:** AI Trợ Lý Học Ngoại Ngữ Qua Hội Thoại Cho Học Sinh

Quy tắc xuyên suốt: **không rõ job thì đừng bàn feature.**

> **Mô tả sơ bộ:** Học sinh Việt Nam có nền ngữ pháp tốt nhưng thiếu tự tin giao tiếp vì:
> không có môi trường luyện nói thường xuyên ngoài lớp; ngại phát âm sai / mắc lỗi trước người khác;
> không có bạn luyện phù hợp trình độ; nội dung luyện nói chưa gần thực tế; không đo được tiến bộ nghe–nói.
>
> **Tệp user mục tiêu (toàn dự án):** tiểu học 8–11, THCS 12–15, THPT 16–18.

---

## Bước 0 — Khoanh đúng 1 lát cắt của dự án

### Khoanh đúng 1 lát cắt theo 4 điểm

- [x] **1 nhóm người dùng chính:** học sinh **THCS 12–15 tuổi**.
- [x] **1 hoàn cảnh rõ:** tự luyện nói tiếng Anh ở nhà sau giờ học, một mình, không có ai để nói cùng.
- [x] **1 job cốt lõi:** luyện nói cho trôi chảy & tự tin mà không sợ bị đánh giá.
- [x] **1 workflow đủ cụ thể:** từ lúc muốn luyện → tìm cách luyện → thực sự nói → biết mình sai gì → thấy tiến bộ.

### Điền nhanh trước khi làm

- **Dự án của nhóm tôi là:** AI trợ lý hội thoại giúp học sinh luyện kỹ năng nói ngoại ngữ.
- **Lát cắt tôi chọn để phân tích hôm nay là:** học sinh THCS (12–15) luyện nói tiếng Anh ở nhà ngoài giờ lớp.
- **Vì sao tôi chọn lát cắt này:**
  > Đây là nhóm vừa đủ tự lập để tự luyện một mình, vừa chịu rào cản "ngại nói sai trước người khác"
  > mạnh nhất. Nếu giải được job cho nhóm này, mô hình dễ mở rộng lên/xuống các nhóm tuổi khác.
  > (Lát cắt 8–11 và 16–18 tạm để ngoài phạm vi bài này.)

---

## Bước 1 — Project Snapshot

1. **Nhóm tôi đang nghĩ mình đang giải quyết vấn đề gì?**
   > Học sinh giỏi ngữ pháp nhưng không dám/không có chỗ luyện nói, nên kỹ năng giao tiếp không tiến.

2. **Người dùng chính hiện nhóm đang nhắm tới là ai?**
   > Học sinh THCS 12–15 tuổi tự luyện nói tiếng Anh ngoài giờ học.

3. **Hiện tại người dùng đó đang giải quyết vấn đề này bằng cách nào?**
   > Chủ yếu học ngữ pháp/làm bài tập, xem video một chiều, thỉnh thoảng dùng app phát âm — hiếm khi
   > thực sự nói thành câu với ai đó; phần lớn là **né luyện nói**.

---

## Bước 2 — Market Context

1. **Ai đang gặp vấn đề này?**
   > Học sinh THCS Việt Nam — nền ngữ pháp tốt nhờ chương trình học, nhưng output nói yếu.

2. **Vấn đề xuất hiện trong hoàn cảnh nào?**
   > Ngoài giờ lớp, ở nhà, một mình; lúc bị gọi phát biểu; trước kỳ kiểm tra/thi nói; khi gặp người
   > nước ngoài hoặc tình huống cần nói thật.

3. **Hiện tại họ đang dùng giải pháp thay thế nào?**
   > Trung tâm/gia sư, app luyện phát âm (ELSA, Duolingo), xem YouTube/phim, ChatGPT, hoặc không làm gì.

4. **Vì sao đây là thời điểm đáng giải?**
   > LLM + nhận dạng giọng nói đã đủ tốt để tạo bạn hội thoại linh hoạt, phản hồi tức thì, điều chỉnh
   > theo trình độ — thứ trước đây chỉ giáo viên thật làm được, giờ có thể luôn sẵn sàng với chi phí thấp.

### Tóm tắt market context (3-4 dòng)

> Học sinh THCS Việt Nam thừa ngữ pháp nhưng thiếu môi trường nói an toàn và thường xuyên. Rào cản lớn
> nhất không phải kiến thức mà là **tâm lý ngại sai** + **thiếu partner phù hợp trình độ** + **không đo
> được tiến bộ**. Đây là lúc AI hội thoại có thể tạo "không gian luyện nói không phán xét" đúng nhu cầu.

---

## Bước 3 — Job Executor

- **Job executor của dự án này là:** **học sinh THCS 12–15 tuổi** — người trực tiếp mở app và nói.
- **Vì sao tôi tin đây là người trực tiếp "thuê" giải pháp để làm job:**
  > Chính các em là người thực hiện hành vi luyện nói. **Phụ huynh là buyer** (trả tiền) và **giáo viên
  > là influencer** (định hướng) — nhưng không ai trong hai nhóm đó trực tiếp làm job "luyện nói" thay em.

---

## Bước 4 — Core JTBD

### Bản nháp 1

**Core JTBD bản nháp:**
> Dùng AI để luyện nói tiếng Anh mỗi ngày.

### Gạch bỏ từ solution

- Các từ solution tôi đang lỡ nhét vào câu: "Dùng AI", "app".

### Bản chốt

**Core JTBD cuối cùng:**
> Luyện nói tiếng Anh cho trôi chảy và tự tin trong các tình huống giao tiếp đời thường, một cách
> thường xuyên mà không sợ bị đánh giá khi nói sai.

*(Tự kiểm: bỏ tool đi job vẫn còn ✓ — không có tên sản phẩm/AI/app ✓ — mô tả điều user muốn ✓)*

---

## Bước 5 — 3 Job Stories

| # | Trigger / When | Motivation / I want to | Outcome / so I can | Điều story này cho thấy |
|---|---|---|---|---|
| JS1 | Khi học xong bài buổi tối ở nhà và muốn luyện nói nhưng không có ai để nói cùng | có một người "nói chuyện" sẵn sàng ngay, hợp trình độ của em | luyện đều mỗi ngày thay vì bỏ vì không có partner | Thiếu **môi trường + partner** là chặn chính ở bước Execute |
| JS2 | Khi trong lớp cô gọi phát biểu và em sợ nói sai bị bạn cười | luyện trước ở chỗ riêng tư, sai bao nhiêu cũng không ai đánh giá | tự tin mở miệng nói khi đứng trước lớp/người thật | **Tâm lý ngại sai** mới là rào cản, không phải thiếu kiến thức |
| JS3 | Khi sắp có bài kiểm tra/thi nói và em không chắc mình nói có đúng không | được nghe phản hồi ngay mình sai phát âm/ngữ pháp ở đâu và đang tiến bộ tới đâu | biết phải sửa gì và yên tâm bước vào kỳ thi | Cần **feedback tức thì + đo tiến bộ** (Monitor/Conclude) |

*(Tự kiểm: 3 tình huống thật, không trùng, đều cho thấy lúc product đáng xuất hiện ✓)*

---

## Bước 6 — Current Alternatives

| Alternative hiện tại | User đang thuê nó để làm gì? | Nó làm tốt gì? | Nó fail ở đâu? | Switching cost |
|---|---|---|---|---|
| Học thêm / gia sư / trung tâm | Có người thật để nói & sửa | Feedback người thật, có cam kết lịch | Đắt, lịch cố định, vẫn ngại nói sai trước người, ít giờ nói/đầu người | Cao (tiền + lịch) |
| App phát âm (ELSA, Duolingo) | Luyện phát âm/từ vựng | Gamified, đo phát âm từng từ | Ít hội thoại mở, ngữ cảnh chưa thật, không "nói chuyện" được | Thấp |
| ChatGPT / AI voice phổ thông | Hỏi đáp & tập nói linh hoạt | Rất linh hoạt, miễn phí/rẻ | Không đo tiến bộ theo thời gian, chưa điều chỉnh đúng trình độ trẻ, an toàn nội dung cho trẻ chưa rõ | Thấp |
| Xem YouTube / phim | Tăng input nghe | Nội dung phong phú, thật | Một chiều — **không luyện output (nói)** | Thấp |
| Không làm gì (chỉ học ngữ pháp) | Qua bài kiểm tra viết | "Đủ điểm" trên giấy | Kỹ năng nói không tiến chút nào | Rất thấp |

### Kết luận nhanh

**Nếu project của tôi biến mất hôm nay, user nhiều khả năng sẽ quay về:**
> ChatGPT/AI voice phổ thông (nếu cần luyện linh hoạt) hoặc **không làm gì / chỉ học ngữ pháp** —
> tức là quay về đúng tình trạng kỹ năng nói không tiến.

---

## Bước 7 — JTBD Lite Map

| Step | User đang cố làm gì? | Hôm nay họ đang dùng gì? | Friction / pain hiện tại | Mức đau |
|---|---|---|---|---|
| Define | Biết mình cần luyện chủ đề/mục tiêu nói gì | Tự đoán, hoặc theo bài trên lớp | Mơ hồ, không có lộ trình rõ | Med |
| Locate | Tìm partner/tài nguyên hợp trình độ | Trung tâm, app, bạn bè | **Không có bạn luyện phù hợp trình độ** | High |
| Prepare | Chuẩn bị từ vựng/mẫu câu cho tình huống | Sách, video | Nội dung chưa gần thực tế | Med |
| Confirm | Đủ tự tin để bắt đầu mở miệng nói | (tự vượt qua tâm lý) | **Ngại nói sai / sợ bị đánh giá** | High |
| Execute | Thực sự nói thành câu, hội thoại qua lại | Hiếm khi làm được | **Không có môi trường + partner để nói thường xuyên** | High |
| Monitor | Biết ngay mình sai phát âm/ngữ pháp ở đâu | Gần như không có ai sửa real-time | Không feedback tức thì | High |
| Modify | Điều chỉnh sau khi được sửa | Tự sửa lờ mờ | Không biết sửa thế nào cho đúng | Med |
| Conclude | Đo tiến bộ kỹ năng nghe–nói theo thời gian | Cảm tính | **Không đo được tiến bộ** | High |

### Chốt 2 bước đau nhất

**Bước đau nhất #1:** **Execute** — không có môi trường + partner phù hợp để thực sự nói thường xuyên (gắn với Confirm: ngại sai).
**Bước đau nhất #2:** **Monitor (+ Conclude)** — không có feedback tức thì và không đo được tiến bộ.

**Vì sao đây là nơi đáng chú ý nhất:**
> Vì học sinh **đã có kiến thức** (Define/Prepare không phải gốc rễ). Nút thắt thật là không dám nói +
> không có chỗ nói + nói xong không biết đúng sai. Gỡ được Execute và Monitor là gỡ đúng tử huyệt.

---

## Bước 8 — AI Leverage Point

| Step | AI nên giúp bằng cách nào? | Vì sao AI hợp ở đây? | Rủi ro chính nếu dùng AI |
|---|---|---|---|
| Execute (+Confirm) | Làm **bạn hội thoại luôn sẵn sàng**, điều chỉnh theo trình độ, dựng tình huống thực tế, **không phán xét** | LLM tạo hội thoại tự nhiên, thích nghi level, riêng tư → gỡ luôn "thiếu partner" + "ngại sai" | Nội dung chưa an toàn/phù hợp lứa tuổi; em phụ thuộc, mất động lực nếu nhàm |
| Monitor (+Conclude) | **Phản hồi phát âm/ngữ pháp tức thì** và theo dõi tiến bộ nghe–nói theo thời gian | Nhận dạng giọng nói + chấm tự động cho feedback ngay, đo lường được | Đánh giá phát âm giọng người Việt chưa chính xác → sửa sai cho em |

### Kết luận nhanh

**AI leverage point quan trọng nhất của dự án tôi là:**
> Bước **Execute** — biến AI thành "không gian luyện nói an toàn, luôn sẵn sàng, hợp trình độ" để em
> chịu mở miệng và nói thường xuyên. Đây là điều cả người thật (đắt, ngại) lẫn app/video (một chiều)
> đang không làm được.

**Vì sao không phải ở bước khác:**
> Define/Prepare đã được trường lớp lo khá ổn; pain ở đó thấp. Nhét AI vào những bước đó là "có AI cho
> sang" chứ không giải đúng nút thắt.

---

## Bước 9 — Product Hypothesis

> Nếu chúng ta giúp **học sinh THCS 12–15** luyện nói tiếng Anh tốt hơn ở bước **Execute và Monitor**,
> bằng cách cho các em một **bạn hội thoại AI luôn sẵn sàng, điều chỉnh theo trình độ và phản hồi phát
> âm/ngữ pháp tức thì mà không phán xét**, thì các em sẽ chuyển từ **"chỉ học ngữ pháp / xem video một
> chiều / né luyện nói"** sang **luyện nói thường xuyên**, vì lần đầu các em có **môi trường nói an toàn
> và đo được tiến bộ**.

### Tín hiệu sớm nếu hypothesis này đúng

1. Tần suất & thời lượng **nói thực tế (output)** mỗi tuần tăng và duy trì đều, không bỏ sau vài lần.
2. Các em tự báo cáo **bớt ngại nói** + điểm/đánh giá kỹ năng nói cải thiện theo thời gian.

---

## Bước 10 — Assumptions to Validate

| Assumption | Vì sao rủi ro? | Bằng chứng hiện có | Validate tiếp theo bằng cách nào? |
|---|---|---|---|
| A1: Job executor đúng là học sinh tự luyện | Có thể phụ huynh mới là người "đẩy", em không thực sự muốn | Mới là giả định | Phỏng vấn cả học sinh & phụ huynh: ai khởi xướng việc luyện? |
| A2: "Ngại nói sai" đủ đau & đủ thường xuyên | Nếu pain nhẹ, không ai đổi hành vi | Quan sát phổ biến, chưa đo | Khảo sát + quan sát buổi luyện thật |
| A3: Học sinh sẽ thực sự nói với AI **đều đặn** | Rất nhiều app luyện nói chết vì không ai quay lại | Chưa có | Prototype + đo retention 2–4 tuần |
| A4: Feedback phát âm/ngữ pháp của AI đủ chính xác & hữu ích cho người Việt | Sửa sai thì phản tác dụng | Chưa kiểm | Đối chiếu feedback AI với giáo viên thật trên mẫu giọng học sinh |
| A5: Phụ huynh tin & chịu trả tiền; nội dung an toàn cho trẻ | Buyer ≠ executor; trẻ vị thành niên cần an toàn & quyền riêng tư | Chưa có | Phỏng vấn phụ huynh về độ tin + willingness-to-pay |

### Assumption nguy hiểm nhất nếu tôi đang sai

> **A3 — học sinh có thực sự quay lại nói đều đặn không.** Sản phẩm có thể "dùng thử thấy hay" nhưng
> nếu không giữ chân, toàn bộ giá trị "luyện thường xuyên → tiến bộ" sụp đổ.

---

## Bước 11 — Share trong bàn (ghi chú)

> _(Dữ liệu minh hoạ cho bài — khi làm thật bạn ghi đúng những gì bàn phản biện.)_

| Ý phản biện tôi nghe được | Nó chạm vào phần nào? | Tôi sẽ giữ / sửa gì? |
|---|---|---|
| "12–15 là khoảng rộng; lớp 6 và lớp 9 rất khác nhau" | Job executor / lát cắt | Cân nhắc thu hẹp tiếp xuống lớp 6–7 ở vòng validate |
| "ChatGPT cũng nói được, sao em phải đổi?" | Current alternatives | Nhấn mạnh khác biệt: đo tiến bộ + điều chỉnh trình độ + an toàn cho trẻ |
| "Làm sao chắc AI sửa phát âm đúng cho giọng Việt?" | Assumption A4 / rủi ro | Đưa A4 lên ưu tiên validate sớm |

---

## Bước 12 — Chốt version cuối sau thảo luận

### Sau khi nghe phản biện, tôi thay đổi gì?

- [x] Giữ nguyên `job executor` (nhưng ghi chú: có thể thu hẹp dải tuổi khi validate)
- [ ] Sửa `job executor`
- [x] Giữ nguyên `core JTBD`
- [ ] Sửa `core JTBD`
- [x] Giữ nguyên `AI leverage point`
- [ ] Sửa `AI leverage point`
- [x] Giữ nguyên `product hypothesis`
- [ ] Sửa `product hypothesis`

### Vì sao tôi giữ / sửa?

> Phản biện củng cố hướng đi: điểm khác biệt thật so với ChatGPT/app là **đo tiến bộ + điều chỉnh trình
> độ + môi trường an toàn cho trẻ**, đúng với AI leverage point đã chọn. Chỉ điều chỉnh thứ tự ưu tiên
> validate (đẩy A4 lên), không lật luận điểm chính.

### Version cuối cùng tôi nộp

**Job executor:**
> Học sinh THCS 12–15 tuổi tự luyện nói tiếng Anh ngoài giờ học.

**Core JTBD:**
> Luyện nói tiếng Anh cho trôi chảy và tự tin trong các tình huống giao tiếp đời thường, một cách
> thường xuyên mà không sợ bị đánh giá khi nói sai.

**2 bước đau nhất trong workflow:**
> Execute (không có môi trường + partner để nói thường xuyên, gắn với tâm lý ngại sai) và Monitor/Conclude
> (không feedback tức thì, không đo được tiến bộ).

**AI leverage point chính:**
> Bạn hội thoại AI ở bước Execute: luôn sẵn sàng, điều chỉnh theo trình độ, không phán xét — kèm phản
> hồi phát âm/ngữ pháp tức thì và theo dõi tiến bộ.

**Product hypothesis:**
> Cho học sinh THCS một bạn hội thoại AI an toàn, hợp trình độ, phản hồi tức thì → các em chuyển từ né
> luyện nói sang luyện đều, vì lần đầu có môi trường nói an toàn và đo được tiến bộ.

**Assumption cần validate đầu tiên:**
> A3 — học sinh có thực sự quay lại luyện nói đều đặn không (retention).

---

## Checklist trước khi nộp

- [x] Tôi đã khoanh đúng 1 lát cắt cụ thể của dự án.
- [x] Tôi đã phân biệt được `job executor` (học sinh) với buyer (phụ huynh) / influencer (giáo viên).
- [x] `Core JTBD` của tôi không nhét solution vào câu.
- [x] Tôi đã viết đủ 3 `job stories`.
- [x] Tôi đã điền `JTBD lite map` và khoanh ra 2 bước đau nhất.
- [x] Tôi đã chỉ ra `AI leverage point` thay vì nhảy thẳng vào feature list.
- [x] Tôi đã ghi rõ `assumptions to validate`.
- [x] Tôi đã sửa version cuối sau khi share trong bàn.
