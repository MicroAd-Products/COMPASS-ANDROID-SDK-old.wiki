# COMPASS SDK for Android

## 開発環境

Android Studio

APIレベル15以上のアプリケーションに対応

## 実装手順

## CompassSDKのインポート 

 1. ファイル」→「New」→「New Module」を選択し、ウィザードを開く
 ![インポート手順](https://cloud.githubusercontent.com/assets/22636190/20306843/e580d09c-ab7f-11e6-97ce-77008bc80a5a.png)     
 1. Import .JAR/.AAR Package」を選択し「次へ」を押す  
 ![インポート手順](https://cloud.githubusercontent.com/assets/22636190/20306845/e58265e2-ab7f-11e6-8216-47573259ec36.png)
 1. File name」にダウンロードした「compasssdk.aar」を選択し「終了」を押す  
 ![インポート手順](https://cloud.githubusercontent.com/assets/22636190/20306844/e58179c0-ab7f-11e6-9c54-f17996626a07.png)

## SDKを使用するための設定

1. build.gradleに以下の処理を追加する
	<html>
	<pre>
	dependencies {
	 	compile project(':compasssdk')
	 	compile 'com.google.android.gms:play-services:+'
 	} 
	</pre>
	</html>
	![setting2](https://cloud.githubusercontent.com/assets/22636190/20306850/e5a14f48-ab7f-11e6-8fc2-76fa86ad3b26.png)
1. strings.xmlに使用する広告枠コードを追加する  
 	(インターステシャル広告を使用しない場合はインライン広告枠コードのみ)
 	<html>
	<pre>
	`<string name="interstitial_spot_id">
	"`<span style="color:red">発行されたインターステシャル広告枠コード</span>`"
	</string>`
	`<string name="inline_spot_id">
	"`<span style="color:red">発行されたインライン広告枠コード</span>`"
	</string>`
	</pre>
	</html>
	![setting1](https://cloud.githubusercontent.com/assets/22636190/20306849/e5a0819e-ab7f-11e6-87fd-d4c10cc1d2e9.png)
1. AndroidManifest.xmlにユーザパーミッションとメタデータを追加する
 	* ユーザパーミッション
 	<html>
	<pre>
    `<uses-permission android:name="android.permission.INTERNET" />`
    `<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />`
    `<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>`
	</pre>
	</html>
	* メタデータ(インターステシャル広告を使用しない場合はインライン広告枠コードのみ)
	<html>
	<pre>
    `<meta-data android:value="@string/interstitial_spot_id"
    	android:name="CompassSDKInterstitialSpotID" />`
    `<meta-data android:value="@string/inline_spot_id"
    	android:name="CompassSDKInlineSpotID" />`
	</pre>
	</html>
	![setting3](https://cloud.githubusercontent.com/assets/22636190/20306852/e5a4f526-ab7f-11e6-910a-bf3f3b397254.png)
1. 「ビルド」→「Clean Project」を選択し、クリーンビルドを行う
![setting4](https://cloud.githubusercontent.com/assets/22636190/20306851/e5a3289a-ab7f-11e6-8185-4b14def563ec.png)


## インライン広告設定手順
### Flagment利用版
* Activityのライフサイクルに干渉をされないため、画面の再描画が起きても広告表示に影響がありません。
* 広告の再描画を行う場合はredrawメソッドを使用します。この際はIMPも再計測されます。
* Android4.2.2以前を対象としたアプリは一つのViewに対して10以下という広告数制限があります

***

1. インライン広告を表示させる場所にFrameLayoutを挿入する
1. 1.で挿入したFrameLayoutにIDを設定する
1. メンバ変数に以下の宣言を追加する 
  	<html>
	<pre>
	CompassInlineFragment compassInlineFragment; 
	</pre>
	</html>
1. インライン広告の読み込みを行い広告を表示する
	* CompassSDKに位置情報を渡さないで広告を表示する場合は、以下の処理を追加する
	<html>
	<pre>
	compassInlineFragment = 
		CompassInlineFragment.load(this, "<span style="color:red">2.で設定したFrameLayoutのID</span>"); 
	</pre>
	</html>
    * CompassSDKに位置情報を渡して広告を表示する場合は、以下の処理を追加する
    <html>
	<pre>
	compassInlineFragment = CompassInlineFragment.
		load(activity, "<span style="color:red">2.で設定したFrameLayoutのID</span>",location); 
	</pre>
	</html>
1. onActivityResult部に以下の処理を挿入する
    <html>
	<pre>
	if (compassInlineFragment != null) {
		compassInlineFragment.onActivityResult(requestCode, resultCode, data);
	}
	</pre>
	</html>
1. インライン広告を更新したい場合、 更新を行うタイミングに以下の処理を行う
	2. 4.の処理を行い広告を再度読み込む  
		(位置情報やspotIDの変更を行わない場合は、省略可能)
	2. 以下の処理を追加し、広告の再描画を行う
	<html>
	<pre>
	if (compassInlineFragment != null) { 
		compassInlineFragment.redraw(this,"<span style="color:red">2.で設定したFrameLayoutのID</span>"); 
	}
	</pre>
	</html>
	
1. 表示する広告のspotIDを変更したい場合は、以下の処理を挿入後広告の更新を行う
  	<html>
	<pre>
	if (compassInlineFragment != null) { 
		compassInlineFragment.setSpotId("<span style="color:red">2.で設定したFrameLayoutのID</span>","<span style="color:red">新しいspotID</span>"); 
	}
	</pre>
	</html>
	
1. ローテーションを取得したい場合以下のメソッドを呼ぶ
 	<html>
	<pre>
 	compassInlineFragment.getRotationSecond()
	</pre>
	</html>
	 　	
				
### インライン広告のメソッド一覧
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
			<td>広告表示するアクティビティ<br>レイアウトID</td>
			<td>CompassInlineFragment</td>
			<td>インライン広告を読み込むメソッド</td>
		</tr>
		<tr>
			<td>load</td>
			<td>activity:FragmentActivity<br>layoutId:int<br>location:Location</td>
			<td>広告表示するアクティビティ<br>レイアウトID<br>位置情報</td>
			<td>CompassInlineFragment</td>
			<td>インライン広告を位置情報を設定して読み込むメソッド</td>
		</tr>
		<tr>
			<td>redraw</td>
			<td>activity:FragmentActivity<br>layoutId:int</td>
			<td>広告表示するアクティビティ<br>レイアウトID</td>
			<td>void</td>
			<td>広告の再描画を行うメソッド</td>
		</tr>
		<tr>
			<td>getRotationSecond</td>
			<td>-</td>
			<td>-</td>
			<td>int</td>
			<td>rotationの時間を取得する</td>
		</tr>
		<tr>
			<td>setSpotId</td>
			<td>layoutId:int<br>spotId:String</td>
			<td>新しいspotidを設定するレイアウトID<br>新しく設定するインライン広告用のspotID</td>
			<td>void</td>
			<td>新しいspotIdを設定する</td>
		</tr>
		<tr>
			<td>clearSpotId</td>
			<td>-</td>
			<td>-</td>
			<td>void</td>
			<td>xmlファイルで設定しているspotIDに戻す</td>
		</tr>
	</table>
</html>


## Webview単体版
* Activityの干渉を受けるため、画面の再描画が起きると広告が消えます。
* 親要素のView構成に影響を受けます。（表示領域など）
* 広告の再描画を行う場合はredrawメソッドを使用します。この際はIMPも再計測されます。
* ListViewアプリでご利用の際はWebview単体版にて実装をお願いします。
* ListView内に同一広告IDで複数表示することも可能です。詳しくはマニュアル下部の広告設定サンプルをご確認ください。

***
 
1. WebViewを挿入する
1. 1.で挿入したWebViewにIDを設定する
1. Adapter内でCompassWebViewCreatorを宣言する
   	<html>	　
　		<pre>CompassWebViewCreator compassWebViewCreator = new CompassWebViewCreator();</pre>
	</html>
　
1. 表示させたいタイミングで以下の処理を呼び出す
    <html>	　
　		<pre>compassWebViewCreator.displayAds(1.で挿入したWebView,WebViewの連番,コンテキスト,表示する広告のSpotID);</pre>
	</html>
	* CompassSDKに位置情報を渡して広告を表示する場合は、以下の処理を追加する
     <html>	　
　		<pre>compassWebViewCreator.displayAds(1.で挿入したWebView,WebViewの連番,コンテキスト,表示する広告のSpotID,位置情報);</pre>
	</html>
 
 
### CompassWebViewCreatorのメソッド一覧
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
   <td>広告を表示するWebView<br>WebViewの連番<br>コンテキスト<br>SpotID</td>
   <td>void</td>
   <td>広告を表示するメソッド</td>
  </tr>
  <tr>
   <td>displayAds</td>
   <td>webView:WebView<br>webViewNo:int<br>context:Context<br>spotID:String<br>location:Location</td>
   <td>広告を表示するWebView<br>WebViewの連番<br>コンテキスト<br>SpotID<br>位置情報</td>
   <td>void</td>
   <td>位置情報を設定して広告を表示するメソッド</td>
  </tr>
 </table>
</html>


## インターステシャル広告設定手順
インターステシャル広告を使用する場合に設定する  


1. メンバ変数に以下の宣言を追加する
  	<html>	　
　		<pre>CompassInterstitialFragment compassInterstitialg　Fragment;</pre>
	</html>
1. onActivityResult部に以下の処理を挿入する
 	<html>
	<pre>
 	if (compassInterstitialFragment != null) { 
 			compassInterstitialFragment.onActivityResult(requestCode, resultCode, data);
	 }
 	</pre>
 	</html>
1. インターステシャル広告を表示させたいタイミングに、以下の処理を挿入する
 	<html>
 	<pre>
	compassInterstitialFragment =  CompassInterstitialFragment.showAd(activity);
 	</pre>
 	</html>
 	* 位置情報を使用する場合は、以下のように記載する。
 	<html>
 	<pre>
	compassInterstitialFragment=
 		CompassInterstitialFragment.showAd(activity,location);
 	</pre>
 	</html>
1. ローテーションを取得したい場合以下のメソッドを呼ぶ
 	<html>
	<pre>
 	compassInterstitialFragment.getRotationSecond()
	</pre>
	</html>
1. 表示する広告のspotIDを変更したい場合は、以下の処理を挿入後広告の表示を行う
  	<html>
	<pre>
 	if (compassInterstitialFragment != null) { 
	compassInterstitialFragment("<span style="color:red">新しいspotID</span>"); 
	}
	</pre>
	</html>
	
### インターステシャル広告のクラス詳細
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
   <td>広告表示するアクティビティ<br>レイアウトID</td>
   <td>CompassInterstitialFragment</td>
   <td>インターステシャル広告の表示を行うメソッド</td>
  </tr>
  <tr>
   <td>showAd</td>
   <td>activity:FragmentActivity<br>layoutId:int<br>location:Location</td>
   <td>広告表示するアクティビティ<br>レイアウトID<br>位置情報</td>
   <td>CompassInterstitialFragment</td>
   <td>インターステシャル広告の表示を位置情報を設定して行うメソッド</td>
  </tr>
  <tr>
   <td>dismiss</td>
   <td>-</td>
   <td>-</td>
   <td>void</td>
   <td>ポップアップウィンドウを閉じる</td>
  </tr>
  <tr>
   <td>getRotationSecond</td>
   <td>-</td>
   <td>-</td>
   <td>int</td>
   <td>rotationの時間を取得する</td>
  </tr>
  <tr>
   <td>setSpotId</td>
   <td>spotId:String</td>
   <td>新しく設定するインターステシャル広告用のspotID</td>
   <td>void</td>
   <td>新しいspotIdを設定する</td>
  </tr>
  <tr>
   <td>clearSpotId</td>
   <td>-</td>
   <td>-</td>
   <td>void</td>
   <td>xmlファイルで設定しているspotIDに戻す</td>
  </tr>
 </table>
</html>


## 広告設定手順サンプル
 * インライン広告（Flagment利用版）とインターステシャル広告
![samplecode](https://cloud.githubusercontent.com/assets/22636190/20306847/e585b1b6-ab7f-11e6-8b2e-6cefc38d10a1.png)


 * ListView内のインライン広告
![samplecode2](https://cloud.githubusercontent.com/assets/22636190/20306848/e59f77c2-ab7f-11e6-96a2-aa8c75e719c7.png)


## エラーメッセージ
CompassSDKでは、以下のエラーメッセージを出力します  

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
   <td>システムエラー</td>
  </tr>
  <tr>
   <td>MainActivity</td>
   <td>RESPONS_IS_NULL</td>
   <td>レスポンスがnull</td>
  </tr>
  <tr>
   <td>MainActivity</td>
   <td>FAILURE_RTB</td>
   <td>レスポンスの取得失敗</td>
  </tr>
 </table>
</html>


## 広告が表示されない場合

 * 広告読み込み時にアプリケーションが落ちた場合  
 AndroidManifest.xmlのメタデータに広告枠コードが設定されているか、確認をしてください 
  
 * 広告を読み込んでも、広告が表示されずエラーメッセージが出力しない場合  
 広告枠コードの値が違う可能性があります広告枠コードが正しいか確認してください
 
 * 「Tag:Maiactivity,Text:INVALID_AD_TYPE」が発生した場合  
 広告枠コードの種別とViewの種別が一致していません、広告枠コードが間違っていないか確認してください  
 
 * 「Tag:Maiactivity,Text:ERROR_SYSTEM」や「Tag:Maiactivity,Text:RESPONS_IS_NULL」「Tag:Maiactivity,Text:FAILURE_RTB」が発生した場合  
 APIからのレスポンスに問題があります。問い合わせをしてください



# AdMobメディテーション連携
## AdMobメディテーション連携手順
1. AdMobにログインし、収益タブを開く
1. メディテーションの"n個の広告ソース"をクリックする
![admob01](https://cloud.githubusercontent.com/assets/22636190/20306840/e546f7aa-ab7f-11e6-8632-bdd00cf171c2.png)
1. "新しい広告ネットワーク"をクリックする
![admob02](https://cloud.githubusercontent.com/assets/22636190/20306841/e5669e34-ab7f-11e6-8388-981e70327770.png)
1. "カスタムイベント"をクリックする
![admob03](https://cloud.githubusercontent.com/assets/22636190/20306842/e5805cfc-ab7f-11e6-9dd3-1760e9f4242c.png)
1. "ClassName","Label","Parameter"に以下の値を設定する
	 * ClassName
	 	 * インライン広告を表示したい場合  
	 	jp.microad.compass.smartphone.sdk.android.AdMob.CompassAdMobInlineAdapter
	 	 * インターステシャル広告を表示したい場合  
	 	jp.microad.compass.smartphone.sdk.android.AdMob.CompassAdMobInterstitialAdapter
	 	
	 * Label  
	 	広告ラベル(変更不可能)
	 * Parameter
	 	Compassから発行されたSpotID
	 
	 ![admob04](https://cloud.githubusercontent.com/assets/22636190/20306846/e582e5bc-ab7f-11e6-9177-d2ee247cc484.png)
1. ※Admobメディエーション時はCOMPASSの広告枠拡大機能は無効となりますのでご了承ください