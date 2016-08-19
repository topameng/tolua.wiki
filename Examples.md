## 例子1
展示了最小的tolua#环境，以及执行一段lua代码操作代码如下：
``` csharp
        LuaState lua = new LuaState();
        lua.Start();
        string hello =
            @"                
                print('hello tolua#')                                  
            ";
        
        lua.DoString(hello, "HelloWorld.cs");
        lua.CheckTop();
        lua.Dispose();
        lua = null;
``` 
LuaState封装了对lua 主要数据结构 lua_State 指针的各种操作。<br>
一般对于客户端，推荐只创建一个LuaState对象。如果要使用多State需要在Unity中设置全局宏 MULTI_STATE<br>
* Start 需要在tolua代码加载到内存后调用。如果使用ab包加载lua文件，Start()之前ab必须准备好<br>
* DoString 执行一段lua代码，除了例子比较少用这种方式加载代码，<br>
无法避免代码重复加载，需调用程序本身保证。 第二个参数在lua代码出错情况下，用于提示出错文件名称<br>
* CheckTop 检查是否堆栈是否平衡，一般放于update中，cs中任何使用lua堆栈操作，都需要调用者自己平衡堆栈<br>
（参考LuaFunction以及LuaTable代码）, 当CheckTop时其实早已经离开了堆栈操作范围，如果出错需要调用者自行review代码。<br>
* Dispose 释放LuaState 以及其资源。<br>

> **注意:** 此例子无法发布到手机

## 例子2
展示了dofile跟require的区别, 代码如下:
``` csharp
    LuaState lua = null;

    void Start () 
    {      
        lua = new LuaState();                
        lua.Start();        
        //如果移动了ToLua目录，自己手动修复吧，只是例子就不做配置了
        string fullPath = Application.dataPath + "/ToLua/Examples/02_ScriptsFromFile";
        lua.AddSearchPath(fullPath);        
    }

    void OnGUI()
    {
        GUI.Label(new Rect(100, Screen.height / 2 - 100, 600, 400), strLog);

        if (GUI.Button(new Rect(50, 50, 120, 45), "DoFile"))
        {
            strLog = "";
            lua.DoFile("ScriptsFromFile.lua");                        
        }
        else if (GUI.Button(new Rect(50, 150, 120, 45), "Require"))
        {
            strLog = "";            
            lua.Require("ScriptsFromFile");            
        }

        lua.Collect();
        lua.CheckTop();
    }

    void OnApplicationQuit()
    {
        lua.Dispose();
        lua = null;
    }
``` 
不用于cstolua. tolua#修正了DoFile函数, 跟lua函数保持一致行为(cstolua c# DoFile之后, lua中require还会加载一次)，并加入了Require函数，无论cs和lua谁先require一个lua文件, 都能保证唯一行<br>
* AddSearchPath 增加搜索目录, 这样DoFile跟Require函数可以只用文件名, 无需写全路径<br>
* DoFile 加载一个lua文件, 注意dofile需要扩展名, 可反复执行, 后面的变量会覆盖之前的DoFile加载的变量<br>
* Require 同lua require(modname)操作, 加载指定模块并且把结果写入到 package.loaded 中, 如果该key modname存在, <br>
则直接返回结果<br>
* Collect 垃圾回收, 对于被自动gc的LuaFunction, LuaTable, 以及委托减掉的LuaFunction, 延迟删除的Object之类。<br>
等等需要延迟处理的回收, 都在这里执行回收

> **注意:** 虽然有文件加载,但此例子无法发布到手机, 如果ToLua不在/Assets目录下, 需要修改代码中的目录位置
