---
title: Jetpack Compose의 3단계
date: 2026-12-07
draft: false
description: Jetpack Compose의 3단계 학습
tags:
  - compose
  - android
categories: 컴포즈
---
### 프레임의 3단계

![컴포즈의 주요 3단계](https://velog.velcdn.com/images/aksworns22/post/3b90a106-cc0d-4496-a18e-845077cb23a6/image.png)

1. Composition(컴포지션): 어떤 UI를 보여줄 지 결정합니다.
    - Composable 실행하고 UI에 대한 설명을 만듭니다.
2. Layout(레이아웃): UI를 어디에 위치할 지 결정합니다.
    - 측정과 배치 단계로 나뉩니다.
3. Drawing(드로잉): UI를 어떻게 렌더링할 지 정합니다.

개념적으로는 매 프레임마다 모든 단계가 실행되지만, 실제로는 UI를 업데이트하는데 필요한 최소한의 작업만 수행합니다. 이러한 최적화가 가능한 이유는 컴포즈가 각 단계에서 일어나는 **State Reads(상태 읽기)** 를 추적하기 때문입니다.

### Composition(컴포지션)

[컴포지션 영상](https://developer.android.com/static/develop/ui/compose/images/composition.mp4)

컴포지션 단계에서 컴포즈 런타임은 컴포저블 함수를 실행하고 UI 트리를 만듭니다.

- UI 트리는 다음 단계들에 필요한 정보를 모두 담은 레이아웃 노드로 구성됩니다.

### Layout(레이아웃)

[레이아웃 영상](https://developer.android.com/static/develop/ui/compose/images/layout.mp4)

컴포즈는 컴포지션 단계에서 만든 UI 트리를 입력으로 사용합니다.

레이아웃 단계에서는 다음 3단계 알고리즘으로 트리를 순회합니다.

- 깊이 우선 탐색으로 동작합니다.
1. Measure children: 자식이 있으면 노드가 자식을 측정합니다.
2. Decide own size: 측정 결과를 토대로 노드가 자신의 크기를 정합니다.
3. Place children: 각 자식 노드를 노드 자신의 위치를 기준으로 배치합니다.

레이아웃 단계를 마치면 레이아웃 노드는 다음을 가지게 됩니다.

- 정해진 width, height
- 그려질 위치인 x,y 좌표

### Drawing(드로잉)

[드로잉 영상](https://developer.android.com/static/develop/ui/compose/images/drawing-ui-tree.mp4)

- 깊이 우선 탐색(Pre-order)으로 동작합니다.

### State Reads(상태 읽기)

![상태 읽기 요약](https://developer.android.com/static/develop/ui/compose/images/phases-state-read-draw.svg)

> 컴포즈는 세 가지 주요 단계가 있고 각 단계 안에서 어떤 상태를 읽었는지 추적합니다.
> 
- 중요한 것은 상태를 언제, 어디서 읽는지뿐입니다.

State를 읽으면(`.value` 혹은 프로퍼티 위임 방식) 컴포즈는 읽는 당시 무엇을 하고 있었는 지 자동으로 추적합니다.

컴포즈는 각 단계에서 상태 value의 변화와 재시작 범위를 추적합니다.

- restart scope(재시작 범위): 읽은 상태가 바뀌었을 때 다시 실행될 수 있는 코드 블록

#### Composition(컴포지션)

컴포저블에서 상태를 읽으면 컴포지션과 경우에 따라 이후 단계에 영향을 줍니다

```kotlin
var padding by remember { mutableStateOf(8.dp) }
Text(
    text = "Hello",
    // padding 상태는 modifier를 만들 때 컴포지션 단계에서 읽힙니다.
    // 즉 padding이 바뀌면 리컴포지션이 일어납니다.
    modifier = Modifier.padding(padding)
)
```

#### Layout(레이아웃)

> 측정 단계와 배치 단계는 재시작 범위가 서로 분리되어 있습니다
> 
- 배치 단계에서 상태를 읽어도 그 앞의 측정 단계가 다시 실행되지는 않습니다.

측정 단계

- `Layout` 컴포저블에 전달한 `measure` 람다
- `LayoutModifier` 인터페이스의 `MeasureScope.measure` 메서드 등

배치 단계

- layout 함수의 placement 블록
- `Modifier.offset { ... }`의 람다 블록 등

이 두 단계에서 상태를 읽으면 레이아웃과 경우에 따라 그리기 단계에 영향을 줍니다.

#### Drawing(드로잉)

그리기 코드 안에서 상태를 읽으면 그리기 단계에 영향을 줍니다.

- `Canvas()`
- `Modifier.drawBehind`
- `Modifier.drawWithContent`

### 상태 읽기 최적화

#### Before

아래 예시는 `listState.firstVisibleItemScrollOffset`을 컴포지션 단계에서 읽는다.

- 최적이 아닌 이유: 스크롤이 있을 때마다 콘텐츠가 다시 평가, 측정, 배치, 그려지기 때문입니다.

> 표시되는 콘텐츠는 그대로이고 위치만 바뀌었는데도 스크롤마다 Compose 단계가 실행됩니다. 상태 읽기를 최적화하면 레이아웃 단계만 다시 실행되게 할 수 있습니다.
> 

```kotlin
Box {
    val listState = rememberLazyListState()

    Image(
        // ...
        // 최적이 아닌 구현!
        Modifier.offset(
            with(LocalDensity.current) {
                // 컴포지션에서 firstVisibleItemScrollOffset 상태를 읽음
                (listState.firstVisibleItemScrollOffset / 2).toDp()
            }
        )
    )

    LazyColumn(state = listState) {
        // ...
    }
}
```

#### After

`Modifier.offset(offset: Density.()-> IntOffset)` 을 통해 레이아웃 단계에서 `firstVisibleItemScrollOffset`을 읽습니다.

- 기본적으로 값 대신 람다를 받으면 비용이 더 듭니다. 다만 스크롤하는 동안 매 프레임 `value`가 바뀌는 예시의 특성 때문에 상태읽기를 레이아웃 단계로 옮겨 리컴포지션을 피하는 해당 예시의 성능이 더 좋습니다.

```kotlin
Box {
    val listState = rememberLazyListState()

    Image(
        // ...
        Modifier.offset {
            // 레이아웃에서 firstVisibleItemScrollOffset 상태를 읽음
            IntOffset(x = 0, y = listState.firstVisibleItemScrollOffset / 2)
        }
    )

    LazyColumn(state = listState) {
        // ...
    }
}
```

### 리컴포지션 루프

같은 프레임에서는 컴포즈의 단계는 같은 순서로 실행되지만 서로 다른 프레임에서는 **컴포지션 루프**에 빠질 수 있습니다.

- 레이아웃 결과가 다시 컴포지션 입력으로 들어간다.(순환)

문제는 한 프레임 안에 **최종** 레이아웃에 도달하지 못한다는 점입니다.

```kotlin
Box {
    var imageHeightPx by remember { mutableIntStateOf(0) }

    Image(
        painter = painterResource(R.drawable.rectangle),
        contentDescription = "I'm above the text",
        modifier = Modifier
            .fillMaxWidth()
            .onSizeChanged { size ->
                // 이렇게 하지 마세요
                imageHeightPx = size.height
            }
    )

    Text(
        text = "I'm below the image",
        modifier = Modifier.padding(
            top = with(LocalDensity.current) { imageHeightPx.toDp() }
        )
    )
}
```

1. 첫번째 프레임: `imageHeightPx`의 초깃값은 `0`
    - 레이아웃단계에서 `imageHeightPx` 갱신 및 다음 프레임 리컴포지션 예약
2. 두번째 프레임: `imageHeightPx` 값에 따라 패딩 갱신

![컴포지션 루프](https://developer.android.com/static/develop/ui/compose/images/phases-recomp-loop.svg)