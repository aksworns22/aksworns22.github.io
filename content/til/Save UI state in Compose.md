---
title: Save UI state in Compose
date: 2026-12-17
draft: false
description: Save UI state in Compose 학습
tags:
  - android
  - state
  - compose
categories: 컴포즈
---
모든 Android 앱은 액티비티 또는 프로세스 재생성으로 인해 UI 상태를 잃을 수 있습니다.

- 구성 변경(configuration change)
- 시스템에 의한 프로세스 종료: 앱이 백그라운드에 있을 때 기기가 다른 프로세스에서 사용할 리소스(예: 메모리)를 확보하기 위해 프로세스를 종료합니다.

이러한 이벤트 이후에도 상태를 유지하는 것은 긍정적인 사용자 경험을 위해 필수적입니다.

권장사항으로, 최소한 사용자 입력과 내비게이션 관련 상태는 보존해야 합니다.

- 예를 들어 목록의 스크롤 위치, 사용자가 상세 정보를 보려는 항목의 ID, 선택 중인 사용자 환경설정, 텍스트 필드의 입력 내용 등이 이에 해당합니다.

### UI 로직

상태가 컴포저블 함수나 컴포지션(Composition) 범위에 속하는 일반 상태 홀더 클래스 등 UI에 호이스팅되어 있다면, `rememberSaveable`을 사용하여 액티비티 및 프로세스 재생성 시에도 상태를 유지할 수 있습니다.

`rememberSaveable` 은 내부적으로 Bundle을 활용합니다.

#### 상태 복원 확인

액티비티나 프로세스가 재생성될 때, `StateRestorationTester` 를 통해 Compose 요소에서 `rememberSaveable`로 저장한 상태가 올바르게 복원되는지 검증할 수 있습니다.

### 비즈니스 로직

 `ViewModel` 인스턴스는 구성변경에는 살아남지만 시스템에 의한 프로세스 종료에서는 살아남지 못합니다.

- 유지하기 위해서는 SavedStateHandle API가 포함된 Saved State module for ViewModel을 사용하세요.

### 요약

| 이벤트             | UI 로직              | `ViewModel`의 비즈니스 로직 |
| --------------- | ------------------ | -------------------- |
| 구성 변경           | `rememberSaveable` | 자동                   |
| 시스템에 의한 프로세스 종료 | `rememberSaveable` | `SavedStateHandle`   |

번들 API(`rememberSaveable` 및 `SavedStateHandle`)는 소량의 UI 상태를 저장하는 데 사용해야 합니다.