## 개요

체력과 데미지는 모든 게임에서 사용하는 가장 기본적인 Attribute 입니다.  
이 클래스는 GEAttributeSetBase 클래스의 사용 예시이자 모든 프로젝트에서 상속 받아 사용할 수 있도록 작성되었습니다.

## Attribute

- 체력 (Health)
- 최대 체력 (MaxHealth)
- 체력 재생 (HealthRegenRate)
- 데미지 (Damage)
  - 서버에서만 사용하는 메타 어트리뷰트로 리플리케이트되지 않습니다.

## API

- TakeDamageByGameplayEffect