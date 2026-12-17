---
id: "apiml-map"
title: "Автоматические методы физически обоснованного машинного обучения"
aliases: ["Карта курса по диссертации Хватова","Автоматическое физически обоснованное машинное обучение"]
type: "map"
status: canonical
publish: true
areas: ["scientific-machine-learning","applied-mathematics"]
concepts: ["equation-discovery","operator-residual","identifiability","neural-operator"]
prerequisites: ["classical-pde-variational-map","opl-course-map"]
ai_domains: ["scientific-machine-learning","physics-informed-learning"]
level: "advanced"
created: "2026-12-02"
updated: 2026-12-17
source_refs:
  - id: source-khvatov-automated-physics-informed-ml
    pages: "92–290"
    role: primary
---

# Автоматические методы физически обоснованного машинного обучения

Разбор докторской диссертации Александра Александровича Хватова (ИТМО, 2026). Три вопроса держат весь маршрут. Как выбрать уравнение по наблюдениям? Как проверить качество решения, когда уравнение уже известно? Что можно перенести между задачами с разными операторами, условиями и данными?

Автор связывает эти вопросы через автоматизацию. Человек задаёт допустимые механизмы, способ измерения и критерий пригодности. Алгоритм исследует структуры уравнений, режимы оптимизации и способы переноса внутри этой постановки. В курсе прослеживаем, где из такой автоматизации следует математическая гарантия и где итог зависит от эксперимента.

![Три направления: от наблюдений к уравнению, от постановки к одному полю и от семейства входов к семейству решений](80_assets/automated-physics-informed-ml/gpt-image/apiml-routes-v2.png)

*Схема по главе 1, с. 104–105, 117–121. В первом случае неизвестен закон, во втором неизвестно поле, в третьем обучается отображение между семействами функций.*

## Маршрут по главам

| Глава | Что проверяем | На чём можно проверить себя |
|---|---|---|
| [1. Какие решения можно автоматизировать](30_mathematics/automated-physics-informed-ml/modules/apiml-01-problem-types) | Как различить поиск закона, решение задачи и обучение оператора | Один тепловой режим допускает несколько объяснений |
| [2. Поиск дифференциального уравнения](30_mathematics/automated-physics-informed-ml/modules/apiml-02-equation-discovery) | Как библиотека слагаемых превращает вопрос о единственности в вопрос о ядре | Две траектории дают пересечение двух плоскостей |
| [3. Невязка, ошибка и оптимизация PINN](30_mathematics/automated-physics-informed-ml/modules/apiml-03-pinn-residual-and-optimization) | Что связывает невязку с ошибкой поля и как спектр влияет на шаг | Точный ноль в узлах может соседствовать с ненулевой ошибкой между узлами |
| [4. Ансамбли уравнений и стохастический предел](30_mathematics/automated-physics-informed-ml/modules/apiml-04-ensembles-and-stochastic-limit) | Что означает разброс между моделями и когда он превращается в шум по времени | Постоянный случайный наклон и независимые приращения дают разную дисперсию |
| [5. Мета-поиск и общий нейронный оператор](30_mathematics/automated-physics-informed-ml/modules/apiml-05-meta-search-and-neural-operators) | Как подсказка о структуре меняет перебор и как проверять перенос на новую задачу | Нулевой вес исключает ветвь, а несогласованное кодирование ломает общий оператор |
| [6. Прикладные задачи и проверка модели](30_mathematics/automated-physics-informed-ml/modules/apiml-06-applied-validation) | Какие выводы допускают лабораторные, численные и натурные данные | На синтетике известен ответ, на новых измерениях можно проверить прогноз |

[[apiml-source-map|Указатель по всем 29 подразделам]] связывает формулы, таблицы и рисунки с печатными страницами. [[source-khvatov-automated-physics-informed-ml|Карточка диссертации]] объясняет, как пользоваться нумерацией. [[apiml-lab|Вычислительная лаборатория]] проверяет три сквозных примера.

## Переходы к утверждениям и соседним курсам

| Вопрос читателя | Утверждение или механизм | Куда перейти и что переносится |
|---|---|---|
| Как отличить плохую постановку от неудачного обучения? | [Ядро библиотеки](30_mathematics/automated-physics-informed-ml/modules/apiml-02-equation-discovery#23-единственность-и-устойчивость) → [Пересечение и численная устойчивость](30_mathematics/automated-physics-informed-ml/theorems/apiml-claim-identifiability) | [Обратные задачи](30_mathematics/operator-learning/modules/opl-03-inverse-problems-regularization) дают язык идентифицируемости. [QR и численный ранг](30_mathematics/computational-algebra-principles/modules/cap-a04-qr-numerical-rank) помогают оценить, различимы ли направления в конечной точности. |
| Что обещает малая невязка? | [Устойчивость оператора](30_mathematics/automated-physics-informed-ml/modules/apiml-03-pinn-residual-and-optimization#32-пространство-сходимости-и-три-ошибки) → [Оценка ошибки в норме решения](30_mathematics/automated-physics-informed-ml/theorems/apiml-claim-residual-error) | [Теория УЧП и вариационные методы](30_mathematics/classical-pde-variational/classical-pde-variational-map) объясняет зависимость оценки от границы и выбора норм. |
| Как связать жёсткость оптимизации с производными? | [Сингулярные моды якобиана](30_mathematics/automated-physics-informed-ml/modules/apiml-03-pinn-residual-and-optimization#33-спектр-якобиана-и-выбор-стратегии) | [Методы второго порядка](30_mathematics/optimization/modules/09-second-order-curvature) показывают, когда матрица Гаусса — Ньютона отслеживает кривизну. |
| Как меняется модель, если шум обновляется по времени? | [Масштаб приращений](30_mathematics/automated-physics-informed-ml/modules/apiml-04-ensembles-and-stochastic-limit#42-моменты-и-стохастический-предел) → [Общая броуновская траектория](30_mathematics/automated-physics-informed-ml/theorems/apiml-claim-brownian-coupling) | [Броуновское движение и СДУ](30_mathematics/stochastic-dynamics/modules/dyn-03-brownian-motion-sde) и [Численные схемы СДУ](30_mathematics/stochastic-dynamics/modules/dyn-06-numerical-sde) уточняют выбор интеграла и смысл сходимости. |
| Как отделить единичное решение от обученного оператора? | [Подъём, общий остов, проекция](30_mathematics/automated-physics-informed-ml/modules/apiml-05-meta-search-and-neural-operators#54-общий-остов-и-перенос) | [Операторное обучение](30_mathematics/operator-learning/opl-map) даёт постановку над семейством функций и [проверку обобщения](30_mathematics/operator-learning/modules/opl-08-validation-generalization). |
| Как проверять физику на новых данных? | [Раздельная проверка закона, поля и переноса](30_mathematics/automated-physics-informed-ml/modules/apiml-06-applied-validation#64-какие-выводы-выдерживают-проверку) | [Протокол проверки решателя](30_mathematics/classical-pde-variational/modules/pde-12-ai-solver-validation-protocol) и [Интегральные инварианты поля](50_bridges/field-invariants-physics-informed-models) добавляют сеточную сходимость и независимые балансы. |

Из классической теории УЧП удобно начинать с главы 3. Из вычислительной алгебры — с главы 2 и её доказательства о ядре. Из операторного обучения — с главы 5, затем перейти к проверке переноса в главе 6.

## Как читать результаты

Определения и выводы автора привязаны к страницам. Пометка **«Доказательство в атласе»** означает самостоятельный вывод с указанными предпосылками. **«Результат эксперимента»** относится к протоколу диссертации. **«Исследовательская гипотеза»** задаёт проверяемое продолжение. На схемах показаны геометрические отношения, а численные примеры вычисляются в лаборатории.

## Связь с курсом Акслера

[[30_mathematics/axler-linear-algebra/theorems/ladr-claim-quotient-duality|Почему измерения факторизуются через ядро]].

## Связь с курсом Савова

[[30_mathematics/savov-linear-algebra/theorems/sav-claim-rref|Исключение и проверка совместности линейных условий]].

## Связь с курсом Кранца

[[30_mathematics/krantz-functional-analysis/modules/kfa-07-distributions|Точечный источник и слабая проверка уравнения]].
