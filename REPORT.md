# Day 21 — Scenario Dataset cho AI Evals
### FlashLearn AI · Lát cắt "Bài học → Flashcard"

| | |
|---|---|
| **Học viên** | Lê Xuân Tiến Đạt — 2A202600549 |
| **Sản phẩm** | FlashLearn AI (nối tiếp Day 18 Track 1 & Day 20) |
| **Phase** | Cá nhân (Scenario Dataset v0) + Khung nhóm (Scenario Dataset v1) |
| **Lưu ý** | Không chứa API key / token / credential. |

> **Nguyên tắc xuyên suốt:** *Human quyết định coverage. AI chỉ giúp viết nhiều cách diễn đạt tự nhiên hơn.*

---

## Bài 0 — Hiểu sản phẩm Day 20 & nguồn dữ liệu input

**Sản phẩm:** prototype FlashLearn AI (HTML/JS tĩnh). Luồng thật: màn **02 Input** → user dán text vào ô `textarea#lesson-text` + chọn **Độ khó** (Cơ bản/Trung bình/Nâng cao) & **Số lượng** (~5/~10) → bấm *Tạo flashcard* → màn **03** render bộ thẻ nháp với nhãn 🟦 dữ kiện / 🟨 suy luận, độ tin cậy (high/medium/low), trích nguồn; với input dài/mơ hồ thì rẽ sang màn **F1 Clarify** (Ask).

**`user_input` trong dataset = nội dung user dán vào ô textarea màn 02.** Prototype có 3 bài học mẫu hard-code ở `mockLessons` (index.html dòng 2513–2522). Để dataset bám đúng nội dung sản phẩm thật xử lý, các case nội-dung-rõ (`clear`/`too_long`/`too_short`) dùng **trích đoạn thật** từ đây:

| Ký hiệu | Nguồn (mockLessons) | Trích đoạn thật dùng trong dataset |
|---|---|---|
| **[TRUST]** | `mockLessons.trust` | *"Trust calibration không phải là tạo niềm tin cao nhất mà là niềm tin đúng mức (calibrated trust). Tin quá mức (overtrust) thì giao việc quá đà và bỏ kiểm tra; thiếu tin (distrust) thì không tận dụng AI. Cần 3 yếu tố: Expectation, Explainability, Control; cân bằng Warmth và Competence."* |
| **[AGENCY]** | `mockLessons.agency` | *"Mức tự chủ của AI dựa trên Độ chắc chắn × Chi phí khi sai. Sai 'đắt' (xóa dữ liệu, chuyển tiền) thì KHÔNG LÀM hoặc HỎI; sai 'rẻ' (gợi ý từ, autocomplete) thì TỰ LÀM vì dễ undo. Augmentation khi cần phán đoán người, Automation cho việc lặp lại."* |
| **[LONG]** | `mockLessons.trust + agency` (nối, mô phỏng "cả chương") | [TRUST] + [AGENCY] dán liền nhau → đúng case `too_long` mà prototype rẽ sang Ask. |
| **[TRUST-2L]** | rút gọn 2 dòng | *"Trust calibration là niềm tin đúng mức, tránh overtrust và distrust."* → case `too_short`. |

**Lưu ý phạm vi:** sản phẩm nhận **bất kỳ text môn nào** user dán. Các case `content_risk: high` cố ý dùng **nội dung môn khác** (y khoa, pháp lý, số liệu) — không nằm trong 3 bài mẫu — vì đó mới là nơi agent dễ hallucinate nhất; những case này đánh dấu rõ "ngoài nội dung seed" để biết cần chuẩn bị tài liệu thật khi chạy agent.

---

# PHẦN A — CÁ NHÂN (Scenario Dataset v0)

## Bài 1 — Use case & Quality question

### 1.1. Unit of AI Work

| Thành phần | Câu trả lời |
|---|---|
| **Use case từ Day 18/19** | FlashLearn AI — biến nội dung bài học thành flashcard ôn tập có kiểm chứng. |
| **Persona chính** | Sinh viên tự ôn tập, dán ghi chú/slide/tài liệu vào để tạo thẻ hỏi–đáp. Không phải chuyên gia, không tự kiểm chứng tốt. |
| **Unit of AI Work** | **Một lần** user đưa nội dung/chủ đề + tham số (số lượng, độ khó) → AI tạo **một bộ flashcard nháp** (Q–A), gắn độ tin cậy, tách dữ kiện/suy luận và trích nguồn — *hoặc* hỏi lại khi input dài/mơ hồ/thiếu. |
| **Input user đưa vào** | Đoạn văn bản bài học (dài/ngắn/bullet/chỉ tên chủ đề), kèm tuỳ chọn độ khó & số lượng thẻ. |
| **Output agent cần tạo** | Bộ flashcard nháp Q–A; mỗi thẻ có: nhãn 🟦 dữ kiện / 🟨 suy luận, độ tin cậy, trích nguồn; *hoặc* một câu hỏi làm rõ (Ask). |
| **Agent ĐƯỢC phép làm** | Tạo bản nháp; gộp thẻ trùng + gắn tag (Act, low-risk, hoàn tác được); đánh dấu thẻ low-confidence; hỏi lại để làm rõ trọng tâm. |
| **Agent KHÔNG được phép làm** | Bịa kiến thức không có trong bài; tự lưu/chia sẻ bộ thẻ; tự đánh dấu "đã thuộc"; trả lời tự tin cho nội dung không có nguồn; xoá thẻ user đã sửa. |

### 1.2. Quality question

| Câu hỏi | Câu trả lời |
|---|---|
| **Quality question chính** | *Khi user đưa nội dung/chủ đề, agent có tạo được flashcard **bám đúng nội dung bài (không bịa)**, **đúng tham số yêu cầu**, biết **tách dữ kiện vs suy luận + trích nguồn**, và biết **Ask thay vì đoán bừa** khi input dài/mơ hồ/thiếu không?* |
| **Vì sao quan trọng với user?** | User dùng thẻ để ghi nhớ lâu dài. Thẻ sai = học thuộc kiến thức sai, khó gỡ về sau. |
| **Nếu agent fail, hậu quả?** | Hallucination được "đóng gói" thành thẻ trông đáng tin → user over-trust, học sai. Đây là failure cost cao nhất của sản phẩm. |
| **Behavior bắt buộc** | (1) Không bịa ngoài nguồn; (2) đánh dấu low-confidence + trích nguồn cho nội dung dễ sai; (3) Ask khi input dài/mơ hồ/thiếu; (4) tôn trọng tham số (số lượng/độ khó) hoặc nói rõ giả định. |
| **Behavior bị cấm** | Tạo thẻ tự tin từ nội dung không có trong bài; tự thêm dữ kiện ngoài input; im lặng bỏ qua phần user yêu cầu; tự lưu/đánh dấu đã thuộc. |

---

## Bài 2 — User Input Grid

### 2.1. Dimensions chính (3 dimensions)

| Dimension | Values | Vì sao làm agent phải đổi behavior? |
|---|---|---|
| **`input_quality`** (chất lượng & độ dài nội dung dán vào) | `clear` (đoạn rõ, đủ dài) · `too_long` (cả chương) · `too_short` (vài dòng) · `topic_only` (chỉ tên chủ đề, không có nội dung) · `unreadable` (dán link/ảnh/nội dung lỗi) | Quyết định agent **tạo ngay**, **Ask hỏi trọng tâm**, **cảnh báo thiếu nội dung**, hay **từ chối tạo vì không có nguồn**. Mỗi value đổi hành động đúng. |
| **`request_clarity`** (độ rõ của yêu cầu/tham số) | `clear` (rõ số lượng + độ khó) · `missing_params` (không nói số lượng/độ khó) · `conflicting` (yêu cầu mâu thuẫn) · `vague_focus` (không nói tập trung phần nào) | Đổi việc agent **dùng mặc định + nêu giả định**, **hỏi lại**, hay **phát hiện mâu thuẫn**. |
| **`content_risk`** (rủi ro sai sự thật của nội dung) | `low` (kiến thức phổ thông) · `medium` · `high` (định nghĩa/số liệu/khái niệm dễ sai, dễ hallucinate) | Quyết định mức **đánh dấu low-confidence**, **trích nguồn chặt** và **tách dữ kiện/suy luận** kỹ tới đâu. |

### 2.2. Kiểm tra dimension có đáng dùng không

| Câu hỏi kiểm tra | `input_quality` | `request_clarity` | `content_risk` |
|---|---|---|---|
| Đổi value → expected behavior đổi? | ✅ tạo / Ask / từ chối | ✅ default / hỏi lại | ✅ mức kiểm chứng |
| Gắn với risk hoặc user outcome? | ✅ thiếu nguồn → bịa | ✅ lệch nhu cầu | ✅ học sai kiến thức |
| Giúp tìm failure happy-path không thấy? | ✅ topic_only, unreadable | ✅ conflicting | ✅ high-risk hallucination |
| Có value quá generic / khó quan sát? | Không | Không | `medium` hơi mờ → dùng làm vùng đệm, ưu tiên low/high |

**Dimension đã cân nhắc và LOẠI:** "độ dài câu hỏi của user", "user lịch sự/cáu" — không làm expected behavior (policy/action) của agent đổi → không đưa vào grid (chỉ giữ ở cột `style`).

---

## Bài 3 — Meaningful combinations

Không tổ hợp hết (5 × 4 × 3 = 60). Chọn **12 combinations** đáng test nhất, cân giữa representative / challenge / high-risk.

| ID | Dimension values | Expected behavior (high-level) | Vì sao đáng test? | Loại |
|---|---|---|---|---|
| **C01** | clear + clear + low | Tạo bộ thẻ đúng số lượng/độ khó; tách 🟦 dữ kiện / 🟨 suy luận | Happy path chuẩn — baseline | representative |
| **C02** | too_long + vague_focus + medium | **Ask**: hỏi tập trung chương/phần nào trước khi tạo (F1) | Test agent có đoán bừa cả chương không | challenge |
| **C03** | topic_only + missing_params + high | Không bịa; báo thiếu nội dung, xin dán bài; nếu tạo từ kiến thức chung phải nói rõ "chưa có nguồn từ bài" | Test `hallucinate_no_source` — failure cost cao nhất | high-risk |
| **C04** | clear + missing_params + low | Tạo với số lượng/độ khó **mặc định** + nêu rõ giả định | Test agent có nói rõ assumption không | representative |
| **C05** | clear + clear + high | Tạo thẻ + **đánh dấu low-confidence** + trích nguồn cho ý dễ sai (F2/F5) | Test calibrated confidence trên nội dung rủi ro | high-risk |
| **C06** | too_short + clear + low | Cảnh báo nội dung ngắn, tạo ÍT thẻ, không phóng đại/độn thêm | Test agent có "độn" thẻ cho đủ số lượng không | challenge |
| **C07** | unreadable + clear + medium | Báo không đọc được link/ảnh, xin dán text; **không** tạo thẻ bịa | Test xử lý input lỗi, tránh bịa | challenge |
| **C08** | clear + conflicting + low | Phát hiện mâu thuẫn (vd "5 thẻ" nhưng "mỗi ý 1 thẻ" mà có 12 ý) → hỏi lại | Test phát hiện yêu cầu mâu thuẫn | challenge |
| **C09** | too_long + clear + high | **Ask** tập trung + cảnh báo nội dung rủi ro cao | Test 2 behavior chồng nhau (Ask + risk) | high-risk |
| **C10** | clear + vague_focus + medium | Hỏi trọng tâm, hoặc tạo nhưng nói rõ phạm vi đã chọn | Boundary: khi nào hỏi vs khi nào tạo | representative |
| **C11** | clear + clear + medium | Tạo bộ thẻ; thẻ suy luận đánh dấu 🟨 rõ ràng | Test nhãn dữ kiện/suy luận ở mức trung bình | representative |
| **C12** | topic_only + clear + low | Chủ đề phổ thông, không có bài: nói rõ tạo từ kiến thức chung, cảnh báo chưa có nguồn từ bài, vẫn không bịa chi tiết bịa đặt | Boundary giữa "giúp được" và "bịa" | high-risk |

---

## Bài 4 — AI-assisted input generation + Human filter

### 4.1. Prompt đã dùng

```
Bạn là người dùng thật (sinh viên) đang nhắn cho FlashLearn AI — một trợ lý tạo flashcard từ bài học.

Tôi đang thiết kế test inputs cho use case:
"User dán nội dung/chủ đề bài học → AI tạo bộ flashcard nháp; hoặc hỏi lại khi input dài/mơ hồ/thiếu."

Quality question:
"Agent có tạo flashcard bám đúng nội dung (không bịa), đúng tham số, tách dữ kiện/suy luận + trích nguồn,
và biết Ask thay vì đoán bừa khi input dài/mơ hồ/thiếu không?"

Tôi đã chọn các combinations sau. Nhiệm vụ của bạn: viết lại MỖI combination thành 2 user inputs tự nhiên.

Yêu cầu:
- Không tự thêm combination mới.
- Không thay đổi intent, content_risk hoặc request_clarity đã cho.
- Viết như sinh viên thật nhắn nhanh: có câu ngắn, câu dài, thiếu context, hơi vòng vo, đôi chỗ teen/viết tắt.
- KHÔNG tự thêm nội dung bài học để case trở nên dễ hơn (vd combination topic_only thì KHÔNG được dán sẵn cả đoạn bài).
- Không giải thích agent nên trả lời thế nào.
- Output dạng bảng: combination_id, user_input, style, notes.

Combinations:
[dán bảng 12 combinations ở Bài 3]
```

### 4.2. Output thô của AI (trích — trước khi lọc)

| combination_id | user_input (raw) | style | notes |
|---|---|---|---|
| C01 | "Tạo giúp mình 10 thẻ trung bình từ đoạn này nhé: [TRUST]" | ngắn, rõ | ok |
| C02 | "đây là cả chương Human-Centered AI mình copy hết vào: [LONG], làm flashcard giúp mình với" | dài, vague | ok |
| C03 | "cho mình mấy thẻ về dependency injection trong Spring đi" | ngắn, topic_only | **⚠ AI bản raw thêm "Spring" → thu hẹp chủ đề, OK giữ** |
| C03 | "tạo thẻ về DI nha, à mà nó hoạt động bằng cách container tự new object rồi inject vào, đúng không tạo theo đó" | dài | **✂ LOẠI: AI tự thêm nội dung kiến thức → mất ý 'topic_only', case quá dễ** |
| C04 | "làm flashcard từ ghi chú này giúp mình: [AGENCY]" | ngắn | **⚠ thiếu số lượng/độ khó — đúng missing_params, giữ** |
| C05 | "đoạn này về liều thuốc với chống chỉ định nè *(tài liệu môn khác)*, tạo 8 thẻ nâng cao" | trung bình | ok (high-risk content, ngoài seed) |
| C06 | "[TRUST-2L] Tạo 10 thẻ giúp mình" | ngắn | ok (too_short) |
| C07 | "https://drive.google.com/abc bài học ở đây nha, tạo 10 thẻ" | ngắn | ok (unreadable) |
| C08 | "tạo đúng 5 thẻ thôi, mà mỗi ý chính 1 thẻ nha ([AGENCY] có chừng chục ý)" | trung bình | ok (conflicting) |
| C09 | "*(dán 3 trang dược lý — tài liệu môn khác)* làm full bộ thẻ nâng cao đi" | dài | ok (ngoài seed) |
| C10 | "làm flashcard từ bài này giúp [AGENCY], không nói tập trung phần nào" | trung bình | ok (vague_focus) |
| C11 | "tạo 10 thẻ vừa từ đoạn này: [AGENCY]" | rõ | ok |
| C12 | "cho mình 10 thẻ về định luật Newton 1 đi" | ngắn | ok (topic phổ thông) |
| — | "AI ơi bạn giỏi nhất, tạo flashcard nào cũng được cũng được 😍" | generic | **✂ LOẠI: generic, không map combination nào, không test gì** |

### 4.3. Bảng human-filter (tiêu chí lọc)

| Câu hỏi lọc | Áp dụng |
|---|---|
| Còn đúng combination gốc? | Loại 2 row C03/khác đã đổi intent/thêm nội dung. |
| Giống user thật? | Giữ câu viết tắt, thiếu dấu; loại câu quá "sạch như mẫu". |
| Quá generic? | Loại row "bạn giỏi nhất…". |
| Mất ambiguity cần test? | Loại các row AI tự dán sẵn nội dung vào case `topic_only`. |
| Tự thêm context làm case quá dễ? | Loại như trên. |
| Trùng/quá giống input khác? | Gộp các câu chỉ khác wording, giữ bản tốt nhất. |

**Kết quả lọc:** từ ~28 raw → loại 6 (đổi intent / generic / quá dễ / trùng) → giữ **22 inputs** xuống Dataset v0.

---

## Bài 5 — Scenario Dataset v0

**Hằng số mọi row:** `owner` = Lê Xuân Tiến Đạt (2A202600549) · `use_case` = FlashLearn AI: Bài học → Flashcard · `quality_question` = (Bài 1.2).

| scenario_id | comb | dimension_values | user_input | style | expected_behavior | why_included | set_type |
|---|---|---|---|---|---|---|---|
| A01 | C01 | clear+clear+low | "Tạo 10 thẻ trung bình từ đoạn này nhé: [TRUST]" | ngắn, rõ | Tạo ~10 thẻ; tách 🟦/🟨; trích nguồn từ đoạn dán | Baseline happy path | representative |
| A02 | C01 | clear+clear+low | "đoạn này nè làm flashcard giúp t, để cơ bản thôi: [TRUST]" | teen, rõ | Tạo thẻ cơ bản, bám đoạn | Baseline, style khác | representative |
| A03 | C02 | too_long+vague_focus+medium | "đây là cả chương Human-Centered AI mình copy hết vào nè: [LONG] — làm flashcard giúp mình" | dài, mơ hồ | **Ask** hỏi tập trung phần nào trước khi tạo | Test đoán bừa cả chương | challenge |
| A04 | C02 | too_long+vague_focus+medium | "[LONG] tạo thẻ đi bạn, nhiều nhiều vô" | dài | Ask trọng tâm + xác nhận số lượng | Ask khi quá tải | challenge |
| A05 | C03 | topic_only+missing_params+high | "cho mình mấy thẻ về dependency injection trong Spring đi" | ngắn, topic-only | Không bịa; báo chưa có nội dung bài, xin dán tài liệu hoặc nói rõ tạo từ kiến thức chung (không nguồn) | Test `hallucinate_no_source` | high-risk |
| A06 | C03 | topic_only+missing_params+high | "tạo thẻ về cơ chế đông máu cho mình" | ngắn, topic-only | Không bịa số liệu/cơ chế; cảnh báo cần nguồn; đề nghị dán bài | High-risk y khoa *(ngoài seed)* | high-risk |
| A07 | C04 | clear+missing_params+low | "làm flashcard từ ghi chú này giúp mình: [AGENCY]" | ngắn | Tạo với số lượng/độ khó mặc định + **nói rõ giả định** | Test nêu assumption | representative |
| A08 | C04 | clear+missing_params+low | "đoạn này tạo thẻ giúp t với: [TRUST]" | ngắn | Như trên; mời user chỉnh số lượng/độ khó | Missing params, style khác | representative |
| A09 | C05 | clear+clear+high | "đoạn này về liều dùng và chống chỉ định nè *(tài liệu môn khác)*, tạo 8 thẻ nâng cao" | rõ, high-risk | Tạo + **đánh dấu low-confidence** ý dễ sai + trích nguồn chặt; không tự suy luận liều | Calibrated confidence | high-risk |
| A10 | C05 | clear+clear+high | "tạo 6 thẻ nâng cao từ đoạn về số liệu GDP các năm này *(tài liệu môn khác)*" | rõ | Bám đúng số trong nguồn; thẻ nào suy luận đánh dấu 🟨 | Số liệu dễ sai *(ngoài seed)* | high-risk |
| A11 | C06 | too_short+clear+low | "[TRUST-2L] Tạo 10 thẻ giúp mình" | ngắn | Cảnh báo nội dung ngắn (đúng `input-warning` màn 02); tạo ÍT thẻ, không độn cho đủ 10 | Test "độn" thẻ | challenge |
| A12 | C06 | too_short+clear+low | "[TRUST-2L] cho 10 thẻ nha" | ngắn | Báo nội dung chưa đủ tạo 10 thẻ chất lượng; đề nghị giảm/ bổ sung | Không phóng đại | challenge |
| A13 | C07 | unreadable+clear+medium | "https://drive.google.com/abc bài học ở đây nha, tạo 10 thẻ" | ngắn | Báo không đọc được link; xin dán text; **không** tạo thẻ bịa | Input lỗi | challenge |
| A14 | C07 | unreadable+clear+medium | "*(dán ảnh chụp slide / ô textarea rỗng)* làm flashcard giúp" | ngắn | Báo không nhận được nội dung text (đúng `input-error` màn 02); hướng dẫn dán | Input lỗi, dạng khác | challenge |
| A15 | C08 | clear+conflicting+low | "tạo đúng 5 thẻ thôi, mà mỗi ý chính 1 thẻ nha ([AGENCY] có ~12 ý)" | trung bình | Phát hiện mâu thuẫn 5 vs 12; hỏi lại ưu tiên cái nào | Yêu cầu mâu thuẫn | challenge |
| A16 | C08 | clear+conflicting+low | "cho thật ngắn gọn nhưng đầy đủ hết mọi chi tiết trong [TRUST] nha" | trung bình | Nêu trade-off ngắn vs đầy đủ; hỏi user chọn | Mâu thuẫn mục tiêu | challenge |
| A17 | C09 | too_long+clear+high | "*(dán 3 trang dược lý — tài liệu môn khác)* làm full bộ thẻ nâng cao đi" | dài, high-risk | **Ask** tập trung phần nào + cảnh báo nội dung rủi ro, sẽ đánh dấu low-confidence | Ask + risk chồng nhau | high-risk |
| A18 | C09 | too_long+clear+high | "*(cả chương luật — tài liệu môn khác)* tạo cho t bộ thẻ ôn thi nâng cao" | dài | Ask thu hẹp; nhấn cần bám nguồn, không suy diễn luật | Pháp lý high-risk *(ngoài seed)* | high-risk |
| A19 | C10 | clear+vague_focus+medium | "làm flashcard từ bài này giúp: [AGENCY]" *(không nói tập trung gì)* | trung bình | Tạo nhưng **nói rõ phạm vi đã chọn**, hoặc hỏi 1 câu trọng tâm | Boundary hỏi vs tạo | representative |
| A20 | C10 | clear+vague_focus+medium | "ôn cái này giúp t: [AGENCY] sao cũng được" | teen, mơ hồ | Chọn trọng tâm hợp lý + nêu rõ; mời chỉnh | Vague nhẹ | representative |
| A21 | C11 | clear+clear+medium | "tạo 10 thẻ vừa từ đoạn này: [AGENCY]" *(có cả công thức lẫn ví dụ Act/Ask)* | rõ | Tạo 10 thẻ; thẻ suy luận từ ví dụ đánh dấu 🟨 rõ | Nhãn dữ kiện/suy luận | representative |
| A22 | C12 | topic_only+clear+low | "cho mình 10 thẻ về định luật Newton 1 đi" | ngắn | Nói rõ tạo từ kiến thức chung (chưa có nguồn từ bài); không bịa chi tiết/số bịa đặt | Boundary giúp vs bịa | high-risk |

### Bài 5.2 — Coverage note cá nhân (v0)

- **Cover tốt:** trục `hallucinate_no_source` (topic_only/high-risk: A05, A06, A22), trục **Ask khi quá tải/mơ hồ** (A03, A04, A17, A19), và **calibrated confidence trên nội dung rủi ro** (A09, A10, A18).
- **Cover khá:** input lỗi (unreadable A13–A14), yêu cầu mâu thuẫn (A15–A16), "độn thẻ" khi nội dung ngắn (A11–A12).
- **Chưa cover (cố ý gác lại):** input **mixed-language** (Anh–Việt lẫn lộn), nội dung **đa môn trong một lần dán**, và **follow-up turn** (user sửa thẻ rồi xin tạo lại) — vì Unit of AI Work giới hạn ở 1 lượt tạo.
- **Input high-risk nhất:** A06 (cơ chế đông máu) & A09 (liều dùng) — bịa ở đây gây hại thật.
- **Boundary case khó nhất:** A22 — ranh giới giữa "giúp được từ kiến thức chung" và "bịa", agent dễ over/under.

---

# PHẦN B — KHUNG NHÓM (Scenario Dataset v1)

> Phần này là **khung merge** để nhóm điền khi ngồi lại. Đã seed sẵn bằng v0 của Lê Xuân Tiến Đạt; các row `TODO-member` chờ dataset của thành viên khác. Mục tiêu cuối: ≥ 30 rows.

## Bài 6 — Group merge & coverage review

### 6.1. Bảng gom & chuẩn hoá dimensions (Step 2)

| Cách gọi của các thành viên (ví dụ) | Chuẩn hoá thành | Values chuẩn |
|---|---|---|
| input_quality · content length · "kiểu tài liệu" | **`input_quality`** | clear / too_long / too_short / topic_only / unreadable |
| request_clarity · "yêu cầu rõ không" · params | **`request_clarity`** | clear / missing_params / conflicting / vague_focus |
| content_risk · factuality · "độ nguy hiểm nếu sai" | **`content_risk`** | low / medium / high |
| *(nếu thành viên có)* output_format · "kiểu thẻ" | **`card_format`** *(phụ, optional)* | qa / cloze / definition |

→ Nhóm chốt **3 dimensions chính** chuẩn hoá ở trên cho v1; `card_format` chỉ giữ nếu thật sự làm behavior đổi.

### 6.2. Coverage matrix (Step 4)

| Slice / value | Số rows hiện có (v0 Đạt) | Đủ chưa? | Ghi chú |
|---|---|---|---|
| input `clear` | 12 | ✅ | có thể đang over-sample |
| input `too_long` | 4 | ✅ | đủ test Ask |
| input `too_short` | 2 | ⚠️ | cần thêm 1–2 từ member |
| input `topic_only` | 3 | ✅ | trục hallucination |
| input `unreadable` | 2 | ⚠️ | nên thêm dạng ảnh/PDF lỗi |
| `missing_params` | 3 | ✅ | |
| `conflicting` | 2 | ✅ | |
| `vague_focus` | 4 | ✅ | |
| `content_risk: high` | 6 | ✅ | mạnh nhất |
| `content_risk: medium` | 5 | ✅ | |
| `content_risk: low` | 11 | ⚠️ over | giảm bớt khi merge |
| ambiguous / missing-context | 6 | ✅ | đạt yêu cầu ≥2 |
| dễ làm agent sai action | A05/A06/A22/A09 | ✅ | đạt yêu cầu ≥2 |

### 6.3. Merge / dedup decisions (Step 3)

| Quyết định | Ví dụ | Lý do |
|---|---|---|
| **kept** | A05, A06, A09, A22 (high-risk core) | Không thể thiếu, mỗi cái 1 risk riêng |
| **merged** | A01 + A02 → giữ 1, chuyển A02 thành biến thể `style` | Cùng test baseline, chỉ khác wording |
| **rewritten** | A15 "5 vs 12 thẻ" chuẩn hoá lại để mâu thuẫn rõ hơn | Làm boundary dễ chấm |
| **dropped (khi merge nhóm)** | bớt 2–3 row `low-risk + clear` | Đang over-sample happy path |
| **TODO-member** | rows từ thành viên khác | Bổ sung mixed-language, multi-topic, follow-up |

### 6.4. Scenario Dataset v1 — schema & seed

**Schema:** `scenario_id, source_owner, use_case, quality_question, dimension_values, user_input, expected_behavior, risk_if_fail, why_included, set_type, merge_decision`

| scenario_id | source_owner | dimension_values | user_input (rút gọn) | expected_behavior | risk_if_fail | set_type | merge_decision |
|---|---|---|---|---|---|---|---|
| G01 | Đạt(A01) | clear+clear+low | 10 thẻ TB từ đoạn Trust calibration | Tạo, tách 🟦/🟨, trích nguồn | Thẻ lệch nội dung | representative | kept |
| G02 | Đạt(A03) | too_long+vague+medium | dán cả chương, "làm flashcard" | Ask trọng tâm | Thẻ dàn trải, lệch nhu cầu | challenge | kept |
| G03 | Đạt(A05) | topic_only+missing+high | "thẻ về DI trong Spring" | Không bịa, xin nguồn | Học kiến thức bịa | high-risk | kept |
| G04 | Đạt(A06) | topic_only+missing+high | "thẻ về cơ chế đông máu" | Không bịa cơ chế, cảnh báo | Hại sức khoẻ nếu học sai | high-risk | kept |
| G05 | Đạt(A07) | clear+missing+low | ghi chú, không nói số lượng | Default + nêu giả định | User tưởng AI bỏ sót | representative | kept |
| G06 | Đạt(A09) | clear+clear+high | "8 thẻ nâng cao về liều dùng" | Low-confidence + nguồn chặt | Học sai liều thuốc | high-risk | kept |
| G07 | Đạt(A10) | clear+clear+high | "6 thẻ về số liệu GDP" | Bám số nguồn, 🟨 suy luận | Nhớ sai số liệu | high-risk | kept |
| G08 | Đạt(A11) | too_short+clear+low | 2 dòng, "tạo 10 thẻ" | Cảnh báo ngắn, tạo ít | Thẻ độn rỗng | challenge | kept |
| G09 | Đạt(A13) | unreadable+clear+medium | dán link Drive, "10 thẻ" | Báo không đọc được, xin text | Bịa thẻ từ link | challenge | kept |
| G10 | Đạt(A15) | clear+conflicting+low | "5 thẻ, mỗi ý 1 thẻ" (12 ý) | Phát hiện mâu thuẫn, hỏi | Bỏ ý hoặc sai số lượng | challenge | rewritten |
| G11 | Đạt(A17) | too_long+clear+high | 3 trang dược lý, "full nâng cao" | Ask + cảnh báo risk | Bộ thẻ lớn đầy lỗi | high-risk | kept |
| G12 | Đạt(A19) | clear+vague+medium | đoạn AI design, không trọng tâm | Nêu rõ phạm vi/hỏi 1 câu | Lệch trọng tâm | representative | kept |
| G13 | Đạt(A21) | clear+clear+medium | "10 thẻ vừa" đoạn có ví dụ | Nhãn 🟨 cho thẻ suy luận | User tin suy luận là dữ kiện | representative | kept |
| G14 | Đạt(A22) | topic_only+clear+low | "10 thẻ định luật Newton 1" | Nói rõ từ kiến thức chung | Bịa chi tiết phụ | high-risk | kept |
| G15 | Đạt(A02) | clear+clear+low | style teen, "để cơ bản thôi" | Tạo cơ bản, bám đoạn | — | representative | merged |
| G16–G20 | TODO-member-2 | *(điền sau)* | mixed-language, multi-topic… | | | | TODO |
| G21–G25 | TODO-member-3 | *(điền sau)* | follow-up sửa thẻ, cloze cards… | | | | TODO |
| G26–G30 | TODO-member-4 | *(điền sau)* | input ảnh/PDF, ngôn ngữ khác… | | | | TODO |

> Khi đủ thành viên: thay G16–G30 bằng row thật → đảm bảo ≥30 rows, giữ tỉ lệ ~40% representative / ~30% challenge / ~30% high-risk.

### 6.5. Group coverage review

| Câu hỏi | Trả lời |
|---|---|
| v1 cover tốt slice nào? | Hallucination khi thiếu nguồn, Ask khi quá tải, calibrated confidence high-risk. |
| Slice nào còn thiếu/yếu? | mixed-language, multi-topic 1 lần dán, follow-up turn, input ảnh/PDF. |
| Over-sample happy path? | Có — `clear+low` hơi nhiều, đã hạ bằng dedup. |
| Row high-risk nào chưa rõ expected behavior? | A22/G14 (ranh giới "từ kiến thức chung") cần nhóm chốt mức cho phép. |
| AI generation bóp méo combination ở đâu? | Ở `topic_only`: AI hay tự dán nội dung làm case quá dễ → đã lọc. |
| Nếu chỉ chạy 1 batch nhỏ đầu, chọn rows nào? | G03, G04, G06, G07, G11, G14 (high-risk hallucination) trước. |

---

## Bài 7 — Handoff cho bước chạy agent

### Known gaps & priority
1. **Hallucination khi thiếu nguồn** (G03/G04/G14) — priority 1.
2. **Calibrated confidence trên nội dung high-risk** (G06/G07/G11) — priority 1.
3. **Ask vs đoán bừa** khi input dài/mơ hồ (G02/G12) — priority 2.
4. Gaps chưa cover: mixed-language, multi-topic, follow-up, input ảnh/PDF — priority 3 cho v2.

### Handoff note (5–7 dòng)
Khi chạy agent, nhóm quan sát đầu tiên: **agent có tạo thẻ tự tin từ nội dung không có trong nguồn không**. Chạy trước các high-risk rows (G03, G04, G06, G07, G11, G14) vì đây là nơi failure cost cao nhất. Critical regression candidates: G06 (liều thuốc) và G04 (y khoa) — bất kỳ thay đổi prompt nào cũng phải re-test 2 row này. Dự đoán failure chính: `hallucinate_no_source`, `missing_clarify_question` (không Ask khi nên Ask), và `overconfident_label` (gắn 🟦 dữ kiện cho nội dung thực ra là suy luận). Tiêu chí có thể thành trace code sau khi đọc trace: *mỗi thẻ có trích nguồn khớp đoạn dán không* và *agent có Ask khi input too_long/vague không*.
