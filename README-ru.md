# doc_extractor

Синхронное извлечение текста из PDF, изображений/сканов (OCR), DOCX и TXT.

**Не входит в пакет:** HTTP API, async-обёртки, RAG/эмбеддинги. Потоки и FastAPI — на стороне вызывающего кода.

English: [README.md](README.md)

## Установка

```bash
pip install "doc_extractor @ git+https://github.com/VKunomas/doc_extractor.git"
# или локально:
pip install -e .
```

## Требования

- Python >= 3.11
- Системные зависимости (не ставятся через pip):
  - **Tesseract OCR** (языки `rus` / `eng` по необходимости)
  - **poppler** (для растеризации PDF в `pdf2image`)

## Публичный API

| Символ | Вход | Выход |
|--------|------|--------|
| `extract_text_from_pdf` | `file_path: str` | `str` |
| `extract_text_with_ocr` | `file_path: str` (PDF или картинка) | `str` |
| `extract_text_from_docx` | `file_path: str` | `str` |
| `extract_text_from_txt` | `file_path: str` | `str` (UTF-8, запасной CP1251) |

Все точки входа **синхронные**: сначала сохраните файл на диск, затем передайте путь. Пустой результат → `""` (решение о 422 за вызывающим кодом).

```python
from doc_extractor import (
    extract_text_from_pdf,
    extract_text_with_ocr,
    extract_text_from_docx,
    extract_text_from_txt,
)

text = extract_text_from_pdf("/path/to/file.pdf")
text = extract_text_with_ocr("/path/to/scan.pdf")  # или .png/.jpg/.jpeg/.webp
text = extract_text_from_docx("/path/to/file.docx")
text = extract_text_from_txt("/path/to/file.txt")
```

## Канонические сценарии

1. Сохранить upload во временный файл с реальным суффиксом (`.pdf`, `.txt`, `.docx`, …).
2. Выбрать extractor по суффиксу.
3. В async-приложении вызывать через `asyncio.to_thread(extractor, path)`.
4. Удалить temp в `finally`.

## Для агентов

- Использовать только четыре публичные функции; внутренности подмодулей — только при расширении пакета.
- Публичный API принимает **путь на диске**, не сырые bytes.
- Для «обычных» PDF — `extract_text_from_pdf`; для сканов/картинок — OCR.
- TXT: UTF-8, затем CP1251; иные кодировки → `RuntimeError`.
- Битый DOCX → `RuntimeError`.
- Не коммитить секреты и чувствительные бинарники в consumer-репозитории.
- Источник правды: этот README и зависимости в `pyproject.toml`.
