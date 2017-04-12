# groupFooter

`<groupFooter>` - дочерний тег тега [group](https://github.com/PO-31/QtReports/wiki/group-tag), устанавливающий поле, по которому будет происходить группировка.

Является обязательным тегом при использовании группировки. Внутри с помощью CDATA описывается поле, по которому будет происходить группировка.

## Пример использования      

     <groupFooter>

       <band height="40">

         <textField>

           <reportElement x="0" y="0" width="100" height="30" />

           <textFieldExpression class="QString">

             <![CDATA[$F{group_name}]]>

           </textFieldExpression>

         </textField>

       </band>

     </groupFooter>