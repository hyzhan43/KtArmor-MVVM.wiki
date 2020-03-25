# 快速上手

我们先从一个 简单登录功能来熟悉一下 `KtArmor-MVVM` 使用流程。

## LoginActivity

```kotlin
class LoginActivity : AppCompatActivity(), IMvmActivity {

    @BindViewModel
    lateinit var viewModel: LoginViewModel

    override fun getLayoutId(): Int = R.layout.activity_login

    override fun initListener() {
        mBtnLogin.setOnClickListener {
            viewModel.login(mEtAccount.str(), mEtPassword.str())
        }
    }

    override fun dataObserver() {
        viewModel.loginData.observe(this, Observer {
            toast("登录成功")
        })
    }
}
```

- 1、新建一个 `LoginActivity` 类，并实现 `IMvmActivity` `“接口”`。  

- 2、然后使用 `@BindViewModel` 绑定一个 ViewModel，KtArmor-MVVM 会自动注入赋值。

- 3、getLayoutId()方法，返回一个 R.layout.activity_login （布局id）

- 4、initListener()方法中设置 登录按钮事件 (mBtnLogin)，通过 `viewModel` 来发起网络请求。

- 5、然后 在dataObserver（）监听回调的结果即可。

然后我们再来看看， VM 层如何实现，也就是 LoginViewModel。

## LoginViewModel

```kotlin
class LoginViewModel : BaseViewModel<LoginRepository>() {

    val loginData = MutableLiveData<LoginRsp>()

    fun login(account: String, password: String) {
        
        // 校验参数
        if (TextUtils.isEmpty(account) || TextUtils.isEmpty(password)) {
            showToast(R.string.account_or_password_empty)
            return
        }

        // DSL 方式发起 网络请求
        quickLaunch<LoginRsp> {

            onStart { showLoading() }
            
            request { repository.login(account, password) }

            onSuccess { loginData.value = it }
        }
    }
}
```

- 需创建 LoginViewModel类，继承`BaseViewModel`，并传入 `LoginRepository`，自动注入 LoginRepositoy 实例。
- `quickLaunch<XXX>` 方法是使用 `DSL` 方式发起网络请求
- `repository` login 方法真正发起网络请求
- `onSuccess()` 方法 监听回调结果，并设置给 `LoginData`

最后，我们来看看 Repository 的处理。

## LoginRepository

```kotlin
// 注意这里！
@BaseUrl(API.BASE_URL)
interface ApiService {
    @POST(API.LOGIN)
    suspend fun login(@Query("username") username: String,
                      @Query("password") password: String): BaseResponse<LoginRsp>
}

// ServiceFactory.kt
object ServiceFactory {
    // 初始化 ApiService
    val apiService by lazy { RetrofitFactory.create(ApiService::class.java) }
}

// LoginRepository.kt
class LoginRepository {
    suspend fun login(account: String, password: String): BaseResponse<LoginRsp> {
        return ServiceFactory.apiService.login(account, password)
    }
}
```

- 创建一个 ApiService，这里需要在class 类上 设置 `@BaseUrl` 注解，value 值为 baseUrl，其他按照正常 `retrofit` 使用即可。
- 然后使用 `RetrofitFactory.create()` 来创建对应 ApiService。RetrofitFactory封装了`Retrofit` 创建流程。
- 最后 在LoginRepository 中即可使用 ServiceFactory.apiService.login 来发起网络请求即可。