Chapter 3:
    1.Tap键自动完成：
          IPython 可以通过输入Tap键来对输入进行自动完成：
          搜索命名空间、自动完成对象、自动完成模块属性、路径（要用‘/’不能用‘\’）、函数关键字参数、等号等
    2.内省：
          在对象后加上‘？’可以显示对象类型、值等信息
          在函数后加上‘？’，可显示函数信息、docstring（类似注释）。加上‘？？’可显示函数源代码
    3.魔术命令：
      1.所有文件前加上%run，可当作python运行。之后IPyhotn上可访问文件中变量。
        如果希望脚本可以访问IPython命名空间中的变量，应用%run -I
      2.%paste可以承载一切文本（特别是带有空行的代码），并将其作为整体执行。%cpaste差不多，但他有用于粘贴代码的提示符号。
      3.输入%automagic可以调整魔术命令前是否需要键入%，若不需要键入时，需要魔术命令不与其他对象名字重复。
      4.忘记赋值的语句会保存在特殊变量_、__中。_ix存储了第x行的输入文本、_x则存储输出文本。
        %hist可打印全部或部分输入历史、%reset用于清除interactive命名空间，可选择是否清空输入输出缓存、%xdel清除所有特殊变量的引用
      5.%logstart可立即开始记录日志，保存工作。还有%logoff、%logon、%logstate、%logstop
    4.IPython还可以直接与操作系统进行交互。
    5.%bookmark 可用于定义一个书签保存常用目录。%cd 可以使用书签。-b可用于覆写书签、-l用于列出所有书签。
    6.%debug 在错误之后调用调试器。%pdb可以让IPython在错误后自动打开调试器。
    7.两个实用的调试函数：set_trace、debug
    8.%time\%timeit 变量名 = 语句，能测试执行时间，后者多次执行求出精确平均数
    9.%prun可以测试语句调用的各个函数时间，%run类似于cprofile，但可以在IPython里执行。在line_profiler小型库里有%lprun，可以测试语句哪些函数，通用格式为：%lprun -f func1 -f func2 statement_to_profile，一般用于微观测试，前者用于宏观测试
    10.用reload(some_lib)和dreload(some_lib)来重新加载some_lib及其所有依赖项
    11.class里可以定义_repr_(obj)，输出会更加好