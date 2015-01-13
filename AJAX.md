Asynchronous JavaScript and XML.
用JS去调用JSP,ASP等脚本文件以及XML文件等.
可以等响应完成再执行js函数.
* if (xmlhttp.readyState==4 && xmlhttp.status==200) //不知为何总是为false?

* if (window.XMLHttpRequest)                        //声明xmlhttp
*   {// code for IE7+, Firefox, Chrome, Opera, Safari
*   xmlhttp=new XMLHttpRequest();
*   }
* else
*   {// code for IE6, IE5
*   xmlhttp=new ActiveXObject("Microsoft.XMLHTTP");
*   }

* book=xmlhttp.responseXML.documentElement.getElementsByTagName("book"); //访问xml，标签为book的所有节点.
* title= book[i].getElementsByTagName("title");   //第几个book节点中的title标签元素
* txt=txt+title[j].childNodes[0].nodeValue;       //title标签的节点值