
📌 Trafalgar Landing Page (HTML + CSS)
🧾 Loyiha haqida

Ushbu loyiha oddiy va zamonaviy landing page (bir sahifalik sayt) hisoblanadi. HTML va CSS yordamida yaratilgan bo‘lib, flexbox va responsive dizayn ishlatilgan.iins

Sayt tarkibida:

Header (navigatsiya bilan)
Main (asosiy kontent)
Responsive dizayn (mobil qurilmalar uchun)
🚀 Texnologiyalar

Loyihada quyidagi texnologiyalar ishlatilgan:

HTML5 — sahifa strukturasini yaratish uchun
CSS3 — dizayn va joylashuv uchun
Flexbox — elementlarni joylashtirish uchun
Media Query — responsive (moslashuvchan) dizayn uchun
📁 Fayl strukturasi
project/
│
├── index.html      # Asosiy HTML fayl
├── style.css       # CSS (stil fayl)
└── README.md       # Dokumentatsiya
🧩 Asosiy komponentlar
🔹 Header
Logo uchun joy (img)
Navigatsiya menyusi (nav, li, a)
Flexbox orqali markazlashgan
🔹 Main (Trafalgar section)
Matn (sarlavha + paragraf)
Tugma (button)
Rasm (position orqali joylashtirilgan)
🎨 Dizayn xususiyatlari
Asosiy container kengligi: 1200px
Markazlashgan layout (margin: auto)
Flexbox yordamida joylashuv
Rasm uchun absolute + relative positioning
📱 Responsive dizayn

Media query ishlatilgan:

@media only screen and (max-width:375px)

Mobil qurilmalar uchun:

Kenglik: 375px
Background rangi: green
⚠️ Aniqlangan kamchiliklar (MUHIM)

Loyihada ba’zi xatolar bor, ularni tuzatish kerak:

❌ 1. HTML strukturasi noto‘g‘ri

li elementlar ul ichida bo‘lishi kerak:

✅ To‘g‘ri:

<nav>
  <ul>
    <li><a href="#">Home</a></li>
  </ul>
</nav>
❌ 2. CSS va HTML aralashib ketgan

Sen CSS va HTML kodni bir joyga yozib yuborgansan.

✅ To‘g‘ri:

CSS → style.css
HTML → index.html
❌ 3. Responsive to‘liq emas

Faqat width o‘zgargan, lekin layout moslashmagan.

Masalan:

Flex direction o‘zgarmagan
Text va image joylashuvi moslashmagan
🔧 Takomillashtirish tavsiyalari
Mobile uchun flex-direction: column qo‘sh
Navigation uchun hamburger menu qo‘sh
Button stilini yaxshila
Font va ranglarni modern qil
▶️ Ishga tushirish
Loyihani yuklab ol
index.html faylni och
Brauzerda zxCCzxCzxc