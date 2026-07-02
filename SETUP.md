# Hướng dẫn cài đặt Telegram CI/CD Notifications

## Bước 1: Tạo Telegram Bot

1. Mở Telegram, tìm **@BotFather**
2. Gửi lệnh `/newbot`
3. Đặt tên bot (ví dụ: `MyProject CI Bot`)
4. Đặt username bot (phải kết thúc bằng `bot`, ví dụ: `myproject_cicd_bot`)
5. BotFather sẽ trả về **Bot Token** dạng: `123456789:ABCdefGHI...` → Lưu lại

## Bước 2: Lấy Chat ID của Group

1. Thêm bot vào Telegram group của bạn
2. Gửi bất kỳ tin nhắn nào trong group
3. Mở trình duyệt, truy cập URL sau (thay `<BOT_TOKEN>` bằng token thật):
   ```
   https://api.telegram.org/bot<BOT_TOKEN>/getUpdates
   ```
4. Tìm trường `"chat":{"id":...}` — đó là **Chat ID** (thường là số âm với group, ví dụ: `-1001234567890`)

## Bước 3: Thêm Secrets vào GitHub

1. Vào repo GitHub → **Settings** → **Secrets and variables** → **Actions**
2. Thêm 2 secrets:
   - `TELEGRAM_BOT_TOKEN` = token lấy từ BotFather
   - `TELEGRAM_CHAT_ID` = chat ID của group (kể cả dấu `-`)

## Bước 4: Tuỳ chỉnh workflow

Mở file `.github/workflows/ci-cd.yml`, tìm các comment `── Tuỳ chỉnh ──` và thay lệnh build/test/deploy phù hợp với project của bạn.

## Ví dụ tin nhắn nhận được

```
✅ SUCCESS
Deploy lên production thành công 🚀

🏷 Repo: `org/myproject`
🌿 Branch: `main`
👤 Actor: `username`
🔗 Xem workflow
```

## Cấu trúc file

```
.github/
  workflows/
    ci-cd.yml        # Pipeline chính
scripts/
  telegram_notify.sh # Script gửi thông báo
```
