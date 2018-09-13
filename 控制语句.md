# if语句
**if语句**  
_if语句_  
`if语句`  
***

### if语句
*  if语句是Java的条件分支语句，常见的格式如下：  
  &nbsp;&nbsp;&nbsp;`if(contition)  `  
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`statements1;`  
  &nbsp;&nbsp;&nbsp;`else  `  
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`statements2;`  
* 如果condition为true就执行statements1 否则执行statements2 ,只能执行其中的一个代码段  
* 在if和else语句后面只能有一条语句，如果希望包含多条语句，那么需要创建代码块
* 建议在if和else后面的代码块习惯性的用{}括起来，程序阅读起来更清晰且不易出错
* if...else...语句可以嵌套使用
* else...语句总是与位于### **同一代码块**中最近
* if...else...if语句是一种基于一系列嵌套if语句的常见编程结构  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`if(condition1)  `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`statements1;  `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`else if(condition2)  `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`statements2;  `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`eslse if(contition3)  `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`statements3;  `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`.  `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`.  `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`.  `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`else  `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`default statement;  `  