# 📦 Case Study: Phân tích giỏ hàng với Apriori

## 👥 Thông tin Nhóm
- **Nhóm:** 13
- **Thành viên:** 
  - Nguyễn Hà Phương
  - Dương Thị Hoài
- **Chủ đề:** Phân tích giỏ hàng – Market Basket Analysis
- **Dataset:** Online Retail (UCI Machine Learning Repository)

---

## 🎯 Mục tiêu
Mục tiêu của nhóm là:
> Ứng dụng Apriori và FP-Growth để khai phá luật kết hợp trong dữ liệu bán lẻ, từ đó xác định sản phẩm trung tâm theo **tần suất** và theo **giá trị doanh thu**, so sánh hai cách tiếp cận và đề xuất chiến lược kinh doanh dựa trên dữ liệu.

---

## 1. 💡 Ý tưởng & Feynman Style

### Apriori và FP-Growth dùng để làm gì?
Cả hai thuật toán đều giúp trả lời câu hỏi:
> *“Khách hàng thường mua những sản phẩm nào cùng nhau?”*

### Vì sao bài toán giỏ hàng phù hợp?
Mỗi hóa đơn có thể xem như một **giỏ hàng**. Việc phân tích nhiều giỏ hàng giúp phát hiện các mối quan hệ mua kèm có ý nghĩa.

### Ý tưởng cốt lõi (Feynman style)
- **Apriori:**  
  Nếu một nhóm sản phẩm hiếm khi được mua, thì mọi tập con lớn hơn của nó cũng hiếm → chỉ mở rộng từ các tập phổ biến.
- **FP-Growth:**  
  Nén dữ liệu giao dịch vào một cây (FP-Tree) để tìm tập phổ biến **mà không cần sinh tập ứng viên**, nhanh và hiệu quả hơn.


---

## 2. 🔄 Quy trình Thực hiện

1) Load & làm sạch dữ liệu  
2) Tạo ma trận giỏ hàng (basket matrix)  
3) Áp dụng thuật toán Apriori  
4) Trích xuất luật kết hợp  
5) Trực quan hóa kết quả  
6) Phân tích insight & đề xuất kinh doanh  

---

## 3. 🧹 Tiền xử lý Dữ liệu

### Các bước làm sạch chính
- Loại bỏ sản phẩm có mô tả rỗng
- Loại bỏ các giao dịch bị huỷ (InvoiceNo bắt đầu bằng `"C"`)
- Loại bỏ các dòng có số lượng âm
- Chỉ giữ lại các giao dịch hợp lệ

### Thống kê nhanh sau khi lọc
- **Số giao dịch sau lọc:** *(điền kết quả)*
- **Số sản phẩm duy nhất:** *(điền kết quả)*

Việc làm sạch dữ liệu giúp đảm bảo các luật sinh ra phản ánh đúng hành vi mua sắm thực tế của khách hàng.

---

## 4. ⚙️ Áp dụng Apriori

### Tham số sử dụng
- `min_support = 0.01`
- `metric = "lift"`
- `min_threshold = 1`
- `max_len = 3`

```python
from mlxtend.frequent_patterns import apriori, association_rules

frequent_itemsets = apriori(basket_df, min_support=0.002, use_colnames=True)
rules = association_rules(frequent_itemsets, metric="lift", min_threshold=1)
rules.sort_values("lift", ascending=False, inplace=True)
rules.head()
```
## 5. 📊 Trực quan hóa (Visualization)

Để làm rõ sự khác biệt giữa **sản phẩm trung tâm theo tần suất** và **sản phẩm trung tâm theo giá trị**, nhóm sử dụng các sơ đồ trực quan hóa dạng network graph.

### Hình 1: Network Graph – Hub theo tần suất
![Network Graph](images/netword2.png)

Biểu đồ thể hiện mối quan hệ mua cùng nhau giữa các sản phẩm dựa trên **luật kết hợp không trọng số**.  
Các node xuất hiện ở vị trí trung tâm là những sản phẩm tham gia nhiều luật nhất, tức **xuất hiện rất thường xuyên trong các giỏ hàng**.

Đặc điểm quan sát được:
- Nhiều sản phẩm giá rẻ, phụ kiện nhỏ
- Network dày, nhiều node → dễ gây nhiễu
- Phản ánh mức độ phổ biến, **chưa phản ánh giá trị kinh doanh**

---

### Hình 2: Network Graph – Hub theo giá trị (Weighted)
![Network Graph](images/netword.png)

Biểu đồ này được xây dựng từ **luật kết hợp có trọng số (weighted support)**, trong đó mỗi giao dịch được gán trọng số theo **giá trị hóa đơn**.

Đặc điểm nổi bật:
- Ít node trung tâm hơn nhưng liên kết chặt chẽ
- Các sản phẩm trung tâm thường là sản phẩm giá cao hoặc combo giá trị lớn
- Network tập trung vào **nơi doanh thu thực sự được tạo ra**

---

## 6. 🧠 Insight 

### Insight #1: Hub theo tần suất không đồng nghĩa với hub theo giá trị
Nhiều sản phẩm xuất hiện rất nhiều trong luật (hub theo tần suất) nhưng đóng góp rất ít vào tổng doanh thu. Đây thường là các sản phẩm rẻ, mua kèm.

---

### Insight #2: “Ngôi sao doanh thu” thường không ồn ào
Một số sản phẩm không xuất hiện nhiều trong luật nhưng lại đứng top khi xét theo **weighted support**. Đây là những sản phẩm mang lại giá trị kinh doanh lớn dù tần suất không cao.

---

### Insight #3: Network theo giá trị giúp giảm nhiễu
So với network theo tần suất, network theo giá trị có cấu trúc gọn hơn, giúp dễ dàng nhận diện nhóm sản phẩm sinh lợi thay vì bị phân tán bởi các sản phẩm phổ biến nhưng giá trị thấp.

---

### Insight #4: Cross-selling theo giá trị hiệu quả hơn theo tần suất
Nếu chỉ dựa vào tần suất, hệ thống gợi ý thường dẫn khách hàng tới các sản phẩm rẻ tiền. Khi dựa trên hub theo giá trị, gợi ý mua thêm có xu hướng làm tăng **giá trị đơn hàng trung bình**.

---

### Insight #5: Sản phẩm trung tâm nên được định nghĩa lại theo góc nhìn kinh doanh
Sản phẩm trung tâm không nên chỉ là sản phẩm xuất hiện nhiều nhất, mà nên là sản phẩm **đóng vai trò then chốt trong việc tạo doanh thu và lợi nhuận**.

---

## 7. 🏪 Kết luận & Đề xuất Kinh doanh

Từ phân tích Value-based Product Hub, nhóm đề xuất:

- **Bố trí hàng hóa:**  
  Ưu tiên trưng bày các sản phẩm hub theo giá trị ở vị trí trung tâm cửa hàng hoặc trang chủ website.

- **Cross-selling:**  
  Gợi ý mua thêm dựa trên các luật có **weighted support / weighted lift cao**, thay vì chỉ dựa vào support thông thường.

- **Chiến lược marketing:**  
  Tập trung quảng bá các combo hoặc sản phẩm “trầm nhưng chất” – ít xuất hiện nhưng mang lại doanh thu lớn.

Cách tiếp cận này giúp doanh nghiệp chuyển từ “bán nhiều” sang “bán hiệu quả”.

---

## 8. 🔗 Link Code & Notebook

- **Notebook phân tích Value-based Product Hub:**  
- nhom13.ipynb

- **GitHub Repository:**  
 [ *(link repository tại đây)*](https://github.com/Duonghoai247205/shopping_cart_advanced_analysis.git)

---

## 9. 🎤 Slide trình bày

- **Link Slide trình bày:**

---

> **Tổng kết:**  
Phân tích giỏ hàng theo tần suất giúp hiểu hành vi mua phổ biến, nhưng phân tích theo giá trị mới giúp tối ưu doanh thu.  
**Sản phẩm trung tâm thực sự là sản phẩm tạo ra giá trị lớn nhất, không phải sản phẩm xuất hiện nhiều nhất.**
