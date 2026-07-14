# BÁO CÁO PHÂN TÍCH VÀ SỬA LỖI LOGIC HỆ THỐNG THÊM SINH VIÊN

Tài liệu này phân tích chi tiết các lỗi logic nghiệp vụ trong mã nguồn API thêm sinh viên ban đầu và đưa ra phương án khắc phục, đáp ứng các quy tắc nghiệp vụ (Business Rules).

---

## PHẦN 1: BÁO CÁO PHÁT HIỆN LỖI LOGIC

### Lỗi 1: Thêm sinh viên vào lớp không tồn tại
* **Nguyên nhân lỗi:** Hệ thống tìm kiếm lớp học bằng hàm `next(...)`. Nếu không tìm thấy, biến `classroom` nhận giá trị `None`. Tuy nhiên, các điều kiện kiểm tra phía dưới đều viết dạng `if classroom and ...`. Khi `classroom` là `None`, toàn bộ các bước kiểm tra đều bị bỏ qua (bypass), dẫn tới việc sinh viên vẫn được tạo thành công và gắn vào một `class_id` ma.
* **Dữ liệu test:**
    ```json
    {
      "student_code": "SV003",
      "full_name": "Lê Văn Cường",
      "class_id": 999
    }
    ```
* **Kết quả thực tế:** Trả về mã lỗi `201 Created`, sinh viên được thêm vào danh sách với `class_id: 999`.
* **Kết quả mong đợi:** Trả về mã lỗi `404 Not Found` kèm thông báo `"Lớp học không tồn tại"`.
* **Đoạn code cần sửa:**
    Thêm đoạn kiểm tra lớp học ngay sau khi thực hiện tìm kiếm:
    ```python
    if not classroom:
        raise HTTPException(status_code=404, detail="Lớp học không tồn tại")
    ```

---

### Lỗi 2: Sai điều kiện kiểm tra số lượng tối đa của lớp học
* **Nguyên nhân lỗi:** Điều kiện kiểm tra hiện tại đang dùng toán tử lớn hơn: `len(current_students) > classroom["max_students"]`. 
    * Ví dụ: Lớp `FastAPI Basic` có `max_students = 2`. Hiện tại đã có 2 sinh viên. 
    * Khi thêm sinh viên thứ 3, `len(current_students)` bằng 2. Biểu thức `2 > 2` trả về `False`, do đó lỗi không bị chặn lại, khiến lớp học nhận quá số lượng quy định.
* **Dữ liệu test:**
    ```json
    {
      "student_code": "SV003",
      "full_name": "Lê Văn Cường",
      "class_id": 1
    }
    ```
* **Kết quả thực tế:** Trả về mã lỗi `201 Created`, lớp học nâng tổng số sinh viên lên 3 (vượt mức tối đa là 2).
* **Kết quả mong đợi:** Trả về mã lỗi `400 Bad Request` kèm thông báo `"Lớp học đã đủ số lượng"`.
* **Đoạn code cần sửa:**
    Sửa toán tử so sánh từ `>` thành `>=`:
    ```python
    if len(current_students) >= classroom["max_students"]:
        raise HTTPException(status_code=400, detail="Lớp học đã đủ số lượng")
    ```

---

### Lỗi 3: Kiểm tra trùng mã sinh viên bị sai phạm vi (Scope)
* **Nguyên nhân lỗi:** Nghiệp vụ yêu cầu mã sinh viên phải là **duy nhất trong toàn hệ thống**. Tuy nhiên, code cũ đang kiểm tra trùng mã kèm theo điều kiện cùng lớp: `if student["student_code"] == student_data.student_code and student["class_id"] == student_data.class_id`. Điều này khiến hệ thống chỉ chặn trùng mã nếu học chung lớp, còn nếu đăng ký mã đó ở lớp khác thì vẫn hợp lệ.
* **Dữ liệu test:**
    ```json
    {
      "student_code": "SV001", 
      "full_name": "Hoàng Thị Dung",
      "class_id": 2
    }
    ```
    *(Lưu ý: Mã `SV001` đã tồn tại ở lớp 1)*
* **Kết quả thực tế:** Hệ thống chạy qua phần check trạng thái (nếu lớp OPEN) và thêm thành công sinh viên `SV001` mới vào hệ thống.
* **Kết quả mong đợi:** Trả về mã lỗi `409 Conflict` kèm thông báo `"Mã sinh viên đã tồn tại"`.
* **Đoạn code cần sửa:**
    Loại bỏ điều kiện so sánh `class_id` trong generator tìm kiếm:
    ```python
    duplicated_student = next(
        (s for s in students if s["student_code"] == student_data.student_code),
        None
    )
    ```

---

## PHẦN 2: CÁC ĐIỂM ĐÃ KHẮC PHỤC TRONG SOURCE CODE

1. **Kiểm tra Lớp Tồn Tại:** Ném ra lỗi `404` lập tức nếu `classroom` là `None`.
2. **Kiểm tra Trạng thái Lớp:** Sửa thành `if classroom["status"] != "OPEN"` để chặn triệt để mọi trạng thái không phải mở (ví dụ: `CLOSED`, `PENDING`,...).
3. **Chặn Đầy Lớp:** Sử dụng `>=` bảo đảm khi số lượng hiện tại bằng số lượng tối đa thì không thể nhồi nhét thêm sinh viên.
4. **Bảo toàn Tính Duy Nhất của Mã Sinh Viên:** Quét toàn bộ danh sách `students` tổng để kiểm tra trùng mã, không phân biệt lớp học.