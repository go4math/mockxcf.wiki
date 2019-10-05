欢迎访问项目wiki主页!

我们项目的目标是使用django模仿搭建下厨房网站的后端(如果我们能实现一个优美的前端和小程序当然更好了).

1. 使用pycharm创建项目的时候已经自动生成了一个venv, 请确认运行时命令行首部有`(venv)`的提示.

2. 目前最新的django版本为2.2, 最好能够使用最新版本的django, 如果碰巧你没有使用最新版, 也要记下自己使用的django版本号, 推荐可以在命令行运行`pip freeze > requirements.txt`, 这样项目的版本依赖就能清楚地记录在requirements.txt文件里了. 为了完成项目我们需要阅读大量官方文档, 记住版本号也方便我们阅读正确的文档版本.

3. 假设我们的app名为**xcf**, 在运行`django-admin startproject <projectname> <projectdir>`创建项目后进入项目文件夹, 在根目录下运行`python manage.py startapp.py xcf`, 创建app. 完成之后你的项目文件夹目录大致是如下的样子:

        <projectdir>
        ├── <projectname>
        |       __init__.py
        |       settings.py
        |       urls.py
        |       wsgi.py
        ├── manage.py
        └── xcf
            ├── migrations
            |       __init__.py
            ├── __init__.py
            ├── admin.py
            ├── models.py
            ├── tests.py
            └── views.py

4. 目前我的思路是先构思我们需要什么样的数据库表(如何设计models.py), 然后再去考虑url和views.我提供一个关于models.py的思路(也是我正在尝试写的部分), 请参考[这里](https://gist.github.com/go4math/4af2ff8d81677849187f008f9b49a3a8).

5. 我自己比较建议写好一段代码的时候使用`python manage.py check`做一次语法检查然后再`runserver`来测试,这样能够尽早发现静态语法错误,虽然django可以在每次修改代码后自动重启, 但是console输出混合错误信息看起来还是要麻烦一点. 

6. 如果大家有什么希望share的点子和代码段, 也可以po在gist.github.com(只要你有github帐号)然后分享链接, gist还提供评论功能, 也可以用的上.

7. 我创建的这个repository可以用于以后大家协作提交项目代码, 也可以做一般的项目文档记录使用. 如果你对项目或是django的使用有一些疑问, 在使用搜索引擎和查阅文档后仍然无法解决, 可以使用repository的issue功能发表你的问题, 虽然不会比微信更快捷, 但是比较方便回顾问题的历史(也是另一种方式去留意自己能力的成长).

8. 如果你有什么想补充的, 欢迎留言.(希望大家能够告知github的username, 我会将大家添加到repository的collaborators里, 便于协作.)