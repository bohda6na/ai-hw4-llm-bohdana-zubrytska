# UCU AI Homework Report Template

Your report is published as a website in UCU colors. The page is generated from `report.md`, and it shows the date of your repository's last push.

## How to fill

1. Click **Use this template** to create your own **public** repository. If you fork instead, also open the **Actions** tab and enable workflows.
2. Enable GitHub Pages (see [below](#enabling-github-pages)).
3. Edit **`report.md`**:
   - Fill in the header block at the top (`title`, `author`, `course`, `date`).
   - Write the report in Markdown. You can use tables, code blocks, and LaTeX math (`$...$` inline, `$$...$$` for display).
   - Put images in `images/` and reference them as `![caption](images/plot.png)`.
4. Commit and push to `main`. GitHub Actions deploys the site automatically within about a minute, at `https://<username>.github.io/<repo>/`.
5. Submit that link.

## Enabling GitHub Pages

This is a one-time step. GitHub does not copy it to your repository.

1. In your repository, open **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**. It saves as soon as you choose it.
3. Open the **Actions** tab, select the failed **Deploy report** run, and click **Re-run jobs**.

Until you do this, every deploy fails with the error "GitHub Pages is not set up".

## Local preview

```bash
python -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` directly from disk will not work.

## ⚠️ Rules

You may change **only** `report.md` and the `images/` folder.

**Any change to the core website (`index.html`, `assets/`, `.github/`) will annul the grade for the homework.** This includes edits that change how the last-push date is shown.

The last-push date is read from GitHub and is used to check deadlines.



# Ukrainian School Math with Small LLMs — HW4, UCU AI 2026

Розв'язування задач з математики 5 класу українською двома малими моделями — **Gemma-3-4B-it** та **MamayLM-Gemma-3-4B-IT-v1.0**:
промптинг (CoT, few-shot, plan, Python-код, self-consistency), ансамбль стратегій та **LoRA SFT** на перевірених розв'язках
(self-distillation + вчитель Qwen3-4B + власна синтетика).

- Змагання: [Kaggle — Ukrainian School Math with Small LLMs](https://www.kaggle.com/competitions/ukrainian-school-math-slm-hw4-ucu-ai-2026)
- Звіт (1–2 стор.): **`docs/`** → *(посилання на GitHub Pages: TODO)*
- Моделі на Hugging Face:
  - раунд 1: [`bohda6na/mamaylm-ua-math5-lora`](https://huggingface.co/bohda6na/mamaylm-ua-math5-lora) · [`…-merged`](https://huggingface.co/bohda6na/mamaylm-ua-math5-merged)
  - раунд 2: [`bohda6na/mamaylm-ua-math5-lora-v2`](https://huggingface.co/bohda6na/mamaylm-ua-math5-lora-v2) · [`…-merged-v2`](https://huggingface.co/bohda6na/mamaylm-ua-math5-merged-v2)
- Обрані фінальні сабміти Kaggle: *(TODO: назви файлів і публічні скори)*

## Результати (валідація: 400 задач із `train.csv`, фіксований split)

| Конфігурація (MamayLM-4B) | Accuracy |
|---|---|
| `cot` (база) | 0.830 |
| `few` (приклади без розв'язків) | 0.852 |
| `plan` | 0.870 |
| `sc` (5 семплів, T=0.7) | 0.912 |
| `fewcot` (приклади з перевіреними розв'язками) | 0.918 |
| `pot3` (модель пише Python-код) | 0.920 |
| **SFT раунд 1**, `cot` без few-shot | 0.9075 |
| **SFT раунд 2**, `cot` без few-shot | **0.935** |
| Ансамбль стратегій (голосування) | до 0.983 |

Публічний скор Kaggle (30% тесту) для поданих файлів: 0.84925 → 0.96441 → 0.96816 → 0.97378 (діапазон 0.964–0.974 для сильних кандидатів; різниці <0.5 п.п. на публічній частині — у межах шуму).
Детальна методологія, аналіз помилок і невдалі спроби — у звіті.

## Структура репозиторію

```
notebooks/   10 ноутбуків (Kaggle, T4×2), у порядку запуску
docs/        звіт (GitHub Pages)
results/     (опційно) таблиці з вихідних даних ноутбуків, графіки
README.md
```

Дані змагання (`train.csv`, `test.csv`, `sample_submission.csv`) у репозиторій **не включено** — вони завантажуються через Kaggle.

## Порядок запуску ноутбуків

Усі ноутбуки запускаються на Kaggle; кожен наступний бере **вивід попередніх** через *Add Input → Notebooks* (папка `runs/` із кешем прогонів). Перед запуском: *Internet ON*, секрет `HF_TOKEN` (для публікації — з правом **Write**).

| # | Ноутбук | GPU | Орієнт. час | Що робить | Вхід (output) |
|---|---|---|---|---|---|
| 01 | `01_prompting_baselines_gemma_mamay` | 2×T4 | ≈1–5 год | Порівняння стратегій `zero/cot/few/fewcot/plan/pot/pot2/sc` для Gemma і MamayLM на одному val; аналіз по навичках і типах помилок; ансамбль стратегій; перший сабміт | — |
| 02 | `02_pot_fix_and_prompt_ensemble` | 2×T4 | ≈40 хв | Виправлений `pot` (баг кортежу при десятковій комі, `Decimal(float)`), `pot3` («відповідай саме на те, що запитано»), перебір складу ансамблю лише по стратегіях з test-кешем | 01 |
| 03 | `03_sft_data_rejection_sampling` | 2×T4 | ≈1.5 год | Rejection sampling MamayLM на `train_pool` (4 + 8 семплів для важких); фільтри: збіг із золотою відповіддю, `arith_ok`, дедуплікація → `sft/sft_train.jsonl` | 02 |
| 04 | `04_sft_lora_round1_train` | 1×T4 | ≈1.5 год | QLoRA SFT (раунд 1) на даних із 03; злиття адаптера; model card | 03 |
| 05 | `05_publish_to_huggingface` | CPU | ≈15 хв | Публікація адаптера і злитих ваг на HF; докладання файлів процесора з бази | 04 |
| 06 | `06_eval_round1_and_ensemble` | 2×T4 | ≈1.5–2 год | Оцінка `ft` (раунд 1) на val і test; SFT-ефект з bootstrap; змішаний ансамбль | 02 |
| 07 | `07_synthetic_and_qwen3_teacher_data` | 2×T4 | ≈1 год | 9 власних генераторів синтетичних задач (відповіді рахує код); розв'язки Qwen3-4B (вчитель); фільтри → `sft2/` | 03 |
| 08 | `08_sft_lora_round2_train` | 1×T4 | ≈2–2.5 год | QLoRA SFT (раунд 2) на суміші `real + qwen_real + syn`; злиття; публікація `…-v2` | 07 |
| 09 | `09_eval_round2_and_ensemble` | 2×T4 | ≈1.2 год | Оцінка `ft2` на val/test; порівняння раундів; ансамбль | 02, 06 |
| 10 | `10_final_submissions_cpu` | CPU | ≈2 хв | Кандидати на фінальні сабміти за «родинами» (base-only / ft-only / mixed / single) з bootstrap і матрицею збігів | 02, 06, 09 |

Усі прогони кешуються у `runs/{val|test|pool}__{модель}__{стратегія}.jsonl`; повторний запуск не перераховує те, що вже є.

## Відтворюваність

- **Валідація:** `N_VAL=400`, `SEED=42`, стратифікований split з `train.csv`; `val_ids.csv` зберігається ноутбуками 03 і 07. Для всіх порівнянь, ваг ансамблів і вибору складу використовується лише val.
- **Тест** не використовується ні для підбору промптів, ні для ваг, ні для SFT. Єдине використання текстів умов test — виключення збігів із синтетичними задачами (відповіді test не використовуються).
- **Інференс:** vLLM (fp32 на 2×T4 для Gemma/MamayLM, tensor parallel; fp16 для вчителя Qwen3-4B), greedy-декодування для `cot/fewcot/plan/pot*`.
- **SFT:** QLoRA (NF4), LoRA r=16, α=32, dropout 0.05, усі лінійні шари мовної частини; 2 епохи, lr 2e-4, ефективний батч 16, `max_len` 640, loss лише на відповіді; fp16-autocast із GradScaler (NaN-перевірка в перших кроках).
- **Канонічний формат відповіді:** ціле / десяткове з крапкою без зайвих нулів / нескоротний дріб `a/b`; нормалізація (`canon`) однакова для золотих відповідей і прогнозів.

## Дотримання правил змагання

- Відповіді на test дають лише **Gemma-3-4B / MamayLM-4B** (база або дообучені мною); Qwen3-4B використано **лише як вчителя** для навчальних даних.
- Модель сама розв'язує задачі. Python-код пише модель (`pot*`); власний код лише виконує його в обмеженому середовищі. Ручних розв'язувачів, шаблонів чи регулярних виразів для обчислення відповідей на test немає.
- Закриті LLM (GPT, Claude, Gemini тощо) для даних і розв'язків не використовувались; зовнішні копії даних і генератори датасету — теж.
- Синтетичні задачі згенеровані власним кодом; відповіді перевірені незалежним кодом і збігом із вчителем.
- Змішаний ансамбль (база + дообучена) — *див. звіт: окреме обговорення з викладачами*.

## Обмеження (коротко)

Склад ансамблів і слабкі навички для раунду 2 обрано за val; окремої абляції «лише синтетика» немає; публічні різниці в десяті відсотка не значущі. Деталі — у звіті.

## Подяки та посилання

MamayLM (INSAIT), Gemma 3 (Google), Qwen3 (Alibaba), vLLM, Hugging Face Transformers/PEFT/bitsandbytes, Kaggle. Розв'язання HW4 курсу UCU AI 2026 (автори змагання: M. Sumyk, O. Kosovan).
