# Phản tư kỹ thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Sau `test_conflict_checked_before_row_rules`, logic Silver được chốt theo hướng so toàn bộ payload nghiệp vụ trước khi bỏ replay: cùng khóa nhưng khác amount hoặc delivery note phải cách ly cả nhóm, không được chọn một bản ghi đại diện. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Detector PII dựa trên định dạng Việt Nam đã biết nên có thể bỏ sót số quốc tế, định dạng mới hoặc PII viết bằng chữ; khi đó nhãn hợp đồng, projection tối thiểu và kiểm soát quyền vẫn phải là lớp bảo vệ chính. |
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | Đã dùng OpenAI Codex để đọc tài liệu, sinh mã CP1–CP5, workflow CI và bản nháp báo cáo/reflection. Kết quả được kiểm bằng từng `run.py check CP1` đến `CP5`, toàn bộ public test (`88 passed`), `run.py all`, `evaluate.py` (`85/85`), kiểm frozen và submit-check; không đưa dữ liệu thật hay khóa bí mật vào prompt hoặc repo. |
