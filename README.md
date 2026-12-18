# Turon Odob-Ilm xususiy maktabi — admin panel

Faqat adminlar uchun dashboard. Sahifada maktab ma'lumotlari saqlanmaydi:
hamma ma'lumot kirgandan keyin `nazorat-dash` API'dan (Supabase) olinadi.

Kirish:
- Telegram ichida (bot menyusidagi «Panel» tugmasi) — avtomatik, Telegram imzosi tekshiriladi.
- Brauzerda — Telegram ID yoki @username kiritiladi, bot faqat adminlarga 6 xonali kod yuboradi.

Adminlar ro'yxati botning `settings.admin_ids` sozlamasidan olinadi.
