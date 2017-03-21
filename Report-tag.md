# Report (парный)

Тег Report - корневой элемент отчета. С него начинается и им заканчивается каждый отчет.

## Атрибуты

### Обязательный атрибут 
- Name (название отчета).

### Необязательные атрибуты: 
- PageWidth `(default 595)` (Ширина отчета)
- PageHeight `(default 842)` (Высота отчета)
- Orientation `(Portrait|Landscape)` (Ориентация листа отчета)

## Пример использования

`<report>`

  `Тело отчета`

`</report>`

## Дочерние элементы:  
<[Style](https://github.com/PO-31/QtReports/wiki/Style-tag)>, <[Title](https://github.com/PO-31/QtReports/wiki/Title-tag)>, <[Detail](https://github.com/PO-31/QtReports/wiki/Detail-tag)>.