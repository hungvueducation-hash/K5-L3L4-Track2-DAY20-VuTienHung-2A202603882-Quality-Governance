# Báo cáo công bố orders

Trả lời năm câu R7 bằng kết quả của chính lần chạy đã nộp. Mỗi câu 3–6 câu văn, toàn báo cáo tối đa 2 trang. Nêu số đo hoặc ID, đường dẫn và cơ chế tạo kết quả.

Giữ các tiêu đề và viết câu trả lời ngay dưới dòng nguồn số liệu.

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trong `results/quality.json`, dữ liệu tích hợp có Q01 lỗi 32/4.054 và Q02 lỗi 8/2.000 nên đều `HOLD`; Q03 lỗi 9/4.252 và Q04 lỗi 27/4.252 nên `QUARANTINE`; Q05 lỗi 162/4.090 nên `WARN`; Q06 lỗi 60/4.252 nhưng vẫn đạt 98,59% so với ngưỡng 95% nên `PASS`. `results/integration.json` vẫn ghi `late_receipt_notice = WARN` để cảnh báo vận hành dù Q06 qua ngưỡng; nếu nâng Q05 từ `WARN` lên `HOLD`, replay phổ biến sẽ chặn cả lô thay vì chỉ báo để điều tra. Gold phải so theo grain `(cutoff, order_date, region, currency)` vì tổng toàn lô có thể che việc tiền bị chuyển sai giữa nhóm. `results/gate.json` chứng minh O-1042 bị ứng viên ngây thơ cộng thành 480.000 VND thay vì 240.000 VND, làm nhóm NORTH tăng từ 460.000 lên 700.000 VND và bị giữ ở `gold-prev`.

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Đơn `O-00141/2` tại `data/integration/order_events.jsonl#L817` có amount nguyên dương 261.500 VND, status `paid` và các trường nghiệp vụ hợp lệ nên qua Q04. Tuy nhiên `results/quarantine.jsonl` ghi receipt `orders:0:816` với `rule_id = Q01`, vì ledger tại `data/integration/payments_ledger.csv` chỉ ghi 261.000 VND cho cùng `(order_id, source_seq)`. Validity chỉ kiểm kiểu và miền giá trị nội tại, không chứng minh số tiền đúng với giao dịch thực. Hệ thật vì vậy cần payment ledger độc lập, bất biến và đối chiếu theo khóa nguồn ổn định thay vì tự đối chiếu bảng orders với chính nó.

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

`results/ci/summary.json` và JUnit cho ba kết quả: bản đổi tên ở 1.5.0 bị `BREAKING_REQUIRES_MAJOR`, bản 2.0.0 thiếu xác nhận bị `MISSING_CONSUMER_APPROVAL`, còn bản 2.0.0 đủ xác nhận và fixture đạt thì `MIGRATION_VERIFIED`. Tôi đề xuất phát hành 2.0.0, giữ song song `status` và `order_status` trong một chu kỳ phát hành có thời hạn, theo dõi consumer đã chuyển rồi mới xóa alias cũ. Ba consumer bắt buộc `revenue_dashboard`, `cancel_training_set` và `orders_agent` phải duyệt đúng version và digest candidate. Theo `contracts/ownership.yaml`, `orders_owner` là A duy nhất; `orders_steward` và `platform_custodian` là R, còn `privacy_officer` và các consumer là C.

## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Run `normalize_orders` trong `results/lineage/deck/events.jsonl` có ID `7924f02e-8cad-5692-bb04-7b3993fccb16`. Đường kỳ vọng là `source.orders/status → bronze.order_events/after.status → silver.orders/status → serving.orders_agent/order_status`. Ở deck, coverage chỉ `2/3`: hai cạnh từ Bronze tới Silver và từ Silver tới view đã quan sát được, nên tác động từ Bronze là xác nhận nhưng tác động từ Source tới view chỉ là `POSSIBLE_IMPACT`. Cần RunEvent ingest chứa cạnh `source.orders/status → bronze.order_events/after.status`; khi sự kiện này có trong `results/lineage/full/impact.json`, coverage lên `3/3` và tác động tới view trở thành `CONFIRMED_IMPACT`.

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

Trong `results/audit.jsonl`, `req-01` được `ALLOW_REGION` cho NORTH, chạy đúng một SQL và trả một hàng đã che email; `req-03` bị `REGION_DENIED`, trả 0 hàng và `results/access.json` xác nhận 0 lượt SQL. Detector đạt 78 TP, 0 FP, 0 FN, precision/recall 1,0 trong `results/pii.json`; dù vậy nhãn ODCS vẫn bảo vệ theo ý nghĩa cột khi mẫu regex bỏ sót định dạng mới hoặc giá trị lạ. Họ tên, điện thoại, số định danh, email và `customer_id` có thể liên kết tới cá nhân cần được bảo vệ theo Luật 91/2025/QH15 Điều 2 khoản 1, 11 và Nghị định 356/2025/NĐ-CP Điều 3 khoản 1, 7, 11; view đáp ứng một phần bằng projection tối thiểu, che email/ghi chú và lọc vùng, nhưng mã đơn vẫn có thể hỗ trợ liên kết. Theo Luật 91 Điều 3 khoản 2–4, Điều 14 và Nghị định 356 Điều 9 khoản 2 điểm b–c, tôi đề xuất giữ quarantine tối đa 30 ngày để đối soát/phát lại, xóa sớm khi hết mục đích và chỉ gia hạn khi có căn cứ cùng người phê duyệt.
