# ⌨️ UZNLAT — Windows uchun yangi o'zbek lotin alifbosi klaviaturasi

**Ö · Ğ · Ş · Ç** harflarini Windows'da har birini bitta tugma bilan yozing.

Klaviatura Windows'dagi boshqa klaviaturalar (US, Russian va h.k.) qatorida turadi va ular bilan birga **Alt+Shift** orqali almashadi.

> **Muallif:** Rustamov Ibrohim · **Versiya:** 1.0

---

## ✨ Imkoniyatlari

- QWERTY asosida: qolgan barcha tugmalar o'z joyida.
- **Caps Lock** yoqilganda `ş`, `ç`, `ö`, `ğ` ham katta harf beradi.
- **Ctrl+C, Ctrl+V, Ctrl+A** va boshqa qisqa yo'llar o'zgarmaydi.
- `w` va `c` harflari o'ng Alt (AltGr) orqali saqlangan (Wi-Fi, WhatsApp, CPU uchun).
- Tutuq belgisi alohida tugmada (`'`), Unicode **U+02BC**.

## 🔤 Harflar joylashuvi

| Tugma | Oddiy | Shift | AltGr | AltGr + Shift |
|:-----:|:-----:|:-----:|:-----:|:-------------:|
| **W** | ş | Ş | w | W |
| **C** | ç | Ç | c | C |
| **[** | ö | Ö | [ | { |
| **]** | ğ | Ğ | ] | } |
| **'** | ʼ *(tutuq)* | " | ' | |

> **AltGr** = o'ng Alt (yoki Ctrl+Alt).

## 📥 O'rnatish

1. [**Releases**](../../releases) bo'limidan oxirgi `uznlat.zip` faylini yuklab oling.
2. Zipni oching (o'ng tugma → **Extract All**).
3. Chiqqan papkadagi `setup` faylini o'ng tugma bilan bosing → **Run as administrator**.
4. Windows *"Windows protected your PC"* desa: **More info → Run anyway**.
   *(O'rnatuvchi raqamli imzosiz bo'lgani uchun bu ogohlantirish chiqadi.)*
5. O'rnatish tugagach kompyuterni **qayta yoqing**.
6. **Alt+Shift** (yoki **Win+Space**) bilan **UZB** tiliga o'ting.

Agar **Alt+Shift** ishlamasa: *Settings → Time & language → Typing → Advanced keyboard settings → Language bar options → Advanced Key Settings* bo'limida Alt+Shift ni tanlang.

## 🔐 Yuklab olingan faylni tekshirish

Har bir release tavsifida `uznlat.zip` ning **SHA-256** kodi yozilgan. Faylingiz o'zgarmaganini tekshirish uchun PowerShell'da:

```powershell
Get-FileHash .\uznlat.zip
```

Chiqqan **Hash** qiymati release'dagi kod bilan **bir xil** bo'lishi kerak. Farq qilsa, faylni ishlatmang.

## 🛠 O'zingiz yig'ish (dasturchilar uchun)

Manba fayli: [`uznlat.klc`](uznlat.klc)

1. **Microsoft Keyboard Layout Creator (MSKLC) 1.4** ni o'rnating. Windows 10/11 da u **.NET Framework 3.5** ni talab qilishi mumkin.
2. MSKLC da: **File → Open Source File...** → `uznlat.klc`.
3. **Project → Validate Layout**. Faqat bitta ogohlantirish chiqadi (tutuq belgisi U+02BC kod sahifasi 1254 da yo'q), bu normal holat.
4. **Project → Test Keyboard Layout**: `ö ğ ş ç ʼ` ni sinab ko'ring.
5. **Project → Build DLL and Setup Package**. Hosil bo'lgan papkada `setup.exe` va qo'shimcha fayllar bo'ladi. Papkani **butunlay** zip qiling.

## 🗑 O'chirish

Odatda: *Settings → Apps → Installed apps* ro'yxatidan **Uzbek (New Latin: Ö Ğ Ş Ç)** ni toping va **Uninstall** bosing.

## ⚠️ Eslatmalar

- Juda eski, Unicode'ni qo'llamaydigan dasturlarda `ʼ` belgisi `?` bo'lib ko'rinishi mumkin. Zamonaviy dasturlarda (Word, brauzer, Telegram va h.k.) muammo yo'q.
- **Faqat ishonchli manbadan oling.** Telegramda "yangi alifbo klaviaturasi" nomi bilan zararli `.APK` fayllar tarqatilayotgani haqida ogohlantirishlar bor. Bu klaviatura **faqat Windows** uchun.

---

<sub>Muallif: Rustamov Ibrohim</sub>
