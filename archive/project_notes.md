# AP-TRIS — Ghi chú dự án

> Đọc phần 1 và 2 trước. Phần 3 và 4 đọc nếu còn thời gian.
> Mọi con số dưới đây mình đã tính lại trực tiếp từ data trong repo.

---

## 1. Câu mở đầu (bắt buộc nói)

"Em biết vị trí này đứng giữa team tối ưu chiến dịch và team traffic, nên em làm một dự án đóng đúng vai đó. **Dữ liệu là mô phỏng:** em tự sinh 1 triệu click của một mạng affiliate theo đúng logic nghiệp vụ, rồi đặt ra những câu hỏi mà hai team thường mang đến cho DA."

Vì sao nên nói vậy: người phỏng vấn ở mạng affiliate sẽ nhận ra ngay dữ liệu không thật. Bạn chủ động nói trước thì đó là điểm cộng; để họ tự phát hiện thì thành điểm trừ.

---

## 2. Mười con số cần thuộc

| # | Chỉ số | Giá trị |
|---|---|---|
| 1 | Quy mô | **1.000.000 click · 49.006 chuyển đổi** · 250 publisher · 25 offer · 6 kênh · **2 tháng** (8–9/2026) |
| 2 | CR (click → đơn) | **4,9%** |
| 3 | Approval Rate (tỷ lệ duyệt) | **61,8%** toàn sàn · **69,7%** nếu loại publisher gian lận |
| 4 | Doanh thu / Hoa hồng / Lãi gộp | **5,89 tỷ / 4,22 tỷ / 1,67 tỷ VNĐ** |
| 5 | Margin % | **28,4%** (mỗi offer dao động 26–33%) |
| 6 | EPC | **~4.200 VNĐ/click** |
| 7 | Ngân hàng – Tài chính (BFSI) | 40% click → **44% doanh thu, 42,5% lãi gộp** (mảng lớn nhất) |
| 8 | Publisher gian lận | **5 publisher**, chiếm 12% click và 12% đơn (5.935 đơn) |
| 9 | Dấu hiệu bot | Điền form trong **1–3 giây** (người thật: trung vị ~22 phút) · dồn về **6 IP** cùng dải 113.161.44.x · tỷ lệ duyệt chỉ **~4–6%** |
| 10 | Tiền bị thất thoát | **269 đơn bot vẫn lọt duyệt → 41,8 triệu VNĐ** hoa hồng trả sai. File kế toán đã chuyển 5 publisher này sang trạng thái **HOLD** |

---

## 3. Pitch 4–5 phút: chuỗi câu hỏi từ hai team

| # | Phần | Nói gì (ý chính) | Số cần nhớ | Câu chuyển ý |
|---|---|---|---|---|
| 0 | **Mở đầu** (20s) | Câu mở đầu ở mục 1 | — | "Em bắt đầu từ một tình huống mà hai team hay va chạm…" |
| 1 | **Xung đột** (30s) | Team traffic muốn cắt TikTok vì tỷ lệ duyệt thấp. Team chiến dịch bị ngân hàng phàn nàn lead rác. Hai bên mỗi bên một bộ số. | — | "Nên việc đầu tiên em làm là tạo một nguồn số liệu chung." |
| 2 | **Xây nền** (1 phút) | Star schema: 2 bảng fact (click, đơn), 2 bảng dim (publisher, offer). SQL tính CR, tỷ lệ duyệt, EPC, margin. Dashboard Power BI 3 trang: tổng quan, chiến dịch & kênh, rủi ro. | 1 triệu click · 49 nghìn đơn · tỷ lệ duyệt 61,8% · margin 28,4% · EPC ~4.200đ | "Khi có dashboard, câu hỏi của team traffic được trả lời ngay, nhưng theo hướng bất ngờ." |
| 3 | **Điều tra** (1,5 phút) ⭐ | TikTok duyệt 60% so với 70% ở các kênh khác → tách theo publisher thì thấy 1 publisher có đơn điền form 1–3 giây → dùng 3 rule mở rộng ra 5 publisher, 6 IP → loại nhóm này ra thì các kênh đều khoảng 70% → **không cắt TikTok**; đề xuất tạm giữ hoa hồng của đơn < 5 giây | 5 publisher · 269 đơn lọt duyệt · **41,8 triệu** trả sai | "Xử lý xong gian lận thì còn một câu hỏi về tiền: số đơn duyệt của mình có khớp với số ngân hàng xác nhận không?" |
| 4 | **Đối soát** (30s) | SQL `FULL OUTER JOIN` ghép tracking của sàn với file advertiser, phân loại 5 loại sai lệch. *Nối sang kinh nghiệm thật:* "Việc tự động hóa báo cáo định kỳ thì em đang làm hằng ngày ở công ty hiện tại…" | Chênh lệch −2,1% | "Khi số liệu đã sạch và khớp, hai team bắt đầu hỏi những câu chiến lược hơn." |
| 5 | **Câu hỏi tiếp theo** (1 phút) | Team traffic: "Tăng hoa hồng bậc thang để kéo volume?" → A/B test chia nhóm theo publisher: volume tăng, nhưng **lãi chưa có ý nghĩa thống kê**, nên chưa triển khai. Team phát triển publisher: "Tuyển từ kênh nào?" → cohort: Facebook kích hoạt nhanh nhưng LTV thấp nhất. | Volume +14% (p < 0,001), lãi p = 0,13 · SEO LTV gấp ~2,3 lần Facebook | "Nhìn lại cả dự án thì em rút ra một điều…" |
| 6 | **Kết** (15s) | "Luôn loại nhiễu trước khi kết luận: gian lận, cơ cấu cohort. Và quyết định dựa trên lãi của sàn, không dựa trên volume." | — | — |

**Nếu chỉ có 1 phút:** nói phần 1 → phần 3 → phần 6.

**Nếu được hỏi sâu:** phần 3 xem mục 4, phần 5 xem mục 7.

---

## 4. Câu hỏi bẫy hay gặp ở mạng affiliate

**"Kênh nào tốt nhất, TikTok hay Facebook?"**
→ "Ban đầu em thấy TikTok có tỷ lệ duyệt thấp hơn (60% so với 70%). Đào sâu thì nguyên nhân là một publisher gian lận thuộc nhóm TikTok kéo trung bình xuống. Loại nhóm gian lận ra thì các kênh đều khoảng 69–71%. Bài học của em là phải tách nhiễu gian lận trước rồi mới so sánh kênh." *(Câu trả lời này cho thấy tư duy phân tích, nên dùng.)*

**"A/B test hoa hồng bậc thang thì sao?"**
→ "Chính sách hoa hồng áp dụng cho từng publisher, nên em chia nhóm theo publisher chứ không theo click. Vì sản lượng giữa các publisher chênh nhau rất lớn, em ghép từng cặp publisher có quy mô tương đương rồi chia ngẫu nhiên trong mỗi cặp (matched pairs). Trước khi chạy, em làm A/A test trên dữ liệu thật để chắc hai nhóm cân bằng (p = 0,72). Phần hiệu ứng thì em giả định nhóm B tăng 15% sản lượng. Kết quả: sản lượng tăng 14% và có ý nghĩa thống kê, nhưng lãi của sàn thì **chưa có ý nghĩa** (p = 0,13). Vì vậy em khuyến nghị chưa triển khai, chạy thêm thời gian hoặc dùng CUPED. Em quyết định dựa trên lãi, không dựa trên sản lượng."

**"Rule dưới 5 giây có bắt nhầm người thật không?"**
→ "Có thể bắt nhầm, ví dụ người dùng có tính năng autofill. Vì vậy rule chỉ để tạm giữ thanh toán (hold), không khóa tài khoản ngay. Em kết hợp thêm IP cụm và tỷ lệ duyệt; một publisher bị cả 3 rule bắt thì mới đưa vào audit."

**"Sao lại dùng star schema?"**
→ "Bảng clicks rất lớn còn bảng dim rất nhỏ. Tách ra thì không phải lặp lại tên publisher, tên offer trên 1 triệu dòng, Power BI lọc theo quan hệ 1-nhiều nhanh hơn, và dễ thêm nguồn dữ liệu mới."

**"EPC là gì, tại sao publisher quan tâm?"**
→ "EPC là hoa hồng trung bình trên mỗi click. Media buyer phải trả tiền cho mỗi click (CPC). Nếu EPC cao hơn CPC thì họ có lãi và sẽ tiếp tục đổ traffic về sàn."

**"Cohort retention publisher?"**
→ Trả lời theo mục 7.2. Ý chính: Facebook Media Buyer kích hoạt nhanh nhất nhưng LTV thấp nhất; SEO có LTV-3 gấp ~2,3 lần; cohort 12/2025 cao bất thường là do cơ cấu (40% managed), không phải do tháng.

**"Nếu được làm tiếp, em sẽ làm gì?"**
→ "Có 3 việc:
- Chuyển các rule thành điểm rủi ro (risk score) có trọng số.
- Chạy pipeline theo lịch, xử lý dữ liệu mới theo từng ngày (incremental) và gửi cảnh báo qua Slack hoặc email.
- Thu thập thêm dữ liệu user-agent và thiết bị để bắt được bot tinh vi hơn."

---

## 5. KHÔNG được nói (README cũ ghi sai)

- ~~"BFSI chiếm 68% lợi nhuận"~~ → số đúng là 42,5%
- ~~"TikTok duyệt 68,2% so với Facebook 49,5%"~~ → sai
- ~~"3 publisher bot, 12,5 triệu"~~ → số đúng là 5 publisher, 41,8 triệu
- ~~"Tăng 22,4% thẻ duyệt, lãi tăng 14,8%"~~ → dùng kết quả mới: sản lượng +14% (có ý nghĩa), lãi chưa có ý nghĩa thống kê
- ~~"Lưu bằng Parquet, giảm 89%, nhanh gấp 10 lần"~~ → thực tế là CSV nén gzip (74,6MB giải nén xuống 16,6MB)
- ~~LEAD, Chi-Square, dbt~~ → code không dùng. (Được nói: `LAG()` có trong `06_weekly_wow_report.sql`; t-test có trong A/B test.)
- ~~Số liệu thật của MOSAIC/AccessTrade~~ → dữ liệu giả lập

---

## 6. Map JD MOSAIC → nên nói gì

| Dòng JD | Chiến lược | Câu nói / minh chứng |
|---|---|---|
| Power BI dashboard | Dự án | Dashboard 3 trang, đặc biệt trang Rủi ro. |
| **Tự động báo cáo, đối soát** | **Kinh nghiệm thật ở công việc hiện tại.** Chỉ nhắc dự án nếu được hỏi thêm | "Ở công ty hiện tại em đã tự động hóa báo cáo [kể ví dụ thật]. Trong dự án em cũng làm một bản đối soát với advertiser để luyện SQL ghép 2 nguồn." |
| **Excel** | **Kinh nghiệm thật** | Kể các hàm, kỹ thuật advanced bạn dùng hằng ngày. |
| SQL phức tạp, nhiều nguồn | Dự án: 2 câu tiêu biểu | (1) **Đối soát:** `FULL OUTER JOIN` tracking của sàn với file advertiser qua `click_id = sub_id`, phân loại 5 loại sai lệch. (2) **Cohort:** tính chỉ số tháng, pivot retention bằng `FILTER`, LTV cộng dồn bằng `SUM() OVER (PARTITION BY ... ORDER BY ...)`. |
| **A/B test & cohort** | **Dự án là chính.** Học kỹ mục 7 | Xem mục 7. |
| Ngân hàng, tài chính | Dự án + hiểu biết | CPA/CPL chỉ trả tiền khi hồ sơ được duyệt; đơn Pending chờ ngân hàng chốt cuối tháng. |

**Mẹo khi bị hỏi SQL "câu khó nhất em từng viết":**
→ "Câu đối soát. Em phải dùng `FULL OUTER JOIN` vì có đơn chỉ nằm ở phía sàn, có đơn chỉ nằm ở phía advertiser. Sau đó dùng `CASE WHEN` theo thứ tự ưu tiên để phân loại: thiếu ở advertiser, thiếu trong tracking, đơn pending đã chốt, lệch trạng thái, lệch tiền. Điểm khó là phải tách đơn pending đã được ngân hàng chốt duyệt ra khỏi phần chênh lệch, nếu không sẽ báo động nhầm. Kết quả: chênh lệch không giải thích được −2,1%."

---

## 7. Học nhanh A/B test & Cohort (đọc 15 phút)

### 7.1. A/B test: 8 khái niệm, mỗi khái niệm gắn một con số của dự án

| Khái niệm | Hiểu đơn giản | Trong dự án |
|---|---|---|
| **Giả thuyết** | Thay đổi X sẽ làm chỉ số Y tăng | "Hoa hồng bậc thang làm **lãi của sàn** tăng" |
| **Primary metric / guardrail** | Chỉ số dùng để ra quyết định / chỉ số không được phép xấu đi | Chỉ số chính là **lãi của sàn**. Sản lượng chỉ là chỉ số phụ, vì sản lượng tăng mà lãi giảm vẫn là thua |
| **Đơn vị chia nhóm** | Chia ngẫu nhiên theo cái gì | Theo **publisher**, vì chính sách áp lên publisher. Nếu chia theo click, cùng một publisher sẽ nằm ở cả 2 nhóm |
| **Power / MDE** | Mức thay đổi nhỏ nhất mà test phát hiện được | Chia ngẫu nhiên đơn giản: MDE **+66%**, quá lớn vì sản lượng giữa các publisher chênh nhau rất nhiều |
| **Stratified / matched pairs** | Ghép cặp các đơn vị giống nhau rồi chia A/B trong từng cặp | Ghép cặp publisher có quy mô tương đương → MDE giảm mạnh |
| **A/A test** | Chia 2 nhóm nhưng không áp dụng thay đổi gì, để kiểm tra 2 nhóm có cân bằng không | p = 0,72 → cân bằng, có thể chạy test |
| **p-value / CI** | p < 0,05: khó là do ngẫu nhiên. CI (khoảng tin cậy) chứa 0: chưa chắc có tác động | Sản lượng +14%, p < 0,001 ✅. Lãi +14%, p = 0,13, CI chứa 0 ❌ |
| **Quyết định** | Có ý nghĩa thống kê VÀ có ý nghĩa kinh doanh | **Chưa triển khai.** Chạy lâu hơn hoặc dùng CUPED (dùng dữ liệu kỳ trước để giảm nhiễu) |

**Bẫy hay bị hỏi:**

- **"Thấy p < 0,05 sau tuần đầu thì dừng test được không?"** → Không. Đó là lỗi *peeking*: xem kết quả liên tục rồi dừng sớm làm tăng tỷ lệ báo động nhầm. Phải chốt trước thời gian chạy (theo power analysis) rồi mới đọc kết quả.
- **"Kết quả tốt ở tuần đầu rồi giảm dần?"** → Đó là *novelty effect*: publisher hào hứng với chính sách mới trong thời gian đầu. Cần chạy ít nhất 1 chu kỳ thanh toán đầy đủ, khoảng 4 tuần.
- **"Nếu không chia nhóm ngẫu nhiên được thì sao?"** → So sánh trước–sau có nhóm đối chứng (difference-in-differences, DiD), hoặc triển khai cuốn chiếu theo nhóm publisher.
- **"Dữ liệu A/B có thật không?"** → "Bước 1 đến 3 dùng dữ liệu thật của dataset. Riêng hiệu ứng ở bước 4 là giả định +15%, vì dataset không có thử nghiệm thật. Mục tiêu là luyện quy trình thiết kế và đọc kết quả."

### 7.2. Cohort: 5 khái niệm

| Khái niệm | Hiểu đơn giản | Trong dự án |
|---|---|---|
| **Cohort** | Nhóm có cùng "ngày bắt đầu" | Publisher gom theo **tháng đăng ký** (1.200 người, 12 cohort) |
| **Activation** | Tỷ lệ có kết quả đầu tiên | ~76% có đơn duyệt trong M+0 hoặc M+1. Tức ~24% đăng ký xong rồi bỏ |
| **Logo retention** | % publisher của cohort còn hoạt động ở tháng M+k | Khoảng 69% ở M+0, ~49% ở M+3, ~35% ở M+6 (trung bình các cohort) |
| **Revenue retention** | Lãi của cohort ở tháng M+k so với tháng đầu | >100% sau M+1, vì publisher ở lại tăng dần sản lượng |
| **LTV** | Lãi cộng dồn trên **mỗi publisher đăng ký** | SEO 4,26 triệu so với Facebook 1,85 triệu sau 3 tháng (gấp ~2,3 lần) |

**3 insight cohort để nói:**

1. **Facebook Media Buyer kích hoạt nhanh nhất (83%) nhưng LTV thấp nhất.** Họ vào nhanh, đi nhanh, vì traffic trả phí dừng ngay khi EPC giảm. → Đánh giá kênh tuyển publisher bằng LTV, không bằng số đăng ký.
2. **Có 2 điểm rơi:** khoảng 24% không bao giờ kích hoạt, và trong số đã kích hoạt chỉ khoảng 65% còn hoạt động ở M+3. → Cần onboarding 30 ngày đầu và chăm sóc sớm.
3. **Cohort 12/2025 có retention cao bất thường (51% ở M+6).** Đào sâu thì do cohort này có 40% publisher managed, so với khoảng 20% ở cohort khác. **Khác biệt đến từ cơ cấu cohort, không phải do tháng.** Đây là câu ghi điểm vì cho thấy bạn không vội kết luận.

**Bẫy hay bị hỏi:**

- **"Cohort tháng 8, 9 có M+0 thấp hơn (~60% so với ~70%), có phải đang xấu đi không?"** → Chưa kết luận được. Hai cohort này có rất ít publisher managed (16% và 9%, so với ~20% ở các cohort khác), tức là lại là hiệu ứng cơ cấu. Còn các ô trống bên phải là *chưa quan sát được* (cohort còn non), không phải churn. Chỉ so sánh các cohort ở cùng một M+k.
- **"Mẫu số retention là gì?"** → Toàn bộ người đăng ký trong cohort, kể cả người chưa từng kích hoạt. Nếu chỉ tính người đã kích hoạt thì sẽ đẹp hơn nhưng che mất vấn đề onboarding.
- **"Dữ liệu cohort có thật không?"** → "Lịch sử 12 tháng là mô phỏng, với tỷ lệ churn theo kênh là giả định em tự đặt và ghi rõ trong code. Tháng 8–9 của 250 publisher managed lấy từ dữ liệu chi tiết. Phần giá trị là phương pháp, ví dụ phát hiện hiệu ứng cơ cấu ở cohort 12/2025."
- **Lỗi dữ liệu đã bắt được:** có 9 publisher-tháng phát sinh hoạt động trước ngày đăng ký. Em loại ra và ghi nhận để báo team Tech (đồng bộ `join_date`).
