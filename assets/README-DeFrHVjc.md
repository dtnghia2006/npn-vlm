# Máy chủ thử nghiệm CLIP, RegionCLIP và GLIP

Chạy các lệnh dưới đây từ thư mục `web/`. Năm phần công bố nghiên cứu vẫn hoạt động khi dịch vụ này tắt. Chỉ gửi ảnh lên địa chỉ bạn được phép sử dụng.

## Chạy cả ba mô hình trên T4 của Colab

1. Trong phòng thử nghiệm, chọn **Google Colab** rồi bấm **Tải notebook và mở Colab**. Website ghi địa chỉ trang hiện tại vào tệp `NPN_T4.ipynb`. Mỗi người dùng tài khoản và hạn mức của mình.
2. Trong [Colab](https://colab.research.google.com/), chọn **Upload notebook** và tải tệp vừa nhận. Nếu website có nút **Mở trong Google Colab**, bỏ qua bước tải tệp. Chọn **Runtime → Change runtime type → T4 GPU** rồi bấm **Run all**.
3. Ô đầu cài thư viện và kiểm tra trọng số trong máy ảo. Ô thứ hai chỉ chạy khi cả ba mô hình đã nạp trên T4. Hai lượt thử dùng cùng ảnh mèo Birman và ba nhãn `cat, dog, rabbit` cho CLIP và GLIP. RegionCLIP dùng 65 lớp COCO.
4. Kiểm tra địa chỉ trang đích ở ô cuối rồi bấm **Mở phòng thử nghiệm · T4**. Khi thấy **Đã kết nối · Tesla T4** trong tab mới, chọn ảnh và bấm **Gửi ảnh và chạy 3 mô hình**. Trở lại ô cuối, xem ảnh rồi bấm **Chạy ảnh trên T4**. Notebook hiện nhãn đứng đầu và gửi kết quả chi tiết về tab web.
5. Nếu đóng hoặc tải lại tab web, mở lại từ nút trong notebook. Khi dùng xong, chọn **Runtime → Disconnect and delete runtime** để ngừng sử dụng GPU. Thao tác này xóa môi trường tạm trong máy ảo.

Theo [quy định của Colab](https://research.google.com/colaboratory/faq.html), người dùng miễn phí cần thao tác chính trong notebook. Chỉ bật **Chạy trực tiếp từ web** nếu tài khoản còn đơn vị tính toán. Google có thể hết GPU hoặc ngắt phiên. Khi đó, chọn **Trên trình duyệt** để chạy riêng CLIP.

Notebook chứa mã máy chủ và một ảnh mẫu. Không cần tải gói ZIP hay cấp quyền đọc Google Drive. Mỗi tab mở từ ô cuối liên lạc riêng với phiên Colab đã mở tab đó. Nếu đổi tên miền hoặc thư mục web, tải lại notebook từ trang mới.

### Cấu hình nút mở thẳng cho trang đã công bố

Từ thư mục `web/`, chạy `python -B scripts/colab.py --site https://example.org/du-an/` với địa chỉ thật của trang, gồm cả thư mục con. Địa chỉ mặc định khi bỏ `--site` là `http://127.0.0.1:5174/`. Chỉ chia sẻ bản mẫu `backend/Colab_T4.ipynb` ở chế độ xem. Đặt `VITE_COLAB_NOTEBOOK_URL` trong `.env.local` thành liên kết Colab của bản mẫu đó rồi chạy `npm run build`. Người quản trị cần cập nhật bản mẫu mỗi khi đổi mã máy chủ. Nếu trang hiện tại khác địa chỉ trong bản mẫu, web tự tạo tệp tải xuống cho trang đó.

Chia sẻ địa chỉ trang kèm `#lab/google` để khách vào thẳng phần kết nối. Không gửi địa chỉ `#lab/colab` của tab đang chạy.

Kết quả thử trên ảnh `pets_birman_191.jpg` kích thước 500 × 333, ngưỡng khung 0,05 và mẫu câu `a photo of a {}.`. Thời gian tính bằng mili giây do máy chủ đo, chưa gồm truyền ảnh và hiển thị.

| Mô hình | CPU trên WSL, đã nạp | T4 lần đầu | T4 lần sau |
| --- | ---: | ---: | ---: |
| CLIP | 753,13 | 1.293,41 | 26,32 |
| RegionCLIP | 23.565,55 | 2.029,65 | 1.193,22 |
| GLIP-T(B) | 22.673,38 | 790,00 | 679,72 |
| Tổng | 46.992,06 | 4.113,06 | 1.899,26 |

CLIP chọn `cat` với xác suất 99,39% trong ba nhãn. GLIP xếp khung `cat` đầu tiên. RegionCLIP lại xếp một khung nhỏ mang nhãn `book` cao nhất trên cả hai thiết bị. Thời gian trên chỉ phản ánh một ảnh thử.

## Chạy cả ba mô hình trên máy Windows đã cài WSL

Trên máy của nhóm đã có Ubuntu-22.04 và ba mô hình CPU. Khi máy chủ đang chạy, mở [Phòng thử nghiệm](http://127.0.0.1:5174/#lab/local) rồi chọn **Kiểm tra kết nối**. Sau khi khởi động lại máy, mở `start.bat` để chạy website và `start-ai.bat` để nạp các mô hình. Chờ đến khi cửa sổ máy chủ hiện dòng `Uvicorn running`. Giữ hai cửa sổ mở trong lúc dùng. Nhấn Ctrl+C ở cửa sổ tương ứng để dừng dịch vụ.

Thử ảnh mèo với các tên `cat, dog, rabbit`. Đánh dấu CLIP, RegionCLIP và GLIP-T(B) rồi bấm **Gửi ảnh và chạy 3 mô hình**. Ba mô hình chạy lần lượt. Bấm **Dừng chờ** chỉ ngắt kết nối từ trang web. Máy chủ có thể còn bận xử lý lượt vừa gửi.

Trên máy mới cần có WSL 2 với Ubuntu-22.04, Python 3, Git, curl và uv trong Linux. Gói ZIP không chứa trọng số. Từ thư mục `web/` trong PowerShell, chạy lệnh sau một lần để tải các môi trường và trọng số rồi khởi động dịch vụ.

```powershell
wsl.exe -d Ubuntu-22.04 -- python3 -B backend/desktop.py --install
```

Nếu dùng bản phân phối khác, thay tên Ubuntu trong lệnh trên và trong `start-ai.bat`. Dữ liệu cài đặt riêng nằm ở `~/.local/share/npn-vlm/` bên trong Linux. Thư mục `api` chứa Python 3.11, `tn4` chứa Python 3.9 và `models` chứa mã tác giả cùng trọng số. Môi trường này dùng PyTorch 1.10.2 và torchvision 0.11.3 bản CPU cho hai bộ phát hiện. Bộ cài có thể cần nhiều GB dung lượng trống.

Để giảm mức dùng RAM trên máy nhóm, RegionCLIP mã hóa tối đa 32 vùng trong mỗi lượt rồi ghép đặc trưng theo thứ tự gốc trước khi chấm điểm và lọc trùng. Với GLIP-T(B), `compact.py` kiểm tra mã SHA-256 của tệp tác giả rồi tách 746 tensor của mô hình khỏi trạng thái huấn luyện. Bản rút gọn đã qua kiểm tra từng tensor và có mã SHA-256 riêng trong `resources.py`. Bộ cài mới mặc định dùng nguyên tệp gốc.

## Chỉ chạy CLIP trên Windows khi không dùng WSL

Nếu đang dùng bản dự án có sẵn môi trường `.venv` và trọng số CLIP trong bộ nhớ đệm, mở PowerShell trong `web/` và chạy

```powershell
$py = '../1.6. Source code/Website/.venv/Scripts/python.exe'
& $py -B -X utf8 -m uvicorn backend.may_chu_demo:app --host 127.0.0.1 --port 8011
```

Trên máy mới, thay bằng môi trường Python 3.11 riêng. Lệnh `backend/clip_service.py` tải bản OpenAI ViT-B/32 đã chọn và kiểm tra mã SHA-256. Có thể thay bằng cách đặt biến `VLM_CLIP_FILE` trỏ tới đúng tệp `open_clip_model.safetensors` đã có.

```powershell
py -3.11 -m venv backend/.venv
$py = 'backend/.venv/Scripts/python.exe'
& $py -m pip install --index-url https://download.pytorch.org/whl/cpu torch==2.8.0+cpu torchvision==0.23.0+cpu
& $py -m pip install -r backend/requirements.txt
& $py -B -X utf8 backend/clip_service.py
& $py -B -X utf8 -m uvicorn backend.may_chu_demo:app --host 127.0.0.1 --port 8011
```

Trong phòng thử nghiệm, nhập `http://127.0.0.1:8011` và kiểm tra kết nối. Máy chủ có thể chỉ sẵn sàng cho CLIP. Hai bộ phát hiện cần môi trường TN4 và các trọng số riêng. Dùng Ctrl+C để dừng máy chủ chạy từ cửa sổ lệnh.

## Chạy đầy đủ trên máy Linux có GPU

Dùng máy Linux x86_64 với GPU NVIDIA thích hợp cho CUDA 11.3 như T4 của nhóm. Máy cần có Python, uv, Git, curl và đủ dung lượng cho các môi trường, bộ nhớ đệm cùng trọng số. Riêng GLIP-T(B) đã cần tệp 3,71 GB. Tệp tùy chọn GLIP-T(A) cần thêm 2,43 GB. Chưa đo mức VRAM tối thiểu cho toàn bộ dịch vụ.

Giữ thư mục `1.6. Source code/Thuc_nghiem/nguon_phat_hien/` bên cạnh `web/` theo cấu trúc dự án hoặc đặt `XLAS_SRC` trỏ đến thư mục này. Chọn một trong hai cách sau.

- Mở [Backend_Web_Demo.ipynb](Backend_Web_Demo.ipynb) trong Jupyter trên máy chủ và chạy lần lượt từng ô.
- Chạy lệnh dưới đây trong terminal. Bước đầu có thể mất nhiều phút để tải các tệp lớn.

```bash
python3 -B backend/setup_server.py
backend/.venv/bin/python -B -m uvicorn backend.may_chu_demo:app --host 127.0.0.1 --port 8011
```

Để so sánh cả bản A, dùng `python3 -B backend/setup_server.py --with-a` rồi đặt `export XLAS_MODELS=clip,regionclip,glip,glip_a` trước khi khởi động. Mặc định dịch vụ thử nạp `clip,regionclip,glip`. Dịch vụ chạy một tiến trình FastAPI và mỗi bộ phát hiện có một tiến trình riêng. Giữ một tiến trình Uvicorn để tránh nạp nhiều bản trọng số lên cùng GPU.

Môi trường `backend/.venv` dùng Python 3.11 cho FastAPI và CLIP trên CPU. Môi trường `backend/.venv-tn4` dùng Python 3.9 cùng PyTorch 1.10.2 và torchvision 0.11.3 của nhóm. Có thể đặt `XLAS_PY39` trỏ đến tệp Python của môi trường TN4 có sẵn. Cả hai bộ phát hiện dùng lại `tuong_thich.py` của nhóm. GLIP dùng `glip_chung.py` để ghép tên lớp, ánh xạ token và trả khung về hệ tọa độ ảnh gốc.

Mặc định mã và trọng số của tác giả nằm trong `backend/.resources/`. Có thể đặt `XLAS_HOME` là đường dẫn tuyệt đối khác trước khi cài và khi khởi động. Nếu Google Drive giới hạn số lượt tải, lấy ba tệp sau từ liên kết trong [resources.py](resources.py) hoặc sổ tay TN4.1 rồi đặt trực tiếp vào thư mục đó.

- `regionclip_pretrained-cc_rn50.pth`
- `rpn_lvis_866.pth`
- `coco_65_cls_emb.pth`

Chạy lại bộ cài để kiểm tra kích thước hoặc mã SHA-256 theo `chuan_bi.py`. Bộ cài giữ nguyên phiên bản [RegionCLIP](https://github.com/microsoft/RegionCLIP/tree/4b8513b56e24827e3d6468e1f2105869f35c2d0b) và [GLIP](https://github.com/microsoft/GLIP/tree/9dda9558c1ef59bb6cdc8e896e2bcab775a68ff0) của TN4. Sổ tay không tự mở cổng mạng công khai.

## Kết nối từ máy khác

Riêng `Backend_Web_Demo.ipynb` cần gói `Website-NPN.zip` khi dùng trên Colab. Để chạy cả ba mô hình trên T4 và kết nối trực tiếp với trang web, dùng `Colab_T4.ipynb` ở đầu tài liệu.

Sổ tay có thêm lựa chọn dùng Cloudflare Tunnel trên máy chủ cho phép mở đường hầm. Chủ máy cần cài `cloudflared` và đặt `use_tunnel = True` trước khi khởi động dịch vụ. Nhập mã bí mật dành riêng cho phiên này, sau đó dùng địa chỉ HTTPS và mã đó trong mục **Máy chủ riêng**. Lưu ý rằng địa chỉ này công khai trên Internet và ảnh đi qua bên trung gian. Chạy ô cuối để dừng cả đường hầm và dịch vụ. Chức năng này mặc định tắt và chưa được thử trên hạ tầng bên ngoài.

Nếu có quyền SSH vào máy GPU, có thể chuyển tiếp cổng qua SSH từ máy tính cá nhân. Lệnh minh họa dưới đây dùng một tên máy thay thế. Thay bằng tài khoản và máy thực tế của bạn.

```bash
ssh -N -L 127.0.0.1:8011:127.0.0.1:8011 nguoi_dung@may_gpu
```

Khi chạy website cục bộ, nhập cùng địa chỉ `http://127.0.0.1:8011`. Nếu cổng đang do dịch vụ khác sử dụng, chọn một cổng trống cho đầu máy cá nhân và sửa địa chỉ trong phòng thử nghiệm.

Nếu chủ máy đã có hạ tầng HTTPS riêng, dùng địa chỉ do họ cung cấp. Cấu hình máy chủ để chỉ cho phép nguồn trang và tên máy cụ thể. Đặt các biến môi trường sau qua cấu hình riêng của dịch vụ. Không ghi mã kết nối vào mã nguồn hoặc bản phát hành.

| Biến | Giá trị |
| --- | --- |
| `XLAS_ORIGINS` | Nguồn trang web, chẳng hạn `https://dtnghia2006.github.io`, không có đường dẫn hoặc dấu gạch chéo cuối. |
| `XLAS_HOSTS` | Tên máy chủ mà FastAPI nhận qua tiêu đề Host, chẳng hạn `api.example.org`. |
| `XLAS_TOKEN` | Mã kết nối do chủ máy cấp. Bắt buộc khi cấu hình một trong hai biến trên. |

Nếu có nhiều địa chỉ, ngăn cách bằng dấu phẩy. Máy chủ từ chối dấu sao đại diện. Hạ tầng HTTPS cần chuyển tiếp tiêu đề Authorization và Content-Length. Không triển khai mã máy chủ, trọng số hay nhật ký lên GitHub Pages.

## Hợp đồng API

`GET /trang-thai` không cần ảnh. Phản hồi có các trường `device`, `gpu`, `vram_mb`, `classes` và `models`. Trường `vram_mb` là tổng bộ nhớ tensor CUDA được ghi nhận khi nạp các mô hình, không phải bộ nhớ đỉnh khi chạy. Một mô hình chỉ có `ready: true` khi đã nạp thành công.

`POST /suy-luan` nhận biểu mẫu multipart với các trường sau.

| Trường | Nội dung |
| --- | --- |
| `image` | JPEG, PNG hoặc WebP, tối đa 12 MiB và 24 triệu điểm ảnh. |
| `models` | Mảng JSON, ví dụ `["clip","regionclip","glip"]`. Dùng `glip_a` nếu chọn bản A. |
| `labels` | Mảng JSON từ 1 đến 100 cụm từ, mỗi cụm tối đa 100 ký tự. RegionCLIP luôn dùng đúng 65 tên gốc trong [classes65.json](classes65.json). |
| `prompt` | Mẫu câu CLIP, mặc định `a photo of a {}.`. Tối đa 300 ký tự, chỉ có một vị trí `{}`. |
| `score` | Mức lọc sau dự đoán, mặc định 0,05. Điểm RegionCLIP có thể lớn hơn 1. |

Khi đặt mã kết nối, cả hai yêu cầu dùng tiêu đề `Authorization: Bearer <mã>`. CLIP giới hạn 75 token nội dung mỗi câu. GLIP giới hạn 256 token cho câu ghép. Nếu mô hình gặp lỗi hoặc chưa sẵn sàng, trường `results` trả lỗi riêng theo tên mô hình và giữ các kết quả thành công. Lỗi ảnh hoặc yêu cầu không hợp lệ dùng mã HTTP 4xx.

Mỗi lượt trả `width`, `height` sau khi chỉnh hướng EXIF và `results` theo tên mô hình. CLIP trả `labels` gồm tên, điểm cosine và xác suất. Hai bộ phát hiện trả `boxes` gồm nhãn, điểm và `box` dạng [x, y, rộng, cao] tính bằng pixel trên ảnh gốc, với gốc tọa độ ở góc trái trên. Thời gian `ms` tính riêng từng mô hình, bao gồm tiền xử lý và trao đổi với tiến trình con nếu có. Mỗi yêu cầu chạy lần lượt trên cùng một ảnh để hạn chế bộ nhớ đỉnh. Không dùng các thời gian này thay số đo trong báo cáo.

## Kiểm tra

Mở terminal thứ hai trong `web/`. Trên Windows dùng `& $py -B -X utf8` thay cho `backend/.venv/bin/python -B`, sau khi khai báo lại đường dẫn Python ở trên.

```bash
backend/.venv/bin/python -B -m unittest -v backend.test_service
backend/.venv/bin/python -B -m backend.verify_tn4
```

Lệnh đầu đối chiếu CLIP với dữ liệu tham chiếu và thử ảnh Birman, thứ tự 65 lớp, dữ liệu hỏng, nguồn trang và trường hợp thiếu mô hình. Chạy lệnh thứ hai khi các bộ phát hiện đã sẵn sàng. Thêm `--with-a` để đối chiếu cả 4c. Kiểm tra TN4 chạy lại ba ảnh COCO, lọc 65 lớp theo cách làm trong TN4.4 rồi so với từng khung đã lưu. Tiêu chí kiểm thử đề xuất cho phép lệch tối đa 2 pixel trên mỗi thành phần khung và 0,01 điểm. Tệp tham chiếu chỉ dùng trong kiểm thử.
