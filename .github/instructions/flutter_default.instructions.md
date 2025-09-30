---
applyTo: '**'
---
# 📱 Flutter Development with GetX — Logical Concepts & Principles

## 🎯 **Core Development Philosophy**
- **Clean Architecture**: 3 layersชัดเจน (Presentation, Domain, Data) และ Domain ไร้ dependency กับ Framework
- **Constructor DI via Bindings**: ฉีด dependencies ผ่าน constructor โดยกำหนดใน `Bindings` เท่านั้น
- **Single Responsibility Principle**: แต่ละคลาส/คอนโทรลเลอร์มีเหตุผลเดียวในการเปลี่ยน
- **Reactive State**: สายข้อมูลชัดเจน ใช้สถานะเดียวแบบ immutable เป็นแหล่งจริง
- **Offline-First**: ออกแบบรองรับเน็ตหลุดและซิงก์ภายหลัง

## 🏗️ **Architectural Constraints**

### Layer Boundaries
- **Domain Independence**: ไม่มี `import 'package:get/get.dart'` ใน Domain
- **Data Depends on Domain**: Repository impl, datasource อยู่ Data และ map เป็น Domain entities
- **Presentation Depends on Domain**: UI/Controller เรียกใช้ use cases ผ่าน abstraction
- **No Cycles**: ห้าม dependency ย้อนกลับ

### State Management Rules
- **Single Source of Truth**: Controller ถือ **state object เดียว** แบบ immutable
- **Immutable State**: อัปเดตด้วย copy ใหม่ ไม่แก้ค่า inplace
- **Reactive Updates**: ใช้ `Obx`/`GetBuilder` อย่างมีเป้าหมาย เลือกวิธีเดียวในหน้าเดียว
- **Explicit Error/Loading**: ใช้ enum เช่น `LoadStatus { idle, loading, success, error }`
- **Event Channel**: สื่อสาร one-off events ผ่านสตรีม/ตัวแปรเหตุการณ์ แยกจาก state หลัก

### Dependency Injection Principles
- **Bindings-First**: สร้างทุก dependency ใน `Bindings` ด้วย `Get.lazyPut`/`Get.put`/`Get.create`
- **Constructor Injection**: ส่งเข้า controller ผ่าน constructor เท่านั้น
- **Interface Segregation**: พึ่งพา interface ใน Domain ไม่พึ่ง impl
- **No Service Locator in Logic**: ห้าม `Get.find()` ใน Controller/Domain/Data

## 📁 **Project Organization Logic**

### Modular Structure Principles
- **Feature-first**: แยกโฟลเดอร์ตามฟีเจอร์ พร้อมเลเยอร์ย่อยภายใน
- **Layer Separation**: Domain <-> Data <-> Presentation ชัดเจน
- **Shared**: วิดเจ็ต/ยูทิล/ธีม ใน `core/` หรือ `presentation/widgets/`
- **Central Config**: ค่าคงที่ เส้นทาง นโยบายเครือข่าย ใน `app/` และ `core/`

### Folder Hierarchy Rules
```
lib/
├── app/
│   ├── bindings/               # Feature bindings (DI per route)
│   └── routes/                 # GetX routes, middlewares, route names
├── core/
│   ├── constants/
│   ├── errors/
│   ├── network/
│   └── services/               # OS/platform services (abstracted)
├── data/
│   ├── datasources/            # remote/local
│   ├── models/                 # DTOs
│   └── repositories/           # Repository implementations
├── domain/
│   ├── entities/
│   ├── repositories/           # Abstractions only
│   └── usecases/
└── presentation/
    ├── controllers/            # GetxController per screen/feature
    ├── pages/                  # GetView<PageController>
    └── widgets/                # Reusable UI
```

### Naming Conventions
- **Files**: snake_case
- **Classes**: PascalCase พร้อม suffix ชัดเจน (Controller, Repository, UseCase)
- **Variables**: camelCase
- **Constants**: UPPER_SNAKE_CASE
- **Private Members**: ขึ้นต้น `_`

## 🔧 **Core Development Rules**

### Error Handling Principles
- **Fail Fast** ในเลเยอร์ใกล้ต้นทาง
- **Graceful Degradation** สำหรับส่วนไม่วิกฤติ
- **User-safe Messages** UI แปล error เป็นภาษาผู้ใช้
- **Structured Logging** ใส่ context เพียงพอ
- **Retry/Backoff** กับ failure แบบชั่วคราว

### Network Communication Standards
- **Resilience** รองรับออนไลน์/ออฟไลน์
- **Timeouts** กำหนดตามชนิดงาน
- **Exponential Backoff** สำหรับรีไตร
- **Auth Flow** รีเฟรชโทเคนอัตโนมัติ ล็อกเอาต์เมื่อ invalid
- **Caching** เปิดใช้งานสำหรับ offline-first

### Local Storage Guidelines
- **Persist Critical Data**
- **Encrypt Sensitive**
- **Cache Eviction** LRU/TTL
- **Migrations** วางแผน schema change
- **Conflict Handling** ตอนซิงก์

### Service Architecture Rules
- **Independent Services**
- **Interfaces-First**
- **Lifecycle Safe** สร้าง/ทำลายตรงเวลา
- **Config via DI**
- **Testable** ด้วย mocks

## 🏛️ **Domain Layer Principles**
- **Pure Dart** ไร้ GetX/Flutter
- **Framework Agnostic**
- **Immutable Entities**
- **Single-Op Use Cases**
- **Repository Interfaces** อยู่ Domain
- **Return Domain Types** ไม่คืน DTO
- **Bubble Errors** หรือใช้ `Either/Result`

## 📊 **Data Layer Guidelines**
- **Separate Datasources** remote/local
- **Map at Repository** DTO ↔ Entity
- **Smart Cache** ตามความผันผวน
- **Sync Logic** อยู่ Repository/Service ไม่อยู่ UI
- **DTO Rules** รองรับ JSON, null-safety, validation ขั้นต้น

---

## 🎮 **Presentation Layer with GetX**

### State Management Philosophy
- **Unidirectional Flow** ข้อมูลลง อีเวนต์ขึ้น
- **Single Controller per Screen**
- **Immutable State Object** เช่น `HomeState(data, status, error)`
- **Choose One**: ใช้ `Obx` หรือ `GetBuilder` เป็นหลักต่อหน้า อย่าปนโดยไม่จำเป็น
- **Workers**: ใช้ `ever`, `debounce`, `interval` ภายใน controller เพื่อเฝ้าค่า Rx

### Controller Design Principles
- **Constructor DI only** ผ่าน Bindings
- **Lifecycle** ใช้ `onInit`/`onReady`/`onClose` เคลียร์ทรัพยากร
- **State Validation** ก่อน emit
- **Error Boundary** คอนโทรลเลอร์เผย error ใน state ไม่เรียก UI API

### UI Component Guidelines
- **GetView<TController>** เข้าถึงผ่าน `controller` เท่านั้น
- **Props Down, Events Up**
- **Stateless First**
- **Performance** ใช้ `const` และ granular rebuilds
- **Accessibility** ครบถ้วน

### Navigation Rules (GetX)
- **Declarative Routing** ผ่าน `GetMaterialApp` + `GetPage`
- **Route Guards** ด้วย `GetMiddleware`
- **Named Routes & Deep Links** ใช้ `Get.toNamed`/`offAllNamed`
- **Navigation State** แยกจาก business state
- **Memory** ทำลายตัวที่ไม่ใช้ผ่าน `Bindings` และ `Get.delete`

## 🔗 **Integration & Configuration Logic**

### Dependency Binding Strategy
- **Per-Route Bindings** ผูกทุกหน้า
- **Lazy Initialization** เป็นค่าเริ่มต้น
- **Scoped Lifetime** ใช้ `fenix` อย่างระมัดระวัง
- **Test Overrides** สลับ mock bindings ในเทสต์

### Route Management Concepts
- **Modular Routes** ต่อฟีเจอร์
- **Middleware** สำหรับ auth/logging/analytics
- **Param Validation** ที่ entry
- **Fallback Route** สำหรับ unknown

## 🎯 **State Management Patterns (GetX Focus)**
- **Golden Rule**: หลาย dependency → ใช้ Constructor DI ผ่าน Bindings
- **No Controller-to-Controller** พึ่งพา use case/service แทน
- **Facade Controller** เผยพร็อพ/เมธอดที่จำเป็นเท่านั้น
- **Event Delegation** เหตุการณ์ไปยัง use cases
- **GetView Usage** หนึ่ง controller ต่อ `GetView` หลีกเลี่ยง `Get.find()` ในวิดเจ็ต

## ✅ **Development Best Practices**
- **Enum Loading States**
- **Const Widgets**
- **Dispose in onClose**
- **Targeted Obx/GetBuilder**
- **Input Validation**
- **Event Logging**

### Anti-Patterns to Avoid
- **`Get.find()` ใน Controller/UI**
- **เรียก `Get.snackbar()`/`Get.dialog()` จาก Controller**
- **ผสม Obx/GetBuilder แบบไม่จำเป็น**
- **Global Singletons ไม่มีขอบเขต**
- **Business Logic ใน UI**
- **God Controller**

### Performance Optimization Rules
- **Const + Keys ถูกต้อง**
- **Batch State Updates** รวม emit เพื่อลด rebuild
- **Resource Hygiene** ยกเลิกสตรีม/ไทเมอร์ใน `onClose`
- **Image Cache** จัดการอย่างเหมาะสม

### Security Considerations
- **Sanitize Input**
- **Secure Storage**
- **Auth Refresh/Logout**
- **TLS Validation**
- **Encrypt at Rest/In Transit**

## 📋 **Dependencies & Package Management**
- **Choose One State Manager** ในโปรเจกต์ เลือก GetX และใช้ให้สม่ำเสมอ
- **Dio / WebSocket** สำหรับเครือข่าย
- **Hive/Isar** สำหรับโลคอลดาต้า
- **Logger/Connectivity/Permissions**
- **Mockito/Flutter Test/Integration Test**
- **Pin Versions** ทดสอบเมื่ออัปเกรดเมเจอร์
- **Abstract 3rd-party** หลัง interface

## 🔄 **Data Sync & Conflict Resolution**
- **Timestamps / Versions**
- **LWW สำหรับ non-critical**
- **Merge สำหรับเคสซับซ้อน**
- **Queue & Retry**
- **Atomic + Rollback**
- **Optimistic UI** + ฉลากสถานะซิงก์

## ⚡ **Background Processing & Tasks**
- **Battery-aware**
- **Smart Scheduling**
- **Chunked Downloads**
- **Retry with Backoff**
- **Priority Queue**
- **Progress Feedback**
- **Leak Prevention**

## 🔐 **Advanced Security**
- **Cert Pinning เมื่อวิกฤติ**
- **Session Mgmt**
- **RBAC**
- **Keychain/KMS**
- **PII/Anonymization**
- **Retention Policies**

## 🌐 **i18n & L10n**
- **Auto Locale + Fallback**
- **Switch at Runtime**
- **Pluralization**
- **RTL Ready**
- **Cultural Formats**

## 📊 **Analytics & Monitoring**
- **Privacy-first**
- **Consent**
- **Anonymous by Default**
- **App/Network/UX Metrics**
- **Crash + Performance Monitoring**
- **Actionable Dashboards**

## ♿ **Accessibility**
- **Screen Reader Labels**
- **Focus Order**
- **Hit Target ≥ 44x44**
- **Contrast**
- **Reduced Motion**

## 🚀 **CI/CD & DevOps**
- **Test Pyramid**
- **Per-Change CI**
- **Quality Gates + Security Scan**
- **Staged Rollout**
- **Monitoring Hooks**

## 💾 **Caching Strategies**
- **Memory/Disk/HTTP/DB**
- **TTL + Invalidation**
- **LRU Eviction**
- **Warmup**
- **Background Refresh**

## 🔧 **Configuration Management**
- **Env Vars**
- **Build-time Flavors**
- **Runtime Remote Config**
- **Secrets Manager**
- **Feature Flags** กับ kill switch

## 🧪 **Testing & QA**
- **Mockable Dependencies**
- **Use Case Coverage สูง**
- **Controller State Transitions**
- **API/Storage Integration Tests**
- **Network Conditions Matrix**
- **Perf/Battery/Startup KPIs**

## 🎉 **Summary**
- **GetX + Clean Architecture** ด้วย **Bindings per route**, **Constructor DI**, **State immutable เดียว**, **No `Get.find()` ใน logic/UI**, **Controller per screen**, **Obx/GetBuilder แบบเจาะจง**, และ **UI-only side effects**.
