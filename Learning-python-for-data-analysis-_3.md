Ch5：学习pandas
    1.数据结构Series：带标签的一维数组，定义：例：obj = Series([1,2,3,……]，index = [a,b,c,……])，不设置index会自动产生数组下标(从0开始)
    2.可以通过Series(dic字典)创建Series，键对应若是缺失值则为NA，pd.isnull和pd.notnull函数可检测缺失数据，Series对象也有这两个方法
    3.Series对象及其索引有name属性
    4.Series索引可通过赋值的方法就地修改，例：obj.index = [……]
    5.数据结构DataFrame可看作由多个Series组成的字典(即每个Series有他自己的key(列索引)，但每个Series的第n个元素共用一个key即(行索引))
    6.DataFrame(data, columns = [……])可以将列索引重新排列，如果传入的列找不到元素，值为NA
    7.通过字典key的方式可以讲DataFrame的列获取为一个Series，例：frame["key"]或frame.key
    8.用列表或数组给DataFrame的列赋值时，长度要相等
    9.为不存在的key赋值，会产生新列，用del可以删除列，例：del frame["key"]
    10.索引返回的是视图而不是副本，会就地修改，用copy可显式复制
    11.嵌套字典传给Dataframe时，外层key会作为列索引，内层key(各个字典要共用)会作为行索引，还能对DataFrame进行转置
    12.DataFrame(data, index = [……])可以显式指定行索引
    13.DataFrame有index属性，返回Index对象即索引列表，Index不能修改
    14.Series的reindex属性可以重排索引，缺失值为NA，还可自己引入缺失值，例：obj.reindex([……]，fill_value = a)
    15.reindex(列表，method = '')，ffill或pad为前向填充值，bfill或backfill为后向填充值
    16.reindex(index = ……，(method),columns = ……，(method))可以重新赋值索引，如果仅传入一个序列，会重新索引行，reindex还有limit、level、copy参数
    17.DataFrame的ix属性可以方便的重新索引，例：frame.ix(……，……)，前为行，后为列
    18.Series.drop(key，axis)可以通过key删除一个或多个轴，DataFrame也是，返回的是副本，不输入axis则默认0