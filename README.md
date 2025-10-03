fsub_bot/
├── bot.py
├── config.py
├── requirements.txt
BOT_TOKEN = "8214268856:AAFf_ZtEG0Ts9a5LwS_L8jO5IihlBD-ibvU"
CHANNEL_ID = -1003192008383
API_ID = 27649807
API_HASH = "b52b14228596cfff97ba3a6d859bfe2c"
python-telegram-bot==13.15
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Updater, CommandHandler, CallbackQueryHandler, CallbackContext
from config import BOT_TOKEN, CHANNEL_ID

def start(update: Update, context: CallbackContext):
    user_id = update.effective_user.id
    chat_member = context.bot.get_chat_member(CHANNEL_ID, user_id)

    if chat_member.status in ['member', 'administrator', 'creator']:
        update.message.reply_text("✅ Kamu sudah bergabung! Ini kontennya: https://example.com/file")
    else:
        keyboard = [
            [InlineKeyboardButton("Gabung Channel 📲", url="https://t.me/joinchat/AAAAAFakeInviteLink")],
            [InlineKeyboardButton("Sudah Gabung ✅", callback_data="check")]
        ]
        reply_markup = InlineKeyboardMarkup(keyboard)
        update.message.reply_text(
            "❗ Kamu harus bergabung ke channel dulu untuk akses konten.",
            reply_markup=reply_markup
)

def check_subscription(update: Update, context: CallbackContext):
    query = update.callback_query
    user_id = query.from_user.id
    chat_member = context.bot.get_chat_member(CHANNEL_ID, user_id)

    if chat_member.status in ['member', 'administrator', 'creator']:
        query.edit_message_text("✅ Terima kasih sudah bergabung! Ini kontennya: https://example.com/file")
    else:
        query.edit_message_text("❗ Kamu belum bergabung. Silakan klik tombol di atas.")

def main():
    updater = Updater(BOT_TOKEN)
    dp = updater.dispatcher

    dp.add_handler(CommandHandler("start", start))
    dp.add_handler(CallbackQueryHandler(check_subscription, pattern="check"))

    updater.start_polling()
    updater.idle()

if __name__ == "__main__":
    main()
