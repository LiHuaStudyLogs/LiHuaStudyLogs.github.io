---
title: "JAVA提供的类"
description: 列举一些java的API，主要记录一些常用的方法和属性，已经对应的语法
date: 2026-12-10
tags: 
    - code
    - weight-35
categories:
    - 如何生成随机数？
    - 如何创建、操作字符串？
    - Object的方法重写
    - 集合-能改变长度的容器
    - 怎么把基本数据类型变成引用数据类型？
    - 怎么存储超级大的整数/小数？怎么精确存储、计算小数？
    - 常用的数学计算公式
    - System类
weight: 35  
---


## JAVA的API     
**Java提供的类**       

* API帮助文档 ：       
记录java的API，有文档的帮助，类不需要记，有用到就查看就行       
而且还有AI的帮助        
我们这里主要是进行简单列举和语法知识，方便你回忆         

1. 构造方法，怎么创建对应的对象？        
![这是图片](/图片1.png)             
         
2. 一些重要的方法                        
![这是图片](/图片2.png)             

3. 版本的兼容问题：       
![这是图片](/图片3.png)        
一些类和方法是后面的JDK版本，才出现的       

4. 从`Object`顶级父类继承的方法，有没有被重写？    

### （java.util）Random         
**当我想要生成随机的数字**        
专门用来生成随机数的类        

* 构造方法：  
`new Random()`       
`new Random(long seed)` ,创建的是【伪随机数】，是根据seed计算而来的数字，作为随机数（我们能预测每次`rd.nextXxx()`随机的结果）          

* 方法：       
    * 对象的方法：         
        1. `rd.nextInt(100)`, 生成一个 0（包含）到 100（不包含）之间的随机整数，也就是 0~99      
        用这个方法，想要生成`A~B`之间的整数，就要进行换算         
        `rd.nextInt(B-A+1)+A`,这样才能表示`[A,B]`,有点麻烦        

        2. `nextInt(int origin, int bound)`，生成随机整数，取值范围`[origin,bound)` 

        3. `rd.nextXxx()`,想要生成其他数据类型的随机数，也有对应的方法    


### （java.lang）String       
**字符串本身就是用jav提供的类，创造出来的对象**      

* 创建方式：      
    1. 直接赋值：     
    `String str = "ABC";`

    2. 构造方法:    
    ```java
    <!-- 构造方法（一） -->
    char data[] = {'a', 'b', 'c'};
    String str = new String(data);  
    <!-- 构造方法（二） -->
    String str = new String(String original);
    ！！！当然也可以空参构造，
    new String(); <-等价于->  new String("");      
    而不是默认空值
    ```
    * 直接`"ABC" ;`创建/构造方法`new方法`创建：     
        * ！！！字符串被创建后，内容是不能改变的，         
    不管那种方式创建，创建内存的空间中，存储的字符串内容不能改变         
    后面String的方法删除、拼接等，都是去新建字符串实现的  

        * 核心是内存存储方式的区别：     
            1. `String str = "ABC";` ，是把`"ABC"`存储在【字符串常量池】，数据具有唯一性（一个”abc”内容只会占用一块内存）         
        因为唯一性会复用存储的内容，比`new方法`的创建，更节省内存         
        ![这是图片](/图片4.png)      
        ![这是图片](/图片5.png)

* 方法：   
    * 对象的方法：      
        1. `str.equalsIgnoreCase(String s)`，比较字符串的内容（忽略大小写）      

        2. 根据`索引`操作字符串的方法：      
        ![这图片](/图片8.png)       
        `索引`截取字符串        
        ![这是图片](/图片9.png) 

        3. 根据`内容`操作字符串的方法：    
        ![这是图片](/图片10.png)

        4. 其他一些方法：    
        ![这是图片](/图片11.png)

#### （java.lang）String重写Object的方法      
* `str.toString()`       
返回字符串的内容

* `str.equals(String s)`         
比较字符串的内容

####  （java.lang）StringBuilder     
**字符串的工具类**
用这个类创建的字符串对象，是可变的，也就是一个对象的内存地址，里面存储的字符串内容可以改变         

！！！我们一般只在拼接字符串的时候使用，会加快运行速度,也节约了空间（减少创建对象的数量）

* 构造方法：      
`StringBuilder Str = new StringBuilder();`

* 方法：       
![这是图片](/图片12.png)

### 顶级父类Object
所有类都会继承里面的方法，我们我明确java的API是怎么重写这些方法的，       
也要明确自己写的类，要怎么重写这些方法     

* 对象方法：     
    1. `对象.getClass()`, 返回对象的类`class java.util.Random`          
    `对象.getClass().getName()`.返回类的名字`java.util.Random`   
        * `对象 instanceof 类`关键字      
        判断是对象是`类或这个类的子类`的实例化对象             
        `对象1.getClass() == 对象2.getClass()`      
        判断两个对象必须是`同一个类`的实例化对象 
              

    2. `对象.equals(Object o)`,判断参数对象是不是跟当前的对象，内存地址相同？是同一个内存地址的话，返回`true`      
    底层用的就是`==`号，`==`比较引用数据类型，就是比较内存地址       
        * 重写的方向：      
        我们一般会去比较【对象的属性值】       
        ![这是图片](/图片7.png)     
        * `Objects`是工具类,这里的static方法`equals`,是用来比较两个对象是不是同一个内存地址的 
        ```java
        public static boolean equals(Object a, Object b) {
        return (a == b) || (a != null && a.equals(b));
        }
        ```

    3. `对象.toString()`,对象字符串化，返回对象的内存地址
    ![这是图片](/图片6.png)  

### （java.util）ArrayList<E>      
**创建集合的类**        
数组：定义之后，【长度】不可变                 
！！！集合的【长度】可以变        

* 构造方法：     
`ArrayList<String>  arr  =  new  ArrayList<> ();`       
    * 类<泛型>：        
    泛型放到类后面，类里面所有的<E>，都会同步成这个类型（引用数据类型）       
    ```java
    public class ArrayList<E>{
        E elementData(int index) {
            return (E) elementData[index];
        }
    }
    ```       
    * 在创建集合的时候，给`ArrayList<泛型>`做泛型处理，则编译的时候，就会强制集合中的元素的类型，必须是泛型的类型（也可以是子类->父类的`隐式转换`），不然会报错       

* 方法：     
    * 对象方法：       
    ![这是图片](/图片13.png)  
    添加数据的方法`arr.add(Object o)`:           
        1. 参数只能是【引用数据类型】，所以，基本数据类型必须转换成`包装类`，才能添加到集合里       

        2. 方法是先进行添加的操作，最后有一个`boolean类型`的返回值，但是添加的代码设计，没有`false`的返回结，只有`true`,添加操作一定会成功（有泛型的存在）          
        那为什么还要写这个返回值呢？       
        ![这是图片](/图片14.png)      
        为了和其他的集合类对齐，它们的这个`add方法`都是重写同一个接口的，其他同级的集合类需要这个`boolean返回值`         

#### （java.util）ArrayList重写Object的方法      
* `str.toString()`       
返回集合的内容`[元素1，元素2]`

* `str.equals(String s)`         
比较集合里面的元素，是`str的元素1.equals(s的元素1)`        
集合里面的元素调用`equals`方法，结果都是`true`,则两个集合平等

### （java.lang）包装类      
基本数据类型，对应的引用数据类型：   
![这是图片](/图片15.png)      
            
* 创建的方法：     
    1. 直接赋值：    
    `Integer i = 100;`, 就是`Integer.valuOf()`方法的简写（虚拟机帮我们补全）

    2. 构造方法：     
    ![这是图片](/图片22.png)         

* 方法：    
    * 静态方法：     
    `Integer.valuOf(Int i)`,等价`Integer i = 100;`,用来创建包装类的对象      
    `Integer.valuOf(String str)`，可以把字符串转换成包装`类数据`  
    ![这是图片](/图片21.png)        
    相较于`new构造方法`，用这个方法创建对象更节省空间

    * 其他方法：
    ![这是图片](/图片23.png)     
    `Integer.ParseInt()` ,专门服务字符串的静态方法,出现非数字的字符，会报错

#### （java.lang）包装类重写Object的方法   
* `str.toString()`       
返回数值

* `str.equals(String s)`         
比较数值

#### 包装类的【自动拆箱，装箱】     
解决包装类（包装类是对象）之间不能运算的问题       
![这是图片](/图片24.png)        
包装类，参与运算，虚拟机会自动调用`对象.intValue()`方法，把包装类变回【基本数据类型】
![这是图片](/图片25.png)        
赋值的时候，会调用`Integer.valueOf(int 结果)`，把结果变回【包装类】       

### （java.math）BigDecimal 和 BigInteger     
**解决基本数据类型不能存储超大数字的问题，以及解决大额的小数不能精确存储的问题**       

#### BigInteger

* 创建方法：       
    1. 构造方法：   
    `BigInteger bigInteger = new BigInteger("12345678901239890876868676867998879786676o8979");`        
    要存储的数据，超过`long`类型的范围，就用字符串，传入BigInteger的`构造方法`

    2. 静态方法`BigInteger bigInteger = BigInteger.valueOf(long val)` :
    确保数字在`long`类型的范围内，就能用`BigInteger.valueOf`
    ![这是图片](/图片27.png)        
    如果传入的数字，不在数字常量池，也就是不是那33中的一个，就会使用`构造方法`的创建方式

* `BigInteger`和`BigDecimal`对象的存储逻辑:      
不管是上面那种创建方式，数字在BigInteger里面，都是以【数组】的形式存储的
![这是图片](/图片28.png)          
！！！这就是为什么能存储超大数字的原因          
也是为什么能精确的存储大额小数的原因         

* 方法：    
    * 静态方法：     
    `BigInteger.valueOf(long val)`           
    一般只要再特殊业务中，我们不得不转换成`BigInteger`，        
    不然，因为数字在`long`类型的范围内，我们可以直接创建`Long`包装类的对象       

    * 其他的方法（就是对这个存储的数据进行`+-*/`的运算）：   
    ![这是图片](/图片29.png)  

#### BigDecimal         

* 创建方式：     
    * 跟BigInteger的两个创建方式一样：      
        1. `BigInteger bigInteger = new BigInteger("1.234567890123989768679988797866768979");`       

        2. `BigDecimal bigDecimal00 = BigDecimal.valueOf("2.133697676743657649579867856474687897675685897960799866666");`   
        ![这是图片](/图片30.png)

    * 还多了一种：      
    `BigDecimal bigDecimal00 = BigDecimal.valueOf(2.133697676743657649579867856474687897675685897960799866666);`

！！！底层存储的机制都是一样的，          
如果想要精准的存储小数，我们就只能用`BigDecimal bigDecimal00 = BigDecimal.valueOf("2.133697676743657649579867856474687897675685897960799866666");`的方式创建对象         

* 为什么`小数`的传参位数超出`double类型`的存储范围，不会报错？而整数，超出`long类型`的存储范围会报错?         
    * 编译器对于`小数`和`整数`数值的处理方式：     
    整数是精准的，超出范围无法处理，只能报错       
    小数可以取近似值，不用报错，      
    所以，`BigDecimal bigDecimal00 = BigDecimal.valueOf("2.133697676743657649579867856474687897675685897960799866666");`          
    编译器，把数字求近似值`2.1336976767436577`，然后再传入参数,最后的结果也是【近似值】



##### （java.lang）包装类重写Object的方法   
* `str.toString()`       
返回数值

* `str.equals(String s)`         
比较数值


### （java.lang）Math类     
**数学计算专用的一个工具类（方法都是static的）**        
![这是图片](/图片17.png)      

### （java.lang）System类     
**工具类（方法都是static的）**        
![这是图片](/图片18.png)

1. 强制终止当前运行的jvm虚拟机：        
![这是图片](/图片19.png)    

2. 获取【系统时间】:
`1970.1.1  00：00：00`（时间原点）,C语言出生        
    * 从时间原点，开始计算到现在就是【系统时间】，以毫秒（1 s = 1000 ms）为单位

3. 把一个数组的元素粘贴到另一个数组中 ：      
```java
int[] num = {1,2,3,4,5};
int[] num00 = {0,0,0,0,0,1,1};
System.arraycopy(num, 1, num00, 0, num.length-1);
// 参数（动刀的数组，从哪里开始算，目标数组，从哪里开始算，要粘贴的元素个数）
for (int i = 0; i < num00.length; i++) {
    System.out.print(num00[i]);
}
// 结果： 2345011
```       

## 其他：      
* java类的参数取值规则         
java写的类，传入参数，在实际作用中，基本上都是`包前不包后`      
    * 比如：          
    `nextInt(int origin,int bound)`,实际参数传入A、B，这个时候方法的实际作用范围是`[A,B)`       

* 字符串常量池的内存位置：        
DK7之前在方法区（跟`静态区`是一样的，和类同时出现），现在高版本的JDK，把它存到的堆内存中，                    
但是存储的位置的改变，对它本身的作用没有影响         

* java中的包：       
    1. `Java.lang`,存放最基础的类            
无需`导包`的操作，里面的类能直接使用

