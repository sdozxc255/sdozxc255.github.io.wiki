Ch4:学习Numpy
    1.shape用于说明数组维度，dtype用于说明数据类型
    2.array函数可以将序列型对象转换成数组，嵌套序列可以转换成多维数组
    3.zeros(size)可以创建全为0的数组，ones全为1，empty全空，还可以在它们后面加_like(array)
    4.arange是range的数组版
    5.eye、identity创建单位矩阵
    6.astype可以转换数据类型，例：arr2 = arr.astype(np.float64)，如果括号内没有np.  Numpy会把python类型转换成dtype
    7.dtype = 数据类型   作为array的参数，可以转换类型
    8.数组切片是原始数组的视图，数据不会被复制，显式复制：arr[:].copy()，切片还能传入两个参数表示行和列
    9.数组的比较运算能产生布尔型数组，放进下标可用于布尔型索引，还可加上布尔型数组的范围
    10.花式索引，传入整数数组来获取特定顺序的元素，传入两个可分别代表行和列坐标(注意不是得到一个矩形区域，而是得到一些)，花式索引是复制不是视图
    11.数组的T属性是转置
    12.通用函数：sqrt\exp\add\maximum
    13.np.where(y, x, z)是x if y else z的矢量版
    14.各种数学统计方法：sum、mean、std标准差、var方差、min、max、argmin最小值索引、argmax、cumsum(an的求和，Sn)、cumprod(an的求积)
    15.sum可用于布尔型数组求和，例如：(arr > 0).sum()
    16.any(有一个True)、all(全部True)可用于生成布尔型数组
    17.arr.sort会对其进行排序，np.sort返回已排序的副本，不会对其本身排序
    18.np.unique()返回一维数组的唯一值，in1d(x,y)返回x元素是否包含在y里的布尔数组，还有并集交集等等集合运算
    19.np.save("", arr)可以将数组以二进制方式保存入np文件，np.savez("",key)可以将多个数组通过关键字方式存入文件，np.load()可以读取文件里的数组
    20.np.loadtxt("", delimiter = '')可以将文本文件里的数据用特定分隔符读取，np.savetxt相反，genfromtxt面向结构化数组和缺失数据处理
    21.x.dot(y) = np.dot(x, y)，返回矩阵的乘积，numpy.linalg里还有许多线性代数运算方法
    22.np.random.normal(size=(n，m))会得到一个n*m正态分布的数组
    23.np.abs()是绝对值