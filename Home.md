# B477042 최영욱

# The Laboratory

## 프로젝트 소개
- git hub : https://github.com/B477042/GraduationProject
- 졸업작품으로 제작을 했던 프로젝트입니다.
- UE4를 이용하여 제작 했습니다.
졸업 심사를 할 당시에 제가 구현한 것들을 잘 포장하지 못 한채 발표를 했었습니다. 그 후, 휴학하면서 왜 그랬는지 다시 생각해보게 되었고 급조한 코드들을 다시 만들어서 고치기 시작했습니다. 그리고 추가적으로 추가하고 싶었던 기능이나 디테일한 부분들도 추가하는 작업도 진행 했습니다. 

## 개요
 이 프로젝트에서 사용한 패턴으로 오브젝트 풀링이 있습니다. 또한 UE4에서 제공해주는 컴포넌트와 Tick을 통한 Update 패턴이 있습니다. 그리고 클래스와 컴포넌트 구조를 프로토타입으로 구현된 것도 있었습니다. 관리자 형태의 클래스 역시 싱글톤으로 변환이 가능했지만 에디터에서 값을 확인하기 위해서 적용하지 않았지만 이 점 역시 바꿀 수 있었을 것 같습니다. 오브젝트 풀링은 게임에서 자주 사용되는 액터들을 스폰하여 액터들을 순회하며 사용하는 방식을 적용했습니다. UE4의 Tick을 제가 원하는 타이밍에 키고 끔으로서 불필요한 호출을 줄이는 방법을 적용해보았습니다. 컴포넌트를 어떻게 디자인 해야될지 생각해보고 여러 방법으록 구현해보면서 어떻게 만들어야 되는 것인지 직접 겪어보게 됐습니다. 이렇게 만들면 업 케스팅을 통한 범용성이 좋아질 것 같아서 만들었는데 프로토타입 패턴 같이 구현된 것도 있었습니다.


### 오브젝트 풀링
게임 진행 중에 동적으로 생성하고 삭제하는 작업을 지양해야 되는 것은 기본이기에 오브젝트 풀링을 활용하여 이를 최소화 했습니다. 상당히 많은 부분에서 이 부분을 활용했습니다. 그 중에서 Skill Container라는 컴포넌트가 특히 잘 활용 했습니다.<br>스폰된 Skill Actor들에 대해서 Weak Pointer로 가리키고 이를 관리하는 자료형으로 TArray를 이용했습니다. 
```c++
//이름이 이렇게 된 이유는 abc 순으로 정렬되는 특성 때문에 이렇게 작성하면 분류 별로 모아서 보여주는 것 같이 보여서 시도해봤습니다.
//모여서 보이는건 좋은데 더 햇갈리게 되서 다른 프로젝트에서 이렇게 안 만들 것 같습니다.
class ESCAPEGAME_API UComponent_SkillContainer : public UActorComponent
{
	virtual void UseSkill(const AActor& TargetActor,const FVector& Direction , int n_Count=1) PURE_VIRTUAL(UComponent_SkillContainer::UseSkill,  );
	void AddSkillObj(TWeakObjectPtr<ASkillActor> Input);
protected:
	UPROPERTY(EditAnywhere,  Category = "contents", meta = (AllowPrivateAccess = "true"))
		TArray< TWeakObjectPtr< ASkillActor > > SkillObjects;
	UPROPERTY(VisibleAnywhere, Category = "contents", meta = (AllowPrivateAccess = "true"))
		TWeakObjectPtr < ASkillActor> CurrentIndex;
};
```
Owner Actor의 BeginPlay가 호출되면 그 때 오브젝트를 만들어서 이 컴포넌트에 넣어주는 방식으로 구현했습니다. 이 클래스의 오브젝트를 사용하기 위해서는 자식 클래스들의 UseSkill에 따라 실행될 수 있게 pure virtual 함수로 만들었습니다. 사용되는 방식은 index를 이용해 배열을 회전하면서 사용하게 만들었습니다. 이 과정에서 제가 놓친 부분은 Owner가 사라지면 Skill Objects도 사라져야 됐는데 이 처리를 깜빡 했습니다. 이 구조와 다르게 한번 제작했던 Mag Component라는 컴포넌트는 이를 구현했습니다.<br>
```c++
//Skill Container를 상속하지 않았습니다
class ESCAPEGAME_API UComponent_Mag : public UActorComponent
{
protected:
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, meta = (AllowPrivateAccess = "true"))
		TArray<TSoftObjectPtr<AGunnerBullet>> Mag;
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, meta = (AllowPrivateAccess = "true"))
		TSoftObjectPtr<AGunnerBullet> TopBullet;
	UPROPERTY(BlueprintReadWrite, EditAnywhere,  meta = (AllowPrivateAccess = true))
		TSubclassOf<AGunnerBullet>SpawnBulletClass;
};
```
이 컴포넌트가 SkillContainer를 상속하여 만들지 않은 이유는 이 컴포넌트를 가지게되는 Weapon 클래스는 Blueprint로 무기를 제작하는 용도로 만든 베이스 클래스입니다. Blueprint를 이용하여 만들 경우 속도가 매우 느리지만 C++클래스를 상속하여 내부 구조를 모두 C++로 구현하고 외형만 에디터로 수정을 하게 되면 C++에 비해 아주 살작 느리지만 blueprint만 이용하여 만든 경우보다 훨씬 빠릅니다. 에디터 상에서 에셋을 불러와서 설정하고 수정하기 위해서 다른 구조로 클래스를 만들어 보고 싶었습니다. 내부 동작은 위의 Skill Container와 같습니다. 다른 점은 이 컴포넌트는 Owner가 사라질 경우 같이 오브젝트들이 사라지게 만들었습니다. 오브젝트가 사라지는 호출 순서는 다음과 같습니다.
```c++
void AEnemyCharacter_Gunner::BeginPlay()
{
StatComponent->HPZeroDelegate.AddLambda([this]()->void {
	
		Anim->SetDead(true);
		auto AICon = Cast<AEnemyAIController_Gunner>(GetController());
		if (AICon)
		{
			AICon->StopAI();
		}

		if (Weapon.IsValid())
		{
			Weapon.Get()->DiscardWeapon();
		}
		});
}
``` 
Weapon의 Onwer가 되는 Gunner 객체가 죽게되면 호출될 수 있게 델리게이트를 바인딩 했습니다. Weapon을 Weak pointer로 가리키기 때문에 유효성을 검사한 후 DiscardWeapon()을 호출했습니다. 이 때 Get으로 Weapon이라는 변수가 가리키는 Weapon 객체에 대한 Weak Pointer도 사라지게 만들었습니다. <br>

```c++
void AWeapon::DiscardWeapon()
{
	Mag->ClearBullet();
	Destroy();
}

void UComponent_Mag::ClearBullet()
{
	if (Mag.Num() == 0)
	{
		return;
	}

	for (auto it : Mag)
	{
		if (it.IsValid())
		{
			it.Get()->Destroy();
		}
	}
	Mag.Empty();
	TopBullet.Get();
}
```
DiscardWeapon이 호출되면 Mag에 있는 총알들을 제거하는 절차에 들어갑니다. 이 때 Weak Pointer로 가리키던 객체들을 놓아주기 위해서 Get을 호출했습니다. Mag Component는 Owner인 Weapon이 사라질 때 같이 사라지지만 그 전에 혹시 WeakPointer로 가리키던 것에 접근하는 경우가 있을 수도 있어서 Get으로 가리키던 것을 놓아줬습니다. <br><br>

오브젝트 풀링의 장점은 객체를 생성&파괴를 반복하는 작업을 방지해주고 생성된 객체들을 컨트롤하기에 최적인 패턴인 것 같습니다. 하지만 주의할 점은 Owner나 해당 객체를 관리하는 오브젝트가 사라질 때 같이 사라지게 해주는 작업을 꼭 해줘야 되는 점입니다. 이 것을 안 해주게 될 경우, 관리해주던 Component는 사리지지만 이 컴포넌트가 가리키던 오브젝트들은 안 사리지고 게임에 남게 됩니다. Skill Container를 사용하는 클래스가 Player와 Boss Character가 있는데 이 둘은 죽게 될 경우 처리하는 과정 때문에 제가 깜빡했습니다. Player가 죽게 되면 게임을 다시 시작할건지 UI가 나오게 되고 Boss 같은 경우는 죽게 될 경우 Ending stage로 넘어가서 자연스럽게 사라지게 됐습니다. 이 경우는 운이 좋아서 문제가 되는 것이 없었지만 꼭 없애줘야 됩니다. <br>
이 패턴을 사용하는데 있어서 단점이라면 객체당 30개의 오브젝트를 가지게 된다고 했을 때, 이 객체를 만약 1만개 만들게 되면 30만개의 오브젝트가 생성되게 됩니다. 그럼 최소 31만개의 오브젝트가 월드에 있게 되는 것인데 이것은 너무 많습니다. 이렇게 많이 사용할 것이라면 이 방법대로 컴포넌트를 활용하기 보다는 월드에 이 오브젝트를 관리해주는 관리자 역할을 해주는 액터를 만들어서 요청하면 요청하는 객체에게 하나씩 건내주는 방식으로 관리를 해주는게 더 나을 것 같습니다. 그렇게 하면 30만개의 오브젝트를 생성하지 않아도 될 것입니다. 총 객채수의 10배 정도면 충분할 것 같습니다. 모든 액터가 이 스폰된 오브젝트를 다 사용하는 경우는 드물겁니다. 그리고 이 오브젝트들의 Tick을 잘 관리해야될 것입니다. 31만개의 액터의 Tick이라면 프레임이 엄청 떨어질 것입니다.<br>

#### 오브젝트 풀링 결론
오브젝트 풀링 패턴을 적용시키면 불필요한 생성&파괴 작업을 방지하고 생성된 액터들을 관리할 수 있게 되지만, 객체를 너무 많이 만들게 될 경우 필연적으로 성능저하가 예상되기에 적당한 양을 만들어서 관리를 해줘야 됩니다. 그리고 이 것을 관리하는 클래스에서는 반드시 생성된 객체들을 삭제해주는 함수를 제공해줘야 됩니다. 이 것을 잘 지킨다면 게임을 제작하는데 있어서 아주 편리한 패턴이 될 것입니다.

### Tick - Update
```c++
    //Actor의 경우
    AActor::AActor()
    {
         // Set this character to call Tick() every frame.  You can turn this off to improve performance if you don't need it.
        PrimaryActorTick.bCanEverTick =false;
    }
    //Component의 경우
    UActorComponent::UActorComponent()
    {
        // Set this component to be initialized when the game starts, and to be ticked every frame.  You can turn these features
	    // off to improve performance if you don't need them.
	    PrimaryComponentTick.bCanEverTick = false;
    }
```
엔진의 코드를 직접 확인하지 않았지만, BeginPlay 단계에서 PrimaryActor(Compnoent)Tick.bCanEverTick을 체크하고 이게 true라면 Game Thread의 Tick 목록에 등록이 되서 Tick이 동작하는 것 같습니다. PrimaryTick을 false로 설정하고 Tick을 동적으로 동작하게 하려고 했지만 Tick이 호출되지 못 했습니다. 그래서 UE4는 Primary Tick을 BeginPlay 단계에서 확인한 후, true라면 Tick을 동작 시키고 false 라면 사용하지 않는 것 같습니다. 그래서 저는 Tick을 이용하지 않는 클래스라면 Primary Tick을 꺼줬습니다. 하지만 Abstract class나 하위 클래스를 가지는 경우에는 이를 true로 해주고 하위 클래스에서 Tick을 사용하지 않는다면 그 클래스에서 값을 조정했습니다.
<br>Stamina 기능을 구현할 때, Stamina가 사용 중이거나 회복하는 중이라면 Tick을 활성화 시키고 회복이 끝났다면 Tick을 비활성화 시켜서 불필요한 호출을 줄였습니다. Stamina Compnoent가 비용이 비싼 Component는 아니지만 직접 조정을 해보면서 Tick을 효율적으로 사용하는 방법을 생각해보게 됐습니다. 제가 이 Component를 대상으로 적용해보는 이유는 Stamina Component는 Player에게 부착이 될 것인데 이 게임에서 Player는 항상 존재하는 오브젝트입니다. 그렇다는 것은 이 Component의 Tick을 조정하지 않는다면, 게임을 플레이하는 내내 계속해서 Tick을 호출하게 될 것이고 호출하는 비용 역시 발생할 것입니다. 


```c++
//Unity의 Start
void UComponent_Stamina::BeginPlay()
{
	Super::BeginPlay();
	SetComponentTickEnabled(false);
}
//Tick 활성화
void UComponent_Stamina::TurnOnTickStamina()
{
	SetComponentTickEnabled(true);
}
void UComponent_Stamina::RecoverTick(float DeltaTime)
{
	//Recover Tick
	if (GetStaminaRatio() < 1.0f)
	{
		Stamina += RecoverFactor;
	}
	else
	{
		Stamina = MaxStamina;
		SetComponentTickEnabled(false);
		bCanUsingStamina = true;
	}
}
```
Stamina가 사용이 된다면 TurnOnTickStamina가 호출되고 Tick 내부에서 RecoverTick(DeltaTime)을 호출하게 됩니다. Ratio를 비교해서 회복이 다 됐다면 Tick을 비활성화 시켜줍니다. 게임 프로그래밍 패턴을 전에 공부했었을 때 업데이트 패턴에서 if(!bUpdate)return 와 같이 체크를 하는 문구를 넣는 방법은 함수를 호출하게 되기 때문에 비효율적인 방법이라고 공부했던 내용이 기억이 나서, Tick 함수 내부에 Log를 출력 해서 함수가 호출 됐는지 확인을 했었습니다. 상위 클래스의 Tick에서 이를 확인한 것인지 확인하지 않았지만, 제가 오버라이딩한 Tick 함수 내부에서 Log를 남기는 문구가 호출되지 않는 것을 확인했습니다. 제가 원하는 대로 Tick이 필요할 때 작동하고 불필요하면 동작하지 않는 것을 구현해냈습니다.

<br> 이 방법에서 제가 불만인 점은 Tick 플래그를 직접 설정하고 다 확인해야 된다는 점입니다. 위의 Component 같이 간단한 기능의 Component라면 문제가 없지만 더 복잡한 Component를 만들게 될 때 문제가 있을 것 같습니다. 모든 경우에 대하여 완벽한 제어가 이루어 지지 않는다면 버그가 발생하기 좋은 방식입니다. 다른 방식으로 구현하기 위해서 생각을 해봤었습니다. Delegate를 이용하여 제어를 하게 될 경우, Delegate가 발생했다는 호출을 해줘야 되기 때문에 이 방식이랑 별 차이가 없을뿐더러 만약 Delegate가 Dynamic Delegate라면 성능마저 더 떨어지게 될 것입니다. 제가 생각하기에는 달리 해결책은 없어보입니다. 더 잘 설계하여 완벽하게 제어를 하고 테스트 케이스를 통과하는 수 밖에 없어보입니다.
<br>이 방법을 좀 더 빨리 깨달아서 프로젝트 초기부터 적용 시켰다면 좋았을 것 같은데 이 방법을 좀 늦게 알았습니다. 다음에 만들 프로젝트에서는 당연히 이 방식으로 Tick을 제어하겠지만, 이미 만들어진 코드들을 다 확인해서 이와 같이 수정하기에는 시간적인 비용이 너무 많이 들기 때문에 지금은 수정하지 않았습니다. 예시로 제가 만든 클래스 중에 FireBallTrap이라는 FireBall이 발사되는 함정이 있습니다. 플레이어가 트리거에 들어가면 FireBall이 발사되는 함정인데 이 FireBall의 이동을 Tick으로 처리했습니다. 하지만 이 방법 같이 Actor의 Tick을 키고 끄는 것이 아닌 Bool 값으로 Tick을 제어했습니다. 그렇다는 것은 이 액터가 월드에 존재하는 동안 계속해서 Tick은 호출되게 되는 것입니다. 

### 컴포넌트 설계
객체지향프로그래밍2를 들은 이후에 컴포넌트 패턴에 대하여 궁금해서 그 해 겨울방학 때 이 책을 읽었었습니다. 이 때 직접 c++로 구현도 해보면서 이렇게 동작하는 패턴이구나 하는 것을 느꼈었습니다. 하지만 활용 방법에 대해서는 완벽하게 이해했다고 보긴 어려운 상태라서 Direct X로 프로젝트를 진행할 때 적용하지 못 했습니다. 하지만 Unity나 UE4의 경우 기본적으로 컴포넌트를 제공하고 있기 때문에 어떻게 구동되는지 보고 그를 바탕으로 제작을 했었습니다. 이 프로젝트를 진행하면서 '컴포넌트는 이렇게 만들어야 되구나' 하는 것을 느끼게 됐습니다.  
#### 2019년
컴포넌트를 사용하기 위해서 예제로 쓸 책이나 강의 시간의 코드를 활용하여 무엇을 중심으로 만드는지를 파악하고 따라하는 수준이였습니다. 아직 완벽하게 이해했다고 보기 어려웠던 시기인지라 스스로 만들기엔 실력이 부족했었습니다. 그리고 UE4와 Unity의 Component는 차이가 있어 보였습니다. Unity는 모든 스크립트를 Component로 취급하여 게임 오브젝트에 부착하는 방식이였지만, UE4의 경우는 액터나 컴포넌트에 부착하는 방식이였습니다. 부착하여 기능을 수행하는 것은 같지만 용어가 다르고 UE4의 경우 액터 클래스에 기능을 구현하는 방법도 있다는 점에서 Unity의 게임 오브젝트와 차이가 있었습니다. 이 부분이 더 혼란스럽게 만든 부분이였던 것 같습니다. 제가 이 프로젝트에서 2019년에 만든 컴포넌트들의 경우, 2020년이나 2021년에 교체되거나 수정하는 작업을 추가로 진행하게 됐습니다. 
#### 2020년
어느 정도 익숙해져서 스스로 기능 중심의 컴포넌트를 만들 수 있었습니다. 하지만 '한 클래스에는 한 가지 기능만'이라는 원칙을 잘못 해석해서 실수를 저지르게 됐습니다. 한 가지 기능을 확대 해석하여 비슷하면 그 컴포넌트에 다 구현 해버려서 관리하기 힘들게 만들어 버렸습니다. 그렇게 혼합되버린 컴포넌트가 여러 개 있었습니다. 여기서 그쳤으면 다행이지만 이 이상한 컴포넌트를 상속하여 더 파생 시켜버렸습니다. 이렇게 꼬여버린 클래스가 Stat Component 계열입니다. <br>
처음 생각할 때는 Stat Component에는 캐릭터의 Stat과 관련된 정보들을 모아뒀습니다. 더 정확한 명칭은 HPComponent가 됐어야 했을 것 같습니다. 하지만 HP도 Stat 중 하나이기 때문에 모든 Stat을 관리하는 Component를 구상하게 됐습니다. 역할이 너무 커졌습니다. 그리고 이에 대한 자식 클래스로 PlayerStat과 각 Enemey들의 Stat Component를 만들었습니다. 각 클래스간의 차이는 아주 조금 차이가 나는 정도였고 문제가 되는 점은 '이것도 Stat 아닌가?' 하는 잘못된 판단으로 Stat 컴포넌트에 여러가지가 합쳐진 상태가 됐습니다.<br>
 - Stat Component : Stat(hp,atk)+Movement 정보
 - Player Stat Component : Stat Component + Stamina + Level&Exp 정보 + Combo정보
 - Enemy Stat Componenet : Stat Component + 드랍하는 경험치 + Type 
 - Grunt Stat Component : Enemy Stat Component + Type 정하는 기능
 <br>
  항목별로 잘못된 점은 Stat Component라는 이름 때문에 햇갈리게 됐으니 HPComponent나 DamageControlComponent로 바꾸는게 나았을 것 같습니다. 그리고 UE4에서는 3가지 종류의 Movement Component를 제공하고 있고 이를 상속한 클래스를 이용하여 값을 조정하거나, Owner 액터에서 값을 관리 했어야 됐습니다. 이렇게 된 원인을 Stat의 범위를 어느 값까지 볼 것인지 재대로 판단하지 못 한 것이 원인이였습니다.<br>
 Player Stat Component는 만들 필요가 없었던 컴포넌트 같습니다. 2021년에 Stamina는 분리 했지만, 각 기능 별로 분리해서 구현했어야 됐을 것 같습니다. 이렇게 한 클래스에 여러 가지를 붙여버리니, 다른 프로젝트에 이 코드 활용하려면 고쳐야될 것이 너무 많아서 새로 만드는게 더 빠를 정도였습니다. 경험치와 레벨을 조정하는 컴포넌트로 LevelSystemComponet라고 이름 붙여서 분리하고 ComboSystemComponent로 Combo를 관리하는 컴포넌트를 새로 만드는게 좋았을 것 같습니다.<br>
 Enemy Stat Component와 Grunt Stat Component 역시 만들 필요가 없었습니다. Grunt Character라는 Enemy의 경우, DataTable을 활용하여 랜덤한 스텟을 가진 적으로 만들고 싶어서 Type이라는 개념을 도입했는데 이건 Grunt Character에 넣어두고 BeginPlay시 DataTable의 값을 StatComponent로 보내줘서 해당되는 값으로 설정하는게 맞는 것 같습니다. 이렇게 만들면 굳이 두 컴포넌트를 만들 필요도 없었습니다. 드랍하는 경험치의 경우 PlayerComponet의 해결 방법으로 만든 LevelsystemComponent를 Enemy Character에 부착해서 경험치를 컨트롤하면 될 것 같습니다.<br>
 이 해 만든 Stat Compoent 계열 중, 꼭 필요 했던 것은 StatComponet 뿐이였고 3개는 안 만들어도 됐고 오히려 Player의 경우 만들면 안 되는 컴포넌트를 만들었습니다. 클래스를 만들기 전에 꼭 필요한 클래스인지 생각하고 만들었어야 됐는데 일정에 맞게 구현하려다보니 '이런 기능 있으면 좋겠다.' 는 생각이 들면 바로 클래스로 만들어서 사용하려고 했습니다. 컴포넌트를 만들 때, 어떤 기능을 수행할지 생각하고 중복되는 기능이 없는지 생각해야 되겠다는 것을 깨달았습니다. 

#### 2021년
2020년 10월 중, 급하게 만든 코드를 파악하는 작업을 통하여 위와 같은 사실을 알게 됐지만, 여러 곳에 연결된 상태라 손을 쓰기 힘들었습니다. 그래도 분리하는 작업은 가능할 것 같아서 Player Stat Component에서 Stamina 부분을 분리해서 Statmina Component로 새로 만들었습니다. 그리고 Gunner라는 Enemy를 재구성하면서 Component를 기능별로 분리하는 설계를 진행했습니다. Gunner의 경우, 3가지 Component를 필요로 하는 설계를 짰습니다. State, Stat, Mag이라는 Compnent입니다. 이 중 Stat은 기존의 Enemy Stat과 다른 클래스로 만들었습니다. <br>
각 컴포넌트의 기능입니다.
- State : 운동 상태와 애니메이션에서 사용되는 상태 정보를 다룹니다.
- Stat : 채력과 공격력, 경험치만 다룹니다. 위의 Enemy Stat과 같은 역할을 하지만 다른 구조로 만들었습니다.
- Mag : 생성한 총알 객체들을 관리하는 메니저 형태의 클래스입니다.
<br>
State에 운동상태를 다루게 된 이유는 애니메이션의 FSM 때문입니다. FSM의 상태 전환에 사용되는 값을 이 컴포넌트가 저장하고 필요하면 알려주게 했습니다. Stat은 꼭 필요한 Stat 정보만을 남겨뒀습니다. Mag의 경우, 오브젝트 풀링을 통해 생성한 총알 객체들을 관리하는 목적으로 만든 컴포넌트입니다. 원래 있던 Gunner라는 클래스를 블루프린트에서 C++로 바꾼 것이기 때문에 게임에서 문제 없이 작동했지만, 이 캐릭터만 State 컴포넌트와 독특한 Stat 컴포넌트를 사용하면 전체 구조가 더 이상하게 느껴졌습니다. 또 Mag이라는 이름의 컴포넌트는 무기가 가지고 있는게 맞는 것 같고, 무기 클래스를 만들면 다양한 무기를 통해 표현할 수 있는 것이 늘어납니다. 그래서 다시 구조를 바꿨습니다.<br>

```c++
class ESCAPEGAME_API AEnemyCharacter_Gunner : public AEnemyCharacter
{
protected:
	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, meta = (AllowPrivateAccess = "true"))
	UStatComponent_Gunner* StatComponent;
	UPROPERTY(BlueprintReadWrite, VisibleInstanceOnly, Category = "Weapon", meta = (AllowPrivateAccess = true))
	TSoftObjectPtr<class AWeapon> Weapon;
};

UENUM(BlueprintType)
enum class EGunnerState : uint8
{
	E_Idle UMETA(DisplayName = Idle),
	E_ADS UMETA(DisplayName = ADS),
	E_Attack UMETA(DisplayName = Attack),
	E_Crouch UMETA(DisplayName = Crouch)
	
};

class ESCAPEGAME_API UStatComponent_Gunner : public UStatComponent_Enemy
{
	void SetState(EGunnerState NewState);
	EGunnerState GetState();

};
class ESCAPEGAME_API AWeapon : public AActor
{
protected:
	UPROPERTY(BlueprintReadWrite, VisibleInstanceOnly, meta = (AllowPrivateAccess = true))
	UComponent_Mag* Mag;
};
```
이름 짓는 규칙이 불규칙하게 된 이유는 어떻게하면 더 잘 보이고 잘 구분되게 이름을 작성할 수 있을지 여러 방법으로 작성해보고 비교하고 있기 때문입니다. abc 순으로 정렬되게 해보고 부모를 앞에 적어서 구분하기도 해보고 생각나는 방법을 다 썼지만 역시 이미 정해진 규칙대로 적는게 가장 나았습니다. <br>
3개로 만들었던 컴포넌트를 합치고 분리했습니다. 결국 새로 만들었던 컴포넌트는 사용되지 않고 폐기됐고 기존의 Enemy Stat Component를 상속하고 State Component의 기능을 합쳤습니다. <br>
이 과정에서 문제가 발생된 원인은 StatComponent를 처음 정의할 때, 정확하게 정하지 않고 State와 합쳐 버린 것부터 꼬이기 시작했고 고치기 위해서는 전부 다 바꿔야되기에 못 고치게 됐습니다. 컴포넌트를 만들 때 정확히 무엇을 할지 정의하고 컴포넌트 간의 상호작용은 없도록 하되 필요하다면 Onwer Actor가 값을 가져와서 건내주는 중계자 역할을 해야된다고 생각합니다. 어차피 Owner Actor는 두 컴포넌트를 가지고 있고 어떻게 구성됐는지 include 된 상태라 알고 있습니다. 그렇기에 Get과 Set을 이용하여 값을 주고 받는 작용을 정의하는게 나을 것 같습니다.<br><br>
UI를 이용한 상호작용에 컴포넌트가 필요한 경우도 있었습니다. 이 경우에 디커플링을 유지하면서 UI를 수정하기에는 함수 호출이 너무 늘어나게 됐습니다. 이를 줄이는 방법으로 사용한 방법은 WeakPointer를 통해서 Componet를 받아 오는 방법입니다. 
```c++
class ESCAPEGAME_API UGameWidget : public UUserWidget
{
	UPROPERTY(BlueprintReadOnly, Category = "Custom", meta = (AllowPrivateAccess = "true"))
	TWeakObjectPtr<class UStatComponent_Player>CurrentPlayerStat;
	UPROPERTY(BlueprintReadOnly, Category = "Custom", meta = (AllowPrivateAccess = "true"))
	TWeakObjectPtr<class UComponent_Inventory>CurrentPlayerInventory;
	UPROPERTY(BlueprintReadOnly, Category = "Custom", meta = (AllowPrivateAccess = "true"))
	TWeakObjectPtr<class UComponent_Fury>CurrentPlayerFury;
	UPROPERTY(BlueprintReadOnly, Category = "Custom", meta = (AllowPrivateAccess = "true"))
	TWeakObjectPtr<class UComponent_TimeLimit>CurrentPlayerTimeLimit;
	UPROPERTY(BlueprintReadOnly, Category = "Custom", meta = (AllowPrivateAccess = "true"))
	TWeakObjectPtr<class UComponent_Stamina>CurrentPlayerStamina;
};
```
제가 HUD Widget으로 시각적 표시를 위해 필요했던 컴포넌트들입니다. HUD Widget은 Controller 클래스가 가지고 있고 위젯을 생성한 다음, Player의 컴포넌트를 가져와서 서로 연결 시키는 작업을 진행했습니다. Onwer Actor 이외의 부분에서 커플링이 일어나게 된다면 스마트 포인터로 처리하는 것이 좋은 것 같습니다. 특히, WeakPointer의 특성상 reference counter가 증가하지 않기 때문에 가비지 콜렉터의 문제가 발생되지 않을 것으로 기대되기 때문입니다.<br>

#### 컴포넌트 설계 결론
컴포넌트를 만들고 활용하면서 얻은 경험을 바탕으로 그 이후 컴포넌트를 만들 때는 이렇게 하기로 정했습니다.

1. 컴포넌트는 이름에 맞는 기능 하나만 수행할 것
2. 둘 이상의 기능을 수행하게 된다면 햇갈리게 되고 이를 상속하면 이번 일처럼 문제가 커지게 된다.
3. 컴포넌트 간의 상호작용이 꼭 필요하다면 Owner Actor가 Get과 Set을 이용하여 조정하고, 그 이외의 부분에서 사용되지 않도록 한다.
4. Owner Actor가 Get으로 컴포넌트를 반환하게 된다면 꼭 const로 수정 못 하게 해야된다.
5. Widget 같이 직접 가리키는게 더 나을 경우에는 꼭 Weak Pointer를 사용할 것


### 싱글톤 패턴이 적용 가능했던 것

UE4에서는 Unity와 같은 방식으로 싱글톤 클래스를 만들 수 없었습니다. 그래서 엔진에 대해 조사를 해본 결과, 프로젝트 하나당 한 가지의 싱글톤 클래스를 지정해서 사용할 수 있다는 점을 발견 했습니다. 하지만 이 것은 에디터에서 플레이가 종료되면 사리지는 Game Instanace라는 클래스와 다르게 에디터가 켜져 있는 동안 계속 실행상태에 있다는 점입니다. 그렇다는 것은 패키징한 게임의 경우 Game Instance처럼 게임이 종료되면 사라지겠지만, 에디터에서 테스트를 하는 작업을 하는 동안은 계속 실행 상태라는 점입니다. 이 점 때문에 관리하기 힘들어서 이 방법은 포기하고 월드에 매니저 역할을 하는 클래스를 단 하나만 배치하는 식으로 작업을 했습니다. UE4는 레벨에 존재하는 것에 대해서 에디터로 값을 추적할 수 있어서 그렇게 했습니다. <br>
싱글톤 역할을 하지만 싱글톤이 아닌 클래스로 AStarFinder가 있습니다. 이 클래스는 이름대로 길을 찾는 것을 도와주는 클래스입니다. 저는 이 프로젝트에서 길찾기를 위한 노드를 트리 형태로 만들고 탐색 방법으로 좌표 공간의 거리를 비교하는 AStar 방식을 한번 실행이 가능한지 궁금해서 적용시켜 보았습니다. 원하는 경로를 찾아주는데 성공하긴 했지만 역시 트리로 만든 길찾기 시스템이라면 트리를 검색하는 알고리즘으로 구현하는 것이 더 성능이 좋다는 점만 확인했습니다. 아마 다시는 이 방식으로 구현하지 않을 것 같습니다. 이 게임의 경우처럼 실내의 맵이라면 Tree 탐색하는게 더 빠를 것입니다. <br>

```c++
class ESCAPEGAME_API UEGGameInstance : public UGameInstance
{
	bool SetAStarFinder(class AAStarFinder* Object);
	TWeakObjectPtr<class AAStarFinder>AStarFinder;
};
```
Unity나 C++ 같은 방식으로 구현하는 것 대신에 비슷하게 만들기로 했습니다. 싱글톤처럼 작동하는 Game Instance 클래스를 활용하여 만들었습니다. 이 클래스는 앞서 설명드렸듯이 게임이 켜진 순간부터 꺼지기까지 존재합니다. 그렇기 때문에 여기에 Finder를 가리키게 하면은 비슷하게 보일 것 같았습니다. 그리고 Finder가 여러 개라도 하나만 가리킬 것이고 작동하기 위해서는 GameInstance가 가리키는 Finder만 작동하기 때문에 Finder가 여러 개가 생긴다고 해도 문제 될 것은 없습니다. 
```c++
void AAStarFinder::PostInitializeComponents()
{
	Super::PostInitializeComponents();
	auto World = GetWorld();
	if (!World)
	{
		return;
	}
	auto GameInstance = Cast<UEGGameInstance>(World->GetGameInstance());
	if (!GameInstance)return;

	if (GameInstance->SetAStarFinder(this))
		EGLOG(Warning, TEXT("Regist astar finder"));

}
```
Unity의 AWake와 비슷하게 게임이 시작되기 전, 각 액터들의 컴포넌트들이 초기화되면 호출되는 PostInitializeComponents()에서 자기 스스로를 GameInstance에 등록하게 했습니다. 등록이 성공하면 Log를 남기게 했습니다. 이렇게 했기 대문에 만약 Finder가 100개가 되더라도 GameInstance가 가리키는 것은 하나기 때문에 문제될 것이 없습니다.<br>

```c++
void AAstarNode::BeginPlay()
{
	Super::BeginPlay();
	auto World = GetWorld();
	if (!World)
	{
		return;
	}
	auto GameInstance = Cast<UEGGameInstance>(World->GetGameInstance());
	if (!GameInstance)return;

	auto finder = GameInstance->GetAStarFinder();
	if (finder==nullptr) {
		EGLOG(Error, TEXT("Can't find finder"));
		return;
	}

	finder->AddNode(this);

	if (bIsGoalNode)
	{
		finder->SetGoalPoint(this);

	}
	if (bIsKeyNode)
	{
		finder->SetKeyPoint(this);

	}
	Deactivate();
}
```
그리고 노드들은 BeginPlay에서 Game Instance에서 Finder를 찾아서 Node들이 스스로 Finder의 노드 리스트에 등록되게 됩니다. 이렇게 만들면 에디터에서 디버깅 할 때, 레벨의 액터 리스트에 Finder가 있기 때문에 쉽게 값을 확인할 수 있고 GameInstance를 활용하여 싱글톤처럼 보이게 만들 수 있었습니다. 이 방법의 단점은 길찾기가 필요한 레벨마다 직접 Finder를 배치해야되는 점입니다. BeginPlay는 게임이 시작 가능한 상태가 되면 호출 되기 때문입니다. 만약 노드들은 레벨에 배치하고 Finder를 게임이 시작하면 그 때 생성되게 한다면, 노드들이 BeginPlay를 호출하는 시점에 Finder가 존재하지 않는 경우가 생기게 됩니다. 이렇게 되면 Finder는 동작하지 않습니다. 이 점이 이런 구현 방법의 치명적인 결함이자 단점인 것 같습니다.

#### 싱글톤 패턴 결론
편리하게 사용할 수 있는 패턴이기 때문에 친숙하지만 UE4의 환경에서 싱글톤을 생성하는 것은 아직 좀 어색했습니다. 싱글톤 패턴을 만드는 방법을 찾아서 구현한 것이 아닌 GameInstance의 특성을 활용하여 싱글톤처럼 보이게 만든 것이라 완벽하게 싱글톤이라고 보기엔 힘든 점이 있습니다. 방법을 이제 찾아서 다음 프로젝트에 적용 시킬 것이지만 생각해보기에는 UObject라는 레벨에 배치할 수 없지만, UE4에서 메모리 추적이 가능한 객체를 활요하여 만들 수 있을 것 같습니다.

### 프로토타입 
게임에서 사용되는 Enemy Character 계열과 Skill Container라는 Component 계열, Item종류들은 이렇게 구현하였습니다. 
```c++
class ESCAPEGAME_API AEnemyCharacter : public AGameCharacter
{
public:	
    virtual void Attack() PURE_VIRTUAL(AEnemyCharacter::Attack,);
};
class ESCAPEGAME_API UComponent_SkillContainer : public UActorComponent
{
public:
    virtual void UseSkill(const AActor& TargetActor,const FVector& Direction , int n_Count=1) PURE_VIRTUAL(UComponent_SkillContainer::UseSkill,  );
};
class ESCAPEGAME_API AItemActor : public AActor
{
	//Use This Item
	virtual void UseMe(ACharacter* UserActor) PURE_VIRTUAL(AItemActor::UseMe, ;);
};
	

```
메소드 중 한 함수를 Pure virtual로 선언하여 파생되는 자식 클래스들에게 이 함수를 강제로 만들게 했습니다. UE4의 UCLASS라는 메크로에 Abstract라는 메크로가 있습니다. 이 것을 활용하면 Pure virtual을 활용한 방식을 사용하지 않아도 레벨에 배치할 수 없습니다. 하지만 이번 프로젝트에서는 Pure virtual을 활용하여 UE4보다 C++에 좀 더 가까운 형태로 만들고 싶었습니다. <br>


- Enemy Character : Grunt, Gunner, Boss
- Skill Container : PlayerFury, Player Hit Effect, ProjectileType
- Item : Recover, CardKey
<br>
이 3가지 유형에 대하여 프로토타입의 패턴이 적용 됐던 것 같습니다.<br>
우선 Enemy 계열의 경우, Behavior Tree를 통하여 AI가 동작하기 때문에 공격하는 노드를 만들어야 됐습니다. 만약 Enemy Character에서 Attack이라는 것을 만들지 않았더라면 모든 공격에 대하여 노드를 만들어야 됐지만, Pure Virtual로 선언하고 자식 클래스들이 각자의 공격 방식을 표현했기 때문에 여러 개를 만들지 않아도 됐습니다. 하지만, 그 캐릭터의 고유한 특징이 되는 공격은 따로 만들어야 됐기 때문에 큰 이득은 보지 못 했지만 이렇게 구현하는 방법을 생각해보게 됐습니다. <br>
Skill Container의 경우 해당 객체를 호출하여 Use Skill이라는 메소드를 호출했습니다. 업케스팅 처리를 하지 않아서 이것 역시 크게 이득본 경우는 아니였습니다.<br>
하지만 Item의 경우는 달랐습니다. 제가 Item을 관리/사용하는 인벤토리를 만들 때 이득을 봤습니다.

```c++
class ESCAPEGAME_API UComponent_Inventory : public UActorComponent
{
private:
	UPROPERTY(EditAnywhere, Category = "Items")
		TMap<FName,  FItemDataInfo> Items;
};
```
저는 아이템을 이렇게 보관하는 컴포넌트를 만들었습니다. 아이템 고유의 ID와 아이템에 대한 데이터를 저장한 구조체를 활용했습니다.

```c++
USTRUCT(BlueprintType, meta = (ToolTip = "인벤토리에 저장되는 아이템에 대한 정보"))
struct  FItemDataInfo
{
	private:
	//Sort of this item
	UPROPERTY(EditAnywhere, BlueprintReadOnly, meta = (AllowPrivateAccess = "true"))
	TWeakObjectPtr<AItemActor> Item;
	
	UPROPERTY(Transient, VisibleAnywhere, BlueprintReadOnly, meta = (AllowPrivateAccess = "true"))
		int n_item;
};
```
구조체 내부에는 아이템의 사용, 추가, 정보 등록을 제공하는 함수가 있고 아이템의 정보를 ItemActor로 보관했습니다. 두 아이템의 사용 방법은 각각 달랐습니다. Recover 아이템의 경우는 사용자가 키를 눌러서 HP를 회복하는 방식을 구현했지만, CardKey의 경우는 잠긴 문의 트리거에 플레이어가 들어갈 경우, 인벤토리에 카드키가 있는지 검사하고 있다면 사용하게 만드는 방식으로 구현했습니다. 각기 다른 방법으로 구동되기 때문에 pure virtual을 선언하지 않았다면 다운 캐스팅 하게 됐지만, pure virtual을 통하여 고유의 기능을 수행할 수 있었습니다.<br>
만약 pure virtual 사용하지 않았다면 아마 재대로 작동되지 않았을 것입니다. Item Actor의 Use Me가 호출될 것이기에 다운 캐스팅을 진행하게 됐을 것입니다.

#### 프로토타입 결론
저는 이렇게 구현하는게 프로토타입이 될줄 모르고 이렇게 만드는게 좋을 것 같다고 생각하고 만들었습니다. 우연히 비슷하게 구현하게 됐습니다. 이 방식의 핵심은 pure virtual을 통한 부모 클래스를 추상 클래스로 만드는 것 같습니다. 부모가 추상 클래스가 됨으로서 자식들을 구현할 때 강제로 구현하게 만들면서 얻게되는 이득인 것 같습니다.<br>
이 구조의 단점이라면 pure virtual 그 자체일 것 같습니다. UE4의 경우, 가상 함수가 호출됐습니다 라는 메시지와 함께 엔진이 꺼지는 버그가 있습니다. 가상 함수를 사용하게 된다면 이 위험성이 따르게 됩니다. 원인 역시 디버깅을 하지 않는다면 제대로 알려주지 않고 이 버그는 아주 드물게 갑자기 나타나는 버그라서 왜 발생 했는지 알기가 힘듭니다. UE4에서 사용할거라면 인터페이스를 활용하는 것이 더 나을 것 같습니다. 

# 객체지향프로그램2 - 간이게임제작

https://github.com/beomjoo90/YoungWookChoi/blob/master/9%EC%9B%94%2020%EC%9D%BC%20%EA%B0%84%EC%9D%B4%EA%B2%8C%EC%9E%84%EC%A0%9C%EC%9E%91.cpp

## 개요
강의 시간에 만들었던 첫 과제로 기억하고 있습니다. 그 때 이후로 이 코드를 처음 보는 것 같습니다. 이 과제를 고른 이유는 이 과제가 가장 오래 됐기 때문에 적용할 수 있었던 패턴이 눈에 잘 보이기 때문입니다. 이 과제는 직선 위에서 적을 쏴서 맞추는 것으로 기억하고 있습니다. 당시 교수님께서 '이거 나중에 알아보기 힘들거다.'라고 말씀해주셨는데 알아보기 힘듭니다. 우선 H랑 cpp를 분리하고 클래스별로 분리를 했어야 됐는데 한 파일에 이것을 작성하니 알아보기 어렵습니다. 전체적으로 문제가 많은 코드로 보입니다. 당시 저는 맴버변수를 위로 올리고 함수를 밑으로 내려야 되는 줄 알고 이렇게 적었는데 
## 조작에 대한 처리
이 게임은 Screen 클래스에서 업데이트를 하면서 입력을 처리하고 있습니다. 스크린과 입력 부분을 분리시켜야 됐습니다. 더 자세하게 구현하게 된다면 쓰레드를 분리 했을 것 같습니다. 게임에 대한 처리를 담당하는 쓰레드와 랜더링 해주는 쓰레드를 분리해서 각 쓰레드에서 담당하게 만들었을 것입니다. 각 쓰레드가 접근할 수 있는 싱글톤 클래스를 하나 만들어서 객체들의 정보를 각자 확인할 수 있게 하면서 동기화 처리 또한 실시하여 동시에 접근하는 문제를 해결 했을 것입니다. 쓰레드까지 분리 했다면 입력에 대한 처리를 담당하는 클래스를 하나 만들었을 것입니다. Controller 클래스는 Player 객체와 연결되어 Player에 대한 명령을 내리는 싱글톤 클래스로 만들 것입니다. 그리고 명령에 대한 처리를 명령 객체를 사용하여 만드는 것보단 키보드 입력을 받아 그 즉시 명령을 처리하는 방식을 쓸 것 같습니다. 그리고 명령에 대한 입력키는 txt로 분리해서 그 값을 불러와서 기능을 수행하게 할 것 같습니다. 명령 객체 패턴을 사용하지 않는 것은 코드 양이 너무 늘어나서 간이 게임이 아니라 게임 제작이 될 것 같기 때문입니다. 이미 쓰레드로 처리하는 것부터 저는 이게 간이 게임을 벗어나는 설계 같습니다. 각 키에 대한 명령을 정의하여 Player를 이동/공격 명령을 내리게 만들 것입니다.<br>
이 과정에서 생기는 것은 이렇습니다.<br>
- Game Therad, Render Thread의 생성 - 종료 조건 게임 종료 명령
- 게임에 존재하는 객체들에 대한 정보를 관리하는 매니저 클래스 - 싱글톤
- 플레이어를 조작하는 Controller 클래스 - 싱글톤
- 명령의 처리는 while과 kbhit을 이용합니다.
<br>

## 컴포넌트로 기능을 구분
캐릭터의 좌표를 직접 움직이기보다는 Movement 컴포넌트를 추가하고 캐릭터의 update가 호출 될 때, update를 진행할 수 있게 설계할 것 같습니다. Movement 컴포넌트가 다루게 될 것들은 좌표와 움직임입니다. 좌표를 따로 관리하는 컴포넌트를 만들기보다는 Movement라는 뜻대로 운동성과 관련된 것들을 여기서 모두 처리하는 것이 나을 것 같습니다. 괜히 분리했다가 커플링 생기면 분리 안 한게 낫습니다. 그리고 Movement를 역시 총알에도 적용시켜 총알이 날아가는 것을 표현할 것 같습니다. 그 다음에 만들 컴포넌트는 채력을 관리하는 컴포넌트와 공격을 담당하는 컴포넌트입니다. 둘을 분리 시킨 이유는 채력만 관리하는 것이 둘 다 관리하는 것보다 낫다는 것을 직접 경험했기 때문입니다. 데미지를 입으면 그 양을 Get으로 값을 넘겨주기 때문에 같이 둘 필요는 없어보입니다. 점수를 담당하는 컴포넌트도 필요할 것입니다. 얼마나 오래 살았고 몇 마리를 잡았는지 기록을 해두고 txt로 저장한다면 전체 플레이어의 성적을 남길 수 있습니다. score 컴포넌트는 죽었을 때 주는 점수와 점수를 받는 기능, 점수를 스크린으로 넘겨주는 기능이 있으면 될 것입니다. 마지막으로 피격시 얼굴이 변하는 것을 담당하는 컴포넌트도 만드는게 나을 것 같습니다. 데미지를 입는 이벤트 때 발생하기 때문에 채력을 담당하는 컴포넌트와 커플링이 되는 경우는 없을 것입니다. 
```c++
//기본 컴포넌트
class GameComponent
{
public:
	GameComponent(){}
	virtual ~GameComponent(){}
	vitual void Update(float DeltaTime)=0;
	virtual void BeginGame()=0;
protected:
	GameCharacter* Owner;
};
// 채력 컴포넌트
class HPComponent:public GameComponent
{
	public:
	HPComponent(){}
	virtual ~HPComponent(){}
	virtual void Update(float DeltaTime)override;
	virtual void BeginGame()override;
};
// 공격 컴포넌트
class AttackComponent : public GameCompoent
{
public:
 	AttackComponent(){}
	virtual  ~ AttackComponent(){}
	virtual void Update(float DeltaTime)override;
	virtual void BeginGame()override;
};
// 무브먼트
class MovementComponent : public GameComponent
{
	//...
}
// 점수 컴포넌트
class ScoreComponent : public GameComponent
{
	//...
}
//모양이 변하는 컴포넌트
class ShapeComponent : public GameComponent
{
	//....
}

```
## 게임의 루프
### 랜더링
지금 만들어진 프로그램을 보면 while의 무한 루프로 게임이 구동되고 있지만 게임 엔진처럼 작동하진 않습니다. 단순히 반복만 하고 있습니다. 게임의 객체를 담당하는 오브젝트에 등록하는 과정도 추가해야 되고 어떤 객체를 먼저 업데이틀 해야되는지 정해야 됩니다. 또 업데이트가 된 정보는 랜더링 쓰레드에서 그려야 됩니다. 랜더링을 정해진 시간마다 하게 된다면 게임이 너무 빨라도 느려도 안 됩니다. 이 문제를 해결하기 위해서는 매니저 클래스에서 플래그나 명령을 보내서 그리라고 할 때 그리는게 나을 것 같습니다. 모든 업데이트가 끝난 후, 그림을 그리라고 명령을 하고 게임 쓰레드는 랜더링이 될 때까지 기다리고 랜더링이 끝나면 다시 시작하는 방법도 있을 것 같습니다. 이 방법이 좀 렉 걸리는 것처럼 보일 수 있기도하고 두 개의 쓰레드를 나눈 의미가 퇴색되는 것 같습니다. <br>
게임에서 위치가 바뀌는 경우는 Movement Component가 업데이트 될 때입니다. 이 때 쓰레드 동기화를 진행시켜서 랜더링 하는 것이 올바른 해결책인 것 같습니다. 위치가 업데이트 될 대 랜더링 쓰레드가 접근하게 된다면 실제 위치와 맞지 않는 위치에 랜더링 될 수 있기 때문입니다.
### 게임 쓰레드
게임 쓰레드에서 게임 루프에 대한 처리는 단순한 while문 구조를 띄는 것보단 좀 더 게임처럼 보일 필요가 있습니다. 게임 엔진을 참고해서 어떤 순서로 업데이트가 되고 객체의 수명주기를 어떻게 할 것인지 참고해서 설계를 하는 것이 좋을 것 같습니다. 등록된 객체들을 순서대로 처리하는 수 밖에 없습니다. 각 컴포넌트와 객체에 대한 처리는 이렇게 할 것 같습니다.

```c++
vector<GameCharacter>HaveMovement.MovementComponent.update(deltaTime);
vector<GameCharacter>HaveAttack.AttackCompoent.update(deltaTime);
vector<GameCharacter>HaveShape.ShapeComponent.update(deltaTime);
vector<GameCharacter>HaveScroe.ScoreComponent.update(deltaTime);
vector<GameCharacter>GameCharacters.update(deltaTime);
```
좌표가 움직이는 객체들의 배열을 먼저 업데이트한 후, 공격이 가능한 객체들을 업데이트해서 범위에 들어갔는지 체크하고 데미지를 입힙니다. 데미지를 입힌 후, 피격시 모양을 바꿔줍니다. 마지막으로 스코어를 얻었을 경우, 스코어를 업데이트해서 랜더링 시키게 합니다.
실제 게임에서는 이렇게 컴포넌트별로 순서를 정해서 업데이틀 할 것 같진 않지만 이렇게 처리한다면 자연스럽게 처리가 될 것 같습니다. 마지막으로 캐릭터들을 업데이트해서 사라져야될 객체는 사라지게 해줍니다. 이 업데이트 전에 동기화 기법을 시작하고 모든 객체의 업데이트가 끝나면 벗어나게 하고 쓰레드를 잠시 쉬게 해주면 자연스럽게 표현할 수 있을 것 같습니다.

## 결론
 처음 작성해본 500줄 코드 분량을 보니 이 코드를 작성하는데 너무 오래 걸렸던 것이 기억이 떠오릅니다. 이 간이 게임에 대해 어떤 패턴을 적용시킬 수 있을지 생각해보니 마음만 먹는다면 책에 나온 모든 내용을 적용시킬 수 있을 것 같습니다.  게임 엔진을 이요한 개발보다 더 자유로운 개발환경이기 때문에 적용 시키는데 제한이 없지만 이 제한이 없다는 것은 틀이 없다는 것이기에 어려운 작업인 것 같습니다. 이 패턴들을 바탕으로 게임 엔진을 개발해내는 것이 게임을 제작하는 것보다 더 어려운 작업이 될 것 같습니다.