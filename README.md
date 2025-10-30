# 🗺️ **InfraMap — Система анализа размещения государственных учреждений**

<div align="center">

![InfraMap Logo](./docs/images/logo.png)

**Интерактивная платформа для оптимизации размещения государственных учреждений с использованием пространственного анализа и машинного обучения**

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![Django](https://img.shields.io/badge/Django-5.2+-green.svg)](https://djangoproject.com)
[![React](https://img.shields.io/badge/React-18+-blue.svg)](https://react.dev)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen.svg)]()

[🚀 Демо](https://inframap-demo.example.com) • [📖 Документация](./docs/) • [🐛 Issues](https://github.com/inframap/issues)

</div>

---

## 📋 **Оглавление**

- [🎯 О проекте](#-о-проекте)
- [🌟 Основные возможности](#-основные-возможности)
- [🏗️ Архитектура системы](#️-архитектура-системы)
- [🛠️ Технологический стек](#️-технологический-стек)
- [📦 Установка и запуск](#-установка-и-запуск)
- [🔧 Конфигурация](#-конфигурация)
- [📊 Алгоритмы и методы](#-алгоритмы-и-методы)
- [🧪 Тестирование](#-тестирование)
- [🚀 Деплой](#-деплой)
- [🤝 Участие в разработке](#-участие-в-разработке)
- [📄 Лицензия](#-лицензия)

---

## 🎯 **О проекте**

**InfraMap** — это веб-платформа для пространственного анализа и оптимизации размещения **государственных учреждений**: школ, больниц, пожарных станций и других социально значимых объектов.

Система сочетает **геоаналитику**, **машинное обучение** и **интерактивную визуализацию**, чтобы помочь городским администрациям принимать решения на основе данных.

### Цели проекта

- Повысить **эффективность инфраструктурного планирования**
- Выявлять **«провальные зоны»** — участки без доступа к базовым услугам
- Автоматизировать анализ **зон покрытия и доступности**
- Повысить **прозрачность** решений в сфере городского развития

---

## 🌟 **Основные возможности**

### 🗺️ Интерактивная карта
- Многослойная визуализация учреждений  
- Тепловая карта плотности населения  
- Расчет зон покрытия и радиусов доступности  
- Геопоиск и фильтрация по типам объектов  
- Поддержка мобильных устройств  

### 📊 Аналитика и рекомендации
- Анализ инфраструктурного покрытия  
- Определение приоритетных зон для новых объектов  
- Прогнозирование по ML-моделям (KMeans, RandomForest)  
- Генерация интерактивных графиков и отчетов  

### 🎛️ Панель управления
- Настройка параметров анализа (радиус, плотность, тип объекта)  
- Переключение визуальных слоев  
- Экспорт данных и отчетов в CSV/PDF  
- Сравнение сценариев «до» и «после» оптимизации  

---

## 🏗️ **Архитектура системы**

InfraMap построена на **микросервисной архитектуре**, где фронтенд и бэкенд взаимодействуют через REST API.

```

frontend/ (React + Leaflet)
├── pages/
├── components/
└── services/api.js

backend/ (Django + GeoDjango + DRF)
├── apps/
├── models/
├── api/
└── management/commands/

database/ (PostGIS)
├── spatial data
└── OSM imports

````

**🧩 Взаимодействие компонентов:**
Frontend ↔ API Gateway ↔ Django Backend ↔ PostGIS ↔ ML Engine

---

## 🛠️ **Технологический стек**

| Категория | Технологии |
|------------|-------------|
| Backend | Django, Django REST Framework, GeoDjango |
| Frontend | React, Leaflet.js, TailwindCSS |
| Database | PostgreSQL + PostGIS |
| ML / Data | scikit-learn, pandas, numpy |
| DevOps | Docker, Nginx, Gunicorn |
| Deployment | Render / Vercel / AWS / DigitalOcean |

---

## 📦 **Установка и запуск**

### ⚡ Быстрый старт

```bash
git clone https://github.com/yourusername/infra-map.git
cd infra-map
./quick-setup.sh  # для Linux/macOS
# или
quick-setup.bat   # для Windows
````

---

### 🔧 Ручная установка

#### 1️⃣ Backend (Django)

```bash
cd inframap_backend
python -m venv venv
source venv/bin/activate  # или venv\Scripts\activate на Windows
pip install -r req.txt
cp .env.example .env
python manage.py migrate
python manage.py runserver 0.0.0.0:8000
```

#### 2️⃣ Frontend (React)

```bash
cd inframap_frontend
npm install
cp .env.example .env.local
npm run dev
```

---

## 📊 **Алгоритмы и методы**

* **Поиск провальных зон:**
  Пространственный анализ с буферизацией и кластеризацией (DBSCAN, KDTree)

* **Прогнозирование размещения:**
  ML-модели обучены на демографических и инфраструктурных данных

* **Оценка доступности:**
  Расчет радиусов покрытия и транспортной доступности на основе OSM Graph

---

## 🧪 **Тестирование**

```bash
pytest backend/tests/
npm run test --prefix frontend/
```

Покрытие тестов: **80%+**
Интеграционные тесты — через **Postman collection** и **Playwright**.

---

## 🚀 **Деплой**

* Docker + Nginx + Gunicorn для продакшена
* CI/CD через GitHub Actions
* Поддержка переменных окружения (.env)
* Возможность деплоя на **Render**, **Vercel**, **DigitalOcean**

---

## 🤝 **Участие в разработке**

Мы приветствуем вклад от исследователей, студентов и разработчиков!

1. Сделайте форк проекта
2. Создайте ветку (`feature/new-module`)
3. Отправьте Pull Request
4. Опишите изменения в `CHANGELOG.md`

---

## 📄 **Лицензия**

Проект распространяется под лицензией **MIT License**.
См. файл [LICENSE](./LICENSE) для подробностей.

---

### 🧠 Made during **OpenGov Data Hack 2025**

> “InfraMap — инструмент для умного и справедливого городского планирования.”

```