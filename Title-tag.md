Title (парный)
`<title>` - Название отчета - отображается один раз в начале отчета.

Дочерние элементы:
<[band](https://github.com/PO-31/QtReports/wiki/Band-tag)>

Пример:

`<title>`
       <band height="50">

          <staticText>
   
               <reportElement x="100" y="16" width="100" height="20"/>

               <textElement verticalAlignment="Top" textAlignment="Right"/>

               <text><![CDATA[Title]]></text>

          </staticText>

       </band>
`<title>`
