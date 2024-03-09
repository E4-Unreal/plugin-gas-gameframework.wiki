## 개요

UI에 Attribute 값을 바인딩하기 위한 클래스로 MVP 패턴에서 Presenter 역할을 담당하며 작성 편의를 위한 각종 매크로가 포함되어 있습니다.  

`SetAbilitySystem` 함수를 통해 대상 AbilitySystem을 교체할 수 있으며 필요한 Attribute만 선택적으로 바인딩할 수 있습니다.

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

## 사용 예시

### GEHealthAttributesPresenterBase.h

```cpp
private:
    DECLARE_ATTRIBUTE_VALUE_CHANGE_HANDLE(Health);
    DECLARE_ATTRIBUTE_VALUE_CHANGE_HANDLE(MaxHealth);
    DECLARE_ATTRIBUTE_VALUE_CHANGE_HANDLE(HealthRegenRate);

protected:
    DECLARE_ATTRIBUTE_SETTER(Health);
    DECLARE_ATTRIBUTE_SETTER(MaxHealth);
    DECLARE_ATTRIBUTE_SETTER(HealthRegenRate);

    virtual void GetAttributeValues() override;
    virtual void BindAttributeValueChangeEvents() override;
    virtual void UnBindAttributeValueChangeEvents() override;
```

### GEHealthAttributesPresenterBase.cpp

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