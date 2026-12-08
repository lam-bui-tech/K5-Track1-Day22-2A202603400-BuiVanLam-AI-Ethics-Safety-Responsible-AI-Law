# 5. Case study 3: Vụ kiện tập thể Andersen v. Stability AI, Midjourney và DeviantArt về bản quyền tác phẩm nghệ thuật

## 3.1 Brief Case có số liệu và nguồn

| Mục | Nội dung |
| :--- | :--- |
| 1. Tổ chức / sản phẩm AI | Stability AI (Stable Diffusion), Midjourney, DeviantArt (DreamUp) và Runway AI. |
| 2. Thời gian, địa điểm / bối cảnh | Nộp đơn kiện ngày **13/01/2023** (Case No. `3:23-cv-00201`) tại Tòa án Quận Bắc California, Hoa Kỳ. Các họa sĩ/nhà sáng tạo nội dung khởi kiện các công ty AI tạo ảnh vì sử dụng tác phẩm có bản quyền của họ để huấn luyện mô hình mà không xin phép hoặc trả phí. |
| 3. AI được dùng để làm gì | Tạo hình ảnh nghệ thuật (Text-to-Image) từ câu lệnh văn bản, có khả năng mô phỏng trực tiếp phong cách nghệ thuật đặc trưng của từng họa sĩ. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Các công ty AI đã thu thập hàng tỷ hình ảnh từ internet (thông qua bộ dữ liệu LAION-400M và LAION-5B) — bao gồm tác phẩm có bản quyền của các họa sĩ — để huấn luyện mô hình tạo ảnh thương mại, cho phép người dùng tạo ra các bức tranh "theo phong cách của [tên họa sĩ]" mà không có sự đồng ý hay chia sẻ doanh thu với tác giả gốc. |
| 5. Số liệu có nguồn | - Số lượng nghệ sĩ đứng tên nguyên đơn: ban đầu **3 nghệ sĩ** (Sarah Andersen, Kelly McKernan, Karla Ortiz), sau mở rộng thành **10 nghệ sĩ** trong đơn sửa đổi (bổ sung Hawke Southworth, Grzegorz Rutkowski, Gregory Manchess, Gerald Brom, Jingna Zhang, Julia Kaye, Adam Ellis) — *Nguồn: Justia / Copyright Alliance*.<br>- Số lượng công ty bị kiện: **4 công ty** (Stability AI, Midjourney, DeviantArt, Runway AI) — *Nguồn: AI Lawsuit Tracker*.<br>- Quy mô bộ dữ liệu ảnh huấn luyện bị cáo buộc sử dụng: **LAION-400M** (**400 triệu** cặp ảnh-văn bản) và **LAION-5B** (**5,85 tỷ** cặp ảnh-văn bản) — *Nguồn: PCMag / IPWatchdog*. |
| 6. Nguồn | - *Justia Dockets & Filings* (13/01/2023): "Andersen et al v. Stability AI Ltd. et al (3:23-cv-00201)" — https://dockets.justia.com/docket/california/candce/3:2023cv00201/407208<br>- *Copyright Alliance* (2023): "Andersen v. Stability AI" — https://copyrightalliance.org/andersen-v-stability-ai/<br>- *PCMag* (2023): "Artists Sue Stability AI, Midjourney Over Copyright Infringement" — https://www.pcmag.com/news/artists-sue-stability-ai-midjourney-over-copyright-infringement<br>- *IPWatchdog* (2023): "Andersen v. Stability AI and the LAION-5B Dataset" — https://ipwatchdog.com/ |
| 7. Phân biệt bằng chứng và nhận định | - **Đã xác nhận:** Nhóm 10 nghệ sĩ đã nộp đơn kiện tập thể (Case No. `3:23-cv-00201`) chống lại Stability AI, Midjourney, DeviantArt và Runway AI; các mô hình này được huấn luyện trên tập dữ liệu LAION-400M (400 triệu ảnh) và LAION-5B (5,85 tỷ ảnh) thu thập từ internet.<br>- **Nhận định:** Việc thu thập dữ liệu quy mô lớn không xin phép tạo ra sự cạnh tranh bất bình đẳng trực tiếp với chính các họa sĩ/content creator tạo ra dữ liệu gốc, đe dọa sinh kế và động lực sáng tạo của họ.<br>- **Chưa có bằng chứng:** Chưa có phán quyết cuối cùng của tòa án về việc hành vi huấn luyện AI trên dữ liệu công khai có cấu thành vi phạm bản quyền hay thuộc ngoại lệ "sử dụng hợp lý" (Fair Use) hay không, và chưa có con số thiệt hại tài chính cụ thể được tòa án ấn định. |

## 3.2 Harm Map Worksheet

| Trường | Phân tích của tôi |
| :--- | :--- |
| 1. High risk moment | Thời điểm thu thập (scraping) hàng tỷ tác phẩm nghệ thuật có bản quyền vào tập dữ liệu huấn luyện (LAION-5B) và cho phép người dùng tạo ảnh thương mại mô phỏng phong cách nghệ sĩ gốc. |
| 2. Stakeholder bị ảnh hưởng | Các họa sĩ, nhà sáng tạo nội dung (bị lấy tác phẩm không xin phép, mất cơ hội nghề nghiệp); các công ty AI (rủi ro kiện tụng, bồi thường); người dùng thương mại (rủi ro pháp lý khi dùng ảnh AI). |
| 3. Failure mode | Copyright / IP Infringement (sử dụng dữ liệu có bản quyền không phép) & Governance Failure (thiếu cơ chế xin phép, ghi công và chia sẻ lợi ích với tác giả). |
| 4. Layer bắt đầu lỗi | **Data** (thu thập dữ liệu huấn luyện LAION-400M/5B không lọc bản quyền và không có sự đồng thuận) và **Policy** (cho phép prompt gắn tên nghệ sĩ sống để bắt chước phong cách). |
| 5. Harm xảy ra là gì? | Xâm phạm quyền sở hữu trí tuệ của nghệ sĩ; cạnh tranh trực tiếp với tác giả gốc bằng chính phong cách của họ; gây bất ổn pháp lý cho toàn ngành sáng tạo nội dung. |
| 6. Harm lens | Rights / Legal Harm (xâm phạm quyền tác giả/IP) & Economic Harm (tổn hại sinh kế, thu nhập của nhà sáng tạo). |
| 7. Severity | Chưa đủ dữ liệu để đánh giá |
| 8. Scale | **Rất cao** (tập dữ liệu huấn luyện LAION-5B chứa tới **5,85 tỷ** cặp ảnh-văn bản thu thập từ internet, ảnh hưởng tới hàng triệu nghệ sĩ và nhà sáng tạo trên toàn cầu). |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Scale được chấm **Rất cao** vì có số liệu xác nhận từ nguồn về quy mô tập dữ liệu huấn luyện LAION-5B (5,85 tỷ cặp ảnh-văn bản) và LAION-400M (400 triệu). Severity, Probability và Frequency ghi "Chưa đủ dữ liệu để đánh giá" vì vụ kiện chưa có phán quyết cuối cùng về mức bồi thường và không có thống kê nội bộ về tần suất prompt. |
