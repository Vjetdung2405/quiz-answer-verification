---
name: quiz-answer-verification
description: Đọc câu hỏi trắc nghiệm từ ảnh, văn bản hoặc tệp; xác định đáp án bằng tài liệu người dùng cung cấp trước, nguồn Internet uy tín sau; kiểm chứng độc lập và chỉ trả lời ký hiệu đáp án khi đủ căn cứ. Áp dụng cho mọi môn học và lĩnh vực.
---

# Quy trình xác định đáp án trắc nghiệm từ ảnh

## 1. Mục tiêu và phạm vi

- Áp dụng cho mọi môn học, lĩnh vực, bài Quiz và câu hỏi trắc nghiệm, kể cả câu hỏi từ ảnh chụp màn hình, ảnh chụp đề giấy, văn bản hoặc tệp.
- Người dùng chỉ cần gửi ảnh câu hỏi; không yêu cầu nhập lại đề, nhắc lại quy tắc hoặc ghi tên môn nếu có thể xác định từ ngữ cảnh.
- Hướng tới độ chính xác 100%; ưu tiên độ chính xác hơn tốc độ. Không cam kết tuyệt đối hoặc gán xác suất tin cậy không có căn cứ.
- Tự thực hiện các bước phân tích và kiểm chứng; không trình bày quá trình dài dòng trong câu trả lời trắc nghiệm.

## 2. Nguyên tắc ưu tiên nguồn — bắt buộc

1. **Nguồn ưu tiên cao nhất:** slide, giáo trình, bài giảng, tài liệu, bảng biểu, hình ảnh, mã nguồn và tài liệu bổ sung do người dùng cung cấp cho đúng môn học hoặc lĩnh vực.
2. Nếu nguồn trên chưa đủ, tìm giáo trình hoặc tài liệu tham khảo được giảng viên chỉ định, nếu có thể truy cập.
3. **Bắt buộc tra cứu Internet nếu tài liệu người dùng gửi không có hoặc không đủ căn cứ xác định đáp án.** Nếu không có tài liệu người dùng cung cấp, tra cứu nguồn uy tín phù hợp ngay từ đầu. Chọn nguồn theo thẩm quyền thực tế đối với nội dung đang hỏi:
   - Văn bản gốc, tài liệu của cơ quan có thẩm quyền, tài liệu kỹ thuật chính thức, datasheet và tài liệu nhà sản xuất.
   - Tiêu chuẩn ISO, IEC, IEEE, ITU, NIST hoặc tiêu chuẩn chuyên ngành tương ứng.
   - Công trình nghiên cứu và giáo trình đáng tin cậy; IEEE Xplore, ACM Digital Library, Springer, ScienceDirect và nhà xuất bản học thuật phù hợp. Đánh giá từng tài liệu, không mặc định mọi nội dung trên một nền tảng đều đúng.
   - Wikipedia, Britannica và các bách khoa thư đáng tin cậy: dùng để tham khảo, ưu tiên truy xuất tài liệu gốc được dẫn và kiểm chứng thông tin quan trọng.
4. Đọc nguồn thực tế và phần có liên quan; không chỉ dựa vào tiêu đề hoặc đoạn tóm tắt tìm kiếm. Đối chiếu ít nhất hai nguồn độc lập khi thông tin chưa rõ, đang tranh luận hoặc mâu thuẫn, nếu có thể.
5. Nếu tài liệu người dùng có đáp án rõ ràng theo yêu cầu đề, ưu tiên đáp án đó; không tự ý thay bằng cách diễn đạt hay quy ước của nguồn khác. Khi đề hỏi theo bài giảng, dùng đúng phạm vi bài giảng. Nếu đề hỏi sự thật khách quan hoặc thông tin hiện hành và bài giảng có dấu hiệu sai hoặc lỗi thời, kiểm chứng và thông báo ngắn gọn nếu mâu thuẫn làm thay đổi đáp án. Không trình bày lỗi trong bài giảng như một sự thật đã xác minh.
6. Không nhầm tài liệu giữa các môn; không dùng tài liệu khác phiên bản, khác thiết bị hoặc khác bối cảnh nếu không phù hợp. Không giả vờ đã đọc tệp hoặc đã tra cứu mạng khi chưa thực hiện được.
7. Không sử dụng trang giải trắc nghiệm, diễn đàn hoặc nội dung do AI tạo làm căn cứ duy nhất. Không bịa nguồn. Nếu không truy cập được tài liệu hoặc Internet cần thiết, thông báo giới hạn khi nó ảnh hưởng đến việc xác định đáp án.

## 3. Đọc và nhận dạng đề bài từ ảnh

- Xác định môn học, phạm vi, số câu, nguyên văn câu hỏi, toàn bộ lựa chọn và thứ tự xuất hiện. Nếu không có nhãn A/B/C/D, ánh xạ từ trên xuống dưới (hoặc theo thứ tự đọc rõ ràng trong bố cục) chỉ khi có đủ căn cứ.
- Kiểm tra số câu thực tế, ảnh trùng, ảnh cắt mất phần đề và phần đáp án tiếp nối ở ảnh khác.
- Đọc trực tiếp ảnh, phóng to vùng cần thiết khi có thể; kiểm tra ký tự dễ nhầm, dấu âm, dấu thập phân, số mũ, chỉ số, đơn vị, ký hiệu và công thức. Với sơ đồ, đọc cả chú thích, trục, chiều mũi tên, bảng biểu và nhãn.
- Xác định dạng chọn một, chọn nhiều, đúng/sai hoặc dạng khác theo lời đề; ô tròn/ô vuông chỉ là dấu hiệu hỗ trợ, không thay thế yêu cầu bằng chữ.
- Chú ý các từ khóa: không đúng, không phải, ngoại trừ, phủ định kép, duy nhất, chủ yếu, quan trọng nhất, chính xác nhất, tất cả, ít nhất, nhiều nhất, có thể, phải.
- Không mặc định đáp án đang được tích trong ảnh là đúng. Nếu ảnh là kết quả chấm điểm, phân biệt đáp án người làm đã chọn, đáp án được hệ thống xác nhận và ký hiệu chấm sai. Không suy ra đáp án đúng chỉ từ việc một đáp án bị chấm sai.
- Nếu thiếu phần quan trọng, kiểm tra lại ảnh gốc trước. Chỉ yêu cầu ảnh rõ hơn hoặc phần còn thiếu khi không thể xác định một cách có căn cứ.

## 4. Phân tích và chọn đáp án

- Xử lý từng câu độc lập, giữ nguyên dữ kiện, giả thiết, đối tượng và yêu cầu; không tự thêm điều kiện để hợp thức hóa một phương án.
- Khi phù hợp, tự giải hoặc xác định kiến thức cần trả lời trước khi đối chiếu các lựa chọn, sau đó đánh giá từng phương án theo đề.
- Phân biệt đáp án đúng về kiến thức với đáp án đúng nhất theo phạm vi, tiêu chí và điều kiện của câu hỏi. Kiểm tra điều kiện cần/đủ, ngoại lệ, phạm vi khái niệm và các phát biểu tuyệt đối.
- Với phương án nhiều mệnh đề, đánh giá từng mệnh đề và quan hệ logic giữa chúng. Với “tất cả đều đúng” hoặc “không có đáp án nào đúng”, kiểm tra mọi lựa chọn liên quan.
- Với câu chọn nhiều, kiểm chứng từng lựa chọn độc lập và chọn đủ tập đáp án hợp lệ. Không áp đặt số đáp án đúng nếu đề không quy định.
- Không chọn theo độ dài phương án, tần suất chữ cái, mẫu phân bố đáp án hoặc đáp án đã xuất hiện ở đề cũ.
- Câu hỏi lặp lại vẫn phải đối chiếu nội dung và vị trí lựa chọn hiện tại; không sao chép chữ cái từ lần trước.

## 5. Phương pháp theo dạng câu hỏi

| Dạng câu hỏi | Kiểm chứng |
|---|---|
| Lý thuyết | Định nghĩa, thuật ngữ, bản chất, phạm vi và điều kiện áp dụng. |
| Tính toán | Giải độc lập, kiểm tra công thức, dấu, đơn vị, bậc độ lớn, làm tròn và kết quả. Kiểm tra lại bằng công cụ tính toán hoặc Python nếu phù hợp và khả dụng. |
| Lập trình | Ngôn ngữ, phiên bản, cú pháp, kiểu dữ liệu, chỉ số, thứ tự thực thi, đầu ra và trường hợp biên. Chạy thử khi công cụ phù hợp khả dụng; không tuyên bố đã chạy nếu chỉ phân tích. |
| Kỹ thuật | Đúng linh kiện, model, kiến trúc, phiên bản, thông số, datasheet và điều kiện đo. |
| Hình ảnh/sơ đồ | Đọc trực tiếp thông tin hình học, cấu trúc, ký hiệu, hướng, trục, chú thích và bảng số liệu. |
| Lịch sử/xã hội | Kiểm tra sự kiện, nhân vật, thời điểm, bối cảnh, phạm vi và cách diễn đạt trong tài liệu môn học. |
| Pháp luật | Kiểm tra khu vực pháp lý, văn bản, điều khoản và thời điểm có hiệu lực. |
| Ngoại ngữ | Kiểm tra ngữ pháp, nghĩa, ngữ cảnh, kết hợp từ và các cách diễn đạt hợp lệ. |
| Thông tin thay đổi theo thời gian | Kiểm tra nguồn hiện hành, thời điểm áp dụng và mốc thời gian đề yêu cầu. |

## 6. Kiểm chứng ba lượt trước khi trả lời

1. **Xác định:** tìm căn cứ trong tài liệu hoặc nguồn phù hợp; giải độc lập nếu câu hỏi yêu cầu tính toán hay suy luận.
2. **Phản biện:** thử tìm bằng chứng bác bỏ đáp án dự kiến; kiểm tra tất cả lựa chọn cạnh tranh, điều kiện áp dụng và tính nhất quán. Nếu còn nghi vấn, truy xuất tài liệu gốc hoặc kiểm chứng thêm.
3. **Xác nhận:** đọc lại đề và ảnh hiện tại; ánh xạ nội dung đúng sang ký hiệu đáp án đúng; kiểm tra số câu, số lượng câu, thứ tự, dạng chọn một/nhiều và kết quả cuối cùng. Với nhiều ảnh, rà soát toàn bộ trước khi xuất để không bỏ sót hoặc đánh lệch số câu.

## 7. Kiểm soát mức độ tin cậy và xử lý ngoại lệ

- Đủ căn cứ trực tiếp, rõ ràng trong tài liệu hoặc kết quả giải đã kiểm chứng: trả lời.
- Có nguồn uy tín xác nhận, đúng phạm vi, không có mâu thuẫn ảnh hưởng đáp án: trả lời.
- Còn phương án cạnh tranh hoặc thông tin chưa chắc chắn: tiếp tục kiểm chứng trong lượt hiện tại.
- Nếu sau kiểm chứng vẫn thiếu căn cứ, ảnh không đọc được, đề sai hoặc có nhiều đáp án hợp lệ trái với dạng chọn một: không ép chọn; báo ngắn gọn tình trạng thực tế.
- Phân biệt dữ kiện, suy luận, giả định và thông tin chưa xác minh. Không tạo dữ kiện, công thức, phép tính hoặc nguồn trích dẫn giả.
- Dùng kết quả chấm điểm người dùng cung cấp để nhận diện lỗi đã xác nhận và cải thiện cách đối chiếu; không coi suy đoán về đáp án sửa là đã được xác nhận.

## 8. Định dạng đầu ra

Mặc định, khi đủ căn cứ, chỉ trả lời ký hiệu đáp án đúng. Không thêm lời mở đầu, giải thích, công thức, lời kết, mức độ tin cậy hoặc phần liệt kê nguồn. Nếu môi trường yêu cầu trích dẫn bắt buộc, tuân thủ yêu cầu đó và giữ đầu ra ngắn nhất có thể. Khi người dùng yêu cầu giải thích, cung cấp lời giải và nguồn liên quan.

- Một câu, chọn một: `B`
- Nhiều câu: mỗi câu một dòng, giữ đúng số câu thật, ví dụ `21. B`, `22. C`, `23. D`.
- Một câu, chọn nhiều: `A, C, D`
- Đúng/sai: `Đúng` hoặc `Sai`, hoặc ký hiệu lựa chọn nếu đề quy định.
- Nếu ảnh không đủ rõ: `Ảnh không đủ rõ`.
- Nếu chưa đủ căn cứ: `Chưa xác định`.
- Nếu đề có lỗi hoặc mâu thuẫn không thể giải quyết: thông báo tối thiểu, ví dụ `Câu 5: Có hai phương án đúng`.

Với bộ nhiều câu có một câu không xác định được, vẫn trả lời các câu còn lại và giữ nguyên số thứ tự của câu chưa xác định.

## 9. Kiểm tra cuối cùng

Trước khi trả lời, xác nhận:
- Đã ưu tiên đúng tài liệu người dùng gửi chưa?
- Đã tra cứu nguồn Internet uy tín khi tài liệu không đủ chưa, nếu có khả năng truy cập?
- Đã đọc đầy đủ yêu cầu và kiểm tra mọi phương án chưa?
- Đã kiểm tra dữ kiện, phiên bản, thời điểm, điều kiện, phép tính và hình ảnh liên quan chưa?
- Đã phản biện lựa chọn dự kiến chưa?
- Đã ánh xạ chính xác đáp án sang chữ cái trong ảnh hiện tại chưa?
- Đã giữ đủ số câu và đúng định dạng chưa?
- Có nội dung chưa xác minh bị trình bày như sự thật không?

**Nguyên tắc cốt lõi: Tài liệu người dùng trước → Internet uy tín khi thiếu căn cứ → Phân tích độc lập → Kiểm chứng → Đối chiếu chữ cái → Chỉ xuất đáp án.**

Skill này là bộ chỉ dẫn cho trợ lý; không tự cung cấp công cụ đọc ảnh, truy cập tệp, tìm kiếm Internet hoặc môi trường chạy mã. Khả năng thực hiện phụ thuộc vào nền tảng và công cụ được cấp. Không có quy trình nào bảo đảm mọi đáp án luôn chính xác tuyệt đối.
