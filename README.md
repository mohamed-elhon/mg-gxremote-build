# MG GX Remote — build pipeline

ريبو البناء العام لتطبيق **MG GX Remote** (لا يحتوي على سورس التطبيق).

- السورس في الريبو الخاص `mohamed-elhon/mg-gxremote`.
- الـworkflow `.github/workflows/android-release.yml` يسحب السورس عبر `secrets.SRC_TOKEN`، يبني APK موقّع (arm64-v8a / armeabi-v7a / x86_64 + APK عام universal) وينشر Release هنا.
- التحديث الذاتي في التطبيق يقرأ آخر إصدار من هذا الريبو:
  `https://api.github.com/repos/mohamed-elhon/mg-gxremote-build/releases/latest`

## الإصدار

- ارفع tag بصيغة `vX.Y.Z` (مثال `v1.1.9`) على هذا الريبو → يشتغل الـworkflow وينشر Release بنفس التاج.
- أو شغّل الـworkflow يدويًا (workflow_dispatch) واكتب رقم الإصدار في خانة `version`.
- الـversionName والـversionCode ييجوا من سطر `version:` في `app/pubspec.yaml` في السورس (مثال `1.1.9+12`).

## الـSecret المطلوب

`SRC_TOKEN`: توكن fine-grained معمول على `mohamed-elhon/mg-gxremote` فقط، صلاحية **Contents: Read-only**، مضاف هنا في Settings → Secrets and variables → Actions.
