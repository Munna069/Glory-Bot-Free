DevMoX Guild Glory - UI Rebrand Build
=====================================

এই ZIP-এ মূল bot engine অক্ষত রেখে:
- DevMoX মূল লোগো ও Admin লোগো যোগ করা হয়েছে
- Login, Dashboard ও Live Console-এর রঙ Blue/Cyan premium theme-এ বদলানো হয়েছে
- Telegram Contact CTA যোগ করা হয়েছে: https://t.me/devmox1

চালানো:
1. Python 3.10-3.12 ব্যবহার করুন।
2. pip install -r requirements.txt
3. python app.py

গুরুত্বপূর্ণ:
মূল প্রকল্পটি একক Admin login/console-ভিত্তিক bot runtime। এতে Customer registration,
customer wallet, order ownership, payment verification, per-user credit ledger এবং public customer
portal আগে থেকে নেই। তাই 40-credit customer system, 1 bot = 1 credit enforcement, customer order
checkout, IP-ban management বা credit purchase approval-কে এই UI rebrand ZIP-এ সম্পূর্ণ কার্যকর
বলা হচ্ছে না। এগুলো যোগ করতে customer/account/order/payment architecture এবং server-side
transactional enforcement আলাদাভাবে তৈরি ও পরীক্ষা করতে হবে।

Security:
প্রথমবার Admin setup-এ নতুন unique password ব্যবহার করুন। আগে চ্যাটে পাঠানো password ব্যবহার
করবেন না। Production-এ HTTPS, strong secret management, persistent storage, backups,
rate limiting এবং firewall configure করুন।
