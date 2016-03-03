Welcome to the yii- wiki!
一、YII assets的作用：
1.yii中assets的作用是方便模块化，插件化的，一般来说出于安全原因不允许通过url访问protected下面的文件 ，但是我们又希望将module单独出来，所以需要使用发布，即将一个目录下的文件复制一份到assets下面方便通过url访问
2.如果一个模块需要添加使用资源，直接从webroot中引用添加即可。
但是试图创建一个模块能够在任何地方引用，且资源独立并能够避免命名冲突 。
你如何保证你的文件名不会与一些零散的应用程序的尝试使用相同名称的文件冲突，对于js,images,css也一样。
通过CAssetManager，Yii::app()->assetManager能够自动的将私有资源publish到公共目录下webroot/assets