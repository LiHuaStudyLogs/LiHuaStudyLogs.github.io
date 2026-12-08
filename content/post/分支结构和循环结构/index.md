---
title: "分支结构和循环结构"
description: 学习分支、循环的语法
date: 2026-11-25
tags: 
    - code
    - weight-17 
categories:
    - 分支结构（if 和 switch）
    - 循环结构（for 和 while）
    - 死循环
    - break 和 continue 关键字
weight: 17 
---

## 分支结构

### if语法
```java
    if (判断式){
        // 判断式必须返回boolean值
        代码语句1
    }    
    else {
        代码语句2
    }    
```
* else语句和if语句成对存在：     
如果else前面有多个`if`语句，它只和最近的一个`if`成对存在     
！！！else可以不写

```java
    if (判断式) {
        代码语句1
    }else if (判断式) {
        代码语句2
    }else {
        代码语句2
    }  
```
从上往下运行，当有一个`if / else if`被执行，整个结构直接终止       
如果没有`if / else if`被执行，最后的else执行

### switch语句    
switch的旧写法：     
```java
    switch(判断值){
        // 判断值必须返回一个非boolean值的数值
        case 常量表达式1：
        // 常量表达式不能含有变量
            代码语句1
            break;
        case 值2：
            代码语句2
            代码语句3
            break;
        default:
            代码语句4
            break;
    }
```
1. **case后面的表达式的数值不能重复**    
2. default的逻辑就是**当所有的case都没有执行的时候，dafault执行**       
！！！default可以不写
3. 因为【性质1和2】的存在，所以`case`语句和`default`语句没有先后顺序要求       
可以随意打乱`case和default`的顺序，不会影响switch语句的判断逻辑

4. switch的穿透性：
当`某一个case`或者`default`被执行，只有执行到`break`才会彻底退出整个switch语句          
当`某一个case`或者`default`被执行，但是没有被break退出，它就会直接开始执行下面的`case/default语句`（即使不符合判断值）         
直到遇到break退出switch，或者完整执行switch 

![这是图片](/图2.png)       

* switch穿透性的利用：      
因为穿透性，我们可以把需要执行相同代码的case进行合并
```java
    case 1:
    case 2: 
        执行语句
	    break;
```
当然，我们也有不需要利用穿透性，更好的办法：
```java
    case 1,2:
        执行语句
        break;
```

5. yield关键字：     
当我们想让switch由判断执行语句，变成数值语句时，就使用yield
```java
    int date = 2;
    String str = switch (date){
            case 1: yield "1";
            case 2 : yield "2";
            default: yield "没有";
        };
```
* switch整体会有一个最终的返回值，yield相当于switch的`return`,所以使用了yield，就不需要`break`了        
因为必须要有返回值，所以！！！！必须写`default`语句              
* 因为是数值语句，整个switch不能独立存在，所以必须进行赋值/打印等其他操作，`int a = [switch语句] ;` （这就是结尾分号的由来）     

#### switch语句新玩法爆料     
旧的switch写法包含了所有switch相关的性质      
新的switch写法则是对旧的写法做减法             
```java
    switch (date){
        case 1 -> {
            代码语句1
        }
        case 2 -> {
            代码语句2
        }
        default -> {
            代码语句3
        }
    }
```
* 我们用`-> {}`新写法,它会默认帮我们写了`break语句`       
* 特别的，      
    1. 当我用新的写法
    2. 并且使用到yield做switch数值语句时      
    3. 并且只有yield语句这一行代码,不用加`{}`时               

则 ！！！yield也可以省略不写：
```java
    int num = switch (date){
        case 1 -> 1;
        case 2 -> {
            int a = 10;
            yield a;
        }
        default -> 0;
    };
```

* ！！！新的写法和旧的写法不能合并使用

### if结构和switch结构的选择
* 当我们的判断式，要比较的是一个范围，比如体重、身高要求在一个范围内        
我们就用`if-esle语句`
* 当我们的判断值，要比较的是某几个数值，比如问你是星期几      
我们就要用`switch语句`

## 循环结构

### for循环
![这是图片](/图片2.png)
```java
    for (int j = 0; j < 4; j++) {
        代码语句1
    }
```
* `i`这个变量的定义域在这个循环体内

### while循环
![这是图片](/图片3.png)

### do-while循环
![这是图片](/图片4.png)
* 注意结尾`;`的存在
相对于`while循环`,do-while一定会先执行一次代码，再进行判断

### while语句和for语句的选择
* 当我们明确循环的起始点、终点、步长时，使用for     
也就是说明确循环的次数       
* 当我们只知道循环终止的条件，不知道循环具体要执行多少次，就用while

## 死循环
![这是图片](/图片5.png)

## break和continue关键字        
* break         
终止整个循环
* continue      
终止这一次的循环，立即开始下一次的循环         

* continue和break一般都会搭配【分支结构】使用

## 其他
* 一个`{}`就是一个代码块，当代码块中只有一行执行代码时，代码块可省略

* `\t`制表符        
在字符串中使用，会在字符末尾加1~4个空格，让[前面的字符+空格数]总长度=[4的整数倍]      
```java
    static void main(String[] args) {
        String str = "ABCD\tEF\n" +
                "ABC\t\tEF";
        System.out.println(str);
    }
```
！！！我们使用制表符，让上下行的文本呈现对齐的效果