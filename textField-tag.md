`<textField>` - в отличие от статических текстовых <staticText> элементов, которые не изменяют содержание их текста, 
текстовые поля имеют ассоциированное выражение, которое вычисляется с каждой итерацией в источнике данных, чтобы 
получить текстовое содержимое, которое будет отображаться.

Дочерние теги:

* [reportElement](https://github.com/PO-31/QtReports/wiki/ReportElement-tag)
* [textElement](https://github.com/PO-31/QtReports/wiki/textElement-tag)
* [textFieldExpression](https://github.com/PO-31/QtReports/wiki/Text-Field-Expression-tag)

Атрибуты(необязательные):

* pattern
* isBlankWhenNull (true|false)
* isStretchWithOverflow (true|false) default: false
* evaluationTime (Now|Report|Page|Column|Group|Band|Auto) default: Auto