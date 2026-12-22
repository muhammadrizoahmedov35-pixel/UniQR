# UniQR — Tornado Edition

© 2026 UniQR • Platforma muallifi: KomilovaM ✦

## Ishga tushirish
ZIP arxivini oching. Ichidagi **index.html**, **style.css**, **app.js**, **qr-engine.js**, **tornado.js**, **assets/** va **vendor/** fayllarini bir xil loyiha papkasida saqlang. GitHub repository asosiy (root) papkasiga ham shu holatda yuklang. Vercel'da repository'ni import qiling, Framework Preset — Other, Root Directory — ./, Build Command — bo‘sh. Sayt statik; server yoki API kaliti kerak emas.

## Qanday ishlaydi
- index.html — sahifa, shaffof boshqaruv paneli, modal sozlamalar
- style.css — to‘liq ekran, responsive dizayn, kun/tun
- tornado.js — Canvas 2D zarrachalari, chuqurlik bo‘yicha chizish, 30 soniyalik sahna, shamol va girdob
- qr-engine.js — havola va boshqa ma’lumotlarni tekshirish, SVG, EPS, rang kontrasti
- app.js — QR generator, sozlamalar, to‘rt til, PNG/PDF eksport, ovoz
- assets/ — original manzara materiallari (sun’iy intellekt yordamida yaratilgan)
- vendor/ — QRCode.js, QR Code Generator (UTF-8 uchun), jsPDF va MIT litsenziyalari. QRCode.js CDN orqali ham ulanadi; mahalliy nusxa mavjud.

## Cheklovlar
Statik QR-kod; skanerlash statistikasi, serverga fayl joylash, dinamik manzil almashtirish yo‘q.
PNG va PDF rastr, SVG vektor. EPS — bir rangli, kvadrat modulli, logotipsiz dizayn. Wi-Fi ma’lumotlari va rasm serverga yuborilmaydi, ammo yaratilgan QR ichidagi parolni skanerlagan odam ko‘ra oladi. QR-kod ranglari va logotip o‘qilishga ta’sir qilishi mumkin: yakuniy kodni telefon kamerasi bilan sinang. Animatsiya real tornado videosi emas, brauzerda yaratilgan vizual effekt. Harakatni kamaytirish sozlamasi yoqilgan qurilmalarda animatsiya o‘tkaziladi.

## Tekshiruv
Node.js bilan: node test.cjs
Testlar URL, Wi-Fi, SMS, kontakt kabi ma’lumotlar, ranglar kontrasti, asosiy QR matritsa, SVG va EPS chiqishini tekshiradi.
