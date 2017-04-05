Ch5：学习pandas
    1.数据结构Series：带标签的一维数组，定义：例：obj = Series([1,2,3,……]，index = [a,b,c,……])，不设置index会自动产生数组下标(从0开始)
    2.可以通过Series(dic字典)创建Series，键对应若是缺失值则为NA，pd.isnull和pd.notnull函数可检测缺失数据，Series对象也有这两个方法
    3.Series对象及其索引有name属性
    4.Series索引可通过赋值的方法就地修改，例：obj.index = [……]
    5.数据结构DataFrame