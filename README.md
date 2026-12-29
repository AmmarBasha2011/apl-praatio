Last updated: 2026-12-05

# مكتبة praatio للغة APL

مكتبة praatio للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `praatio`.

## التثبيت

```
عمار مكتبة تحميل praatio
```

أو من داخل مشروعك:

```apl
استورد praatio
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `praatio`، فلازم تكون متسطبة:

```
pip install praatio
```

## الكلمات اللي بتضيفها

**249 عنصراً عربياً** (الدوال: 204، الثوابت: 45).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `براتيو_اوديو_اقرأ_فراميس_عند_تيميس` | `praatio.audio.readFramesAtTimes` | دالة |
| `براتيو_اوديو_اقرأ_فراميس_عند_وقت` | `praatio.audio.readFramesAtTime` | دالة |
| `براتيو_اوديو_اوديو_جينيراتور` | `praatio.audio.AudioGenerator` | دالة |
| `براتيو_اوديو_اوديو_جينيراتور_بويلد_سين_واف_جينيراتور` | `praatio.audio.AudioGenerator.buildSineWaveGenerator` | دالة |
| `براتيو_اوديو_اوديو_جينيراتور_جينيرات_سيلينك` | `praatio.audio.AudioGenerator.generateSilence` | دالة |
| `براتيو_اوديو_اوديو_جينيراتور_جينيرات_سين_واف` | `praatio.audio.AudioGenerator.generateSineWave` | دالة |
| `براتيو_اوديو_اوديو_جينيراتور_فروم_واف` | `praatio.audio.AudioGenerator.fromWav` | دالة |
| `براتيو_اوديو_جلب_دوراتيون` | `praatio.audio.getDuration` | دالة |
| `براتيو_اوديو_كالكولات_أقصى_امبليتود` | `praatio.audio.calculateMaxAmplitude` | دالة |
| `براتيو_اوديو_كونفيرت_إلى_بايتات` | `praatio.audio.convertToBytes` | دالة |
| `براتيو_اوديو_كونفيرت_فروم_بايتات` | `praatio.audio.convertFromBytes` | دالة |
| `براتيو_اوديو_كويري_واف` | `praatio.audio.QueryWav` | دالة |
| `براتيو_اوديو_كويري_واف_جلب_سامبليس` | `praatio.audio.QueryWav.getSamples` | دالة |
| `براتيو_اوديو_كويري_واف_جلب_فراميس` | `praatio.audio.QueryWav.getFrames` | دالة |
| `براتيو_اوديو_مجرد_واف` | `praatio.audio.AbstractWav` | دالة |
| `براتيو_اوديو_مجرد_واف_اوتبوت_فراميس` | `praatio.audio.AbstractWav.outputFrames` | دالة |
| `براتيو_اوديو_مجرد_واف_جد_نيريست_زيرو_كروسينج` | `praatio.audio.AbstractWav.findNearestZeroCrossing` | دالة |
| `براتيو_اوديو_مجرد_واف_جلب_سامبليس` | `praatio.audio.AbstractWav.getSamples` | دالة |
| `براتيو_اوديو_مجرد_واف_جلب_فراميس` | `praatio.audio.AbstractWav.getFrames` | دالة |
| `براتيو_اوديو_واف` | `praatio.audio.Wav` | دالة |
| `براتيو_اوديو_واف_أدرج` | `praatio.audio.Wav.insert` | دالة |
| `براتيو_اوديو_واف_احذف_سيجمينت` | `praatio.audio.Wav.deleteSegment` | دالة |
| `براتيو_اوديو_واف_افتح` | `praatio.audio.Wav.open` | دالة |
| `براتيو_اوديو_واف_جديد` | `praatio.audio.Wav.new` | دالة |
| `براتيو_اوديو_واف_جلب_سامبليس` | `praatio.audio.Wav.getSamples` | دالة |
| `براتيو_اوديو_واف_جلب_سوبواف` | `praatio.audio.Wav.getSubwav` | دالة |
| `براتيو_اوديو_واف_جلب_فراميس` | `praatio.audio.Wav.getFrames` | دالة |
| `براتيو_اوديو_واف_ريبلاك_سيجمينت` | `praatio.audio.Wav.replaceSegment` | دالة |
| `براتيو_اوديو_واف_ساف` | `praatio.audio.Wav.save` | دالة |
| `براتيو_اوديو_واف_كونكاتينات` | `praatio.audio.Wav.concatenate` | دالة |
| `براتيو_اوديو_يكستراكت_سوبواف` | `praatio.audio.extractSubwav` | دالة |
| `براتيو_برات_سكريبتس_انوتات_سيلينسيس` | `praatio.praat_scripts.annotateSilences` | دالة |
| `براتيو_برات_سكريبتس_تشانج_جيندير` | `praatio.praat_scripts.changeGender` | دالة |
| `براتيو_برات_سكريبتس_تشانج_ينتينسيتي` | `praatio.praat_scripts.changeIntensity` | دالة |
| `براتيو_برات_سكريبتس_جلب_بولسيس` | `praatio.praat_scripts.getPulses` | دالة |
| `براتيو_برات_سكريبتس_جلب_سبيكترال_معلومات` | `praatio.praat_scripts.getSpectralInfo` | دالة |
| `براتيو_برات_سكريبتس_جلب_فورمانتس` | `praatio.praat_scripts.getFormants` | دالة |
| `براتيو_برات_سكريبتس_ريسينثيسيز_بيتش` | `praatio.praat_scripts.resynthesizePitch` | دالة |
| `براتيو_برات_سكريبتس_ريسينثيسيز_دوراتيون` | `praatio.praat_scripts.resynthesizeDuration` | دالة |
| `براتيو_براتيو_سكريبتس_اسم_ستيل` | `praatio.praatio_scripts.NameStyle` | دالة |
| `براتيو_براتيو_سكريبتس_اليجن_باونداريس_اكروس_تيرس` | `praatio.praatio_scripts.alignBoundariesAcrossTiers` | دالة |
| `براتيو_براتيو_سكريبتس_اوديو_سبليك` | `praatio.praatio_scripts.audioSplice` | دالة |
| `براتيو_براتيو_سكريبتس_تج_باونداريس_إلى_زيرو_كروسينجس` | `praatio.praatio_scripts.tgBoundariesToZeroCrossings` | دالة |
| `براتيو_براتيو_سكريبتس_سبيل_تشيك_ينتريس` | `praatio.praatio_scripts.spellCheckEntries` | دالة |
| `براتيو_براتيو_سكريبتس_قسّم_اوديو_عند_تير` | `praatio.praatio_scripts.splitAudioOnTier` | دالة |
| `براتيو_براتيو_سكريبتس_قسّم_تير_ينتريس` | `praatio.praatio_scripts.splitTierEntries` | دالة |
| `براتيو_بيانات_بوينتس_افتح_1_D_بوينت_وبجيكت` | `praatio.data_points.open1DPointObject` | دالة |
| `براتيو_بيانات_بوينتس_افتح_2_D_بوينت_وبجيكت` | `praatio.data_points.open2DPointObject` | دالة |
| `براتيو_بيانات_كلاسيس_بوينت_تير_بوينت_تير` | `praatio.data_classes.point_tier.PointTier` | دالة |
| `براتيو_بيانات_كلاسيس_بوينت_تير_بوينت_تير_أدرج_سباك` | `praatio.data_classes.point_tier.PointTier.insertSpace` | دالة |
| `براتيو_بيانات_كلاسيس_بوينت_تير_بوينت_تير_أدرج_ينتري` | `praatio.data_classes.point_tier.PointTier.insertEntry` | دالة |
| `براتيو_بيانات_كلاسيس_بوينت_تير_بوينت_تير_احذف_ينتري` | `praatio.data_classes.point_tier.PointTier.deleteEntry` | دالة |
| `براتيو_بيانات_كلاسيس_بوينت_تير_بوينت_تير_جلب_قيم_عند_بوينتس` | `praatio.data_classes.point_tier.PointTier.getValuesAtPoints` | دالة |
| `براتيو_بيانات_كلاسيس_بوينت_تير_بوينت_تير_ديجيتير` | `praatio.data_classes.point_tier.PointTier.dejitter` | دالة |
| `براتيو_بيانات_كلاسيس_بوينت_تير_بوينت_تير_فاليدات` | `praatio.data_classes.point_tier.PointTier.validate` | دالة |
| `براتيو_بيانات_كلاسيس_بوينت_تير_بوينت_تير_كروب` | `praatio.data_classes.point_tier.PointTier.crop` | دالة |
| `براتيو_بيانات_كلاسيس_بوينت_تير_بوينت_تير_يديت_تيميستامبس` | `praatio.data_classes.point_tier.PointTier.editTimestamps` | دالة |
| `براتيو_بيانات_كلاسيس_بوينت_تير_بوينت_تير_يراس_ريجيون` | `praatio.data_classes.point_tier.PointTier.eraseRegion` | دالة |
| `براتيو_بيانات_كلاسيس_بيانات_بوينت_بوينت_وبجيكت` | `praatio.data_classes.data_point.PointObject` | دالة |
| `براتيو_بيانات_كلاسيس_بيانات_بوينت_بوينت_وبجيكت_1_D` | `praatio.data_classes.data_point.PointObject1D` | دالة |
| `براتيو_بيانات_كلاسيس_بيانات_بوينت_بوينت_وبجيكت_2_D` | `praatio.data_classes.data_point.PointObject2D` | دالة |
| `براتيو_بيانات_كلاسيس_بيانات_بوينت_بوينت_وبجيكت_جلب_بوينتس_ين_ينتيرفال` | `praatio.data_classes.data_point.PointObject.getPointsInInterval` | دالة |
| `براتيو_بيانات_كلاسيس_بيانات_بوينت_بوينت_وبجيكت_ساف` | `praatio.data_classes.data_point.PointObject.save` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تير_تيكستجريد_تير` | `praatio.data_classes.textgrid_tier.TextgridTier` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تير_تيكستجريد_تير_أدرج_سباك` | `praatio.data_classes.textgrid_tier.TextgridTier.insertSpace` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تير_تيكستجريد_تير_أدرج_ينتري` | `praatio.data_classes.textgrid_tier.TextgridTier.insertEntry` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تير_تيكستجريد_تير_ألحق_تير` | `praatio.data_classes.textgrid_tier.TextgridTier.appendTier` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تير_تيكستجريد_تير_اتحاد` | `praatio.data_classes.textgrid_tier.TextgridTier.union` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تير_تيكستجريد_تير_احذف_ينتري` | `praatio.data_classes.textgrid_tier.TextgridTier.deleteEntry` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تير_تيكستجريد_تير_جد` | `praatio.data_classes.textgrid_tier.TextgridTier.find` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تير_تيكستجريد_تير_جديد` | `praatio.data_classes.textgrid_tier.TextgridTier.new` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تير_تيكستجريد_تير_ديجيتير` | `praatio.data_classes.textgrid_tier.TextgridTier.dejitter` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تير_تيكستجريد_تير_رتّب` | `praatio.data_classes.textgrid_tier.TextgridTier.sort` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تير_تيكستجريد_تير_فاليدات` | `praatio.data_classes.textgrid_tier.TextgridTier.validate` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تير_تيكستجريد_تير_كروب` | `praatio.data_classes.textgrid_tier.TextgridTier.crop` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تير_تيكستجريد_تير_يديت_تيميستامبس` | `praatio.data_classes.textgrid_tier.TextgridTier.editTimestamps` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تير_تيكستجريد_تير_يراس_ريجيون` | `praatio.data_classes.textgrid_tier.TextgridTier.eraseRegion` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تيكستجريد` | `praatio.data_classes.textgrid.Textgrid` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تيكستجريد_أدرج_سباك` | `praatio.data_classes.textgrid.Textgrid.insertSpace` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تيكستجريد_أضف_تير` | `praatio.data_classes.textgrid.Textgrid.addTier` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تيكستجريد_ألحق_تيكستجريد` | `praatio.data_classes.textgrid.Textgrid.appendTextgrid` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تيكستجريد_احذف_تير` | `praatio.data_classes.textgrid.Textgrid.removeTier` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تيكستجريد_جديد` | `praatio.data_classes.textgrid.Textgrid.new` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تيكستجريد_جلب_تير` | `praatio.data_classes.textgrid.Textgrid.getTier` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تيكستجريد_ريبلاك_تير` | `praatio.data_classes.textgrid.Textgrid.replaceTier` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تيكستجريد_رينام_تير` | `praatio.data_classes.textgrid.Textgrid.renameTier` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تيكستجريد_ساف` | `praatio.data_classes.textgrid.Textgrid.save` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تيكستجريد_فاليدات` | `praatio.data_classes.textgrid.Textgrid.validate` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تيكستجريد_كروب` | `praatio.data_classes.textgrid.Textgrid.crop` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تيكستجريد_ميرج_تيرس` | `praatio.data_classes.textgrid.Textgrid.mergeTiers` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تيكستجريد_يديت_تيميستامبس` | `praatio.data_classes.textgrid.Textgrid.editTimestamps` | دالة |
| `براتيو_بيانات_كلاسيس_تيكستجريد_تيكستجريد_يراس_ريجيون` | `praatio.data_classes.textgrid.Textgrid.eraseRegion` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_إلى_صحيح_ور_عشري` | `praatio.data_classes.klattgrid.toIntOrFloat` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_بوينت_تير` | `praatio.data_classes.klattgrid.KlattPointTier` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_بوينت_تير_أدرج_سباك` | `praatio.data_classes.klattgrid.KlattPointTier.insertSpace` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_بوينت_تير_أدرج_ينتري` | `praatio.data_classes.klattgrid.KlattPointTier.insertEntry` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_بوينت_تير_احذف_ينتري` | `praatio.data_classes.klattgrid.KlattPointTier.deleteEntry` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_بوينت_تير_جلب_اس_نص` | `praatio.data_classes.klattgrid.KlattPointTier.getAsText` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_بوينت_تير_ديجيتير` | `praatio.data_classes.klattgrid.KlattPointTier.dejitter` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_بوينت_تير_فاليدات` | `praatio.data_classes.klattgrid.KlattPointTier.validate` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_بوينت_تير_كروب` | `praatio.data_classes.klattgrid.KlattPointTier.crop` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_بوينت_تير_موديفي_قيم` | `praatio.data_classes.klattgrid.KlattPointTier.modifyValues` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_بوينت_تير_يديت_تيميستامبس` | `praatio.data_classes.klattgrid.KlattPointTier.editTimestamps` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_بوينت_تير_يراس_ريجيون` | `praatio.data_classes.klattgrid.KlattPointTier.eraseRegion` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_سوب_بوينت_تير` | `praatio.data_classes.klattgrid.KlattSubPointTier` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_سوب_بوينت_تير_جلب_اس_نص` | `praatio.data_classes.klattgrid.KlattSubPointTier.getAsText` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_كونتينير_تير` | `praatio.data_classes.klattgrid.KlattContainerTier` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_كونتينير_تير_جلب_اس_نص` | `praatio.data_classes.klattgrid.KlattContainerTier.getAsText` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_كونتينير_تير_موديفي_سوبتيرس` | `praatio.data_classes.klattgrid.KlattContainerTier.modifySubtiers` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_ينتيرميديات_تير` | `praatio.data_classes.klattgrid.KlattIntermediateTier` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلات_ينتيرميديات_تير_جلب_اس_نص` | `praatio.data_classes.klattgrid.KlattIntermediateTier.getAsText` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلاتجريد` | `praatio.data_classes.klattgrid.Klattgrid` | دالة |
| `براتيو_بيانات_كلاسيس_كلاتجريد_كلاتجريد_ساف` | `praatio.data_classes.klattgrid.Klattgrid.save` | دالة |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_تير` | `praatio.data_classes.interval_tier.IntervalTier` | دالة |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_تير_أدرج_سباك` | `praatio.data_classes.interval_tier.IntervalTier.insertSpace` | دالة |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_تير_أدرج_ينتري` | `praatio.data_classes.interval_tier.IntervalTier.insertEntry` | دالة |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_تير_احذف_ينتري` | `praatio.data_classes.interval_tier.IntervalTier.deleteEntry` | دالة |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_تير_تقاطع` | `praatio.data_classes.interval_tier.IntervalTier.intersection` | دالة |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_تير_جلب_قيم_ين_ينتيرفالس` | `praatio.data_classes.interval_tier.IntervalTier.getValuesInIntervals` | دالة |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_تير_جلب_نون_ينتريس` | `praatio.data_classes.interval_tier.IntervalTier.getNonEntries` | دالة |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_تير_ديجيتير` | `praatio.data_classes.interval_tier.IntervalTier.dejitter` | دالة |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_تير_فاليدات` | `praatio.data_classes.interval_tier.IntervalTier.validate` | دالة |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_تير_فرق` | `praatio.data_classes.interval_tier.IntervalTier.difference` | دالة |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_تير_كروب` | `praatio.data_classes.interval_tier.IntervalTier.crop` | دالة |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_تير_مورف` | `praatio.data_classes.interval_tier.IntervalTier.morph` | دالة |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_تير_ميرج_لابيلس` | `praatio.data_classes.interval_tier.IntervalTier.mergeLabels` | دالة |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_تير_يديت_تيميستامبس` | `praatio.data_classes.interval_tier.IntervalTier.editTimestamps` | دالة |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_تير_يراس_ريجيون` | `praatio.data_classes.interval_tier.IntervalTier.eraseRegion` | دالة |
| `براتيو_بيتش_اند_ينتينسيتي_جلب_بيتش_ميسوريس` | `praatio.pitch_and_intensity.getPitchMeasures` | دالة |
| `براتيو_بيتش_اند_ينتينسيتي_جينيرات_PI_ميسوريس` | `praatio.pitch_and_intensity.generatePIMeasures` | دالة |
| `براتيو_بيتش_اند_ينتينسيتي_حمّل_وقت_سيريس_بيانات` | `praatio.pitch_and_intensity.loadTimeSeriesData` | دالة |
| `براتيو_بيتش_اند_ينتينسيتي_ديتيكت_بيتش_يرورس` | `praatio.pitch_and_intensity.detectPitchErrors` | دالة |
| `براتيو_بيتش_اند_ينتينسيتي_يكستراكت_PI` | `praatio.pitch_and_intensity.extractPI` | دالة |
| `براتيو_بيتش_اند_ينتينسيتي_يكستراكت_بيتش` | `praatio.pitch_and_intensity.extractPitch` | دالة |
| `براتيو_بيتش_اند_ينتينسيتي_يكستراكت_بيتش_تير` | `praatio.pitch_and_intensity.extractPitchTier` | دالة |
| `براتيو_بيتش_اند_ينتينسيتي_يكستراكت_ينتينسيتي` | `praatio.pitch_and_intensity.extractIntensity` | دالة |
| `براتيو_تيكستجريد_افتح_تيكستجريد` | `praatio.textgrid.openTextgrid` | دالة |
| `براتيو_كلاتجريد_افتح_كلاتجريد` | `praatio.klattgrid.openKlattgrid` | دالة |
| `براتيو_كلاتجريد_ريسينثيسيز` | `praatio.klattgrid.resynthesize` | دالة |
| `براتيو_كلاتجريد_واف_إلى_كلاتجريد` | `praatio.klattgrid.wavToKlattgrid` | دالة |
| `براتيو_وتيليتيس_تيكستجريد_يو_بارس_تيكستجريد_نص` | `praatio.utilities.textgrid_io.parseTextgridStr` | دالة |
| `براتيو_وتيليتيس_تيكستجريد_يو_جلب_تيكستجريد_اس_نص` | `praatio.utilities.textgrid_io.getTextgridAsStr` | دالة |
| `براتيو_وتيليتيس_تيكستجريد_يو_ري_سيرتش` | `praatio.utilities.textgrid_io.reSearch` | دالة |
| `براتيو_وتيليتيس_كونستانتس_بوينت` | `praatio.utilities.constants.Point` | دالة |
| `براتيو_وتيليتيس_كونستانتس_بيانات_بوينت_أنواع` | `praatio.utilities.constants.DataPointTypes` | دالة |
| `براتيو_وتيليتيس_كونستانتس_تيكستجريد_فورماتس` | `praatio.utilities.constants.TextgridFormats` | دالة |
| `براتيو_وتيليتيس_كونستانتس_خطأ_ريبورتينج_نمط` | `praatio.utilities.constants.ErrorReportingMode` | دالة |
| `براتيو_وتيليتيس_كونستانتس_دوبليكات_ناميس` | `praatio.utilities.constants.DuplicateNames` | دالة |
| `براتيو_وتيليتيس_كونستانتس_كروب_كوليسيون` | `praatio.utilities.constants.CropCollision` | دالة |
| `براتيو_وتيليتيس_كونستانتس_وهيتيسباك_كوليسيون` | `praatio.utilities.constants.WhitespaceCollision` | دالة |
| `براتيو_وتيليتيس_كونستانتس_يراس_كوليسيون` | `praatio.utilities.constants.EraseCollision` | دالة |
| `براتيو_وتيليتيس_كونستانتس_ينتيرفال` | `praatio.utilities.constants.Interval` | دالة |
| `براتيو_وتيليتيس_كونستانتس_ينتيرفال_كوليسيون` | `praatio.utilities.constants.IntervalCollision` | دالة |
| `براتيو_وتيليتيس_مي_ماث_رمس` | `praatio.utilities.my_math.rms` | دالة |
| `براتيو_وتيليتيس_مي_ماث_زنورم_نافذة_صفّي` | `praatio.utilities.my_math.znormWindowFilter` | دالة |
| `براتيو_وتيليتيس_مي_ماث_زنورماليز_بيانات` | `praatio.utilities.my_math.znormalizeData` | دالة |
| `براتيو_وتيليتيس_مي_ماث_زنورماليز_سبيكير_بيانات` | `praatio.utilities.my_math.znormalizeSpeakerData` | دالة |
| `براتيو_وتيليتيس_مي_ماث_صفّي_وقت_سيريس_بيانات` | `praatio.utilities.my_math.filterTimeSeriesData` | دالة |
| `براتيو_وتيليتيس_مي_ماث_ليس_ثان_ور_يكوال` | `praatio.utilities.my_math.lessThanOrEqual` | دالة |
| `براتيو_وتيليتيس_مي_ماث_نوم_إلى_نص` | `praatio.utilities.my_math.numToStr` | دالة |
| `براتيو_وتيليتيس_مي_ماث_وسيط_صفّي` | `praatio.utilities.my_math.medianFilter` | دالة |
| `براتيو_وتيليتيس_مي_ماث_يسكلوس` | `praatio.utilities.my_math.isclose` | دالة |
| `براتيو_وتيليتيس_وتيلس_تشوس_كلوسيست_وقت` | `praatio.utilities.utils.chooseClosestTime` | دالة |
| `براتيو_وتيليتيس_وتيلس_تشيك_هل_وفيرشوت` | `praatio.utilities.utils.checkIsOvershoot` | دالة |
| `براتيو_وتيليتيس_وتيلس_تشيك_هل_ونديرشوت` | `praatio.utilities.utils.checkIsUndershoot` | دالة |
| `براتيو_وتيليتيس_وتيلس_جد` | `praatio.utilities.utils.find` | دالة |
| `براتيو_وتيليتيس_وتيلس_جد_كل` | `praatio.utilities.utils.findAll` | دالة |
| `براتيو_وتيليتيس_وتيلس_جلب_خطأ_ريبورتير` | `praatio.utilities.utils.getErrorReporter` | دالة |
| `براتيو_وتيليتيس_وتيلس_جلب_قيم_ين_ينتيرفال` | `praatio.utilities.utils.getValuesInInterval` | دالة |
| `براتيو_وتيليتيس_وتيلس_جلب_قيمة_عند_وقت` | `praatio.utilities.utils.getValueAtTime` | دالة |
| `براتيو_وتيليتيس_وتيلس_جلب_واف_دوراتيون` | `praatio.utilities.utils.getWavDuration` | دالة |
| `براتيو_وتيليتيس_وتيلس_جلب_ينتيرفال` | `praatio.utilities.utils.getInterval` | دالة |
| `براتيو_وتيليتيس_وتيلس_جلب_ينتيرفالس_ين_ينتيرفال` | `praatio.utilities.utils.getIntervalsInInterval` | دالة |
| `براتيو_وتيليتيس_وتيلس_ريبورت_استثناء` | `praatio.utilities.utils.reportException` | دالة |
| `براتيو_وتيليتيس_وتيلس_ريبورت_نوب` | `praatio.utilities.utils.reportNoop` | دالة |
| `براتيو_وتيليتيس_وتيلس_ريبورت_وارنينج` | `praatio.utilities.utils.reportWarning` | دالة |
| `براتيو_وتيليتيس_وتيلس_ساف_اضمم` | `praatio.utilities.utils.safeZip` | دالة |
| `براتيو_وتيليتيس_وتيلس_سيجن` | `praatio.utilities.utils.sign` | دالة |
| `براتيو_وتيليتيس_وتيلس_شغّل_برات_سكريبت` | `praatio.utilities.utils.runPraatScript` | دالة |
| `براتيو_وتيليتيس_وتيلس_فاليدات_خيار` | `praatio.utilities.utils.validateOption` | دالة |
| `براتيو_وتيليتيس_وتيلس_ماك_دير` | `praatio.utilities.utils.makeDir` | دالة |
| `براتيو_وتيليتيس_وتيلس_نص_إلى_صحيح_ور_عشري` | `praatio.utilities.utils.strToIntOrFloat` | دالة |
| `براتيو_وتيليتيس_وتيلس_يسكاب_كوتيس` | `praatio.utilities.utils.escapeQuotes` | دالة |
| `براتيو_وتيليتيس_وتيلس_ينتيرفال_وفيرلاب_تشيك` | `praatio.utilities.utils.intervalOverlapCheck` | دالة |
| `براتيو_وتيليتيس_وتيلس_ينفيرت_ينتيرفال_قائمة` | `praatio.utilities.utils.invertIntervalList` | دالة |
| `براتيو_وتيليتيس_يرورس_ارجومينت_خطأ` | `praatio.utilities.errors.ArgumentError` | دالة |
| `براتيو_وتيليتيس_يرورس_اوت_من_باوندس` | `praatio.utilities.errors.OutOfBounds` | دالة |
| `براتيو_وتيليتيس_يرورس_بارسينج_خطأ` | `praatio.utilities.errors.ParsingError` | دالة |
| `براتيو_وتيليتيس_يرورس_برات_يكسيكوتيون_فيليد` | `praatio.utilities.errors.PraatExecutionFailed` | دالة |
| `براتيو_وتيليتيس_يرورس_براتيو_استثناء` | `praatio.utilities.errors.PraatioException` | دالة |
| `براتيو_وتيليتيس_يرورس_تير_اسم_يكسيستس_خطأ` | `praatio.utilities.errors.TierNameExistsError` | دالة |
| `براتيو_وتيليتيس_يرورس_تيكستجريد_استثناء` | `praatio.utilities.errors.TextgridException` | دالة |
| `براتيو_وتيليتيس_يرورس_تيكستجريد_حالة_اوتو_موديفيد` | `praatio.utilities.errors.TextgridStateAutoModified` | دالة |
| `براتيو_وتيليتيس_يرورس_تيكستجريد_حالة_خطأ` | `praatio.utilities.errors.TextgridStateError` | دالة |
| `براتيو_وتيليتيس_يرورس_تيميليس_تيكستجريد_تير_استثناء` | `praatio.utilities.errors.TimelessTextgridTierException` | دالة |
| `براتيو_وتيليتيس_يرورس_جد_زيرو_كروسينج_خطأ` | `praatio.utilities.errors.FindZeroCrossingError` | دالة |
| `براتيو_وتيليتيس_يرورس_دوبليكات_تير_اسم` | `praatio.utilities.errors.DuplicateTierName` | دالة |
| `براتيو_وتيليتيس_يرورس_ساف_اضمم_استثناء` | `praatio.utilities.errors.SafeZipException` | دالة |
| `براتيو_وتيليتيس_يرورس_كوليسيون_خطأ` | `praatio.utilities.errors.CollisionError` | دالة |
| `براتيو_وتيليتيس_يرورس_ملف_نوت_فاوند` | `praatio.utilities.errors.FileNotFound` | دالة |
| `براتيو_وتيليتيس_يرورس_نورماليزاتيون_استثناء` | `praatio.utilities.errors.NormalizationException` | دالة |
| `براتيو_وتيليتيس_يرورس_ورونج_خيار` | `praatio.utilities.errors.WrongOption` | دالة |
| `براتيو_وتيليتيس_يرورس_ونيكسبيكتيد_خطأ` | `praatio.utilities.errors.UnexpectedError` | دالة |
| `براتيو_وتيليتيس_يرورس_ينكومباتيبل_تير_خطأ` | `praatio.utilities.errors.IncompatibleTierError` | دالة |
| `براتيو_اوديو_NUM_BITS_IN_A_BYTE` | `praatio.audio.NUM_BITS_IN_A_BYTE` | ثابت |
| `براتيو_اوديو_ZERO_كروسينج_تيميستيب` | `praatio.audio.ZERO_CROSSING_TIMESTEP` | ثابت |
| `براتيو_اوديو_افتراضي_SINE_فريكوينسي` | `praatio.audio.DEFAULT_SINE_FREQUENCY` | ثابت |
| `براتيو_برات_سكريبتس_SOUND_LABEL` | `praatio.praat_scripts.SOUND_LABEL` | ثابت |
| `براتيو_برات_سكريبتس_سيلينك_LABEL` | `praatio.praat_scripts.SILENCE_LABEL` | ثابت |
| `براتيو_براتيو_سكريبتس_اسم_ستيل_LABEL` | `praatio.praatio_scripts.NameStyle.LABEL` | ثابت |
| `براتيو_براتيو_سكريبتس_اسم_ستيل_ألحق` | `praatio.praatio_scripts.NameStyle.APPEND` | ثابت |
| `براتيو_براتيو_سكريبتس_اسم_ستيل_ألحق_NO_I` | `praatio.praatio_scripts.NameStyle.APPEND_NO_I` | ثابت |
| `براتيو_بيانات_كلاسيس_بوينت_تير_POINT_TIER` | `praatio.data_classes.point_tier.POINT_TIER` | ثابت |
| `براتيو_بيانات_كلاسيس_تيكستجريد_MIN_ينتيرفال_طول` | `praatio.data_classes.textgrid.MIN_INTERVAL_LENGTH` | ثابت |
| `براتيو_بيانات_كلاسيس_ينتيرفال_تير_ينتيرفال_TIER` | `praatio.data_classes.interval_tier.INTERVAL_TIER` | ثابت |
| `براتيو_بيتش_اند_ينتينسيتي_HERTZ` | `praatio.pitch_and_intensity.HERTZ` | ثابت |
| `براتيو_بيتش_اند_ينتينسيتي_ونسبيسيفيد` | `praatio.pitch_and_intensity.UNSPECIFIED` | ثابت |
| `براتيو_تيكستجريد_ينتيرفال_TIER` | `praatio.textgrid.INTERVAL_TIER` | ثابت |
| `براتيو_وتيليتيس_تيكستجريد_يو_MIN_ينتيرفال_طول` | `praatio.utilities.textgrid_io.MIN_INTERVAL_LENGTH` | ثابت |
| `براتيو_وتيليتيس_تيكستجريد_يو_POINT_TIER` | `praatio.utilities.textgrid_io.POINT_TIER` | ثابت |
| `براتيو_وتيليتيس_تيكستجريد_يو_ينتيرفال_TIER` | `praatio.utilities.textgrid_io.INTERVAL_TIER` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_MIN_ينتيرفال_طول` | `praatio.utilities.constants.MIN_INTERVAL_LENGTH` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_POINT_TIER` | `praatio.utilities.constants.POINT_TIER` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_بيانات_بوينت_أنواع_PITCH` | `praatio.utilities.constants.DataPointTypes.PITCH` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_بيانات_بوينت_أنواع_POINT` | `praatio.utilities.constants.DataPointTypes.POINT` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_بيانات_بوينت_أنواع_دوراتيون` | `praatio.utilities.constants.DataPointTypes.DURATION` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_تيكستجريد_فورماتس_JSON` | `praatio.utilities.constants.TextgridFormats.JSON` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_تيكستجريد_فورماتس_LONG_تيكستجريد` | `praatio.utilities.constants.TextgridFormats.LONG_TEXTGRID` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_تيكستجريد_فورماتس_SHORT_تيكستجريد` | `praatio.utilities.constants.TextgridFormats.SHORT_TEXTGRID` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_تيكستجريد_فورماتس_تيكستجريد_JSON` | `praatio.utilities.constants.TextgridFormats.TEXTGRID_JSON` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_خطأ_ريبورتينج_نمط_ERROR` | `praatio.utilities.constants.ErrorReportingMode.ERROR` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_خطأ_ريبورتينج_نمط_سيلينك` | `praatio.utilities.constants.ErrorReportingMode.SILENCE` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_خطأ_ريبورتينج_نمط_وارنينج` | `praatio.utilities.constants.ErrorReportingMode.WARNING` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_دوبليكات_ناميس_ERROR` | `praatio.utilities.constants.DuplicateNames.ERROR` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_دوبليكات_ناميس_رينام` | `praatio.utilities.constants.DuplicateNames.RENAME` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_كروب_كوليسيون_LAX` | `praatio.utilities.constants.CropCollision.LAX` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_كروب_كوليسيون_ترونكاتيد` | `praatio.utilities.constants.CropCollision.TRUNCATED` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_كروب_كوليسيون_صارم` | `praatio.utilities.constants.CropCollision.STRICT` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_وهيتيسباك_كوليسيون_ERROR` | `praatio.utilities.constants.WhitespaceCollision.ERROR` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_وهيتيسباك_كوليسيون_NO_تشانج` | `praatio.utilities.constants.WhitespaceCollision.NO_CHANGE` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_وهيتيسباك_كوليسيون_SPLIT` | `praatio.utilities.constants.WhitespaceCollision.SPLIT` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_وهيتيسباك_كوليسيون_ستريتش` | `praatio.utilities.constants.WhitespaceCollision.STRETCH` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_يراس_كوليسيون_ERROR` | `praatio.utilities.constants.EraseCollision.ERROR` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_يراس_كوليسيون_ترونكات` | `praatio.utilities.constants.EraseCollision.TRUNCATE` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_يراس_كوليسيون_كاتيجوريكال` | `praatio.utilities.constants.EraseCollision.CATEGORICAL` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_ينتيرفال_TIER` | `praatio.utilities.constants.INTERVAL_TIER` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_ينتيرفال_كوليسيون_ERROR` | `praatio.utilities.constants.IntervalCollision.ERROR` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_ينتيرفال_كوليسيون_MERGE` | `praatio.utilities.constants.IntervalCollision.MERGE` | ثابت |
| `براتيو_وتيليتيس_كونستانتس_ينتيرفال_كوليسيون_ريبلاك` | `praatio.utilities.constants.IntervalCollision.REPLACE` | ثابت |
