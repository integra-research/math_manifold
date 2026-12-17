---
id: "ladr-map"
title: "Линейная алгебра Шелдона Акслера"
aliases: ["Акслер — Linear Algebra Done Right","Карта курса Акслера"]
type: "map"
status: canonical
publish: true
areas: ["linear-algebra"]
concepts: ["linear-map","invariant-subspace","spectral-theorem","multilinear-form"]
prerequisites: []
ai_domains: ["scientific-machine-learning"]
level: "intermediate"
created: "2026-12-07"
updated: 2026-12-17
source_refs:
  - id: axler-linear-algebra-done-right-4e
    pages: "xii–xvi, 1–382"
    role: primary
---

# Линейная алгебра Шелдона Акслера

Разбор четвёртого издания *Linear Algebra Done Right*. Главный объект курса — линейное отображение. Один оператор можно ограничить на инвариантное подпространство, спустить на факторпространство или записать в другом базисе. Эти способы увидеть его структуру ведут к собственным числам, разложениям и детерминанту.

В первых главах дифференцирование на многочленах служит сквозным примером. Появятся ядро постоянных функций, ранг два на квадратичных многочленах, минимальный многочлен $t^3$ и цепочка Жордана. Четвертьповорот плоскости даёт второй пример. Над $\mathbb R$ у него нет собственных направлений, а комплексификация раскрывает пару собственных чисел $i$ и $-i$. В последней главе знакопеременная форма объясняет, как ориентированный объём реагирует на действие оператора.

![Независимые направления, инвариантная прямая и геометрия линейного отображения](80_assets/axler-linear-algebra/gpt-image-v1/ladr-invariant-directions-v2.png)

*Схема к главе 5. Действие сдвига видно по одной неизменной прямой и изменённым вертикальным направлениям. Числа и условия доказательства приведены в модуле.*

## Маршрут по девяти главам

| Глава | Что читаем |
|---|---|
| [1. Векторные пространства](30_mathematics/axler-linear-algebra/modules/ladr-01-vector-spaces) | С. 1–26 |
| [2. Базис и размерность](30_mathematics/axler-linear-algebra/modules/ladr-02-finite-dimensional) | С. 27–50 |
| [3. Линейные отображения, факторы и двойственность](30_mathematics/axler-linear-algebra/modules/ladr-03-linear-maps) | С. 51–118 |
| [4. Многочлены и их корни](30_mathematics/axler-linear-algebra/modules/ladr-04-polynomials) | С. 119–131 |
| [5. Спектр без детерминанта](30_mathematics/axler-linear-algebra/modules/ladr-05-eigenvalues) | С. 132–180 |
| [6. Скалярное произведение и проекции](30_mathematics/axler-linear-algebra/modules/ladr-06-inner-products) | С. 181–226 |
| [7. Спектральная теорема и SVD](30_mathematics/axler-linear-algebra/modules/ladr-07-structured-operators) | С. 227–296 |
| [8. Корневые подпространства и форма Жордана](30_mathematics/axler-linear-algebra/modules/ladr-08-complex-operators) | С. 297–331 |
| [9. Формы, детерминант и тензоры](30_mathematics/axler-linear-algebra/modules/ladr-09-multilinear) | С. 332–382 |

[[ladr-source-map|Указатель 35 крупных частей и десяти результатов из предисловия]] · [[axler-linear-algebra-done-right-4e|Карточка книги]] · [[ladr-lab|Вычислительная лаборатория]]

## Переходы к соседним разделам

| Вопрос | Механизм у Акслера | Продолжение в атласе |
|---|---|---|
| Какие параметры дают один результат? | [Факторизация через ядро](30_mathematics/axler-linear-algebra/theorems/ladr-claim-quotient-duality) | [Поиск закона по траекториям](30_mathematics/automated-physics-informed-ml/theorems/apiml-claim-identifiability) использует пересечение ядер. [QR и численный ранг](30_mathematics/computational-algebra-principles/modules/cap-a04-qr-numerical-rank) рассматривают измеримый разрыв при ошибках данных. |
| Откуда берутся собственные числа? | [Аннулирующий многочлен и полное разложение на множители](30_mathematics/axler-linear-algebra/theorems/ladr-claim-spectrum-without-determinants) | [Минимальный многочлен и корневые подпространства у Босса](30_mathematics/linear-algebra/modules/05-annihilating-polynomials-root-spaces) добавляют каноническую структуру, [численная локализация](30_mathematics/numerical-analysis/modules/04-spectral-localization-and-perturbation) — чувствительность спектра. |
| Как выбрать ближайшее поле из подпространства? | [Перпендикулярный остаток и псевдообратное](30_mathematics/axler-linear-algebra/modules/ladr-06-inner-products#6c-проекции-мнк-и-псевдообратное) | [Функциональный анализ](10_maps/functional-analysis) продолжает теорию проекций в гильбертовых пространствах. Замкнутость подпространства становится существенной предпосылкой. |
| Какую ошибку даёт потеря малых направлений? | [Лучшее приближение ранга \(k\)](30_mathematics/axler-linear-algebra/theorems/ladr-claim-best-low-rank) | [SVD, PCA и сжатие](50_bridges/svd-pca-compression-lora) уточняют, что измеряется в задачах по данным. [Курс Тыртышникова](30_mathematics/tyrtyshnikov-video-2026/tva-map) развивает крестовые приближения. |
| Как извлечь ортогональный множитель? | [Изометрии и полярное разложение](30_mathematics/axler-linear-algebra/modules/ladr-07-structured-operators#7f-следствия-svd) | [Матричные многообразия](30_mathematics/matrix-manifolds-manopt/mda-map) используют ортогональное ограничение при построении шагов оптимизации. |
| Что происходит около вырожденного собственного значения? | [Цепочки и рост ядер](30_mathematics/axler-linear-algebra/modules/ladr-08-complex-operators#8c-квадратные-корни-и-форма-жордана) | [Жорданова форма](30_mathematics/linear-algebra/theorems/jordan-canonical-form) описывает точные блоки. [Вычислительные методы](30_mathematics/numerical-analysis/modules/12-shifted-qr-and-svd) выделяют устойчивые вычислительные представления. |
| Как возникают детерминант и тензор? | [Форма верхней степени](30_mathematics/axler-linear-algebra/theorems/ladr-claim-alternating-forms) и [универсальное свойство произведения](30_mathematics/axler-linear-algebra/modules/ladr-09-multilinear#9d-тензорное-произведение) | [Алгебра и геометрия тензоров](30_mathematics/tyrtyshnikov-tensors-2023-2024/tga-map) начинает с разложимых тензоров и геометрии ранга. [Принцип максимального объёма](30_mathematics/computational-algebra-principles/modules/cap-01-volume-coefficients) применяет определитель к выбору строк и столбцов. |

В курсе Босса удобно начинать с канонических форм. Курс Акслера даёт путь к ним от базиса и ядра. При чтении численного анализа можно начать с глав 6–7, затем вернуться к факторпространствам и двойственным отображениям. При чтении курса тензоров вход через главу 9 опирается на двойственные базисы из §3F.

## Как читать доказательства и рисунки

Ссылки на печатные страницы и номера теорем ведут к книге. Пометка **«Доказательство в атласе»** обозначает самостоятельный вывод с указанными предпосылками. **«Перенос»** связывает точное утверждение с вычислительной задачей и указывает, что следует дополнительно проверить. Иллюстрации показывают геометрию, а численные проверки в лаборатории воспроизводятся по формулам и коду.

## Связь с курсом Савова

[[30_mathematics/savov-linear-algebra/modules/sav-06-transformations|Операторы и смена базиса на вычислительных примерах Савова]].

## Связь с курсом Кранца

[[30_mathematics/krantz-functional-analysis/modules/kfa-08-spectrum|Как заменить собственный базис спектральной мерой]].
