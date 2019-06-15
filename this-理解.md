### this对象的理解
    this总是指向函数的直接调用者（而非间接调用者）；
    如果有new关键字，this指向new出来的那个对象；
    在事件中，this指向触发这个事件的对象，特殊的是，IE中attachEcent中this总是指向全局对象Window;

### this对象的理解,this是一个关键字，它代表函数运行时，自动生成一个内部对象，只能在函数内部使用
    1.作为纯粹的函数调用this指向全局对象
    2.作为对象的方法调用this指向调用对象
    3.作为构造函数被调用this指向新的对象（new会改变this的指向）
    4.apply调用this指向apply方法的第一个参数
    this总是指向函数的直接调用者（而并非间接调用者）；
    如果有new关键字，this指向new出来的那个对象；
    在事件中，this指向这个事件的对象，特殊的是，IE中的attachEvent中的this总是指向全局对象Window；