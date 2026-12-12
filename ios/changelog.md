# 6. ChangeLog

## Version 3.1.26 (2026.12.12)

* 전면 광고 노출 콜백 추가
  * `didShowInterstitialAd:` : 광고가 실제로 화면에 표시된 뒤 호출
  * `didFailToShowInterstitialAd:errorCode:errorMsg:` : 광고를 화면에 표시하지 못한 경우 호출(errorCode -300)
* 보상형 광고 노출 콜백 추가 (`didShowRewardAd:`, `didFailToShowRewardAd:errorCode:errorMsg:`)
* 전면·보상형 광고를 표시하지 못한 경우의 처리 개선
  * 표시되지 않은 광고에 노출이 집계되던 문제 수정
  * 표시에 실패한 뒤 이후 광고 요청이 동작하지 않던 문제 수정
  * 광고 위에 랜딩 화면이 열린 상태에서 `close` 시 광고 화면이 남던 문제 수정
* 동작 변경
  * 다른 전면 광고가 표시 중일 때 `show` 호출 시 `didCloseInterstitialAd:` 대신 `didFailToShowInterstitialAd:` 호출
  * 광고를 받기 전에 `show` 호출 시 `didFailToShowInterstitialAd:` 호출 (기존에는 콜백 없음)
* HTML 소재 내 영상의 인라인·자동 재생 지원
* 안정성 개선

## Version 3.1.25 (2026.10.26)

* iPhone 폴더블(Duo) 디바이스 광고 표시 개선
* 배너 노출통지(didAdImpression) 콜백 추가
* AD ID 수집 불가 에러 코드 추가

## Version 3.1.24 (2026.09.18)

* 배너 광고 개선

## Version 3.1.23 (2026.09.04)

* Static Library(.a) 연동 방식 지원 중단
* 최소 지원 iOS 버전 13.0 상향
* 내부 광고 개선

## Version 3.1.22 (2026.01.12)

* Swift Package Manager 지원

