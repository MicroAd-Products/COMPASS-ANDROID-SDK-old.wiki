# COMPASS SDK (Android) FAQ

## 困ったときの Q&A

**Q. 'W/Ads: There was a problem getting an ad response. ErrorCode: 1' というエラーが出て広告が表示されません.**

**A.** AdMob の API リクエストパラメータに必要な AdUnitID が PublisherID になっています. 詳しくは [AdMob マニュアル](https://developers.google.com/android/reference/com/google/android/gms/ads/AdRequest#ERROR_CODE_INVALID_REQUEST) をご確認ください. 

**Q. 'You must define "CompassSDKSpotID" by meta-data in AndroidManifest.xml' というエラーメッセージが表示されました.**

**A.** アプリのマニフェストファイルで CompassSDKSpotId が未設定です. COMPASS インラインを利用している場合, CompassSDKInlineSpotID に COMPASS から発行された SPOT ID を設定してください. COMPASS インタースティシャルを利用している場合, CompassSDKInterstitialSpotID に COMPASS から発行された SPOT ID を設定してください.

**Q. 'Context does not implement CompassCallback' というエラーメッセージが表示されました.**

**A.** COMPASS インラインまたは COMPASS インタースティシャルを利用する場合, それぞれの Callback を実装しなければなりません. [COMPASS マニュアル](https://github.com/MicroAd-Products/COMPASS-ANDROID-SDK/wiki/COMPASS-SDK-for-Android-Apps) をご確認ください.

**Q. COMPASS SDK のバージョンをどう調べればいいですか?**

**A.** `jp.microad.compass.smartphone.sdk.android.BuildConfig` をインポートして, `BuildConfig.VERSION_NAME` を呼び出してください.

例: 

```java
Log.i(TAG, "COMPASS SDK Version: " + BuildConfig.VERSION_NAME);
```