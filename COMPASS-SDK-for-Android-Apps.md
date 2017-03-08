# COMPASS SDK for Android

## 開発環境

 * 対象 OS  
  API レベル 16 以上
	
 * 最新の Android Studio を使用

 * 利用する Google Play Services ライブラリ

	* Base Client Library
	* Google Location and Activity Recognition (位置情報を利用する場合)
	* Google Mobile Ads (AdMob Mediation を利用する場合)

## 実装手順

### COMPASS SDK を導入する

ダウンロードしたファイルを解凍し, COMPASS SDK と COMPASS SDK が利用しているライブラリを導入する.

位置情報を利用する場合, Google Location and Activity Recognition のライブラリを導入するため, `build.gradle (Module:app)` に以下を追加する. ライブラリは最新版を利用すること.

```
	dependencies {
	 	compile project(':compasssdk')
	 	compile 'com.google.android.gms:play-services-base:10.2.0'
	 	// 位置情報を利用する場合
	 	compile 'com.google.android.gms:play-services-location:10.2.0'
	} 
```

AdMob Mediation を利用する場合, Google Mobile Ads のライブラリを導入するため, `build.gradle (Module:app)` に以下を追加する. ライブラリは最新版を利用すること.

```
	dependencies {
	 	compile project(':compasssdk')
	 	compile 'com.google.android.gms:play-services-base:10.2.0'
	 	// AdMob Mediation を利用する場合
	 	compile 'com.google.android.gms:play-services-ads:10.2.0'
	} 
```

![import COMPASSSDK](images/01-how-to-import.gif)

### SDK を使用するための設定

1. strings.xml に使用する広告枠コードを追加する

	インライン広告枠を使用する場合に以下を設定

	```xml
		<string name="inline_spot_id">発行されたインライン広告枠コード</string>
	```
	
	インターステシャル広告を使用する場合に以下を設定
	
	```xml
		<string name="interstitial_spot_id">発行されたインターステシャル広告枠コード</string>
	```

2. AndroidManifest.xml にユーザパーミッションを追加する

    ```xml
	    <uses-permission android:name="android.permission.INTERNET" />
	    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
	    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    ```

3. AndroidManifest.xml にメタデータを追加する

	インライン広告枠を使用する場合に以下を設定
	
    ```xml
	    <meta-data android:value="@string/inline_spot_id"
	    	android:name="CompassSDKInlineSpotID" />
    ```

	インターステシャル広告枠を使用する場合に以下を設定

    ```xml
	    <meta-data android:value="@string/interstitial_spot_id"
	    	android:name="CompassSDKInterstitialSpotID" />
    ```

4. 「ビルド」→「Clean Project」を選択し, クリーンビルドを行う

![Configure COMPASS SDK](images/02-how-to-set-sdk.gif)

#### インライン広告設定手順
(Android 4.2.2 以前を対象としたはアプリ一つの View に対して 10 以下の広告数にすること)
 
1. インライン広告を表示させる場所の XML レイアウトに FrameLayout を挿入して ID などを設定する

	```xml
		<FrameLayout
		    android:id="@+id/compassInlineFrame"
		    android:layout_width="wrap_content"
		    android:layout_height="wrap_content"
		    android:layout_centerHorizontal="true"
		    android:layout_marginTop="10dp" />
	```

2. インライン広告を表示させる場所の Java ファイルに以下のクラスをインポートする

	```java
		import jp.microad.compass.smartphone.sdk.android.CompassError;
		import jp.microad.compass.smartphone.sdk.android.CompassInlineFragment;
		import jp.microad.compass.smartphone.sdk.android.CompassInlineViewCallback;
	```

3. 上記にインポートされたクラスのインターフェイスを実装する

	```java
		public class 〇〇 extends 〇〇 implements CompassInlineViewCallback {
		    .   
		    .
		    .
		} 
	```

4. メンバ変数に以下の宣言を追加する 

	```java
		CompassInlineFragment compassInlineFragment;
	```

5. インライン広告の読み込みを行い広告を表示する

	COMPASS SDK に位置情報を渡さないで広告を表示する場合は, 以下の処理を追加する
		
	```java
		compassInlineFragment = CompassInlineFragment.load(activity, R.id.compassInlineFrame); 
	```
	
	COMPASS SDK に位置情報を渡して広告を表示する場合は, 以下の処理を追加する
	
	```java
		compassInlineFragment = CompassInlineFragment.load(activity, R.id.compassInlineFrame, location); 
   ```

6. onActivityResult メソッドに以下のの処理を追加する

	```java
		if (compassInlineFragment != null) {
		    compassInlineFragment.onActivityResult(requestCode, resultCode, data);
		}
	```

7. CompassInlineViewCallback のメソッドを実装する

	```java
		@Override
		public void onLoadSuccess(int i) {
		    // 広告をロードが成功した場合の処理
		    // 不要であればこのメソッドを空にしてください
		}
		
		@Override
		public void onShow(int i) {
		    // 広告をロードが成功した場合の処理
		    // 不要であればこのメソッドを空にしてください
		}
		
		@Override
		public void onLoadFailure(int i, CompassError.Code code, Throwable throwable) {
		    // 広告をロードが成功した場合の処理
		    // 不要であればこのメソッドを空にしてください
		}
	```

![use COMPASS inline](images/03-how-to-use-inline.gif)

##### インライン広告のメソッド一覧
<html>
	<table>
		<tr>
			<th>メソッド名</th>
			<th>引数</th>
			<th>引数概要</th>
			<th>戻り値</th>
			<th>概要</th>
		</tr>
		<tr>
			<td>load</td>
			<td>activity:FragmentActivity<br>layoutId:int</td>
			<td>広告表示するアクティビティ,<br>レイアウト ID</td>
			<td>CompassInlineFragment</td>
			<td>インライン広告を読み込むメソッド</td>		</tr>		<tr>			<td>load</td>			<td>activity:FragmentActivity<br>layoutId:int<br>location:Location</td>			<td>広告表示するアクティビティ,<br>レイアウト ID<br>位置情報</td>			<td>CompassInlineFragment</td>			<td>インライン広告を位置情報を設定して読み込むメソッド</td>		</tr>		<tr>			<td>redraw</td>			<td>activity:FragmentActivity<br>layoutId:int</td>			<td>広告表示するアクティビティ,<br>レイアウト ID</td>			<td>void</td>			<td>広告の再描画を行うメソッド</td>		</tr>		<tr>			<td>getRotationSecond</td>			<td>-</td>			<td>-</td>			<td>int</td>			<td>rotation の時間を取得する</td>		</tr>		<tr>			<td>setSpotId</td>			<td>layoutId:int<br>spotId:String</td>			<td>新しい spotID を設定するレイアウト ID,<br>新しく設定するインライン広告用の spotID</td>			<td>void</td>			<td>新しい spotID を設定する</td>		</tr>		<tr>			<td>clearSpotId</td>			<td>-</td>			<td>-</td>			<td>void</td>			<td>XML ファイルで設定している spotID に戻す</td>
		</tr>
	</table>
</html>


#### WebView 単体版 (ListView 対応)

* Activity の干渉を受けるため, 画面の再描画が起きると広告が消えます.
* 親要素の View 構成に影響を受けます.（表示領域など）
* 広告の再描画を行う場合は redraw メソッドを使用します. この際は IMP も再計測されます.
* ListView アプリでご利用の際は Webview 単体版にて実装をお願いします.
* ListView 内に同一広告 ID で複数表示することも可能です.

実装方法は下記通りになります

1. 対象の XML レイアウトに WebView を挿入して ID などを設定する

	```xml
		<WebView
		    android:id="@+id/webview"
		    android:layout_width="wrap_content"
		    android:layout_height="wrap_content" />
	```

2. 対象の Java ファイルに以下のクラスをインポートする
	
	```java
		import jp.microad.compass.smartphone.sdk.android.CompassWebViewCreator;
	```

3. メンバ変数に以下の宣言を追加する

	```java
		CompassWebViewCreator compassWebViewCreator = new CompassWebViewCreator();
	```

4. 表示させたいタイミングで以下の処理を呼び出す

	COMPASS SDKに 位置情報を渡さないで広告を表示する場合は, 以下の処理を追加する
	
	```java
		compassWebViewCreator.displayAds(webview, webviewPosition, context, spotId);
	```

	COMPASS SDK に位置情報を渡して広告を表示する場合は, 以下の処理を追加する

	```java
		compassWebViewCreator.displayAds(webview, webviewPosition, context, spotId, location); 
   ```
 
![use COMPASS Webview-standlone](images/04-how-to-use-webview-standalone.gif)
 
##### CompassWebViewCreator のメソッド一覧
<html>
 <table>
  <tr>
   <th>メソッド名</th>
   <th>引数</th>
   <th>引数概要</th>
   <th>戻り値</th>
   <th>概要</th>
  </tr>
  <tr>
   <td>displayAds</td>
   <td>webView:WebView<br>webViewNo:int<br>context:Context<br>spotID:String</td>
   <td>広告を表示する WebView,<br>WebView の連番,<br>コンテキスト,<br>SpotID</td>
   <td>void</td>
   <td>広告を表示するメソッド</td>
  </tr>
  <tr>   <td>displayAds</td>
   <td>webView:WebView<br>webViewNo:int<br>context:Context<br>spotID:String<br>location:Location</td>
   <td>広告を表示する WebView,<br>WebView の連番,<br>コンテキスト,<br>SpotID,<br>位置情報</td>
   <td>void</td>
   <td>位置情報を設定して広告を表示するメソッド</td>
  </tr>
 </table>
</html>


#### インターステシャル広告設定手順
インターステシャル広告を使用する場合に設定する  

1. インターステシャル広告を表示させる場所の Java ファイルに以下のクラスをインポートする

	```java
		import jp.microad.compass.smartphone.sdk.android.CompassError;
		import jp.microad.compass.smartphone.sdk.android.CompassInterstitialFragment;
		import jp.microad.compass.smartphone.sdk.android.CompassInterstitialViewCallback;
	```

2. 上記にインポートされたクラスのインターフェイスを実装する

	```java
		public class 〇〇 extends 〇〇 implements CompassInterstitialViewCallback {
		    .
		    .
		    .
		}
	```

3. メンバ変数に以下の宣言を追加する
	
	```java
		CompassInterstitialFragment compassInterstitialFragment;
	```

4. インターステシャル広告を表示させたいタイミングに, 以下の処理を追加する

	COMPASS SDK に位置情報を渡さないで広告を表示する場合は, 以下の処理を追加する
	
	```java
		compassInterstitialFragment = CompassInterstitialFragment.showAd(activity);
	```

	COMPASS SDK に位置情報を渡して広告を表示する場合は, 以下の処理を追加する
	
	```java
		compassInterstitialFragment = CompassInterstitialFragment.showAd(activity, location);

	```

5. 	onActivityResult メソッドに以下の処理を挿入する

	```java
	 	if (compassInterstitialFragment != null) { 
	 	    compassInterstitialFragment.onActivityResult(requestCode, resultCode, data);
		}
	```
6. CompassInterstitialViewCallback のメソッドを実装する

	```java
		@Override
		public void onLoadSuccess(int i) {
		    // 広告をロードが成功した場合の処理
		    // 不要であればこのメソッドを空にしてください
		}
			
		@Override
		public void onShow(int i) {
		    // 広告をロードが成功した場合の処理
		    // 不要であればこのメソッドを空にしてください
		}
			
		@Override
		public void onLoadFailure(int i, CompassError.Code code, Throwable throwable) {
		    // 広告をロードが成功した場合の処理
		    // 不要であればこのメソッドを空にしてください
		}
		
		@Override
		public void onDismiss(final int id) {
			// インターステシャル広告を閉じた場合の処理
			// 不要であればこのメソッドを空にしてください
		}
	```

![use COMPASS interstitial](images/05-how-to-use-interstitial.gif)
	
##### インターステシャル広告のクラス詳細
<html>
 <table>
  <tr>
   <th>メソッド名</th>
   <th>引数</th>
   <th>引数概要</th>
   <th>戻り値</th>
   <th>概要</th>
  </tr>
  <tr>
   <td>showAd</td>
   <td>activity:FragmentActivity<br>layoutId:int</td>
   <td>広告表示するアクティビティ,<br>レイアウト ID</td>
   <td>CompassInterstitialFragment</td>
   <td>インターステシャル広告の表示を行うメソッド</td>
  </tr>
  <tr>
   <td>showAd</td>
   <td>activity:FragmentActivity<br>layoutId:int<br>location:Location</td>
   <td>広告表示するアクティビティ,<br>レイアウト ID,<br>位置情報</td>
   <td>CompassInterstitialFragment</td>
   <td>インターステシャル広告の表示を位置情報を設定して行うメソッド</td>  </tr>
  <tr>   <td>dismiss</td>
   <td>-</td>
   <td>-</td>
   <td>void</td>
   <td>ポップアップウィンドウを閉じる</td>  </tr>
  <tr>   <td>getRotationSecond</td>   <td>-</td>   <td>-</td>   <td>int</td>   <td>rotation の時間を取得する</td>  </tr>
  <tr>   <td>setSpotId</td>   <td>spotId:String</td>   <td>新しく設定するインターステシャル広告用の spotID</td>   <td>void</td>   <td>新しい spotId を設定する</td>  </tr>
  <tr>   <td>clearSpotId</td>   <td>-</td>   <td>-</td>   <td>void</td>   <td>XML ファイルで設定している spotID に戻す</td>
  </tr>
 </table>
</html>

#### エラーメッセージ
COMPASS SDK では, 以下のエラーメッセージを出力します  

<html>
 <table>
  <tr>
   <th>タグ名</th>
   <th>メッセージ</th>
   <th>詳細</th>
  </tr>
  <tr>
   <td>MainActivity</td>
   <td>INVALID_AD_TYPE</td>
   <td>広告枠コードのタイプ不一致</td>
  </tr>
  <tr>
   <td>MainActivity</td>
   <td>ERROR_SYSTEM</td>
   <td>システムエラー</td>  </tr>
  <tr>   <td>MainActivity</td>
   <td>RESPONSE_IS_NULL</td>
   <td>レスポンスが null</td>  </tr>
  <tr>   <td>MainActivity</td>   <td>FAILURE_RTB</td>   <td>レスポンスの取得失敗</td>  </tr>
 </table>
</html>


#### 広告が表示されない場合

 * 広告読み込み時にアプリケーションが落ちた場合  
 AndroidManifest.xml のメタデータに広告枠コードが設定されているか, 確認をしてください. 
  
 * 広告を読み込んでも広告が表示されずエラーメッセージが出力しない場合  
 広告枠コードの値が正しくない可能性があります. 広告枠コードが正しいか確認してください.
 
 * 「Tag:MainActivity,Text:INVALID_AD_TYPE」が発生した場合  
 広告枠コードの種別と View の種別が一致していません, 広告枠コードが間違っていないか確認してください.  
 
 * 「Tag:MainActivity,Text:ERROR_SYSTEM」や「Tag:MainActivity,Text:RESPONSE_IS_NULL」「Tag:MainActivity,Text:FAILURE_RTB」が発生した場合  
 API からのレスポンスに問題があります. 営業担当者に問い合わせをしてください.
	
#### AdMob Mediation を使う場合
事前

* COMPASS SDK と COMPASS SDK が利用しているライブラリを導入
* AndroidManifest.xml　にユーザパーミッションを追加
* クリーンビルドを行う
* AdMob 管理画面でアプリを登録
* AdMob 導入と設定を行う (参考: [Firebase-Admob 手順](https://firebase.google.com/docs/admob/android/quick-start#integrate_firebase_and_the_mobile_ads_sdk) )
* 必要であれば, ProGuard Settings を設定 (参考: [Configure ProGuard Settings](https://firebase.google.com/docs/admob/android/mediation#configure_proguard_settings))

##### AdMob 管理画面場でカスタムイベントを作成

![Add Custom Event](images/06-customevent.png)

<html>
 <table>
  <tr>
   <th>項目</th>
   <th>値</th>
  </tr>
  <tr>
   <td>Class Name</td>
   <td> インライン広告を表示したい場合<br />
  jp.microad.compass.smartphone.sdk.android.AdMob.CompassAdMobInlineAdapter <br />
	 	 インターステシャル広告を表示したい場合<br />
jp.microad.compass.smartphone.sdk.android.AdMob.CompassAdMobInterstitialAdapter
</td>
  </tr>
  <tr>
   <td>Label</td>
   <td>AdMob のリポートに使うラベル (変更不可能)</td>
  </tr>
  <tr>   <td>Parameter</td>
   <td>COMPASS で発行された広告 ID</td>
  </tr>
 </table>
</html>

##### バナーのカスタムイベントを実装する場合

1. バナー広告を表示させる場所の XML レイアウトに AdView を挿入する

	```xml
	    <com.google.android.gms.ads.AdView
	        android:id="@+id/adView"
	        android:layout_width="wrap_content"
	        android:layout_height="wrap_content"
	        android:layout_centerHorizontal="true"
	        android:layout_alignParentBottom="true"
	        ads:adSize="BANNER"
	        ads:adUnitId="@string/banner_ad_unit_id">
	    </com.google.android.gms.ads.AdView>
	```

2. strings.xml に使用する広告枠コードを追加する

	```
	<string name="banner_ad_unit_id">AdMob で発行された広告 ID</string>
	```
	
3. バナー広告を表示させる場所の Java ファイルに以下のクラスをインポートする

	```java
		import com.google.android.gms.ads.AdRequest;
		import com.google.android.gms.ads.AdView;
	```
	
4. バナー広告の読み込みを行い広告を表示する
	
	```java
	    AdView mAdView = (AdView)findViewById(R.id.adView);
	    AdRequest request = new AdRequest.Builder().build();
	    mAdView.loadAd(request);
	```

![Use COMPASS Inline through AdMob Mediation](images/07-how-to-use-admob-banner.gif)

AdView の詳しいことは [Firebase AdView](https://firebase.google.com/docs/admob/android/mediation)

##### インタースティシャルのカスタムイベントを実装する場合

1. インタースティシャル広告を表示させる場所の Java ファイルに以下のクラスをインポートする

	```java
		import com.google.android.gms.ads.AdListener;
		import com.google.android.gms.ads.AdRequest;
		import com.google.android.gms.ads.InterstitialAd;
	```

2. strings.xml に使用する広告枠コードを追加する

	```
	<string name="interstitial_ad_unit_id">AdMob で発行された広告 ID</string>
	```
	
3. メンバ変数に以下の宣言を追加する 
	
	```java
	    private InterstitialAd interstitial;
    ```

4. インタースティシャル広告の読み込みを行う

	```java
	    @Override
	    protected void onCreate(Bundle savedInstanceState) {
	        .
	        .
	        .
		    interstitial = new InterstitialAd(this);
		    interstitial.setAdUnitId(getString(R.string.interstitial_ad_unit_id));
		    interstitial.setAdListener(new AdListener() {
		        @Override
		        public void onAdClosed() {
		            requestNewInterstitial();
		        }
		    });
		    
		    requestNewInterstitial();
		}
		    
	    private void requestNewInterstitial() {
	 	     AdRequest adRequest = new AdRequest.Builder()
	            .build();
	        interstitial.loadAd(adRequest);
	    }
	```

5. インタースティシャル広告を表示する

	```java
		interstitial.show();
	```

![Use COMPASS Interstitial through AdMob Mediation](images/08-how-to-use-admob-interstitial.gif)

InterstitialAd の詳しいことは [Firebase InterstitialAd](https://firebase.google.com/docs/admob/android/interstitial)
