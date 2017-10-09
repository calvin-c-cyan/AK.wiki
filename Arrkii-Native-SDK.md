#ArrkiiADDemo浣跨敤鏂囨。
--------------------------
## 1.澶嶅埗jar鍖呰嚦椤圭洰鐨刲ibs

	*	Arrkii_native_SDK_v1.8.1.jar
	
## 2.鍦╩anifest鍐呭姞涓婂涓嬫潈闄愬強瀹氫箟:

	<!-- Arrkii蹇呴渶鏉冮檺 -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />

 	<!-- 浣跨敤Appwall/Interstitial闇€瑕佸鍔犱互涓嬫潈闄� -->
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />

  	<!-- NGP鍔熻兘鍙€夋潈闄� 鎻愰珮鍙樼幇鑳藉姏 -->
   	<uses-permission android:name="android.permission.INSTALL_PACKAGES" />

	<!-- Arrkii缁勪欢 -->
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

   	<!-- 鎻掑睆鍙€夌粍浠�(浣跨敤SDK鐨凙ctivity) -->
    <activity android:name="com.arrkii.nativesdk.adpack.interstitial.InterstitialActivity"
        android:theme="@android:style/Theme.Translucent.NoTitleBar"
        >
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
        </intent-filter>
    </activity>
## 3.鍒濆鍖栧箍鍛�

	*	锛�1锛塖DK.init(this, "5745", "232", null);
		 //姝ら」涓哄彲閫夐」,濡傛灉闇€瑕佽浼犲叆GAID锛�
	*	锛�2锛塖DK.getInstance(this).setGAID("1234567890123");
	
## 4.骞垮憡绫诲瀷
 * IconAD
 * interstitialAD
 * AppwallAD
 * NativeAD
 * NGP(鍔熻兘锛屽苟闈炲箍鍛�)
 
## 5.寮€濮嬮泦鎴愪笉鍚岀被鍨嬬殑骞垮憡
### IconAD闆嗘垚
 - IconAD鏄竴绉嶄互鍥炬爣鏄剧ず鍦ㄥ睆骞曚笂鐨勫箍鍛婂舰寮忥紝瀹冪伒娲绘柟渚匡紝寮€鍙戣€呭彲浠ヨ瀹冩樉绀哄湪灞忓箷涓婄殑浠讳綍浣嶇疆锛岀劧鍚庣敤鎴风偣鍑籌con鍙互璺冲埌Google Play Store瀹夎椤甸潰杩涜涓嬭浇瀹夎搴旂敤銆�
  
(1)	鍒濆鍖栧箍鍛奡DK(鏈€濂藉湪搴旂敤鍚姩鏃跺垵濮嬪寲)

 	*	瑙佷笂鏂� 3.鍒濆鍖栧箍鍛�
 
(2)	棰勫姞杞藉箍鍛�(鍔犺浇瀹屽悗鐐瑰嚮骞垮憡鍙互鐩存帴璺矴P锛屾棤闇€绛夊緟)

	*	ShuffleIcon.getInstance(this).preload("5745", "232", null, new ShuffleIconListener() {
			//鍔犺浇鎴愬姛鏄皟鐢ㄦ鏂规硶
            @Override
            public void onAdReady() {
             	//鍒ゆ柇鏄惁鍔犺浇鎴愬姛
				if (ShuffleIcon.getInstance(IconActivity.this).isReady()) {
					//鑾峰緱IconAD鍥炬爣閾炬帴
					iconURL = ShuffleIcon.getInstance(IconActivity.this).getIconURL();
				}
            }

            @Override
            public void onClick() {
				
            }
			//鍔犺浇澶辫触鏄皟鐢ㄦ鏂规硶
            @Override
            public void onFail(String s) {
              	
            }
        });
	娉ㄦ剰锛氫笂闈㈢敤鍒扮殑iconURL锛岃鍦ㄤ唬鐮佷腑澹版槑锛宨conURL鏄疭tring绫诲瀷銆備唬鐮佸涓嬶細
	*	String iconURL;
(3)	鍏堜粠iconURL鑾峰彇鍥炬爣锛岀劧鍚庡湪椤甸潰鏄剧ず鍥炬爣(杩欓噷灏辨槸閫氳繃iconURL鑾峰緱鍥炬爣,鍙殢鎰忎娇鐢ㄤ换浣曞浘鐗囧姞杞藉伐鍏�,姝ゅ鎴戜娇鐢▁Utils宸ュ叿绫婚噷鐨凚itmapUtils绫�)

	*	BitmapUtils mBitmap = new BitmapUtils(IconActivity.this);
                iv_icon.setVisibility(View.VISIBLE);
                mBitmap.display(iv_icon, iconURL);
(4)	鐐瑰嚮鍥炬爣,璺矴P瀹夎椤甸潰

	*	iv_icon.setOnClickListener(new View.OnClickListener() {
                    @Override
                    public void onClick(View v) {
                        ShuffleIcon.getInstance(IconActivity.this).click();
                    }
                });

### InterstitialAD闆嗘垚
 - 鎻掑睆骞垮憡鏄鐩栧叾涓绘満搴旂敤绋嬪簭鐣岄潰鐨勫叏灞忓箍鍛娿€傞€氬父鏄剧ず鍦ㄥ簲鐢ㄧ▼搴忔祦绋嬩腑鐨勮嚜鐒惰浆鎹㈢偣涓婏紝渚嬪鍦ㄦ父鎴忚繃鍏虫垨鑰呭け璐ョ殑鏃跺€欐樉绀恒€傚綋搴旂敤绋嬪簭鏄剧ず鎻掑睆骞垮憡鏃讹紝鐢ㄦ埛鍙互閫夋嫨鐐瑰嚮骞垮憡璺宠浆鐩殑鍦版垨鍏抽棴瀹冨苟杩斿洖搴旂敤绋嬪簭銆�
 
(1)	鍒濆鍖栧箍鍛奡DK(鏈€濂藉湪搴旂敤鍚姩鏃跺垵濮嬪寲)

	*	瑙佷笂鏂� 3.鍒濆鍖栧箍鍛�
 
(2)	棰勫姞杞藉箍鍛�(鍔犺浇瀹屽悗鐐瑰嚮鍙互鐩存帴璺矴P锛屾棤闇€绛夊緟)

	*	Interstitial.getInstance(this).preload("5745", "232", null, new InterstitialListener() {
			//鍔犺浇鎴愬姛璋冪敤姝ゆ柟娉�	
            @Override
            public void onFinish() {
       			
            }
			//鍔犺浇澶辫触璋冪敤姝ゆ柟娉�
            @Override
            public void onFailed(String msg) {

            }
        });
(3)灞曠ず骞垮憡鐨勪袱绉嶆柟寮�
	
	鏂瑰紡涓€:閫氳繃Activity鐨勬柟寮忓睍绀哄箍鍛�,鍦ㄨ烦鍑哄箍鍛婇〉闈㈢偣鍑籌nstall璺冲埌GP鎴栬€匴EB瀹夎椤甸潰

	*	if (Interstitial.getInstance(InterstitialActivity.this).isReady()) {
                    Interstitial.getInstance(InterstitialActivity.this).showActivity();
                }

	鏂瑰紡浜岋細閫氳繃杩斿洖View鐨勬柟寮忓睍绀哄箍鍛�,鍦ㄨ烦鍑哄箍鍛婇〉闈㈢偣鍑籌nstall璺冲埌GP鎴栬€匴EB瀹夎椤甸潰

	*	if (Interstitial.getInstance(this).isReady()) {

                    //鑾峰緱appwall鐨� view
                    interstitialView = Interstitial.getInstance(this).show();

                    //娉ㄥ唽鍏抽棴鎸夐挳浜嬩欢鐨勭洃鍚�
                    Interstitial.getInstance(this).setInterstitialViewListener(new InterstitialViewListener() {
                        @Override
                        public void onCloseBtnClick() {
                            //鐢ㄦ埛鎸�"x"鏃�, 鍥炶皟鍒版,鍙互绉婚櫎view
                            closeInterstitial();
                        }

                        @Override
                        public void onActionBtnClick() {
                            //鐢ㄦ埛鎸�"Install"鏃�, 鍥炶皟鍒版,鍙互鎸夐渶鎿嶄綔,渚嬪绉婚櫎view, 杩欓噷sample涓嶇Щ闄iew,淇濈暀鏄剧ず
                            closeInterstitial();
                        }
                    });
                    container.setVisibility(View.VISIBLE);
                    //鎶妚iew鏄剧ず鍑烘潵
                    container.addView(interstitialView);
                }

	*	 private void closeInterstitial() {
        //Interstitiall鐨勫叧闂寜閽鐐瑰嚮,杩欓噷鍙互绉婚櫎Interstitiall
        container.removeView(interstitialView);
    }

	娉ㄦ剰锛氳鍦ㄤ唬鐮佷腑澹版槑container鍜宨nterstitialView瀵硅薄锛屼唬鐮佸涓嬶細
	*	private View interstitialView;
		private RelativeLayout container;
		container = (RelativeLayout) findViewById(R.id.container);
### AppwallAD闆嗘垚
 - AppwallAD鏄竴绉嶆帹鑽愬瀷骞垮憡锛屽姞杞戒竴鎵瑰綋涓嬫瘮杈冩祦琛岀殑搴旂敤锛屼緵鐢ㄦ埛閫夋嫨鍠滄鐨勬潵涓嬭浇瀹夎銆�
 
(1)	鍒濆鍖栧箍鍛奡DK(鏈€濂藉湪搴旂敤鍚姩鏃跺垵濮嬪寲)
 
	*	瑙佷笂鏂� 3.鍒濆鍖栧箍鍛�	
 
(2)	棰勫姞杞藉箍鍛�(鍔犺浇瀹屽悗鐐瑰嚮鍙互鐩存帴璺矴P锛屾棤闇€绛夊緟)

	*	Appwall.getInstance(this).preload("5745", "232", null, new AppwallListener() {
 			//鍔犺浇鎴愬姛璧版鏂规硶
            @Override
            public void onFinish(int i) {
             
            }
			//鍔犺浇澶辫触璧版鏂规硶
            @Override
            public void onFailed(String msg) {
               
            }
        });
(3)	閫氳繃View鐨勫舰寮忚繑鍥炲箍鍛�

	*	if(Appwall.getInstance(this).isReady()){
            //鑾峰緱appwall鐨� view
            appwallView = Appwall.getInstance(this).show();
            //娉ㄥ唽鍏抽棴鎸夐挳浜嬩欢鐨勭洃鍚�
            Appwall.getInstance(this).setAppwallViewListener(new AppwallViewListener() {
                @Override
                public void onCloseBtnClick() {
                    //鐢ㄦ埛鎸�"x"鏃�, 鍥炶皟鍒版,鍙互绉婚櫎view
                    closeAppwall();
                }
            });
            //鎶妚iew鏄剧ず鍑烘潵
            container.setVisibility(View.VISIBLE);
            container.addView(appwallView);
        }
    	
	*	 private void closeAppwall(){
        //appwall鐨勫叧闂寜閽鐐瑰嚮,杩欓噷鍙互绉婚櫎appwall
        container.setVisibility(View.VISIBLE);
        container.removeView(appwallView);
    }

	娉ㄦ剰锛氳鍦ㄤ唬鐮佷腑澹版槑container鍜宎ppwallView瀵硅薄锛屼唬鐮佸涓嬶細
	*	private View appwallView;
		private RelativeLayout container;
		container = (RelativeLayout) findViewById(R.id.container);

### NativeAD闆嗘垚

 - NativeAD鏄竴绉嶅熀浜庣粍浠剁殑骞垮憡鏍煎紡锛屽畠鍙互璁╁紑鍙戣€呰嚜鐢卞湴鍦ㄥ叾搴旂敤绋嬪簭涓畾鍒堕渶瑕佸睍绀虹殑骞垮憡鍐呭锛屽彲鑷敱缁勫悎骞垮憡鐨勫舰寮忥紝鑷敱鍙戞尌绌洪棿姣旇緝澶с€�
 
(1)	鍒濆鍖栧箍鍛奡DK(鏈€濂藉湪搴旂敤寮€鍚椂灏卞垵濮嬪寲)

	*	瑙佷笂鏂� 3.鍒濆鍖栧箍鍛�
 
(2)	鍔犺浇骞垮憡鍒嗕负涓ょ褰㈠紡

	鏂瑰紡涓€锛氶鍔犺浇骞垮憡(鍔犺浇瀹屽悗鐐瑰嚮鍙互鐩存帴璺矴P锛屾棤闇€绛夊緟)

	*	SDK.getInstance(this).preLoadAd("9780", "389", null, new AdListener() {
			
            @Override
            public void onLoadFinish(List<Campaign> list) {
	
            }
			//棰勫姞杞芥垚鍔熻蛋姝ゆ柟娉�
            @Override
            public void onPreLoadFinish(Campaign campaign) {
				//淇濆瓨棰勫姞杞界殑Campaign瀵硅薄
				camppre = campaign;
            }
			//棰勫姞杞藉け璐ヨ蛋姝ゆ柟娉�
            @Override
            public void onLoadFailed(String s) {
                
            }
        });
	娉ㄦ剰锛氳鍦ㄤ唬鐮佷腑澹版槑camppre瀵硅薄锛屼唬鐮佸涓嬶細
	*	private Campaign camppre;

	鏂瑰紡浜岋細鍔犺浇骞垮憡(闈為鍔犺浇锛屽姞杞藉畬鍚庣偣鍑婚渶瑕佺瓑5绉掑乏鍙筹紝鐒跺悗鍐嶈烦GP鎴朩EB瀹夎椤甸潰)
	
	*	SDK.getInstance(this).loadAd("5745", "232", null, 10, 0, new AdListener() {
			//鍔犺浇鎴愬姛璧版鏂规硶
            @Override
            public void onLoadFinish(List<Campaign> list) {
                //閫氳繃List<Campaign>闆嗗悎淇濆瓨Campaign瀵硅薄
                if (list != null) {
                    for (Campaign camp : list) {
                        campList.add(camp);
                    }
                }
            }

            @Override
            public void onPreLoadFinish(Campaign campaign) {

            }
			//鍔犺浇澶辫触璧版鏂规硶
            @Override
            public void onLoadFailed(String s) {

            }
        });
	娉ㄦ剰锛氳鍦ㄤ唬鐮佷腑瀹氫箟campList鍜屽０鏄巆ampload瀵硅薄锛屼唬鐮佸涓嬶細
	*	private List<Campaign> campList = new ArrayList<Campaign>();
	*	private Campaign campload;
		
(3)	鐐瑰嚮骞垮憡鍥炬爣璺宠浆鍒癎P瀹夎椤甸潰

	*	SDK.getInstance(this).clickAd(camp, true, new ClickListener() {
			//鐐瑰嚮璺宠浆鎴愬姛璧版鏂规硶
            @Override
            public void onAdClicked(Campaign campaign, String link, int type) {
                //濡傛灉涓婇潰gotoMarket鍙傛暟涓� true ,鍒欎笉鐢ㄥ鐞哻lick缁撴灉, 浠ヤ笅浠ｇ爜璇峰拷鐣�
                //濡備笂闈otoMarket鍙傛暟涓� false, 杩欓噷鑾峰緱璺宠浆缁撴灉, 鐢卞紑鍙戣€呭喅瀹氫笅涓€姝ユ搷浣�, 鍒嗕负3绉嶆儏鍐�:
                // type = SDK.CLICKED_TYPE_GOOGLE_PLAY    杩欐槸GppglePlay閾炬帴,SDK浼氳皟鐢℅ooglePlay
                // type = SDK.CLICKED_TYPE_BROWSER        杩欐槸web閾炬帴,SDK浼氱洿鎺ユ祻瑙堝櫒鎵撳紑link
                // type = SDK.CLICKED_TYPE_DOWNLOAD       杩欐槸鎸囧悜鏂囦欢鐨勪笅杞介摼鎺�,SDK涓嶄細鍋氫换浣曞鐞�,鐢卞紑鍙戣€呰€冭檻鏄惁涓嬭浇
                if (type == SDK.CLICKED_TYPE_GOOGLE_PLAY) {
                } else if (type == SDK.CLICKED_TYPE_BROWSER) {
                } else if (type == SDK.CLICKED_TYPE_DOWNLOAD) {
                }
            }
			//鐐瑰嚮澶辫触璧版鏂规硶
            @Override
            public void onAdClickFailed(Campaign campaign, String s) {
            	
            }
        });
### NGP闆嗘垚

 * NGP鏄竴绉嶅伐鍏凤紝鍜孖conAD銆両nterstitialAD銆丄ppwallAD銆丯ativeAD娣峰悎浣跨敤銆�
 
(1)	鍒濆鍖朣DK(鏈€濂藉湪搴旂敤寮€鍚椂灏卞垵濮嬪寲)

	*	瑙佷笂鏂� 3.鍒濆鍖栧箍鍛�
	
*	寮€鍚疦GP

		*	 NGP.getInstance(this).start();

(2)	灞曠ず闇€瑕佸睍绀虹殑骞垮憡绫诲瀷锛堜娇鐢ㄦ楠ゆ寜涓婃枃鐨勫箍鍛婁娇鐢ㄦ潵锛�
 