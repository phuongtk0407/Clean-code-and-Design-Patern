# 🧹 Clean Code & 🎯 Design Patterns

## 1. Giới thiệu
Tài liệu này được sử dụng để ghi chú kiến thức về **Clean Code** và **Design Patterns** trong quá trình học và áp dụng vào dự án thực tế.

---

## 2. Clean Code

### 2.1. Nguyên tắc cơ bản
- [ ] **Đặt tên dễ hiểu**
- [ ] **Hàm ngắn gọn**
- [ ] **Tránh lặp lại code (DRY)**
- [ ] **Single Responsibility Principle (SRP)**
- [ ] **Code tự giải thích**
- [ ] **Comment hợp lý, không thừa**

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
