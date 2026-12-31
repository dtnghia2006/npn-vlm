# Thị giác và ngôn ngữ · NPN

[Đọc đồ án](https://dtnghia2006.github.io/npn-vlm/) · [Mở Colab](https://colab.research.google.com/github/dtnghia2006/npn-vlm/blob/main/Colab_T4.ipynb) · [Phòng thử nghiệm](https://dtnghia2006.github.io/npn-vlm/#lab/google)

Đăng nhập Google rồi bấm **Run all**. Notebook chọn GPU T4 và tải các mô hình trong phiên của bạn. Khi máy ảo sẵn sàng, chọn ảnh ở ô cuối. Nếu trình duyệt chặn khung nhúng, bấm **Mở phòng thử nghiệm · T4** rồi xác nhận ảnh ở ô cuối.

Giữ tab Colab mở trong khi thử ảnh. Khi dùng xong, chọn **Runtime → Disconnect and delete runtime** để dừng GPU. Hạn mức và loại GPU phụ thuộc tài khoản và [tài nguyên của Colab](https://research.google.com/colaboratory/faq.html).

[Thử ảnh riêng trên Colab](https://colab.research.google.com/github/dtnghia2006/npn-vlm/blob/main/Colab_Anh.ipynb) để chạy CLIP ban đầu với ảnh vệ tinh, X-quang xương hoặc kiểm tra ảnh lạ. Chỉ dùng ảnh đã ẩn thông tin cá nhân. Kết quả phục vụ học tập, không dùng cho chẩn đoán.

Bản công bố gồm website tĩnh, báo cáo, slide và hai notebook mẫu. Notebook dùng CLIP ViT-B/32, RegionCLIP và GLIP-T(B). CLIP và GLIP nhận nhãn tiếng Anh do người dùng nhập. RegionCLIP dùng 65 lớp COCO.
