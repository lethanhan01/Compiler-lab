# Yêu Cầu Thực Hành Tuần 7

## Bài 1 (5 điểm)

Thêm cú pháp lệnh gán đồng thời nhiều biến vào KPL:

```text
x, y, ..., z := <Expression>, <Expression>, ..., <Expression>
```

- **(a)** Cài đặt phần phân tích cú pháp và phân tích ngữ nghĩa cho cú pháp này.
  - **Về ngữ nghĩa:** Bạn phải kiểm tra được rằng số biến bên trái phải bằng số biến bên phải; và mỗi biến bên trái phải có kiểu giống với kiểu của biểu thức tương ứng bên phải.
- **(b)** Viết chương trình `swap.kpl` hoán đổi giá trị hai biến dùng cú pháp bạn vừa xây dựng. Hãy test chương trình này với phần phân tích ngữ nghĩa bạn vừa cài đặt.

---

## Bài 2 (5 điểm)

Thêm cú pháp sau vào định nghĩa của `<Expression>` trong KPL:

```text
sum <Expression>, <Expression>, <Expression>, ..., <Expression>
```

- **Ý nghĩa:** Tính tổng của các `<Expression>` sau từ khóa `sum`.
- **Về ngữ nghĩa:** Bạn phải kiểm tra rằng tất cả các `<Expression>` sau `sum` đều trả về giá trị nguyên.
