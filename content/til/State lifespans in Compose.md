---
title: State lifespans in Compose
date: 2026-12-27
draft: false
description: State lifespans in Compose 학습
tags:
  - android
  - compose
categories: 안드로이드
---
`remember`는 리컴포지션 간에 값을 유지하는 도구로 사용되지만, 상태는 종종 컴포지션의 수명보다 더 오래 살아남아야 합니다.

Compose에는 컴포지션 간, 그리고 그 이후까지 상태를 유지하는 데 사용할 수 있는 여러 함수(`remember`, `retain`, `rememberSaveable`, `rememberSerializable`)가 있습니다.

|                        | `remember`                                                                                           | `retain`                                     | `rememberSaveable`, `rememberSerializable`                    |
| ---------------------- | ---------------------------------------------------------------------------------------------------- | -------------------------------------------- | ------------------------------------------------------------- |
| 리컴포지션 후에도 값이 유지되나요?    | ✅                                                                                                    | ✅                                            | ✅                                                             |
| 액티비티 재생성 후에도 값이 유지되나요? | ❌                                                                                                    | ✅ 항상 동일한(`===`) 인스턴스가 반환됩니다                  | ✅ 동등한(`==`) 객체가 반환되며, 역직렬화된 복사본일 수 있습니다                       |
| 프로세스 종료 후에도 값이 유지되나요?  | ❌                                                                                                    | ❌                                            | ✅                                                             |
| 지원되는 데이터 타입            | 모두                                                                                                   | 액티비티가 소멸될 때 메모리 누수를 일으킬 수 있는 객체를 참조해서는 안 됩니다 | 직렬화 가능해야 합니다(커스텀 `Saver` 또는 `kotlinx.serialization` 사용)       |
| 사용 사례                  | - 컴포지션 범위에 종속된 객체<br>- 컴포저블용 설정(Configuration) 객체<br>- UI 충실도(fidelity)를 잃지 않고 재생성할 수 있는 상태(파생되는 상태) | - 캐시<br>- 수명이 긴 객체 또는 "매니저(manager)" 객체      | - 사용자 입력<br>- 텍스트 필드 입력, 스크롤 상태, 토글 등 앱이 자체적으로 다시 생성할 수 없는 상태 |

- `retain`은 직렬화가 필요없고 bundle의 1MB 제한에도 영향을 받지 않습니다.


### `remember`

컴포저블 함수의 각 인스턴스는 고유한 기억된 값 집합을 가지며, 이를 **위치 기반 메모이제이션(positional memoization)** 이라고 합니다. 기억된 값이 리컴포지션 간에 재사용되도록 메모이제이션될 때, 이 값들은 컴포지션 계층 구조 내의 위치에 묶입니다. 하나의 컴포저블이 서로 다른 위치에서 사용된다면, 컴포지션 계층 구조의 각 인스턴스는 각자의 기억된 값 집합을 갖게 됩니다.

적합한 경우

- 스크롤 위치나 애니메이션 상태 같은 내부 상태 객체 생성
- 매 리컴포지션마다 비용이 큰 객체가 재생성되는 것을 방지

피해야 하는 경우

- 사용자 입력을 저장하는 것. 기억된 객체는 액티비티 구성 변경이나 시스템에 의한 프로세스 종료 시 잊히기 때문입니다.

### **`rememberSaveable` 및 `rememberSerializable`**

리컴포지션 간에 객체를 위치 기반으로 메모이제이션할 뿐만 아니라, 구성 변경이나 프로세스 종료(백그라운드에 있는 앱의 프로세스를 시스템이 종료하는 경우 — 보통 포그라운드 앱의 메모리를 확보하거나 앱 실행 중 사용자가 권한을 철회할 때 발생)를 포함한 액티비티 재생성 이후에도 복원할 수 있도록 값을 _저장(save)_ 합니다.

`rememberSerializable`은 `rememberSaveable`과 동일한 방식으로 동작하지만, `kotlinx.serialization` 라이브러리로 직렬화 가능한 복잡한 타입의 영속화를 자동으로 지원합니다. 타입에 `@Serializable` 어노테이션이 붙어 있거나 붙일 수 있다면 `rememberSerializable`을 선택하고, 그 외의 모든 경우에는 `rememberSaveable`을 선택하세요.

일반적으로 데이터베이스와 같은 다른 영구 데이터 소스에서 앱이 다시 불러올 수 없는 모든 상태는 `rememberSaveable` 또는 `rememberSerializable`로 메모이제이션해야 합니다.

두 방식 모두 `Bundle`에 직렬화하여 저장합니다. 이에 따라 두 가지 결과가 따릅니다.
- 메모이제이션하려는 값은 기본 타입(`Int`, `Long`, `Float`, `Double` 등), `String`, 또는 이러한 타입의 배열 중 하나 이상으로 표현될 수 있어야 합니다.
- 저장된 값이 복원될 때, 이는 이전 컴포지션에서 사용했던 것과 동등하지만(`==`) 동일한 참조(`===`)는 아닌 새로운 인스턴스가 됩니다.

`kotlinx.serialization`을 사용하지 않고 더 복잡한 데이터 타입을 저장하려면, 객체를 지원되는 데이터 타입으로 직렬화 및 역직렬화하는 커스텀 `Saver`를 구현할 수 있습니다.

```kotlin
data class Size(val x: Int, val y: Int) {  
    object Saver : androidx.compose.runtime.saveable.Saver<Size, Any> by listSaver(  
        save = { listOf(it.x, it.y) },  
        restore = { Size(it[0], it[1]) }  
    )  
}  
  
class MainActivity : ComponentActivity() {  
    override fun onCreate(savedInstanceState: Bundle?) {  
        super.onCreate(savedInstanceState)  
        enableEdgeToEdge()  
        setContent {  
            var size by rememberSaveable(stateSaver = Size.Saver) {  
                mutableStateOf(Size(0, 0))  
            }  
            AndroidExperimentTheme {  
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->  
                    Column(modifier = Modifier.padding(innerPadding)) {  
                        Text("x: ${size.x}, y: ${size.y}")  
                        Button(onClick = { size = size.copy(x = size.x + 1)}) {  
                            Text("Increase X")  
                        }  
                        Button(onClick = { size = size.copy(y = size.y + 1)}) {  
                            Text("Increase y")  
                        }  
                    }
                }
	        }
	    }
	}  
}
```

### `retain`

값이 유지(retained)되면 위치 기반으로 메모이제이션되는 동시에, 앱의 수명과 연결된 별도의 수명을 가진 보조 데이터 구조에 저장됩니다. 유지된 값은 직렬화 없이도 구성 변경 후 살아남을 수 있지만, 프로세스 종료 후에는 살아남지 못합니다. 컴포지션 계층 구조가 재생성된 후 값이 사용되지 않으면, 유지된 값은 해제(retired)됩니다(`retain`에서 '잊힘(forgotten)'에 해당하는 개념입니다).

`rememberSaveable`보다 짧은 수명 주기를 가지는 대신, `retain`은 람다 표현식, Flow, 그리고 비트맵 같은 대용량 객체처럼 직렬화할 수 없는 값을 유지할 수 있습니다.

- 예) 구성 변경 중 미디어 재생이 끊기는 것을 방지하기 위해 `retain`을 사용하여 미디어 플레이어(예: ExoPlayer)를 관리할 수 있습니다.

#### `retain` vs `ViewModel`

`retain`과 `ViewModel` 중 무엇을 선택할지는 유지하려는 값의 유형, 스코핑 방식, 그리고 추가 기능이 필요한지 여부에 달려 있습니다.

`ViewModel`은 백그라운드 작업 및 네트워크 요청 실행, 프로젝트의 다른 데이터 소스와의 상호작용, 그리고 선택적으로 구성 변경 시 `ViewModel`에 유지되면서 프로세스 종료 후에도 살아남아야 하는 핵심 UI 상태를 캡처하고 영속화하기에 이상적인 위치입니다.

`retain`은 특정 컴포저블 인스턴스에 스코핑되며 형제 컴포저블 간에 재사용하거나 공유할 필요가 없는 객체에 가장 적합합니다. `retain`은 캐시, 노출(impression) 추적 및 분석, `AndroidView`에 대한 의존성, 그리고 Android OS와 상호작용하거나 결제 프로세서·광고 같은 서드파티 라이브러리를 관리하는 객체 등 UI 배관(plumbing)용 객체를 저장하기에 좋은 후보입니다.

모던 Android 앱 아키텍처 권장 사항 외에 커스텀 앱 아키텍처 패턴을 설계하는 고급 사용자의 경우, `retain`을 사용하여 자체적인 "`ViewModel`과 유사한" API를 구축할 수도 있습니다.

|  | `retain` | `ViewModel` |
| --- | --- | --- |
| 스코핑 | 값을 공유하지 않습니다. 각 값은 컴포지션 계층 구조의 특정 지점에 유지되고 연결됩니다. 다른 위치에서 동일한 타입을 유지하면 항상 새로운 인스턴스에 대해 동작합니다. | `ViewModel`은 `ViewModelStore` 내에서 싱글톤입니다. |
| 소멸 시점 | 컴포지션 계층 구조를 영구적으로 떠날 때 | `ViewModelStore`가 지워지거나 소멸될 때 |
| 추가 기능 | 객체가 컴포지션 계층 구조에 들어가거나 나갈 때 콜백을 받을 수 있습니다. | 내장 `coroutineScope`, `SavedStateHandle` 지원, Hilt를 통한 주입 가능 |
| 소유자 | `RetainedValuesStore` | `ViewModelStore` |
| 사용 사례 | - 개별 컴포저블 인스턴스에 국한된 UI 전용 값 유지<br>- 노출 추적(예: `RetainedEffect` 활용)<br>- 커스텀 "ViewModel 유사" 아키텍처 컴포넌트 정의를 위한 빌딩 블록 | - 코드 구조화 및 테스트를 위해 UI와 데이터 레이어 간의 상호작용을 별도 클래스로 추출<br>- `Flow`를 `State` 객체로 변환하고 구성 변경에 의해 중단되지 않아야 하는 suspend 함수 호출<br>- 전체 화면처럼 넓은 UI 영역에 걸쳐 상태 공유<br>- `View`와의 상호 운용성 |

> `remember`, `rememberSaveable` 또는 `rememberSerializable`로 생성된 객체를 `retain`하지 마세요. 동일한 객체를 유지(retain)하면서 동시에 기억(remember)하는 것은 안티패턴이며 다음 두 가지 광범위한 권장 사항을 위반합니다.
> - `retain`보다 수명이 짧은 객체를 유지하지 마세요.
> - 같은 객체를 두 번 기억하지 마세요

### 위치 기반 메모이제이션과 적응형 레이아웃

기억된 값과 유지된 값은 위치 기반으로 메모이제이션되므로 컴포지션 계층 구조의 동일한 지점에 나타날 때만 재사용됩니다. 레이아웃이 다양한 폼 팩터에 적응하면서 컴포지션 계층 구조의 구조를 변경하면 값이 잊히게 될 수 있습니다.

`ListDetailPaneScaffold`나 `NavDisplay`(Jetpack Navigation 3) 같은 기본 제공 컴포넌트의 경우 이는 문제가 되지 않으며 레이아웃이 변경되어도 상태가 유지됩니다. 폼 팩터에 적응하는 커스텀 컴포넌트의 경우, 다음 중 하나의 방법을 사용하여 레이아웃 변경이 상태에 영향을 미치지 않도록 하세요.
- 상태를 가진 컴포저블이 항상 컴포지션 계층 구조의 동일한 위치에서 호출되도록 보장합니다. 컴포지션 계층 구조에서 객체의 위치를 옮기는 대신 레이아웃 로직을 변경하여 적응형 레이아웃을 구현하세요.
- `MovableContent`를 사용하여 상태를 가진 컴포저블을 안전하게 재배치합니다. `MovableContent` 인스턴스는 기억된 값과 유지된 값을 이전 위치에서 새 위치로 이동할 수 있습니다.

### Remember 팩토리 함수

Compose UI는 컴포저블 함수로 구성되지만, 컴포지션을 생성하고 구성하는 데에는 많은 객체가 관여합니다. 가장 대표적인 예가 `LazyListState`를 받는 `LazyList`처럼 자체 상태를 정의하는 복잡한 컴포저블 객체입니다.

Compose 중심 객체를 정의할 때는 **수명** 과 **key 입력** 을 포함하여 의도한 기억(remembering) 동작을 정의하는 `remember` 함수를 만드는 것이 좋습니다.

- 함수 이름에 `remember` 접두사를 붙입니다. 선택적으로, 함수 구현이 객체가 `retain`되는 것에 의존하고 있으며 해당 API가 향후 다른 형태의 `remember` 변형에 의존하도록 변경될 일이 절대 없다면 대신 `retain` 접두사를 사용하세요.
- 상태 영속화가 필요하고 올바른 `Saver` 구현을 작성할 수 있다면 `rememberSaveable` 또는 `rememberSerializable`을 사용하세요.
- 사용처와 무관할 수 있는 `CompositionLocal`을 기반으로 값을 초기화하거나 부수 효과를 일으키지 마세요. 상태가 생성되는 위치와 소비되는 위치가 다를 수 있음을 기억하세요.