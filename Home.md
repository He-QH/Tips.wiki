### 扩展方法
1. 在一个类中为另一个类添加方法
```
public static class 扩展类名
{
    public static 返回类型 方法名(this 要扩展的类型 实例, 参数)
    {
        // 方法逻辑
    }
}
```
1. 扩展方法要定义在 static class 中
1. 方法为 static
1. 第一个参数用 this（this 出现在方法的第一个参数前，表示：“这个方法是‘挂’在哪个类型上的”。）
1. 调用前需 using 命名空间
### 循环依赖和懒加载
1. 两个类型互相依赖（循环依赖），都在构造函数中注入对方服务，就会出现双方都无法创建对象
1. 使用懒加载，Lazy<T>   不立即解析内部对象，调用时才会去创建或获取 
```
public class A
{
    private readonly IServiceProvider _serviceProvider;
    
    // 方法1：使用 Lazy<T>
    private readonly Lazy<B> _lazyB;
    
    // 方法2：手动双重检查锁定所需的字段
    private B _bInstance;
    private bool _isInitialized = false;
    private readonly object _lock = new object();

    public A(IServiceProvider serviceProvider)
    {
        _serviceProvider = serviceProvider;
        
        // 初始化 Lazy<T>
        _lazyB = new Lazy<B>(() => _serviceProvider.GetRequiredService<B>());
    }

    // 方法1：使用 Lazy<T> 的实现
    private B GetBWithLazy()
    {
        return _lazyB.Value;
    }

    // 方法2：手动双重检查锁定的实现
    private B GetBWithManualLock()
    {
        if (!_isInitialized)
        {
            lock (_lock)
            {
                if (!_isInitialized)
                {
                    _bInstance = _serviceProvider.GetRequiredService<B>();
                    _isInitialized = true;
                    
                    // 添加内存屏障，确保写入对其他线程立即可见
                    Thread.MemoryBarrier();
                }
            }
        }
        return _bInstance;
    }
}

```
### 序列化——反序列化问题点
1. 参数类如果构造函数中有对 引用类型（List）属性初始化赋值

1. 反序列化时，会调用参数类构造函数生成一个新对象newParam，并执行构造函数中对 引用类型（集合）属性初始化赋值，此时newParam中的集合属性被初始化赋值。

1. ！！！但是，反序列化会判断如果属性是否为null，如果不为null，会把序列化时的（集合）属性的值，添加给（集合）属性，就会出现（集合）属性有重复的值的现象。

1. ！！！注意，反序列化时，值类型的行为：直接替换值；集合类型的行为：往现有集合中添加元素
1. 所以涉及到序列化时，不要在无参的构造函数中对属性初始化、赋值，而是定义一个初始化的方法，在外部调用。
1. IEnumerable类型会被序列化成数组
### 多项目解决方案，项目间互相依赖
1. 编译：编译工具会首先编译被依赖的项目，（因为需要先知道被依赖的项目中有哪些类、方法等），再编译有依赖需求的项目。
1. 运行：运行主程序时，加载并调用 有依赖需求的项目的DLL时，会去搜索路径中查找 被依赖的项目的DLL。

### 公共属性在外部只读，内部可设置。
 public string Name
 {
     get;
     internal set;
 }
### Invalidate() 
1. 标记控件的某个区域为“无效”，并触发该控件的重绘（即触发 Paint 事件），系统会在适当的时候调用 OnPaint() 方法来重新绘制该区域。
```
// 使整个控件区域无效，触发 Paint 事件
this.Invalidate();

// 使指定矩形区域无效
this.Invalidate(new Rectangle(10, 10, 100, 100));

// 使指定区域无效，并决定是否立即重绘（false 表示不擦除背景）
this.Invalidate(region, false);
```
### 框架
1. 如果项目需要 广泛的兼容性 或 依赖旧系统，.NET Standard 2.0 仍然是更好的选择。而 .NET 8 更适合新项目，尤其是需要高性能、现代化特性的场景。
1. .NET 8.0：是一个具体的 .NET 实现，支持跨平台开发，并且包含了最新的语言特性和API。可以用来构建各种类型的应用程序，包括Web应用、桌面应用、移动应用、云服务等。

1. .NET Standard 2.0：不是一个具体的 .NET 实现，而是一个 API 规范。定义了一组所有实现该标准的 .NET 平台都必须支持的API。它的目的是提供一种方式，使得库可以在不同的 .NET 实现之间共享。主要用于创建库（Library），这些库可以在多个 .NET 实现中使用，如 .NET Core 和 .NET Framework。

1. .NET Framework 4.6.2是一个具体的 .NET 实现，不支持跨平台，语言特性和API也都比较旧。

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

1. this(...) 用于从一个构造函数 调用当前类的另一个构造函数。示例：
```
public UpdatableAttribute(): this(allowNull: true)
    {
    }
```
1. 类快速提取成接口快捷键Ctrl+R+I
1. 插入外部代码快捷键Ctrl+K+S
1. 自动删除空行功能：按Ctrl+H（Ctrl+F）调出替换窗口，  在搜索栏输入 ^\s*$   替换栏留空，选择正则表达式，然后全部替换。（vs2022是 ^\s*(?=\r?$)\n）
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
1. NotifyIcon控件：用于在 系统托盘（任务栏右下角）显示图标，ContextMenu 属性可以添加右键菜单。
1. winform不同项目间窗体复制：将winform窗体的三个文件.cs,Designer.cs,resx全部拷贝到新的工程中；在新的项目中添加现有文件，但是只添加.cs的文件即可，其余的两个文件则自动会被添加进工程中
1. winform透明自定义颜色：Color.FromArgb(int alpha, int red, int green, int blue)；Alpha 表示颜色的 不透明度，取值范围为 0（完全透明）到 255（完全不透明）

## 类型转化
1. public static implicit operator 是 C# 中的隐式类型转换运算符，它允许类或结构体定义如何隐式地转换为其他类型。

1. 隐式类型转换方法的方法名必须是目标类型的名称，因为这种语法是用来告诉编译器你希望如何从一种类型转换到另一种类型（即目标类型）。

1. implicit关键字：表示这是一个隐式转换，意味着编译器可以在不需明确指示的情况下自动进行这种转换。
1. operator关键字：表明这是一个操作符重载的定义。operator 关键字不仅仅用于定义数学运算符（如 +, -, *, / 等）的行为，它也可以用来定义类型之间的转换规则。
1. explicit关键字：显示装换。

## 反射
### 用名称创建类库对象
1. var assembly  = Assembly.LoadFile(@"C:\IntelligentMachine\HardWare\HwMotion.dll");//加载类库
1. dmc = Activator.CreateInstance(assembly.GetType("命名空间名.类名"));//创建实例
1. subType.IsSubclassOf(baseType):用于判断一个类型是否是另一个类型的子类，这个方法不适用于接口的判断
1. 对象/实例.GetType()：对象的实际运行时类型（即最底层的子类类型）
1. 比较两个Type时，最好使用Type.FullName，而不是直接比较if（Type1==Type2），因为哪怕相同的类型，不同的加载上下文（如 new HwMotion() 或通过 Assembly.Load() 加载），CLR 也会把它们视为完全不同的类型。

## 项目目录
### bin 目录
用来存放编译的结果。（ bin是二进制binrary的英文缩写，因为最初C编译的程序文件都是二进制文件 ）编译的结果，有 Debug 和 Release 两个版本，分别对应的文件夹为bin/Debug和bin/Release，这个文件夹是默认的输出路径。　　　　（我们可以通过：项目属性—>配置属性—>输出路径来进行修改）
1. Debug：是开发者用来测试和修正错误的版本，debug 会增加调试代码，方便调试。你在程序中设置了断点，为什么vs.net知道在那里要停下来？当你把鼠标移到某个变量上，vs.net就会显示它当时的值？—— 因为编译器在代码中添加了许多调试需要的代码，可以让vs.net得到，返回给你。这些代码当然是要占用空间和时间的。
1. Release ：为最终用户准备的，性能更好、效率更高的版本，在你的程序调试完了后，可以正确运行了。完全可以去掉这些代码，这时候就应该用 Release 模式了。Release 为正试版本，程序出错只是进行简单的错误处理，编译器会优化代码，以提高性能。
### obj 目录
用于存放编译过程中生成的中间临时文件，同样具有 debug 和 release 两个子目录。.NET编译是分模块进行的，每个模块被编译成半成品保存在obj 目录，所有模块编译完成后合成一个DLL或EXE保存到BIN目录。
### 增量编译
当你的代码发生变化时，编译器只会重新编译那些自上次编译以来被修改过的文件（或依赖于已修改文件的模块），而不是整个项目的所有源文件。