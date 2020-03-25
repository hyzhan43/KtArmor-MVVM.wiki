Welcome to the KtArmor-MVVM wiki!

# <a id="什么是KtArmor">什么是KtArmor ?</a>

`KtArmor` 寓意着 为Android 赋予`战斗装甲`, 方便开发者快速进行Android 开发。节约开发者开发时间。

- `架构模式`: `MVVM` + `Kotlin` + `Androidx` + `ViewModel` + `LiveData`
- `网络请求`: `Retrofit` + `Okhttp` + `Coroutine` + ~~`RxJava`~~ + ~~`DataBinding`~~  
- `代码`：简洁优雅, 易扩展
- `文档`: 有相关的KtArmor-MVVM 系列文档说明 (后续补充)
- `功能`:  
  - 基本`IActivity`、`IFragment`  
  - MVVM框架封装 `IMvmActivity`、`IMvmFragment`、`BaseViewModel`、`BaseRepository`封装  
  - 网络请求封装 `BaseOkHttpClient`、`BaseRetrofit`、`RetrofitFactory`  
  - 常用控件`PlaceHolderView(占位布局)`， `LoadingView(加载框)`  
  - 常用扩展封装 `KtWing` 框架(`SharedPreferences`、`StartActivity`、`Log`、`Toast`(不重复显示))等  
  - ....

# <a id="亮点1">亮点1——无需初始化</a>

一般而言，使用第三方框架都需要进行相关初始化操作。如下: 

```kotlin
class BaseApplication: Application(){

    override fun onCreate() {
        super.onCreate()

        // 初始化KtArmor (不再需要)
        // KtArmor.init(this, MyRetrofitConfig()) 
    }
}
```

若无需定制 `Retrofit` 相关配置的话，KtArmor-MVVM 会自动初始化，无需手动 `init`

# <a id="亮点2">亮点2——无需继承</a>

大部分的 Android 快速开发的脚手架，都是需要继承 `BaseXXXActivity`、`XXXActivity` 等 Activity 封装的基类，但是这往往不能解决`多继承`的问题，也这样大大限制了开发者自由，所以在 `KtArmor-MVVM` 框架中，采用了 `接口`的形式，无需继承 BaseXXXActivity，实现对应接口(`IActivity，IMvmActivity`) 即可，如下代码所示：

```kotlin
class LoginActivity : AppCompatActivity(), IMvmActivity {
                                            ^^ 看这里！！
    ...省略其他代码
}
```

# <a id="亮点3">亮点3——自动“注入”</a>

## @BindViewModel

```kotlin
class LoginActivity : AppCompatActivity(), IMvmActivity {
                
    @BindViewModel  // 看这里！！
    lateinit var viewModel: LoginViewModel

    //...省略其他
}
```

通过 `@BindViewModel` 注解viewModel 变量，KtArmor-MVVM 通过`反射`，自动创建 `LoginViewModel`实例， 并赋值给 viewModel 变量。直接使用即可！

## @BaseUrl

```kotlin
@BaseUrl(API.BASE_URL)  // 看这里！！
interface ApiService {
    @POST(API.LOGIN)
    suspend fun login(@Query("username") username: String,
                      @Query("password") password: String): BaseResponse<LoginRsp>
}
```

我们通常使用Retrofit 的时候，都会创建对应 `Service` 接口类， 通过在 Service 上 标识 @BaseUrl 注解，并传入 对应 baseUrl，KtArmor-MVVM 就会将 `baseUrl` “注入” 到 Retrfit 中。目前只是针对`单个` baseUrl， 后续将考虑多个 baseUrl 动态切换的相关处理。

# <a id="框架引入">框架引入</a>

## 注意！

- 由于采用了`Androidx`, 所以如果不是Androidx的话, 引入会有`兼容性`问题(会报错!). 
- 版本: minSdkVersion `19`

以下默认是`Androidx` 项目下引入

先在 build.gradle(Project:XXXX) 的 repositories 添加:

```Java
allprojects {
    repositories {
        ...
        maven { url "https://jitpack.io" }
    }
}
```

然后在 build.gradle(Module:app) 的 dependencies 添加:

```
implementation 'com.github.hyzhan43:KtArmor-MVVM:1.0.7' //最新版本, 见Github releases
```

# <a id="其他相关">其他相关</a>

### [Kotlin的魔能机甲——KtArmor（一）](https://juejin.im/post/5d319e3651882540be3a2be7)

### [Kotlin的魔能机甲——KtArmor插件篇（二）](https://juejin.im/post/5d3eb9e7f265da03a31d1072)

### [Kotlin的魔能机甲——KtArmor（三）](https://juejin.im/post/5d4a872e51882575595c40f1)

### [Kotlin的魔能机甲——KtArmor网络调用封装(四)](https://juejin.im/post/5da1a753f265da5b932e6f5b)