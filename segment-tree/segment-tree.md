# Дерево отрезков (Segment Tree)

## Теория

### Задача

Дан массив `a` длины `n`. Нужно быстро:

* считать функцию на отрезке: сумму, максимум, минимум, `gcd` и т.п.
* изменять один элемент
* изменять весь отрезок сразу: прибавить, присвоить
* находить первый элемент, удовлетворяющий условию, например первый `a[i] >= x`

Префиксные суммы и Sparse Table отвечают на запрос за `O(1)`, но не переживают изменений.
Дерево отрезков делает всё перечисленное за `O(log n)`.

---

## Идея

**Дерево отрезков** — двоичное дерево, где каждая вершина отвечает за свой отрезок массива и хранит значение функции на нём.

* корень отвечает за весь массив `[0, n)`
* вершина с отрезком `[l, r)` делится пополам: `m = (l + r) / 2`, дети — `[l, m)` и `[m, r)`
* листья отвечают за отдельные элементы `[i, i + 1)`

Договорённости:

* все отрезки — **полуинтервалы** `[l, r)`, нумерация с `0`
* корень — вершина `0`, дети вершины `v` — `2v + 1` и `2v + 2`
* границы `l, r` **не храним** в вершине, а передаём в рекурсию — это в несколько раз экономит память

Дальше всё для **максимума с прибавлением на отрезке**. Другие операции пишутся заменой пары функций, см. раздел про обобщение.

---

## Хранение

```c++
const long long neutral = LLONG_MIN;

int n;
std::vector<long long> a, tree, lazy;

tree.assign(4 * n, neutral);
lazy.assign(4 * n, 0);
```

* `tree[v]` — максимум на отрезке вершины `v`
* `lazy[v]` — отложенное прибавление, нужно только для массовых операций
* `neutral` — **нейтральный элемент**: `max(x, neutral) = x`

### Почему `4n`

Высота дерева — `⌈log₂ n⌉`, поэтому номера вершин меньше:

```c++
2 * 2^⌈log₂ n⌉ < 4n
```

---

## Пересчёт вершины

Значение вершины собирается из значений детей.

```c++
long long combine(const long long x, const long long y) {
    return std::max(x, y);
}

void pull(const int v) {
    tree[v] = combine(tree[2 * v + 1], tree[2 * v + 2]);
}
```

Вся специфика задачи живёт в `combine` и `neutral` — остальной код от операции не зависит.

---

## Построение

Рекурсивно строим детей, затем пересчитываем вершину.

```c++
void build(const int v, const int l, const int r) {
    lazy[v] = 0;
    if (r - l == 1) {
        tree[v] = a[l];
        return;
    }
    const int m = (l + r) / 2;
    build(2 * v + 1, l, m);
    build(2 * v + 2, m, r);
    pull(v);
}
```

Вызов: `build(0, 0, n)`.

---

## Запрос на отрезке

Функция `get(v, l, r, ql, qr)` возвращает максимум на `[ql, qr)`, где `[l, r)` — отрезок вершины `v`.

```c++
long long get(const int v, const int l, const int r, const int ql, const int qr) {
    if (qr <= l || r <= ql) {
        return neutral;
    }
    if (ql <= l && r <= qr) {
        return tree[v];
    }
    push(v);
    const int m = (l + r) / 2;
    return combine(get(2 * v + 1, l, m, ql, qr), get(2 * v + 2, m, r, ql, qr));
}
```

Вызов: `get(0, 0, n, ql, qr)`.

### Три случая

* отрезок вершины **не пересекается** с запросом → нейтральный элемент
* отрезок вершины **целиком внутри** запроса → готовый ответ `tree[v]`
* **частичное пересечение** → спускаемся в обоих детей и объединяем ответы

`push(v)` нужен только при массовых операциях, без них эту строку можно убрать.

### Почему `O(log n)`

* на каждом уровне частично пересекаются с запросом не больше `2` вершин — те, что содержат границы `ql` и `qr`
* значит, на каждом уровне посещается не больше `4` вершин

---

## Изменение элемента

Присвоить `a[i] = x`: спускаемся до листа, меняем его и пересчитываем всех предков.

```c++
void set(const int v, const int l, const int r, const int i, const long long x) {
    if (r - l == 1) {
        tree[v] = x;
        return;
    }
    push(v);
    const int m = (l + r) / 2;
    if (i < m) {
        set(2 * v + 1, l, m, i, x);
    } else {
        set(2 * v + 2, m, r, i, x);
    }
    pull(v);
}
```

Вызов: `set(0, 0, n, i, x)`.

Меняется ровно один путь от корня до листа — `O(log n)` вершин.

---

## Массовые операции

Прибавить `k` ко всем элементам на `[ql, qr)`.

Менять каждый лист — это `O(n)`. Вместо этого используем **ленивое проталкивание** (lazy propagation).

### Применение и проталкивание

```c++
void apply(const int v, const long long k) {
    tree[v] += k;
    lazy[v] += k;
}

void push(const int v) {
    if (lazy[v] != 0) {
        apply(2 * v + 1, lazy[v]);
        apply(2 * v + 2, lazy[v]);
        lazy[v] = 0;
    }
}
```

* `apply(v, k)` — применить операцию ко всему отрезку вершины: сразу обновить ответ и запомнить, что детям тоже «должны» `k`
* `push(v)` — отдать долг детям

### Прибавление на отрезке

```c++
void add(const int v, const int l, const int r, const int ql, const int qr, const long long k) {
    if (qr <= l || r <= ql) {
        return;
    }
    if (ql <= l && r <= qr) {
        apply(v, k);
        return;
    }
    push(v);
    const int m = (l + r) / 2;
    add(2 * v + 1, l, m, ql, qr, k);
    add(2 * v + 2, m, r, ql, qr, k);
    pull(v);
}
```

Вызов: `add(0, 0, n, ql, qr, k)`.

### Ленивость на пальцах

* если отрезок вершины целиком внутри запроса — не идём глубже, а оставляем пометку в `lazy[v]`
* пометка спускается к детям только тогда, когда нам действительно нужно в них зайти
* поэтому `push(v)` стоит **перед каждым спуском** в детей: в `get`, `set`, `add` и спуске
* а `pull(v)` — **после** изменения детей
* `push` никогда не вызывается для листа: лист всегда либо целиком в запросе, либо вне его

Обходится то же множество вершин, что и в `get`, поэтому `O(log n)`.

---

## Спуск по дереву

Найти первый индекс `i >= ql`, для которого `a[i] >= x`, или `-1`.

Наивно: бинпоиск по ответу с `get` внутри — `O(log² n)`. Спуск по дереву делает это за `O(log n)`.

```c++
int find_first(const int v, const int l, const int r, const int ql, const long long x) {
    if (r <= ql || tree[v] < x) {
        return -1;
    }
    if (r - l == 1) {
        return l;
    }
    push(v);
    const int m = (l + r) / 2;
    const int res = find_first(2 * v + 1, l, m, ql, x);
    if (res != -1) {
        return res;
    }
    return find_first(2 * v + 2, m, r, ql, x);
}
```

Вызов: `find_first(0, 0, n, ql, x)`.

### Почему работает

* если максимум на отрезке вершины меньше `x` — подходящего элемента там точно нет, отсекаем за `O(1)`
* иначе идём сначала влево, потом вправо — так находим самый левый подходящий
* в «хорошую» вершину, где ответ точно есть, мы спускаемся один раз и сразу доходим до листа
* остальные вершины отсекаются сразу, их `O(log n)`, как в `get`

Так же ищут **k-й единичный элемент**, **первый префикс с суммой ≥ s** и т.п.: в вершине по значению левого ребёнка решаем, куда идти.

---

## Обобщение на другие операции

Для запросов подходит любая **ассоциативная** операция с нейтральным элементом:

| Операция | `combine(x, y)` | `neutral` |
|---|---|---|
| сумма | `x + y` | `0` |
| минимум | `std::min(x, y)` | `LLONG_MAX` |
| максимум | `std::max(x, y)` | `LLONG_MIN` |
| `gcd` | `std::gcd(x, y)` | `0` |

Коммутативность не нужна — важен только порядок: левый ребёнок, потом правый.

Для массовых операций меняются `apply` и `push`. Нужно уметь:

* применить операцию сразу к ответу на отрезке, не зная отдельных элементов
* **композировать** две отложенные операции в одну

| Запрос | Изменение | `apply(v, k)` |
|---|---|---|
| максимум / минимум | прибавить | `tree[v] += k` |
| сумма | прибавить | `tree[v] += k * len` |
| максимум / минимум | присвоить | `tree[v] = k` |
| сумма | присвоить | `tree[v] = k * len` |

* `len = r - l` — длина отрезка вершины, поэтому для суммы `apply` и `push` получают ещё и `l, r`
* для присвоения `lazy` хранит значение и флаг «есть пометка»: новое присвоение просто **перезаписывает** старое, а не складывается с ним

---

## Персистентность

### Что это такое

**Персистентная** структура данных хранит **все свои версии**: каждое изменение создаёт новую версию, а старые остаются доступными.

* **частичная персистентность** — читать можно любую версию, менять только последнюю
* **полная персистентность** — менять можно любую версию, получая от неё новую ветку

Наивно — копировать структуру целиком при каждом изменении: `O(n)` памяти на операцию.

### Копирование пути

В дереве отрезков изменение элемента затрагивает только **путь от корня до листа** — `O(log n)` вершин. Остальные поддеревья не меняются.

**Копирование пути** (path copying):

* создаём новые копии вершин только на изменяемом пути
* новые вершины ссылаются на **старые** неизменённые поддеревья
* новый корень — это новая версия, старый корень по-прежнему описывает старую версию

Версии делят общие поддеревья, поэтому каждое изменение стоит `O(log n)` новых вершин.

Нумерация `2v + 1, 2v + 2` больше не работает: у вершины может быть несколько «родителей» из разных версий. Поэтому каждая вершина хранит **указатели на детей**.

### Хранение

Дальше — персистентное ДО на **сумму** с прибавлением в точке.

```c++
struct node {
    long long sum;
    node* left;
    node* right;
};

std::vector<node*> roots;
```

* каждая вершина создаётся через `new` и живёт в куче
* `roots[t]` — указатель на корень версии `t`
* у листьев `left = right = nullptr`
* вершины **никогда не меняются** после создания — только создаются новые

### Построение

```c++
node* build(const int l, const int r) {
    if (r - l == 1) {
        return new node{a[l], nullptr, nullptr};
    }
    const int m = (l + r) / 2;
    node* left = build(l, m);
    node* right = build(m, r);
    return new node{left->sum + right->sum, left, right};
}
```

Вызов: `roots.push_back(build(0, n))` — это версия `0`.

### Изменение

Возвращает корень новой версии.

```c++
node* add(const node* v, const int l, const int r, const int i, const long long k) {
    if (r - l == 1) {
        return new node{v->sum + k, nullptr, nullptr};
    }
    const int m = (l + r) / 2;
    node* left = v->left;
    node* right = v->right;
    if (i < m) {
        left = add(left, l, m, i, k);
    } else {
        right = add(right, m, r, i, k);
    }
    return new node{left->sum + right->sum, left, right};
}
```

Вызов: `roots.push_back(add(roots[t], 0, n, i, k))` — новая версия из версии `t`.

* идём по пути к листу `i`
* одного ребёнка заменяем новой копией, второго берём **как есть** из старой версии — копируется только указатель, а не поддерево
* старая вершина `v` не меняется, поэтому она `const`

### Запрос

Ничем не отличается от обычного, только детей берём по указателям.

```c++
long long get(const node* v, const int l, const int r, const int ql, const int qr) {
    if (qr <= l || r <= ql) {
        return 0;
    }
    if (ql <= l && r <= qr) {
        return v->sum;
    }
    const int m = (l + r) / 2;
    return get(v->left, l, m, ql, qr) + get(v->right, m, r, ql, qr);
}
```

Вызов: `get(roots[t], 0, n, ql, qr)` — сумма на `[ql, qr)` в версии `t`.

### k-я порядковая статистика на отрезке

Классическая задача: найти `k`-й по возрастанию элемент на отрезке `[l, r)` массива, онлайн.

* сжимаем координаты: `c[i]` — номер значения `a[i]` среди различных, всего `m` значений
* строим ДО **по значениям** размера `m`, изначально из нулей — это версия `0`
* версия `i + 1` = версия `i` + прибавить `1` в точке `c[i]`
* тогда версия `i` хранит, сколько раз каждое значение встречается на префиксе `[0, i)`
* количество значений из отрезка `[x, y)` на `[l, r)` = разность версий `r` и `l`

Спускаемся одновременно по двум версиям:

```c++
int kth(const node* u, const node* v, const int l, const int r, const int k) {
    if (r - l == 1) {
        return l;
    }
    const int m = (l + r) / 2;
    const int cnt = static_cast<int>(v->left->sum - u->left->sum);
    if (k < cnt) {
        return kth(u->left, v->left, l, m, k);
    }
    return kth(u->right, v->right, m, r, k - cnt);
}
```

Вызов: `kth(roots[l], roots[r], 0, m, k)`, `k` с нуля. Возвращает номер значения после сжатия.

* `cnt` — сколько элементов `[l, r)` попало в левую половину значений
* если `k < cnt` — ответ слева, иначе справа, со сдвигом `k` на `cnt`

Так же решаются: количество чисел `< x` на отрезке, количество различных чисел на отрезке онлайн и т.п.

### Массовые операции

`push` меняет детей, а менять старые вершины нельзя. Есть два подхода.

**Копирование при проталкивании**: `push` создаёт новые копии детей и применяет пометку к ним. Работает для любых операций, но создаёт больше вершин.

**Постоянные пометки** (без проталкивания): пометка навсегда остаётся в вершине, а при запросе её вклад учитывается по пути вниз. Работает для прибавления.

```c++
struct node {
    long long sum, add;
    node* left;
    node* right;
};

node* add(node* v, const int l, const int r, const int ql, const int qr, const long long k) {
    if (qr <= l || r <= ql) {
        return v;
    }
    node* copy = new node(*v);
    copy->sum += k * (std::min(r, qr) - std::max(l, ql));
    if (ql <= l && r <= qr) {
        copy->add += k;
    } else {
        const int m = (l + r) / 2;
        copy->left = add(copy->left, l, m, ql, qr, k);
        copy->right = add(copy->right, m, r, ql, qr, k);
    }
    return copy;
}

long long get(const node* v, const int l, const int r, const int ql, const int qr) {
    if (qr <= l || r <= ql) {
        return 0;
    }
    if (ql <= l && r <= qr) {
        return v->sum;
    }
    const int m = (l + r) / 2;
    return v->add * (std::min(r, qr) - std::max(l, ql))
           + get(v->left, l, m, ql, qr) + get(v->right, m, r, ql, qr);
}
```

* `sum` — сумма на отрезке с учётом пометок этой вершины и её потомков, но **без** пометок предков
* при спуске в `get` добавляем вклад пометки текущей вершины на пересечении с запросом
* `copy` — копия вершины `v`: её меняем, а старая остаётся нетронутой
* если отрезок не задет, возвращаем **тот же** указатель `v` — поддерево переиспользуется

### Указатели на практике

* `new` на каждую вершину — медленное выделение памяти, вершины разбросаны по куче
* память не освобождаем: вершины общие для многих версий, и удалить одну версию отдельно непросто — в олимпиадных задачах это и не нужно
* если не укладывается по времени — заменить `new` на **пул**: заранее выделить массив вершин и раздавать их по очереди

```c++
node pool[max_nodes];
int pool_size = 0;

node* new_node(const node& value) {
    pool[pool_size] = value;
    return &pool[pool_size++];
}
```

`max_nodes` — с запасом `2n + q · (⌈log₂ n⌉ + 1)`.

---

## Асимптотика

Обычное ДО:

| Операция | Время |
|---|---|
| `build` | `O(n)` |
| `get` | `O(log n)` |
| `set` | `O(log n)` |
| `add` на отрезке | `O(log n)` |
| `find_first` | `O(log n)` |

* память — `4n` значений (и `4n` пометок для ленивого ДО)
* `build` — `O(n)`, потому что вершин меньше `4n` и каждая пересчитывается за `O(1)`
* остальное — `O(log n)`, потому что на каждом уровне посещается `O(1)` вершин

Персистентное ДО:

* время всех операций — такое же, но константа больше из-за `new` и обращений по указателям
* память — `2n` вершин на `build` и `O(log n)` новых вершин на каждое изменение:

```c++
O(n + q log n)
```

---

## Применения

* сумма / минимум / максимум на отрезке с изменениями
* массовые операции: прибавление и присвоение на отрезке
* спуск: первый элемент `≥ x`, k-я единица, первый префикс с суммой `≥ s`
* сканлайн: площадь объединения прямоугольников, количество точек в прямоугольнике
* Heavy-Light декомпозиция: запросы на путях в дереве
* запросы на поддеревьях через Эйлеров обход
* ДП с оптимизацией перехода через максимум / минимум на отрезке
* персистентное ДО: k-я порядковая статистика на отрезке, количество чисел `< x` на отрезке, количество различных на отрезке онлайн, доступ к старым версиям массива

---

## Готовая реализация

### Простое ДО: максимум, присвоение в точке, спуск

```c++
const long long neutral = LLONG_MIN;

int n;
std::vector<long long> a, tree;

long long combine(const long long x, const long long y) {
    return std::max(x, y);
}

void pull(const int v) {
    tree[v] = combine(tree[2 * v + 1], tree[2 * v + 2]);
}

void build(const int v, const int l, const int r) {
    if (r - l == 1) {
        tree[v] = a[l];
        return;
    }
    const int m = (l + r) / 2;
    build(2 * v + 1, l, m);
    build(2 * v + 2, m, r);
    pull(v);
}

long long get(const int v, const int l, const int r, const int ql, const int qr) {
    if (qr <= l || r <= ql) {
        return neutral;
    }
    if (ql <= l && r <= qr) {
        return tree[v];
    }
    const int m = (l + r) / 2;
    return combine(get(2 * v + 1, l, m, ql, qr), get(2 * v + 2, m, r, ql, qr));
}

void set(const int v, const int l, const int r, const int i, const long long x) {
    if (r - l == 1) {
        tree[v] = x;
        return;
    }
    const int m = (l + r) / 2;
    if (i < m) {
        set(2 * v + 1, l, m, i, x);
    } else {
        set(2 * v + 2, m, r, i, x);
    }
    pull(v);
}

int find_first(const int v, const int l, const int r, const int ql, const long long x) {
    if (r <= ql || tree[v] < x) {
        return -1;
    }
    if (r - l == 1) {
        return l;
    }
    const int m = (l + r) / 2;
    const int res = find_first(2 * v + 1, l, m, ql, x);
    if (res != -1) {
        return res;
    }
    return find_first(2 * v + 2, m, r, ql, x);
}

// tree.assign(4 * n, neutral);
// build(0, 0, n);
// get(0, 0, n, ql, qr);
// set(0, 0, n, i, x);
// find_first(0, 0, n, ql, x);
```

### Массовое ДО: максимум, прибавление на отрезке, присвоение в точке, спуск

```c++
const long long neutral = LLONG_MIN;

int n;
std::vector<long long> a, tree, lazy;

long long combine(const long long x, const long long y) {
    return std::max(x, y);
}

void pull(const int v) {
    tree[v] = combine(tree[2 * v + 1], tree[2 * v + 2]);
}

void apply(const int v, const long long k) {
    tree[v] += k;
    lazy[v] += k;
}

void push(const int v) {
    if (lazy[v] != 0) {
        apply(2 * v + 1, lazy[v]);
        apply(2 * v + 2, lazy[v]);
        lazy[v] = 0;
    }
}

void build(const int v, const int l, const int r) {
    lazy[v] = 0;
    if (r - l == 1) {
        tree[v] = a[l];
        return;
    }
    const int m = (l + r) / 2;
    build(2 * v + 1, l, m);
    build(2 * v + 2, m, r);
    pull(v);
}

long long get(const int v, const int l, const int r, const int ql, const int qr) {
    if (qr <= l || r <= ql) {
        return neutral;
    }
    if (ql <= l && r <= qr) {
        return tree[v];
    }
    push(v);
    const int m = (l + r) / 2;
    return combine(get(2 * v + 1, l, m, ql, qr), get(2 * v + 2, m, r, ql, qr));
}

void set(const int v, const int l, const int r, const int i, const long long x) {
    if (r - l == 1) {
        tree[v] = x;
        return;
    }
    push(v);
    const int m = (l + r) / 2;
    if (i < m) {
        set(2 * v + 1, l, m, i, x);
    } else {
        set(2 * v + 2, m, r, i, x);
    }
    pull(v);
}

void add(const int v, const int l, const int r, const int ql, const int qr, const long long k) {
    if (qr <= l || r <= ql) {
        return;
    }
    if (ql <= l && r <= qr) {
        apply(v, k);
        return;
    }
    push(v);
    const int m = (l + r) / 2;
    add(2 * v + 1, l, m, ql, qr, k);
    add(2 * v + 2, m, r, ql, qr, k);
    pull(v);
}

int find_first(const int v, const int l, const int r, const int ql, const long long x) {
    if (r <= ql || tree[v] < x) {
        return -1;
    }
    if (r - l == 1) {
        return l;
    }
    push(v);
    const int m = (l + r) / 2;
    const int res = find_first(2 * v + 1, l, m, ql, x);
    if (res != -1) {
        return res;
    }
    return find_first(2 * v + 2, m, r, ql, x);
}

// tree.assign(4 * n, neutral);
// lazy.assign(4 * n, 0);
// build(0, 0, n);
// get(0, 0, n, ql, qr);
// set(0, 0, n, i, x);
// add(0, 0, n, ql, qr, k);
// find_first(0, 0, n, ql, x);
```

### Персистентное ДО: сумма, прибавление в точке, k-я статистика

```c++
struct node {
    long long sum;
    node* left;
    node* right;
};

int n;
std::vector<long long> a;
std::vector<node*> roots;

node* build(const int l, const int r) {
    if (r - l == 1) {
        return new node{a[l], nullptr, nullptr};
    }
    const int m = (l + r) / 2;
    node* left = build(l, m);
    node* right = build(m, r);
    return new node{left->sum + right->sum, left, right};
}

node* add(const node* v, const int l, const int r, const int i, const long long k) {
    if (r - l == 1) {
        return new node{v->sum + k, nullptr, nullptr};
    }
    const int m = (l + r) / 2;
    node* left = v->left;
    node* right = v->right;
    if (i < m) {
        left = add(left, l, m, i, k);
    } else {
        right = add(right, m, r, i, k);
    }
    return new node{left->sum + right->sum, left, right};
}

long long get(const node* v, const int l, const int r, const int ql, const int qr) {
    if (qr <= l || r <= ql) {
        return 0;
    }
    if (ql <= l && r <= qr) {
        return v->sum;
    }
    const int m = (l + r) / 2;
    return get(v->left, l, m, ql, qr) + get(v->right, m, r, ql, qr);
}

int kth(const node* u, const node* v, const int l, const int r, const int k) {
    if (r - l == 1) {
        return l;
    }
    const int m = (l + r) / 2;
    const int cnt = static_cast<int>(v->left->sum - u->left->sum);
    if (k < cnt) {
        return kth(u->left, v->left, l, m, k);
    }
    return kth(u->right, v->right, m, r, k - cnt);
}

// roots.push_back(build(0, n));
// roots.push_back(add(roots[t], 0, n, i, k));
// get(roots[t], 0, n, ql, qr);
// kth(roots[l], roots[r], 0, n, k);
```
