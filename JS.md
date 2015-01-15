JS一条语句成为statement.
JS函数可用于赋值：
var square = function(x){  //square 成为一个函数: square(x){return x*x;}
     return x*x;
};  
JS 有三种方法，对象方法，类方法(静态方法)，原型方法(prototype):
function People(name)
{
  this.name=name;
  //对象方法,即在people定义的方法
  this.Introduce=function(){
    alert("My name is "+this.name);
  }
}
//类方法，即 static Run();
People.Run=function(){
  alert("I can run");
}
//原型方法, 在对象声明外部，给对象增加对象方法.
People.prototype.IntroduceChinese=function(){
  alert("我的名字是"+this.name);
}
转自：http://www.cnblogs.com/yjf512/archive/2011/06/03/2071914.html

