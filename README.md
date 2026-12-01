# ClassRoll

**Offline attendance and class points for teachers. Android app.**
إنشاء أحمد سيد

![List](docs/screenshot-list.png) ![Arabic](docs/screenshot-arabic.png) ![Picker](docs/screenshot-pick.png)

## What it does
- Several classes, each with its own student list.
- Tap a student to cycle Present, Late, Absent. One button marks everyone present.
- Points per student with + and -.
- "Pick someone" chooses a random student for a question.
- Paste a list of names to add students fast.
- Export attendance as CSV and share it from the phone.
- English and Arabic (right-to-left). Works with no internet. Data stays on the phone.

## Install
Download `ClassRoll.apk` from the [Releases](../../releases) page and open it on your Android phone (allow installs from your browser when asked).

## Build
Open in Android Studio, or run `gradle assembleDebug`. The GitHub Actions workflow builds the APK when a version tag is pushed.

## What was tested
- The interface was opened in desktop Chrome at phone size, in English and Arabic.
- The APK is built by GitHub Actions. It was **not run on a real Android phone** by the author. If something breaks on your device, please open an issue.

---

## بالعربي
**كشف حضور ونقاط للفصل بدون إنترنت. تطبيق أندرويد.**
إنشاء أحمد سيد

- فصول متعددة، لكل فصل قائمة طلابه.
- اضغط على الطالب ليتغير بين حاضر ومتأخر وغائب، وزر لتحضير الكل.
- نقاط لكل طالب، واختيار عشوائي لطالب للإجابة.
- إضافة الطلاب بلصق الأسماء، وتصدير الحضور CSV ومشاركته.
- عربي وإنجليزي، والبيانات تبقى على الهاتف.

**التثبيت:** نزّل ملف `ClassRoll.apk` من صفحة Releases وافتحه على هاتفك.

**الاختبار:** الواجهة جُربت في متصفح كروم بحجم الهاتف بالعربي والإنجليزي. ملف APK بُني تلقائيا عبر GitHub Actions ولم يُجرَّب على هاتف حقيقي.

## License
MIT
