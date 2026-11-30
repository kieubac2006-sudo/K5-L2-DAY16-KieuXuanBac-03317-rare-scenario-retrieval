# Day 16 · Đề B · Tìm tình huống hiếm từ mô tả

Biến mô tả tình huống thành tiêu chí để kiểm từng kết quả tìm kiếm. So sánh hai cách tìm trên cùng kho. Đây là bài làm theo nhóm.

## Nộp bài theo 4 bước

1. Sao chép cả thư mục mẫu của đề B. Giữ nguyên tên tệp và tiêu đề cột CSV.
2. Mở `submission.json`. Điền mã nhóm vào `group_id` và cấu hình thử nghiệm vào mục `protocol`. Giữ nguyên `schema` và `track`. Đổi `status` thành `completed` nếu đã hoàn thành, hoặc `partial` nếu nộp phần đã làm. Với bài chạy lỗi, ghi bước lỗi, log và hướng sửa trong báo cáo.
3. Điền `data_manifest.csv` và các bảng trong `evidence/` rồi lưu CSV dạng UTF-8. Hoàn thành phần **Khung báo cáo nộp bài** bên dưới.
4. Chuẩn bị một link repo hoặc notebook mà người chấm có quyền xem. Đặt README, JSON và CSV cùng bài nộp. Nếu dùng notebook, đính kèm hoặc liên kết tới các tệp minh chứng từ notebook. Xem thông báo của Lab Coach về kênh nộp, thời hạn và ai cần gửi link.

## Cách làm và ghi kết quả

- Viết tình huống trong `protocol.scenario` và cách xác nhận một kết quả đúng trong `protocol.verification_rule`. Chọn `image` hoặc `clip` cho `evaluation_unit`. Dùng clip nếu tiêu chí đòi bằng chứng theo thời gian.
- Điền `evidence/selected.csv` với `method=baseline` cho cách tìm đơn giản và `method=proposed` cho cách của nhóm. Dùng cùng kho và cùng `K` (số kết quả cần kiểm mỗi cách). Đánh `rank` từ 1 đến `K` cho mỗi cách.
- Kiểm thủ công từng kết quả. Điền `verified=true` nếu đúng tình huống và `false` nếu đã kiểm và kết quả sai. Một mẫu xuất hiện ở cả hai danh sách dùng cùng kết quả xác minh.
- Tính **precision@K = số kết quả đúng trong K kết quả đầu ÷ K**. Ghi tử số, mẫu số, số nhóm cảnh và một ví dụ sai. Nếu chưa xác minh đủ K, nộp các dòng đã kiểm và ghi rõ phần còn thiếu.

## Các cột dễ nhầm

| Trường | Cách điền |
| --- | --- |
| `group_id` | Trong `submission.json` là mã **nhóm học viên**. Trong `data_manifest.csv` là mã **cảnh, chuyến, phiên thu hoặc người tham gia** dùng để gom mẫu liên quan. Dùng `unknown` khi chưa xác định. |
| `sample_id`, `source_item_id` | `sample_id` là mã nhóm đặt để nối manifest với các bảng minh chứng. `source_item_id` là mã mẫu tại nguồn. |
| `role` | `train` = huấn luyện, `dev` = phát triển, `pool` = kho ứng viên hoặc nguồn đang phân tích, `test` = kiểm tra độc lập, `excluded` = loại khỏi thử nghiệm. Mẫu trong danh sách đã chọn phải thuộc `pool`. Tách các nhóm mẫu liên quan khi chúng thuộc những tập cần độc lập. |
| Quyền sử dụng | Ghi nguồn, URL, giấy phép hoặc điều khoản dùng, mục đích dùng, ngày và người kiểm quyền. `rights_status` dùng `allowed`, `review` hoặc `blocked`. `share_allowed` dùng `yes`, `no` hoặc `review`. Đưa mẫu chưa rõ quyền dùng vào `excluded`. Chỉ chia sẻ tư liệu gốc khi có quyền chia sẻ. |
| `seed`, `reference` | `seed` là số nguyên để có thể lặp lại lựa chọn ngẫu nhiên. Dùng `null` cho cách chạy tất định. `reference` ghi vị trí bằng chứng đã kiểm trong báo cáo hoặc tệp được phép chia sẻ. Các cờ trong CSV dùng `true` hoặc `false`. |

## Ví dụ điền mẫu

Các ID, số liệu và nguồn dưới đây là dữ liệu giả lập. Khi nộp, thay bằng dữ liệu của nhóm.

`submission.json`

```json
{
  "schema": "day16-codex-v1",
  "group_id": "NHOM-DEMO",
  "track": "B",
  "status": "completed",
  "protocol": {
    "pool": "kho-demo-v1",
    "evaluation_unit": "clip",
    "baseline": {
      "name": "Lọc theo metadata",
      "seed": null
    },
    "proposed": {
      "name": "Tìm theo mô tả",
      "seed": null
    },
    "split_rule": "Chốt kho clip trước khi tìm.",
    "verification_rule": "Xem từng clip và xác minh người đi bộ di chuyển từ bên này sang bên kia đường.",
    "k": 2,
    "scenario": "Một người đi bộ băng qua đường."
  }
}
```

`data_manifest.csv` minh họa một dòng. Thêm một dòng cho mỗi mẫu dùng trong các bảng minh chứng.

```csv
sample_id,source_name,source_url,source_version,source_item_id,access_date,license_ref,rights_status,approved_use,rights_checked_on,rights_checked_by,share_allowed,transformations,checksum,role,group_id
clip-01,DuLieuDemo,https://example.org/day16-demo,v1,goc-01,2026-11-29,Giay-phep-demo,allowed,lab,2026-11-29,Nguoi-kiem-demo,no,none,,pool,scene-01
```

`evidence/selected.csv`

```csv
method,rank,sample_id,verified,reference
baseline,1,clip-02,false,README.md
baseline,2,clip-03,true,README.md
proposed,1,clip-01,true,README.md
proposed,2,clip-03,true,README.md
```

Kết quả ví dụ: precision@2 của đối chứng là **1/2 (50%)** và của cách nhóm đề xuất là **2/2 (100%)**.

## Khung báo cáo nộp bài

Điền nội dung thật dưới từng mục sau.

### Vấn đề và nghiên cứu

Bài toán đặt ra là tìm kiếm các tình huống hiếm (corner-case retrieval) theo mô tả ngôn ngữ tự nhiên trong kho dữ liệu thị giác quy mô lớn mà không cần huấn luyện lại mô hình phát hiện đối tượng mới. Giả thuyết thực nghiệm: không gian biểu diễn chung ảnh – văn bản của mô hình CLIP nắm bắt được mối quan hệ tổ hợp giữa nhiều đối tượng và bối cảnh (`dog` + `surfboard` + mặt nước), từ đó đạt `Precision@K` cao hơn hẳn phương pháp lọc theo nhãn đơn lẻ truyền thống.

Tài liệu kỹ thuật tham chiếu:
- Radford et al. (2021), *Learning Transferable Visual Models From Natural Language Supervision*, ICML 2021.
- Ilharco et al. (2021), *OpenCLIP* (trọng số `ViT-B-32` pretrained trên `laion2b_s34b_b79k`).

### Dữ liệu và quyền sử dụng

- **Nguồn dữ liệu:** Tập `COCO 2017 Validation` gồm toàn bộ `5.000` ảnh đời thực (`pool = coco-val2017-5000`), đơn vị đánh giá là ảnh tĩnh (`image`), không chia tách thêm tập huấn luyện vì dùng suy luận zero-shot.
- **Giới hạn dữ liệu:** Dữ liệu ảnh rời không đi kèm mã phiên quay (`group_id = unknown` trong `data_manifest.csv`), số lượng mẫu thực tế có tình huống hiếm rất thấp trong 5.000 ảnh.
- **Quyền sử dụng:** Bộ ảnh và tệp chú thích COCO 2017 phát hành dưới giấy phép **CC BY 4.0** (`rights_status = allowed`, `share_allowed = yes`, dùng cho mục đích học thuật `academic_lab`). Trọng số mô hình OpenCLIP phát hành theo giấy phép **MIT**.

### Cài đặt và chạy lại

- **Môi trường:** Google Colab (GPU T4), Python 3.12, `torch`, `open-clip-torch`, `pillow`, `tqdm`, `matplotlib`.
- **Thứ tự chạy lại trong notebook `retrieval_experiment.ipynb`:**
  1. Cell 1: Cài đặt `open-clip-torch` và tải/giải nén `val2017.zip` cùng `annotations_trainval2017.zip`.
  2. Cell 2: Chạy đối chứng `baseline` (lọc nhãn `dog`, lấy ngẫu nhiên `k=10` với `seed=42`) và `proposed` (mã hóa chuỗi `"a dog riding on a surfboard"` bằng `OpenCLIP ViT-B-32`, tính Cosine Similarity trên 5.000 ảnh và lấy Top-10).
  3. Cell 3 & Cell 4: Xuất lưới kiểm tra `preview_grid.png`, ghi nhận kết quả xác minh thủ công vào `evidence/selected.csv` và xuất hồ sơ nguồn gốc `data_manifest.csv`.

### Đối chứng và kết quả

Cả hai phương pháp được đánh giá trên cùng kho `5.000` ảnh (`COCO 2017 Val`) với cùng kích thước `K = 10` và cùng quy tắc xác minh thủ công:

| Phương pháp | Mô tả | Seed | Số mẫu đạt chuẩn (Tử số) | Tổng mẫu kiểm (Mẫu số) | Precision@10 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `baseline` | Lọc nhãn `dog` từ annotation COCO + chọn ngẫu nhiên | `42` | 1 | 10 | **1/10 (10.0%)** |
| `proposed` | Truy xuất ngữ nghĩa zero-shot bằng `OpenCLIP ViT-B-32` | `null` | 8 | 10 | **8/10 (80.0%)** |

Số nhóm cảnh: 20 mẫu kiểm định thuộc 20 ảnh độc lập (`group_id = unknown` trong `data_manifest.csv` vì COCO 2017 Val gồm các ảnh đơn lẻ, không chia theo chuỗi video hay chuyến thu).

- Bảng kết quả từng hạng mục: `evidence/selected.csv`
- Hồ sơ nguồn dữ liệu và kiểm duyệt bản quyền: `data_manifest.csv`

### Phân tích lỗi và bước tiếp theo

- **Phân tích ca sai (`img-18`, rank 8 của `proposed`):** Ảnh `000000176446.jpg` (`img-18`) hiển thị một người lướt sóng trên ván ngoài biển nhưng **không có chó** (`verified = false`). Nguyên nhân là bộ mã hóa văn bản – ảnh toàn cục của CLIP gán trọng số tương đồng rất cao cho cụm bối cảnh *"riding on a surfboard"* trên sóng biển, lấn át điều kiện bắt buộc phải có đối tượng *"dog"*. Tương tự, ca `img-16` (`rank 6`) có chó đứng trên bãi cát cạnh người cầm cánh diều nhưng chưa ở trên ván dưới nước.
- **Bước tiếp theo:** Kết hợp quy trình 2 giai đoạn — dùng OpenCLIP truy xuất nhanh Top-30 ứng viên, sau đó dùng bộ phát hiện đối tượng (như YOLOv8) hoặc mô hình VLM hỏi đáp (Qwen2-VL) để kiểm tra bắt buộc sự đồng hiện của cả `dog` và `surfboard` trên mặt nước trước khi xuất kết quả cuối.

### Demo và đóng góp

- **Đóng góp cá nhân:** Bài lab được thực hiện độc lập bởi **Kiều Xuân Bắc**, phụ trách toàn bộ các công đoạn: chốt kho dữ liệu và kiểm tra bản quyền (`data_manifest.csv`), lập trình thực nghiệm đối chứng trên Google Colab (`retrieval_experiment.ipynb`), xác minh thủ công 20 mẫu (`evidence/selected.csv`) và viết báo cáo (`README.md`).
- **Kịch bản demo:** Chạy lại Cell 2 trong `retrieval_experiment.ipynb` để tái lập danh sách Top-10 và đối chiếu trực tiếp hai ca sai tiêu biểu `img-16` và `img-18` trên lưới ảnh kết quả.
