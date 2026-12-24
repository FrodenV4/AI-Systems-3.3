# Практична робота 3.3 · Голосові технології та RAG-асистент

[Звіт про виконання роботи](REPORT.md) · [Jupyter Notebook із результатами](3.3.ipynb) · [Скриншоти](screenshots/) · [Умова завдання](https://gitlab.com/ustynov.dmitriy/artificial-systems-course/-/blob/a3bf0e29e32d7f82be2a8b0e614d12d299d37803/modules/03-generative-ai-llm/3.3-practical-speech-tts-rag-assistant/README_ua.md)

У роботі виконано 12 практичних завдань і надано відповіді на 9 контрольних запитань. Блокнот містить код, виведені таблиці, аудіозаписи та відповіді локальної мовної моделі.

| Етап | Основний результат | Скриншоти JupyterLab |
|---|---|---|
| 1–4. Розпізнавання | На чистому записі base.en досягла WER 0%. Після вилучення секунди WER зросла до 8,51%. | [01](screenshots/01.png) · [02](screenshots/02.png) · [03](screenshots/03.png) · [04](screenshots/04.png) |
| 5–8. Синтез і повторне розпізнавання | Найшвидшим був Lessac medium. Кожен із трьох записів дав одну заміну на 47 слів. | [05](screenshots/05.png) · [06](screenshots/06.png) · [07](screenshots/07.png) |
| 9–11. Пошук та генерація | Індекс містить 171 фрагмент. За знайденими матеріалами модель правильно порівняла дві тестові MSE. | [08](screenshots/08.png) · [09](screenshots/09.png) · [10](screenshots/10.png) · [11](screenshots/11.png) · [12](screenshots/12.png) |
| 12. Перевірка меж знань | Модель утрималася від вигадування номера аудиторії. | [13](screenshots/13.png) · [14](screenshots/14.png) |

## Як повторити експерименти

Для перегляду результатів достатньо відкрити звіт або блокнот. Для виконання потрібна структура каталогів курсу, оскільки скрипт індексації знаходить README відносно власного розташування.

Команди для PowerShell з Python 3.12 та Git, починаючи з каталогу, де збережено цей репозиторій:

~~~powershell
git clone https://gitlab.com/ustynov.dmitriy/artificial-systems-course.git course
git -C course checkout a3bf0e29e32d7f82be2a8b0e614d12d299d37803
$lesson = "course/modules/03-generative-ai-llm/3.3-practical-speech-tts-rag-assistant"
Copy-Item ./3.3.ipynb $lesson
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r course/modules/03-generative-ai-llm/requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name artificial-systems-course
.\.venv\Scripts\python.exe -m jupyterlab "$lesson/3.3.ipynb"
~~~

У JupyterLab виберіть ядро створеного середовища та виконайте комірки послідовно. Для першого завантаження ваг і голосів потрібне підключення до мережі. Повторний запуск індексації перебудовує колекцію course_lessons у каталозі assets/chroma_db. Час обчислень і результати повторного синтезу можуть відрізнятися.
