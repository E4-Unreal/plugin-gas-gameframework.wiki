## 개요

- UI에 Attribute 값을 바인딩하기 위한 클래스로 MVP 패턴에서 Presenter 역할을 담당하며 작성 편의를 위한 각종 매크로가 포함되어 있습니다.
- `SetAbilitySystem` 함수를 통해 대상 AbilitySystem을 교체할 수 있으며 필요한 Attribute만 선택적으로 바인딩할 수 있습니다. 
- 

## 권장 사항

UI는 플레이어 컨트롤러 클래스에서 다루는 것이 일반적으로 좋습니다.

이 클래스의 자손 클래스를 플레이어 컨트롤러에서 생성하고 소유중인 폰이 교체될 때마다 `SetAbilitySystem`을 호출해주는 것을 권장드립니다.

## API

### 매크로

- DECLARE_ATTRIBUTE_SETTER
- DECLARE_ATTRIBUTE_VALUE_CHANGE_HANDLE
- DEFINE_ATTRIBUTE_VALUE_CHANGE_HANDLE
- UPDATE_ATTRIBUTE_VALUE
- BIND_ATTRIBUTE_VALUE_CHANGE_DELEGATE
- UNBIND_ATTRIBUTE_VALUE_CHANGE_DELEGATE

### 가상 메서드

- GetAttributeValues
- BindAttributeValueChangeEvents
- UnBindAttributeValueChangeEvents

## 자손 클래스 작성 예시

<details>
<summary>GEHealthAttributesPresenterBase.h</summary>

```cpp
UCLASS()
class GASEXTENSION_API UGEHealthAttributesPresenterBase : public UGEAttributesPresenterBase
{
    GENERATED_BODY()

    DECLARE_ATTRIBUTE_VALUE_CHANGE_HANDLE(Health)
    DECLARE_ATTRIBUTE_VALUE_CHANGE_HANDLE(MaxHealth)
    DECLARE_ATTRIBUTE_VALUE_CHANGE_HANDLE(HealthRegenRate)

protected:
    DECLARE_ATTRIBUTE_SETTER(Health)
    DECLARE_ATTRIBUTE_SETTER(MaxHealth)
    DECLARE_ATTRIBUTE_SETTER(HealthRegenRate)

    /* GEAttributesPresenter */

    virtual void GetAttributeValues() override;
    virtual void BindAttributeValueChangeEvents() override;
    virtual void UnBindAttributeValueChangeEvents() override;
};
```

</details>

<details>
<summary>GEHealthAttributesPresenterBase.cpp</summary>

```cpp
DEFINE_ATTRIBUTE_VALUE_CHANGE_HANDLE(UGEHealthAttributesPresenterBase, Health);
DEFINE_ATTRIBUTE_VALUE_CHANGE_HANDLE(UGEHealthAttributesPresenterBase, MaxHealth);
DEFINE_ATTRIBUTE_VALUE_CHANGE_HANDLE(UGEHealthAttributesPresenterBase, HealthRegenRate);

void UGEHealthAttributesPresenterBase::GetAttributeValues()
{
    Super::GetAttributeValues();

    UPDATE_ATTRIBUTE_VALUE(UGEHealthAttributes, Health);
    UPDATE_ATTRIBUTE_VALUE(UGEHealthAttributes, MaxHealth);
    UPDATE_ATTRIBUTE_VALUE(UGEHealthAttributes, HealthRegenRate);
}

void UGEHealthAttributesPresenterBase::BindAttributeValueChangeEvents()
{
    Super::BindAttributeValueChangeEvents();

    BIND_ATTRIBUTE_VALUE_CHANGE_DELEGATE(UGEHealthAttributes, Health);
    BIND_ATTRIBUTE_VALUE_CHANGE_DELEGATE(UGEHealthAttributes, MaxHealth);
    BIND_ATTRIBUTE_VALUE_CHANGE_DELEGATE(UGEHealthAttributes, HealthRegenRate);
}

void UGEHealthAttributesPresenterBase::UnBindAttributeValueChangeEvents()
{
    Super::UnBindAttributeValueChangeEvents();

    UNBIND_ATTRIBUTE_VALUE_CHANGE_DELEGATE(UGEHealthAttributes, Health);
    UNBIND_ATTRIBUTE_VALUE_CHANGE_DELEGATE(UGEHealthAttributes, MaxHealth);
    UNBIND_ATTRIBUTE_VALUE_CHANGE_DELEGATE(UGEHealthAttributes, HealthRegenRate);
}
```

</details>

<details>
<summary>AWCharacterOverlay.h</summary>

```cpp
UCLASS()
class AUTOWORLD_API UAWCharacterOverlay : public UGEHealthAttributesPresenterBase
{
    GENERATED_BODY()

protected:
    UPROPERTY(BlueprintReadWrite, meta = (BindWidget))
    TObjectPtr<UAttributeGaugeBar> HealthBar;

protected:
    virtual void SetHealth(float Value) override;
    virtual void SetMaxHealth(float Value) override;
    virtual void SetHealthRegenRate(float Value) override;
};
```

</details>

<details>
<summary>AWCharacterOverlay.cpp</summary>

```cpp
void UAWCharacterOverlay::SetHealth(float Value)
{
    HealthBar->SetCurrentValue(Value);
}

void UAWCharacterOverlay::SetMaxHealth(float Value)
{
    HealthBar->SetMaxValue(Value);
}

void UAWCharacterOverlay::SetHealthRegenRate(float Value)
{
    // TODO
}
```

</details>

```mermaid
classDiagram
	class GEAttributesPresenterBase
	class CharacterAttributesPresenter
	class CharacterOverlay
	class HealthBar
	class ManaBar
	
	GEAttributesPresenterBase <|-- CharacterAttributesPresenter
	CharacterAttributesPresenter <|-- CharacterOverlay
	CharacterOverlay *.. HealthBar
	CharacterOverlay *.. ManaBar
	
	class GEAttributesPresenterBase{
		+SetAbilitySystem(UAbilitySystemComponent* InAbilitySystem) void
		#GetAttributeValues() void ~~virtual~~
		#BindAttributeValueChangeEvents() void ~~virtual~~
		#UnBindAttributeValueChangeEvents() void ~~virtual~~
	}
	
	class CharacterAttributesPresenter{
		#SetHealth(float Value) void ~~virtual~~
		#SetMaxHealth(float Value) void ~~virtual~~
		#SetHealthRegenRate(float Value) void ~~virtual~~
		#SetMana(float Value) void ~~virtual~~
		#SetMaxMana(float Value) void ~~virtual~~
		#SetManaRegenRate(float Value) void ~~virtual~~
	}
```

## 바인딩 예시

<details>
<summary>AWPlayerController.h</summary>

```cpp
UCLASS()
class AUTOWORLD_API AAWPlayerController : public APlayerController
{
    GENERATED_BODY()

    UPROPERTY(EditDefaultsOnly, Category = "Config")
    TSubclassOf<UGEAttributesPresenterBase> AttributesPresenterClass;

    TObjectPtr<UGEAttributesPresenterBase> AttributesPresenter;

public:
    virtual void AcknowledgePossession(APawn* P) override;

private:
    void InitAttributesPresenter(APawn* InPawn);
    void CreateAttributesPresenter();
};
```
</details>

<details>
<summary>AWPlayerController.cpp</summary>

```cpp
void AAWPlayerController::AcknowledgePossession(APawn* P)
{
    Super::AcknowledgePossession(P);

    // AttributeSetPresenter 초기화
    InitAttributesPresenter(P);
}

void AAWPlayerController::InitAttributesPresenter(APawn* InPawn)
{
    // 로컬 컨트롤러만 적용
    if(!IsLocalController()) return;

    // AttributesPresenter가 아직 생성되지 않은 경우에는 새로 생성합니다.
    if(AttributesPresenter == nullptr)
        CreateAttributesPresenter();

    // AttributesPresenter에 AbilitySystem 주입
    AttributesPresenter->SetAbilitySystem(UAbilitySystemGlobals::GetAbilitySystemComponentFromActor(InPawn));
}

void AAWPlayerController::CreateAttributesPresenter()
{
    AttributesPresenter = Cast<UGEAttributesPresenterBase>(CreateWidget(this, AttributesPresenterClass, "AttributePresenter"));
}
```

</details>

![image](https://github.com/E4-Unreal/plugin-gas-extension/assets/59055049/512f48f6-c18e-498f-821d-6d69530edbce)
