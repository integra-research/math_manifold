---
id: "apiml-lab"
title: "Лаборатория. Что измерения говорят об уравнении"
aliases: []
type: "lab"
status: canonical
publish: true
areas: ["scientific-machine-learning","applied-mathematics"]
concepts: ["numerical-rank","collocation","model-uncertainty","reproducibility"]
prerequisites: ["apiml-claim-identifiability","apiml-claim-residual-error","apiml-claim-brownian-coupling"]
ai_domains: ["scientific-machine-learning","physics-informed-learning"]
level: "advanced"
created: "2026-12-02"
updated: "2026-12-02"
source_refs:
  - id: source-khvatov-automated-physics-informed-ml
    pages: "127–135, 166–188, 216–220"
    role: primary
---

# Лаборатория. Что измерения говорят об уравнении

Три небольшие задачи проверяют, когда новые данные меняют вывод, как поведение между узлами меняет оценку ошибки и почему разброс между законами требует явной модели времени. Все входы заданы формулами. Эксперименты диссертации здесь не воспроизводятся.

## Запуск

Сохраните приведённый ниже код в файл `run_apiml_checks.py` и запустите его с Python и NumPy.

~~~powershell
python -B run_apiml_checks.py
~~~

Проверено с Python 3.10.0 и NumPy 1.26.4 в двойной точности. Первые две задачи детерминированы. Для третьей задано начальное состояние генератора $20261202$. Сценарий проверяет ранги, нормы и близость дисперсий к аналитическим значениям, затем выводит JSON. Для расчёта не требуются локальный PDF и подключения к сервисам.

> [!example]- Код для воспроизведения
>
> ~~~python
> """Reproduce the three teaching examples in the Khvatov atlas course."""
>
> import json
> import platform
>
> import numpy as np
> from numpy.polynomial import Polynomial
>
>
> def equation_discovery():
>     kappa = 0.5
>     x = np.linspace(0.0, np.pi, 17)
>     t = np.linspace(0.0, 1.0, 9)
>
>     def observations(k):
>         u = np.exp(-kappa * k**2 * t[:, None]) * np.sin(k * x[None, :])
>         values = u.ravel()
>         return np.column_stack((-kappa * k**2 * values, -k**2 * values, values))
>
>     first = observations(1)
>     second = observations(2)
>     repeated = np.vstack((first, 2 * first))
>     combined = np.vstack((first, second))
>     rank = [int(np.linalg.matrix_rank(a)) for a in (first, repeated, combined)]
>     law = np.array([1.0, -kappa, 0.0])
>     reaction = np.array([1.0, 0.0, kappa])
>     error_true = np.linalg.norm(combined @ law)
>     error_reaction = [np.linalg.norm(a @ reaction) / np.linalg.norm(a[:, 2])
>                       for a in (first, second)]
>     assert rank == [1, 1, 2]
>     np.testing.assert_allclose(error_true, 0.0, atol=1e-14)
>     np.testing.assert_allclose(error_reaction, [0.0, 1.5], atol=1e-14)
>     return {
>         "library": ["u_t", "u_xx", "u"],
>         "kappa": kappa,
>         "shape_per_experiment": list(first.shape),
>         "ranks_first_repeated_combined": rank,
>         "singular_values_combined": np.linalg.svd(combined, compute_uv=False).tolist(),
>         "diffusion_residual_l2": float(error_true),
>         "reaction_residual_relative_l2": error_reaction,
>     }
>
>
> def collocation():
>     nodes = np.array([0.2, 0.5, 0.8])
>     second_derivative = Polynomial.fromroots(nodes)
>     twice_integrated = second_derivative.integ(2)
>     boundary_lift = Polynomial([twice_integrated(0.0),
>                                 twice_integrated(1.0) - twice_integrated(0.0)])
>     field = twice_integrated - boundary_lift
>
>     def l2(poly):
>         antiderivative = (poly * poly).integ()
>         return float(np.sqrt(antiderivative(1.0) - antiderivative(0.0)))
>
>     at_nodes = float(np.max(np.abs(field.deriv(2)(nodes))))
>     at_boundary = float(np.max(np.abs(field(np.array([0.0, 1.0])))))
>     global_residual = l2(field.deriv(2))
>     field_error = l2(field)
>     assert at_nodes < 1e-14 and at_boundary < 1e-14
>     assert global_residual > 1e-3 and field_error > 1e-4
>     return {
>         "nodes": nodes.tolist(),
>         "max_collocated_residual": at_nodes,
>         "max_boundary_residual": at_boundary,
>         "continuous_residual_l2": global_residual,
>         "field_error_l2": field_error,
>     }
>
>
> def variance():
>     rng = np.random.default_rng(20261202)
>     population = 100_000
>     steps = 32
>     steps_to_report = [8, 16, 32]
>     horizon = 1.0
>     h = horizon / steps
>     slope = rng.standard_normal(population)
>     increments = rng.standard_normal((population, steps)) * np.sqrt(horizon * h)
>     paths = np.cumsum(increments, axis=1)
>     times = np.asarray(steps_to_report) * h
>     fixed_var = (slope[:, None] * times).var(axis=0, ddof=1)
>     updated_var = paths[:, np.array(steps_to_report) - 1].var(axis=0, ddof=1)
>     np.testing.assert_allclose(fixed_var, times**2, rtol=0.025)
>     np.testing.assert_allclose(updated_var, horizon * times, rtol=0.025)
>     return {
>         "paths_per_model": population,
>         "steps": steps,
>         "times": times.tolist(),
>         "variance_fixed": fixed_var.tolist(),
>         "variance_updated": updated_var.tolist(),
>         "theory_fixed": (times**2).tolist(),
>         "theory_updated": (horizon * times).tolist(),
>     }
>
>
> def main():
>     print(json.dumps({
>         "python": platform.python_version(),
>         "numpy": np.__version__,
>         "equation_discovery": equation_discovery(),
>         "collocation": collocation(),
>         "variance": variance(),
>     }, indent=2))
>
>
> if __name__ == "__main__":
>     main()
> ~~~

## 1. Один температурный режим и два режима

Для $u_k(x,t)=\exp(-0{,}5k^2t)\sin(kx)$ на $[0,\pi]\times[0,1]$ вычислим три столбца $(u_t,u_{xx},u)$. Используем 17 пространственных и 9 временных узлов на опыт. Данные и производные вычислены аналитически.

| Матрица наблюдений | Ранг | Размерность ядра |
|---|---:|---:|
| Один опыт $k=1$ | 1 | 2 |
| $k=1$ и тот же опыт с удвоенной амплитудой | 1 | 2 |
| $k=1$ и новый опыт $k=2$ | 2 | 1 |

Два существенных сингулярных числа объединённой матрицы примерно $22{,}47$ и $4{,}54$. Наименьшее число порядка $3{,}23\cdot10^{-15}$. Для закона диффузии $\|u_t-0{,}5u_{xx}\|_2=0$ на обеих выборках с данной арифметикой. Для конкурирующего закона $u_t=-0{,}5u$ относительная невязка $\|u_t+0{,}5u\|_2/\|u\|_2$ равна нулю на первом опыте и $1{,}5$ на втором.

**Почему так.** Любая строка одного опыта есть число $u_k(x,t)$, умноженное на $(-0{,}5k^2,-k^2,1)$. Повтор с большей амплитудой даёт то же направление. Второй режим даёт вектор, который не пропорционален первому. Контроль с удвоенной амплитудой отделяет число наблюдений от их геометрии. [[apiml-claim-identifiability|Оценка устойчивости]] показывает, какую роль играет второй сингулярный масштаб $4{,}54$ при возмущении матрицы в этих единицах.

## 2. Нулевая невязка на узлах и ненулевая между ними

Для задачи $-u''=0$, $u(0)=u(1)=0$ известное решение равно нулю. Выберем $w''(x)=(x-0{,}2)(x-0{,}5)(x-0{,}8)$. Дважды проинтегрируем полином и вычтем аффинную функцию, которая совпадает с краевыми значениями интеграла. Тогда $w(0)=w(1)=0$, а $w''$ и нули $w''$ сохраняются.

| Проверка | Значение |
|---|---:|
| Максимальная невязка в трёх узлах | $5{,}55\cdot10^{-17}$ |
| Максимальный остаток на границе | $0$ |
| Норма непрерывной невязки $\|-w''\|_{L^2}$ | $0{,}02563$ |
| Норма ошибки поля $\|w\|_{L^2}$ | $0{,}0001040$ |

Интегралы квадратов считаются по первообразной полинома. Точные корни задают нулевую невязку в узлах, а вычитание аффинной функции даёт нулевой след. Первая строка становится точным нулём при символьной арифметике. Добавление независимого набора узлов способно обнаружить эту невязку. [[apiml-claim-residual-error|Операторная оценка]] объясняет, когда после этого можно ограничить ошибку поля.

## 3. Один наклон или независимые приращения

При $T=1$, $x_0=\mu=0$ и $\sigma=1$ сравним $X_t=\xi t$ с кусочно-линейным $\widetilde X_t$ из 32 независимых гауссовских приращений дисперсии $1/32$. Выборочные дисперсии оценены по 100 000 траекториям каждого типа.

| $t$ | Один наклон, опыт | Формула $t^2$ | Приращения, опыт | Формула $t$ |
|---:|---:|---:|---:|---:|
| $0{,}25$ | $0{,}06246$ | $0{,}0625$ | $0{,}25117$ | $0{,}25$ |
| $0{,}5$ | $0{,}24986$ | $0{,}25$ | $0{,}50319$ | $0{,}5$ |
| $1$ | $0{,}99944$ | $1$ | $1{,}00556$ | $1$ |

**Почему так.** Случайный наклон умножается на $t$, поэтому дисперсия масштабируется как $t^2$. Независимые приращения складывают дисперсии. В конечный момент совпадение теоретических дисперсий — контроль нормировки, а промежуточные точки выявляют различие двух моделей. Скрипт проверяет относительное отклонение от аналитических значений с допуском $2{,}5\%$ для фиксированного опыта. Статистическое совпадение дисперсий не проверяет тип сходимости. [[apiml-claim-brownian-coupling|Доказательство со связанной броуновской траекторией]] рассматривает этот вопрос отдельно.

## Варианты для самостоятельной проверки

- Добавьте узлы только в первом режиме. Ранг останется один, хотя оценка уже наблюдаемого направления может стать устойчивее к случайному шуму.
- Возьмите другой набор узлов коллокации при прежнем полиноме. Невязка на новых точках выявится, кроме случайного совпадения с корнями.
- Удвоив число шагов, оставьте дисперсию коэффициента постоянной. Дисперсия суммы за фиксированный горизонт уменьшится вдвое. При нормировке с приращением порядка $\sqrt h$ она сохраняется.

[[apiml-map|Карта курса]] · [[apiml-source-map|Указатель к диссертации]]
