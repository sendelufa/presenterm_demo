---
title: Демонстрация presenterm
sub_title: полезный подзаголовок
authors:
 - Константин
 - 2026
theme:
  name: dark
---

Пример заголовка
===

Это просто _текст_.

## Важный список

<!-- incremental_lists: true -->
- первый элемент
- второй
- третий

<!-- end_slide -->

Колонки
===

<!-- column_layout: [3, 2] -->
<!-- column: 0 -->
Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.
<!-- column: 1 -->
![](cat.png)

<!-- end_slide -->

Мой прекрасный код
===

```rust +line_numbers
fn hello_world() {
    println!("Hello world");
}
```

```mermaid +render
---
title: Sales Rank (Simple)
---
graph TD
Client --> web[Web Server]
web --> salesApi[Sales API] & readApi[Read API]
service[Sales Rank Service]

subgraph storage
db[SQL]
store[Object Store]
end

service --> db & store
salesApi --> db & store
readApi --> db
```

<!-- end_slide -->

Формула
===

```latex +render
\[ \sum_{n=1}^{\infty} 2^{-n} = 1 \]
```

```typst +render +width:50%
$f(x) = x + 1$
```

```bash +exec_replace +no_background
echo https://t.me/three_monitors | qrencode -t utf8i | lolcat -f
```
