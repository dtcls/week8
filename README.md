# Đồ án: Phân khúc khách hàng bằng Machine Learning

## 1. Thành viên tham gia
* **Họ và tên:** Lê Văn Sang
* **MSSV:** 24022439

## 2. Giới thiệu Bài toán
Sử dụng các thuật toán học máy không giám sát (Unsupervised Learning) để phân tích tập dữ liệu khách hàng. Mục tiêu là xác định các nhóm khách hàng khác nhau dựa trên hành vi chi tiêu và thu nhập hàng năm, từ đó giúp doanh nghiệp đưa ra chiến lược marketing phù hợp.

## 3. Phương pháp thực hiện
* **Tiền xử lý:** Xử lý dữ liệu khuyết thiếu, chuẩn hóa dữ liệu (StandardScaler).
* **Thuật toán sử dụng:**
    * **K-means Clustering:** Sử dụng phương pháp Elbow để tìm số cụm $k$ tối ưu.
    * **Hierarchical Clustering:** Vẽ Dendrogram để quan sát cấu trúc phân cấp.
    * **Expectation-Maximization (GMM):** So sánh hiệu năng với K-means.
* **Công cụ:** Python (Pandas, Scikit-learn, Matplotlib, Seaborn).

## 4. Kết quả đạt được
* Phân loại thành công tập khách hàng thành [X] nhóm (ví dụ: Nhóm tiết kiệm, Nhóm chịu chi, Nhóm trung lưu...).
* Hệ thống hóa mã nguồn và báo cáo trên GitHub.
* Hình ảnh trực quan hóa các cụm dữ liệu rõ ràng.

