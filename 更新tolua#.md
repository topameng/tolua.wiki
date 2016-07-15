1. 清除你当前工程所有自动产生的文件内容。 Lua/Clear wrap files。
2. 删除你当前工程tolua目录里面所有内容。 拷贝插件 tolua 目录到你的工程目录。
3. 比对LuaConst.cs 与 CustomSetting.cs 两个用户配置文件，看是否有新的变化，根据你当前工程配置进行更新。
4. 启动你的工程，重新生成wrap文件。 最好自动生成选"否", 进入工程后编译结束，确保没有任何编译错误，之后点击Lua/Generate all。

**注意:**<br>
**1.不要把自动产生文件放到tolua目录里, 否者第二条不适合**<br>
**2.如果4步骤LuaBinder或者DelegateFactory存在编译错误，可以简单拷贝插件的两个文件覆盖过来**