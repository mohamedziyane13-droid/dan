# Veritas

تطبيق Windows مبني بـ Electron + React + Python لتحسين صور التحقيقات واستخراج الوجوه والبحث عن التشابه.

## التشغيل

```powershell
npm install
python -m pip install -r backend/requirements.txt
npm run dev
```

## بناء EXE

```powershell
python -m pip install pyinstaller
npm run dist:win
```

سيظهر ملف التثبيت والنسخة المحمولة داخل `release/`.

## النماذج الاختيارية

ضع ملفات النماذج داخل `backend/models/`:

- `GFPGANv1.4.pth` لتوضيح الوجوه عبر GFPGAN.
- نماذج Real-ESRGAN المناسبة عند تثبيت الحزمة.

إذا لم تكن النماذج مثبتة، يستعمل التطبيق تحسينات محلية بـ Pillow/OpenCV متى توفرت.
