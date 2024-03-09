## 개요

AttributeSet 클래스 작성 시 가장 기본이 되는 클래스로 작성 편의를 위한 각종 매크로와 함수를 제공하고 있습니다.  
사용 예시는 GEHealthAttributes를 참고하시면 됩니다.

## 주의사항

Attribute와 관련된 최대값과 재생값의 정의가 필수인 것은 아니지만 정의할 경우에는 각각 `Max` 접두사와 `RegenRate` 접미사를 붙여주셔야 합니다.
 
- NewAttribute
- `Max`NewAttribute
- NewAttribute`RegenRate`


## API

### 매크로

- ATTRIBUTE_ACCESSORS
- GAMEPLAYATTRIBUTE_DOREPLIFETIME_CONDITION_NOTIFY
- GAMEPLAYATTRIBUTE_DOREPLIFETIME_CONDITION_NOTIFY_WITH_MAX
- GAMEPLAYATTRIBUTE_DOREPLIFETIME_CONDITION_NOTIFY_WITH_MAX_AND_REGENRATE
- GAMEPLAYATTRIBUTE_REPNOTIFY_SIMPLE
- CLAMP_ATTRIBUTE_WITH_ZERO_AND_MAX_ATTRIBUTE
- CLAMP_MAX_ATTRIBUTE_WITH_ZERO
- CLAMP_ATTRIBUTE_AND_MAX_ATTRIBUTE
- ADJUST_ATTRIBUTE_FOR_MAX_ATTRIBUTE_CHANGE
- ADD_LOOSE_GAMEPLAYTAG_CONDITION_WITH_ATTRIBUTE
- ADD_LOOSE_GAMEPLAYTAG_CONDITION

### 메서드

- AdjustAttributeForMaxChange

### 가상 메서드

- ClampAttributes
- AdjustAttributes

## 사용예시

### GEHealthAttributes.h

```cpp
    // 체력
    UPROPERTY(BlueprintReadOnly, Category = "Health", ReplicatedUsing = OnRep_Health)
    FGameplayAttributeData Health;
    ATTRIBUTE_ACCESSORS(ThisClass, Health)

    // 최대 체력
    UPROPERTY(BlueprintReadOnly, Category = "Health", ReplicatedUsing = OnRep_MaxHealth)
    FGameplayAttributeData MaxHealth;
    ATTRIBUTE_ACCESSORS(ThisClass, MaxHealth)

    // 체력 재생
    UPROPERTY(BlueprintReadOnly, Category = "Health", ReplicatedUsing = OnRep_HealthRegenRate)
    FGameplayAttributeData HealthRegenRate;
    ATTRIBUTE_ACCESSORS(ThisClass, HealthRegenRate)

    ...

    virtual void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const override;

    virtual void ClampAttributes(const FGameplayAttribute& Attribute, float& NewValue) const override;
    virtual void AdjustAttributes(const FGameplayAttribute& Attribute, float OldValue, float NewValue) override;

    UFUNCTION()
    virtual void OnRep_Health(const FGameplayAttributeData& OldHealth);

    UFUNCTION()
    virtual void OnRep_MaxHealth(const FGameplayAttributeData& OldMaxHealth);

    UFUNCTION()
    virtual void OnRep_HealthRegenRate(const FGameplayAttributeData& OldHealthRegenRate);
```

### GEHealthAttributes.cpp

```cpp
void UGEHealthAttributes::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);

    GAMEPLAYATTRIBUTE_DOREPLIFETIME_CONDITION_NOTIFY_WITH_MAX_AND_REGENRATE(Health)
}

void UGEHealthAttributes::ClampAttributes(const FGameplayAttribute& Attribute, float& NewValue) const
{
    Super::ClampAttributes(Attribute, NewValue);

    // 체력
    CLAMP_ATTRIBUTE_AND_MAX_ATTRIBUTE(Attribute, NewValue, Health)
}

void UGEHealthAttributes::AdjustAttributes(const FGameplayAttribute& Attribute, float OldValue, float NewValue)
{
    Super::AdjustAttributes(Attribute, OldValue, NewValue);

    // 체력
    ADJUST_ATTRIBUTE_FOR_MAX_ATTRIBUTE_CHANGE(Health)
}

void UGEHealthAttributes::OnRep_Health(const FGameplayAttributeData& OldHealth)
{
    GAMEPLAYATTRIBUTE_REPNOTIFY_SIMPLE(Health);
}

void UGEHealthAttributes::OnRep_MaxHealth(const FGameplayAttributeData& OldMaxHealth)
{
    GAMEPLAYATTRIBUTE_REPNOTIFY_SIMPLE(MaxHealth);
}

void UGEHealthAttributes::OnRep_HealthRegenRate(const FGameplayAttributeData& OldHealthRegenRate)
{
    GAMEPLAYATTRIBUTE_REPNOTIFY_SIMPLE(HealthRegenRate);
}
```