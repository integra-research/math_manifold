---
id: "sav-lab"
title: "Вычислительная лаборатория. От исключения к измерению"
aliases: []
type: "lab"
status: canonical
publish: true
areas: ["linear-algebra"]
concepts: ["reproducibility","least-squares","pagerank","tensor-rank"]
prerequisites: ["sav-04-computational","sav-08-applications","sav-09-probability","sav-10-quantum"]
ai_domains: ["scientific-machine-learning"]
level: "intermediate"
created: "2026-12-08"
updated: "2026-12-08"
source_refs:
  - id: savov-no-bullshit-linear-algebra-2016
    pages: "138–149, 245–248, 327–341, 375–388, 398–409, 418–451"
    role: primary
---

# Вычислительная лаборатория. От исключения к измерению

Пять опытов проверяют разные инварианты. Строковые операции сохраняют решения, смена базиса сохраняет действие оператора, проекция минимизирует невязку, а переходная матрица сохраняет вероятностную массу. В последнем опыте одинаковые краевые распределения сосуществуют с разным рангом коэффициентной таблицы.

Для воспроизведения сохраните код из раскрываемого блока в файл `run_savov_checks.py` и запустите `python -B run_savov_checks.py` с NumPy. Проверка выполнена в Python 3.10.0 и NumPy 1.26.4. Два запуска дали побайтно одинаковый JSON.

## 1. Исключение и смена базиса

Берём расширенную систему из §4.1 и вычитаем пропорциональные строки. Сценарий проверяет семейство $(2-t,1,t)$ в трёх точках и вектор-свидетель $(-2,1,0)$. При замене $b$ на $b+e_2$ он даёт единицу, хотя зануляет все столбцы $A$. Для матрицы $T=\begin{pmatrix}2&1\\0&1\end{pmatrix}$ сверяем $T B=B\operatorname{diag}(2,1)$, где $B=((1,0)^{\mathsf T},(-1,1)^{\mathsf T})$. Такой тест проверяет порядок матриц без вычисления обратной.

## 2. Остатки МНК и конечная точность

Подгонка прямой к $(0,0),(1,2),(2,2)$ даёт свободный член $1/3$ и наклон $1$. Невязка $(-1,2,-1)^{\mathsf T}/3$ ортогональна обоим столбцам. Для второй матрицы используем столбцы $(1,0,0)^{\mathsf T}$ и $(1,2^{-27},0)^{\mathsf T}$. В binary64 матрица Грама имеет четыре единичных элемента, а QR сохраняет второй масштаб и даёт решение $(0,1)$ при $b=(1,2^{-27},1)^{\mathsf T}$. [[sav-claim-least-squares|Условия и доказательство]]

## 3. Баланс графа и частоты сигнала

Поток $2$ на обоих рёбрах цепочки $1\to2\to3$ даёт баланс $(-2,0,2)^{\mathsf T}$. Для потенциалов $(1,3,4)$ квадратичная форма лапласиана даёт $2^2+1^2=5$. Затем дискретное преобразование восьми отсчётов косинуса оставляет ненулевые коэффициенты при $k=1,7$. Сумма квадратов модулей в унитарной нормировке равна $4$ и совпадает с квадратом нормы входа.

## 4. Стационарность и проверка невязки

Для цепочки $1\to2\to3$ берём равномерную замену висячего столбца и $\alpha=1/5$. Сценарий сравнивает итерации с $\pi=(25,45,61)^{\mathsf T}/131$ и проверяет $\|p_k-\pi\|_1\le\|Gp_k-p_k\|_1/\alpha$. Начальная точка сосредоточена в висячей вершине. Без её исправления уже первый шаг потерял бы массу. Два шага чистого обмена в цепи из двух состояний демонстрируют периодичность. [[sav-claim-pagerank|Доказательство оценки]]

![Цепь с двумя состояниями как отдельная проверка движения к неподвижной точке](80_assets/savov-linear-algebra/gpt-image-v1/sav-markov-simplex-v4.png)

*У двухточечной цепи ошибка в одной координате делится на четыре за шаг. В опыте с PageRank вместо одной координаты проверяем всю норму разности.*

## 5. Амплитуды, фазы и тензорный ранг

Прямая проекция из $0^\circ$ на $90^\circ$ даёт нулевую интенсивность, последовательность через $45^\circ$ даёт четверть. Сравниваем три коэффициентные таблицы двух кубитов. У произведения ранг один, у пары Белла и у примера с минусом в одной из четырёх равных по модулю амплитуд — ранг два. У произведения и примера с минусом совпадают совместные вероятности в стандартном базисе. Изменение фазы можно заметить при выборе другого базиса измерения. [[sav-claim-quantum-projection|Связь с проекторами]]

## Сценарий

> [!example]- Код для воспроизведения
>
> ~~~python
> """Reproduce the linear algebra examples from the Savov atlas course."""
>
> import json
> import platform
>
> import numpy as np
>
>
> def elimination_and_similarity():
>     matrix = np.array([[1, 1, 1], [2, 2, 2], [1, -1, 1]])
>     rhs = np.array([3, 6, 1])
>     operations = np.array([[1, 0, 0], [-2, 1, 0], [-1, 0, 1]])
>     reduced = operations @ np.column_stack((matrix, rhs))
>     expected = np.array([[1, 1, 1, 3], [0, 0, 0, 0], [0, -2, 0, -2]])
>     np.testing.assert_array_equal(reduced, expected)
>     witness = operations[1]
>     np.testing.assert_array_equal(witness @ matrix, [0, 0, 0])
>     assert witness @ (rhs + np.array([0, 1, 0])) == 1
>     for parameter in (-2, 0, 3):
>         np.testing.assert_array_equal(matrix @ [2 - parameter, 1, parameter], rhs)
>
>     operator = np.array([[2, 1], [0, 1]])
>     basis = np.array([[1, -1], [0, 1]])
>     changed = np.diag([2, 1])
>     np.testing.assert_array_equal(operator @ basis, basis @ changed)
>     return {
>         "free_direction": [-1, 0, 1],
>         "inconsistency_witness": witness.tolist(),
>         "new_matrix": changed.tolist(),
>     }
>
>
> def least_squares():
>     design = np.column_stack((np.ones(3), np.arange(3)))
>     observations = np.array([0.0, 2.0, 2.0])
>     q, r = np.linalg.qr(design, mode="reduced")
>     coefficients = np.linalg.solve(r, q.T @ observations)
>     residual = observations - design @ coefficients
>     np.testing.assert_allclose(coefficients, [1 / 3, 1], atol=2e-15, rtol=0)
>     np.testing.assert_allclose(residual, np.array([-1, 2, -1]) / 3, atol=2e-15, rtol=0)
>     np.testing.assert_allclose(design.T @ residual, [0, 0], atol=3e-15, rtol=0)
>
>     epsilon = 2 ** -27
>     fragile = np.array([[1.0, 1.0], [0.0, epsilon], [0.0, 0.0]])
>     rhs = np.array([1.0, epsilon, 1.0])
>     gram = fragile.T @ fragile
>     q, r = np.linalg.qr(fragile, mode="reduced")
>     stable_solution = np.linalg.solve(r, q.T @ rhs)
>     np.testing.assert_array_equal(gram, np.ones((2, 2)))
>     np.testing.assert_array_equal(stable_solution, [0.0, 1.0])
>     assert np.linalg.matrix_rank(fragile) == 2
>     assert np.linalg.matrix_rank(gram) == 1
>     return {
>         "line_coefficients": coefficients.tolist(),
>         "line_residual": residual.tolist(),
>         "small_scale": epsilon,
>         "formed_gram": gram.tolist(),
>         "qr_solution": stable_solution.tolist(),
>     }
>
>
> def incidence_and_fourier():
>     incidence = np.array([[-1, 0], [1, -1], [0, 1]])
>     balance = incidence @ np.array([2, 2])
>     np.testing.assert_array_equal(balance, [-2, 0, 2])
>     values = np.array([1, 3, 4])
>     laplacian = incidence @ incidence.T
>     energy = values @ laplacian @ values
>     np.testing.assert_equal(energy, np.sum((incidence.T @ values) ** 2))
>     assert energy == 5
>
>     signal = np.cos(2 * np.pi * np.arange(8) / 8)
>     spectrum = np.fft.fft(signal, norm="ortho")
>     active = np.flatnonzero(np.abs(spectrum) > 1e-12)
>     np.testing.assert_array_equal(active, [1, 7])
>     np.testing.assert_allclose(spectrum[active], np.sqrt(8) / 2, atol=1e-12, rtol=0)
>     np.testing.assert_allclose(np.vdot(signal, signal), np.vdot(spectrum, spectrum), atol=1e-12, rtol=0)
>     return {
>         "balance": balance.tolist(),
>         "graph_energy": int(energy),
>         "active_frequencies": active.tolist(),
>         "signal_energy": float(np.vdot(signal, signal).real),
>     }
>
>
> def pagerank():
>     teleport = np.full(3, 1 / 3)
>     transition = np.column_stack(([0, 1, 0], [0, 0, 1], teleport))
>     alpha = 1 / 5
>     google = (1 - alpha) * transition + alpha * teleport[:, None]
>     expected = np.array([25, 45, 61]) / 131
>     np.testing.assert_allclose(google @ expected, expected, atol=2e-15, rtol=0)
>     point = np.array([0.0, 0.0, 1.0])
>     checkpoints = []
>     for iteration in range(101):
>         error = float(np.linalg.norm(point - expected, ord=1))
>         next_point = google @ point
>         residual = float(np.linalg.norm(point - next_point, ord=1))
>         assert abs(point.sum() - 1) < 1e-14 and np.all(point >= 0)
>         assert error <= residual / alpha + 1e-14
>         if iteration in (0, 1, 5, 20, 100):
>             checkpoints.append({"iteration": iteration, "error_l1": error, "residual_l1": residual})
>         point = next_point
>
>     np.testing.assert_allclose(point, expected, atol=1e-13, rtol=0)
>     swap = np.array([[0, 1], [1, 0]])
>     np.testing.assert_array_equal(swap @ [1, 0], [0, 1])
>     np.testing.assert_array_equal(swap @ swap @ [1, 0], [1, 0])
>     return {"stationary": expected.tolist(), "checkpoints": checkpoints}
>
>
> def polarization_and_tensor():
>     horizontal = np.array([1.0, 0.0])
>     diagonal = np.full(2, 1 / np.sqrt(2))
>     vertical = np.array([0.0, 1.0])
>     direct = float(abs(vertical @ horizontal) ** 2)
>     via_diagonal = float(abs((vertical @ diagonal) * (diagonal @ horizontal)) ** 2)
>     assert direct == 0
>     np.testing.assert_allclose(via_diagonal, 1 / 4, atol=1e-15, rtol=0)
>
>     states = {
>         "product": np.ones((2, 2)) / 2,
>         "bell": np.eye(2) / np.sqrt(2),
>         "phase_example": np.array([[1, 1], [1, -1]]) / 2,
>     }
>     results = {}
>     for name, coefficient in states.items():
>         probabilities = np.abs(coefficient) ** 2
>         np.testing.assert_allclose(probabilities.sum(axis=0), [1 / 2, 1 / 2], atol=1e-15, rtol=0)
>         np.testing.assert_allclose(probabilities.sum(axis=1), [1 / 2, 1 / 2], atol=1e-15, rtol=0)
>         results[name] = {
>             "rank": int(np.linalg.matrix_rank(coefficient)),
>             "probabilities": probabilities.tolist(),
>         }
>
>     assert [results[name]["rank"] for name in states] == [1, 2, 2]
>     np.testing.assert_array_equal(results["product"]["probabilities"], results["phase_example"]["probabilities"])
>     return {"direct_intensity": direct, "intensity_via_45_degrees": via_diagonal, "states": results}
>
>
> def main():
>     results = {
>         "python": platform.python_version(),
>         "numpy": np.__version__,
>         "elimination_and_similarity": elimination_and_similarity(),
>         "least_squares": least_squares(),
>         "incidence_and_fourier": incidence_and_fourier(),
>         "pagerank": pagerank(),
>         "polarization_and_tensor": polarization_and_tensor(),
>     }
>     print(json.dumps(results, indent=2))
>
>
> if __name__ == "__main__":
>     main()
> ~~~

[[sav-map|Карта курса]] · [[sav-source-map|Указатель по книге]]
