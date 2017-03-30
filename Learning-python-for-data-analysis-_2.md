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
    13np.where(y, x, z)是x if y else z的矢量版