# Vibes Room: kirish/chiqish, profil va haftalik vaqt

Xonada ikkita QR kod bor: **KIRISH** va **CHIQISH**. A'zo telefon kamerasi bilan skanerlaydi, sayt ochiladi va vaqt avtomatik yoziladi. Sistema kirgan va chiqqan vaqtni, shundan o'tgan daqiqalarni hisoblaydi, haftalik jami vaqtni profilda ko'rsatadi.

Fayllar: `index.html` (sayt), `qr.html` (QR kodlarni chop etish sahifasi), `Code.gs` (Google Apps Script serveri; GitHub'ga yuklash shart emas).

## 1. Server (Google Sheet + Apps Script)
1. Yangi Google Sheet yarating → **Extensions → Apps Script** → `Code.gs` dagi kodni qo'ying.
2. `CONFIG.SALT` ni o'zgartiring (istalgan tasodifiy matn). `WEEKLY_GOAL_MIN` — haftalik maqsad, hozir 60 daqiqa.
3. Eski versiyani ishlatgan bo'lsangiz, avval Sheet'dagi eski varaqlarni (Davomat, Hisobotlar, Xulosa) o'chiring.
4. **setup** ni Run qiling va ruxsat bering.
5. **Deploy → New deployment → Web app**: *Execute as: Me*, *Who has access: Anyone* → URL ni nusxalang.

## 2. Sayt (GitHub Pages)
1. `index.html` ichida `API_URL` ga o'sha URL ni qo'ying.
2. `index.html` va `qr.html` ni GitHub repo'ga yuklang → Settings → Pages → Branch `main` / root.
3. Havola: `https://<login>.github.io/<repo>/`

## 3. QR kodlar
`https://<login>.github.io/<repo>/qr.html` ni oching (manzil avtomatik to'ladi), **Chop etish** ni bosing. Ikkita varaq chiqadi: KIRISH va CHIQISH. Ularni xonaga yopishtiring.
QR ichida `…/?a=in` va `…/?a=out` havolalari bor.

## 4. A'zolar uchun
- Birinchi marta: **Ro'yxatdan o'tish** (ism, guruh, 4–6 raqamli PIN). Shu telefonda keyingi safar avtomatik kiradi.
- Boshqa telefonda: **Profilga kirish** (ism + PIN).
- QR ni telefonning odatiy kamerasi bilan skanerlash kerak. Profil brauzerda saqlanadi, shuning uchun QR har safar o'sha brauzerda ochilsin (telefon odatda sukut brauzerni ochadi).
- Profilda: hozir xonadami, shu haftadagi vaqt (maqsadga nisbatan), oxirgi 4 hafta, oxirgi kelishlar va kunlik hisobot yozish.

## 5. Siz uchun jadvallar
- **Seanslar**: ism, sana, kirish, chiqish, davomiyligi (daqiqa), holat, hafta boshi.
- **Xulosa**: har kimning shu hafta (Dushanbadan) daqiqa/soati, maqsad bajarilganmi, seanslar va hisobotlar soni.
- **Hisobotlar**, **Foydalanuvchilar** (PIN xeshlangan holda saqlanadi). *Tokenlar* varag'i yashirin, uni hech kimga ko'rsatmang.

## Qoidalar
- Chiqishni belgilamasa, o'sha seans "Chiqish unutilgan" deb belgilanadi va vaqtga qo'shilmaydi.
- Allaqachon xonada bo'lgan odam yana kirish QR ni skanerlasa, yangi seans ochilmaydi.
- Hafta Dushanbadan Yakshanbagacha, vaqt Toshkent bo'yicha.

## Eslatma
Joylashuv va selfi yo'q, shuning uchun kimdir QR ni rasmga olib, uyidan turib bosishi mumkin. Buni oldini olish kerak bo'lsa, QR ni vaqti-vaqti bilan almashtiring yoki lokatsiya tekshiruvini qaytaring.

## 6. Admin panel (yangi)
1. Apps Script'dagi `Code.gs` kodini yangilangan fayl bilan almashtiring.
2. `CONFIG.ADMIN_PASSWORD` qiymatini o'zingizning kuchli admin parolingizga almashtiring. Placeholder parol bilan admin login ishlamaydi.
3. Apps Script'da **Deploy → Manage deployments → Edit (qalam) → Version: New version → Deploy** qiling. Web app URL o'zgarmasligi kerak; URL'ni saqlab qo'ying.
4. `admin.html` faylini GitHub repo'ning root qismiga (`index.html` yoniga) yuklang.
5. `admin.html` ichidagi `API_URL` ga Apps Script Web app URL'ni qo'ying (index.html dagi URL bilan bir xil).
6. Admin sahifasi: `https://<login>.github.io/<repo>/admin.html`. Admin paroli bilan kiring.

Admin panel hozir: umumiy ko'rsatkichlar, xonada (bugun kirgan va hali chiqmagan) a'zolar, bugungi seanslar, a'zolar ro'yxati, CSV eksport, oxirgi hisobotlar va bugungi ochiq seansni admin tomonidan yopish imkonini beradi. Admin tokeni Cache'da 6 soat amal qiladi.
