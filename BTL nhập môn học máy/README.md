# Phân Loại Chủ Đề Văn Bản - Text Classification Project

## 📋 Giới thiệu

Dự án này thực hiện **phân loại chủ đề bài báo**  sử dụng nhiều thuật toán học máy khác nhau. Dự án được phát triển dưới dạng Jupyter Notebook để so sánh hiệu suất của các mô hình trên cùng một tập dữ liệu.

### 🎯 Mục tiêu
- So sánh hiệu suất của 5 thuật toán học máy: KNN, Naive Bayes, Decision Tree, SVM, Logistic Regression
- Thử nghiệm 3 phương pháp vector hóa: Bag-of-Words (BoW), TF-IDF, Sentence Embeddings
- Áp dụng kỹ thuật Ensemble: Voting Classifier và Stacking Classifier
- Tạo báo cáo đánh giá chi tiết với confusion matrix và các chỉ số metrics

## 📊 Dữ liệu

### Dataset Overview
- **Nguồn**: ArticlesApril2018.csv.xlsx
- **Kích thước gốc**: 1,324 bài báo
- **Sau xử lý**: 974 mẫu hợp lệ
- **Số chủ đề**: 36 loại chủ đề khác nhau

### Cấu trúc dữ liệu
```
- ID: Định danh duy nhất
- Author: Tác giả bài viết  
- Title: Tiêu đề bài viết (được sử dụng làm văn bản đầu vào)
- Category: Chủ đề/chuyên mục (được sử dụng làm nhãn)
- Date: Ngày xuất bản
- source: Nguồn bài viết
```

### Top 10 chủ đề phổ biến
1. OpEd (170 mẫu)
2. Metro (65 mẫu) 
3. Washington (62 mẫu)
4. Learning (58 mẫu)
5. Foreign (58 mẫu)
6. Business (57 mẫu)
7. Culture (50 mẫu)
8. National (48 mẫu)
9. Games (45 mẫu)
10. Well (41 mẫu)

## 🛠️ Công nghệ sử dụng

### Thuật toán học máy
- **KNN (K-Nearest Neighbors)**: Phân loại dựa trên k láng giềng gần nhất
- **Naive Bayes**: Dựa trên xác suất Bayes với giả định độc lập
- **Decision Tree**: Cây quyết định với entropy
- **SVM (Support Vector Machine)**: Máy vector hỗ trợ tuyến tính
- **Logistic Regression**: Hồi quy logistic với regularization

### Phương pháp vector hóa
- **Bag-of-Words (BoW)**: Đếm tần suất từ
- **TF-IDF**: Term Frequency-Inverse Document Frequency
- **Sentence Embeddings**: Sử dụng mô hình đa ngôn ngữ `paraphrase-multilingual-MiniLM-L12-v2`

### Ensemble Methods
- **Voting Classifier**: Kết hợp dự đoán bằng cách bỏ phiếu
- **Stacking Classifier**: Sử dụng meta-learner để kết hợp các mô hình base

## 📁 Cấu trúc dự án

```
BTL nhập môn học máy/
├── BTL.ipynb                     # Notebook chính chứa toàn bộ code
├── ArticlesApril2018.csv.xlsx    # Dataset gốc
├── README.md                     # File hướng dẫn này
├── model_comparison.csv          # Bảng so sánh kết quả (được tạo sau khi chạy)
├── accuracy_comparison.png       # Biểu đồ so sánh Accuracy (được tạo sau khi chạy)
├── f1_comparison.png             # Biểu đồ so sánh F1-score (được tạo sau khi chạy)
└── confmat_*.png                 # Ma trận nhầm lẫn cho từng mô hình (được tạo sau khi chạy)
```

## ⚙️ Yêu cầu hệ thống

### Phần mềm
- **Python**: >= 3.8
- **Jupyter Notebook** hoặc **Google Colab** (khuyến nghị)
- **RAM**: Tối thiểu 4GB (khuyến nghị 8GB+)

### Thư viện Python
```bash
pip install pandas numpy scikit-learn matplotlib seaborn tqdm emoji unidecode sentence-transformers
```

Hoặc cài đặt từng thư viện:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn tqdm emoji unidecode sentence-transformers
```

## 🚀 Hướng dẫn sử dụng

### Cách 1: Chạy trên Google Colab (Khuyến nghị)

1. **Upload dữ liệu lên Google Drive**
   - Tải file `ArticlesApril2018.csv.xlsx` lên Google Drive
   - Ghi nhớ đường dẫn file

2. **Mở notebook trên Colab**
   - Upload file `BTL.ipynb` lên Google Colab
   - Hoặc copy code từ notebook vào Colab

3. **Cập nhật đường dẫn dữ liệu**
   ```python
   FILE_PATH = "/content/drive/MyDrive/ArticlesApril2018.csv.xlsx"  # Thay đổi đường dẫn này
   ```

4. **Chạy từng cell theo thứ tự**
   - Cell 0: Cài đặt thư viện và import
   - Cell 1: Kết nối Drive và đọc dữ liệu
   - Các cell tiếp theo: Xử lý dữ liệu, huấn luyện mô hình

### Cách 2: Chạy trên máy local

1. **Cài đặt Jupyter Notebook**
   ```bash
   pip install jupyter notebook
   ```

2. **Khởi động Jupyter**
   ```bash
   jupyter notebook
   ```

3. **Mở file BTL.ipynb**
   - Đảm bảo file `ArticlesApril2018.csv.xlsx` cùng thư mục
   - Cập nhật đường dẫn trong code nếu cần

4. **Chạy từng cell** theo thứ tự từ trên xuống

## 📈 Quy trình xử lý dữ liệu

### 1. Khám phá dữ liệu (EDA)
- Phân tích phân phối các chủ đề
- Kiểm tra độ dài văn bản
- Xử lý lớp hiếm (gộp vào "OTHER" hoặc loại bỏ)

### 2. Tiền xử lý văn bản
- Chuẩn hóa chữ thường
- Loại bỏ URL, emoji
- Xử lý dấu câu và ký tự đặc biệt
- Hỗ trợ tiếng Việt có dấu

### 3. Vector hóa
- **BoW**: Đếm tần suất từ với n-gram (1,2)
- **TF-IDF**: Tính trọng số từ với n-gram (1,2)
- **Sentence Embeddings**: Sử dụng mô hình đa ngôn ngữ

### 4. Chia dữ liệu
- Tỷ lệ train/test: 80/20
- Stratified sampling để đảm bảo phân phối lớp
- Random state cố định để tái hiện kết quả

### 5. Huấn luyện và đánh giá
- Tối ưu tham số cho KNN bằng GridSearch
- Đánh giá trên 3 loại đặc trưng
- So sánh hiệu suất các mô hình

## 📊 Kết quả và đánh giá

### Metrics được sử dụng
- **Accuracy**: Độ chính xác tổng thể
- **Precision (weighted)**: Độ chính xác có trọng số
- **Recall (weighted)**: Độ bao phủ có trọng số  
- **F1-score (weighted)**: Điểm F1 có trọng số

### Output files
Sau khi chạy xong, các file sau sẽ được tạo:

1. **`model_comparison.csv`**: Bảng so sánh chi tiết tất cả mô hình
2. **`accuracy_comparison.png`**: Biểu đồ so sánh Accuracy
3. **`f1_comparison.png`**: Biểu đồ so sánh F1-score
4. **`confmat_*.png`**: Ma trận nhầm lẫn cho từng mô hình

### Cách đọc kết quả
- **Accuracy cao nhất**: Mô hình có độ chính xác tốt nhất
- **F1-score cao**: Mô hình cân bằng tốt giữa precision và recall
- **Confusion Matrix**: Cho thấy mô hình nhầm lẫn giữa các lớp nào

## 🔧 Tùy chỉnh và mở rộng

### Thay đổi tham số
```python
# Số lượng features tối đa
max_features = 30000

# N-gram range
ngram_range = (1,2)  # unigram và bigram

# Tỷ lệ train/test
test_size = 0.2

# Random state
RANDOM_STATE = 42
```

### Thêm mô hình mới
```python
# Ví dụ thêm Random Forest
from sklearn.ensemble import RandomForestClassifier
rf = RandomForestClassifier(n_estimators=100, random_state=RANDOM_STATE)
run_and_collect("Random Forest (TF-IDF)", rf, Xtr_tfidf, Xte_tfidf)
```

### Thay đổi dataset
1. Cập nhật đường dẫn file trong `FILE_PATH`
2. Điều chỉnh `TEXT_COL_HINT` và `LABEL_COL_HINT` nếu cần
3. Chạy lại notebook

## ⚠️ Lưu ý quan trọng

### Về hiệu suất
- **Sentence Embeddings** chậm nhất nhưng thường cho kết quả tốt nhất
- **BoW** nhanh nhất nhưng có thể kém chính xác
- **TF-IDF** cân bằng tốt giữa tốc độ và chất lượng

### Về bộ nhớ
- Dataset lớn có thể cần RAM >= 8GB
- Sentence Embeddings cần thêm ~2GB RAM
- Nên chạy trên Google Colab nếu máy yếu

### Về thời gian
- Toàn bộ quá trình: ~30-60 phút (tùy máy)
- Sentence Embeddings: ~10-15 phút
- Các mô hình khác: ~5-10 phút

## 🐛 Xử lý lỗi thường gặp

### Lỗi "Empty vocabulary"
```python
# Tự động xử lý trong code
# Giảm min_df và tắt bigram nếu cần
```

### Lỗi "Stratify failed"
```python
# Tự động chuyển sang chia không stratify
# Kiểm tra lớp hiếm (<2 mẫu)
```

### Lỗi kết nối Drive (Colab)
```python
# Chạy lại cell kết nối Drive
from google.colab import drive
drive.mount('/content/drive', force_remount=True)
```

## 📚 Tài liệu tham khảo

- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Sentence Transformers](https://www.sbert.net/)
- [Text Classification Tutorial](https://scikit-learn.org/stable/tutorial/text_analytics/working_with_text_data.html)

## 👥 Tác giả

**Người phát triển**: [Tên tác giả]  
**Email**: [email@example.com]  
**Ngày tạo**: [Ngày]  
**Phiên bản**: 1.0

## 📄 License

Dự án này được phát hành dưới [License type]. Xem file LICENSE để biết thêm chi tiết.

---