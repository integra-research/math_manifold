---
id: dyn-course-map
title: "Динамические и стохастические системы"
aliases: ["Stochastic Dynamics", "SDE и diffusion models"]
type: map
status: canonical
publish: true
areas: [dynamical-systems, stochastic-differential-equations]
concepts: [learning-path, source-integration, ai-transfer]
prerequisites: [topology, norm, spectrum]
ai_domains: [time-series, diffusion-models, control, scientific-machine-learning]
source_refs:
  - id: sarkka-solin-sde-2019
    pages: "PDF 1–324"
    role: primary
  - id: score-sde-2021
    pages: "PDF 1–36"
    role: primary
level: advanced
created: 2026-08-12
updated: 2026-12-02
---

# Динамические и стохастические системы

Курс соединяет строгий математический маршрут с вычислительными экспериментами и явно маркированными переносами в ИИ. Он не создаёт дубликаты общих понятий: нормы, спектр, топология, компактность, свёртка и операторы переиспользуются через существующие канонические узлы.

## Маршрут

1. [[30_mathematics/stochastic-dynamics/modules/dyn-01-flows-existence|Потоки, фазовые пространства и существование решений]].
2. [[30_mathematics/stochastic-dynamics/modules/dyn-02-stability-lyapunov|Устойчивость, функции Ляпунова и аттракторы]].
3. [[30_mathematics/stochastic-dynamics/modules/dyn-03-brownian-motion-sde|Броуновское движение и стохастические дифференциальные уравнения]].
4. [[30_mathematics/stochastic-dynamics/modules/dyn-04-ito-formula|Формула Ито и стохастическое дифференцирование]].
5. [[30_mathematics/stochastic-dynamics/modules/dyn-05-generator-fokker-planck|Генератор и уравнение Фоккера—Планка]].
6. [[30_mathematics/stochastic-dynamics/modules/dyn-06-numerical-sde|Численные схемы для SDE: сильная и слабая сходимость]].
7. [[30_mathematics/stochastic-dynamics/modules/dyn-07-reverse-sde-diffusion|Обратное SDE, скор-функция и диффузионные модели]].
8. [[30_mathematics/stochastic-dynamics/modules/dyn-08-filtering-control-learning|Фильтрация, сглаживание и обучаемые модели состояния]].

## Редакционный режим

Редакционный пакет утверждён владельцем 3 сентября 2026 года и включён в публичный выпуск.

## Карта источников и пересечений

- [[30_mathematics/stochastic-dynamics/dyn-source-map|Постраничная карта источников]].
- Правила устранения дубликатов заданы в административном документе `90_admin/content-integration-policy.md`.

## От ансамбля ОДУ к модели со случайными приращениями

[[30_mathematics/automated-physics-informed-ml/modules/apiml-04-ensembles-and-stochastic-limit|Случайные наклоны, броуновская связь и поправка Ито]].
