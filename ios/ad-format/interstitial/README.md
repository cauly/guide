# 전면

{% hint style="info" %}
* Cauly SDK를 프로젝트에 추가해야합니다.
* APP 등록 후 부여받은 APP CODE\[발급ID]를 사용합니다.
{% endhint %}

### Interstitial Ad 구현 샘플

{% tabs %}
{% tab title="Swift" %}
```swift
import UIKit
import CaulySDK
import AppTrackingTransparency

class ViewController: UIViewController, CaulyInterstitialAdDelegate {
    
    var interstitialAd: CaulyInterstitialAd?
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        DispatchQueue.main.asyncAfter(deadline: .now() + 1) {
            if #available(iOS 14, *) {
                ATTrackingManager.requestTrackingAuthorization(completionHandler: { status in
                    switch status {
                    case .authorized:       // 승인
                        print("Authorized")
                        interstitialAdRequest()        // interstitial 광고 요청
                    case .denied:           // 거부
                        print("Denied")
                    case .notDetermined:        // 미결정
                        print("Not Determined")
                    case .restricted:           // 제한
                        print("Restricted")
                    @unknown default:           // 알려지지 않음
                        print("Unknow")
                    }
                })
            }
        }
        
        let adSetting = CaulyAdSetting.global()
        CaulyAdSetting.setLogLevel(CaulyLogLevelTrace)      //  Cauly Log 레벨
        adSetting?.appId = "1234567"                              //  App Store 에 등록된 App ID 정보 (필수)
        adSetting?.appCode = "Cauly"                        //  Cauly AppCode
        adSetting?.closeOnLanding = true;                   // 광고 랜딩 시 WebView 제거 여부
    }
    
    func interstitialAdRequest() {
        // Interstitial AD 호출 
        //  전면광고 객체 생성
        let _interstitialAd:CaulyInterstitialAd? = CaulyInterstitialAd.init(parentViewController: self)
        _interstitialAd?.delegate = self                //  전면 delegate 설정
        _interstitialAd?.startRequest()                 //  전면광고 요청
    }
    
    // Interstitial AD API
    #pragma mark - CaulyInterstitialAdDelegate
    
    // 광고 정보 수신 성공
    func didReceive(_ interstitialAd: CaulyInterstitialAd!, isChargeableAd: Bool) {
        print("didReceiveInterstitialAd");
        _interstitialAd?.show()
        // _interstitialAd?.show()를 호출하지 않으면 Interstitial AD가 보여지지 않음
    }
    
    // Interstitial 형태의 광고가 닫혔을 때
    func didClose(_ interstitialAd: CaulyInterstitialAd!) {
        print("didCloseInterstitialAd")
        _interstitialAd = nil
    }
    
    // Interstitial 형태의 광고가 보여지기 직전
    func willShow(_ interstitialAd: CaulyInterstitialAd!) {
        print("willShowInterstitialAd")
    }
    
    // Interstitial 형태의 광고가 화면에 표시되었을 때 (3.1.26 이상)
    func didShow(_ interstitialAd: CaulyInterstitialAd!) {
        print("didShowInterstitialAd")
    }
    
    // Interstitial 형태의 광고를 화면에 표시하지 못했을 때 (3.1.26 이상)
    func didFail(toShow interstitialAd: CaulyInterstitialAd!, errorCode: Int32, errorMsg: String!) {
        print("didFailToShowInterstitialAd errorCode:\(errorCode)(\(errorMsg ?? ""))")
        _interstitialAd = nil
    }
    
    // 광고 정보 수신 실패
    func didFail(toReceive interstitialAd: CaulyInterstitialAd!, errorCode: Int32, errorMsg: String!) {
        print("Recevie fail intersitial errorCode:\(errorCode)(\(errorMsg!))");
        _interstitialAd = nil
    }
}
```
{% endtab %}

{% tab title="Objective-C" %}
```objective-c
#import <UIKit/UIKit.h>

@import CaulySDK;
#import <AppTrackingTransparency/AppTrackingTransparency.h>

@interface ViewController () <CaulyInterstitialAdDelegate>

@property (strong) CaulyInterstitialAd * interstitialAd;

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    if (@available(iOS 14, *)) {
        [ATTrackingManager requestTrackingAuthorizationWithCompletionHandler:^(ATTrackingManagerAuthorizationStatus status) {
            switch (status) {
                // 승인
                case ATTrackingManagerAuthorizationStatusAuthorized:
                    [self interstitialAdRequest];     // interstitial 광고 요청
                    break;
                // 거부
                case ATTrackingManagerAuthorizationStatusDenied:
                    break;
                // 제한
                case ATTrackingManagerAuthorizationStatusRestricted:
                    break;
                // 미결정
                default:
                    break;
            }
        }];
    }
    
    CaulyAdSetting * adSetting = [CaulyAdSetting globalSetting];
    [CaulyAdSetting setLogLevel:CaulyLogLevelTrace];            //  Cauly Log 레벨
    adSetting.appId                 = @"1234567";               //  App Store 에 등록된 App ID 정보 (필수)
    adSetting.appCode               = @"Cauly";                 //  Cauly AppCode
    adSetting.closeOnLanding        = YES;                      //  Landing 이동시 webview control lose 여부
}

{
    // Interstitial AD 호출 
    //  전면광고 객체 생성
    CaulyInterstitialAd * _interstitialAd = [[CaulyInterstitialAd alloc] initWithParentViewController:self]; 
    _interstitialAd.delegate = self;    //  전면 delegate 설정
    [_interstitialAd startInterstitialAdRequest];   //  전면광고 요청
}

// Interstitial AD API
#pragma mark - CaulyInterstitialAdDelegate

// 광고 정보 수신 성공
- (void)didReceiveInterstitialAd:(CaulyInterstitialAd *)interstitialAd isChargeableAd:(BOOL)isChargeableAd {
    NSLog(@"didReceiveInterstitialAd");
    [_interstitialAd show]; 
    // [_interstitialAd show];를 호출하지 않으면 Interstitial AD가 보여지지 않음
}

// Interstitial 형태의 광고가 닫혔을 때
- (void)didCloseInterstitialAd:(CaulyInterstitialAd *)interstitialAd {
    NSLog(@"didCloseInterstitialAd");
    _interstitialAd = nil;
}

// Interstitial 형태의 광고가 보여지기 직전
- (void)willShowInterstitialAd:(CaulyInterstitialAd *)interstitialAd {
    NSLog(@"willShowInterstitialAd");
}

// Interstitial 형태의 광고가 화면에 표시되었을 때 (3.1.26 이상)
- (void)didShowInterstitialAd:(CaulyInterstitialAd *)interstitialAd {
    NSLog(@"didShowInterstitialAd");
}

// Interstitial 형태의 광고를 화면에 표시하지 못했을 때 (3.1.26 이상)
- (void)didFailToShowInterstitialAd:(CaulyInterstitialAd *)interstitialAd errorCode:(int)errorCode errorMsg:(NSString *)errorMsg {
    NSLog(@"didFailToShowInterstitialAd : %d(%@)", errorCode, errorMsg);
    _interstitialAd = nil;
}

// 광고 정보 수신 실패
- (void)didFailToReceiveInterstitialAd:(CaulyInterstitialAd *)interstitialAd errorCode:(int)errorCode errorMsg:(NSString *)errorMsg {
    NSLog(@"didFailToReceiveInterstitialAd : %d(%@)", errorCode, errorMsg);
    _interstitialAd = nil;
}

```
{% endtab %}
{% endtabs %}

{% hint style="info" %}
**전면 광고 콜백 순서 (3.1.26 이상)**

* 정상 표시: `willShowInterstitialAd:` → `didShowInterstitialAd:` → (광고 닫힘) `didCloseInterstitialAd:`
* 표시 실패: `didFailToShowInterstitialAd:` (errorCode -300). 이 경우 `didShowInterstitialAd:`와 `didCloseInterstitialAd:`는 호출되지 않습니다.
* `willShowInterstitialAd:`는 광고를 화면에 띄우기 **직전**에 호출됩니다. 광고 노출 시점 처리(화면 일시정지 등)는 `didShowInterstitialAd:`에서 하는 것을 권장합니다.
* `willShowInterstitialAd:`가 호출된 뒤에도 광고가 표시되지 않을 수 있습니다. 화면이 광고 표시를 거부하면 `didFailToShowInterstitialAd:`가, `willShowInterstitialAd:` 안이나 표시 도중에 `close`를 호출하면 `didShowInterstitialAd:` 없이 `didCloseInterstitialAd:`가 호출됩니다. `willShowInterstitialAd:`에서 멈춘 처리(일시정지 등)는 이 두 콜백에서도 풀어 주세요.
* `show`는 광고를 띄울 수 있는 화면(다른 화면을 띄우고 있지 않은 화면)에서 호출해 주세요. 표시할 수 없는 상태이면 `didFailToShowInterstitialAd:`가 호출되며, 받은 광고는 유지되므로 표시 가능한 화면에서 다시 `show`를 호출할 수 있습니다.
* 다른 전면 광고가 표시 중일 때, 또는 광고를 받기 전에 `show`를 호출하면 `didFailToShowInterstitialAd:`가 호출됩니다.
* 새 콜백은 선택(optional) 구현입니다. 구현하지 않아도 기존 코드는 그대로 동작합니다.
{% endhint %}
