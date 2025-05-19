### [CallerMemberName]属性用于自动获取调用方法的成员名称。当一个方法参数被标记为[CallerMemberName]时，编译器会自动生成代码，将调用该方法的成员（如方法名或属性名）传递给该参数。这在日志记录和调试中非常有用，因为它可以自动记录调用代码的位置，而无需手动传递方法名。
```
   protected async Task<T> InvokeMethod<T>([CallerMemberName] string methodName = "", params object[] parameters)
   {
       ActionResult<T> result = await _hardwareInstance.InvokeMethodAsync<T>(methodName, parameters);
       if (!result.IsSuccess())
       {
           string errorMessage = "Invoke hardware:" + _hardwareInstance.Name + " method:" + methodName + " error:+" + Environment.NewLine + result.GetErrorMessage(indented: true, withHttpError: true);
           LogError(errorMessage);
           return default(T);
       }

       return result.Data;
   }
```

1. 类快速提取成接口快捷键Ctrl+R+I
1. 插入外部代码快捷键Ctrl+K+S
1. ?.	：空条件运算符，如果操作的对象是 null，则整个表达式会短路返回 null
	string str = class1?.class2?.property;
	如果class1是null，则直接返回null；如果class1.class2是null，，则直接返回null

1. ??	：空合并运算符，于定义一个默认值，当左侧的操作数为 null 时，返回右侧的操作数作为替代
	string str = class1?.class2?.property ?? "Unknown";
	如果cclass1?.class2?.property 是null，则直接返回Unknown
1. !    ：用于告诉编译器“这个值此时不会为 null
1. _符号是弃源，丢弃返回值，也就无法获取异步内的异常，而且进不去异步内的断点，可以用来做一发即忘
1. type.IsAssignableFrom(Type type):  a的类型是否可以由b进行赋值，a是b的基类或者接口，a的类型和b的类型相同，这两种情况可以赋值。  反射中使用两个不同类型的类的属性进行相互赋值时用得到。
1. Enumerable.Range(int start, int count) 会返回一个 IEnumerable<int>，表示从 start 开始的 count 个连续整数
1. 之前的System.Random 类不是线程安全的，现在Random.Shared.Next是线程安全的。
1. Random.Shared.Next()：返回一个非负整数（0 到 int.MaxValue 之间的值）
1. Random.Shared.Next(min, max)：生成一个在特定范围内的随机整数
1. Random.Shared.NextDouble()：返回一个介于 0.0 和 1.0 之间的随机浮点数
1. Random.Shared.Next(array.Length)从 0 到 array.Length - 1 的范围内生成一个随机整数（包含 0，不包含 array.Length）