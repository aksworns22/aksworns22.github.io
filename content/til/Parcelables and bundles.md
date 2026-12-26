---
title: Parcelables and bundles
date: 2026-12-16
draft: false
description: Parcelables and bundles 학습
tags:
  - android
categories: 안드로이드
---
`Parcelable` 및 `Bundle` 객체는 IPC/Binder 트랜잭션과 같이 프로세스 경계를 넘나들거나, 인텐트(Intent)를 통해 액티비티 간에 데이터를 전달하고, 구성 변경(configuration changes) 시 일시적인 상태를 저장하는 용도로 설계되었습니다.

> `Parcel`은 범용 직렬화 메커니즘이 아니므로, `Parcel` 데이터를 디스크에 저장하거나 네트워크를 통해 전송해서는 안 됩니다.

### **액티비티 간 데이터 전송**

OS는 인텐트의 내부 `Bundle`을 parcel 처리(직렬화)합니다. 그런 다음 새 액티비티를 생성하고, 데이터를 un-parcel(역직렬화)하여 새 액티비티에 인텐트를 전달합니다.

`Bundle` 클래스는 Parcel을 사용한 마샬링(marshalling) 및 언마샬링(unmarshalling)에 고도로 최적화되어 있습니다.

- 마샬링/언마샬링: 메모리에 있는 데이터(객체, 구조체 등)를 전송하거나 저장할 수 있는 형태로 변환하고 복구하는 것

인텐트를 통해 데이터를 전송할 때는 데이터 크기를 몇 KB 이내로 제한하도록 주의해야 합니다. 너무 많은 데이터를 전송하면 시스템에서 `TransactionTooLargeException` 예외가 발생할 수 있습니다.

### **프로세스 간 데이터 전송**

프로세스 간에 데이터를 전송하는 방식은 액티비티 간 데이터 전송과 유사합니다. 하지만 프로세스 간 전송 시에는 커스텀 Parcelable을 사용하지 않는 것이 좋습니다.

Binder 트랜잭션 버퍼는 현재 1MB로 고정된 제한 크기를 가지며, 해당 프로세스에서 진행 중인 모든 트랜잭션이 이를 공유합니다.


> Android 7.0(API 레벨 24) 이상에서는 시스템이 `TransactionTooLargeException`을 런타임 예외(runtime exception)로 발생시킵니다. 그보다 낮은 Android 버전에서는 logcat에 경고만 표시합니다.
