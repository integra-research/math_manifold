---
id: "ladr-lab"
title: "Лаборатория. Что сохраняется при смене представления"
aliases: []
type: "lab"
status: canonical
publish: true
areas: ["linear-algebra"]
concepts: ["change-of-basis","pseudoinverse","svd","jordan-form","tensor-product","reproducibility"]
prerequisites: ["ladr-03-linear-maps","ladr-07-structured-operators","ladr-08-complex-operators","ladr-09-multilinear"]
ai_domains: ["scientific-machine-learning"]
level: "intermediate"
created: "2026-12-07"
updated: "2026-12-07"
source_refs:
  - id: axler-linear-algebra-done-right-4e
    pages: "59–65, 88–93, 220–223, 270–296, 297–325, 346–378"
    role: primary
---

# Лаборатория. Что сохраняется при смене представления

Четыре опыта проверяют связь объектов и координат. Смена базиса сохраняет размерности ядер. Псевдообратное разделяет погрешность данных и выбор решения. Малое возмущение нильпотентной цепочки может сделать спектр заметным. Подстановка сопряжения в билинейное произведение меняет тензор.

Для запуска сохраните код из раскрываемого блока в файл `run_ladr_checks.py` и выполните команду в каталоге со сценарием. В авторском хранилище тот же файл находится в `70_labs/axler-linear-algebra`.

~~~powershell
python -B run_ladr_checks.py
~~~

Проверено в Python 3.10.0 и NumPy 1.26.4. Сценарий использует фиксированные матрицы в двойной точности, проверяет условия из таблиц и выводит JSON. Два запуска в этом окружении дали одинаковый результат побайтно.

## 1. Дифференцирование в двух базисах

В $\mathcal P_2$ возьмём сначала $(1,t,t^2/2)$, затем $(1,1+t,1+t+t^2)$. Столбцы матрицы $P$ — координаты нового базиса в старом. Проверяем равенство $P D_{\mathrm{new}}=D_{\mathrm{old}}P$.

$$
D_{\mathrm{old}}=
\begin{pmatrix}0&1&0\\0&0&1\\0&0&0\end{pmatrix},
\quad
P=\begin{pmatrix}1&1&1\\0&1&1\\0&0&2\end{pmatrix},
\quad
D_{\mathrm{new}}=
\begin{pmatrix}0&1&-1\\0&0&2\\0&0&0\end{pmatrix}.
$$

Обе записи дают $\dim\ker(D^j)=(0,1,2,3)$ для $j=0,1,2,3$ и след $0$. Элемент с коэффициентом $-1$ в новой матрице меняет координатную запись второго перехода. Оператор сохраняет ту же цепочку, когда её векторы переводятся новым базисом.

## 2. Псевдообратное, усечение и обусловленность

Для $A(x_1,x_2)=(x_1+x_2,0)$ и $b=(2,3)$ получаем $A^\dagger b\approx(1,1)$, $AA^\dagger b\approx(2,0)$ и минимальную невязку $3$. Проверяем $A^*(AA^\dagger b-b)=0$. Добавка $(t,-t)$ меняет решение и сохраняет подогнанный результат.

| Проверка | Аналитическое значение | Результат |
|---|---:|---:|
| Невязка наименьших квадратов | $3$ | $3$ |
| Ошибка усечения $\mathrm{diag}(3,2,1)$ до ранга один в операторной норме | $2$ | $2$ |
| Та же ошибка в норме Фробениуса | $\sqrt5$ | $2{,}23606798$ |
| $\kappa_2(\mathrm{diag}(1,10^{-8}))$ | $10^8$ | $10^8$ |
| Число обусловленности соответствующей матрицы Грама | $10^{16}$ | $\approx10^{16}$ |

Первая проверка связывает факторизацию через ядро с ортогональным выбором представителя. Две следующие проверяют разные нормы одной ошибки. Последняя пара чисел показывает, как построение $A^*A$ усиливает разрыв между сингулярными масштабами.

## 3. Спектр возмущённой цепочки Жордана

Пусть $J_4$ — нильпотентный верхний сдвиг. Для $J_4+\varepsilon e_4e_1^{\mathsf T}$ при $\varepsilon>0$ уравнение для собственных чисел имеет вид $\lambda^4=\varepsilon$. Норма добавки равна $\varepsilon$. Сравним с результатом численного поиска всех четырёх корней.

| $\varepsilon$ | $\varepsilon^{1/4}$ | Вычисленный спектральный радиус |
|---:|---:|---:|
| $10^{-4}$ | $10^{-1}$ | $0{,}1$ |
| $10^{-8}$ | $10^{-2}$ | $0{,}01$ |
| $10^{-12}$ | $10^{-3}$ | $0{,}001$ |
| $10^{-16}$ | $10^{-4}$ | $0{,}0001$ |

В таблице численные значения округлены. Для каждого корня дополнительно проверяется отношение $\lambda^4/\varepsilon$. У исходного оператора есть один жорданов блок длины четыре, при любом положительном $\varepsilon$ появляется четыре различных комплексных собственных числа. Это объясняет, почему порог определения численного ранга и выбор способа вычисления спектра принадлежат постановке.

## 4. Знак площади и ранг тензора

Для $T=\mathrm{diag}(-3,2)$ определитель равен $-6$, произведение сингулярных чисел равно $6$. Величина площади меняется в шесть раз, а знак помнит смену ориентации.

Для $x=(1,i)$ и $y=(1,-i)$ коэффициенты тензора равны $xy^{\mathsf T}$. Его ранг равен одному, хотя все четыре коэффициента ненулевые. Сумма $e_1\otimes f_1+e_2\otimes f_2$ даёт единичную матрицу ранга два. Элемент первой строки и второго столбца у $xy^{\mathsf T}$ равен $-i$, а у $xy^*$ равен $i$. Этот тест позволяет заметить ошибочное добавление сопряжения в билинейную задачу.

## Сценарий

> [!example]- Код для воспроизведения
>
> ~~~python
> """Reproduce the four teaching examples in the Axler atlas course."""
>
> import json
> import platform
>
> import numpy as np
>
>
> def differentiation():
>     derivative = np.array([[0.0, 1.0, 0.0], [0.0, 0.0, 1.0], [0.0, 0.0, 0.0]])
>     new_basis = np.array([[1.0, 1.0, 1.0], [0.0, 1.0, 1.0], [0.0, 0.0, 2.0]])
>     transformed = np.linalg.solve(new_basis, derivative @ new_basis)
>     ranks = []
>     for matrix in (derivative, transformed):
>         ranks.append([int(np.linalg.matrix_rank(np.linalg.matrix_power(matrix, j)))
>                       for j in range(4)])
>     assert ranks == [[3, 2, 1, 0], [3, 2, 1, 0]]
>     np.testing.assert_allclose(new_basis @ transformed, derivative @ new_basis, atol=1e-14)
>     np.testing.assert_allclose(np.trace(transformed), np.trace(derivative), atol=1e-14)
>     return {
>         "original_matrix": derivative.tolist(),
>         "new_matrix": transformed.tolist(),
>         "kernel_dimensions": [3 - rank for rank in ranks[0]],
>         "trace": float(np.trace(transformed)),
>     }
>
>
> def least_squares_and_svd():
>     matrix = np.array([[1.0, 1.0], [0.0, 0.0]])
>     target = np.array([2.0, 3.0])
>     pseudoinverse = np.linalg.pinv(matrix)
>     least_norm = pseudoinverse @ target
>     fitted = matrix @ least_norm
>     residual = float(np.linalg.norm(fitted - target))
>     np.testing.assert_allclose(least_norm, [1.0, 1.0], atol=1e-14)
>     np.testing.assert_allclose(fitted, [2.0, 0.0], atol=1e-14)
>     np.testing.assert_allclose(matrix.T @ (fitted - target), [0.0, 0.0], atol=1e-14)
>     np.testing.assert_allclose(residual, 3.0)
>
>     operator = np.diag([3.0, 2.0, 1.0])
>     u, sigma, vh = np.linalg.svd(operator, full_matrices=False)
>     truncated = (u[:, :1] * sigma[:1]) @ vh[:1, :]
>     error = operator - truncated
>     spectral = float(np.linalg.norm(error, 2))
>     frobenius = float(np.linalg.norm(error, "fro"))
>     np.testing.assert_allclose([spectral, frobenius], [2.0, np.sqrt(5.0)])
>
>     thin = np.diag([1.0, 1e-8])
>     condition = float(np.linalg.cond(thin))
>     gram_condition = float(np.linalg.cond(thin.T @ thin))
>     np.testing.assert_allclose(gram_condition, condition**2, rtol=1e-14)
>     return {
>         "least_norm": least_norm.tolist(),
>         "fitted": fitted.tolist(),
>         "least_squares_residual": residual,
>         "rank_one_spectral_error": spectral,
>         "rank_one_frobenius_error": frobenius,
>         "condition": condition,
>         "gram_condition": gram_condition,
>     }
>
>
> def jordan_perturbation():
>     order = 4
>     jordan = np.diag(np.ones(order - 1), 1)
>     rows = []
>     for epsilon in (1e-4, 1e-8, 1e-12, 1e-16):
>         perturbation = np.zeros_like(jordan)
>         perturbation[-1, 0] = epsilon
>         eig = np.linalg.eigvals(jordan + perturbation)
>         radius = float(max(abs(eig)))
>         exact_radius = epsilon**(1 / order)
>         np.testing.assert_allclose(np.linalg.norm(perturbation, 2), epsilon, rtol=1e-14)
>         np.testing.assert_allclose(radius, exact_radius, rtol=1e-10)
>         np.testing.assert_allclose(eig**order / epsilon, np.ones(order), atol=1e-10)
>         rows.append({"perturbation_l2": epsilon, "spectral_radius": radius,
>                      "theoretical_radius": exact_radius})
>     return rows
>
>
> def forms_and_tensors():
>     reflected_stretch = np.diag([-3.0, 2.0])
>     oriented_area = float(np.linalg.det(reflected_stretch))
>     singular_volume = float(np.prod(np.linalg.svd(reflected_stretch, compute_uv=False)))
>     np.testing.assert_allclose([oriented_area, singular_volume], [-6.0, 6.0])
>
>     x = np.array([1.0, 1j])
>     y = np.array([1.0, -1j])
>     tensor = np.outer(x, y)
>     hermitian_product = np.outer(x, y.conjugate())
>     ranks = [int(np.linalg.matrix_rank(matrix)) for matrix in (tensor, np.eye(2))]
>     assert ranks == [1, 2]
>     np.testing.assert_allclose(tensor[0, 1], -1j)
>     np.testing.assert_allclose(hermitian_product[0, 1], 1j)
>     return {
>         "signed_area": oriented_area,
>         "singular_area_factor": singular_volume,
>         "tensor_ranks": ranks,
>         "imaginary_coordinate_of_tensor": float(tensor[0, 1].imag),
>         "imaginary_coordinate_after_conjugation": float(hermitian_product[0, 1].imag),
>     }
>
>
> def main():
>     print(json.dumps({
>         "python": platform.python_version(),
>         "numpy": np.__version__,
>         "differentiation": differentiation(),
>         "least_squares_and_svd": least_squares_and_svd(),
>         "jordan_perturbation": jordan_perturbation(),
>         "forms_and_tensors": forms_and_tensors(),
>     }, indent=2))
>
>
> if __name__ == "__main__":
>     main()
> ~~~

[[ladr-map|Карта курса]] · [[ladr-source-map|Указатель к книге]]
