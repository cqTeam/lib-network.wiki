
# 使用指南
* Init in your Application 

```
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        //按照需求进行添加
        val config = NetWorkConfig.Builder(this)
            .isDebug(true)// 是否是调试，如果调试又没有添加logger则内部会自动打印Log到控制台
            .addLogger(object : LoggerProvider {
                override fun log(message: String) {
                    Log.e("-----", message)
                }
            }) // 添加打印者，如果不添加则用内部默认打印
            .addToastProvider(object : ToastProvider {
                override fun toast(str: String?) {
                    Toast.makeText(this@App, str, Toast.LENGTH_SHORT).show()
                }
            }) // 添加吐司，如果网络不通畅会吐司，不添加则不吐
            .addCacheDirectory()//添加网络缓存文件夹
            .addLoadingProvider()//添加loading弹窗，如果有需要可以在网络请求的时候会出现loading弹窗
            .addParamsProvider()//添加公共请求头或者请求体
            .addConnectTimeout()//网络请求超时时间
            .addReadTimeout()//网络请求读写超时时间
            .addWriteTimeout()//网络请求读写超时时间
            .build()
        //有三种初始化方法
        //自定义config和ip
        NetWorkManager.init(
            config,
            "http://www.***.com/" // 服务器IP
        )
        //初始化时候添加一个IP，默认不是debug，所以不会打印信息到控制台
        NetWorkManager.init(
            this,
            "http://www.***.com/" // 服务器IP
        )
        //初始化添加一个Context,使用前必须要添加一个baseApi
        NetWorkManager.init(this)
        NetWorkManager.putBaseApi("http://www.***.com/")
    }
}  
```