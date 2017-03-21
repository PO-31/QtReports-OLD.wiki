# Report (парный)

Тег Report - корневой элемент отчета. С него начинается и им заканчивается каждый отчет.

## Атрибуты

### Обязательный атрибут 
- Name (название отчета).

### Необязательные атрибуты: 
- PageWidth - ширина отчета, по умолчанию `595` 
- PageHeight - высота отчета, по умолчанию `842`
- Orientation - ориентация листа отчета, `(Portrait|Landscape)`

## Пример использования

`<report>`

  `Тело отчета`

`</report>`

## Дочерние элементы:  
<[Style](https://github.com/PO-31/QtReports/wiki/Style-tag)>, <[Title](https://github.com/PO-31/QtReports/wiki/Title-tag)>, <[Detail](https://github.com/PO-31/QtReports/wiki/Detail-tag)>.