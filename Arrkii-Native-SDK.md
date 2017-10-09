# ArrkiiADDemo使用文档

------

## 1.复制jar包至项目的libs

```
*   Arrkii_native_SDK_v1.8.1.jar

```

## 2.在manifest内加上如下权限及定义:

```
<!-- Arrkii必需权限 -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />

<!-- 使用Appwall/Interstitial需要增加以下权限 -->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />

<!-- NGP功能可选权限 提高变现能力 -->
<uses-permission android:name="android.permission.INSTALL_PACKAGES" />

<!-- Arrkii组件 -->
<receiver
    android:name="com.arrkii.nativesdk.core.Receiver"
    android:enabled="true"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.PACKAGE_ADDED"/>
        <action android:name="android.intent.action.PACKAGE_REMOVED" />
        <data android:scheme="package"/>
    </intent-filter>
</receiver>

<!-- 插屏可选组件(使用SDK的Activity) -->
<activity android:name="com.arrkii.nativesdk.adpack.interstitial.InterstitialActivity"
    android:theme="@android:style/Theme.Translucent.NoTitleBar"
    >
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
    </intent-filter>
</activity>

```

## 3.初始化广告

```
*   （1）SDK.init(this, "5745", "232", null);
     //此项为可选项,如果需要请传入GAID；
*   （2）SDK.getInstance(this).setGAID("1234567890123");

```

## 4.广告类型

- IconAD
- interstitialAD
- AppwallAD
- NativeAD
- NGP(功能，并非广告)

## 5.开始集成不同类型的广告

### IconAD集成

- IconAD是一种以图标显示在屏幕上的广告形式，它灵活方便，开发者可以让它显示在屏幕上的任何位置，然后用户点击Icon可以跳到Google Play Store安装页面进行下载安装应用。

(1) 初始化广告SDK(最好在应用启动时初始化)

```
*   见上文 3.初始化广告

```

(2) 预加载广告(加载完后点击广告可以直接跳GP，无需等待)

```
*   ShuffleIcon.getInstance(this).preload("5745", "232", null, new ShuffleIconListener() {
        //加载成功是调用此方法
        @Override
        public void onAdReady() {
            //判断是否加载成功
            if (ShuffleIcon.getInstance(IconActivity.this).isReady()) {
                //获得IconAD图标链接
                iconURL = ShuffleIcon.getInstance(IconActivity.this).getIconURL();
            }
        }

        @Override
        public void onClick() {

        }
        //加载失败是调用此方法
        @Override
        public void onFail(String s) {

        }
    });
注意：上面用到的iconURL，请在代码中声明，iconURL是String类型。代码如下：
*   String iconURL;

```

(3) 先从iconURL获取图标，然后在页面显示图标(这里就是通过iconURL获得图标,可随意使用任何图片加载工具,此处我使用xUtils工具类里的BitmapUtils类)

```
*   BitmapUtils mBitmap = new BitmapUtils(IconActivity.this);
            iv_icon.setVisibility(View.VISIBLE);
            mBitmap.display(iv_icon, iconURL);

```

(4) 点击图标,跳GP安装页面

```
*   iv_icon.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View v) {
                    ShuffleIcon.getInstance(IconActivity.this).click();
                }
            });

```

### InterstitialAD集成

- 插屏广告是覆盖其主机应用程序界面的全屏广告。通常显示在应用程序流程中的自然转换点上，例如在游戏过关或者失败的时候显示。当应用程序显示插屏广告时，用户可以选择点击广告跳转目的地或关闭它并返回应用程序。

(1) 初始化广告SDK(最好在应用启动时初始化)

```
*   见上文 3.初始化广告

```

(2) 预加载广告(加载完后点击可以直接跳GP，无需等待)

```
*   Interstitial.getInstance(this).preload("5745", "232", null, new InterstitialListener() {
        //加载成功调用此方法 
        @Override
        public void onFinish() {

        }
        //加载失败调用此方法
        @Override
        public void onFailed(String msg) {

        }
    });

```

(3)展示广告的两种方式

```
方式一:通过Activity的方式展示广告,在跳出广告页面点击Install跳到GP或者WEB安装页面

*   if (Interstitial.getInstance(InterstitialActivity.this).isReady()) {
                Interstitial.getInstance(InterstitialActivity.this).showActivity();
            }

方式二：通过返回View的方式展示广告,在跳出广告页面点击Install跳到GP或者WEB安装页面

*   if (Interstitial.getInstance(this).isReady()) {

                //获得appwall的 view
                interstitialView = Interstitial.getInstance(this).show();

                //注册关闭按钮事件的监听
                Interstitial.getInstance(this).setInterstitialViewListener(new InterstitialViewListener() {
                    @Override
                    public void onCloseBtnClick() {
                        //用户按"x"时, 回调到此,可以移除view
                        closeInterstitial();
                    }

                    @Override
                    public void onActionBtnClick() {
                        //用户按"Install"时, 回调到此,可以按需操作,例如移除view, 这里sample不移除view,保留显示
                        closeInterstitial();
                    }
                });
                container.setVisibility(View.VISIBLE);
                //把view显示出来
                container.addView(interstitialView);
            }

*    private void closeInterstitial() {
    //Interstitiall的关闭按钮被点击,这里可以移除Interstitiall
    container.removeView(interstitialView);
}

注意：请在代码中声明container和interstitialView对象，代码如下：
*   private View interstitialView;
    private RelativeLayout container;
    container = (RelativeLayout) findViewById(R.id.container);

```

### AppwallAD集成

- AppwallAD是一种推荐型广告，加载一批当下比较流行的应用，供用户选择喜欢的来下载安装。

(1) 初始化广告SDK(最好在应用启动时初始化)

```
*   见上文 3.初始化广告

```

(2) 预加载广告(加载完后点击可以直接跳GP，无需等待)

```
*   Appwall.getInstance(this).preload("5745", "232", null, new AppwallListener() {
        //加载成功走此方法
        @Override
        public void onFinish(int i) {

        }
        //加载失败走此方法
        @Override
        public void onFailed(String msg) {

        }
    });

```

(3) 通过View的形式返回广告

```
*   if(Appwall.getInstance(this).isReady()){
        //获得appwall的 view
        appwallView = Appwall.getInstance(this).show();
        //注册关闭按钮事件的监听
        Appwall.getInstance(this).setAppwallViewListener(new AppwallViewListener() {
            @Override
            public void onCloseBtnClick() {
                //用户按"x"时, 回调到此,可以移除view
                closeAppwall();
            }
        });
        //把view显示出来
        container.setVisibility(View.VISIBLE);
        container.addView(appwallView);
    }

*    private void closeAppwall(){
    //appwall的关闭按钮被点击,这里可以移除appwall
    container.setVisibility(View.VISIBLE);
    container.removeView(appwallView);
}

注意：请在代码中声明container和appwallView对象，代码如下：
*   private View appwallView;
    private RelativeLayout container;
    container = (RelativeLayout) findViewById(R.id.container);

```

### NativeAD集成

- NativeAD是一种基于组件的广告格式，它可以让开发者自由地在其应用程序中定制需要展示的广告内容，可自由组合广告的形式，自由发挥空间比较大。

(1) 初始化广告SDK(最好在应用开启时就初始化)

```
*   见上文 3.初始化广告

```

(2) 加载广告分为两种形式

```
方式一：预加载广告(加载完后点击可以直接跳GP，无需等待)

*   SDK.getInstance(this).preLoadAd("9780", "389", null, new AdListener() {

        @Override
        public void onLoadFinish(List<Campaign> list) {

        }
        //预加载成功走此方法
        @Override
        public void onPreLoadFinish(Campaign campaign) {
            //保存预加载的Campaign对象
            camppre = campaign;
        }
        //预加载失败走此方法
        @Override
        public void onLoadFailed(String s) {

        }
    });
注意：请在代码中声明camppre对象，代码如下：
*   private Campaign camppre;

方式二：加载广告(非预加载，加载完后点击需要等5秒左右，然后再跳GP或WEB安装页面)

*   SDK.getInstance(this).loadAd("5745", "232", null, 10, 0, new AdListener() {
        //加载成功走此方法
        @Override
        public void onLoadFinish(List<Campaign> list) {
            //通过List<Campaign>集合保存Campaign对象
            if (list != null) {
                for (Campaign camp : list) {
                    campList.add(camp);
                }
            }
        }

        @Override
        public void onPreLoadFinish(Campaign campaign) {

        }
        //加载失败走此方法
        @Override
        public void onLoadFailed(String s) {

        }
    });
注意：请在代码中定义campList和声明campload对象，代码如下：
*   private List<Campaign> campList = new ArrayList<Campaign>();
*   private Campaign campload;

```

(3) 点击广告图标跳转到GP安装页面

```
*   SDK.getInstance(this).clickAd(camp, true, new ClickListener() {
        //点击跳转成功走此方法
        @Override
        public void onAdClicked(Campaign campaign, String link, int type) {
            //如果上面gotoMarket参数为 true ,则不用处理click结果, 以下代码请忽略
            //如上面gotoMarket参数为 false, 这里获得跳转结果, 由开发者决定下一步操作, 分为3种情况:
            // type = SDK.CLICKED_TYPE_GOOGLE_PLAY    这是GppglePlay链接,SDK会调用GooglePlay
            // type = SDK.CLICKED_TYPE_BROWSER        这是web链接,SDK会直接浏览器打开link
            // type = SDK.CLICKED_TYPE_DOWNLOAD       这是指向文件的下载链接,SDK不会做任何处理,由开发者考虑是否下载
            if (type == SDK.CLICKED_TYPE_GOOGLE_PLAY) {
            } else if (type == SDK.CLICKED_TYPE_BROWSER) {
            } else if (type == SDK.CLICKED_TYPE_DOWNLOAD) {
            }
        }
        //点击失败走此方法
        @Override
        public void onAdClickFailed(Campaign campaign, String s) {

        }
    });

```

### NGP集成

- NGP是一种工具，和IconAD、InterstitialAD、AppwallAD、NativeAD混合使用。

(1) 初始化SDK(最好在应用开启时就初始化)

```
*   见上文 3.初始化广告

```

- 开启NGP

  ```
  *    NGP.getInstance(this).start();

  ```

(2) 展示需要展示的广告类型（使用步骤按上文的广告使用来）