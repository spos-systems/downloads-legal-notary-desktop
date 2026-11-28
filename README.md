# SPOS Contract Office Downloads
حزم تحديث **مكتب العقود والتوثيق** — SPOS Contract Office application packages.

## التثبيت — الطريقة الموصى بها 🌟

### لينكس (سطر واحد)
```bash
curl -fsSL https://raw.githubusercontent.com/spos-systems/downloads-legal-notary-desktop/main/SPOS-ContractOffice-Linux-Install.sh | sudo bash
```
ينزّل أحدث إصدار رسمي، يتحقق من بصمته SHA256، ويثبّته عبر apt.

> 💡 **ظهرت لديك رسالة «Snap version of curl» أو فشل التنزيل؟** لا مشكلة —
> المثبّت يتجاوزها تلقائياً (يستخدم wget الأصلي أولاً، أو يمرر التنزيل عبر stdout).
> وإن أحببت بديلاً صريحاً:
> ```bash
> wget -qO- https://raw.githubusercontent.com/spos-systems/downloads-legal-notary-desktop/main/SPOS-ContractOffice-Linux-Install.sh | sudo bash
> ```

### ويندوز — المثبّت الجميل الصغير (واحد فقط) ⭐
حمّل المثبّت وشغّله — **ينزّل أحدث إصدار ويثبّته تلقائياً** على جهازك.
هو **مُطلِق WPF** بنفس نمط منظومة الكمبيوتر (pos-pc-platform) حرفياً:
واجهة عربية عصرية بلا إطار بحواف دائرية وظل، لوحة هوية بتدرج أزرق
(شعار + QR + أرقام الدعم)، حلقة مدارية متحركة، شريط تقدم متدرج بسرعة
ووقت متبقٍ، تنزيل قابل للاستئناف مع 8 محاولات تلقائية، تحقق بصمة SHA256
إجباري، تثبيت per-user بلا أي نافذة UAC، ويعمل فوراً على أي ويندوز
10/11 (Framework 4.7.2 مدمج في النظام) — **ملف واحد ~1.8MB** لا يتغير
مع الإصدارات (ريليز الإصدارات نفسه منشور أيضاً على مستودع التطبيق
`spos-systems/legal-notary-desktop` — لكن المستودع خاص فروابط الزبائن
تمر عبر المستودع العام هنا):

```
https://github.com/spos-systems/downloads-legal-notary-desktop/releases/latest/download/SPOS-ContractOffice-Setup.exe
```

> المُطلِق يُبنى مرة واحدة ويصلح للأبد: رفع إصدار جديد هنا يجعل نفس الملف
> القديم يثبّته فوراً — لذلك لا توجد سوى **حزمة ويندوز واحدة** (zip)
> يجلبها المثبّت والمحدّث الذاتي داخل التطبيق. وبعد التثبيت تقيم نسخة
> منه بجوار التطبيق (`SPOS-Contract-Launcher.exe`) تفحص التحديثات عند
> كل تشغيل وتصلح التثبيت إن نقصت ملفاته.

## تنزيل مباشر للحزم (نسخة واحدة من كل حزمة — بلا تكرار)
| الجهاز | الرابط الثابت (أحدث دائماً) |
| --- | --- |
| ويندوز — المثبّت ⭐ | `releases/latest/download/SPOS-ContractOffice-Setup.exe` |
| ويندوز — حزمة كاملة (zip) | `releases/latest/download/SPOS-ContractOffice-Windows-x64.zip` |
| لينكس — المثبّت (أوبونتو/ديبيان/منت/زورين) | `releases/latest/download/SPOS-ContractOffice-Linux-x64.deb` |
| لينكس — محمول بلا تثبيت (أي توزيعة) | `releases/latest/download/SPOS-ContractOffice-Linux-x64.AppImage` |
| لينكس — حزمة كاملة (zip) للمحدّث الذاتي | `releases/latest/download/SPOS-ContractOffice-Linux-x64.zip` |

(أضف `https://github.com/spos-systems/downloads-legal-notary-desktop/` قبل كل مسار)

### 🐧 تثبيت لينكس عبر حزمة .deb
نزّل الحزمة من الجدول أعلاه، ثم من الطرفية داخل مجلد التنزيلات:
```bash
sudo apt install ./SPOS-ContractOffice-Linux-x64.deb
```

> ⚠️ **مركز تطبيقات أوبونتو (الواجهة الرسومية) لا يثبّت ملفات .deb المحلية**
> في الإصدارات الحديثة (22.04 وأحدث). الحلول: سطر الأوامر أعلاه، أو المثبّت
> بسطر واحد في أعلى الصفحة (الأسهل)، أو ثبّت `gdebi` وافتح به الحزمة.

بعد التثبيت ستجد «SPOS Contract Office» في قائمة التطبيقات. للإزالة: `sudo apt remove spos-contract-office`
(AppImage يعمل مباشرة بدون تثبيت: `chmod +x SPOS-ContractOffice-Linux-x64.AppImage && ./SPOS-ContractOffice-Linux-x64.AppImage`)

## قناة التحديث
التطبيق يحدّث نفسه تلقائياً من مظهر `notary-latest.json` في هذا المستودع
(الإصدار + روابط الحزم + بصمات SHA256) — نفس نظام منظومة الكمبيوتر.

الدعم الفني: 0935535606 • واتساب: +218 93 553 5606 • spos.ly
