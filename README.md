## 📌 Giới thiệu đề tài
Dự án tập trung vào việc ứng dụng kiến trúc mạng nơ-ron tích chập (CNN) biến thể ResNet18 kết hợp với kỹ thuật Học chuyển giao (Transfer Learning) để giải quyết bài toán phân loại nhị phân giữa chó và mèo.
Việc sử dụng ResNet18 giúp khắc phục hiện tượng tiêu tan đạo hàm (vanishing gradient) khi huấn luyện các mạng nơ-ron sâu nhờ vào cơ chế "kết nối tắt" (skip connections).
## 🛠 Môi trường thực hiện
    + Hạ tầng: Kaggle Kernel (GPU Tesla T4x2, ~30GB RAM).
    + Ngôn ngữ: Python 3.12.12
    + Thư viện chính: PyTorch, Torchvision, Matplotlib, CUDA.
## 📊 Dữ liệu nghiên cứu
    Nguồn: Bộ dữ liệu "Dog and Cat Classification" từ Kaggle.
    Số lượng: 24.998 ảnh (12.499 ảnh mỗi lớp - trạng thái cân bằng 50/50).
    Tiền xử lý:
        Chia tập dữ liệu theo tỷ lệ: 90% Train / 5% Validation / 5% Test10.
        Chuẩn hóa kích thước ảnh về 224 x 224 pixels để phù hợp với yêu cầu của ResNet18.
        Sử dụng các kỹ thuật tăng cường dữ liệu (Augmentation) như RandomResizedCrop để tăng khả năng tổng quát hóa.
## 🏗 Kiến trúc mô hình & Chiến lược huấn luyện
    Kiến trúc: ResNet18 pre-trained trên tập ImageNet.
    Chiến lược: Đóng băng (Frozen) các lớp tích chập ban đầu và chỉ tinh chỉnh (Fine-tune) các lớp kết nối đầy đủ (Fully Connected) để tối ưu cho bài toán cụ thể.
    Tham số huấn luyện:
        Hàm mất mát: CrossEntropyLoss.
        Bộ tối ưu hóa: Stochastic Gradient Descent (SGD) với learning   rate = 0.001 và momentum = 0.9.
        Số lượng Epoch: 10.
## 🚀 Kết quả đạt được
Mô hình đạt hiệu năng rất cao và ổn định trên tập dữ liệu kiểm thử (1.250 mẫu):
    Accuracy: 98%.
    Precision: 0.9839.
    Recall: 0.9808.
    F1-score: 0.9824.
Mô hình cho thấy khả năng hội tụ nhanh (chỉ sau 3 Epoch đầu) và không xảy ra hiện tượng quá khớp (Overfitting)