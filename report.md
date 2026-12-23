# Лабораторная работа № 5
## Исследование методов анализа ассоциативных правил

**Вариант:** Market Basket Optimization (вариант отличается от Groceries в примере).  
**Начальные параметры:** `min_support = 0.02`, `min_confidence = 0.25`.

## 1. Введение

Цель работы — исследовать правила ассоциации на данных о совместных покупках, сравнить алгоритмы Apriori и FP-Growth, оценить влияние поддержки и достоверности и предложить способ визуального анализа правил.

Ассоциативное правило `A → C` утверждает, что транзакции с набором товаров `A` часто содержат и `C`. Поддержка — доля транзакций с `A ∪ C`, confidence — доля транзакций с `C` среди транзакций с `A`, lift — отношение confidence к частоте `C`. Lift больше 1 указывает на положительную связь, около 1 — на независимость, меньше 1 — на отрицательную связь. Высокий confidence сам по себе недостаточен: популярное следствие может давать высокий confidence без содержательной связи.

## 2. Анализ данных

Использован общедоступный набор [Market Basket Optimisation на Kaggle](https://www.kaggle.com/datasets/d4rklucif3r/market-basket-optimisation). CSV содержит покупки: одна строка — одна транзакция, столбцы — товары (ширина строк различается, пустые ячейки пропущены). Пустые значения исключены; текст очищен от пробелов и приведен к нижнему регистру; повтор товара внутри чека учитывается один раз.

- Число транзакций: **7,501**.
- Уникальных товаров: **119**.
- Средняя длина чека: **3.91**, медиана: **3**.
- Чеков ровно с одним товаром: **1,754 (23.4%)**.

Распределение длин чеков:  
![Длины транзакций](figures/01_transaction_lengths.png)

15 самых частых товаров и их доля в чеках:  
![Популярные товары](figures/02_top_items.png)

| Товар | Число транзакций | Поддержка |
|---|---:|---:|
| mineral water | 1788 | 0.2384 |
| eggs | 1348 | 0.1797 |
| spaghetti | 1306 | 0.1741 |
| french fries | 1282 | 0.1709 |
| chocolate | 1229 | 0.1638 |
| green tea | 991 | 0.1321 |
| milk | 972 | 0.1296 |
| ground beef | 737 | 0.0983 |
| frozen vegetables | 715 | 0.0953 |
| pancakes | 713 | 0.0951 |

Полный перечень уникальных товаров: `almonds`, `antioxydant juice`, `asparagus`, `avocado`, `babies food`, `bacon`, `barbecue sauce`, `black tea`, `blueberries`, `body spray`, `bramble`, `brownies`, `bug spray`, `burger sauce`, `burgers`, `butter`, `cake`, `candy bars`, `carrots`, `cauliflower`, `cereals`, `champagne`, `chicken`, `chili`, `chocolate`, `chocolate bread`, `chutney`, `cider`, `clothes accessories`, `cookies`, `cooking oil`, `corn`, `cottage cheese`, `cream`, `dessert wine`, `eggplant`, `eggs`, `energy bar`, `energy drink`, `escalope`, `extra dark chocolate`, `flax seed`, `french fries`, `french wine`, `fresh bread`, `fresh tuna`, `fromage blanc`, `frozen smoothie`, `frozen vegetables`, `gluten free bar`, `grated cheese`, `green beans`, `green grapes`, `green tea`, `ground beef`, `gums`, `ham`, `hand protein bar`, `herb & pepper`, `honey`, `hot dogs`, `ketchup`, `light cream`, `light mayo`, `low fat yogurt`, `magazines`, `mashed potato`, `mayonnaise`, `meatballs`, `melons`, `milk`, `mineral water`, `mint`, `mint green tea`, `muffins`, `mushroom cream sauce`, `napkins`, `nonfat milk`, `oatmeal`, `oil`, `olive oil`, `pancakes`, `parmesan cheese`, `pasta`, `pepper`, `pet food`, `pickles`, `protein bar`, `red wine`, `rice`, `salad`, `salmon`, `salt`, `sandwich`, `shallot`, `shampoo`, `shrimp`, `soda`, `soup`, `spaghetti`, `sparkling water`, `spinach`, `strawberries`, `strong cheese`, `tea`, `tomato juice`, `tomato sauce`, `tomatoes`, `toothpaste`, `turkey`, `vegetables mix`, `water spray`, `white wine`, `whole weat flour`, `whole wheat pasta`, `whole wheat rice`, `yams`, `yogurt cake`, `zucchini`.

Воспроизведение: установить библиотеки командой `python -m pip install -r requirements.txt`, затем запустить `python lab5_association_rules.py` из этой папки. Программа сохраняет таблицы результатов в `results/`, графики в `figures/` и обновляет этот отчет.

## 3. Ход работы

### 3.1. Подготовка транзакций

Сырые строки преобразованы `TransactionEncoder` в булеву матрицу размера **7501 × 119**: строка — чек, столбец — товар, `True` означает наличие товара. Алгоритмы получают одну и ту же матрицу. Порог начального варианта — поддержка 0,02 и достоверность 0,25.

### 3.2. Apriori и FP-Growth

Apriori расширяет частые наборы по уровням и использует анти-монотонность поддержки для отсева кандидатов. FP-Growth сжимает транзакции в FP-дерево и извлекает частые наборы без явного перебора всех кандидатов.

| Алгоритм | Частые наборы | Правила при confidence ≥ 0.25 | Время поиска наборов, с |
|---|---:|---:|---:|
| Apriori | 103 | 28 | 0.0186 |
| FP-Growth | 103 | 28 | 0.0522 |

Наборы Apriori и FP-Growth совпадают по составу и поддержке: **да**. Совпадают ли полученные правила с их метриками: **да**. Различия времени зависят от реализации, аппаратного обеспечения и нагрузки; корректность сравнивается при одинаковых данных и порогах.

Топ правил FP-Growth (сортировка по lift):  
| antecedents | consequents | support | confidence | lift | conviction | transactions | interpretation |
|---|---|---|---|---|---|---|---|
| ground beef | spaghetti | 0.0392 | 0.3989 | 2.2912 | 1.3740 | 294 | потенциально полезное (lift >= 1,3) |
| olive oil | spaghetti | 0.0229 | 0.3482 | 1.9998 | 1.2670 | 172 | потенциально полезное (lift >= 1,3) |
| soup | mineral water | 0.0231 | 0.4565 | 1.9150 | 1.4013 | 173 | потенциально полезное (lift >= 1,3) |
| burgers | eggs | 0.0288 | 0.3303 | 1.8378 | 1.2248 | 216 | потенциально полезное (lift >= 1,3) |
| olive oil | mineral water | 0.0276 | 0.4190 | 1.7579 | 1.3110 | 207 | потенциально полезное (lift >= 1,3) |
| tomatoes | spaghetti | 0.0209 | 0.3060 | 1.7578 | 1.1901 | 157 | потенциально полезное (lift >= 1,3) |
| ground beef | mineral water | 0.0409 | 0.4166 | 1.7475 | 1.3054 | 307 | потенциально полезное (lift >= 1,3) |
| shrimp | spaghetti | 0.0212 | 0.2966 | 1.7038 | 1.1742 | 159 | потенциально полезное (lift >= 1,3) |
| frozen vegetables | spaghetti | 0.0279 | 0.2923 | 1.6789 | 1.1670 | 209 | потенциально полезное (lift >= 1,3) |
| cooking oil | mineral water | 0.0201 | 0.3943 | 1.6540 | 1.2573 | 151 | потенциально полезное (lift >= 1,3) |

**Интерпретация:** Найдено 28 правил, из них 26 имеют lift ≥ 1,3; 0 правил имеют lift ≤ 1 и не показывают положительной ассоциации. Наибольший lift у правила **ground beef → spaghetti** (support=0.0392, confidence=0.3989, lift=2.2912).

Lift около единицы означает, что следствие встречается почти так же часто и без условия; такие правила считаются тривиальными, даже когда confidence заметен. Правила с lift ≥ 1,3 и достаточной поддержкой — более перспективные кандидаты, но не доказывают причинность и должны интерпретироваться с учетом числа наблюдений.

### 3.3. Влияние параметров

FP-Growth повторно применен при `min_support ∈ [0.005, 0.01, 0.02, 0.03, 0.05]` и `min_confidence ∈ [0.2, 0.25, 0.3, 0.4, 0.5]`. Поддержка меняет частые наборы; confidence фильтрует уже полученные правила. При уменьшении поддержки обычно растут количество наборов и правил, но снижается частота наблюдения. При увеличении confidence правил становится меньше и средняя достоверность обычно выше. Ниже — количество прошедших фильтр правил для каждой пары порогов.

| confidence_threshold | 0.005 | 0.01 | 0.02 | 0.03 | 0.05 |
|---|---|---|---|---|---|
| 0.2000 | 598 | 163 | 55 | 27 | 6 |
| 0.2500 | 395 | 95 | 28 | 10 | 4 |
| 0.3000 | 261 | 63 | 20 | 7 | 2 |
| 0.4000 | 90 | 18 | 3 | 1 | 0 |
| 0.5000 | 20 | 2 | 0 | 0 | 0 |

![Тепловая карта числа правил](figures/05_parameter_heatmap.png)

Таблица полных измерений сохранена в `results/parameter_sweep.csv`; для каждой пары также записаны средние confidence и lift среди найденных правил.

По измерениям при confidence=0,25 снижение поддержки с 0,05 до 0,005 увеличило число правил с **4 до 395** (частых наборов — с 28 до 725). При support=0,02 повышение минимального confidence с 0,20 до 0,40 сократило число правил с 55 до 3, при этом средний confidence правил вырос с 0.280 до 0.431, а средний lift — с 1.474 до 1.807. При пороге confidence=0,50 осталось 0 правил. В исходной точке найдено 28 правил, из которых 26 имеют lift ≥ 1,3. В этом запуске Apriori завершился за 0.0186 с, FP-Growth — за 0.0522 с; на небольшом наборе накладные расходы библиотеки могут перевесить преимущества конкретного алгоритма, поэтому это не универсальный вывод о скорости.

### 3.4. Порог поддержки по длине набора

Для точного определения порога подсчитаны встречаемости всех комбинаций товаров длины 1–4, образуемых внутри чеков. Для длины `k` рассчитан критический порог — наибольшее значение `min_support`, при котором еще сохраняется хотя бы один `k`-товарный набор. Он равен поддержке самого часто встречающегося `k`-набора; при выборе порога выше него алгоритм не найдет наборов такой длины, а при снижении порога наборы постепенно добавляются. Набор из одного товара сам по себе еще не образует правило; для правила с одним товаром слева и одним справа нужен набор длины 2. Расчет относится к наблюдаемым данным, не к генеральной совокупности.

| itemset_length | itemset | transaction_count | critical_support_threshold |
|---|---|---|---|
| 1 | mineral water | 1788 | 0.2384 |
| 2 | mineral water, spaghetti | 448 | 0.0597 |
| 3 | ground beef, mineral water, spaghetti | 128 | 0.0171 |
| 4 | chocolate, milk, mineral water, spaghetti | 37 | 0.0049 |

![Порог поддержки для разных длин](figures/08_support_threshold_by_length.png)

### 3.5. Визуализация правил

График confidence для правил с наибольшим lift:  
![Confidence правил](figures/04_top_rules_confidence.png)

**Собственная визуализация — карта правил:** положение точки показывает confidence (ось X) и lift (ось Y), размер точки пропорционален числу транзакций с набором `A ∪ C`, цвет также кодирует lift. Горизонтальная линия `lift = 1` соответствует независимости, а область выше `lift = 1,3` выделяет более сильные связи. Это позволяет отличить надежность условного прогноза от нетривиальности связи; редкие правила с большим lift следует трактовать осторожно.

![Карта ассоциативных правил](figures/06_rule_map.png)

Ориентированный граф показывает однотоварные правила: стрелка направлена от условия к следствию, подпись ребра — `confidence / lift`, толщина — confidence, цвет отражает lift. В отличие от неориентированного графа методички, этот граф сохраняет направление правила и поэтому не смешивает `A → C` с `C → A`.

![Ориентированный граф правил](figures/07_directed_rule_graph.png)

## 4. Заключение

На выбранном датасете построена бинарная матрица покупок и выполнен поиск правил двумя алгоритмами. При равных порогах наборы Apriori и FP-Growth дают одинаковый результат; скорость следует оценивать в рамках текущего запуска. Эксперименты подтверждают компромисс между охватом (низкая поддержка/confidence) и частотой/надежностью правил (более высокие пороги). Lift важен для отсева тривиальных связей, а поддержка — для оценки репрезентативности. График с confidence, lift и поддержкой помогает одновременно сопоставлять эти характеристики, но ассоциация не является причинной зависимостью.

## 5. Источники

1. Kaggle. [Market Basket Optimisation](https://www.kaggle.com/datasets/d4rklucif3r/market-basket-optimisation), загруженный CSV приложен в `data/Market_Basket_Optimisation.csv`.
2. Agrawal, R., Srikant, R. Fast Algorithms for Mining Association Rules. *Proc. 20th Int. Conf. Very Large Data Bases*, 1994.
3. Han, J., Pei, J., Yin, Y. Mining Frequent Patterns without Candidate Generation. *ACM SIGMOD*, 2000.
4. mlxtend. [Frequent Patterns API](https://rasbt.github.io/mlxtend/user_guide/frequent_patterns/).
5. Методические материалы лабораторной работы `ass_rules.pdf` (файл в этой папке).

## Приложение. Полный листинг программы

Полный исходный код воспроизводимого анализа находится в [lab5_association_rules.py](lab5_association_rules.py) и продублирован ниже.

```python
from __future__ import annotations

from collections import Counter
from itertools import combinations
from pathlib import Path
import time

import matplotlib

matplotlib.use("Agg")
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import seaborn as sns
from matplotlib.patches import FancyArrowPatch
from mlxtend.frequent_patterns import apriori, association_rules, fpgrowth
from mlxtend.preprocessing import TransactionEncoder


ROOT = Path(__file__).resolve().parent
DATA_PATH = ROOT / "data" / "Market_Basket_Optimisation.csv"
OUTPUT_DIR = ROOT / "results"
FIGURE_DIR = ROOT / "figures"
INITIAL_SUPPORT = 0.02
INITIAL_CONFIDENCE = 0.25
SUPPORT_THRESHOLDS = [0.005, 0.01, 0.02, 0.03, 0.05]
CONFIDENCE_THRESHOLDS = [0.20, 0.25, 0.30, 0.40, 0.50]

sns.set_theme(style="whitegrid")
plt.rcParams["figure.dpi"] = 120
plt.rcParams["font.family"] = "DejaVu Sans"


def load_transactions(path: Path) -> list[list[str]]:
    if not path.is_file():
        raise FileNotFoundError(f"Dataset not found: {path}")

    raw = pd.read_csv(path, header=None, dtype=str, encoding="utf-8-sig")
    transactions: list[list[str]] = []
    for row in raw.itertuples(index=False, name=None):
        items = list(dict.fromkeys(
            value.strip().lower()
            for value in row
            if isinstance(value, str) and value.strip()
        ))
        if items:
            transactions.append(items)
    if not transactions:
        raise ValueError(f"No non-empty transactions found in {path}")
    return transactions


def encode_transactions(transactions: list[list[str]]) -> pd.DataFrame:
    encoder = TransactionEncoder()
    encoded = encoder.fit(transactions).transform(transactions)
    return pd.DataFrame(encoded, columns=encoder.columns_, dtype=bool)


def format_itemset(items: frozenset[str] | set[str]) -> str:
    return ", ".join(sorted(items))


def mine(algorithm: str, basket: pd.DataFrame, support: float) -> tuple[pd.DataFrame, float]:
    started = time.perf_counter()
    if algorithm == "apriori":
        itemsets = apriori(basket, min_support=support, use_colnames=True)
    elif algorithm == "fpgrowth":
        itemsets = fpgrowth(basket, min_support=support, use_colnames=True)
    else:
        raise ValueError(f"Unsupported algorithm: {algorithm}")
    return itemsets, time.perf_counter() - started


def make_rules(itemsets: pd.DataFrame, confidence: float, n_transactions: int) -> pd.DataFrame:
    if itemsets.empty:
        return pd.DataFrame()
    return association_rules(
        itemsets,
        metric="confidence",
        min_threshold=confidence,
        num_itemsets=n_transactions,
    )


def prepare_rule_table(rules: pd.DataFrame, n_transactions: int) -> pd.DataFrame:
    if rules.empty:
        return pd.DataFrame(
            columns=[
                "antecedents", "consequents", "support", "confidence", "lift",
                "leverage", "conviction", "transactions", "interpretation",
            ]
        )
    table = rules.copy()
    table["antecedents"] = table["antecedents"].map(format_itemset)
    table["consequents"] = table["consequents"].map(format_itemset)
    table["transactions"] = (table["support"] * n_transactions).round().astype(int)
    table["interpretation"] = np.select(
        [table["lift"] >= 1.3, table["lift"] > 1.0],
        ["потенциально полезное (lift >= 1,3)", "положительная, но умеренная связь"],
        default="тривиальная/отрицательная связь (lift <= 1)",
    )
    return table.sort_values(
        ["lift", "confidence", "support"], ascending=False
    ).reset_index(drop=True)


def rule_key(rule: pd.Series) -> tuple[tuple[str, ...], tuple[str, ...]]:
    return tuple(sorted(rule["antecedents"])), tuple(sorted(rule["consequents"]))


def exact_support_thresholds(
    transactions: list[list[str]], max_length: int = 4
) -> pd.DataFrame:
    counts_by_length: dict[int, Counter[tuple[str, ...]]] = {
        length: Counter() for length in range(1, max_length + 1)
    }
    for transaction in transactions:
        unique_items = sorted(set(transaction))
        for length in range(1, min(max_length, len(unique_items)) + 1):
            counts_by_length[length].update(combinations(unique_items, length))

    rows = []
    n_transactions = len(transactions)
    for length, counts in counts_by_length.items():
        if not counts:
            continue
        itemset, count = counts.most_common(1)[0]
        rows.append(
            {
                "itemset_length": length,
                "itemset": ", ".join(itemset),
                "transaction_count": count,
                "critical_support_threshold": count / n_transactions,
            }
        )
    return pd.DataFrame(rows)


def save_figures(
    transactions: list[list[str]],
    basket: pd.DataFrame,
    item_counts: pd.Series,
    itemsets: pd.DataFrame,
    rule_table: pd.DataFrame,
    sweep: pd.DataFrame,
    support_curve: pd.DataFrame,
) -> None:
    FIGURE_DIR.mkdir(parents=True, exist_ok=True)

    lengths = pd.Series([len(items) for items in transactions])
    fig, ax = plt.subplots(figsize=(8, 4.5))
    bins = np.arange(0.5, lengths.max() + 1.5, 1)
    ax.hist(lengths, bins=bins, color="#2878B5", edgecolor="white")
    ax.set(title="Transaction length distribution", xlabel="Items per transaction", ylabel="Transactions")
    fig.tight_layout()
    fig.savefig(FIGURE_DIR / "01_transaction_lengths.png")
    plt.close(fig)

    top = item_counts.head(15).sort_values()
    fig, ax = plt.subplots(figsize=(9, 6))
    sns.barplot(x=top.values / len(transactions), y=top.index, color="#2878B5", ax=ax)
    ax.set(title="15 most frequent products", xlabel="Transaction support", ylabel="Product")
    fig.tight_layout()
    fig.savefig(FIGURE_DIR / "02_top_items.png")
    plt.close(fig)

    if not itemsets.empty:
        itemsets_by_length = itemsets.assign(
            length=itemsets["itemsets"].map(len)
        ).groupby("length")["support"].max()
        fig, ax = plt.subplots(figsize=(8, 4.5))
        ax.bar(itemsets_by_length.index, itemsets_by_length.values, color="#45A778")
        ax.set(
            title=f"Maximum support of frequent itemsets (min_support={INITIAL_SUPPORT:.3f})",
            xlabel="Number of products in itemset",
            ylabel="Maximum support",
            xticks=itemsets_by_length.index,
        )
        fig.tight_layout()
        fig.savefig(FIGURE_DIR / "03_itemset_support_by_length.png")
        plt.close(fig)

    if not rule_table.empty:
        top_rules = rule_table.head(15).iloc[::-1]
        labels = [
            f"{a} → {c}" for a, c in zip(top_rules["antecedents"], top_rules["consequents"])
        ]
        fig, ax = plt.subplots(figsize=(10, 7))
        ax.barh(labels, top_rules["confidence"], color="#D9822B")
        ax.set(title="Highest-lift rules: confidence", xlabel="Confidence", ylabel="Association rule")
        fig.tight_layout()
        fig.savefig(FIGURE_DIR / "04_top_rules_confidence.png")
        plt.close(fig)

        matrix = sweep.pivot(
            index="confidence_threshold", columns="support_threshold", values="rules"
        )
        fig, ax = plt.subplots(figsize=(8, 5))
        sns.heatmap(matrix, annot=True, fmt="g", cmap="YlGnBu", ax=ax)
        ax.set(title="Number of rules by parameter thresholds", xlabel="Minimum support", ylabel="Minimum confidence")
        fig.tight_layout()
        fig.savefig(FIGURE_DIR / "05_parameter_heatmap.png")
        plt.close(fig)

        fig, ax = plt.subplots(figsize=(9, 6))
        sizes = np.maximum(20, rule_table["support"].to_numpy() * len(transactions) * 1.4)
        points = ax.scatter(
            rule_table["confidence"], rule_table["lift"], s=sizes,
            c=rule_table["lift"], cmap="viridis", alpha=0.65,
            edgecolors="white", linewidths=0.4,
        )
        ax.axhline(1, color="gray", linestyle="--", linewidth=1, label="lift = 1 (independence)")
        ax.axhline(1.3, color="#C44E52", linestyle=":", linewidth=1, label="lift = 1.3")
        label_offsets = [
            (8, 6), (8, 8), (-110, 10), (10, 10), (10, 25),
            (-125, -20), (-85, 18), (-85, -18), (10, -15), (10, -28),
        ]
        for (_, row), offset in zip(rule_table.head(10).iterrows(), label_offsets):
            label = f"{row['antecedents']} → {row['consequents']}"
            ax.annotate(
                label[:42], (row["confidence"], row["lift"]), fontsize=7,
                xytext=offset, textcoords="offset points",
                arrowprops={"arrowstyle": "-", "color": "gray", "linewidth": 0.5},
            )
        fig.colorbar(points, ax=ax, label="Lift")
        ax.set(
            title="Rule map: confidence, lift and support",
            xlabel="Confidence",
            ylabel="Lift",
        )
        ax.legend(loc="best", fontsize=8)
        fig.tight_layout()
        fig.savefig(FIGURE_DIR / "06_rule_map.png")
        plt.close(fig)

        singleton_rules = rule_table[
            rule_table["antecedents"].map(lambda value: "," not in value)
            & rule_table["consequents"].map(lambda value: "," not in value)
        ].head(12)
        if not singleton_rules.empty:
            nodes = sorted(set(singleton_rules["antecedents"]) | set(singleton_rules["consequents"]))
            angles = np.linspace(0, 2 * np.pi, len(nodes), endpoint=False)
            positions = {
                node: np.array([np.cos(angle), np.sin(angle)])
                for node, angle in zip(nodes, angles)
            }
            fig, ax = plt.subplots(figsize=(10, 9))
            for _, row in singleton_rules.iterrows():
                start = positions[row["antecedents"]]
                end = positions[row["consequents"]]
                edge = FancyArrowPatch(
                    start, end, arrowstyle="-|>", mutation_scale=13,
                    connectionstyle="arc3,rad=0.12", shrinkA=16, shrinkB=16,
                    linewidth=0.8 + 2.2 * min(row["confidence"], 1),
                    color=plt.cm.plasma(min(row["lift"] / max(singleton_rules["lift"].max(), 1), 1)),
                    alpha=0.8,
                )
                ax.add_patch(edge)
                midpoint = (start + end) / 2
                ax.text(
                    midpoint[0], midpoint[1],
                    f"{row['confidence']:.2f} / {row['lift']:.2f}",
                    fontsize=7, ha="center",
                    bbox={"facecolor": "white", "alpha": 0.75, "edgecolor": "none"},
                )
            for node, point in positions.items():
                ax.scatter(*point, s=900, color="#71B7A1", edgecolor="#1D5A4A", zorder=3)
                ax.text(*point, node, ha="center", va="center", fontsize=8, zorder=4, wrap=True)
            ax.set(
                title="Directed graph of top singleton rules\n(edge label: confidence / lift)",
                xlim=(-1.35, 1.35), ylim=(-1.35, 1.35),
            )
            ax.set_aspect("equal")
            ax.axis("off")
            fig.tight_layout()
            fig.savefig(FIGURE_DIR / "07_directed_rule_graph.png")
            plt.close(fig)

    if not support_curve.empty:
        fig, ax = plt.subplots(figsize=(8, 4.5))
        ax.bar(
            support_curve["itemset_length"],
            support_curve["critical_support_threshold"],
            color="#8757A5",
        )
        ax.set(
            title="Support threshold for the strongest observed itemset of each length",
            xlabel="Itemset length",
            ylabel="Critical support threshold",
            xticks=support_curve["itemset_length"],
        )
        fig.tight_layout()
        fig.savefig(FIGURE_DIR / "08_support_threshold_by_length.png")
        plt.close(fig)


def write_report(
    transactions: list[list[str]],
    item_counts: pd.Series,
    support_curve: pd.DataFrame,
    apriori_itemsets: pd.DataFrame,
    fp_itemsets: pd.DataFrame,
    apriori_rules: pd.DataFrame,
    fp_rules: pd.DataFrame,
    rule_table: pd.DataFrame,
    sweep: pd.DataFrame,
    apriori_seconds: float,
    fp_seconds: float,
    basket_shape: tuple[int, int],
) -> None:
    source_code = Path(__file__).read_text(encoding="utf-8")
    lengths = np.array([len(row) for row in transactions])
    n_transactions, n_items = basket_shape
    one_itemset_transactions = int(np.sum(lengths == 1))
    avg_length = lengths.mean()
    median_length = float(np.median(lengths))
    top_products = item_counts.head(10)

    def markdown_table(frame: pd.DataFrame, columns: list[str], limit: int = 20) -> str:
        if frame.empty:
            return "_Нет строк для заданных параметров._"
        selected = frame[columns].head(limit)

        def cell(value: object) -> str:
            if pd.isna(value):
                return "—"
            if isinstance(value, (int, np.integer)):
                return str(value)
            if isinstance(value, (float, np.floating)):
                return f"{value:.4f}"
            return str(value).replace("|", "\\|")

        header = "| " + " | ".join(str(column) for column in columns) + " |"
        separator = "|" + "|".join("---" for _ in columns) + "|"
        rows = [
            "| " + " | ".join(cell(value) for value in row) + " |"
            for row in selected.itertuples(index=False, name=None)
        ]
        return "\n".join([header, separator, *rows])

    same_itemsets = set(
        (row["itemsets"], round(float(row["support"]), 12))
        for _, row in apriori_itemsets.iterrows()
    ) == set(
        (row["itemsets"], round(float(row["support"]), 12))
        for _, row in fp_itemsets.iterrows()
    )
    same_rules = {
        (rule_key(row), round(float(row["support"]), 12), round(float(row["confidence"]), 12), round(float(row["lift"]), 12))
        for _, row in apriori_rules.iterrows()
    } == {
        (rule_key(row), round(float(row["support"]), 12), round(float(row["confidence"]), 12), round(float(row["lift"]), 12))
        for _, row in fp_rules.iterrows()
    }
    top_rule_columns = [
        "antecedents", "consequents", "support", "confidence", "lift",
        "conviction", "transactions", "interpretation",
    ]
    if rule_table.empty:
        interpretation = "При заданных порогах правила не найдены; пороги следует снизить."
    else:
        useful_count = int((rule_table["lift"] >= 1.3).sum())
        trivial_count = int((rule_table["lift"] <= 1.0).sum())
        best = rule_table.iloc[0]
        interpretation = (
            f"Найдено {len(rule_table)} правил, из них {useful_count} имеют lift ≥ 1,3; "
            f"{trivial_count} правил имеют lift ≤ 1 и не показывают положительной "
            f"ассоциации. Наибольший lift у правила **{best['antecedents']} → "
            f"{best['consequents']}** (support={best['support']:.4f}, "
            f"confidence={best['confidence']:.4f}, lift={best['lift']:.4f})."
        )
    def sweep_row(support: float, confidence: float) -> pd.Series:
        selected = sweep[
            np.isclose(sweep["support_threshold"], support)
            & np.isclose(sweep["confidence_threshold"], confidence)
        ]
        return selected.iloc[0]

    loose_support = sweep_row(0.005, INITIAL_CONFIDENCE)
    strict_support = sweep_row(0.05, INITIAL_CONFIDENCE)
    low_confidence = sweep_row(INITIAL_SUPPORT, 0.20)
    middle_confidence = sweep_row(INITIAL_SUPPORT, 0.40)
    high_confidence_rules = sweep_row(INITIAL_SUPPORT, 0.50)
    useful_baseline_rules = int((rule_table["lift"] >= 1.3).sum())
    sweep_table = sweep.pivot(
        index="confidence_threshold", columns="support_threshold", values="rules"
    ).reset_index()
    sweep_columns = list(sweep_table.columns)
    best_example = markdown_table(rule_table, top_rule_columns, limit=10)
    full_items = ", ".join(f"`{item}`" for item in sorted(item_counts.index))
    support_table = markdown_table(
        support_curve,
        ["itemset_length", "itemset", "transaction_count", "critical_support_threshold"],
    )

    report = f"""# Лабораторная работа № 5
## Исследование методов анализа ассоциативных правил

**Вариант:** Market Basket Optimization (вариант отличается от Groceries в примере).  
**Начальные параметры:** `min_support = {INITIAL_SUPPORT}`, `min_confidence = {INITIAL_CONFIDENCE}`.

## 1. Введение

Цель работы — исследовать правила ассоциации на данных о совместных покупках, сравнить алгоритмы Apriori и FP-Growth, оценить влияние поддержки и достоверности и предложить способ визуального анализа правил.

Ассоциативное правило `A → C` утверждает, что транзакции с набором товаров `A` часто содержат и `C`. Поддержка — доля транзакций с `A ∪ C`, confidence — доля транзакций с `C` среди транзакций с `A`, lift — отношение confidence к частоте `C`. Lift больше 1 указывает на положительную связь, около 1 — на независимость, меньше 1 — на отрицательную связь. Высокий confidence сам по себе недостаточен: популярное следствие может давать высокий confidence без содержательной связи.

## 2. Анализ данных

Использован общедоступный набор [Market Basket Optimisation на Kaggle](https://www.kaggle.com/datasets/d4rklucif3r/market-basket-optimisation). CSV содержит покупки: одна строка — одна транзакция, столбцы — товары (ширина строк различается, пустые ячейки пропущены). Пустые значения исключены; текст очищен от пробелов и приведен к нижнему регистру; повтор товара внутри чека учитывается один раз.

- Число транзакций: **{n_transactions:,}**.
- Уникальных товаров: **{n_items}**.
- Средняя длина чека: **{avg_length:.2f}**, медиана: **{median_length:.0f}**.
- Чеков ровно с одним товаром: **{one_itemset_transactions:,} ({one_itemset_transactions / n_transactions:.1%})**.

Распределение длин чеков:  
![Длины транзакций](figures/01_transaction_lengths.png)

15 самых частых товаров и их доля в чеках:  
![Популярные товары](figures/02_top_items.png)

| Товар | Число транзакций | Поддержка |
|---|---:|---:|
{chr(10).join(f"| {item} | {int(count)} | {count / n_transactions:.4f} |" for item, count in top_products.items())}

Полный перечень уникальных товаров: {full_items}.

Воспроизведение: установить библиотеки командой `python -m pip install -r requirements.txt`, затем запустить `python lab5_association_rules.py` из этой папки. Программа сохраняет таблицы результатов в `results/`, графики в `figures/` и обновляет этот отчет.

## 3. Ход работы

### 3.1. Подготовка транзакций

Сырые строки преобразованы `TransactionEncoder` в булеву матрицу размера **{n_transactions} × {n_items}**: строка — чек, столбец — товар, `True` означает наличие товара. Алгоритмы получают одну и ту же матрицу. Порог начального варианта — поддержка 0,02 и достоверность 0,25.

### 3.2. Apriori и FP-Growth

Apriori расширяет частые наборы по уровням и использует анти-монотонность поддержки для отсева кандидатов. FP-Growth сжимает транзакции в FP-дерево и извлекает частые наборы без явного перебора всех кандидатов.

| Алгоритм | Частые наборы | Правила при confidence ≥ {INITIAL_CONFIDENCE:.2f} | Время поиска наборов, с |
|---|---:|---:|---:|
| Apriori | {len(apriori_itemsets)} | {len(apriori_rules)} | {apriori_seconds:.4f} |
| FP-Growth | {len(fp_itemsets)} | {len(fp_rules)} | {fp_seconds:.4f} |

Наборы Apriori и FP-Growth совпадают по составу и поддержке: **{ "да" if same_itemsets else "нет" }**. Совпадают ли полученные правила с их метриками: **{ "да" if same_rules else "нет" }**. Различия времени зависят от реализации, аппаратного обеспечения и нагрузки; корректность сравнивается при одинаковых данных и порогах.

Топ правил FP-Growth (сортировка по lift):  
{best_example}

**Интерпретация:** {interpretation}

Lift около единицы означает, что следствие встречается почти так же часто и без условия; такие правила считаются тривиальными, даже когда confidence заметен. Правила с lift ≥ 1,3 и достаточной поддержкой — более перспективные кандидаты, но не доказывают причинность и должны интерпретироваться с учетом числа наблюдений.

### 3.3. Влияние параметров

FP-Growth повторно применен при `min_support ∈ {SUPPORT_THRESHOLDS}` и `min_confidence ∈ {CONFIDENCE_THRESHOLDS}`. Поддержка меняет частые наборы; confidence фильтрует уже полученные правила. При уменьшении поддержки обычно растут количество наборов и правил, но снижается частота наблюдения. При увеличении confidence правил становится меньше и средняя достоверность обычно выше. Ниже — количество прошедших фильтр правил для каждой пары порогов.

{markdown_table(sweep_table, sweep_columns, limit=len(sweep_table))}

![Тепловая карта числа правил](figures/05_parameter_heatmap.png)

Таблица полных измерений сохранена в `results/parameter_sweep.csv`; для каждой пары также записаны средние confidence и lift среди найденных правил.

По измерениям при confidence=0,25 снижение поддержки с 0,05 до 0,005 увеличило число правил с **{int(strict_support["rules"])} до {int(loose_support["rules"])}** (частых наборов — с {int(strict_support["frequent_itemsets"])} до {int(loose_support["frequent_itemsets"])}). При support=0,02 повышение минимального confidence с 0,20 до 0,40 сократило число правил с {int(low_confidence["rules"])} до {int(middle_confidence["rules"])}, при этом средний confidence правил вырос с {low_confidence["mean_confidence"]:.3f} до {middle_confidence["mean_confidence"]:.3f}, а средний lift — с {low_confidence["mean_lift"]:.3f} до {middle_confidence["mean_lift"]:.3f}. При пороге confidence=0,50 осталось {int(high_confidence_rules["rules"])} правил. В исходной точке найдено {len(rule_table)} правил, из которых {useful_baseline_rules} имеют lift ≥ 1,3. В этом запуске Apriori завершился за {apriori_seconds:.4f} с, FP-Growth — за {fp_seconds:.4f} с; на небольшом наборе накладные расходы библиотеки могут перевесить преимущества конкретного алгоритма, поэтому это не универсальный вывод о скорости.

### 3.4. Порог поддержки по длине набора

Для точного определения порога подсчитаны встречаемости всех комбинаций товаров длины 1–4, образуемых внутри чеков. Для длины `k` рассчитан критический порог — наибольшее значение `min_support`, при котором еще сохраняется хотя бы один `k`-товарный набор. Он равен поддержке самого часто встречающегося `k`-набора; при выборе порога выше него алгоритм не найдет наборов такой длины, а при снижении порога наборы постепенно добавляются. Набор из одного товара сам по себе еще не образует правило; для правила с одним товаром слева и одним справа нужен набор длины 2. Расчет относится к наблюдаемым данным, не к генеральной совокупности.

{support_table}

![Порог поддержки для разных длин](figures/08_support_threshold_by_length.png)

### 3.5. Визуализация правил

График confidence для правил с наибольшим lift:  
![Confidence правил](figures/04_top_rules_confidence.png)

**Собственная визуализация — карта правил:** положение точки показывает confidence (ось X) и lift (ось Y), размер точки пропорционален числу транзакций с набором `A ∪ C`, цвет также кодирует lift. Горизонтальная линия `lift = 1` соответствует независимости, а область выше `lift = 1,3` выделяет более сильные связи. Это позволяет отличить надежность условного прогноза от нетривиальности связи; редкие правила с большим lift следует трактовать осторожно.

![Карта ассоциативных правил](figures/06_rule_map.png)

Ориентированный граф показывает однотоварные правила: стрелка направлена от условия к следствию, подпись ребра — `confidence / lift`, толщина — confidence, цвет отражает lift. В отличие от неориентированного графа методички, этот граф сохраняет направление правила и поэтому не смешивает `A → C` с `C → A`.

![Ориентированный граф правил](figures/07_directed_rule_graph.png)

## 4. Заключение

На выбранном датасете построена бинарная матрица покупок и выполнен поиск правил двумя алгоритмами. При равных порогах наборы Apriori и FP-Growth дают одинаковый результат; скорость следует оценивать в рамках текущего запуска. Эксперименты подтверждают компромисс между охватом (низкая поддержка/confidence) и частотой/надежностью правил (более высокие пороги). Lift важен для отсева тривиальных связей, а поддержка — для оценки репрезентативности. График с confidence, lift и поддержкой помогает одновременно сопоставлять эти характеристики, но ассоциация не является причинной зависимостью.

## 5. Источники

1. Kaggle. [Market Basket Optimisation](https://www.kaggle.com/datasets/d4rklucif3r/market-basket-optimisation), загруженный CSV приложен в `data/Market_Basket_Optimisation.csv`.
2. Agrawal, R., Srikant, R. Fast Algorithms for Mining Association Rules. *Proc. 20th Int. Conf. Very Large Data Bases*, 1994.
3. Han, J., Pei, J., Yin, Y. Mining Frequent Patterns without Candidate Generation. *ACM SIGMOD*, 2000.
4. mlxtend. [Frequent Patterns API](https://rasbt.github.io/mlxtend/user_guide/frequent_patterns/).
5. Методические материалы лабораторной работы `ass_rules.pdf` (файл в этой папке).

## Приложение. Полный листинг программы

Полный исходный код воспроизводимого анализа находится в [lab5_association_rules.py](lab5_association_rules.py) и продублирован ниже.

```python
{source_code.rstrip()}
```
"""
    (ROOT / "report.md").write_text(report, encoding="utf-8")


def main() -> None:
    OUTPUT_DIR.mkdir(parents=True, exist_ok=True)
    FIGURE_DIR.mkdir(parents=True, exist_ok=True)

    transactions = load_transactions(DATA_PATH)
    basket = encode_transactions(transactions)
    n_transactions = len(transactions)
    item_counts = pd.Series(
        Counter(item for transaction in transactions for item in set(transaction))
    ).sort_values(ascending=False)

    apriori_itemsets, apriori_seconds = mine("apriori", basket, INITIAL_SUPPORT)
    fp_itemsets, fp_seconds = mine("fpgrowth", basket, INITIAL_SUPPORT)
    apriori_rules = make_rules(apriori_itemsets, INITIAL_CONFIDENCE, n_transactions)
    fp_rules = make_rules(fp_itemsets, INITIAL_CONFIDENCE, n_transactions)
    apriori_table = prepare_rule_table(apriori_rules, n_transactions)
    fp_table = prepare_rule_table(fp_rules, n_transactions)

    apriori_itemsets.to_csv(OUTPUT_DIR / "apriori_frequent_itemsets.csv", index=False)
    fp_itemsets.to_csv(OUTPUT_DIR / "fpgrowth_frequent_itemsets.csv", index=False)
    apriori_table.to_csv(OUTPUT_DIR / "apriori_rules.csv", index=False)
    fp_table.to_csv(OUTPUT_DIR / "fpgrowth_rules.csv", index=False)

    sweep_rows = []
    for support in SUPPORT_THRESHOLDS:
        itemsets, _ = mine("fpgrowth", basket, support)
        for confidence in CONFIDENCE_THRESHOLDS:
            rules = make_rules(itemsets, confidence, n_transactions)
            sweep_rows.append(
                {
                    "support_threshold": support,
                    "confidence_threshold": confidence,
                    "frequent_itemsets": len(itemsets),
                    "rules": len(rules),
                    "mean_confidence": float(rules["confidence"].mean()) if not rules.empty else np.nan,
                    "mean_lift": float(rules["lift"].mean()) if not rules.empty else np.nan,
                    "useful_lift_rules": int((rules["lift"] >= 1.3).sum()) if not rules.empty else 0,
                }
            )
    sweep = pd.DataFrame(sweep_rows)
    sweep.to_csv(OUTPUT_DIR / "parameter_sweep.csv", index=False)

    support_curve = exact_support_thresholds(transactions, max_length=4)
    support_curve.to_csv(OUTPUT_DIR / "support_threshold_by_length.csv", index=False)
    rules_for_plot = fp_table
    save_figures(
        transactions, basket, item_counts, fp_itemsets, rules_for_plot, sweep, support_curve
    )
    write_report(
        transactions=transactions,
        item_counts=item_counts,
        support_curve=support_curve,
        apriori_itemsets=apriori_itemsets,
        fp_itemsets=fp_itemsets,
        apriori_rules=apriori_rules,
        fp_rules=fp_rules,
        rule_table=rules_for_plot,
        sweep=sweep,
        apriori_seconds=apriori_seconds,
        fp_seconds=fp_seconds,
        basket_shape=basket.shape,
    )

    print(f"Transactions: {n_transactions}; items: {basket.shape[1]}")
    print(
        f"Apriori itemsets/rules/time: {len(apriori_itemsets)}/{len(apriori_table)}/{apriori_seconds:.4f}s"
    )
    print(f"FP-Growth itemsets/rules/time: {len(fp_itemsets)}/{len(fp_table)}/{fp_seconds:.4f}s")
    if not rules_for_plot.empty:
        print("Top rules by lift:")
        print(
            rules_for_plot[
                ["antecedents", "consequents", "support", "confidence", "lift", "conviction"]
            ].head(10).to_string(index=False)
        )
    print(f"Report: {ROOT / 'report.md'}")


if __name__ == "__main__":
    main()
```
