---
description: Cauly Android Library ChangeLog
---

# 6. ChangeLog

## Version 3.5.50 (2026.12.29)

* 보상형 광고 보상 지급 처리 개선

## Version 3.5.49 (2026.12.03)

* 네이티브 광고 미리 받기(preload) 안정성 개선
* 네이티브 광고 유효시간 확인(isExpired) 추가
* 네이티브 광고 AdMob 커스텀 이벤트 연동 API 추가
* 네이티브 광고 클릭 처리 개선
* 전면·보상형 광고 전체 화면 표시 개선
* 전면 광고 노출 결과 콜백(onShowInterstitialAd, onFailedToShowInterstitialAd) 추가
* 보상형 광고 fullsite 소재 클릭 시 광고가 닫혀 보상되지 않던 현상 개선
* 보상형 광고를 받은 화면이 종료된 뒤 표시할 때 앱이 종료되던 현상 개선(표시 실패 콜백 202)
* 종료 광고 첫 요청이 처리되지 않던 현상 개선
* 인앱 랜딩에서 앱 링크를 열 수 없을 때 외부 브라우저로 이동하도록 개선
* preload 배너 노출 집계 개선

## Version 3.5.48 (2026.11.02)

* 개선된 네이티브 광고 인터페이스 추가 (CaulyNativeAdLoader, 템플릿 SMALL / MEDIUM)
* 기존 네이티브 인터페이스 Deprecated

## Version 3.5.47 (2026.10.21)

* 보상형 광고 SSV API 추가 (userId, customData 추가)
* AD ID 수집 불가 에러 코드 추가
* 배너 노출통지(onAdImpression) 콜백 추가

## Version 3.5.46 (2026.07.24)

* 내부 광고 개선&#x20;

## Version 3.5.45 (2026.06.11)

* preload 배너 개선&#x20;

## Version 3.5.44 (2026.05.21)

* preload 배너 개선

## Version 3.5.43 (2026.03.12)

* 내부 광고 개선

## Version 3.5.42 (2026.01.26)

* 화면 off시 광고 요청 옵션 추가
* 잠금 화면에서 광고 요청 옵션 추가

## Version 3.5.41 (2025.11.06)

* 내부 광고 개선

## Version 3.5.40 (2025.09.19)

* 내부 광고 개선

## Version 3.5.39 (2025.06.25)

* 내부 광고 개선

## Version 3.5.38 (2025.06.17)

* Android 15 디바이스 전면 표시 개선

## Version 3.5.37 (2025.05.28)

* 내부 광고 개선

## Version 3.5.36 (2025.04.28)

* 전면 광고 표시 로직 개선

## Version 3.5.35 (2025.02.13)

* 모든 광고 유형 onClickAd 이벤트 리스너 추가
* 전면 광고 onCloseAd 이벤트 처리 로직 개선

## Version 3.5.34 (2025.01.10)

* Minimum SDK Version 21 하향
* Target API Level 34 지원
* SDK Maven Repository 변경: S3 → GitHub Packages
