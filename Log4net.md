# Lofka.Dotnet.Log4net 
项目包含两个适配器 [HttpAppender](#HttpAppender) 和[httpAysncAppender](#httpAysncAppender)
## HttpAppender
HttpAppender适配器通常用于日志产生不频繁，且日志量比较小的情况。基本上产生日志就会把日志内容推送至lofka日志服务器,基本不存在延迟的情况（应用与服务器之间网络状况比较差，暂不在考虑范围emmmmm~）。
### 配置
和log4net官方配置很相像，只是需要针对HttpAppender适配器做出额外配置。主要集中在 ==appeder== 节点上，下面是一个简单的HttpAppender配置：
```
<log4net>
  <appender name="HttpAppender" type="Lofka.Dotnet.Log4net.HttpAppender,Lofka.Dotnet.Log4net">
    <!--应用程序名称-->
    <param name="Application" value="Example/Log4net/HttpAppender"/>
    <!--日志服务地址-->
    <param name="ServerHost" value="http://lofka.example.com"/>
    <!--日志推送地址-->
    <param name="Target" value="/lofka/service/push"/>
    <!--是否启用压缩 可选项，默认false-->
    <param name="IsCompress" value="false"/>
  </appender>
  <root>
    <level value="ALL" />
    <appender-ref ref="HttpAppender" />
  </root>
</log4net>
```
无需layout配置，lofka统一管理日志存储格式。（至于个性化的显示格式，你可以根据需要参考lofka日志格式自行修改。）
### 使用方法
以下是一个简单的示例代码，主要作用是输出一句Info级别的日志，以及异常日志记录。
```
class Program
    {
        static void Main(string[] args)
        {
            var configFile = new FileInfo("log4net.config");
            var assembly = Assembly.GetAssembly(typeof(Lofka.Dotnet.Log4net.HttpAppender));//加载Lofka.Dotnet.Log4net应用程序集
            var repository = LogManager.GetRepository(assembly);
            XmlConfigurator.Configure(repository, configFile);//初始化配置
            var log = LogManager.GetLogger(MethodBase.GetCurrentMethod().DeclaringType);
            log.Info("Hello,this is Example");
            try
            {
                var val = int.Parse("abc");
            }
            catch (FormatException ex)
            {
                log.Error("Error!", ex);
            }
            Console.ReadLine();
        }
    }
```
