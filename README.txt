# Пайплайн предобработки данных, извлечения признаков и классификации (PD / HEALTHY)

Проект предназначен для обработки данных инерциальных датчиков (акселерометр и гироскоп) при анализе походки и поворотов в группах **PD** и **HEALTHY**, извлечения биомеханических/спектральных признаков и обучения моделей классификации с вложенной кросс-валидацией по пациентам (Nested LOGO-CV).

---

## Ноутбуки пайплайна

1. `01_segmentation_and_raw_export.ipynb` — загрузка сырых файлов сессий (`AccelerometerUncalibrated.csv`, `Gyroscope.csv`), вычисление `magnitude` и интегрированного угла `yaw`, разметка сегментов (`segment_1`, `segment_2`) и конечной точки (`point_5`) вручную (через интерактивный `PointSelector`) или из авторазметки (`T1–T5`) / готовых JSON, сохранение сегментированных таблиц в `*_raw_data.xlsx`.
2. `02_filtering_and_peak_detection.ipynb` — полосовая фильтрация и нормализация сигналов по осям (`X`, `Y`, `Z`, `magnitude`), поиск пиков и впадин, сохранение графиков (`*.png`), таблиц экстремумов (`*_peaks.xlsx`) и фильтрованных сигналов (`*_filtered.xlsx`)[cite: 2].
3. `03_feature_extraction_and_spectra.ipynb` — расчёт временных, частотных, спектральных (`Freeze Index`), нелинейных (`sample_entropy`) и биомеханических признаков по сегментам, построение графиков спектров и формирование агрегированных таблиц признаков (`features_by_segment.xlsx`, `features_by_session.xlsx`, `features_by_patient.xlsx`)[cite: 1].
4. `04_pd_classification_nested_logo.ipynb` — обучение и оценка моделей классификации (`Logistic Regression`, `SVC`, `Random Forest`, `Gaussian NB`, `KNN`) по таблице признаков с использованием Nested Leave-One-Group-Out CV по `patient_id`, отбором признаков, подбором гиперпараметров (Optuna) и расчётом метрик на уровне записей и пациентов[cite: 4].

---

## Настройка путей пользователем

Во всех ноутбуках корневая директория данных задаётся через переменную `DEFAULT_DATA_ROOT` или переменную окружения `PD_DATA_ROOT`:

- **Способ 1 (в коде ноутбука):** измените значение `DEFAULT_DATA_ROOT` в первой ячейке кода на путь к вашей папке с данными (например, `Path(r"D:\datasets\PD_HC_data")`).
- **Способ 2 (переменная окружения):** перед запуском задайте `PD_DATA_ROOT` (в Windows PowerShell: `$env:PD_DATA_ROOT="D:\datasets\PD_HC_data"`, в Linux/macOS: `export PD_DATA_ROOT="/path/to/data"`).

В ноутбуке `04_pd_classification_nested_logo.ipynb` при необходимости можно дополнительно переопределить путь к конкретному Excel-файлу признаков через `PD_FEATURES_FILE` и папку сохранения моделей через `PD_MODELS_OUT_DIR` (по умолчанию используются `<BASE_PATH>/results/features/features_by_session.xlsx` и `<BASE_PATH>/results/models_nested`)[cite: 1, 4].

---

## Подготавливаемая структура данных

Ниже приведена структура каталогов и файлов, которую необходимо подготовить для запуска этапов и которая формируется в процессе работы ноутбуков.

### 1. Входные сырые данные (для запуска с `01_segmentation_and_raw_export.ipynb`)

```text
<BASE_PATH>/
└── [DHA_1]/                        # опциональная подпапка, если используется в вашей структуре
    └── <GROUP>/                    # HEALTHY или PD
        └── <SESSION_FOLDER>/       # r0 или r1
            ├── Data/
            │   └── <Device>_<PatientID>_<r>_<timestamp>/
            │       ├── AccelerometerUncalibrated.csv
            │       └── Gyroscope.csv
            └── results/
                └── json_data/      # необязательно: готовая разметка сегментов/авторазметка
                    ├── <Device>_<PatientID>_<r>_segments.json
                    ├── <Device>_<PatientID>_<r>_predicted_timestamps.json
                    └── <Device>_<PatientID>_<r>_holdout_timestamps.json

Требования к исходным файлам:

AccelerometerUncalibrated.csv — столбцы time (в наносекундах), x, y, z.

Gyroscope.csv — столбцы time (в наносекундах) и z (или zUncalib).

Имя папки сессии должно содержать минимум три части через _: <Device>_<PatientID>_<r>... (например, Pocof7pro_H19_r0_2025-10-08_12-22-26), чтобы корректно формировался базовый префикс <Device>_<PatientID>_<r>.

JSON-файлы в results/json_data/ могут содержать готовые segment_1 / segment_2 (с опциональным point_5) либо авторазметку с ключами T1_start, T2_turn1_start, T3_walk2_start, T4_turn2_start, T5_end. Если JSON нет, разметка выполняется интерактивно в окне matplotlib