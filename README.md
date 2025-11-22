<<<<<<< HEAD
# Hướng dẫn cài đặt Python + Jupyter để học Python cho người mới
## 1. Clone repo này về máy tính của bạn:
```bash
git clone https://github.com/xiao-lamm/python-ipynb-series.git
cd python-ipynb-series
code .  # Mở VS Code (nếu dùng VS Code)
```
## 2. Cài đặt Python
1. Truy cập trang chủ: [https://www.python.org/downloads](https://www.python.org/downloads)  
2. Tải **phiên bản mới nhất** (khuyên dùng **Python 3.11** trở lên).  
3. Trong quá trình cài đặt:
   - Tick chọn **“Add Python to PATH”**  
   - Nhấn **“Install Now”**  

4. Kiểm tra cài đặt
- Mở **CMD** (Windows) hoặc **Terminal** (Mac/Linux), nhập:
```bash
python --version
```
Nếu hiển thị phiên bản Python --> cài thành công!


## 3. Cài đặt Jupyter Notebook
1. Mở CMD hoặc Terminal, gõ lệnh:
```bash
pip install notebook  # Cài notebook
pip install -U ipykernel  # Cài kernel cho các lệnh input
```
2. Sau khi cài xong, chạy Jupyter bằng lệnh: 
`bỏ qua bước này nếu sử dụng VS Code để chạy Jupyter`
```bash
jupyter-notebook
```
Trình duyệt sẽ tự mở giao diện Jupyter Notebook, nơi bạn có thể viết và chạy code Python từng dòng.
hoặc sử dụng trực tiếp trong VS Code
## 4. Cài đặt Jupyter trong Visual Studio Code
1. Tải VS Code tại https://code.visualstudio.com
    Mở VS Code → nhấn Ctrl + Shift + X để mở tab Extensions
    Cài các extension sau:
    - Python (Microsoft)
    - Jupyter (Microsoft)
2. Cách sử dụng:
    - Tạo file mới với đuôi .ipynb
    - Viết code và chạy từng ô bằng tổ hợp phím: 
        - Shift + Enter hoặc Ctrl + Enter
    - Xóa output: ALT + DELETE


# Phần Lộ trình học Python cơ bản:
## 1. Lộ trình học Python:
|  Bài        | Chủ đề chính                                            | Nội dung chính / Phần học chi tiết                                                                                                        |
| ----------- | --------------------------------------------------------| ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Bài 1**   | Giới thiệu Python                                       | Introduction to Python                                                                                                                    |
| **Bài 2**   | Cú pháp cơ bản (Basic Syntax)                           | Input and Output • Variables • Data Types • Operators                                                            |
| **Bài 3**   | Cấu trúc điều khiển (Control Flow)                      | `if`, `elif`, `else` • Loops (`for`, `while`) • `pass`, `break`, `continue` • Error Handling                                                          |
| **Bài 4**   | Hàm (Functions)                                         | Function Syntax • Parameters & Return • Recursion • Lambda Expressions (`lambda x`)                                                       |
| **Bài 5**   | Lập trình hướng đối tượng (OOP)                         | Classes and Objects • Constructors (`__init__`) • Destructors (`__del__`) • Access Modifiers • Encapsulation • Inheritance • Polymorphism |
| **Bài 6**   | Cấu trúc dữ liệu tích hợp (Built-in Data Structures)    | String Methods • Lists • Tuples • Dictionaries • Sets • Stacks and Queues                                                                 |
| **Bài 7**   | Danh sách (List) & Xử lý dữ liệu                        | Create, access, iterate, add/remove elements, advanced list operations                                                                    |
| **Bài 8**   | Xử lý chuỗi                                             | Slice, concatenate, search, format strings, string methods                                                                                |
| **Bài 9**   | Nhập & xuất file (File I/O)                             | Read/write text files, CSV files, basic data handling                                                                                     |
| **Bài 10**  | Module & Package                                        | Code organization, importing, and reusability in Python projects                                                                          |
| **Bài 11**  | Ngoại lệ & Gỡ lỗi nâng cao                              | Structured error handling, `try/except/finally`, raise, assert, debugging                                                                 |
| **Bài 12**  | Dự án mini (Mini Project)                               | Integrated application: mini calculator, student manager, or simple game                                                                  |

## 2. Quy tắc đặt tên:
1. Đặt tên bài học theo cấu trúc sau:
- Course\Bai`số bài`_`ChuDeChinh`.ipynb
- `số bài`: số lượng bài học
- `ChuDeChinh`: là tên chủ đề viết liền không dấu, in hoa chữ đầu tiên. Nếu bài học có nhiều hơn 1 chủ đề thì giữa các chủ đề là dấu `_`.
- Ví dụ:
  - Bài 1: Course\Bai1_GioiThieuPython.ipynb
  - Bài 2: Course\Bai2_CuPhapCoBan.ipynb
  - Bài 3: Course\Bai3_CauTrucDieuKhien.ipynb
  - Bài 6: Course\Bai6_CauTrucDuLieuTichHop.ipynb
2. Đặt tên bài tập thực hành theo cấu trúc sau:
- Exercise\Bai`số bài`_`ChuDeChinh`\_Practice`[part<01>[nếu có]]`.ipynb
- Ví dụ:
  - Bài tập bài 1: Exercise\Bai1_GioiThieuPython_Practice.ipynb
  - Bài tập bài 2: Exercise\Bai2_CuPhapCoBan_Practice.ipynb
  - Bài tập bài 3 phần 1: Exercise\Bai3_CauTrucDieuKhien_Practice01.ipynb
  - Bài tập bài 3 phần 2: Exercise\Bai3_CauTrucDieuKhien_Practice02.ipynb
=======
# python-ipynb-series
Python nhập môn
>>>>>>> 4cf0db9e62c49693dbdafc40dcdb972fa09f7aa5
