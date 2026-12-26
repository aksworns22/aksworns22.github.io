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

특정 함수 안에서 일어나는 **모든 읽기를 추적**하고, 그 상태 값 중 하나라도 변경되면 콜백을 실행하는 패턴은 매우 흔하기 때문에 이를 구현해 둔 `SnapshotStateObserver`라는 클래스가 있습니다.
- Compose 상태는 여기서 **명시적인 함수 호출 없이도 상태를 읽는 순간 옵저버를 등록할 수 있게** 도와줍니다!

#### **`observeReads`** 실행 흐름
1. **`observeReads(...)`를 호출하는 즉시 `block`이 1회 실행**
2. **상태가 변경되면 `onValueChangedForScope`(여기서는 `onChanged`) 콜백이 호출됩니다.**

### 중첩된 스냅샷

명시적으로 스냅샷을 만들지 않았더라도 **모든 코드는 실제로 스냅샷 안에서 실행됩니다.**

**중첩(nesting)**: 어떤 스냅샷의 `enter` 블록 안에서 `takeMutableSnapshot()`을 호출하면, 내부(inner) 스냅샷이 적용(`apply`)될 때 외부(outer) 스냅샷에만 적용됩니다. 그런 다음 변경 사항이 스냅샷 계층 구조를 따라 계속 위로 전파되어 루트(root) 스냅샷에 적용되려면, 외부 스냅샷도 차례로 적용되어야 합니다. 이 루트 스냅샷을 **"전역 스냅샷(global snapshot)"**이라고 부르며, 항상 열려 있습니다.

```kotlin
fun main() {  
    val dog = Dog()  
    dog.name.value = "Spot"  
    val outerSnapshot = Snapshot.takeMutableSnapshot()  
    println("initial name: ${dog.name.value}") // spot  
    outerSnapshot.enter {  
        dog.name.value = "Fido"  
        println("outer snapshot: ${dog.name.value}") // fido  
        val innerSnapshot = Snapshot.takeMutableSnapshot()  
        innerSnapshot.enter {  
            dog.name.value = "Fluffy"  
            println("innerSnapshot: ${dog.name.value}") // fluffy  
        }  
        println("before applying inner: ${dog.name.value}") // fido  
        innerSnapshot.apply().check()  
        println("after applying inner: ${dog.name.value}") // fluffy  
        innerSnapshot.dispose()  
    }  
    println("before applying outer: ${dog.name.value}") // spot  
    outerSnapshot.apply().check()  
    println("after applying outer: ${dog.name.value}") // fluffy  
    outerSnapshot.dispose()  
}
```


###  **전역 스냅샷**

전역 스냅샷은 스냅샷 트리의 루트에 자리한 가변 스냅샷입니다. 효력을 발휘하기 위해 적용(`apply`)해야 하는 일반 가변 스냅샷과 달리, 전역 스냅샷에는 "적용" 연산이 없습니다
- 대신 전역 스냅샷은 전진(advance) 시킬 수 있습니다. 전진시키는 것은 원자적으로 스냅샷을 적용하고 다시 여는 것과 비슷합니다.(마지막 전진 이후 전역 스냅샷에서 수정된 모든 스냅샷 상태 값에 대해 변경 알림이 발송됩니다.)

#### 전역 스냅샷을 전진시키는 세 가지 방법

1. **가변 스냅샷을 전역 스냅샷에 적용(`apply`)하기.**
2. **`Snapshot.notifyObjectsInitialized()` 호출하기.**
3. `Snapshot.sendApplyNotifications()` 호출하기.**
	- 2번과 비슷하지만 실제로 변경된 내용이 있을 때만 스냅샷을 전진시킵니다.
	- 이 함수는 첫 번째 경우, 즉 어떤 가변 스냅샷이든 전역 스냅샷에 적용될 때마다 암묵적으로 호출됩니다.

전역 스냅샷은 `takeMutableSnapshot` 호출로 생성되는 것이 아니므로 평소처럼 읽기/쓰기 옵저버를 전달할 수 없습니다. 대신 전역 스냅샷에서 상태 변경이 적용될 때 실행할 콜백을 등록하는 전용 함수인 `Snapshot.registerApplyObserver()`가 있습니다.

```kotlin
fun main() {
    val dog = Dog()
    Snapshot.registerApplyObserver { changedSet, snapshot ->
        if (dog.name in changedSet) println("dog name was changed")
    }
    println("before setting name")
    dog.name.value = "Spot"
    println("after setting name")
    println("before sending apply notifications")
    Snapshot.sendApplyNotifications()
    println("after sending apply notifications")
}
// 출력:
// before setting name
// after setting name
// before sending apply notifications
// dog name was changed
// after sending apply notifications
```

Compose 런타임은 전역 스냅샷 API를 사용하여 UI를 그리는 프레임(frame)들과 스냅샷을 조율합니다.

컴포지션 바깥에서 무언가가 스냅샷 상태 값을 변경하면(예: 클릭 같은 사용자 이벤트가 이벤트 핸들러를 호출해 상태를 변경하는 경우, 호출 시점이 중요합니다!), Compose 런타임은 다음 프레임이 그려지기 전에 `sendApplyNotifications` 호출이 실행되도록 예약합니다. 프레임을 생성할 시점이 되면 `sendApplyNotifications` 호출이 전역 스냅샷을 전진시키고 거기에 이루어진 변경 사항을 적용합니다. 이때 전역 스냅샷에서 발송된 변경 알림을 이용해 어떤 컴포저블을 리컴포지션해야 하는지 결정합니다. 그다음 Compose는 가변 스냅샷을 하나 생성해 그 스냅샷 안에서 해당 컴포저블들을 리컴포지션하고, 마지막으로 스냅샷을 적용합니다. 이 스냅샷 적용은 다시 전역 스냅샷을 전진시키며, 리컴포지션 중에 이루어진 모든 상태 변경 사항을 전역 스냅샷에서 실행 중인 코드(다른 스레드에서 실행 중인 코드 포함)에 보이게 만듭니다.

### **멀티스레딩과 전역 스냅샷**

전역 스냅샷은 멀티스레드 코드에 중요한 의미를 갖습니다. 

컴포지션 단계에서는 `LaunchedEffect`, `DisposableEffect`, `SideEffect`, `onClick` 등에 전달된 람다를 **"나중에 실행해 줘" 하고 등록만** 해 두고, 실제 람다 안의 코드는 컴포지션이 끝난 뒤(**컴포지션 바깥**)에 실행됩니다.

예를 들어 IO 디스패처의 `LaunchedEffect`에서 네트워크 호출을 수행한 뒤 그 응답으로 `MutableState`를 업데이트하는 상황을 생각해 봅시다.

스냅샷이 없다면 이는 위험한 일일 것입니다. 다른 스레드에서 해당 상태를 읽는 코드가 새 값을 즉시 보게 되고, 잘못된 타이밍에 값이 바뀌면 경쟁 상태(race condition)가 발생할 수 있기 때문입니다. 하지만 스냅샷에는 **"격리(isolation)"**라는 속성이 있습니다.
- 특정 스레드의 스냅샷 안에서는, 그 스냅샷이 적용되기 전까지 다른 스레드에서 상태 값에 가한 어떤 변경도 보이지 않습니다.

데이터베이스 용어로 표현하자면, 스냅샷 시스템은 일관성(consistency) 대신 가용성(availability)을 선택하는 트레이드오프를 취합니다.

### **충돌하는 스냅샷 쓰기**

```kotlin
package org.example  
  
import androidx.compose.runtime.MutableState  
import androidx.compose.runtime.mutableStateOf  
import androidx.compose.runtime.snapshots.Snapshot  
  
fun main() {  
    val dog = Dog()  
    dog.name.value = "Spot"  
    val snapshot1 = Snapshot.takeMutableSnapshot()  
    val snapshot2 = Snapshot.takeMutableSnapshot()  
  
    println(dog.name.value)  
    snapshot1.enter {  
        dog.name.value = "Fido"  
        println("in snapshot1: ${dog.name.value}")  
    }  
  
    println(dog.name.value)  
  
    snapshot2.enter {  
        dog.name.value = "Fluffy"  
        println("in snapshot2: ${dog.name.value}")  
    }  
  
    println("before applying: " + dog.name.value) // Spot  
    println(snapshot1.apply()) // SnapshotApplyResult$Success  
    println("after applying 1: " + dog.name.value) // Fido  
    println(snapshot2.apply()) // SnapshotApplyResult$Failure  
    println("after applying 2: " + dog.name.value) // Fido  
    snapshot1.dispose()  
    snapshot2.dispose()  
}
```

두 번째 스냅샷을 적용한 뒤에도 이름은 `"Fluffy"`가 아니라 여전히 `"Fido"`입니다. 무슨 일이 일어난 것인지 이해하려면 `apply()` 메서드를 자세히 살펴보아야 합니다.

`apply` 메서드는 `SnapshotApplyResult`타입의 값을 반환합니다.
- `SnapshotApplyResult`: `Success` 또는 `Failure`가 될 수 있는 sealed class

`apply()` 호출 주변에 출력문을 추가해 보면 첫 번째는 성공하지만 두 번째는 실패하는 것을 볼 수 있습니다. 그 이유는 두 업데이트 사이에 **해결할 수 없는 충돌(unresolvable conflict)**이 발생했기 때문입니다.

두 스냅샷 모두 같은 초기 값(`"Spot"`)을 기준으로 같은 `name` 값을 변경하려고 했습니다. 두 번째 스냅샷은 이름이 `"Spot"`인 상태에서 실행되었기 때문에, 스냅샷 시스템은 새 값인 `"Fluffy"`가 여전히 유효한지 단정할 수 없습니다. 따라서 새 스냅샷을 기준으로 `enter` 블록을 다시 실행하거나, 이름들을 어떻게 병합(merge)할지 명시적으로 알려주어야 합니다.

사실 Compose에는 병합 충돌을 해결하기 위한 API가 있습니다! `mutableStateOf()`는 선택적 매개변수로 [`SnapshotMutationPolicy`](https://developer.android.com/reference/kotlin/androidx/compose/runtime/SnapshotMutationPolicy?ref=blog.zachklipp.com)를 받습니다. 이 정책은 특정 타입의 두 값을 어떻게 비교할지(`equivalent`)와 충돌을 어떻게 해결할지(`merge`)를 모두 정의합니다.

**_기본 정책 중 어느 것도 쓰기 충돌을 해결해 주지 않습니다_**
- **`structuralEqualityPolicy`** – 객체의 `equals` 메서드(`==`)를 사용해 비교합니다.
- **`referentialEqualityPolicy`** – 객체의 참조(`===`)를 사용해 비교합니다.
- **`neverEqualPolicy`** – 모든 객체를 서로 다른 것으로 취급합니다.

#### 충돌을 해결하는 예시

```kotlin
fun main() {  
    val dog = Dog()  
    dog.name.value = "Spot"  
    val snapshot1 = Snapshot.takeMutableSnapshot()  
    val snapshot2 = Snapshot.takeMutableSnapshot()  
  
    println(dog.name.value)  
    snapshot1.enter {  
        dog.name.value = "Fido"  
        println("in snapshot1: ${dog.name.value}")  
    }  
  
    println(dog.name.value)  
  
    snapshot2.enter {  
        dog.name.value = "Fluffy"  
        println("in snapshot2: ${dog.name.value}")  
    }  
  
    println("before applying: " + dog.name.value) // Spot  
    println(snapshot1.apply()) // SnapshotApplyResult$Success  
    println("after applying 1: " + dog.name.value) // Fido  
    println(snapshot2.apply()) // SnapshotApplyResult$Success  
    println("after applying 2: " + dog.name.value) // Fluffy, briefly known as Fido, originally known as Spot  
    snapshot1.dispose()  
    snapshot2.dispose()  
}
```
### 결론
Compose의 스냅샷 시스템은 Compose 설계의 핵심 기능들을 뒷받침합니다.
- **반응성(Reactivity):** 상태를 다루는 코드가 항상 자동으로 최신 상태를 유지합니다.
- **격리성(Isolation):** 상태를 다루는 코드가 다른 스레드에서 실행 중인 코드에 의해 밑바탕의 상태가 갑자기 바뀌어 버릴 걱정 없이 작업을 수행할 수 있습니다.

스냅샷 시스템은 내부적으로 오래전부터 존재해 온 Java의 표준 개념인 `ThreadLocal`을 사용합니다.
