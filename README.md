# 🧹 Clean Code & 🎯 Design Patterns

## 1. Giới thiệu
Tài liệu này được sử dụng để ghi chú kiến thức về **Clean Code** và **Design Patterns** trong quá trình học và áp dụng vào dự án thực tế.

---

## 2. Clean Code

### 2.1. Nguyên tắc cơ bản
- [ ] **Code Structure:**
    <img width="558" height="436" alt="image" src="https://github.com/user-attachments/assets/2d4c25c2-374a-4682-b7ae-fb5ab66fdc5f" />

- [ ] **Đặt tên dễ hiểu**
      <img width="895" height="465" alt="image" src="https://github.com/user-attachments/assets/73148823-fea2-4ba9-8680-5bdba2e8237c" />

- [ ] **Hàm ngắn gọn**
      <img width="1006" height="467" alt="image" src="https://github.com/user-attachments/assets/17e30fea-37e6-4594-aead-1a1e026f121a" />

- [ ] **Tránh lặp lại code (DRY)**
- [ ] **Fomatting**
      <img width="875" height="442" alt="image" src="https://github.com/user-attachments/assets/0600b33c-4c73-4326-9346-9076c36a95f8" />

- [ ] **Code tự giải thích**
- [ ] **Comment hợp lý, không thừa**
      <img width="677" height="458" alt="image" src="https://github.com/user-attachments/assets/704e8503-19cd-47dd-950c-cbb55d8c2ba9" />


### 2.2. Quy tắc đặt tên
- [ ] Tên biến: 
- [ ] Tên hàm: 
- [ ] Tên class/module: 
- [ ] Tên file: 

### 2.3. Tổ chức hàm
- [ ] Mỗi hàm chỉ làm **một việc**
- [ ] Thứ tự đọc từ trên xuống như câu chuyện
- [ ] Tránh quá nhiều tham số

### 2.4. Format & Convention
- [ ] Thụt lề, khoảng trắng
- [ ] Quy tắc dấu ngoặc `{}` 
- [ ] Sắp xếp import/include
- [ ] Quy tắc dòng trống

### 2.5. Kiểm soát độ phức tạp
- [ ] Tránh `if` lồng nhau sâu
- [ ] Sử dụng **early return**
- [ ] Trích xuất hàm nhỏ khi logic dài

### 2.6. Unit Test & Review
- [ ] Viết test cho hàm quan trọng
- [ ] Code review theo checklist

---

## 3. Design Patterns

### 3.1. Phân loại
- **Creational (Khởi tạo)**
  - [ ] Singleton
  - [ ] Factory Method
  - [ ] Abstract Factory
  - [ ] Builder
  - [ ] Prototype

- **Structural (Cấu trúc)**
  - [ ] Adapter
  - [ ] Bridge
  - [ ] Composite
  - [ ] Decorator
  - [ ] Facade
  - [ ] Flyweight
  - [ ] Proxy

- **Behavioral (Hành vi)**
  - [ ] Chain of Responsibility
  - [ ] Command
  - [ ] Interpreter
  - [ ] Iterator
  - [ ] Mediator
  - [ ] Memento
  - [ ] Observer
  - [ ] State
  - [ ] Strategy
  - [ ] Template Method
  - [ ] Visitor

### 3.2. Mẫu Ghi Chú Mỗi Pattern
Ví dụ:
#### Pattern: Singleton
- **Mục đích**: Đảm bảo chỉ có một instance duy nhất của class và cung cấp điểm truy cập toàn cục.
- **Khi sử dụng**: Khi cần quản lý tài nguyên chung (config, logger).
- **Ưu điểm**:
  - Dễ quản lý trạng thái dùng chung
- **Nhược điểm**:
  - Khó test (vì trạng thái toàn cục)
  - Dễ lạm dụng
- **Ví dụ code**:
```c
static Singleton* instance = NULL;

Singleton* getInstance() {
    if (instance == NULL) {
        instance = malloc(sizeof(Singleton));
    }
    return instance;
}
