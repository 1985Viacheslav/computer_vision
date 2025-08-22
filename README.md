## CV: Компьютерное зрение и генерация контента

Набор Jupyter-ноутбуков для:
- Поиска круга на изображении (`CV_test.ipynb`, OpenCV + Matplotlib)
- Генерации изображений по текстовому промту (`generate_promt_to_image.ipynb`, Diffusers + SDXL)
- Загрузки видео с Pixabay и наложения логотипа + склейки (`generate_video.ipynb`, requests + moviepy)

### Требования
- Python 3.10–3.12
- Windows 10/11 (подойдёт также macOS/Linux)
- Для видео: установленный ffmpeg (Windows: `choco install ffmpeg` или скачайте с сайта)
- Для ускоренной генерации изображений: GPU с CUDA (опционально)

### Установка
1) Клонируйте проект и откройте терминал в корне репозитория.

2) Создайте виртуальное окружение и активируйте его (Windows PowerShell):
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

3) Установите зависимости:
```powershell
pip install --upgrade pip
pip install -r requirements.txt
```

4) Установите PyTorch под вашу платформу (ВЫБЕРИТЕ один вариант):
- CPU-only:
```powershell
pip install torch --index-url https://download.pytorch.org/whl/cpu
```
- CUDA 12.1:
```powershell
pip install torch --index-url https://download.pytorch.org/whl/cu121
```
- CUDA 11.8:
```powershell
pip install torch --index-url https://download.pytorch.org/whl/cu118
```

5) Настройте переменные окружения:
- Скопируйте пример и заполните секреты:
```powershell
Copy-Item .env.example .env
```
Откройте `.env` и укажите:
- `HF_TOKEN` — токен Hugging Face (опционально для публичных моделей; обязателен для приватных)
- `PIXABAY_API_KEY` — ключ API для Pixabay (обязателен для `generate_video.ipynb`)
- `LOGO_PATH` — путь к изображению логотипа
- `DOWNLOADS_DIR`, `OUTPUT_DIR` — каталоги для загрузок и результатов
- `DEVICE` — `cuda` или `cpu`

6) Убедитесь, что ffmpeg установлен (для `moviepy`). На Windows проще всего через Chocolatey:
```powershell
choco install ffmpeg -y
```
Либо установите вручную и добавьте в PATH.

### Использование
Запустите Jupyter (или VS Code / Cursor с поддержкой ноутбуков):
```powershell
pip install jupyter
jupyter notebook
```

- `CV_test.ipynb`
  - Загружает изображение, масштабирует, детектирует круг по контуру, визуализирует результат.

- `generate_promt_to_image.ipynb`
  - Модель: `segmind/SSD-1B` через `StableDiffusionXLPipeline`.
  - Для лучшей скорости используйте `DEVICE=cuda` и установленный `torch` с CUDA.
  - Поддерживается перевод промтов с русского на английский через `deep-translator`.
  - При необходимости используйте `HF_TOKEN` (см. `.env`).

- `generate_video.ipynb`
  - Использует Pixabay API для загрузки видео по запросу (`PIXABAY_API_KEY`), накладывает логотип (`LOGO_PATH`), сохраняет результат в `OUTPUT_DIR`.
  - Предусмотрено объединение нескольких видео в один ролик.

### Переменные окружения
Смотрите `.env.example` для списка ключей. Файл `.env` добавлен в `.gitignore` и не попадёт в репозиторий.

### Безопасность
- Никогда не коммитьте реальные ключи в репозиторий.
- `.env`, `*.env`, медиаконтент и артефакты сборки исключены в `.gitignore`.

### Структура
- `CV_test.ipynb` — OpenCV пример (поиск круга)
- `generate_promt_to_image.ipynb` — генерация изображений по промту (Diffusers)
- `generate_video.ipynb` — загрузка видео с Pixabay, оверлей логотипа, объединение
- `requirements.txt` — зависимости проекта
- `.env.example` — пример переменных окружения

### Примечания
- При использовании Google Colab скрывайте секреты через Colab Secrets.
- На локальной машине используйте `.env` и не делитесь им публично.
