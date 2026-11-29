UZNLAT — Yangi o'zbek lotin alifbosi uchun Windows klaviaturasi (Ö Ğ Ş Ç)
==========================================================================

JOYLASHUV (QWERTY asosida, qolgan barcha tugmalar o'z joyida)

  Tugma   Oddiy   Shift   AltGr   AltGr+Shift
  W        ş       Ş       w       W
  C        ç       Ç       c       C
  [        ö       Ö       [       {
  ]        ğ       Ğ       ]       }
  '        ʼ       "       '       "
           (tutuq,
            U+02BC)

  Caps Lock yoqilganda ş, ç, ö, ğ ham katta harf beradi.
  Ctrl+C, Ctrl+W va boshqa qisqa yo'llar o'zgarmaydi.
  AltGr = o'ng Alt (yoki Ctrl+Alt).


O'RNATUVCHINI YIG'ISH (bir marta, Windows kompyuterida)

  1. Microsoft Keyboard Layout Creator (MSKLC) 1.4 ni o'rnating.
     Windows 10/11 da u .NET Framework 3.5 ni talab qilishi mumkin
     (Windows o'zi o'rnatishni taklif qiladi).
  2. MSKLC da:  File > Load Existing Keyboard > uznlat.klc
  3. Project > Validate Layout  (xatolik chiqmasligi kerak)
  4. Project > Test Keyboard Layout  (ö ğ ş ç ʼ ni sinab ko'ring)
  5. Project > Build DLL and Setup Package
     Hosil bo'lgan papkada setup.exe va qo'shimcha fayllar bo'ladi.
     BUTUN papkani flesh-diskka ko'chiring.


FOYDALANUVCHI KOMPYUTERIGA O'RNATISH

  1. Flesh-diskdagi setup.exe ni ishga tushiring.
  2. Windows "Windows protected your PC" (SmartScreen) chiqarsa:
     "More info" > "Run anyway". (Imzolanmagan o'rnatuvchilar uchun
     bu normal holat.)
  3. O'rnatish tugagach kompyuterni qayta ishga tushiring.
  4. Klaviatura tilda "UZB" nomi bilan chiqadi va Alt+Shift (yoki
     Win+Space) orqali boshqa tillar bilan birga almashadi.

  Agar Alt+Shift ishlamasa:
  Sozlamalar > Vaqt va til > Yozish > Qo'shimcha klaviatura sozlamalari >
  "Til paneli tez tugmalari" bo'limida Alt+Shift tanlang.


XAVFSIZLIK

  Faqat ishonchli manbadan tarqating. Telegramda "yangi o'zbek alifbosi
  klaviaturasi" nomi bilan zararli .APK fayllar tarqatilayotgani haqida
  ogohlantirishlar bor. O'rnatuvchining SHA-256 qiymatini e'lon qiling,
  foydalanuvchilar uni tekshira olsin.
