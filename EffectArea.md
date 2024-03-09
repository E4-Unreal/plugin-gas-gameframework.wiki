## 개요

모닥불처럼 주기적으로 오버랩된 액터들에게 GameplayEffect를 적용하기 위한 액터 컴포넌트입니다.  
초기화 함수 `InjectDependencies`를 통해 콜리전 컴포넌트를 레퍼런스로 넘겨주면 `OnComponentBeginOverlap`, `OnComponentEndOverlap` 이벤트에 바인딩하여 동작합니다.
  
기본적으로 `Period`마다 GameplayEffect를 적용하며 `ApplyEffectsToOverlappedActor`를 오버라이드하여 추가 동작을 정의할 수 있습니다.

## 프로퍼티
### 설정

- EffectsToApply
- Period

### 상태

- OverlappedActors
- bInitialized

### 스크린샷

![image](https://github.com/E4-Unreal/plugin-gas-extension/assets/59055049/db52ffb1-e21f-4765-9726-b03af06798f0)

## 사용 예시

![image](https://github.com/E4-Unreal/plugin-gas-extension/assets/59055049/78a81efc-af0a-43a9-940b-c3f35f4f36d9)

![image](https://github.com/E4-Unreal/plugin-gas-extension/assets/59055049/a7500ab4-532e-4fb3-b53a-620f9d642fd6)
