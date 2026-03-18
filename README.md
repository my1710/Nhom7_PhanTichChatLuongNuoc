# 🚰 PHÂN TÍCH CHẤT LƯỢNG NƯỚC BẰNG DATA MINING

## 📌 Giới thiệu
Dự án này tập trung vào việc phân tích và đánh giá chất lượng nước dựa trên các chỉ số hóa học và vật lý. Mục tiêu chính là xác định liệu nguồn nước có thể sử dụng cho mục đích sinh hoạt (uống được) hay không.

Đề tài áp dụng các kỹ thuật trong khai phá dữ liệu (Data Mining) và học máy (Machine Learning) nhằm khai thác tri thức từ dữ liệu, phát hiện các quy luật tiềm ẩn và xây dựng mô hình dự đoán.

---

## 🎯 Mục tiêu
- Phân tích đặc điểm và cấu trúc của dữ liệu chất lượng nước  
- Khám phá mối quan hệ giữa các chỉ số môi trường  
- Xây dựng mô hình dự đoán khả năng nước uống được  
- Phát hiện các quy luật tiềm ẩn trong dữ liệu  
- Hỗ trợ đánh giá và dự báo chất lượng nước trong thực tế  

---

## 📊 Dữ liệu
- Nguồn: Kaggle – Water Quality Dataset  
- File sử dụng: `water_potability.csv`  

### 🔑 Các thuộc tính chính:
- **pH**: Độ axit/kiềm của nước  
- **Hardness**: Độ cứng  
- **Solids**: Tổng chất rắn hòa tan  
- **Chloramines**: Chất khử trùng  
- **Sulfate**: Nồng độ sulfate  
- **Conductivity**: Độ dẫn điện  
- **Organic_carbon**: Hàm lượng carbon hữu cơ  
- **Trihalomethanes**: Hợp chất hóa học phát sinh khi khử trùng  
- **Turbidity**: Độ đục  
- **Potability**: Nhãn (1: uống được, 0: không uống được)  

---

## ⚙️ Tiền xử lý dữ liệu
- Xử lý dữ liệu thiếu bằng phương pháp thay thế giá trị trung bình  
- Chuẩn hóa dữ liệu để đưa về cùng thang đo  
- Phát hiện và xử lý giá trị ngoại lai  
- Kiểm tra và phân tích mất cân bằng lớp  

---

## 🔍 Phân tích dữ liệu khám phá (EDA)
- Phân tích phân bố các biến bằng histogram  
- Phân tích tương quan bằng heatmap  
- So sánh đặc điểm giữa nước uống được và không uống được  

👉 **Nhận xét:**
- Dữ liệu có hiện tượng mất cân bằng lớp  
- Các biến có tương quan thấp → cần mô hình học máy để khai thác quan hệ phức tạp  

---

## 🧠 Phương pháp sử dụng

### 1. Luật kết hợp (Apriori)
- Rời rạc hóa dữ liệu thành các mức: Thấp – Trung bình – Cao  
- Áp dụng thuật toán Apriori để tìm luật kết hợp  

👉 **Kết quả:**
- Phát hiện các mối quan hệ giữa các chỉ số chất lượng nước  
- Một số chỉ số có xu hướng xuất hiện cùng nhau  

---

### 2. Phân cụm (K-Means)
- Chuẩn hóa dữ liệu trước khi phân cụm  
- Sử dụng phương pháp Elbow để chọn số cụm  

👉 **Kết quả:**
- Phân nhóm các nguồn nước  
- Nhận diện các nhóm có nguy cơ ô nhiễm  

---

### 3. Phân lớp (Classification)

**Các mô hình sử dụng:**
- Logistic Regression  
- Random Forest  

👉 **Đánh giá bằng:**
- Precision  
- Recall  
- F1-score  
- PR-AUC  

---

### 4. Học bán giám sát
- Áp dụng Label Spreading  
- Sử dụng khi dữ liệu thiếu nhãn  

---

### 5. Hồi quy
- Sử dụng Random Forest Regressor  
- Dự đoán các chỉ số chất lượng nước  

---

## 📈 Kết quả và Insight
- Không có một biến đơn lẻ nào quyết định chất lượng nước  
- Cần kết hợp nhiều đặc trưng để dự đoán  
- Random Forest cho hiệu quả tốt hơn Logistic Regression  
- Một số chỉ số như **Solids** và **Turbidity** có ảnh hưởng lớn  
- Bài toán có độ phức tạp cao do dữ liệu chồng lấn giữa các lớp  

---

## 🧪 Công nghệ sử dụng
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  
- Google Colab  

---

## 📂 Cấu trúc thư mục
- ├── WaterQuality.ipynb # Notebook chính
- ├── water_potability.csv # Dữ liệu
- ├── BTL_Data.pdf # Báo cáo chi tiết
- └── README.md # File mô tả dự án

--
## 🚀 Hướng dẫn chạy

```bash
git clone https://github.com/username/repo.git
cd repo
```
 - Mở notebook: jupyter notebook
 = Hoặc chạy trực tiếp trên Google Colab.

 ---
## 🔮 Hướng phát triển
- Tối ưu tham số mô hình
- Áp dụng các mô hình học sâu
- Sử dụng SHAP để giải thích mô hình
- Xây dựng hệ thống dự đoán trực tuyến

---
## 👨‍💻 Nhóm thực hiện
- Phạm Thị Ngọc Thanh
- Đinh Mai Phương
- Phạm Văn Trà
- Trịnh Kiều Trinh

---
## 📜 Ghi chú
Dự án phục vụ mục đích học tập và nghiên cứu.

---
## Demo thành quả

<p align="center">
  <img src="github/ImgRealsuit/Screenshot 2026-03-18 at 22.22.52.png" width="300"/>
  <img src="github/ImgRealsuit/Screenshot 2026-03-18 at 22.23.02.png" width="300"/>
</p>

<p align="center">
  <img src="github/ImgRealsuit/Screenshot 2026-03-18 at 22.23.14.png" width="300"/>
  <img src="github/ImgRealsuit/Screenshot 2026-03-18 at 22.23.27.png" width="300"/>
</p>

<p align="center">
  <img src="github/ImgRealsuit/Screenshot 2026-03-18 at 22.23.41.png" width="300"/>
  <img src="github/ImgRealsuit/Screenshot 2026-03-18 at 22.23.59.png" width="300"/>
</p>

<p align="center">
  <img src="github/ImgRealsuit/Screenshot 2026-03-18 at 22.24.15.png" width="300"/>
  <img src="github/ImgRealsuit/Screenshot 2026-03-18 at 22.24.31.png" width="300"/>
</p>

<p align="center">
  <img src="github/ImgRealsuit/Screenshot 2026-03-18 at 22.24.44.png" width="300"/>
</p>

