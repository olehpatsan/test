🚀 Как работать с этим репозиторием
📦 Установка
Клонируйте репозиторий:

git clone https://github.com/olehpatsan/test.git
cd test

(Рекомендуется) создайте виртуальное окружение:

python -m venv venv

source venv/bin/activate  # Windows: venv\Scripts\activate

Установите зависимости:

pip install -r requirements.txt

🧪 Запуск тестов (если есть)

pytest

📚 Генерация документации (Sphinx)
Перейдите в папку документации:

cd docs
Сгенерируйте HTML-документацию:

make html
Откройте в браузере:

open _build/html/index.html  # Windows: start _build/html/index.html

🚀 Автопубликация документации
Документация автоматически собирается и публикуется на GitHub Pages при каждом коммите в ветку main.


🛠️ Основные команды разработки

<img width="619" height="226" alt="image" src="https://github.com/user-attachments/assets/79269a9b-c3bd-4d94-8717-3626fc529d85" />
