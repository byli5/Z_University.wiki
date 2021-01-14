# 学习笔记

2020.12.22 周二
### Java实现计算器功能

> 1.GUI界面的实现
   面板由三部分组成：
   第一个面板放置输入信息和运算结果的显示文本域以及一个清除输入的按钮
   第二个面板放置数字按钮（“9、8、7、6、5、4、3、2、1、0”），点按钮（“.”）及等于（“=”）按钮。
   第三个面板放置4个运算符 — —加、减、乘、除
  
> **2.设置监听**
   事件通过action方法完成

**3.计算功能的实现**
   用户输入的是字符串，在运算之前，需要将其转换成其他数据类型，这里，需要将字符串转换成double值。


***

**2020.12.23 周三**

> 1.界面设计
最上面为一个JTextFie对象，和一个清除键。下面是一个4*4的Grid Layoout布局的Jpanel对象，进而在这个对象的基础上，再放置16个Jbutton对象。
由2个面板组成，
第一个面板放置输入信息和运算结果的显示文本域以及一个清除输入的按钮。SetLayout方法用于设置容器的布局管理器。此程序采用流布局，即FlowLayout,所有放置的组件按大小依次排列。
第二个面板放置数字按钮（“9、8、7、6、5、4、3、2、1、0”），加、减、乘、除，点按钮（“、”）及等于（“=”）按钮。在for循环中，依次实例化9个数字按钮，并将按钮用add方法加入到面板2 中。setForeground方法可为组件设置前景色，这里为功能键按钮设置为红色，以将功能按钮与数字按钮分开。

> 界面当中用到的组件：
JFrame 个普通的窗口（绝大多数 Swing 图形界面程序使用 JFrame 作为顶层容器）
JPanel 一般轻量级面板容器组件(作为JFrame中间容器)
JTextField  文本域
JButton  按钮

> 2.事件处理
实现ActionListener接口，并重写actionPerformed方法。
通过String label = e.getActionCommand();获取用户输入的输入。
判断用户输入的清除键，数字还是操作运算符。

> 3.运算逻辑
数字运算用户输入的是字符串，有运算之前，需要将其转换成其他数据类型，这里，需要将字符串转换成double值。首先，从字符串得到一个Double类的实例，调用该实例的doubleValue方法可得到与字符串对应的double值。也可以调用Double类中的parseDouble方法直接从字符得到double值。

> 4.注意点
> 1）在进行除法运算时候，除数为0的情况。
> 2）对于浮点数运算的处理

![](![](https://github.com/byli5/image/blob/main/calculator.png))

***
**2020.12.26   周六**
### 关于实现计算器功能逻辑，技术细节的几点思考

> 1. 当用户先输入的是运算符而不是运算操作数时，此时number为空，就无法解析第一个操作数。
解决方法为：在用户按下“+-*/=”这些操作数时，我们应该先判断number里面是否有值，如果有继续处理，如果没有，在显示框中给出提示信息。
实现代码如下：
 `if(!number.toString().equals("")){
   //正常处理代码
   }
   else {
    txtResult.setText("请输入第一个操作数!");
   }
`
  

> 2. 当在做除法运算时，如果用户输入的第二个操作数为"0"，显然是不合法的。
解决方法为：定义一个boolean类型的变量validFlag，默认为true，在做除法运算时候，当第二个操作数为0时，将该变量设置为false，并在文本框中给出提示信息。
实现代码如下：
  `   //Judge whether divisor is zero
   boolean validFlag = true;
     ...
    case "/":
	if (new BigDecimal("0").equals(number2)){
		validFlag = false;
	}else {
		result = number1.divide(number2);
	}
	break;
    if (validFlag) {
	txtResult.setText(String.valueOf(result));
    }else {
	txtResult.setText("除数不能为零");
 	validFlag = true;
    }	
`
> 3. 关于浮点数计算精度的问题。
解决方法:用两个BigDecimal对象去接收用户输入的操作数的值，而不用double类型类型，去操作加减乘除运算。
`BigDecimal number1 = new BigDecimal("0");`
`BigDecimal number2 = new BigDecimal("0");`

> 4. 连乘积的问题 用第一次运算的结果作为下一次运算的操作数。
解决方法：当一次运算结束后，将运算的结果赋值给number即可。
number.append(result);

> 5. 关于小数点的问题
 1）当用户第一次只输入小数点不输入任何数字时，在文本框默认显示为"0."。
 2）一个操作数的小数点只能有一个，不能连续输入多个小数点
具体代码：
`if (".".indexOf(label)>=0){
	if (number.length()==0){
		number.append("0.");
	}else if (number.toString().indexOf(".")==-1){
		number.append(".");
	}else {
		number.append("");
	}
  }else {
    number.append(label);
  }
` 
***
**2020.12.29  周二**
### 重构计算器的代码

>1. 将之前界面设计和监听事件都放在Calculator一个类中实现的逻辑，拆分成这样几个类。

  > * CalculatorView--用于界面的展示
  > * ComActionListener--用于事件监听
  > *  CalculatorApplication--用于启动程序

>    这样做的好处在于，将界面设计和具体业务逻辑相分离，降低耦合度，有利于程序的可扩展性和可维护性。

> 2. 定义一个CalConstant常量类，为以后界面新增其他运算符提供便利。

> 3. 第二种方式：用两个栈的方式实现具体的加减乘除逻辑。
   >   *  两个栈，一个用来存放操作数，一个用来存放操作运算符。
   >  * （该方式目前只能进行整数的加减乘除运算，不能进行浮点数的运算）

**2020.12.30 周四**
* 1.读《Java核心技术卷1》的书
* 2.做了两个关于cmake的demo

***
**2020.1.2—1.3**
* 1.刷leetcode的题
* 2.读《Java核心技术卷1》
* 3.写【2021时间的朋友】体会

**2020.1.14**
* 1.写计算表达式的接口
* 2.搭建微软代码的开发环境
* 1.读《Java核心技术卷1》






