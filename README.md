# Network Scanner (Python)

Oddiy IP/port skaner — kichik tarmoqlar uchun tezkor inventarizatsiya va ochiq portlarni aniqlash vositasi.

## Tarkib
- `scanner.py` — Python skripti (socket + threading)
- `README.md` — ushbu hujjat

## Talablar
- Python 3.8+
- (ixtiyoriy) virtualenv

## Qanday ishlatish
```bash
# IP diapazon: 192.168.1.1-50 va portlar: 20-1024
python3 scanner.py 192.168.1.1-50 20-1024
