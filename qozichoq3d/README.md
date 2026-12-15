# Qo'zichoqlar 3D

Ism yozilgan, ona qo'y va qo'zichoq qorli qarag'ayzorda yuradigan 3D multfilm sahnasi. Sahna to'liq kod bilan chizilgan (WebGL 2), tashqi kutubxona yoki AI xizmati kerak emas.

## Ko'rish

`scene.html` faylini brauzerda oching: sahna 10 soniyalik halqa bo'lib aylanadi.

## Nimalar bor

- Ona qo'y: jingalak jun, katta ko'zlar, oltin tanga marjon.
- Qizcha qo'zichoq: oltin toj, oltin yurakcha.
- Harakatlar: yurish, bosh qimirlatish, ko'z pirpiratish, qo'zichoqning sakrashi.
- Qishki o'rmon, oltin tangalar, tangalarga to'la ko'za, yog'ayotgan qor, oltin shafaq.
- Quyosh soyalari (shadow map).

## Video chiqarish

Kadrlar `renderAt(t)` funksiyasi bilan olinadi (720x1280, 30 kadr/s). So'ng ularga oltin ism yozuvi, toj, @dadasini_qoraqizi outrosi va musiqa qo'shiladi.
