# مجلس التحدي: تطبيق iOS

مشروع **Capacitor** جاهز يحوّل لعبة «مجلس التحدي» إلى تطبيق iPhone وiPad يعمل بدون إنترنت.

## محتويات المشروع

| المسار | المحتوى |
|---|---|
| `www/index.html` | كود اللعبة، معدّل للجوال (خطوط مدمجة تعمل بدون إنترنت، ومراعاة النوتش، وتصميم مناسب لشاشة الجوال) |
| `www/fonts/` | خطوط Lalezar وTajawal |
| `ios/` | مشروع Xcode جاهز (الأيقونة وشاشة البداية واسم التطبيق بالعربي) |
| `assets/` | ملفات الأيقونة الأصلية (1024×1024) وشاشة البداية |
| `store/app-store-listing.md` | كل نصوص صفحة المتجر: الوصف والكلمات المفتاحية والتصنيف |
| `store/privacy-policy.html` | سياسة خصوصية جاهزة (ضع بريدك فيها) |
| `store/screenshots/` | صور شاشة بمقاسات Apple المطلوبة للآيفون والآيباد |
| `.github/workflows/ios-testflight.yml` | بناء ورفع تلقائي عبر GitHub لمن ليس عنده Mac |

**معرّف التطبيق (Bundle ID):** `com.majlisaltahadi.game`. غيّره إذا أردت في `capacitor.config.json` وفي Xcode.

---

## الخطوة 1: حساب Apple Developer (إلزامي)

1. سجّل في [developer.apple.com/programs](https://developer.apple.com/programs/) (اشتراك سنوي 99 دولاراً).
2. انتظر التفعيل (من يوم إلى يومين عادةً).

## الخطوة 2: إنشاء التطبيق في App Store Connect

1. ادخل [appstoreconnect.apple.com](https://appstoreconnect.apple.com) ثم **Apps** ثم **+** ثم **New App**.
2. المنصة: iOS. الاسم: **مجلس التحدي**. اللغة الأساسية: Arabic. Bundle ID: `com.majlisaltahadi.game` (سجّله أولاً من [Identifiers](https://developer.apple.com/account/resources/identifiers/list) إذا لم يظهر في القائمة). SKU: `majlis-altahadi-001`.

## الخطوة 3: بناء التطبيق ورفعه (اختر طريقة واحدة)

### الطريقة (أ): عندك جهاز Mac

```bash
npm install
```

```bash
npx cap sync ios
```

```bash
npx cap open ios
```

بعد أن يفتح Xcode:
1. اختر **App** من القائمة اليسرى، ثم تبويب **Signing & Capabilities**، ثم اختر حسابك في **Team**.
2. من الأعلى اختر **Any iOS Device (arm64)**.
3. من القائمة **Product** اختر **Archive**.
4. عند انتهاء البناء تفتح نافذة Organizer. اضغط **Distribute App** ثم **App Store Connect** ثم **Upload**.

### الطريقة (ب): بدون Mac، عبر GitHub Actions

1. ارفع هذا المجلد إلى مستودع خاص على GitHub.
2. من App Store Connect اذهب إلى **Users and Access** ثم **Integrations** ثم **App Store Connect API**، وأنشئ مفتاحاً بصلاحية **Admin** (صلاحية App Manager لا تكفي للرفع). نزّل ملف `.p8` واحفظ **Key ID** و**Issuer ID**.
3. في المستودع على GitHub: **Settings** ثم **Secrets and variables** ثم **Actions**، وأضف:
   - `APPLE_TEAM_ID`: من صفحة Membership في حساب المطوّر
   - `ASC_KEY_ID` و`ASC_ISSUER_ID`
   - `ASC_KEY_P8_BASE64`: محتوى ملف `.p8` بعد تحويله إلى base64 (على Mac: `base64 -i AuthKey_XXXX.p8`)
4. افتح تبويب **Actions**، ثم **Build & upload to TestFlight**، ثم **Run workflow**. ارفع رقم البناء في كل مرة ترفع فيها نسخة جديدة.

## الخطوة 4: تجربة التطبيق عبر TestFlight

بعد الرفع بربع ساعة تقريباً يظهر البناء في App Store Connect تحت تبويب **TestFlight**. ثبّت تطبيق TestFlight على جوالك وجرّب اللعبة قبل إرسالها للمراجعة.

## الخطوة 5: تعبئة صفحة المتجر وإرسالها للمراجعة

1. انسخ النصوص من `store/app-store-listing.md`.
2. ارفع صور الشاشة من `store/screenshots/` (صور iphone في خانة 6.9 بوصة، وصور ipad في خانة 13 بوصة).
3. ارفع `store/privacy-policy.html` على أي استضافة عامة، وضع رابطه في خانة Privacy Policy URL.
4. في **App Privacy** اختر **Data Not Collected**.
5. اختر البناء الذي رفعته، ثم اضغط **Add for Review** ثم **Submit**.

تستغرق المراجعة عادةً من يوم إلى ثلاثة أيام.

---

## تعديل اللعبة لاحقاً

عدّل `www/index.html` ثم شغّل:

```bash
npx cap sync ios
```

ارفع رقم الإصدار (`MARKETING_VERSION`) أو رقم البناء في Xcode، ثم أعد الرفع.

> ملاحظة: إصدار Capacitor المستخدم (9) يحتاج **Node.js 24** أو أحدث.
