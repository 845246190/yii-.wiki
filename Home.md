Welcome to the yii- wiki!
一、YII assets的作用：
1.yii中assets的作用是方便模块化，插件化的，一般来说出于安全原因不允许通过url访问protected下面的文件 ，但是我们又希望将module单独出来，所以需要使用发布，即将一个目录下的文件复制一份到assets下面方便通过url访问
2.如果一个模块需要添加使用资源，直接从webroot中引用添加即可。
但是试图创建一个模块能够在任何地方引用，且资源独立并能够避免命名冲突 。
你如何保证你的文件名不会与一些零散的应用程序的尝试使用相同名称的文件冲突，对于js,images,css也一样。
通过CAssetManager，Yii::app()->assetManager能够自动的将私有资源publish到公共目录下webroot/assets
===
protected->components->Controller.php(setFlash)
===

见过的所有的MVC(Rails, TP, CakePHP)中， Flash这个东西都是放于SESSION中的， Yii也不例外。Yii里面的Flash由CWebUser管理, 也就是当前用户的唯一标示管理对象Yii::app()->user

设置消息方式：
//Yii::app()->user->setFlash($key,$value,$defaultValue=null)
# 成功信息提示
Yii::app()->user->setFlash('success', "Thinks saved success!");
# 错误信息提示
Yii::app()->user->setFlash('error', "here has an Error, Please check that!");
# 一般消息信息提示
Yii::app()->user->setFlash('notice', "messge here");

上面的$key所有的都是可以自定义的. Yii只是把上面的信息按照一定的规则放于用户的SESSION信息中。

前台页面显示时候可以通过getFlash($key,$defaultValue=null,$delete=true)来获取指定的$key来获取相应的信息。
# 获取成功提示信息
Yii::app()->user->getFlash('success');

我们可以通过简单的统一格式来显示这些信息：
foreach(Yii::app()->user->getFlashes() as $key => $message) {
echo '<div class="flash-' . $key . '">' . $message . "</div>\n";
}

默认调用getFlashe这些方法后会自动删除SESSION值的。 在一个请求中， 请求页面设置的flash， 可以在它当前页面显示， 也可以用于下一个页面显示（比如用户注册成功后，需要302跳转到一个新页面中， 新页面来显示这个注册成功的消息。 这个是可行的），但是除此之外的请求中是不能显示的。 是因为Yii CWebUser会自动检查flash. 所以检查机制会自动删除这些过期的消息

如需要也可以把flash设置为只有执行了getFlashe方法才允许删除flash消息。只需要在配置文件里面设置用户组件属性autoUpdateFlash为FALSE即可
array (
'components'=>array(
'user' => array(
'autoUpdateFlash' => FALSE //设置为false
),
...
),
...
)

******die()****** 函数输出一条消息，并退出当前脚本。
该函数是 exit() 函数的别名。


****headers_sent()**** 函数检查 HTTP 标头是否已被发送以及在哪里被发送。
如果报头已发送，则返回 true，否则返回 false。



php中的****ini_set****函数是php自带的用来修改设置php.ini配置文件的函数,用这个函数很方便,不用去手动修改php.ini文件,有时候我们也没有权限去修改php.ini文件,这时就用这个函数。
语法：ini_set("选项","值");该函数用时最好放到php的脚本最头部
比如：ini_set("max_execution_time", "180");//设置php的脚本超时时间为180秒
具体php选项可参考phpinfo文件的 Configuration PHP Core 部分
****ini_get****正好和ini_set相反,用来取php.ini文件里的环境变量的值.
语法：string ini_get (string varname );返回选项的值，如果选项的值为布尔型则返回为0或1
比如：echo ini_get('max_execution_time');//输出 30
如果想获取整个php.ini里的变量值,我们可以用ini_get的加强函数 ini_get_all()它以数组的形式返回整个php的环境变量

php.ini，是web服务器php环境的核心的配置文件
http://www.webkaka.com/tutorial/php/2015/021150/  zlib.output_compression比ob_gzhandler效率高


$_SERVER是预定义服务器变量的一种，所有$_SERVER开头的都是预定义服务变量

strtolower() 函数把字符串转换为小写。
lcfirst() - 把字符串中的首字符转换为小写
strtoupper() - 把字符串转换为大写
ucfirst() - 把字符串中的首字符转换为大写
ucwords() - 把字符串中每个单词的首字符转换为大写
ob_clean — 清空（擦掉）输出缓冲区
ob_flush() - 冲刷出（送出）输出缓冲区中的内容
ob_end_flush() - 冲刷出（送出）输出缓冲区内容并关闭缓冲
ob_end_clean() - 清空（擦除）缓冲区并关闭输出缓冲

readfile() 函数输出一个文件。
该函数读入一个文件并写入到输出缓冲。
若成功，则返回从文件中读入的字节数。若失败，则返回 false。您可以通过 @readfile() 形式调用该函数，来隐藏错误信息。


main.php文件为主配置文件，其功能及配置内容：http://www.yiibai.com/baike/10132/

