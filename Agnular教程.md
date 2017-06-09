## Install 
就打开nodejs的命令行，然后输入以下代码下载angula框架
```
npm install angular
```
**注意:如果在这个后面加上@的话，就是制定版本下载**
```
npm install angular@X.X.X
```
jQ是(工具)**库**,angular(ng)是**框架**,框架比库大一个等级，
1. 库是一堆封装的方法，
2. 框架是一个图纸，不仅提供方法，还提供实现的思路

jQ比较轻量级,angular比较重

## Require
在引入的时候**一般**使用未压缩版本
压缩和未压缩的区别在于，压缩的JS，是把一些变量名用简单的字符代替，然后把一些换行跟空格跟注释删掉

把Nodejs下载好的angular框架(未压缩版本)复制到项目JS目录
用`script`标签引入angular框架到HTML页面中
```javascript
	<script src="js/angular.js"></script>
```

## Module
angular是用模块化开发的，所以一般来说，一个angular程序就由一个主模块完成所有功能，一个主模块是由N个小模块组装成的
定义一个模块的方法就是`angular.module()`方法，接受两个参数
```javascript
	angular.module("模块的名字",['引入分模块的名字'])
```
模块化开发，方便我们团队开发，方便分工合作，方便找出问题的根源
```javascript
	//定义一个模块,是一个模块函数,主模块
	angular.module("app1",['app2','app3'])
	//小模块
	angular.module("app2",[])
	angular.module("app3",[])
```
ng-app作为一个属性值可以放在任何标签上，建议放在`<html>`和`<body>`标签上，放在那个标签上，那就是主模块控制那个标签的闭合作用域
```javascript
	ng-app="主模块的名字"
```
**ng-controller**作为控制器的定义标签，放在ng-app闭合标签的范围内

**ng-app**就是整个程序的作用域
abc控制器和cbd都是由demo主模块划分出来的小作用域
```javascript
<html ng-app="demo">
	<head>
		<meta charset="UTF-8">
		<title></title>
	</head>
	<body>
		<div ng-controller="abc">
			
		</div>
		<div ng-controller="cbd">
			
		</div>
	</body>
</html>
```
定义控制器就是用`.controller()`在主模块的基础上链式调用，此函数第一个参数就是控制器的名字，第二个参数就是数组，数组里面放一个匿名函数，此匿名函数就是该控制器的逻辑
```javascript
	angular.module("demo",[])
		.controller("控制器的名字",[function(){
			//code 控制器的逻辑
		}])
		.controller("控制器的名字",[function(){
			
		}]);
```

## Scope
定义完一个控制器后，在控制器的第二个参数(函数)里面注入一个`$scope`的形参，$scope就是控制所在范围的绑定的值
`$scope`=>`{{}}`
`$scope.name`=>`{{name}}`
控制层 C
```javascript
.controller("abc",function($scope){
			$scope//是一个对象
			$scope.name  = "laoxie";
			$scope.age = 18
		})
```
视图层 V
```javascript
<div ng-controller="abc">
			<p>{{name}}</p>
			<p>{{age}}</p>
		</div>
```
表达式：{{}},两个大括号可以放在任何地方,只要$scope定义了，{{}}对应显示对应的值
可以放在标签里面，可以放在属性值里面
```javascript
	<p>{{name}}</p>
	<p id="{{name}}">{{name}}</p>
	<style>
		.blue{
			color: {{color}};
		}
	</style>
```

## 引入JS的地方
如果把`script`放在`body`前面，那么就会先加载JS，因为一般JS比较大，所以阻塞这个HTML结构的渲染
反之，为了用户体验，就先加载HTML结构，再加载JS

一般我们也会把`link`放在`body`前面，因为CSS一般比较小，并且我们要渲染页面就先需要样式，不然排版就会混乱

## 指令
angular框架自带的一套属性值，往这个属性值放制定值就呈现不同逻辑
```javascript
	ng-XX=""
	ng-app
	ng-controller
	ng-click = "function"
	ng-bind = "name" ==> {{name}}
	ng-model = "" //此指令一般配合input select textarea标签使用
	ng-repeat = "array" "单项(名字乱来) in 数组" 一般配合ul select table标签使用
	ng-show = "bool""接受一个布尔值" 如果为真则显示，反之则隐藏
	ng-if = "bool" ng-if直接把DOM节点删除，或者插入DOM节点，ng-if比ng-show效率高一点
	ng-class = "object" ng-class接受的对象，对象名就是这个类名，属性值就是布尔值，如果右边的布尔值为真，那左边的类就出现，反之就隐藏
	ng-src="{{路径}}"
	ng-href="{{路劲}}"
	ng-switch="变量"配合ng-switch-when=""
```

1. 你如果用`ng-bind`，那就可以把JS放在`body`下面(老姚严谨用这种)
2. 如果用`{{}}`，那最好把JS放在`body`上面(老谢喜欢偷懒用这种)

## MVC MVVM

如图所示：

![qq 20170411101325](https://cloud.githubusercontent.com/assets/17243165/24891626/b45e2044-1ea9-11e7-86a5-99cc64ec8f66.png)

**M**:model模型也就是存取着数据(数据来自于后台ajax&jsonp$表单提交);

**C**:controller控制器就是一个媒介，也就是连接着数据跟视图的一直无形手;

**V**:view视图，视图其实就是DOM层先结构，也可以理解为页面呈现的状态;
```javascript
	M($scope绑定的值)--C-->V(ng-bind or {{}})
	V(ng-model)--C-->M($scope绑定的值)
```
**jQ**是基于节点驱动的:`$().val,$().text`

**ng**是基于数据驱动的:`ng-model,{{}}/ng-bind`

## 自定义指令
```javascript
app.direcitve("指令的名字",自定义指令的函数(逻辑))
```
Angular叫指令，事实上就是组件
### restrict
ECMA:

|值|value|
|-|-|
|element|元素，标签|
|attribute|属性|
|class|类|
|m|注释|


如果不写就是默认所有形式都可以呈现,可以支持"EA"和"EAMC"

1. 尽量少用ng-XXX前缀自定义指令
2. 尽量少用HTML定义好的标签，比如header,footer,nav

### templateUrl
如果组件html结构比较简单我们用`template`，如果组件html结构比较复杂我们用`templateUrl`
templateUrl获取html所在的文件路径

### replace
接受一个布尔值
如果replace是真的话，那组件的标签会被html结构替换，如果replace是false的话，那么组件的标签名会出现，那方便我们分组管理这些组件

### link
link接受一个匿名函数，该匿名函数有三个形参(scope,ele,attr)
```javascript
				link:function(scope,ele,attr){
					//link 无非就是组件的控制器 存放该组件数据模型
					//model
					scope.name = "lan";
					scope.text = "第一个组件，";
					scope.Click = function(){
						console.log("click")
					}
				}
```

**scope**

link函数就是控制该组件的逻辑，可以给组件提供数据模型（对scope绑定字符串，布尔值，数字，函数...）
可以理解为组件内部的控制器


**ele**
>如果我们的项目里面用引用jQuery，我们可以把节点交给jq处理,$(ele),如果我们没有引入jQuery，那么我们就用jQLite
jQlite是jQuery的小型版本，两者是不冲突，下面就是jQlite的接口文档


- addClass()-为每个匹配的元素添加指定的样式类名
- after()-在匹配元素集合中的每个元素后面插入参数所指定的内容，作为其兄弟节点
- append()-在每个匹配元素里面的末尾处插入参数内容
- attr() - 获取匹配的元素集合中的第一个元素的属性的值
- bind() - 为一个元素绑定一个事件处理程序
- children() - 获得匹配元素集合中每个元素的子元素，选择器选择性筛选
- clone()-创建一个匹配的元素集合的深度拷贝副本
- contents()-获得匹配元素集合中每个元素的子元素，包括文字和注释节点
- css() - 获取匹配元素集合中的第一个元素的样式属性的值
- data()-在匹配元素上存储任意相关数据
- detach()-从DOM中去掉所有匹配的元素
- empty()-从DOM中移除集合中匹配元素的所有子节点
- eq()-减少匹配元素的集合为指定的索引的哪一个元素
- find() - 通过一个选择器，jQuery对象，或元素过滤，得到当前匹配的元素集合中每个元素的后代
- hasClass()-确定任何一个匹配元素是否有被分配给定的（样式）类
- html()-获取集合中第一个匹配元素的HTML内容
- next() - 取得匹配的元素集合中每一个元素紧邻的后面同辈元素的元素集合。如果提供一个选择器，那么只有紧跟着的兄弟元素满足选择器时，才会返回此元素
- on() - 在选定的元素上绑定一个或多个事件处理函数
- off() - 移除一个事件处理函数
- one() - 为元素的事件添加处理函数。处理函数在每个元素上每种事件类型最多执行一次
- parent() - 取得匹配元素集合中，每个元素的父元素，可以提供一个可选的选择器
- prepend()-将参数内容插入到每个匹配元素的前面（元素内部）
- prop()-获取匹配的元素集中第一个元素的属性（property）值
- ready()-当DOM准备就绪时，指定一个函数来执行
- remove()-将匹配元素集合从DOM中删除。（同时移除元素上的事件及 jQuery 数据。）
- removeAttr()-为匹配的元素集合中的每个元素中移除一个属性（attribute）
- removeClass()-移除集合中每个匹配元素上一个，多个或全部样式
- removeData()-在元素上移除绑定的数据
- replaceWith()-用提供的内容替换集合中所有匹配的元素并且返回被删除元素的集合
- text()-得到匹配元素集合中每个元素的合并文本，包括他们的后代
- toggleClass()-在匹配的元素集合中的每个元素上添加或删除一个或多个样式类,取决于这个样式类是否存在或值切换属性。即：如果存在（不存在）就删除（添加）一个类
- triggerHandler() -为一个事件执行附加到元素的所有处理程序
- unbind() - 从元素上删除一个以前附加事件处理程序
- val()-获取匹配的元素集合中第一个元素的当前值
- wrap()-在每个匹配的元素外层包上一个html元素

共用的数据模型最好放到link函数里面定义，不共用的最好放到控制器里面

**attr**

获取该组件父节点的属性值，注意replace的取值，如果要拿组件replace的属性值最好把replace设置为`replace:false`
因为要获取自定义组件标签上的属性值，这样才有意义

## scope
1. true:除了第一次绑定的时候，父能影响子，子不能影响父
2. false:父子之间相互影响
3. {}:父子互不影响，就是独立作用域
false和{}是比较常用，默认scope就是false

## 封装swiper的组件
[下载Swiper完整安装包](https://pan.baidu.com/s/1kVBLmmF)
1. 把插件的html和css部分放在，templateUrl模板里面(视图)
2. 把插件的js部分放在link函数里面(逻辑)

## filter
过滤器可以通过一个管道字符（|）和一个过滤器添加到表达式中
```javascript
{{num|过滤器的名字:参数}}
```

|filter|methods|
|-|-|
|currency|currency:"货币符号"|
|uppercase|uppercase大写|
|lowercase|lowercase小写|
|filter|接受一个对象，一般配合ng-repeat|
|orderBy|接受两个参数，第一个是要排序的键值，第二个是个布尔值|
|limitTo|可以用于分页,第一个参数就是截取的长度，第二个是截取的位置，可以用于截取字符串和数组|
|json|就是把对象转为字符串显示，一般用于调试页面数据|
|date|接受时间戳格式，处理成常用的时间格式|
|number|精确到就是小数点后几位|

## 自定义过滤器
```javascript
app.filter("过滤器名字",function("服务")){
	return function("传入需要处理的值"){
		return "返回处理完的值"
	}
}
```

## $fiter服务
这个服务可以注入到过滤器或者控制器里面
```javascript
$filter("过滤器名字")("处理的数据","过滤器的参数")
```

## $sce服务
处理html为安全字符的一个服务
```javascript
JS:
$scope.html = $sce.trustAsHtml("html结构")
HTML:
ng-bind-html = "html"
```

###服务
`$scope`是控制器独有的服务，$scope是控制器的作用域，也就是用来绑定数据模型的一个服务

## $http
`$http`

数据流动方向
```
	font-end v->c(ng-model/ng-bind/{{}})->m--$http-->back-end
	back-end--$http-->m->c((ng-model/ng-bind/{{}}))-> v
```
用下面这个
```javascript
					$http({
						url: 'get.php',
						method: 'GET', //get post jsonp,
						params: {
							input: $scope.input,
							skill: $scope.skill
						}
					}).then(function(data) {
						console.log(data)
						$scope.name = data.data
					});
```
这个是旧版本方法
```javascript
					http.post("post.php", {
						params: {
							input: $scope.input,
							skill: $scope.skill
						}
					}).success(function(data) {
						console.log(data)
					})
```

>Jsonp 跨域，它本质就是动态创建`script`标签,然后利用src这个属性值的跨域能力，实现数据请求

**注意**POST请求跟jQ是不一样的，jQ是返回字符串，ng返回对象，引入一个ngPost来去改写

## $interval&&$timeout
跟原生的window.setTimeout是有区别的，因为原生是无法监听$scope,所以如果用原生的方法去改变$scope，angular是监听不到的

## $location
```javascript
url = http://qiaole.sinaapp.com?#name=cccccc  
$location.absUrl();  
// http://qiaole.sinaapp.com?#name=cccccc  
$location.host();  
// qiaole.sinaapp.com  
$location.port();  
// 80  
$location.protocol();  
// http  
$location.url();  
// ?#name=cccccc
  // 获取url参数  
$location.search().name;  
// or  
$location.search()['name']; 
``` 

## $rootScope
是ng-app的作用域范围，它可以用在两个控制器之间传递数据，你可以把它看做ng的全局作用域

# 自定义服务
## service
**可以是一个构造函数，也可以返回一个对象**
服务一般就是自定义一个封装好的对象方法，然后就可以注入到`controller,directive,filter,service`
```javascript
		app.service("服务名字",function(){
			//返回的是一个对象
			return {
				
			}
		})
```
一般工作用service就够了，因为它既可以是构造函数，也可以是返回对象

## factory
**返回的是一个对象**
```javascript
app.factory("服务名字", function() {
			return {
				name: "lan",
				age: 81
			}
		})
```

## 事件广播
$broadcast:向下(子)广播事件
```javascript
	$scope.$broadcast('事件名字', '传递的值');
```

$emit:向上(父)广播事件
```javascript
	$scope.$emit('事件名字', '传递的值');
```

$on:接受广播事件
```javascript
			$scope.$on('事件名字', function(event, data) {
				//data 就是传递过来的值
			})
```