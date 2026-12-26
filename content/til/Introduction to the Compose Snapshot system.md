---
title: Introduction to the Compose Snapshot system
date: 2026-12-26
draft: false
description: Introduction to the Compose Snapshot system 학습
tags:
  - compose
categories: 컴포즈
---
### **Compose의 상태 (State in Compose)**

상태를 보관하기 위해 스냅샷 상태 객체를 사용하는 주된 이유

1. 상태가 변경될 때 컴포저블이 자동으로 업데이트되도록 하기 위함
2. 서로 다른 스레드(예: `LaunchedEffect` 등)에서 일어나는 컴포저블 상태 변경을 적절히 격리하여 경쟁 상태(race condition) 없이 안전하게 수행하기 위함

저수준 빌딩 블록들이 어떻게 동작하는지 알아두면 고수준 API들의 동작을 더 잘 추론할 수 있고, 나중에 Compose 소스 코드를 읽어볼 필요나 마음이 생겼을 때 훨씬 수월하게 접근할 수 있습니다.

### **"스냅샷(Snapshot)"**

`Snapshot`은 비디오 게임의 세이브 포인트(save point)와 매우 비슷합니다. 즉, **특정 시점의 프로그램 전체 상태**를 나타냅니다.

`takeSnapshot()`은 프로그램 내 어디서 생성되고 설정되었든 상관없이 **모든** 상태 값의 스냅샷을 찍는다는 점을 기억하세요. `enter` 함수는 호출 스택(call stack)이 아무리 깊더라도 그 함수 안에서 실행되는 모든 코드에 대해 일시적으로 스냅샷 상태를 복원합니다.

```kotlin
fun main() {
    val dog = Dog()
    dog.name.value = "Spot"
    val snapshot = Snapshot.takeSnapshot()
    dog.name.value = "Fido"

    println(dog.name.value)
    snapshot.enter {
        println(dog.name.value)
    }
    println(dog.name.value)
}
// 출력:
// Fido
// Spot
// Fido
```

`takeSnapshot()`으로 생성한 스냅샷은 읽기 전용(read-only)입니다. `enter` 블록 안에서 스냅샷에 저장된 값을 읽을 수는 있지만, 쓸 수는 없습니다. 가변 스냅샷을 만들려면 다른 함수인 `takeMutableSnapshot()`이 필요합니다. 적용(apply)까지 해야 실제 변경됩니다.

```kotlin
fun main() {
    val dog = Dog()
    dog.name.value = "Spot"
    val snapshot = Snapshot.takeMutableSnapshot()
    println(dog.name.value)
    snapshot.enter {
        dog.name.value = "Fido"
        println(dog.name.value)
    }
    println(dog.name.value)
    snapshot.apply()
    println(dog.name.value)
}
// 출력:
// Spot
// Fido
// Spot
// Fido
```

스냅샷을 적용하는 패턴은 너무 자주 쓰이기 때문에 보일러플레이트를 대신 처리해 주는 헬퍼 함수인 `Snapshot.withMutableSnapshot()`이 제공됩니다.

### **읽기와 쓰기 추적하기 (Tracking reads and writes)**

옵저버 패턴으로 상태 변경을 관찰하는 과정은 두 단계로 나뉩니다. 

1. 상태에 의존하는 코드가 변경 리스너를 등록합니다.
2. 값이 변경되면 등록된 모든 리스너에게 알림을 보냅니다.

사실 `takeMutableSnapshot()` 함수에는 두 개의 선택적 매개변수가 있습니다. 바로 "읽기 옵저버(read observer)"와 "쓰기 옵저버(write observer)"입니다. 둘 다 단순한 `(Any) -> Unit` 함수로, `enter` 블록 내부에서 스냅샷 상태 값을 읽거나 쓸 때마다 각각 호출됩니다.

스냅샷의 또 다른 장점은 **호출 스택의 얼마나 깊은 곳에서 발생하든 상태 읽기가 관찰된다**는 점입니다.

상태 값에 이전과 같은 값을 설정하면 그 값에 대해서는 변경이 기록되지 않습니다. 어떤 값들을 "같다"고 볼지 정의하는 로직은 정책(policy)을 통해 커스터마이징할 수 있다.

#### **SnapshotStateObserver**