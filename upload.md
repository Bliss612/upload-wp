Upload wp

##### Pass-1

首先看题，让上传一个webshell到服务器，从pass1中选择文件如helper.php并上传，显示不允许上传，
![[Pasted image 20261125233729.png]]
按f12查看源码，提示上传.jpg.png.gif文件，可以关闭网页js，或者更改后缀骗过js。打开burp开启拦截，将后缀改为.jpg并上传，在burp可以看到该文件被抓包，在burp将后缀改回.php,放行。
![[Pasted image 20261125233805.png]]
也可通过Ctrl+shift+i直接调出开发者工具，再ctrl+shift+p弹出命令输入框，输入Javascript找到debugger，关闭js，刷新一下就可以上传。
文件上传常见漏洞：

1.      前端JS校验漏洞：网页JS提前判断后缀，如果不是图片直接拦截

2.      黑名单校验漏洞：网页设置黑名单，不让上传php，但考虑不周全，可上传PHP大写后缀

3.      只看文件名后缀：网站只看名字是不是jpg，不会打开文件看，可以把php木马写进文件，将文件名改成.jpg


##### Pass-2

按f12查看源码，
![[Pasted image 20261125234120.png]]
提到了文件类型，只有Content-Type=image/jpeg才允许上传，想到MIME，可以通过burp抓包修改Content-Type。抓包后发现有两个conten-type

最外层content-type：整个http请求包的类型，不可修改

文件分段内部content-type：单独描述上传文件的MIME类型

MIME

Image/jpeg：jpg图片

Image/png：png图片

Text/html：普通文本

Application/x-php：php脚本文件


##### Pass-3

查看源码，
![[Pasted image 20261125235218.png]]
（此处array()就是新建一个“禁止后缀名单”）

不允许上传.asp.aspx.php.jsp,可将文件上传burp抓包，将后缀改为.phtml就能执行一句话木马，再放行
一句话木马：单独一行，放在服务器上远程接收别人发来的指令，偷偷执行操作，与普通木马作用类似。
![[Pasted image 20261125235147.png]]


##### Pass-4

查看源码发现许多php后缀被拉黑，但不包含.htaccess,可以编写配置指令

![[Pasted image 20261125235347.png]]
先上传内容带解析规则的 .htaccess；
![[Pasted image 20261125235418.png]]
再用burp抓包，将后缀改成.htaccess

再上传一个别的后缀（比如 .jpg）的一句话木马；

后面访问这个 jpg 文件时，Apache 根据 .htaccess 的配置，把它当成 PHP 执行。

.htaccess 是 Apache 的目录级配置文件，可以修改当前目录下文件解析规则，

发现

Apsche：网页服务器，用来运行网站，接受浏览器，请求返回页面


##### Pass-5

打开源代码，可以看到有删除末尾的点和首位去空
![[Pasted image 20261125235521.png]]
此时可以再文件名.php后面加. .，这样在文件上传时会删除最后一个点和空格，以在后缀后面加点绕过。

##### Pass-6

先看源码，发现此时.htaccess和.ini被加入黑名单，没有看到strtolower，说明可以通过更改后缀字母大小来绕过，将.php改成.Php
![[Pasted image 20261125235538.png]]
Strtolower：PHP函数，把英文字母全部转为小写字母

##### Pass-7

首先看源代码，
![[Pasted image 20261125235602.png]]
有删除文件名末尾的点，转为小写，去字符串的功能，没有删除首尾空格的，那么可以先编辑名为shell.php的一句话木马的文件，上传时用burp抓包，在first name里往后缀后面加空格和点。改完后继续放行，就可以看到成功上传。

1.trim()

去除 开头 + 结尾 的空白（默认：空格、\n 换行、\r 回车、\0 空字节）

也可以传第二个参数，指定要删掉的字符

2.ltrim() —— left trim

只去除字符串**左侧（开头）**的指定字符，右侧保留

3.rtrim() —— right trim

只去除字符串**右侧（末尾）**的指定字符

deldot 是 Upload-Labs 自定义函数：循环删掉文件名末尾连续的英文点。

例：shell.php... → 处理后变成 shell.php。

strrchr 是 PHP 内置函数：找到字符串里最后一个 .，把这个点以及它后面全部内容截取出来，赋值给 $file_ext，也就是拿到文件后缀。

例：shell.php → 得到 .php。

##### Pass-8

首先看源代码，
![[Pasted image 20261125235636.png]]
可以看到有转化为小写，首尾去空等功能，那么可以先上传shell.php文件，用burp抓包后，在first name里往后缀后面加空格和点，再放行，此时该图片就上传成功了。

##### Pass-9

首先看源代码，
![[Pasted image 20261125235646.png]]
发现这次删除末尾点，转为小写和首位去空都有，但是没有去除字符串，这时就可以上传shell.php后，用burp抓包，在first name加：：$DATA这个后缀，再放行就可以成功上传了。

str_ireplace(查找内容, 替换成什么, 目标字符串)

str_ireplace 是不区分大小写的替换函数，作用：在第三个参数里，找到第一个参数的子串，把它换成第二个参数。

第一个参数：你想要删掉/替换掉的文本

第二个参数：替换后的内容，写空字符串 '' 就等于“删掉它”

第三个参数：被处理的变量（这里就是后缀 $file_ext）

源代码里

$file_ext = str_ireplace('::$DATA', '', $file_ext);

意思：不区分大小写，把后缀里出现的 ::$DATA 删掉，专门用来防御 NTFS 备用数据流绕过。

##### Pass-10

先看源代码，
![[Pasted image 20261125235708.png]]
发现这四个都有，要先明白这是按什么顺序怎么运行的

完整运行顺序：

isset($_POST['submit'])：判断是否点了上传提交；file_exists(UPLOAD_PATH) 检查上传目录是否存在，不存在直接提示。

$deny_ext：黑名单数组，里面放禁止的后缀（.php、.php5、.html 等）。

$file_name = trim($_FILES['upload_file']['name'])：拿到上传文件名，去掉首尾空白。

$file_name = deldot($file_name)：靶场自定义函数，删掉末尾连续的点（不是 PHP 原生函数）。

$file_ext = strrchr($file_name, '.')：从最后一个 . 截取，拿到后缀部分，包含那个点。

strtolower($file_ext)：全部转小写，防大小写绕过。

str_ireplace('::$DATA', '', $file_ext)：不区分大小写，把 ::$DATA 删掉，专门防御 Windows NTFS 备用数据流绕过。

trim($file_ext)：后缀再去首尾空白。

if (!in_array($file_ext, $deny_ext))：判断处理后的后缀不在黑名单里，才允许移动文件。

move_uploaded_file：把 PHP 临时目录里的上传文件，移动到上传目录；保存时用的是 $file_name（前面处理过的文件名，不是处理后的 $file_ext），这就是这一关漏洞关键点。

因此可以在上传文件再用burp抓包后在后缀后加点，空格，点及：：$DATA这些，再放行就发现上传成功了。

##### Pass-11

先看源代码‘
![[Pasted image 20261125235729.png]]
发现它与前面不太一样，

str_ireplace 是全部匹配到的都替换，不是只替换一处

eg：shell.phpphp：里面两处 php 都会被清空 → shell.

那就可以换个思路，要是将后缀改为.pphphp，则删除中间的php后，留下来的还可以组成.php

直接就可以上传成功了。

##### pass-12

先看源码，
![[Pasted image 20261126200024.png]]
可以看到$img_path=$_GET[  ]
特点：save_path 在URL里（GET）
构造：URL后面拼接
?save_path=../upload/shell.php%00
原理：GET会自动URL解码，%00 → 0x00空字节
move_uploaded_file 读到0x00直接截断，文件保存为 shell.php
因此上传名为shell.jpg的一句话木马文件，用burp抓包后，在save_path里将后缀改为shell.php%00。


##### pass_13
还是首先看源代码，
![[Pasted image 20261126214055.png]]
能够看到是$img_path=$_POST['save_path']
特点：save_path 在POST请求体里，不是URL
注意：POST不会自动解码%00！直接写%00无效
步骤：
Burp抓包，找到save_path参数
值填写：../upload/shell.php
![[Pasted image 20261126215802.png]]
在后面敲三个空格（hex：20）
切换Hex视图，把20修改成00
![[Pasted image 20261126215829.png]]
最后放行。
打一个或两个空格上传失败，而三个却成功的原因：
同样是插入0x00，00后面紧跟换行符0d0a很容易触发表单解析异常；00后面跟着普通数字字符就不会干扰表单解析，参数能正常传递进函数。

##### pass-14
图片马 = 一张正常图片 + 藏在图片末尾的PHP一句话木马
文件后缀是 .jpg / .png，Windows点开能正常看图片；但是里面藏了PHP代码，专门用来绕过“只允许上传图片”的校验
首先看源代码，
getReailFileType()
手动读取文件前 2 字节，判断它属于 jpg /png/gif 中的哪一种，**返回文件类型字符串**
![[Pasted image 20261129150020.png]]
fread($file,2)  ,
只读取文件前2个字节，把前两字节拼成十进制**魔数**，拿这两个字节和jpg的魔数对比：
如果相同，程序就认定：这是jpg图片 

那就可以让前面是.jpg后面跟PHP。

魔数（Magic Number）
简单说：文件最开头的几个固定字节，用来标记这个文件是什么类型。

先制作图片马：将普通图片与木马放在同一个文件夹里，将上面路径输入cmd，为了直接在这个文件夹位置打开cmd窗口，输入copy a.jpg /b + shell.txt shell.jpg

copy：Windows cmd 的复制合并命令
a.jpg /b
a.jpg：原图文件，放在前面
/b = binary 二进制模式
作用：按二进制处理图片，不破坏图片原始字节
+ shell.php：把 shell.php 的内容，拼接在 a.jpg 的后面
shell.jpg：合并之后输出的新文件名字

![[Pasted image 20261129151120.png]]
原因是只读取文件最开头2个字节判断文件类型。
最后点开文件夹可以看到有个新的shell.jpg
![[Pasted image 20261129151040.png]]
.jpg这个上传就成功了。
同理.png .gif是一样。


##### pass-15
与14关类似，但是需要函数要能真正识别出合法图片结构

首先看源代码，
isImage()
调用 PHP 内置函数识别文件是不是合法图片，**是白名单内的图片就返回对应扩展名**
![[Pasted image 20261129161830.png]]

先制作图片马：将普通图片与木马放在同一个文件夹里，将上面路径输入cmd，输入copy a.jpg /b + shell.txt shell.jpg。

接着选择新生成的文件并上传，就成功了。

注：必须用真实图片打底，保证 `getimagesize()` 能读出宽、高、类型

不过通过用真实图片+php，14，15关都可以上传成功。


##### pass-16

还是看源代码,

![[Pasted image 20261129165126.png]]

可以看到注释及第二行$image_type = exif_imagetype($filename)
这关依赖 PHP 的 **exif 扩展**，必须在 `php.ini` 里开启 `extension=php_exif.dll`，否则 `exif_imagetype()` 函数无法使用

那么如何开启呢？
在 `php.ini` 配置文件里找到这一行：

;extension=php_exif.dll

![[Pasted image 20261129170458.png]]

去掉前面的分号 `;`（注释符）变成：

extension=php_exif.dll

保存后**重启 Web 服务**（Apache/Nginx + PHP），再用 `phpinfo()` 查看是否有 exif 相关段落，确认扩展已加载。

接着就可以再将图片马上传。


##### pass-17

还是先看源代码，

![[Pasted image 20261129171235.png]]

```
if(($fileext == "jpg") && ($filetype=="image/jpeg")){
```
这一句意思是1. 扩展名必须是 `jpg`；
2. 浏览器传来的 MIME 必须是 `image/jpeg`

二次渲染：
```
上传文件 → 查后缀/MIME → 解码成图像资源 → 重新编码输出新图 → 删掉原图
```


















