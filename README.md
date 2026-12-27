# KarvonQA Web

Orqa fonda **Puppeteer** yordamida `https://karvon.shunisi.uz` bilan ishlaydigan mobilga mos boshqaruv paneli va AI test yechuvchi tizim.

## Imkoniyatlar

- **Telegram orqali xavfsiz kirish:** Puppeteer Karvon'ning `/login` sahifasidan Telegram tasdiqlash havolasini olib panelga chiqaradi; bir marta tasdiqlashdan so'ng sessiya saqlanib qoladi.
- **Karvon xaritasini oynaga uzatish:** Iframe ochmasdan, joriy kelgan dars (`★`), o'tilgan darslar (`✓`), boss darslar va foydalanuvchi statistikasi dashboard'da ko'rsatiladi.
- **Maxfiy ko'p darsli rejim (`1–40`):** *"Yechishni boshlash"* tugmasini **4 soniya bosib turib, so'ng ustiga 2 marta ketma-ket bosilsa** `1` dan `40` gacha dars sonini tanlash oynasi chiqadi (standart `1`).
- **Avtomatik o'tish va bildirishnoma:** Har bir dars tugagach *"Keyingi dars"* ni bosib belgilangan darslar sonigacha davom etadi; yakunda brauzer va ixtiyoriy Telegram bot bildirishnomasi yuboradi.
- **Barcha mashq turlari + Audio Listening:** `ChooseForm`, `FillBlank`, `BuildSentence` (distraktor tuzoqlaridan himoyalangan), `FindError`, `MatchPairs`, `SortRace`, `WordRain` va `ListenDictation` (tarmoqdan MP3 audioni to'g'ridan-to'g'ri ushlab Groq Whisper / Gemini bilan eshitadi).
- **Xatolarni eslab qolish:** Qizil xato banneridan to'g'ri javobni o'rganib saqlaydi va keyingi safar xato qilmaydi.

## Ishga tushirish

```bash
npm install
npm start
```

So'ng telefoningiz yoki kompyuter brauzerida terminalda chiqqan `http://localhost:3840` (yoki tarmoqdagi IP) manzilini oching va **Sozlamalar** bo'limida bepul **Groq** / **Gemini** / **OpenRouter** API kalitlaringizni kiriting.
