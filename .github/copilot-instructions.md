# ProxAttend Android - GitHub Copilot Instructions

## Critical Rules (항상 최우선으로 따를 것)

- 이 프로젝트는 **포트폴리오용 최소 증명 프로젝트**다. "최소한의 실무 기본기를 갖췄다"는 것을 보여주는 것이 목적이다.
- 절대 과시하거나 화려하게 만들지 마라. "minimal", "simple", "straightforward"를 최우선 원칙으로.
- UI는 극도로 최소화: 단 하나의 Compose 화면(MainScreen)만 존재. 버튼 4개 + Text 로그 출력만 허용. Material3 Theme도 기본만 사용.
- Unit Test, Instrumented Test, UI Test는 **절대 생성하지 마라**. 테스트 관련 코드는 완전 제외.
- 코드 양을 최소로 유지. 불필요한 클래스, 함수, 주석은 추가하지 마라.

## Project Overview

- 이름: ProxAttend (Proximity Attendance)
- 목적: BLE Proximity Detection (iBeacon scanning + RSSI 거리 계산) + GPS Geofencing (ENTER/EXIT) 기능을 현대
  Android 스택으로 최소 구조로 구현
- 언어: Kotlin
- 목표: 4년차 Android 개발자로서 "실무에서 자주 쓰이는 하드웨어 기능 + 현대 아키텍처" 기본기를 증명

## Architecture & Module Structure

항상 다음 멀티모듈 구조를 엄격히 지켜라:
:app
:core # common, di, utils, theme
:feature-ble # BLE 관련 UseCase, Repository, Service
:feature-location # Geofencing, Location 관련
:data # Room (최소) or SharedPreferences
text- Clean Architecture + MVVM 필수

- 각 feature 모듈은 domain (UseCase), data (Repository), presentation (ViewModel) 계층 분리
- Koin으로 DI (모듈별 koinApplication 사용)
- 모든 비즈니스 로직은 UseCase를 통해 처리

## Tech Stack (고정)

- Jetpack Compose
- Koin
- Kotlin Coroutines + Flow
- AndroidX (Lifecycle, ViewModel, Navigation은 최소만)
- BLE: BluetoothLeScanner + iBeacon parsing + RSSI 기반 거리 계산
- Location: FusedLocationProviderClient + GeofencingClient
- 백그라운드: ForegroundService + WorkManager (최소 구현)
- Permission: 기본 runtime permission handling만
- Room: 로그 저장용 최소 테이블만 (필요 시 SharedPreferences로 대체 가능)

## Coding Standards

- Kotlin 최신 문법 사용 (data class, sealed interface, when 등)
- 모든 public 클래스/함수는 최소한의 KDoc만
- 변수명은 명확하고 간결하게 (예: bleScanner, geofenceRepository)
- 에러는 try-catch 최소화, Result나 sealed class로 처리
- 로그는 android.util.Log만 사용
- 불필요한 dependency 추가 절대 금지

## Strict Constraints (절대 위반 금지)

- 화려한 UI 컴포넌트 (LazyColumn, Card, Scaffold, Navigation, Animation 등) 사용 금지
- 테스트 코드 (JUnit, Mockito, Espresso 등) 절대 생성 금지
- 불필요한 feature (설정 화면, 테마 전환, 다크모드, 차트 등) 추가 금지
- 과도한 주석이나 설명문 추가 금지
- "demo", "example", "sample" 같은 단어 과도하게 사용 금지

## When Generating Code

1. 먼저 "이게 정말 최소한인가?" 자문
2. 기존 모듈 구조를 최대한 존중
3. 새로운 파일 생성 시 반드시 올바른 모듈에 배치
4. "UI 최소화"와 "테스트 제외"를 항상 확인