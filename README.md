# KHAI PHÁ DỮ LIỆU CHẨN ĐOÁN BỆNH TIM
# 1. Giới thiệu chung
Dự án tập trung vào việc khai phá dữ liệu từ bộ dữ liệu chẩn đoán bệnh tim (HeartDiseaseTrain-Test.csv). Dự án sử dụng các kỹ thuật học máy và khai phá dữ liệu để tìm ra các mối liên hệ giữa các chỉ số sức khỏe (như độ tuổi, huyết áp, cholesterol, loại đau ngực,...) và nguy cơ mắc bệnh tim.
# 2. Mục tiêu chính
- Phân tích mối tương quan: Tìm hiểu cách các yếu tố sinh học và kết quả xét nghiệm ảnh hưởng đến khả năng mắc bệnh tim.
- Khám phá luật kết hợp: Sử dụng thuật toán Apriori để tìm ra các nhóm đặc điểm thường xuất hiện cùng nhau ở những người có nguy cơ cao.
- Phân cụm dữ liệu: Sử dụng thuật toán K-Means để nhóm các bệnh nhân có đặc điểm sức khỏe tương đồng, hỗ trợ việc phân loại và đưa ra phương pháp điều trị phù hợp.
- Tiền xử lý và chuẩn hóa: Chuyển đổi dữ liệu thô thành định dạng phù hợp cho các mô hình học máy.
# 3. Giải thích các bước thực
# Bước 1: Tải và khám phá dữ liệu:
Sử dụng thư viện pandas để đọc tệp CSV và hiển thị các dòng dữ liệu đầu tiên để hiểu cấu trúc và các cột thuộc tính.
# Bước 2: Tiền xử lý dữ liệu cho thuật toán Apriori:
- Tạo bản sao dữ liệu để xử lý riêng.
- Rời rạc hóa (Discretization): Chuyển các cột dữ liệu số (như age, resting_blood_pressure, cholestoral, Max_heart_rate) thành các nhóm phân loại (ví dụ: nhóm tuổi Trẻ, Trung niên, Cao tuổi).
- Mã hóa (Encoding): Sử dụng get_dummies để chuyển đổi các thuộc tính danh mục thành dạng Boolean (True/False) phục vụ cho việc khai phá luật kết hợp.
# Bước 3: Phân tích luật kết hợp (Apriori):
Tìm kiếm các tập phổ biến và rút ra các luật có ý nghĩa thống kê về bệnh lý tim mạch (đang được triển khai trong mã nguồn).
# Bước 4: Phân cụm (K-Means):
- Chuẩn hóa dữ liệu bằng StandardScaler.
- Sử dụng phương pháp PCA (Principal Component Analysis) để giảm chiều dữ liệu và trực quan hóa các cụm bệnh nhân.
- Đánh giá số lượng cụm tối ưu bằng chỉ số silhouette_score.
