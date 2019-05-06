# 前言
首先要说明，本项目使用的 MVP 模式并不是标准的 MVP 模式，而是根据 Google Sample 为基础，根据实际项目中的需要进行演进后的变种，也可以叫做 VP 模式，详情请看具体分析。

# MVP 
## BaseView
和标准的 View 接口一样，以下是 BaseView ，它负责连接 View(Activity和Fragment) 和 P(网络请求、错误)。
```java
public interface BaseView {
    /**
     * 发生错误
     *
     * @param error
     */
    void onFail(NetError error);

    /**
     * 完成
     *
     * @param msg
     */
    void complete(String msg);

    /**
     * 显示
     *
     * @param msg
     */
    void showLoading(@StringRes int msg);
}
```

BaseView 这个接口在 [MvpBaseActivity]() 和 [MvpBaseFragment]() 中进行了实现。
- `onFail` 方法：当在网络请求发送错误的时候会直接回调至相应的基类，在基类中做 `NetError` 对应的处理。
- `complete` 方法：完成请求操作并关闭弹窗，如果msg不为空，则会弹出Toast。
- 另外 onFail 是在 [ApiSubscriber]() 类中进行的调用,为的就是回调各种错误。
## BasePresenter
与 BaseView 对应的是 [BasePresenter]()，以下是方法名称，具体实现请看代码。

```java
/**
 * 基类P
 */
abstract class BasePresenter<V>(val v: V) {
    protected var subscribe: Disposable? = null
    /**
     * 取消订阅
     *防止内存泄露
     * 用户取消网络请求
     */
    open fun unSubscribe() {
    }

    /**
     * 开始请求
     */
    protected fun <T> request(request: Flowable<T>?, requestType: Int = RequestType.UNDFINE,
                              result: (T?) -> Unit) {
    }

    /**
     * 开始请求，携带返回值和错误值
     */
    protected fun <T> request(request: Flowable<T>?, requestType: Int = RequestType.UNDFINE,
                              result: (T?) -> Unit, errorBack: () -> Unit) {
        ///
    }


    /**
     * 已订阅，暂留，用来做后续的优化
     */
    open fun subscribe() {
    }

    /**
     *  *  1. 线程切换
     *  *  2. Rx生命周期绑定
     * @return
     */
    protected fun <T> getCompose(): FlowableTransformer<T, T> {
        ///
    }

}
```

在 BasePresenter 中主要是对订阅和请求的封装，以减少子类代码的冗余量。

## Contract
为减少在项目中 Contract 类的数量，根据功能用途我们抽取了以下几种基础 Contract, 能够满足 70% 的使用场景。

每个方法接收一个父类必须为 `BaseParamsInfo` 的 `Params` 类，如果是 GET 相关的还会接收一个泛型 T 作为返回结果。

- PostContract
	- 专门用于提交数据的 P ，一般用于只有一个单独提交请求的页面。
	- 与之对应的是 MvpLoadingActivity 和 和 MvpBaseLoadingFragment
	- Service 返回的 Flowable 接收的泛型必须是 `CodeMsgModel`，eg：Flowable\<CodeMsgModel>
- GetContract
	- 专门用于获取数据的 P ，例如详情页面页面。
	- 与之对应的是 MvpLoadingActivity 和 和 MvpBaseLoadingFragment
	- Service 返回的 Flowable 接收的泛型必须是 `BaseDataModel`，eg：Flowable\<BaseDataModel\<T>>
	- 其中 T 是你需要的泛型
- PostAndGetContract
	- 同上
- GeneralLoadDataContract
	- 用于加载列表，封装了加载更多、下拉刷新、事件监听等
	- 与之对应的是 MvpLoadListDataBaseActivity 和 MvpLoadListDataBaseFragment
	- Service 返回的 Flowable 接收的泛型必须是 `ListDataModelImp`，eg：Flowable\<ListDataModelImp\<T>>
	- 其中 T 是你需要的泛型

以上 Contract 都做了请求网络、转变结果和处理错误，开发者不用关心具体细节，只需要在子类中实现相应的抽象方法，返回 Flowable 即可。
而且他们也有与之对应的 Activity 和Fragment，对成功和失败都进行了处理。

如下图所示，10行代码完成 POST 和 GET 两个网络请求：

![Post and get](http://qiniu.fullscreendeveloper.cn/writestore/1557046500873.png)

## GeneralLoadDataContract
这里已一个最典型的和复杂的为例子，进行详情描述，也顺便将`模板`进行讲解，模板指的是 `AndroidStudioCodeTemplate`，是为了减少手动创建 bean、presenter、activity而制作的代码模板，以降低重复工作量。

一般情况下，我们创建一个 List，我们需要经历以下步骤（我们项目中）：
- 创建 Activty 或者 Fragment 
- 创建相应的 layout
- 创建 bean
- 创建 pram
- 创建 item layout
- 创建 adapter
- 创建 presenter
- 初始化adapter，增加刷新、下拉、点击等监听和回调

以上工作加上 item 的布局和网络请求，预计耗时也在 4 个小时左右或者更久，如果用模板的话，这个时长将会降低至 40 分钟，甚至更短，下面是演示：



![代码模板](http://qiniu.fullscreendeveloper.cn/writestore/androidstudio代码模板.gif)

// 后面会录制视频

上述演示中，通过模板的方式替代了各种创建、继承的重复性操作，现在留给开发者的工作只剩下以下：
- 填充 bean 属性
- 填充 item layout 布局
- 填充 adapter 设置数据
- Presenter 返回请求 Flowable

总的来说，能用抽取的操作都进行了自动化，剩下的都是开发者必须要做的。


### GeneralLoadDataContract

GeneralLoadDataContract 是将网络请求、数据转换、空判断、加载、刷新、错误处理都进行了封装，以下是主要代码：

<details>
<summary>展开查看 GeneralLoadDataContract 代码</summary>
<pre><code>
interface GeneralLoadDataContract {
    /**
     * 通用加载数据的View层
     *
     * @param T 泛型 返回的实体数据
     */
    interface GeneralLoadDataView<out T> : BaseView {

        /**
         * 刷新数据

         * @param datas
         */
        fun refreshSuccess(datas: List<@UnsafeVariance T>)

        /**
         * 加载更多数据

         * @param datas
         */
        fun loadMoreSuccess(datas: List<@UnsafeVariance T>)

        /**
         * 提交数据成功
         */
        fun commitDataSuccess()

        /**
         * 提交数据失败
         */
        fun commitDataFail()

        /**
         * 已经没有数据了
         */
        fun noMore()
    }

    /**
     * 通用的加载数据P层
     * @param V View 层，必须继承GeneralLoadDataView
     * @param T 数据对象
     * */
    abstract class GeneralLoadDataPresenter<V : GeneralLoadDataView<*>, T,
            out RP : BaseParamsInfo>(view: V) : BasePresenter<V>(view) {
        /**
         * 每页大小
         */
        /**
         * 获取每页大小

         * @return
         */
        protected val pageSize = 20
        /**
         * 页码
         */
        protected var mPagerIndex = 1

        /**
         * 刷新数据
         *
         * 自动判断PageSize和PageIndex
         * 可覆写getPageSize() 方法 设置页大小
         */
        open fun refreshData(params: @UnsafeVariance RP) {
            //页码
            mPagerIndex = 1
            //取消前一次请求
            unSubscribe()
            //开始请求
            request(getRequestDataObservable(params), RequestType.REFRESH_LIST) {
                //强转类型
                val list = it?.list ?: arrayListOf()
                //返回数据
                v.refreshSuccess(list)
                //计算是否有更多
                if (list.isEmpty() || mPagerIndex >= it?.maxPage ?: mPagerIndex) {
                    v.noMore()
                }
            }
        }

        /**
         *
         * 自动判断PageSize和PageIndex
         * 可覆写getPageSize() 方法 设置页大小
         */
        open fun loadMoreData(params: @UnsafeVariance RP) {
            //页码
            mPagerIndex++
            //取消前一次请求
            unSubscribe()
            //开始请求
            request(getRequestDataObservable(params), RequestType.LOAD_MORE_LIST, {
                //强转类型
                val list = it?.list ?: arrayListOf()
                //返回数据
                v.loadMoreSuccess(list)
                //计算是否有更多
                if (list.isEmpty() || mPagerIndex >= it?.maxPage ?: mPagerIndex) {
                    v.noMore()
                }
            }, {
                // 发生错误，回滚
                mPagerIndex -= 1
            })
        }

        /**
         * 提交数据
         */
        open fun <TRP : BaseParamsInfo> commitData(param: TRP) {
            //取消请求
            unSubscribe()
            //开始请求
            getCommitDataObservable(param)?.apply {
                request(this, RequestType.POST) {
                    v.complete("")
                    if (it?.code == 200) {
                        v.commitDataSuccess()
                    } else {
                        v.commitDataFail()
                    }
                }
            }
        }

        /**
         * 转换数据结构
         * @param it 必须是ListDataModel<T>的实现类
         */
        protected fun mapListData(it: Any?): ListDataModel<T> {
            if (it !is ListDataModel<*>) {
                throw RuntimeException("the it must is ListDataModel")
            }

            return object : ListDataModel<T> {
                override val maxPage: Int
                    get() = if (it?.list == null) {
                        0
                    } else {
                        it.maxPage
                    }
                override val list: List<T>
                    get() = if (null == it || null == it.list) {
                        arrayListOf()
                    } else {

                        it.list as List<T>
                    }
            }
        }

        /**
         * 请返回获取数据的Observable
         * @return
         */
        protected abstract fun getRequestDataObservable(params: @UnsafeVariance RP): Flowable<ListDataModel<T>>?

        /**
         * 提交数据的类型
         */
        protected open fun <TRP : BaseParamsInfo> getCommitDataObservable(params: TRP): Flowable<CodeMsgModel>? {
            return null
        }
    }

    /**
     * 通用的加载数据P层
     * @param V View 层，必须继承GeneralLoadDataView
     * @param T 数据对象
     * */
    abstract class GeneralFormDataPresenter<V : GeneralLoadDataView<*>, T,
            out RP : BaseParamsInfo>(view: V) : GeneralLoadDataPresenter<V, T, RP>(view) {
        /**
         * 刷新数据
         *
         */
        override fun refreshData(params: @UnsafeVariance RP) {
            //取消前一次请求
            unSubscribe()
            //开始请求
            request(getRequestFormDataObservable(params), RequestType.REFRESH_LIST) {
                if (it?.code == 200) {
                    //强转类型
                    val list = it?.data ?: arrayListOf()
                    //返回数据
                    v.refreshSuccess(list)
                    v.noMore()
                } else {
                    v.noMore()
                }
            }
        }

        /**
         *
         * 自动判断PageSize和PageIndex
         * 可覆写getPageSize() 方法 设置页大小
         */
        override fun loadMoreData(params: @UnsafeVariance RP) {
            refreshData(params)
        }


        /**
         * 请返回获取数据的Observable
         * @return
         */
        protected abstract fun getRequestFormDataObservable(params: @UnsafeVariance RP): Flowable<FormListDataModel<T>>?

        override fun getRequestDataObservable(params: @UnsafeVariance RP): Flowable<ListDataModel<T>>? {
            return null
        }
    }
}
</code></pre>
</details>

#### MvpLoadListDataBaseActivity
MvpLoadListDataBaseActivity 是对 Adapter 的初始化、下拉刷新、上拉加载、点击事件回调、状态布局的处理，相应的子类 Activity 只需要返回 Presenter 和Adapter即可

<details>
<summary>展开查看 MvpLoadListDataBaseActivity 代码</summary>
<pre><code>
abstract class MvpLoadListDataBaseActivity<out P : GeneralLoadDataContract.GeneralLoadDataPresenter<*, *, *>, T> :
        MvpLoadingActivity<P>(), GeneralLoadDataContract.GeneralLoadDataView<T>,
        BaseQuickAdapter.RequestLoadMoreListener, SwipeRefreshLayout.OnRefreshListener {
    /**数据对象*/
    protected var mDatas: MutableList<T> = ArrayList()
    protected val mAdapter: BaseQuickAdapter<T, *>? by lazy {
        getAdapter()
    }
    //参数对象
    protected val mParam: BaseParamsInfo by lazy { getParam() }

    /**列表加载更多的布局*/
    protected var mListLoadMoreView: LoadMoreView? = null


    override fun onCreate(savedInstanceState: Bundle?, persistentState: PersistableBundle?) {
        super.onCreate(savedInstanceState, persistentState)
    }

    override fun onStart() {
        super.onStart()
        if (isCreate) {
            showLoading()
            initAdapter()
            isCreate = false
            p?.refreshData(mParam)
        }
    }

    protected open fun getParam(): BaseParamsInfo {
        return EmptyParamsInfo()
    }

    /**
     * 初始化适配器
     */
    protected open fun initAdapter() {
        //适配器
        mAdapter?.apply {
            mListLoadMoreView = getLoadMoreView()
            mListLoadMoreView?.let {
                setLoadMoreView(it)
                setOnLoadMoreListener(this@MvpLoadListDataBaseActivity)
            }

            BasicAdapterHelper.initAdapter(mActivity, mAdapter,
                    getRecyclerView(), getRecyclerViewOrientation(),
                    getEmptyTip(), getListEmptyLayoutId())
            getRecyclerView()?.adapter = this
            getHeaderView()?.apply {
                addHeaderView(this)
            }
            setHeaderAndEmpty(true)
        }
        //刷新
        (getSwipeRefreshLayout() as? RefreshLayout?)?.setOnRefreshListener(this)
        //点击
        getRecyclerView()?.addOnItemTouchListener(object : OnItemChildClickListener() {
            override fun onSimpleItemChildClick(adapter: BaseQuickAdapter<*, *>, view: View, position: Int) {
                //回调
                onRecyclerViewItemChildClick(view, position, mDatas[position])
            }
        })
    }

    /**
     * 返回列表空布局ID
     */
    protected open fun getListEmptyLayoutId(): Int {
        return R.layout.layout_adatper_empty_view
    }

    /**
     * @return  类型  <p>
     *     Vertical = 1
     *     Horizontal =2
     */
    protected open fun getRecyclerViewOrientation(): Int {
        return LinearLayoutManager.VERTICAL
    }


    /**
     * 返回列表加载布局，如果返回为空，则代表没有加载更多和加载结束的布局
     * <p>
     * 如果你要重写这个方法，那么请按照 R.layout.list_view_load_more
     * 中的id进行赋值。
     * </p>
     */
    protected open fun getLoadMoreView(): LoadMoreView? {
        val loadMoreView = TdListLoadMoreView()
        // 设置相关的数据

        // 根布局
        getListLoadMoreLayoutId()?.let { loadMoreView.layoutId = it }
        // 根布局背景颜色
        getListLoadMoreLayoutBackgroundColor()?.let { loadMoreView.setBackgroundColor(it) }

        return loadMoreView
    }

    /**
     * 设置加载更多布局的背景颜色,如果你要重写不同的
     * 加载更多的背景颜色，请重写这个方法，并且返回
     * 颜色。
     */
    protected open fun getListLoadMoreLayoutBackgroundColor(): Int? {
        return null
    }

    /**
     * 返回加载更多的布局layout
     */
    protected open fun getListLoadMoreLayoutId(): Int? {
        return null
    }


    override fun onRetry() {
        p?.refreshData(mParam)
    }


    override fun handlerFail(error: NetError) {
        //判断是不是加载更多
        if (error.requestType == RequestType.LOAD_MORE_LIST) {
            //加载失败
            mAdapter?.loadMoreFail()
        } else {
            super.handlerFail(error)
            (getSwipeRefreshLayout() as? RefreshLayout?)?.isRefreshing = false
        }
    }

    override fun refreshSuccess(datas: List<T>) {
        mDatas = datas as MutableList<T>
        mAdapter?.setNewData(mDatas)
        (getSwipeRefreshLayout() as? RefreshLayout?)?.isRefreshing = false
        showContent()
    }

    /**
     * 打开和关闭底布局
     *
     * 当前数据集合小于页大小
     */
    protected fun goneLoadMoreEnd() {
        if (mDatas.size < Constant.PAGE_SIZE)
            mAdapter?.loadMoreEnd(true)
    }

    override fun loadMoreSuccess(datas: List<T>) {
        mDatas.addAll(datas)
        mAdapter?.notifyDataSetChanged()
        mAdapter?.loadMoreComplete()
    }

    protected open fun refresh() {
        p?.refreshData(mParam)
    }

    override fun noMore() {
        mAdapter?.loadMoreEnd()
    }

    override fun onLoadMoreRequested() {
        if (getMock()) {
            noMore()
        } else {
//            if (mDatas.size <= 10)
//                mAdapter?.loadMoreEnd(false)
//            else
            p?.loadMoreData(mParam)
        }
    }

    override fun commitDataSuccess() {
        //提交数据成功
    }

    override fun commitDataFail() {
        //提交数据失败
    }

    /**
     * 获取刷新布局
     * * 写View的原因是为了方便以后假如替换相关的刷新
     */
    protected abstract fun getSwipeRefreshLayout(): View?

    /**
     * 获取适配器
     */
    protected abstract fun getAdapter(): BaseQuickAdapter<T, *>?

    /**
     * 获取RecyclerView
     */
    protected abstract fun getRecyclerView(): RecyclerView?

    /**
     * 点击事件

     * *
     * @param view     点击的View
     * *
     * @param position 下标
     * *
     * @param data     点击的数据
     */
    protected abstract fun onRecyclerViewItemChildClick(view: View, position: Int, data: T)

    /**
     * 设置是否模拟
     */
    protected open fun getMock(): Boolean {
        return false
    }

    /**
     * 获取内容为空的提示

     * @return
     */
    protected open fun getEmptyTip(): String {
        return ""
    }

    /**
     * 获取头布局
     */
    protected open fun getHeaderView(): View? {
        return null
    }

    override fun onRefresh() {
        if (getMock()) {
            (getSwipeRefreshLayout() as? RefreshLayout?)?.isRefreshing = false
        } else {
            p?.refreshData(mParam)
        }
    }
}
</code></pre>
</details>

#### ExampleActivity
<details>
<summary>展开查看 ExampleActivity 代码</summary>
<pre><code>
class OverdueListActivity : AppMvpLoadListDataBaseActivity<OverdueListPresenter, OverdueListBean>() {


    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(inflateView(R.layout.activity_overdue_list))
    }


    override fun newP(): OverdueListPresenter? {
        return OverdueListPresenter(this)
    }

    override fun getSwipeRefreshLayout(): View? {
        return rl_overdue_list
    }

    override fun getAdapter(): BaseQuickAdapter<OverdueListBean, *>? {
        return OverdueListAdapter(mDatas)
    }


    override fun getRecyclerView(): RecyclerView? {
        return rv_overdue_list
    }

    override fun getParam(): BaseParamsInfo {
        return OverdueListParam()
    }

    override fun onRecyclerViewItemChildClick(view: View, position: Int, data: OverdueListBean) {

    }
}
</code></pre>
</details>

#### ExamplePresenter
<details>
<summary>展开查看 ExamplePresenter 代码</summary>
<pre><code>
class OverdueListPresenter(view: GeneralLoadDataContract.GeneralLoadDataView<OverdueListBean>)
    : LoadDataListPresenter<OverdueListBean, OverdueListParam>(view) {


    override fun getRequestDataObservable(params: OverdueListParam): Flowable<ListDataModel<OverdueListBean>>? {
        /**
         *pageSize --> 页大小
         *mPagerIndex --> 当前页码
         */
        return ApiMerchantBuild.careerService.queryContractPageListApp(
                pageNo = mPagerIndex,
                pageSize = pageSize
        ).map { mapListData(it) }
    }
}

</code></pre>
</details>

`具体代码可下载项目，运行后进行查看。`

# 模板引入

1. clone 仓库

```cmd
https://github.com/aohanyao/AndroidStudioCodeTemplate.git
```

2. 复制文件夹存放到 AS 的文件夹中
`Android Studio/plugins/android/lib/templates/activities/`

![图1](http://qiniu.fullscreendeveloper.cn/writestore/1557108648329.png)

![图2](http://qiniu.fullscreendeveloper.cn/writestore/1557108692250.png)

3. 重启 AS

4. 选择模板

![选择模板](http://qiniu.fullscreendeveloper.cn/writestore/1557108810714.png)

5. 填入相关属性

![填入属性](http://qiniu.fullscreendeveloper.cn/writestore/1557108860605.png)

6. 其它注意事项

- 标题 一定要填写中文，它对应页面顶部的标题、实体类、参数类等布局
- 参数包名填写当前项目的包名
- Module Name 可选，用于限定资源文件重复
- 命名一定要正规，不能简单，最好加上 module 的名称，以免造成资源重复