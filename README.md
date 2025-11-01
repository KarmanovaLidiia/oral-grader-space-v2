<<<<<<< HEAD
---
title: Exam Evaluator (RFL)
emoji: 🧠
colorFrom: pink
colorTo: purple
sdk: streamlit
app_file: app.py
python_version: "3.11"
pinned: false
license: mit
---

# 🧠 Автооценка устных ответов (RFL • CatBoost + ruSBERT)

### 📌 Описание
Проект предназначен для автоматической оценки устных ответов на экзаменах по русскому языку как иностранному (RFL).  
Используются модели **CatBoost Q1–Q4** и признаки из **ruSBERT** (эмбеддинги).

---

### 🚀 Быстрый старт

#### 🔹 Локальный запуск

```bash
pip install -r requirements.txt
python src/predict.py -i "data/raw/Данные для кейса.csv" -o "out/predicted.csv"
=======
# Система автоматической оценки ответов на экзамене по русскому языку

## 🎯 Результаты
- **Общая точность (MAE): 0.120 балла**
- Вопрос 1: MAE = 0.106 балла (шкала 0-1)
- Вопрос 2: MAE = 0.069 балла (шкала 0-2)  
- Вопрос 3: MAE = 0.096 балла (шкала 0-1)
- Вопрос 4: MAE = 0.206 балла (шкала 0-2)

>>>>>>> d22c02c (feat: ускорение оценки, обновлён app.py и predict.py)
