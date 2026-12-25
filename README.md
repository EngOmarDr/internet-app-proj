# Source Safe

<div align="center">

![Source Safe](public/source-safe.jpg)

**منصة ويب لإدارة الملفات والمجموعات والتعاون بين المستخدمين**

[![React](https://img.shields.io/badge/React-18-20232A?logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Firebase](https://img.shields.io/badge/Firebase-Messaging-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/)

</div>

## نظرة عامة

Source Safe واجهة إدارة ملفات ومجموعات مبنية باستخدام React وVite. توفر التطبيق بيئة عربية وإنجليزية، والتحكم في المستخدمين والمجموعات، وتنظيم الملفات داخل المجموعات، وتتبع عمليات الملفات، مع التكامل مع واجهة خلفية عبر REST API وإشعارات Firebase.

## المميزات

- تسجيل الدخول وإنشاء الحساب وإدارة الجلسات.
- إدارة المجموعات وإنشاء المجموعات وتعديلها وحذفها.
- إدارة أعضاء المجموعات والبحث عن المستخدمين وإضافتهم.
- رفع الملفات وتنزيلها وعرضها داخل المجموعات.
- نظام Check In وCheck Out لقفل الملفات وتعديلها.
- عرض إصدارات الملف وسجل العمليات.
- تصدير سجل العمليات بتنسيق CSV وPDF.
- لوحة تحكم وإحصائيات للنظام والمستخدمين والمجموعات.
- نسخ احتياطي واستعادة من واجهة مخصصة.
- إشعارات Firebase اللحظية.
- دعم اللغات العربية والإنجليزية.
- وضع فاتح ووضع داكن.

## التقنيات المستخدمة

| المجال | التقنية |
| --- | --- |
| واجهة المستخدم | React 18 |
| أدوات البناء | Vite 5 |
| التنقل | React Router DOM 6 |
| تصميم الواجهة | Tailwind CSS وCSS |
| طلبات API | Axios |
| النماذج والتحقق | React Hook Form |
| الإشعارات | Firebase Messaging وReact Toastify |
| الترجمة | i18next |
| الحركة والمرئيات | Framer Motion وRive |
| التقارير | jsPDF وReact CSV |

## المتطلبات

- Node.js الإصدار 18 أو أحدث.
- npm أو مدير حزم متوافق.
- خادم REST API يعمل على المنفذ `8000`.
- مشروع Firebase لإشعارات الويب، عند تفعيل ميزة الإشعارات.

## البدء السريع

### 1. نسخ المشروع

```bash
git clone https://github.com/EngOmarDr/internet-app-proj.git
cd internet-app-proj
```

### 2. تثبيت الاعتماديات

```bash
npm install
```

### 3. إعداد متغيرات البيئة

أنشئ ملفًا باسم `.env.local` في جذر المشروع وأضف إعدادات Firebase المطلوبة:

```env
VITE_APP_API_KEY=your_firebase_api_key
VITE_APP_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_APP_PROJECT_ID=your_project_id
VITE_APP_STORAGE_BUCKET=your_project.firebasestorage.app
VITE_APP_MESSAGING_SENDER_ID=your_messaging_sender_id
VITE_APP_APP_ID=your_app_id
VITE_APP_MEASUREMENT_ID=your_measurement_id
VITE_APP_VAPID_KEY=your_vapid_key
```

> لا تحفظ مفاتيح أو بيانات اعتماد إنتاجية حساسة داخل مستودع Git.

تتصل الواجهة حاليًا بخدمة API عبر:

```text
http://localhost:8000/api
```

يمكن تغيير عنوان الخادم من [src/utils/api.js](src/utils/api.js) ومن [src/utils/axios.js](src/utils/axios.js).

### 4. تشغيل التطبيق

```bash
npm run dev
```

افتح المتصفح على عنوان Vite الذي يظهر في الطرفية، عادةً:

```text
http://localhost:5173
```

## أوامر المشروع

| الأمر | الوظيفة |
| --- | --- |
| `npm run dev` | تشغيل بيئة التطوير |
| `npm run build` | إنشاء نسخة الإنتاج داخل مجلد `dist` |
| `npm run preview` | معاينة نسخة الإنتاج محليًا |
| `npm run lint` | فحص الكود باستخدام ESLint |

## الصفحات والمسارات

| المسار | الصفحة |
| --- | --- |
| `/login` | تسجيل الدخول |
| `/register` | إنشاء حساب |
| `/` أو `/home` | الصفحة الرئيسية |
| `/about` | نبذة عن المشروع |
| `/dashboard` | لوحة التحكم |
| `/groups` | إدارة المجموعات |
| `/groups/:groupId/files` | ملفات المجموعة |
| `/reports` | تقارير العمليات |
| `/backup` | النسخ الاحتياطي والاستعادة |
| `/notifications` | الإشعارات |
| `/account-settings` | إعدادات الحساب |
| `/users` | إدارة المستخدمين |
| `/appDashboard` | لوحة إحصاءات النظام |

## بنية المشروع

```text
src/
├── components/          # مكونات مشتركة ومكونات الصفحات الرئيسية والمستخدمين
├── pages/               # الصفحات ومسارات الواجهة
├── repositories/        # طبقة الوصول إلى بيانات المصادقة
├── services/            # خدمات API للمستخدمين والملفات والمجموعات والإدارة
├── utils/               # إعدادات Axios وFirebase والترجمة والثوابت
├── App.jsx              # التخطيط العام والحماية من التنقل
└── index.jsx            # نقطة التشغيل وتعريف المسارات
```

## المصادقة والجلسات

يحفظ التطبيق رموز الوصول والتحديث في `localStorage` تحت مفاتيح `access_token` و`refresh_token`. يضيف Axios رمز الوصول إلى طلبات API، ويحاول تجديد الجلسة تلقائيًا عند استلام استجابة `401`.

## إعداد Firebase للإشعارات

1. أنشئ مشروعًا في Firebase.
2. فعّل Firebase Cloud Messaging.
3. أضف إعدادات مشروع الويب إلى ملف `.env.local`.
4. أنشئ VAPID key وأضفه إلى `VITE_APP_VAPID_KEY`.
5. تأكد أن service worker متاح ضمن `public/firebase-messaging-sw.js`.

## البناء والإنتاج

```bash
npm run build
npm run preview
```

يتم إنشاء ملفات الإنتاج في مجلد `dist` ويمكن نشره على أي استضافة تدعم تطبيقات React أحادية الصفحة مع إعادة توجيه المسارات إلى `index.html`.

## المساهمة

نرحب بالمساهمات والتحسينات:

1. أنشئ فرعًا جديدًا للميزة أو الإصلاح.
2. نفذ التغييرات واتبع نمط الكود الموجود.
3. شغّل التحقق قبل تقديم التغييرات:

   ```bash
   npm run lint
   npm run build
   ```

4. افتح Pull Request يوضح الغرض من التغيير وآلية الاختبار.

## الترخيص

لا يتضمن المشروع حاليًا ملف ترخيص. يُنصح بإضافة رخصة مناسبة قبل الاستخدام التجاري أو توزيع المشروع.

---

<div align="center">

مستودع المشروع: [EngOmarDr/internet-app-proj](https://github.com/EngOmarDr/internet-app-proj)

</div>
