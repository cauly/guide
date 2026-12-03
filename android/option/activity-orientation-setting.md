# Activity Orientation 설정

{% hint style="info" %}
광고를 표시하는 Activity에 아래 설정을 추가해 주세요.

만약 설정하지 않으면 화면 전환 시 마다 view가 초기화 됩니다.
{% endhint %}

```xml
<activity
    android:name=".MainActivity"
    android:configChanges="keyboard|keyboardHidden|orientation|screenSize">
</activity>
```

{% hint style="info" %}
전체 화면 랜딩 화면(`LandingActivity`)은 SDK 3.5.47부터 SDK에 선언되어 있어 매체 앱에서 추가하지 않아도 됩니다. SDK 3.5.46 이하를 사용하는 경우에만 아래 설정을 추가해 주세요.

이미 선언해 둔 경우 그대로 두어도 됩니다. 빌드 시 매니페스트 병합 오류가 나면 직접 선언한 `LandingActivity`를 삭제해 주세요.
{% endhint %}

```xml
<activity
    android:name="com.fsn.cauly.blackdragoncore.LandingActivity"
    android:configChanges="keyboard|keyboardHidden|orientation|screenSize"> 
</activity>
```
