# KMines Solver - Kế hoạch học và triển khai

## Mục tiêu
Anh sẽ tự viết code giải game KMines, học từ dễ đến khó. Mỗi giai đoạn đều có kết quả nhìn thấy được để có động lực tiếp tục.

---

## Lộ trình 8 giai đoạn

### Giai đoạn 1: Hello KMines
**Mục tiêu:** Tìm cửa sổ KMines đang mở và in ra thông tin

**Kết quả mong đợi:**
```
Found KMines window!
  Window ID: 0x4600003
  Position: (100, 200)
  Size: 400 x 500
```

**Kiến thức cần học:**
- Cách Linux/X11 quản lý cửa sổ
- Thư viện `python-xlib` hoặc lệnh `xdotool`

**File:** `src/capture.py` (hàm `find_kmines_window()`)

---

### Giai đoạn 2: Chụp hình
**Mục tiêu:** Chụp screenshot cửa sổ KMines và lưu thành file

**Kết quả mong đợi:**
- File `screenshot.png` chứa ảnh cửa sổ game

**Kiến thức cần học:**
- Thư viện `Pillow` hoặc `pyscreenshot`
- Cách crop ảnh theo tọa độ

**File:** `src/capture.py` (hàm `capture_window()`)

---

### Giai đoạn 3: Nhận diện lưới
**Mục tiêu:** Xác định vùng bảng chơi và chia thành các ô

**Kết quả mong đợi:**
- Ảnh `debug_grid.png` với các ô được đánh dấu viền
- In ra: "Board size: 9x9, Cell size: 32x32 pixels"

**Kiến thức cần học:**
- OpenCV cơ bản: đọc ảnh, vẽ hình
- Edge detection hoặc color detection

**File:** `src/board_parser.py` (hàm `detect_grid()`)

---

### Giai đoạn 4: Đọc trạng thái ô
**Mục tiêu:** Phân biệt các loại ô: chưa mở, số 1-8, cờ, trống

**Kết quả mong đợi:**
```
Board state:
  -1 -1 -1 -1 -1 -1 -1 -1 -1
  -1 -1 -1 -1 -1 -1 -1 -1 -1
  -1 -1  1  1  1 -1 -1 -1 -1
  -1 -1  1  0  1 -1 -1 -1 -1
  -1 -1  1  1  1 -1 -1 -1 -1
  ...
(-1 = chưa mở, 0 = trống, 1-8 = số)
```

**Kiến thức cần học:**
- Template matching với OpenCV
- Hoặc nhận diện màu sắc đặc trưng

**File:** `src/board_parser.py` (hàm `classify_cell()`, `parse_board()`)

---

### Giai đoạn 5: Solver đơn giản (Rule-based)
**Mục tiêu:** Tìm các ô chắc chắn an toàn hoặc chắc chắn là mìn

**Kết quả mong đợi:**
```
Analysis:
  Safe cells: [(2, 5), (3, 6), (4, 5)]
  Mine cells: [(1, 3)]
  Uncertain: 45 cells
```

**Kiến thức cần học:**
- Logic cơ bản của Minesweeper:
  - Nếu ô số N có đúng N ô chưa mở xung quanh → tất cả là mìn
  - Nếu ô số N đã có N cờ xung quanh → các ô còn lại an toàn

**File:** `src/solver.py` (hàm `find_safe_moves()`, `find_mines()`)

---

### Giai đoạn 6: Auto-click
**Mục tiêu:** Click chuột vào ô trên game thật

**Kết quả mong đợi:**
- Chạy script → game thực sự được click!
- Click trái để mở ô
- Click phải để cắm cờ

**Kiến thức cần học:**
- `pyautogui` hoặc `xdotool`
- Tính toán tọa độ pixel từ vị trí ô

**File:** `src/clicker.py`

---

### Giai đoạn 7: Vòng lặp hoàn chỉnh
**Mục tiêu:** Ghép tất cả thành bot tự chơi

**Kết quả mong đợi:**
- Chạy `python -m src.main`
- Bot tự động: chụp → phân tích → click → lặp lại
- Dừng khi thắng hoặc thua

**Luồng hoạt động:**
```
while game_not_over:
    screenshot = capture_window()
    board = parse_board(screenshot)
    
    if is_game_over(board):
        break
    
    safe_cells, mine_cells = solve(board)
    
    for cell in mine_cells:
        right_click(cell)  # Cắm cờ
    
    for cell in safe_cells:
        left_click(cell)   # Mở ô
    
    sleep(0.1)  # Đợi animation
```

**File:** `src/main.py`

---

### Giai đoạn 8: CSP Solver (Nâng cao)
**Mục tiêu:** Solver thông minh hơn, xử lý được các trường hợp khó

**Kết quả mong đợi:**
- Bot thắng được nhiều game hơn
- Xử lý được trường hợp không có nước đi chắc chắn

**Kiến thức cần học:**
- Constraint Satisfaction Problem (CSP)
- Tính xác suất

**File:** `src/solver.py` (nâng cấp)

---

## Cấu trúc thư mục

```
KMines_Solve/
├── src/
│   ├── __init__.py
│   ├── main.py           # Giai đoạn 7
│   ├── capture.py        # Giai đoạn 1, 2
│   ├── board_parser.py   # Giai đoạn 3, 4
│   ├── solver.py         # Giai đoạn 5, 8
│   └── clicker.py        # Giai đoạn 6
├── templates/            # Mẫu ảnh các ô (tạo ở giai đoạn 4)
├── tests/
├── requirements.txt
├── PLAN.md              # File này
└── README.md
```

---

## Tiến độ

| Giai đoạn | Tên | Trạng thái |
|-----------|-----|------------|
| 1 | Hello KMines | ⬜ Chưa bắt đầu |
| 2 | Chụp hình | ⬜ Chưa bắt đầu |
| 3 | Nhận diện lưới | ⬜ Chưa bắt đầu |
| 4 | Đọc trạng thái ô | ⬜ Chưa bắt đầu |
| 5 | Solver đơn giản | ⬜ Chưa bắt đầu |
| 6 | Auto-click | ⬜ Chưa bắt đầu |
| 7 | Vòng lặp hoàn chỉnh | ⬜ Chưa bắt đầu |
| 8 | CSP Solver | ⬜ Chưa bắt đầu |

---

## Môi trường

- **OS:** ArchLinux
- **Python:** 3.14.2
- **Display:** X11
- **Game:** KMines 4.0.25121

## Dependencies

```txt
python-xlib>=0.33       # Tương tác X11 (Giai đoạn 1)
Pillow>=10.0.0          # Chụp/xử lý ảnh (Giai đoạn 2)
opencv-python>=4.8.0    # Xử lý ảnh nâng cao (Giai đoạn 3, 4)
numpy>=1.24.0           # Tính toán (Giai đoạn 3+)
pyautogui>=0.9.53       # Điều khiển chuột (Giai đoạn 6)
```

---

## Bắt đầu từ đâu?

**Giai đoạn 1: Hello KMines**

Câu hỏi đầu tiên cần trả lời:
> "Làm sao để tìm cửa sổ KMines trong danh sách các cửa sổ đang mở?"

Gợi ý: Thử chạy lệnh này trong terminal:
```bash
xdotool search --name "KMines"
```

Hoặc tìm hiểu thư viện `python-xlib`.
