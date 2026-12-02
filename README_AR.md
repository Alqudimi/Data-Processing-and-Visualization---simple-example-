<div dir="rtl">

# Data Cleaning & Visualization Notebook

[![CI](https://github.com/Alqudimi/Data-Processing-and-Visualization/actions/workflows/ci.yml/badge.svg)](https://github.com/Alqudimi/Data-Processing-and-Visualization/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Alqudimi/Data-Processing-and-Visualization/blob/main/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Alqudimi/Data-Processing-and-Visualization?style=social)](https://github.com/Alqudimi/Data-Processing-and-Visualization/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/Alqudimi/Data-Processing-and-Visualization)](https://github.com/Alqudimi/Data-Processing-and-Visualization/issues)

**دفتر Jupyter تعليمي لتنظيف البيانات وتمثيلها بصرياً**

Educational Jupyter notebook for data cleaning and visualization

> بناء وصيانة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) — Alqudimi Technology · abodx1234freey@gmail.com

---

## جدول المحتويات

- [نظرة عامة](#نظرة-عامة)
- [الميزات الرئيسية](#الميزات-الرئيسية)
- [كيف يعمل](#كيف-يعمل)
- [البدء السريع](#البدء-السريع)
  - [المتطلبات](#المتطلبات)
  - [التثبيت](#التثبيت)
  - [الاستخدام](#الاستخدام)
- [بنية المشروع](#بنية-المشروع)
- [التوثيق](#التوثيق)
- [المساهمة](#المساهمة)
- [الأمان](#الأمان)
- [الترخيص](#الترخيص)
- [الدعم](#الدعم)

## نظرة عامة

This repository contains a Jupyter notebook dedicated to teaching and executing Data Cleaning and Data Visualization steps using the messy_sales_dataset — raw data in, processed CSV out.

**Data Cleaning & Visualization Notebook** أحد مشاريع مجموعة [Alqudimi](https://github.com/Alqudimi?tab=repositories) — ذكاء اصطناعي، معالجة لغة عربية، أدوات مطورين، وهندسة قائمة على الأدلة. هذا المستودع يخدم مجال **ml-edu** وهو من نوع **research**.

**التقنيات المستخدمة:** Python · Jupyter · pandas · matplotlib

## الميزات الرئيسية

- دفتر تعليمي خطوة بخطوة لتنظيف البيانات
- سير عمل التمثيل البصري على المخرجات المنظفة
- البيانات الخام مرفقة في data/raw/
- المخرجات المعالجة محفوظة في data/process/

## كيف يعمل

The notebook walks from raw CSV through cleaning steps (missing values, types, duplicates) to visual charts; outputs are persisted so learners can diff each stage.

## البدء السريع

### المتطلبات

- بايثون 3.11+
- جوبايتر نوت بوك أو JupyterLab

### التثبيت

```bash
pip install -r requirements.txt  # pandas, matplotlib, jupyter
```

### الاستخدام

```bash
jupyter notebook notbook/procssing_data.ipynb
```

## بنية المشروع

| المسار | الغرض |
|---|---|
| `notbook/` | Main cleaning + visualization notebook |
| `data/raw/` | Messy sales dataset |
| `data/process/` | Cleaned output |
| `docs/` | Documentation |

## التوثيق

| المستند | اللغة | الغرض |
|---|---|---|
| [README_AR.md](README_AR.md) | العربية | هذا الملف — الدليل العربي الشامل |
| [README.md](README.md) | English | Project overview in English |
| [docs/GUIDE_AR.md](docs/GUIDE_AR.md) | العربية | الدليل الكامل خطوة بخطوة |
| [docs/GUIDE.md](docs/GUIDE.md) | English | Complete step-by-step guide |
| [docs/FAQ.md](docs/FAQ.md) | عربي + English | الأسئلة الشائعة |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | عربي + English | حل المشاكل الشائعة |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | English | تصميم النظام |
| [docs/SETUP.md](docs/SETUP.md) | English | التهيئة التفصيلية |
| [CONTRIBUTING.md](CONTRIBUTING.md) | English | دليل المساهمة |
| [SECURITY.md](SECURITY.md) | English | سياسة الأمان |

## المساهمة

المساهمات مرحب بها! اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) لمعرفة سير العمل والمعايير. نُقدّر بشكل خاص مساهمات التوثيق بالعربية والإنجليزية معاً.

1. اعمل Fork للمستودع
2. أنشئ فرعاً (`git checkout -b feature/amazing`)
3. ارفع تغييراتك (`git commit -m "إضافة: ميزة رائعة"`)
4. ادفع الفرع (`git push origin feature/amazing`)
5. افتح Pull Request

## الأمان

وجدت مشكلة أمنية؟ اقرأ [SECURITY.md](SECURITY.md) — أبلغ عنها بشكل خاص فقط، وليس عبر المشاكل العامة.

## الترخيص

مرخص بموجب **رخصة MIT** — راجع [LICENSE](LICENSE) للنص الكامل.

```
MIT License — Copyright (c) 2026 Abdulaziz Mohammed Alqudimi
```

## الدعم

- 📖 راجع [التوثيق](#التوثيق) و[الأسئلة الشائعة](docs/FAQ.md) أولاً
- 🐛 [افتح مشكلة](../../issues/new/choose) للأخطاء أو طلبات الميزات
- 📧 راسل المشرف: abodx1234freey@gmail.com
- ⭐ امنح المستودع نجمة إذا ساعدك

---

**[⬆ العودة للأعلى](#readme)**

صُنع بـ ❤️ بواسطة [Abdulaziz Mohammed Alqudimi](https://github.com/Alqudimi) · [Alqudimi Technology](https://github.com/Alqudimi)

</div>
