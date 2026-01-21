# KMines Solver

Chương trình tự động giải game KMines trên ArchLinux.

## Tính năng

- Tự động nhận diện bảng chơi từ screenshot
- Sử dụng thuật toán CSP + Probability để tìm nước đi tối ưu
- Tự động click chuột để thực hiện nước đi

## Cài đặt

```bash
# Cài dependencies
pip install -r requirements.txt

# Hoặc sử dụng virtual environment
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Sử dụng

```bash
# Mở KMines trước
kmines &

# Chạy solver
python -m src.main
```

## Cấu trúc project

```
KMines_Solve/
├── src/
│   ├── __init__.py
│   ├── main.py           # Entry point
│   ├── capture.py        # Chụp màn hình
│   ├── board_parser.py   # Nhận diện bảng
│   ├── solver.py         # Thuật toán giải
│   └── clicker.py        # Điều khiển chuột
├── templates/            # Mẫu ảnh
├── tests/                # Unit tests
├── requirements.txt
├── PLAN.md              # Kế hoạch chi tiết
└── README.md
```

## Yêu cầu hệ thống

- Python 3.10+
- KMines (KDE Minesweeper)
- X11 display server

## License

MIT
