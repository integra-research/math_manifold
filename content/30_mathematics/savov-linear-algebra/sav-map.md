---
id: "sav-map"
title: "Практическая линейная алгебра Ивана Савова"
aliases: ["Курс Савова","No Bullshit Guide to Linear Algebra"]
type: "map"
status: canonical
publish: true
areas: ["linear-algebra"]
concepts: ["linear-map","projection","rank","markov-chain"]
prerequisites: []
ai_domains: ["scientific-machine-learning"]
level: "intermediate"
created: "2026-12-08"
updated: 2026-12-17
source_refs:
  - id: savov-no-bullshit-linear-algebra-2016
    pages: "iv–ix, 1–504"
    role: primary
---

# Практическая линейная алгебра Ивана Савова

Начнём с вопроса, который можно проверить на маленьком примере. Как по двум измеренным откликам восстановить всю линейную карту датчика? Линейность позволяет собрать её из двух столбцов, а геометрия показывает, какие входы дадут одинаковый выход. Дальше тот же оператор можно читать по-разному. При решении системы важны ведущие переменные, при приближении — ближайшая точка в образе, а при смене базиса — инварианты действия.

Савов развивает именно эту связь счёта, геометрии и абстракции. Разбор следует приложенной редакции v0.91 от 30 апреля 2016 года. В ней десять глав и 78 нумерованных подразделов. В главах о приложениях возвращаются уже знакомые вопросы об образе и ядре. Появляется один новый компонент постановки, например неотрицательность, сохранение вероятности или правило измерения комплексной амплитуды.

![Весовые вклады столбцов и чтение выходов по строкам одной матрицы](80_assets/savov-linear-algebra/gpt-image-v1/sav-rows-columns-v2.png)

*Два чтения $Ax$ полезны в разных постановках. Образ строится из столбцов, а принадлежность правого ядра проверяется по строкам.*

## Порядок чтения

Если линейная алгебра новая, начните с первых трёх глав. Критерий перехода к системам прост. Должно получаться вычислить $Ax$ двумя способами и отличить линейное действие от аффинного сдвига. Если базис уже знаком, начните с главы 4 и на одном примере сравните исключение, пересечение плоскостей и все четыре пространства матрицы. Для прикладного чтения можно взять одну цепочку из таблицы переходов и вернуться к предпосылкам по ссылкам.

| Глава | Страницы | Что проверяем |
|---|---:|---|
| [1. Уравнения, функции и координаты](30_mathematics/savov-linear-algebra/modules/sav-01-math-fundamentals) | 9–88 | Равносильность и допустимые значения |
| [2. Векторы, базисы и комплексные числа](30_mathematics/savov-linear-algebra/modules/sav-02-vectors) | 89–110 | Вектор, его координаты и геометрические произведения |
| [3. Умножение матрицы и линейность](30_mathematics/savov-linear-algebra/modules/sav-03-introduction) | 111–136 | Линейность и два чтения Ax |
| [4. Исключение Гаусса, ранг и обратимость](30_mathematics/savov-linear-algebra/modules/sav-04-computational) | 137–180 | Ведущие переменные, совместность и определитель |
| [5. Прямые, плоскости и проекции](30_mathematics/savov-linear-algebra/modules/sav-05-geometry) | 181–222 | Нормали, проекции и подпространства |
| [6. Линейные отображения и смена базиса](30_mathematics/savov-linear-algebra/modules/sav-06-transformations) | 223–256 | Действие на базис и координатная запись |
| [7. Спектр, скалярное произведение и разложения](30_mathematics/savov-linear-algebra/modules/sav-07-theory) | 257–316 | Собственные и сингулярные направления |
| [8. Линейная алгебра в прикладных задачах](30_mathematics/savov-linear-algebra/modules/sav-08-applications) | 317–390 | Балансы, графы, МНК, коды и Фурье |
| [9. Вероятности, цепи Маркова и PageRank](30_mathematics/savov-linear-algebra/modules/sav-09-probability) | 391–410 | Сохранение массы и сходимость |
| [10. Состояния, измерения и квантовые операции](30_mathematics/savov-linear-algebra/modules/sav-10-quantum) | 411–474 | Амплитуды, измерения и запутанность |

[[sav-source-map|Указатель по 78 подразделам]] · [[sav-appendices|Упражнения и обозначения]] · [[savov-no-bullshit-linear-algebra-2016|Карточка источника]] · [[sav-lab|Вычислительная лаборатория]]

В главах с подходящими темами можно открыть исходные примеры из *Linear Algebra Illustrated*. Рядом с каждым фрагментом указана страница книги. [[sav-saveliev-examples|Оригинальные рисунки и примеры Савельева]].

## Переходы к другим разделам атласа

| Задача | Что даёт курс Савова | Продолжение |
|---|---|---|
| Узнать, какие входы различимы | [Исключение и свободные координаты](30_mathematics/savov-linear-algebra/theorems/sav-claim-rref) | [Линейные отображения Акслера](30_mathematics/axler-linear-algebra/modules/ladr-03-linear-maps) описывают то же через изоморфизм фактора и образа. [Идентифицируемость](30_mathematics/automated-physics-informed-ml/theorems/apiml-claim-identifiability) добавляет пересечение ядер наблюдений. |
| Найти решение при несовместимых измерениях | [Проекция и МНК](30_mathematics/savov-linear-algebra/theorems/sav-claim-least-squares) | [Алгоритмы для больших данных](30_mathematics/big-data-algorithms/modules/bda-04-batch-streaming-least-squares) переносят задачу на поток. [QR и численный ранг](30_mathematics/computational-algebra-principles/modules/cap-a04-qr-numerical-rank) учитывают конечную точность. |
| Различить собственное и сингулярное направления | [Спектр и разложения](30_mathematics/savov-linear-algebra/modules/sav-07-theory) | [Акслер](30_mathematics/axler-linear-algebra/modules/ladr-07-structured-operators) даёт операторное доказательство, [Босс](30_mathematics/linear-algebra/boss-linear-algebra-map) развивает канонические формы, [численный анализ](30_mathematics/numerical-analysis/numerical-linear-algebra-map) проверяет устойчивость. |
| Проецировать в другом скалярном произведении | [Геометрия пространств](30_mathematics/savov-linear-algebra/modules/sav-05-geometry) | [Функциональный анализ](10_maps/functional-analysis) продолжает теорию проекций в замкнутых подпространствах гильбертова пространства. |
| Перевести сигнал в частоты | [Фурье и дискретизация](30_mathematics/savov-linear-algebra/modules/sav-08-applications#811-преобразования-фурье) | [Гармонический анализ](30_mathematics/harmonic-analysis-wavelets/modules/ha-06-sampling-dft-fft-aliasing) показывает, как отсчёты и периодичность влияют на коэффициенты. |
| Дойти до стационарного распределения | [Сжатие PageRank](30_mathematics/savov-linear-algebra/theorems/sav-claim-pagerank) | [Стохастические матрицы Босса](30_mathematics/linear-algebra/modules/09-positive-stochastic-matrices) обсуждают условия без телепортации. [Графовый лапласиан](30_mathematics/geometric-deep-learning/modules/gdl-09-graphs-laplacian-spectra) строит спектральный взгляд на графы. |
| Разобрать совместное состояние | [Вероятности и тензорный ранг](30_mathematics/savov-linear-algebra/theorems/sav-claim-quantum-projection) | [Тензорная геометрия Тыртышникова](30_mathematics/tyrtyshnikov-tensors-2023-2024/tga-map) обобщает ранг на несколько разбиений индексов. [Тензорное произведение Акслера](30_mathematics/axler-linear-algebra/modules/ladr-09-multilinear) даёт исходную конструкцию. |

## Что лежит в основе объяснений

Страницы и номера подразделов относятся к приложенному изданию. Доказательства в атласе выписаны самостоятельно, а пометки о переносе связывают проверенное утверждение с вычислительной задачей. Два исправления знака в квантовой главе и поправка к нормировке PageRank указаны на соответствующих страницах. Проекции, конечная точность и тензорный ранг проверяются на явно заданных матрицах в лаборатории.

## Связь с курсом Кранца

[[30_mathematics/krantz-functional-analysis/modules/kfa-03-hilbert|Ортогональная проекция за пределами конечной размерности]].
