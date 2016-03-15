#### Checklist при ошибке компиляции шаблона:
* фигурные скобки `{` и `}` в атрибуте должны быть указаны как `{{` и `}}`: `<a onclick="{{ id: 7 }}">click</a>`;
* нельзя переносить части html узла на новую строку: только так `<a onclick="..." href="..." class="..." ... >`;
* если есть несколько шаблонов, на которые можно заматчится, - матч выполняется на **последний**, который подходит;
* возможно, где-то используется html entity symbol типа `&nbsp;`. Просто так писать html entity нельзя, нужно их указывать внутри кавычек:
```html
// Bad
<span>Hey,</span>&nbsp;<span class="user_name"></span>

// Good
<span>Hey,</span>
"&nbsp;"
<span class="user_name"></span>
```

#### Функции
* для конкатинации строк лучше использовать синтаксис с подстановкой: `"block__{element-name}"`. Использовать `+` -- нельзя, он арифметический;
* для конкатенации длинных строк можно использовать скобочную запись:
```html
longTextConcat = (
    "oneLongTextPart"
    "twoLongTextPart"
)
```
* вместо `func foo(scalar name) { html(name) }` надо писать `func foo(xml name) { name }` 

[Подробнее про встроенные функции](https://github.com/pasaran/yate/blob/master/docs/built-in-functions.md)