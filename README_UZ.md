# Kun rejasi — AI va yangiliklar backend + Android loyiha

Bu paket siz yuborgan `index.html` asosidagi loyiha. Reja, muhim sanalar, profil, mavzular, ko'rinish va mavjud interfeys saqlandi. Backend OpenAI chat va RSS yangiliklarini beradi.

## Muhim xavfsizlik
- `OPENAI_API_KEY` faqat serverdagi Environment Variables yoki `.env` faylida turadi.
- Ilova ichidagi **Sozlamalar → Server** bo'limiga backend URL va `APP_ACCESS_TOKEN` kiritiladi.
- OpenAI kalitini HTML, APK, GitHub ombori yoki chatga joylamang.
- `.env` faylini GitHub'ga yuklamang.

## 1. Backendni kompyuterda sinash
Node.js 20+ kerak:
```bash
npm install
cp .env.example .env
# .env ichida OPENAI_API_KEY ni server kalitingiz bilan to'ldiring
npm start
```
Server `http://localhost:3000` da ishlaydi. `GET /health` tekshiruv manzili.

## 2. Bepul hostingga chiqarish (Render)
1. Loyiha papkasini GitHub repository'ga yuklang (`.env` ni yuklamang).
2. Render'da **New → Web Service** tanlang va repository'ni ulang.
3. Build command: `npm install`
4. Start command: `npm start`
5. Environment Variables:
   - `OPENAI_API_KEY` = OpenAI API kalitingiz
   - `APP_ACCESS_TOKEN` = `.env.example` dagi token yoki yangi tasodifiy uzun token
   - `OPENAI_MODEL` = `gpt-4o-mini`
6. Deploy tugagach `https://...onrender.com/health` manzilini ochib, `{"ok":true}` javobini tekshiring.
7. Ilovada **Sozlamalar → Server**:
   - Server manzili: `https://...onrender.com`
   - Kirish kaliti: Render'dagi `APP_ACCESS_TOKEN`

Eslatma: bepul hostingda server uxlab qolishi va birinchi so'rov sekinroq bo'lishi mumkin. Bepul tarif shartlari o'zgarishi mumkin.

## 3. Android APK yaratish
Loyihada GitHub Actions workflow bor:
1. Repository'ga kodni yuklang.
2. GitHub'da **Actions → Android APK build → Run workflow** ni bosing.
3. Build tugagach workflow natijasidagi **Artifacts** ichidan `kun-rejasi-debug-apk` faylini yuklab oling.
4. ZIP ichidagi `app-debug.apk` faylini Android telefonga o'tkazing va o'rnating.

Workflow Android loyihasini avtomatik yaratadi va Capacitor Local Notifications plaginini ulaydi. Debug APK Play Market uchun release imzosi emas.

## 4. OpenAI xarajati
Hostingning bepul bo'lishi OpenAI API ishlatish bepul degani emas. API ishlatish uchun alohida billing/limit talab qilinishi mumkin; xarajat model va so'rovlar soniga bog'liq. To'lov yoki hisob ochish talab qilinsa, ota-ona/vasiy bilan birga tekshiring. Hech kimga API kalitini yubormang.

## API
- `GET /health` — server holati
- `GET /api/news?topics=Futbol,Tennis` — yangiliklar
- `POST /api/chat` — OpenAI yordamchi

Barcha `/api/*` so'rovlari `Authorization: Bearer APP_ACCESS_TOKEN` sarlavhasini talab qiladi.
