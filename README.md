# O'qituvchi EduPanel

GitHub Pages hosts the teacher interface. Google Apps Script remains the API and reads/writes the connected Google Sheet and Drive.

## Deploy GitHub Pages

In the repository, open **Settings → Pages** and set the source to **GitHub Actions**. Pushes to `main` then publish the site at `https://shodiyor986.github.io/Uqtuvchi/`.

## Apps Script setup

The Apps Script web app must be deployed to execute as its owner and be reachable by the intended teachers. The Pages frontend sends POST requests to that deployment; do not put Google credentials or Telegram bot tokens in this repository.

Add the rotated bot token in Apps Script **Project Settings → Script Properties** as `TELEGRAM_BOT_TOKEN`. Never commit or send the token in chat. Then select and run `setupTeacherTelegramWebhook` once in the Apps Script editor and approve the requested Google permissions in your own account.

Each teacher signs in, opens **Profil → Telegram'ni ulash**, and follows the one-time bot link within 10 minutes. The verified Telegram username is stored in `Admin_Settings` column I; the bot chat ID is stored in column J. Password recovery sends a short-lived code only to that previously linked chat.

The existing super-admin account is not eligible for Telegram password recovery; it is defined separately from teacher rows. Rotate and protect its credential independently.