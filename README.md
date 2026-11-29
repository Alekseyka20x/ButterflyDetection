# ButterflyDetection

Детекция взрослых дневных и ночных бабочек на фотографиях iNaturalist.

Командный набор для сравнения моделей содержит 400 фотографий CC0. На 276 снимках размечено 289 рамок, ещё на 124 подтверждено отсутствие целевых объектов. [Датасет и итоговая разметка на Kaggle](https://www.kaggle.com/datasets/putis1/butterflies)

Проекты в Яндекс Заданиях — [разметка рамок](https://tasks.yandex.ru/requester/project/11762) и [независимое ревью разметки](https://tasks.yandex.ru/requester/project/11763).

## Запуск на Kaggle

Импортируйте нужный блокнот в Kaggle, выберите GPU Tesla T4 и включите Internet для загрузки весов моделей. Подключите вход для выбранного блокнота через **Add Input** и нажмите **Run All**. Первая ячейка кода устанавливает `transformers==4.57.6`, `ultralytics==8.3.235` и `accelerate==1.12.0`.

| Блокнот | Вход | Результат |
|---|---|---|
| [Сравнение моделей](butterfly_models.ipynb) | [Командный датасет с эталонной разметкой](https://www.kaggle.com/datasets/putis1/butterflies) | [results.zip](results/results.zip) с лидербордом, предсказаниями, настройками и метриками по группам. В Kaggle архив сохраняется в `/kaggle/working/` |
| [Финальный инференс](butterfly_final_inference.ipynb) | [Экзаменационный dataset_test.jsonl](dataset_test.jsonl) с ID и ссылками на 400 оригинальных фото. Для подключения загрузите файл как Kaggle Dataset | [submission.jsonl](results/submission.jsonl) с нормализованными рамками для Контеста. Последняя ячейка выводит путь к файлу |

На командном наборе лучший object F1 при IoU $\geq$ 0,5 составил **0,9128**. В финальном блокноте YOLOv8x-OIV7 и Qwen3-VL-2B-Instruct находят объекты независимо. Ансамбль сопоставляет их рамки при IoU $\geq$ 0,5 и усредняет координаты каждой пары.
