使用它，主要是配置自己的<i>config</i>文件夹里面的json文件。<br>
它的内容是一个键值对<strong>url</strong>和<strong>返回数据</strong>，url里面可以带参数 login/:user,返回数据里面也是可以带参数的，使用同样的结构 :user.<br>
{<br>
"/ana/:user": {<i>//带有参数:user</i><br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"returnCode": "0",<i>//一个固定的数据</i><br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"data": {<br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"pageNumber": ":pageNumber",<i>//带有参数:pageNumber</i><br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"list:1-12": {<i>//random里面的需要的随机字符串</i><br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"id": "[+]",<i>//random里面的需要的随机字符串:1-12表示循环生成1-12数据</i><br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"name": "[()6-10]",<i>//random里面的需要的随机字符串</i><br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"date": "[1960-2012]-[01-12]-[01-30]",<i>//random里面的需要的随机字符串</i><br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"user":":user",<i>//带有参数:user</i><br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"ip":"192.168.1.[1-255]"<i>//random里面的需要的随机字符串</i><br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
<br>
至于random方法的随机字符串<br>
//str是字符串或者是对象<br>
        //&nbsp; 字符串：表示是简单数据'Name[(a-z)][(0-9)1-3]'<br>
        //&nbsp; 对象：表示生成的是一个对象，按照传入的对象为模板<br>
        //&nbsp; 参数模板允许的字符串：所有需要生成的字符串都必须用[]包含起来,里面的内容标准模式为[(0-9){1-12}],{}是可以省略的。<br>
        //&nbsp; [(0-9)]表示0-9生成的任意长度字符串,<br>
        //&nbsp; [()2-3]表示chars生成的2-3个长度的字符串,<br>
        //&nbsp; [10-100]表示生成10-100之间的一个数字,<br>
        //&nbsp; [aaa,bbb,100-200]表示冲三个字符串中随机一个,里面的100-200会被替换成100-200之前的一个数字<br>
        //&nbsp; [1+1]表示从1开始步长1递增,数字1是可以省略的<br>
        //&nbsp; [a+hello+中文+2]表示一个+连接的数组,从第一个开始遍历
　　    //&nbsp; [自定义的替换变量]getValue里面的返回值可以自己定义