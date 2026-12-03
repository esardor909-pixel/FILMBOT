import asyncio
import logging
import os
from dotenv import load_dotenv
from aiogram import Bot, Dispatcher, F
from aiogram.types import (
    Message,
    CallbackQuery,
    InlineKeyboardMarkup,
    InlineKeyboardButton,
)
from aiogram.filters import CommandStart, Command
from aiogram.fsm.context import FSMContext
from aiogram.fsm.state import State, StatesGroup
from aiogram.fsm.storage.memory import MemoryStorage
from aiogram.exceptions import TelegramBadRequest

import database as db

load_dotenv()

BOT_TOKEN = os.getenv("BOT_TOKEN")
if not BOT_TOKEN:
    raise ValueError("BOT_TOKEN topilmadi! .env faylini tekshiring.")

ADMIN_IDS = {
    int(admin_id.strip())
    for admin_id in os.getenv("ADMIN_IDS", "").split(",")
    if admin_id.strip().isdigit()
}

REQUIRED_CHANNELS = [
    ch.strip()
    for ch in os.getenv("REQUIRED_CHANNELS", "").split(",")
    if ch.strip()
]


class AddMovieState(StatesGroup):
    waiting_for_code = State()
    waiting_for_title = State()
    waiting_for_caption = State()
    waiting_for_video = State()


dp = Dispatcher(storage=MemoryStorage())


async def is_user_subscribed(bot: Bot, user_id: int) -> list[str]:
    not_subscribed = []
    for channel in REQUIRED_CHANNELS:
        try:
            member = await bot.get_chat_member(chat_id=channel, user_id=user_id)
            if member.status not in ("member", "administrator", "creator"):
                not_subscribed.append(channel)
        except TelegramBadRequest:
            logging.warning(f"Kanalni tekshirib bo'lmadi: {channel}")
            not_subscribed.append(channel)
    return not_subscribed


def build_subscribe_keyboard(channels: list[str], movie_code: str) -> InlineKeyboardMarkup:
    rows: list[list[InlineKeyboardButton]] = []
    for idx, channel in enumerate(channels, start=1):
        clean_username = channel.lstrip("@")
        rows.append([
            InlineKeyboardButton(
                text=f"📢 Kanalga a'zo bo'lish #{idx}",
                url=f"https://t.me/{clean_username}",
            )
        ])

    rows.append([
        InlineKeyboardButton(
            text="✅ A'zo bo'ldim, tekshirish",
            callback_data=f"check_sub:{movie_code}",
        )
    ])
    return InlineKeyboardMarkup(inline_keyboard=rows)


async def send_movie(target_message: Message, code: str) -> None:
    movie = db.get_movie(code)
    if not movie:
        await target_message.answer("❌ Bunday kodli kino topilmadi.")
        return

    await target_message.answer_video(
        video=movie["video_id"],
        caption=movie["caption"],
        parse_mode="HTML",
    )


@dp.message(Command("cancel"))
async def cmd_cancel(message: Message, state: FSMContext):
    if message.from_user.id not in ADMIN_IDS:
        return
    if await state.get_state() is None:
        await message.answer("Bekor qilinadigan jarayon yo‘q.")
        return
    await state.clear()
    await message.answer("🚫 Jarayon bekor qilindi.")


@dp.message(Command("add"))
async def cmd_add_movie(message: Message, state: FSMContext):
    if message.from_user.id not in ADMIN_IDS:
        return
    await state.set_state(AddMovieState.waiting_for_code)
    await message.answer(
        "1️⃣ Kino uchun <b>kod</b> yuboring (masalan: <code>101</code>):\n\n"
        "<i>Bekor qilish uchun /cancel yozing.</i>",
        parse_mode="HTML",
    )


@dp.message(AddMovieState.waiting_for_code, F.text)
async def process_movie_code(message: Message, state: FSMContext):
    code = message.text.strip()
    if not code.isalnum():
        await message.answer("❗ Kod faqat harf yoki raqamlardan iborat bo‘lsin. Qayta kiriting:")
        return
    await state.update_data(code=code)
    await state.set_state(AddMovieState.waiting_for_title)
    await message.answer("2️⃣ Kino <b>nomini</b> kiriting:", parse_mode="HTML")


@dp.message(AddMovieState.waiting_for_title, F.text)
async def process_movie_title(message: Message, state: FSMContext):
    await state.update_data(title=message.text.strip())
    await state.set_state(AddMovieState.waiting_for_caption)
    await message.answer("3️⃣ Video ostida chiqadigan <b>tavsif (caption)</b> matnini yuboring:", parse_mode="HTML")


@dp.message(AddMovieState.waiting_for_caption, F.text)
async def process_movie_caption(message: Message, state: FSMContext):
    await state.update_data(caption=message.html_text)
    await state.set_state(AddMovieState.waiting_for_video)
    await message.answer("4️⃣ Endi kino <b>videosini</b> yuboring:", parse_mode="HTML")


@dp.message(AddMovieState.waiting_for_video, F.video)
async def process_movie_video(message: Message, state: FSMContext):
    data = await state.get_data()
    code = data["code"]
    title = data["title"]
    full_caption = f"{data['caption']}\n\n🎬 Kod: <code>{code}</code>"

    db.add_movie(
        code=code,
        title=title,
        caption=full_caption,
        video_id=message.video.file_id,
    )

    await state.clear()
    await message.answer(
        f"✅ <b>Kino bazaga saqlandi!</b>\n\n"
        f"🔢 Kod: <code>{code}</code>\n"
        f"🎬 Nomi: {title}",
        parse_mode="HTML",
    )


@dp.message(AddMovieState.waiting_for_video)
async def invalid_video_input(message: Message):
    await message.answer("❗ Iltimos, aynan <b>video</b> fayl yuboring (yoki /cancel bosing).", parse_mode="HTML")


@dp.message(Command("del"))
async def cmd_delete_movie(message: Message):
    if message.from_user.id not in ADMIN_IDS:
        return
    parts = message.text.strip().split(maxsplit=1)
    if len(parts) < 2:
        await message.answer("Foydalanish: <code>/del 101</code>", parse_mode="HTML")
        return
    code = parts[1].strip()
    if db.delete_movie(code):
        await message.answer(f"🗑 <code>{code}</code> kodli kino o‘chirildi.", parse_mode="HTML")
    else:
        await message.answer(f"❌ <code>{code}</code> kodli kino topilmadi.", parse_mode="HTML")


@dp.message(Command("list"))
async def cmd_list_movies(message: Message):
    if message.from_user.id not in ADMIN_IDS:
        return
    movies = db.list_movies()
    if not movies:
        await message.answer("📭 Bazada hali kinolar yo‘q.")
        return
    lines = [f"• <code>{code}</code> — {title}" for code, title in movies]
    await message.answer("🎬 <b>Bazada mavjud kinolar:</b>\n\n" + "\n".join(lines), parse_mode="HTML")


@dp.message(CommandStart())
async def cmd_start(message: Message):
    admin_hint = ""
    if message.from_user.id in ADMIN_IDS:
        admin_hint = (
            "\n\n🛠 <b>Admin buyruqlari:</b>\n"
            "/add — Yangi kino qo‘shish\n"
            "/del <code>kod</code> — Kinoni o‘chirish\n"
            "/list — Barcha kinolar ro‘yxati"
        )
    await message.answer(
        "Assalomu alaykum! 👋\n\n"
        "Kerakli kinoning <b>kodini</b> yuboring (masalan: <code>101</code>)."
        f"{admin_hint}",
        parse_mode="HTML",
    )


@dp.message(F.text)
async def handle_movie_code(message: Message, bot: Bot):
    code = message.text.strip()
    if not db.get_movie(code):
        await message.answer("❌ Bunday kodli kino topilmadi. Kodni tekshirib qayta yuboring.")
        return

    missing_channels = await is_user_subscribed(bot, message.from_user.id)
    if missing_channels:
        keyboard = build_subscribe_keyboard(missing_channels, movie_code=code)
        await message.answer(
            "🔒 Kinoni olish uchun quyidagi kanal(lar)ga a’zo bo‘ling va "
            "<b>«A'zo bo'ldim, tekshirish»</b> tugmasini bosing:",
            reply_markup=keyboard,
            parse_mode="HTML",
        )
        return

    await send_movie(message, code)


@dp.callback_query(F.data.startswith("check_sub:"))
async def on_check_subscription(callback: CallbackQuery, bot: Bot):
    code = callback.data.split(":", maxsplit=1)[1]
    missing_channels = await is_user_subscribed(bot, callback.from_user.id)

    if missing_channels:
        await callback.answer("❗ Siz hali hamma kanalga a'zo bo'lmadingiz!", show_alert=True)
        keyboard = build_subscribe_keyboard(missing_channels, movie_code=code)
        try:
            await callback.message.edit_reply_markup(reply_markup=keyboard)
        except TelegramBadRequest:
            pass
        return

    await callback.answer("✅ Obuna tasdiqlandi! Kino yuborilmoqda...")
    try:
        await callback.message.delete()
    except TelegramBadRequest:
        pass

    await send_movie(callback.message, code)


async def main():
    logging.basicConfig(level=logging.INFO)
    db.init_db()
    bot = Bot(9192518643:AAGoFWRQKnR9jyW7YyKYwIcptUfgrILR3H8)
    await dp.start_polling(bot)


if __name__ == "__main__":
    asyncio.run(main())
