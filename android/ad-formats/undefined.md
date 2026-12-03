# 네이티브

{% hint style="info" %}
SDK 3.5.48부터 개선된 네이티브 광고 인터페이스를 제공합니다. 화면에 맞게 자유롭게 구성할 수 있습니다.\
\
광고 요청은 `CaulyNativeAdLoader`로 하고, 화면 구성은 아래 두 가지 중 하나를 선택합니다.

* **템플릿 방식** : SDK가 제공하는 완성형 레이아웃(`CaulyNativeTemplateView`, SMALL / MEDIUM)에 광고를 연결합니다.
* **직접 레이아웃 방식** : 앱에서 만든 레이아웃을 `CaulyNativeAdView`로 감싸고 각 요소(제목, 본문, CTA, 아이콘, 메인 이미지)를 등록합니다.

두 방식 모두 노출·클릭 보고, "광고" 배지, AdChoices(광고 정보) 아이콘은 SDK가 처리합니다.
{% endhint %}

{% hint style="warning" %}
**기존 네이티브 연동 매체 (3.5.47 이하에서 업데이트하는 경우)**

3.5.48에서 기존 네이티브 클래스의 이름이 변경되었습니다. 기존 코드를 그대로 두면 컴파일 오류가 발생하므로 아래와 같이 클래스명만 바꿔 주세요. 동작은 기존과 같습니다.

| 3.5.47 이하                                                       | 3.5.48 이상                              |
| --------------------------------------------------------------- | -------------------------------------- |
| `CaulyNativeAdView`                                             | `CaulyNativeAdViewLegacy` (Deprecated) |
| `CaulyNativeAdInfoBuilder`                                      | `CaulyNativeAdInfoBuilderLegacy`       |
| `CaulyNativeAdViewListener` 콜백의 `CaulyNativeAdView adView` 파라미터 | `CaulyNativeAdViewLegacy adView`       |

`CaulyNativeAdViewLegacy`는 Deprecated 상태입니다. 신규 연동은 이 페이지의 방식을 사용해 주세요.
{% endhint %}

## 연동 흐름

1. `CaulyNativeAdInfoBuilder`로 광고 요청 정보(`CaulyAdInfo`)를 만듭니다.
2. `CaulyNativeAdLoader`에 요청 정보와 리스너를 설정하고 `request()`를 호출합니다.
3. `onAdLoaded(CaulyNativeAd ad)`에서 받은 광고를 템플릿(`CaulyNativeTemplateView`) 또는 직접 만든 레이아웃(`CaulyNativeAdView`)에 `setNativeAd(ad)`로 연결합니다.
4. 화면을 종료하거나 광고를 교체할 때 `CaulyNativeAd.destroy()`와 뷰의 `destroy()`를 호출합니다.

## 템플릿 방식

{% hint style="info" %}
* **SMALL** : \[아이콘] \[제목 / "광고" 배지 + 본문 1줄] \[CTA]. 메인 이미지가 없습니다. 목록 사이, 화면 하단 고정 영역에 적합합니다.
* **MEDIUM** : 메인 이미지 → \[아이콘] \[제목 / "광고" 배지 + 본문 최대 2줄] → CTA. 피드 중간 카드, 종료 팝업 등에 적합합니다.
* 템플릿은 부모 폭을 채우며, 높이는 내용에 맞게 자동으로 정해집니다.
{% endhint %}

'광고 삽입할 부분'.xml

```xml
<com.fsn.cauly.CaulyNativeTemplateView
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/native_template"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:visibility="gone"
    app:cauly_native_template_type="medium"
    app:cauly_native_template_media_mode="fixed_ratio" />
```

{% tabs %}
{% tab title="Java" %}
```java
public class NativeTemplateActivity extends AppCompatActivity {

    private CaulyNativeAdLoader adLoader;
    private CaulyNativeAd nativeAd;
    private CaulyNativeTemplateView templateView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_native_template);

        templateView = findViewById(R.id.native_template);

        // (선택) 템플릿 스타일 지정. 지정하지 않은 항목은 기본값을 사용합니다.
        CaulyNativeTemplateStyle style = new CaulyNativeTemplateStyle.Builder()
                .withMainBackgroundColor(new ColorDrawable(Color.WHITE))
                .withCallToActionBackgroundColor(new ColorDrawable(0xFF4285F4))
                .withCallToActionTypefaceColor(Color.WHITE)
                .build();
        templateView.setStyles(style);

        // 광고 요청 정보
        CaulyAdInfo adInfo = new CaulyNativeAdInfoBuilder("CAULY")   // 발급받은 APP_CODE
                .mediaAspectRatio(CaulyMediaAspectRatio.LANDSCAPE_2_1) // 기본값 2:1
                .build();

        adLoader = new CaulyNativeAdLoader(this);
        adLoader.setAdInfo(adInfo);
        adLoader.setAdListener(new CaulyNativeAdListener() {
            @Override
            public void onAdLoaded(CaulyNativeAd ad) {
                if (isDestroyed()) {
                    ad.destroy();
                    return;
                }
                if (nativeAd != null)
                    nativeAd.destroy();     // 이전 광고 해제
                nativeAd = ad;
                templateView.setNativeAd(ad);
                templateView.setVisibility(View.VISIBLE);
            }

            @Override
            public void onAdFailedToLoad(int errorCode, String errorMessage) {
                // 광고 수신 실패 (템플릿은 숨긴 상태 유지)
            }

            @Override
            public void onAdImpression() {
                // 노출 집계 완료 (광고당 1회)
            }

            @Override
            public void onAdClicked() {
                // 광고 클릭
            }
        });
        adLoader.request();
    }

    @Override
    protected void onDestroy() {
        if (adLoader != null)
            adLoader.cancel();
        if (templateView != null)
            templateView.destroy();
        if (nativeAd != null)
            nativeAd.destroy();
        super.onDestroy();
    }
}
```

코드로 생성하는 경우

```java
CaulyNativeTemplateView templateView = new CaulyNativeTemplateView(this, CaulyNativeTemplateType.SMALL);
templateView.setVisibility(View.GONE); // 광고를 받으면 onAdLoaded()에서 VISIBLE로 변경
container.addView(templateView, new ViewGroup.LayoutParams(
        ViewGroup.LayoutParams.MATCH_PARENT, ViewGroup.LayoutParams.WRAP_CONTENT));
```
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
class NativeTemplateActivity : AppCompatActivity() {

    private var adLoader: CaulyNativeAdLoader? = null
    private var nativeAd: CaulyNativeAd? = null
    private lateinit var templateView: CaulyNativeTemplateView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_native_template)

        templateView = findViewById(R.id.native_template)

        // (선택) 템플릿 스타일 지정. 지정하지 않은 항목은 기본값을 사용합니다.
        val style = CaulyNativeTemplateStyle.Builder()
            .withMainBackgroundColor(ColorDrawable(Color.WHITE))
            .withCallToActionBackgroundColor(ColorDrawable(0xFF4285F4.toInt()))
            .withCallToActionTypefaceColor(Color.WHITE)
            .build()
        templateView.setStyles(style)

        // 광고 요청 정보
        val adInfo = CaulyNativeAdInfoBuilder("CAULY")              // 발급받은 APP_CODE
            .mediaAspectRatio(CaulyMediaAspectRatio.LANDSCAPE_2_1)  // 기본값 2:1
            .build()

        adLoader = CaulyNativeAdLoader(this).apply {
            setAdInfo(adInfo)
            setAdListener(object : CaulyNativeAdListener() {
                override fun onAdLoaded(ad: CaulyNativeAd) {
                    if (isDestroyed) {
                        ad.destroy()
                        return
                    }
                    nativeAd?.destroy()     // 이전 광고 해제
                    nativeAd = ad
                    templateView.setNativeAd(ad)
                    templateView.visibility = View.VISIBLE
                }

                override fun onAdFailedToLoad(errorCode: Int, errorMessage: String?) {
                    // 광고 수신 실패 (템플릿은 숨긴 상태 유지)
                }

                override fun onAdImpression() {
                    // 노출 집계 완료 (광고당 1회)
                }

                override fun onAdClicked() {
                    // 광고 클릭
                }
            })
            request()
        }
    }

    override fun onDestroy() {
        adLoader?.cancel()
        templateView.destroy()
        nativeAd?.destroy()
        super.onDestroy()
    }
}
```

코드로 생성하는 경우

```kotlin
val templateView = CaulyNativeTemplateView(this, CaulyNativeTemplateType.SMALL)
templateView.visibility = View.GONE // 광고를 받으면 onAdLoaded()에서 VISIBLE로 변경
container.addView(templateView, ViewGroup.LayoutParams(
    ViewGroup.LayoutParams.MATCH_PARENT, ViewGroup.LayoutParams.WRAP_CONTENT))
```
{% endtab %}
{% endtabs %}

### 템플릿 XML 속성

| 속성                                     | 값                                | 설명                                                                                             |
| -------------------------------------- | -------------------------------- | ---------------------------------------------------------------------------------------------- |
| `app:cauly_native_template_type`       | `small` (기본) / `medium`          | 템플릿 종류. 코드에서는 생성자의 `CaulyNativeTemplateType`으로 지정합니다.                                          |
| `app:cauly_native_template_media_mode` | `fixed_ratio` (기본) / `fit_image` | MEDIUM의 메인 이미지 영역 높이 방식. 코드에서는 `setMediaMode(CaulyNativeTemplateMediaMode)`. SMALL에는 영향이 없습니다. |

* `FIXED_RATIO` : 이미지 영역을 가로 2:1로 고정합니다. 광고마다 높이가 일정합니다. 이미지가 2:1보다 세로로 길면 좌우에, 가로로 길면 좌우를 일부 잘라낸 뒤 위아래에 투명 여백이 생길 수 있습니다.
* `FIT_IMAGE` : 받은 이미지 비율로 영역 높이를 정합니다. 광고마다 높이가 달라지며, 1.5:1보다 세로로 길어지지 않습니다(그보다 긴 이미지는 좌우 여백으로 맞춤).

### CaulyNativeTemplateStyle 설정방법

`CaulyNativeTemplateStyle.Builder`로 만들어 `setStyles()`로 적용합니다. AdMob `NativeTemplateStyle`과 같은 항목이며, 글자 크기 단위는 sp입니다.

| 항목             | 적용 대상      | Builder 메서드                                                                                                                    |
| -------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------ |
| CallToAction   | CTA 버튼     | `withCallToActionTextTypeface`, `withCallToActionTextSize`, `withCallToActionTypefaceColor`, `withCallToActionBackgroundColor` |
| Primary        | 제목         | `withPrimaryTextTypeface`, `withPrimaryTextSize`, `withPrimaryTextTypefaceColor`, `withPrimaryTextBackgroundColor`             |
| Secondary      | SMALL의 본문  | `withSecondaryTextTypeface`, `withSecondaryTextSize`, `withSecondaryTextTypefaceColor`, `withSecondaryTextBackgroundColor`     |
| Tertiary       | MEDIUM의 본문 | `withTertiaryTextTypeface`, `withTertiaryTextSize`, `withTertiaryTextTypefaceColor`, `withTertiaryTextBackgroundColor`         |
| MainBackground | 템플릿 배경     | `withMainBackgroundColor`                                                                                                      |

{% hint style="info" %}
"광고" 배지의 글자 크기는 정책상 15dp로 고정되며 스타일·리소스로 변경되지 않습니다.
{% endhint %}

## 직접 레이아웃 방식

{% hint style="info" %}
* 레이아웃 최상위를 `com.fsn.cauly.CaulyNativeAdView`로 감싸고, 메인 이미지 영역은 `com.fsn.cauly.CaulyMediaView`를 사용합니다.
* 뷰 ID와 배치는 자유롭게 구성할 수 있습니다.
* 각 요소를 `setXxxView()`로 등록한 뒤 **마지막에** `setNativeAd(ad)`를 호출합니다. SDK가 등록된 뷰에 값을 채웁니다.
* 클릭은 등록한 요소 뷰(제목, 본문, CTA, 아이콘, 메인 이미지)만 인정됩니다. 배경·여백은 클릭되지 않습니다.
* 등록한 요소 뷰에는 `setOnClickListener()`를 설정하지 마세요. SDK가 클릭 처리를 위해 리스너를 설정하므로, 매체가 리스너를 다시 설정하면 랜딩과 클릭 집계가 동작하지 않습니다. 클릭 시점은 `onAdClicked()`로 확인할 수 있습니다.
{% endhint %}

native\_ad\_layout.xml

```xml
<com.fsn.cauly.CaulyNativeAdView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:padding="12dp">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical">

        <!-- "광고" 배지 (선택, 15dp 이상) -->
        <TextView
            android:id="@+id/ad_badge"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:background="#FFC107"
            android:paddingLeft="4dp"
            android:paddingRight="4dp"
            android:textColor="#000000"
            android:textSize="15dp" />

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:gravity="center_vertical"
            android:orientation="horizontal">

            <ImageView
                android:id="@+id/ad_icon"
                android:layout_width="40dp"
                android:layout_height="40dp" />

            <TextView
                android:id="@+id/ad_headline"
                android:layout_width="0dp"
                android:layout_height="wrap_content"
                android:layout_marginLeft="8dp"
                android:layout_weight="1"
                android:textSize="16sp"
                android:textStyle="bold" />
        </LinearLayout>

        <com.fsn.cauly.CaulyMediaView
            android:id="@+id/ad_media"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp" />

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:gravity="end|center_vertical"
            android:orientation="horizontal">

            <TextView
                android:id="@+id/ad_body"
                android:layout_width="0dp"
                android:layout_height="wrap_content"
                android:layout_marginRight="8dp"
                android:layout_weight="1"
                android:textSize="14sp" />

            <Button
                android:id="@+id/ad_cta"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content" />
        </LinearLayout>
    </LinearLayout>
</com.fsn.cauly.CaulyNativeAdView>
```

{% tabs %}
{% tab title="Java" %}
```java
public class NativeActivity extends AppCompatActivity {

    private CaulyNativeAdLoader adLoader;
    private CaulyNativeAd nativeAd;
    private CaulyNativeAdView nativeAdView;
    private ViewGroup adContainer;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_native);
        adContainer = findViewById(R.id.ad_container); // 광고를 붙일 레이아웃 (예: FrameLayout)

        CaulyAdInfo adInfo = new CaulyNativeAdInfoBuilder("CAULY")   // 발급받은 APP_CODE
                .mediaAspectRatio(CaulyMediaAspectRatio.LANDSCAPE_2_1) // 기본값 2:1
                .build();

        adLoader = new CaulyNativeAdLoader(this);
        adLoader.setAdInfo(adInfo);
        adLoader.setAdListener(new CaulyNativeAdListener() {
            @Override
            public void onAdLoaded(CaulyNativeAd ad) {
                if (isDestroyed()) {
                    ad.destroy();
                    return;
                }
                showNativeAd(ad);
            }

            @Override
            public void onAdFailedToLoad(int errorCode, String errorMessage) {
                // 광고 수신 실패
            }

            @Override
            public void onAdImpression() {
                // 노출 집계 완료 (광고당 1회)
            }

            @Override
            public void onAdClicked() {
                // 광고 클릭
            }
        });
        adLoader.request();
    }

    private void showNativeAd(CaulyNativeAd ad) {
        releaseNativeAd();
        nativeAd = ad;

        nativeAdView = (CaulyNativeAdView) getLayoutInflater()
                .inflate(R.layout.native_ad_layout, adContainer, false);

        // 1. 요소 뷰 등록
        nativeAdView.setHeadlineView(nativeAdView.findViewById(R.id.ad_headline));
        nativeAdView.setBodyView(nativeAdView.findViewById(R.id.ad_body));
        nativeAdView.setCallToActionView(nativeAdView.findViewById(R.id.ad_cta));
        nativeAdView.setIconView(nativeAdView.findViewById(R.id.ad_icon));
        nativeAdView.setMediaView(nativeAdView.findViewById(R.id.ad_media));
        nativeAdView.setAdBadgeView(nativeAdView.findViewById(R.id.ad_badge)); // 선택

        // 본문·아이콘·메인 이미지는 없을 수 있음
        if (ad.getBody().isEmpty())
            nativeAdView.findViewById(R.id.ad_body).setVisibility(View.GONE);
        if (ad.getIcon() == null)
            nativeAdView.findViewById(R.id.ad_icon).setVisibility(View.GONE);
        if (ad.getMediaContent() == null)
            nativeAdView.findViewById(R.id.ad_media).setVisibility(View.GONE);

        // 2. 마지막에 광고 연결
        nativeAdView.setNativeAd(ad);
        adContainer.addView(nativeAdView);
    }

    private void releaseNativeAd() {
        if (nativeAdView != null) {
            nativeAdView.destroy();
            adContainer.removeView(nativeAdView);
            nativeAdView = null;
        }
        if (nativeAd != null) {
            nativeAd.destroy();
            nativeAd = null;
        }
    }

    @Override
    protected void onDestroy() {
        if (adLoader != null)
            adLoader.cancel();
        releaseNativeAd();
        super.onDestroy();
    }
}
```
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
class NativeActivity : AppCompatActivity() {

    private var adLoader: CaulyNativeAdLoader? = null
    private var nativeAd: CaulyNativeAd? = null
    private var nativeAdView: CaulyNativeAdView? = null
    private lateinit var adContainer: ViewGroup

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_native)
        adContainer = findViewById(R.id.ad_container) // 광고를 붙일 레이아웃 (예: FrameLayout)

        val adInfo = CaulyNativeAdInfoBuilder("CAULY")              // 발급받은 APP_CODE
            .mediaAspectRatio(CaulyMediaAspectRatio.LANDSCAPE_2_1)  // 기본값 2:1
            .build()

        adLoader = CaulyNativeAdLoader(this).apply {
            setAdInfo(adInfo)
            setAdListener(object : CaulyNativeAdListener() {
                override fun onAdLoaded(ad: CaulyNativeAd) {
                    if (isDestroyed) {
                        ad.destroy()
                        return
                    }
                    showNativeAd(ad)
                }

                override fun onAdFailedToLoad(errorCode: Int, errorMessage: String?) {
                    // 광고 수신 실패
                }

                override fun onAdImpression() {
                    // 노출 집계 완료 (광고당 1회)
                }

                override fun onAdClicked() {
                    // 광고 클릭
                }
            })
            request()
        }
    }

    private fun showNativeAd(ad: CaulyNativeAd) {
        releaseNativeAd()
        nativeAd = ad

        val adView = layoutInflater
            .inflate(R.layout.native_ad_layout, adContainer, false) as CaulyNativeAdView

        // 1. 요소 뷰 등록
        adView.setHeadlineView(adView.findViewById(R.id.ad_headline))
        adView.setBodyView(adView.findViewById(R.id.ad_body))
        adView.setCallToActionView(adView.findViewById(R.id.ad_cta))
        adView.setIconView(adView.findViewById(R.id.ad_icon))
        adView.setMediaView(adView.findViewById(R.id.ad_media))
        adView.setAdBadgeView(adView.findViewById(R.id.ad_badge)) // 선택

        // 본문·아이콘·메인 이미지는 없을 수 있음
        if (ad.body.isEmpty())
            adView.findViewById<View>(R.id.ad_body).visibility = View.GONE
        if (ad.icon == null)
            adView.findViewById<View>(R.id.ad_icon).visibility = View.GONE
        if (ad.mediaContent == null)
            adView.findViewById<View>(R.id.ad_media).visibility = View.GONE

        // 2. 마지막에 광고 연결
        adView.setNativeAd(ad)
        adContainer.addView(adView)
        nativeAdView = adView
    }

    private fun releaseNativeAd() {
        nativeAdView?.let {
            it.destroy()
            adContainer.removeView(it)
        }
        nativeAdView = null
        nativeAd?.destroy()
        nativeAd = null
    }

    override fun onDestroy() {
        adLoader?.cancel()
        releaseNativeAd()
        super.onDestroy()
    }
}
```
{% endtab %}
{% endtabs %}

### 광고 요소

| 요소      | 등록 메서드                  | 뷰 타입                 | 구분 | 비고                            |
| ------- | ----------------------- | -------------------- | -- | ----------------------------- |
| 제목      | `setHeadlineView()`     | TextView             | 필수 | 값이 항상 제공됩니다.                  |
| CTA     | `setCallToActionView()` | TextView (Button 가능) | 필수 | 값이 없으면 "자세히보기"                |
| 아이콘     | `setIconView()`         | ImageView            | 필수 | 이미지를 받지 못하면 비어 있을 수 있습니다.     |
| 본문      | `setBodyView()`         | TextView             | 권장 | 없으면 빈 문자열("")                 |
| 메인 이미지  | `setMediaView()`        | CaulyMediaView       | 권장 | 없으면 `getMediaContent()`가 null |
| "광고" 배지 | `setAdBadgeView()`      | TextView             | 선택 | 아래 설명 참고                      |

{% hint style="warning" %}
* 필수 요소(제목, CTA, 아이콘)를 등록하지 않으면 경고 로그가 남습니다. 반드시 등록해 주세요.
* **"광고" 배지** : 등록하지 않으면 SDK가 광고 뷰 좌측 상단에 "광고" 배지를 자동으로 붙입니다. 직접 등록하는 경우 글자 크기는 **15dp 이상**으로 지정해 주세요(15dp 미만이면 경고 로그).
* **AdChoices(광고 정보) 아이콘** : SDK가 광고 뷰 우측 상단에 15dp 크기로 자동 부착합니다. 이 영역을 다른 요소로 가리지 마세요.
* 자동 배지와 AdChoices 위치에는 `CaulyNativeAdView`의 padding이 적용됩니다.
{% endhint %}

### CaulyMediaView 표시 규칙

* 정적 이미지만 표시합니다.
* 이미지 비율은 유지되며(가로·세로 같은 배율), 이미지는 가운데 정렬됩니다.
* 높이를 `wrap_content`로 두면 이미지 비율대로 높이가 정해져 잘림·여백 없이 표시됩니다.
* 높이를 고정하면, 영역이 이미지보다 좁은 경우 좌우를 합계 10%까지 잘라내고 남는 부분은 위아래 여백으로, 영역이 넓은 경우 좌우 여백으로 맞춥니다. 여백은 투명합니다.
* 이미지 영역 높이를 직접 계산하려면 `ad.getMediaContent().getAspectRatio()`(가로÷세로)를 사용합니다.

## 노출 / 클릭

* **노출** : 광고 뷰가 화면에 1px 이상 보이는 순간 광고당 1회 보고합니다(화면 꺼짐, 윈도우 비표시 상태 제외). 서버 집계가 완료되면 `onAdImpression()`이 호출됩니다.
* **클릭** : 등록된 요소 뷰를 클릭하면 `onAdClicked()`가 호출되고, 광고 유형에 따라 앱(마켓), 유튜브, Chrome Custom Tab 또는 외부 브라우저로 이동합니다. 요소를 누른 채 밖으로 끌어서 손을 뗀 경우도 클릭으로 처리될 수 있습니다.

{% hint style="warning" %}
- `CaulyNativeAd`는 더 이상 사용하지 않을 때(화면 종료, 새 광고로 교체) 반드시 `destroy()`를 호출해 주세요.
- `CaulyNativeAdView` / `CaulyNativeTemplateView`도 화면 종료 시 `destroy()`로 등록된 뷰와 리스너를 해제해 주세요.
- 요청 중에 화면을 종료하는 경우 `CaulyNativeAdLoader.cancel()`을 호출해 주세요. 이후 콜백은 호출되지 않습니다.
- `CaulyNativeAdLoader.request()`는 메인 스레드에서 호출해야 하며, 1회 요청에 광고 1개를 받습니다. 요청이 진행 중일 때(`isLoading()`이 true) 다시 호출하면 무시됩니다.
- 광고는 자동으로 갱신되지 않습니다. 새 광고로 교체하려면 `request()`를 다시 호출하고, `onAdLoaded()`에서 받은 새 광고를 `setNativeAd()`로 연결하고, 이전 광고는 `destroy()`로 해제해 주세요. 요청이 끝난 `CaulyNativeAdLoader`는 그대로 다시 `request()`를 호출해 사용할 수 있습니다.
- 받은 뒤 유효시간이 지난 광고는 `setNativeAd()`로 연결해도 노출되지 않습니다. 광고를 미리 받아 두는 경우 [광고 미리 받기(preload)](#preload)를 참고해 주세요.
- 모든 리스너 콜백은 메인 스레드에서 호출됩니다.
{% endhint %}

```java
@Override
protected void onDestroy() {
    if (adLoader != null)
        adLoader.cancel();
    if (nativeAdView != null)
        nativeAdView.destroy();
    if (nativeAd != null)
        nativeAd.destroy();
    super.onDestroy();
}
```

## 광고 미리 받기(preload) <a href="#preload" id="preload"></a>

화면이 열리기 전에 광고를 미리 받아 두고, 화면이 열리면 바로 표시할 수 있습니다. `onAdLoaded()`는 아이콘과 메인 이미지까지 받은 뒤 호출되므로, 받아 둔 광고는 화면에 연결하는 즉시 표시됩니다. 노출은 광고를 받은 시점이 아니라 화면에 보이는 시점에 보고됩니다.

{% hint style="warning" %}
**광고를 미리 받아 둘 때 꼭 확인해 주세요**

* 광고를 받아 두는 객체가 화면(Activity)보다 오래 유지되는 경우, `CaulyNativeAdLoader`는 `getApplicationContext()`로 생성해 주세요(3.5.49 이상).
* 광고를 표시하는 `CaulyNativeAdView` / `CaulyNativeTemplateView`는 화면(Activity)의 Context로 생성해 주세요.
* 받은 뒤 유효시간이 지난 광고는 노출되지 않습니다. 유효시간은 서버에서 설정한 시간이 적용되며, 기본 3시간입니다. 화면에 연결하기 전에 `isExpired()`로 확인하고, 만료된 광고는 `destroy()` 후 새로 요청해 주세요.
* 광고 1개는 한 위치에 한 번만 표시해 주세요. 같은 광고를 여러 화면이나 여러 위치에 연결하면 두 번째부터는 노출이 보고되지 않습니다.
* 표시한 광고는 화면을 종료하거나 교체할 때 `destroy()`하고, 다음 광고를 다시 미리 받아 주세요.
{% endhint %}

여러 개를 미리 받을 때는 1회 요청에 광고 1개를 받으므로, `onAdLoaded()` 또는 `onAdFailedToLoad()`를 받은 뒤 다음 `request()`를 호출합니다. 로딩 중에 다시 `request()`를 호출하면 무시됩니다.

{% tabs %}
{% tab title="Java" %}
```java
// 화면보다 오래 유지되는 곳(예: Application, 싱글톤)에서 광고를 미리 받습니다.
CaulyNativeAdLoader adLoader = new CaulyNativeAdLoader(context.getApplicationContext());
adLoader.setAdInfo(new CaulyNativeAdInfoBuilder(APP_CODE).build());
adLoader.setAdListener(new CaulyNativeAdListener() {
    @Override
    public void onAdLoaded(CaulyNativeAd ad) {
        preloadedAd = ad;    // 표시할 때까지 보관합니다.
    }

    @Override
    public void onAdFailedToLoad(int errorCode, String errorMessage) {
    }
});
adLoader.request();
```

```java
// 화면이 열릴 때: 유효시간을 확인한 뒤 연결합니다.
if (preloadedAd != null && !preloadedAd.isExpired()) {
    nativeAdView.setNativeAd(preloadedAd);
} else {
    if (preloadedAd != null)
        preloadedAd.destroy();
    preloadedAd = null;
    adLoader.request();    // 새로 요청하고 onAdLoaded()에서 연결합니다.
}
```
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
// 화면보다 오래 유지되는 곳(예: Application, 싱글톤)에서 광고를 미리 받습니다.
val adLoader = CaulyNativeAdLoader(context.applicationContext)
adLoader.setAdInfo(CaulyNativeAdInfoBuilder(APP_CODE).build())
adLoader.setAdListener(object : CaulyNativeAdListener() {
    override fun onAdLoaded(ad: CaulyNativeAd) {
        preloadedAd = ad    // 표시할 때까지 보관합니다.
    }

    override fun onAdFailedToLoad(errorCode: Int, errorMessage: String?) {
    }
})
adLoader.request()
```

```kotlin
// 화면이 열릴 때: 유효시간을 확인한 뒤 연결합니다.
val ad = preloadedAd
if (ad != null && !ad.isExpired) {
    nativeAdView.setNativeAd(ad)
} else {
    ad?.destroy()
    preloadedAd = null
    adLoader.request()    // 새로 요청하고 onAdLoaded()에서 연결합니다.
}
```
{% endtab %}
{% endtabs %}

## AdMob 커스텀 이벤트로 표시 <a href="#admob-custom-event" id="admob-custom-event"></a>

AdMob 미디에이션의 커스텀 이벤트로 Cauly 네이티브 광고를 받아 AdMob `NativeAdView`로 표시할 수 있습니다(3.5.49 이상). 이때는 `CaulyNativeAdView`를 쓰지 않으므로, 어댑터의 `UnifiedNativeAdMapper`에서 아래 메서드로 노출·클릭을 Cauly에 전달합니다.

| AdMob 매퍼                         | 호출할 Cauly 메서드                                  |
| ---------------------------------- | ---------------------------------------------------- |
| `recordImpression()`               | `CaulyNativeAd.recordImpression()`                   |
| `handleClick(View)`                | `CaulyNativeAd.handleClick(Context)`                 |
| `handleClick(View)` (AdChoices 뷰) | `CaulyNativeAd.handleAdChoicesClick(Context)`        |
| `setAdChoicesContent(View)`        | `CaulyNativeAd.getAdChoicesIcon()`로 만든 뷰         |
| `destroy()`                        | `CaulyNativeAd.destroy()`                            |

{% hint style="warning" %}
**AdMob 커스텀 이벤트 구현 시 꼭 확인해 주세요**

* `CaulyNativeAdView` / `CaulyNativeTemplateView`로 표시하는 경우에는 이 메서드들을 호출하지 마세요. 노출·클릭이 중복 보고됩니다.
* 매퍼에서 `setOverrideImpressionRecording(false)`, `setOverrideClickHandling(false)`로 설정해 주세요. AdMob이 광고가 화면에 보일 때 `recordImpression()`을, 클릭될 때 `handleClick()`을 호출합니다.
* `recordImpression()`은 화면 표시 여부를 확인하지 않고 바로 노출을 보고합니다. 매퍼의 `recordImpression()` 외에서는 호출하지 마세요. 광고 1개당 1회만 보고됩니다.
* 어댑터에서 광고를 미리 받아 보관했다가 AdMob에 전달하는 경우, 전달하기 전에 `isExpired()`로 확인해 주세요. 만료된 광고는 `destroy()`하고 새로 요청해 주세요.
* AdMob `NativeAdView` 레이아웃에 「광고」 표기를 직접 넣어 주세요. `CaulyNativeAdView`와 달리 SDK가 「광고」 배지를 붙이지 않습니다.
* `handleClick()` / `handleAdChoicesClick()`에는 클릭한 뷰의 Context에서 찾은 Activity를 전달해 주세요. 뷰의 Context가 `ContextThemeWrapper`일 수 있습니다. Activity가 아니면 앱 광고의 랜딩이 실패할 수 있습니다.
* AdChoices 뷰는 매퍼 생성자에서 `setAdChoicesContent()`로 설정해 주세요. `trackViews()`에서 설정하면 표시되지 않습니다.
* AdMob은 AdChoices 뷰를 눌러도 매퍼의 `handleClick(View)`를 호출합니다. 전달된 뷰가 `getAdChoicesContent()`이면 `handleAdChoicesClick()`을 호출해 주세요.
* 모든 메서드는 메인 스레드에서 호출해 주세요.
{% endhint %}

{% tabs %}
{% tab title="Java" %}
```java
// 어댑터: Cauly 네이티브 광고를 받아 매퍼로 전달합니다.
@Override
public void loadNativeAd(@NonNull MediationNativeAdConfiguration configuration,
                         @NonNull MediationAdLoadCallback<UnifiedNativeAdMapper, MediationNativeAdCallback> callback) {
    Context context = configuration.getContext();
    CaulyNativeAdLoader loader = new CaulyNativeAdLoader(context);
    loader.setAdInfo(new CaulyNativeAdInfoBuilder(APP_CODE).build());
    loader.setAdListener(new CaulyNativeAdListener() {
        @Override
        public void onAdLoaded(CaulyNativeAd ad) {
            callback.onSuccess(new CaulyNativeAdMapper(context, ad));
        }

        @Override
        public void onAdFailedToLoad(int errorCode, String errorMessage) {
            callback.onFailure(new AdError(errorCode, String.valueOf(errorMessage), ERROR_DOMAIN));
        }
    });
    loader.request();
}
```

```java
// 매퍼: 노출·클릭·AdChoices를 Cauly에 전달합니다.
class CaulyNativeAdMapper extends UnifiedNativeAdMapper {
    private final CaulyNativeAd ad;

    CaulyNativeAdMapper(Context context, CaulyNativeAd ad) {
        this.ad = ad;
        setHeadline(ad.getHeadline());
        setBody(ad.getBody());
        setCallToAction(ad.getCallToAction());
        CaulyNativeAd.Image icon = ad.getIcon();
        if (icon != null)
            setIcon(new MappedImage(icon.getDrawable(), icon.getUri()));
        CaulyMediaContent media = ad.getMediaContent();
        if (media != null) {
            setImages(Collections.singletonList(new MappedImage(media.getMainImage(), null)));
            setMediaContentAspectRatio(media.getAspectRatio());
        }
        // AdChoices는 생성자에서 설정합니다.
        ImageView adChoices = new ImageView(context);
        adChoices.setImageDrawable(ad.getAdChoicesIcon());
        setAdChoicesContent(adChoices);
        setOverrideImpressionRecording(false);
        setOverrideClickHandling(false);
    }

    @Override
    public void recordImpression() {
        ad.recordImpression();
    }

    @Override
    public void handleClick(View view) {
        Context activity = findActivity(view.getContext());
        if (view == getAdChoicesContent())
            ad.handleAdChoicesClick(activity);
        else
            ad.handleClick(activity);
    }

    @Override
    public void destroy() {
        ad.destroy();
    }

    private static Context findActivity(Context context) {
        Context c = context;
        while (c instanceof ContextWrapper) {
            if (c instanceof Activity)
                return c;
            c = ((ContextWrapper) c).getBaseContext();
        }
        return context;
    }

    // NativeAd.Image 구현(Drawable, Uri, scale 1 반환)은 생략했습니다.
}
```
{% endtab %}

{% tab title="Kotlin" %}
```kotlin
// 어댑터: Cauly 네이티브 광고를 받아 매퍼로 전달합니다.
override fun loadNativeAd(
    configuration: MediationNativeAdConfiguration,
    callback: MediationAdLoadCallback<UnifiedNativeAdMapper, MediationNativeAdCallback>
) {
    val context = configuration.context
    val loader = CaulyNativeAdLoader(context)
    loader.setAdInfo(CaulyNativeAdInfoBuilder(APP_CODE).build())
    loader.setAdListener(object : CaulyNativeAdListener() {
        override fun onAdLoaded(ad: CaulyNativeAd) {
            callback.onSuccess(CaulyNativeAdMapper(context, ad))
        }

        override fun onAdFailedToLoad(errorCode: Int, errorMessage: String?) {
            callback.onFailure(AdError(errorCode, errorMessage.toString(), ERROR_DOMAIN))
        }
    })
    loader.request()
}
```

```kotlin
// 매퍼: 노출·클릭·AdChoices를 Cauly에 전달합니다.
class CaulyNativeAdMapper(context: Context, private val ad: CaulyNativeAd) : UnifiedNativeAdMapper() {

    init {
        headline = ad.headline
        body = ad.body
        callToAction = ad.callToAction
        ad.icon?.let { icon = MappedImage(it.drawable, it.uri) }
        ad.mediaContent?.let {
            images = listOf(MappedImage(it.mainImage, null))
            mediaContentAspectRatio = it.aspectRatio
        }
        // AdChoices는 생성자에서 설정합니다.
        adChoicesContent = ImageView(context).apply { setImageDrawable(ad.adChoicesIcon) }
        overrideImpressionRecording = false
        overrideClickHandling = false
    }

    override fun recordImpression() {
        ad.recordImpression()
    }

    override fun handleClick(view: View) {
        val activity = findActivity(view.context)
        if (view == adChoicesContent)
            ad.handleAdChoicesClick(activity)
        else
            ad.handleClick(activity)
    }

    override fun destroy() {
        ad.destroy()
    }

    private fun findActivity(context: Context): Context {
        var c: Context? = context
        while (c is ContextWrapper) {
            if (c is Activity) return c
            c = c.baseContext
        }
        return context
    }

    // NativeAd.Image 구현(Drawable, Uri, scale 1 반환)은 생략했습니다.
}
```
{% endtab %}
{% endtabs %}

## CaulyNativeAdInfoBuilder 설정방법

| AdInfo                                  | 설명                                                                                                                                                                 |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| AppCode                                 | 발급받은 APP\_CODE (생성자 파라미터)                                                                                                                                          |
| mediaAspectRatio(CaulyMediaAspectRatio) | 메인 이미지 비율. `LANDSCAPE_2_1`(기본, 가로형) / `SQUARE_1_1`(정사각형). 실제 이미지 크기와 비율은 소재마다 조금씩 다를 수 있으므로, 이미지 영역 높이를 직접 정할 때는 `ad.getMediaContent().getAspectRatio()`를 사용해 주세요. |
| timeoutSec(int)                         | 광고 요청 타임아웃(초)                                                                                                                                                      |
| userTargetBrowser(String)               | 랜딩에 사용할 브라우저 패키지명                                                                                                                                                  |
| region(String) / gcoder(double, double) | 지역 정보. [Cauly 지역정보추가](https://cauly.gitbook.io/cauly/sdk-android/cauly) 참고                                                                                         |
| tagForChildDirectedTreatment(boolean)   | 아동 대상 서비스 취급용 태그 설정. [아동 대상 서비스 취급용 '태그' 설정](https://cauly.gitbook.io/cauly/android/option/child-tag-setting) 참고                                                   |
| gdprConsentAvailable(boolean)           | GDPR 동의 여부                                                                                                                                                         |

{% hint style="info" %}
기존 네이티브의 `layoutID`, `iconImageID`, `adRatio` 등 레이아웃 관련 옵션은 새 방식에서 사용하지 않습니다. `layoutID`처럼 공통 Builder에 있는 옵션은 호출할 수 있지만 설정해도 무시됩니다. 화면 연결은 `CaulyNativeAdView` 또는 `CaulyNativeTemplateView`에서 합니다.
{% endhint %}

## 클래스 레퍼런스

### CaulyNativeAdLoader

| 메서드                                    | 설명             |
| -------------------------------------- | -------------- |
| `CaulyNativeAdLoader(Context)`         | 생성자            |
| `setAdInfo(CaulyAdInfo)`               | 광고 요청 정보 설정    |
| `setAdListener(CaulyNativeAdListener)` | 리스너 설정         |
| `setKeyword(String)`                   | 키워드 설정         |
| `request()`                            | 광고 요청 (메인 스레드) |
| `isLoading()`                          | 요청 진행 중 여부     |
| `cancel()`                             | 진행 중인 요청 취소    |

### CaulyNativeAdListener

| 콜백                                                     | 설명                                                                                       |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| `onAdLoaded(CaulyNativeAd ad)`                         | 광고 수신 성공. 아이콘과 메인 이미지는 미리 받아 둔 상태로 전달됩니다. (필수 구현)                                        |
| `onAdFailedToLoad(int errorCode, String errorMessage)` | 광고 수신 실패. [Error Code](https://cauly.gitbook.io/cauly/android/etc/error-code) 참고 (필수 구현) |
| `onAdImpression()`                                     | 노출이 서버에 집계되었을 때 광고당 1회 (선택)                                                              |
| `onAdClicked()`                                        | 등록된 요소 뷰 클릭 시 (선택). 요소를 누른 채 밖으로 끌어서 손을 뗀 경우도 클릭으로 처리될 수 있습니다                                                                       |

### CaulyNativeAd

| 메서드                 | 설명                                                                          |
| ------------------- | --------------------------------------------------------------------------- |
| `getHeadline()`     | 제목                                                                          |
| `getCallToAction()` | CTA 문구 (없으면 "자세히보기")                                                        |
| `getBody()`         | 본문 (없으면 "")                                                                 |
| `getIcon()`         | 아이콘 이미지(`CaulyNativeAd.Image`: `getDrawable()`, `getUri()`). 없으면 null       |
| `getMediaContent()` | 메인 미디어(`CaulyMediaContent`: `getMainImage()`, `getAspectRatio()`). 없으면 null |
| `isChargeable()`    | 유료 광고 여부. false면 하우스 광고(무료 광고)입니다.                                          |
| `getExtraInfos()`   | 부가 정보. `CaulyExtraInfoUtil`로 단가/과금 유형 조회                                    |
| `isExpired()`       | 유효시간(서버 설정, 기본 3시간)이 지났는지 여부. 받기 전에는 false (3.5.49 이상)                                    |
| `recordImpression()` | 노출 보고. AdMob 커스텀 이벤트 어댑터 전용, `CaulyNativeAdView` 사용 시 호출 금지 (3.5.49 이상) |
| `handleClick(Context)` | 클릭 보고와 랜딩. Activity 전달. AdMob 커스텀 이벤트 어댑터 전용 (3.5.49 이상) |
| `getAdChoicesIcon()` | 광고 정보(AdChoices) 아이콘. null 반환 안 함. AdMob 커스텀 이벤트 어댑터 전용 (3.5.49 이상) |
| `handleAdChoicesClick(Context)` | 광고 정보 페이지 열기. Activity 전달. AdMob 커스텀 이벤트 어댑터 전용 (3.5.49 이상) |
| `destroy()`         | 광고 리소스 해제                                                                   |

### CaulyNativeAdView

| 메서드                                                                                     | 설명                       |
| --------------------------------------------------------------------------------------- | ------------------------ |
| `setHeadlineView(TextView)` / `setCallToActionView(TextView)` / `setBodyView(TextView)` | 텍스트 요소 등록                |
| `setIconView(ImageView)`                                                                | 아이콘 등록                   |
| `setMediaView(CaulyMediaView)`                                                          | 메인 이미지 등록                |
| `setAdBadgeView(TextView)`                                                              | "광고" 배지 등록 (미등록 시 자동 부착) |
| `setNativeAd(CaulyNativeAd)`                                                            | 광고 연결. 요소 등록 후 마지막에 호출. 유효시간이 지났거나 `destroy()`된 광고는 연결하지 않으며, 이전에 표시하던 내용을 비움   |
| `getNativeAd()`                                                                         | 연결된 광고                   |
| `destroy()`                                                                             | 등록된 뷰 참조와 리스너 해제         |

### CaulyNativeTemplateView

| 메서드                                                         | 설명                                                                   |
| ----------------------------------------------------------- | -------------------------------------------------------------------- |
| `CaulyNativeTemplateView(Context, CaulyNativeTemplateType)` | 코드 생성 (`SMALL` / `MEDIUM`)                                           |
| `setNativeAd(CaulyNativeAd)`                                | 광고 연결. 이전 광고와의 연결은 해제되며, 이전 `CaulyNativeAd`의 `destroy()`는 매체가 호출합니다. |
| `setStyles(CaulyNativeTemplateStyle)`                       | 스타일 적용                                                               |
| `setMediaMode(CaulyNativeTemplateMediaMode)`                | MEDIUM 이미지 영역 방식 (`FIXED_RATIO` / `FIT_IMAGE`)                       |
| `getTemplateType()` / `getMediaMode()` / `getNativeAd()`    | 현재 설정 조회                                                             |
| `destroy()`                                                 | 광고와의 바인딩 해제. 이후 다시 `setNativeAd()`로 사용 가능                            |
