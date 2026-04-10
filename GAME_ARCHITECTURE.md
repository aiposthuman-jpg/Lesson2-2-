# 🏗️ Архітектура гри: "Moto Stunt Champions"

## 📐 Загальна архітектура

```
┌─────────────────────────────────────────────────────────────┐
│                    MOTO STUNT CHAMPIONS                      │
│                     Unity 3D Game                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   GAME       │  │   PHYSICS    │  │   RENDER     │      │
│  │   MANAGER    │  │   ENGINE     │  │   SYSTEM     │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                 │               │
│  ┌──────┴─────────────────┴─────────────────┴───────┐      │
│  │              CORE GAME LOOP                       │      │
│  └─────────────────────┬─────────────────────────────┘      │
│                        │                                    │
│  ┌─────────────────────┴────────────────────────────┐       │
│  │             GAME SYSTEMS                          │       │
│  ├──────────┬──────────┬──────────┬─────────────────┤       │
│  │ HERO     │ EQUIP    │ CARD     │ PROGRESSION     │       │
│  │ SYSTEM   │ SYSTEM   │ SYSTEM   │ SYSTEM          │       │
│  └──────────┴──────────┴──────────┴─────────────────┘       │
│                                                             │
│  ┌──────────────────────────────────────────────────┐       │
│  │              LEVEL SYSTEM                         │       │
│  ├──────────┬──────────┬────────────────────────────┤       │
│  │ PROCED   │ DYNAMIC  │ BIOME                      │       │
│  │ GENERAT  │ ELEMENTS │ GENERATOR                  │       │
│  └──────────┴──────────┴────────────────────────────┘       │
│                                                             │
│  ┌──────────────────────────────────────────────────┐       │
│  │              ONLINE / AI SYSTEM                   │       │
│  ├──────────┬───────────────────────────────────────┤       │
│  │ AI BOT   │ LEADERBOARD                           │       │
│  │ CONTROLL │ (Optional)                            │       │
│  └──────────┴───────────────────────────────────────┘       │
│                                                             │
│  ┌──────────────────────────────────────────────────┐       │
│  │              UI / AUDIO                           │       │
│  ├──────────┬───────────────────────────────────────┤       │
│  │ HUD      │ SOUND                                 │       │
│  │ MENUS    │ MANAGER                               │       │
│  └──────────┴───────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────┘
```

---

## 🏗️ Структура проєкту Unity

```
MotoStuntChampions/
│
├── Assets/
│   ├── _Game/
│   │   ├── Scripts/
│   │   │   ├── Core/
│   │   │   │   ├── GameManager.cs
│   │   │   │   ├── GameStates.cs
│   │   │   │   ├── SceneLoader.cs
│   │   │   │   └── EventBus.cs
│   │   │   │
│   │   │   ├── Player/
│   │   │   │   ├── PlayerController.cs
│   │   │   │   ├── MotorcyclePhysics.cs
│   │   │   │   ├── StuntDetector.cs
│   │   │   │   ├── CameraController.cs
│   │   │   │   └── PlayerInput.cs
│   │   │   │
│   │   │   ├── Hero/
│   │   │   │   ├── HeroData.cs (ScriptableObject)
│   │   │   │   ├── HeroManager.cs
│   │   │   │   ├── HeroStats.cs
│   │   │   │   └── PassiveAbility.cs
│   │   │   │
│   │   │   ├── Equipment/
│   │   │   │   ├── EquipmentData.cs (ScriptableObject)
│   │   │   │   ├── EquipmentManager.cs
│   │   │   │   ├── EquipmentSlot.cs
│   │   │   │   └── EquipmentUpgrader.cs
│   │   │   │
│   │   │   ├── Card/
│   │   │   │   ├── CardData.cs (ScriptableObject)
│   │   │   │   ├── CardManager.cs
│   │   │   │   ├── CardAbility.cs
│   │   │   │   ├── CardUI.cs
│   │   │   │   └── CardEffectApplier.cs
│   │   │   │
│   │   │   ├── Motorcycle/
│   │   │   │   ├── MotorcycleData.cs (ScriptableObject)
│   │   │   │   ├── MotorcycleStats.cs
│   │   │   │   ├── MotorcycleCustomizer.cs
│   │   │   │   ├── EngineComponent.cs
│   │   │   │   ├── SuspensionComponent.cs
│   │   │   │   ├── TireComponent.cs
│   │   │   │   └── BrakeComponent.cs
│   │   │   │
│   │   │   ├── Level/
│   │   │   │   ├── LevelGenerator.cs
│   │   │   │   ├── BiomeGenerator.cs
│   │   │   │   ├── TrackSegment.cs
│   │   │   │   ├── ObstaclePlacer.cs
│   │   │   │   ├── DynamicElementController.cs
│   │   │   │   ├── WeatherController.cs
│   │   │   │   └── FinishLine.cs
│   │   │   │
│   │   │   ├── AI/
│   │   │   │   ├── AIBotController.cs
│   │   │   │   ├── AIDifficultyScaler.cs
│   │   │   │   ├── AIRacingLine.cs
│   │   │   │   └── AIDecisionMaker.cs
│   │   │   │
│   │   │   ├── Progression/
│   │   │   │   ├── PlayerProgress.cs
│   │   │   │   ├── ReputationManager.cs
│   │   │   │   ├── TournamentManager.cs
│   │   │   │   ├── LevelSystem.cs
│   │   │   │   └── UnlockManager.cs
│   │   │   │
│   │   │   ├── Tournament/
│   │   │   │   ├── TournamentData.cs (ScriptableObject)
│   │   │   │   ├── TournamentManager.cs
│   │   │   │   ├── RaceSession.cs
│   │   │   │   └── BossRace.cs
│   │   │   │
│   │   │   ├── UI/
│   │   │   │   ├── HUD/
│   │   │   │   │   ├── Speedometer.cs
│   │   │   │   │   ├── StuntScoreDisplay.cs
│   │   │   │   │   ├── CardDisplay.cs
│   │   │   │   │   ├── MiniMap.cs
│   │   │   │   │   └── TimerDisplay.cs
│   │   │   │   ├── Menus/
│   │   │   │   │   ├── MainMenu.cs
│   │   │   │   │   ├── HeroSelectMenu.cs
│   │   │   │   │   ├── EquipmentMenu.cs
│   │   │   │   │   ├── TournamentMenu.cs
│   │   │   │   │   ├── CustomizationMenu.cs
│   │   │   │   │   └── SettingsMenu.cs
│   │   │   │   └── Popups/
│   │   │   │       ├── GameOverPopup.cs
│   │   │   │       ├── VictoryPopup.cs
│   │   │   │       ├── RewardPopup.cs
│   │   │   │       └── ConfirmPopup.cs
│   │   │   │
│   │   │   ├── Audio/
│   │   │   │   ├── AudioManager.cs
│   │   │   │   ├── EngineSound.cs
│   │   │   │   ├── StuntSound.cs
│   │   │   │   └── MusicController.cs
│   │   │   │
│   │   │   ├── Utils/
│   │   │   │   ├── ObjectPool.cs
│   │   │   │   ├── Extensions.cs
│   │   │   │   ├── SaveSystem.cs
│   │   │   │   └── SeedGenerator.cs
│   │   │   │
│   │   │   └── Online/
│   │   │       ├── GhostSystem.cs
│   │   │       ├── LeaderboardManager.cs
│   │   │       └── TrackShare.cs
│   │   │
│   │   ├── Prefabs/
│   │   │   ├── Player/
│   │   │   │   ├── Motorcycle.prefab
│   │   │   │   └── Rider.prefab
│   │   │   ├── AI/
│   │   │   │   ├── AIBot_Motorcycle.prefab
│   │   │   │   └── AIBot_Rider.prefab
│   │   │   ├── Track/
│   │   │   │   ├── Segments/
│   │   │   │   │   ├── StraightSegment.prefab
│   │   │   │   │   ├── CurveSegment.prefab
│   │   │   │   │   ├── RampSegment.prefab
│   │   │   │   │   └── JumpSegment.prefab
│   │   │   │   ├── Obstacles/
│   │   │   │   │   ├── Barrier.prefab
│   │   │   │   │   ├── MovingPlatform.prefab
│   │   │   │   │   ├── CollapsingRamp.prefab
│   │   │   │   │   └── StaticObstacle.prefab
│   │   │   │   └── Environment/
│   │   │   │       ├── JungleEnvironment.prefab
│   │   │   │       ├── WarehouseEnvironment.prefab
│   │   │   │       ├── JunkyardEnvironment.prefab
│   │   │   │       ├── CityEnvironment.prefab
│   │   │   │       ├── DesertEnvironment.prefab
│   │   │   │       └── IceEnvironment.prefab
│   │   │   ├── UI/
│   │   │   │   ├── HUDCanvas.prefab
│   │   │   │   ├── CardSlot.prefab
│   │   │   │   └── MenuItem.prefab
│   │   │   └── Effects/
│   │   │       ├── DustParticles.prefab
│   │   │       ├── SparksParticles.prefab
│   │   │       └── NitroFlame.prefab
│   │   │
│   │   ├── ScriptableObjects/
│   │   │   ├── Heroes/
│   │   │   │   ├── Hero_Arsen.asset
│   │   │   │   ├── Hero_Bureviy.asset
│   │   │   │   ├── Hero_Iskra.asset
│   │   │   │   ├── Hero_Skelya.asset
│   │   │   │   └── Hero_Tin.asset
│   │   │   ├── Motorcycles/
│   │   │   │   ├── Moto_Standard.asset
│   │   │   │   ├── Moto_Balanced.asset
│   │   │   │   └── Moto_Stunt.asset
│   │   │   ├── Cards/
│   │   │   │   ├── Card_Nitro.asset
│   │   │   │   ├── Card_PerfectLanding.asset
│   │   │   │   ├── Card_TimeSlow.asset
│   │   │   │   ├── Card_Shield.asset
│   │   │   │   └── Card_DoublePoints.asset
│   │   │   ├── Equipment/
│   │   │   │   ├── Helmets/
│   │   │   │   ├── Suits/
│   │   │   │   ├── Gloves/
│   │   │   │   ├── Boots/
│   │   │   │   └── Parts/
│   │   │   ├── Biomes/
│   │   │   │   ├── Biome_Jungle.asset
│   │   │   │   ├── Biome_Warehouse.asset
│   │   │   │   ├── Biome_Junkyard.asset
│   │   │   │   ├── Biome_City.asset
│   │   │   │   ├── Biome_Desert.asset
│   │   │   │   └── Biome_Ice.asset
│   │   │   └── Tournaments/
│   │   │       ├── Tournament_01.asset
│   │   │       ├── Tournament_02.asset
│   │   │       └── ...
│   │   │
│   │   ├── Materials/
│   │   │   ├── Bikes/
│   │   │   ├── Environments/
│   │   │   ├── Characters/
│   │   │   ├── Effects/
│   │   │   └── UI/
│   │   │
│   │   ├── Textures/
│   │   │   ├── Decals/
│   │   │   ├── UI/
│   │   │   └── Environments/
│   │   │
│   │   ├── Models/
│   │   │   ├── Characters/
│   │   │   │   ├── Hero_Arsen.fbx
│   │   │   │   ├── Hero_Bureviy.fbx
│   │   │   │   └── ...
│   │   │   ├── Motorcycles/
│   │   │   │   ├── Moto_Standard.fbx
│   │   │   │   ├── Moto_Balanced.fbx
│   │   │   │   └── Moto_Stunt.fbx
│   │   │   ├── Environments/
│   │   │   │   ├── Jungle/
│   │   │   │   ├── Warehouse/
│   │   │   │   ├── Junkyard/
│   │   │   │   ├── City/
│   │   │   │   ├── Desert/
│   │   │   │   └── Ice/
│   │   │   └── Obstacles/
│   │   │
│   │   ├── Animations/
│   │   │   ├── Rider/
│   │   │   │   ├── Idle.anim
│   │   │   │   ├── Riding.anim
│   │   │   │   ├── Jumping.anim
│   │   │   │   ├── FlippingForward.anim
│   │   │   │   ├── FlippingBackward.anim
│   │   │   │   ├── Crashing.anim
│   │   │   │   └── Victory.anim
│   │   │   ├── AI/
│   │   │   └── Environment/
│   │   │
│   │   ├── Audio/
│   │   │   ├── SFX/
│   │   │   │   ├── Engine/
│   │   │   │   ├── Stunts/
│   │   │   │   ├── Crashes/
│   │   │   │   ├── Cards/
│   │   │   │   └── UI/
│   │   │   └── Music/
│   │   │       ├── Menu.mp3
│   │   │       ├── Race_Intense.mp3
│   │   │       ├── Race_Normal.mp3
│   │   │       ├── Victory.mp3
│   │   │       └── Defeat.mp3
│   │   │
│   │   ├── Scenes/
│   │   │   ├── MainMenu.unity
│   │   │   ├── HeroSelect.unity
│   │   │   ├── TournamentSelect.unity
│   │   │   ├── Customization.unity
│   │   │   ├── Race.unity
│   │   │   └── Loading.unity
│   │   │
│   │   ├── Resources/
│   │   │   ├── SaveData/
│   │   │   └── Configs/
│   │   │
│   │   └── Shaders/
│   │       ├── TerrainShader.shader
│   │       ├── WeatherEffect.shader
│   │       └── NitroTrail.shader
│   │
│   ├── Plugins/
│   │   └── (Third-party plugins if needed)
│   │
│   └── StreamingAssets/
│       └── (Large assets if needed)
│
├── Packages/
│   ├── manifest.json
│   └── packages-lock.json
│
├── ProjectSettings/
│   ├── AudioManager.asset
│   ├── InputManager.asset
│   ├── PhysicsManager.asset
│   ├── QualitySettings.asset
│   ├── TagManager.asset
│   └── TimeManager.asset
│
└── README.md
```

---

## 🧩 Основні компоненти та їх відповідальність

### 1. Core System

#### `GameManager.cs`
```csharp
// Головний контролер гри
// - Керує станами гри (Menu, Racing, Paused, GameOver)
// - Ініціалізує всі підсистеми
// - Синхронізує оновлення між системами
// - Відповідає за початок/кінець гонки
```

#### `GameStates.cs`
```csharp
// Перелік станів гри:
// - MainMenu
// - HeroSelection
// - TournamentSelection
// - Customization
// - Loading
// - Racing
// - Paused
// - GameOver
// - Victory
```

#### `EventBus.cs`
```csharp
// Система подій для зв'язку між компонентами
// - OnRaceStarted
// - OnStuntPerformed
// - OnCardUsed
// - OnCheckpointReached
// - OnPlayerCrashed
// - OnRaceFinished
// - OnReputationChanged
```

---

### 2. Player System

#### `PlayerController.cs`
```csharp
// Основний контролер гравця
// - Обробляє ввід (клавіатура/геймпад)
// - Передає команди до MotorcyclePhysics
// - Відповідає за перемикання камери
// - Активує карти
```

#### `MotorcyclePhysics.cs`
```csharp
// Реалістична фізика мотоцикла (симулятор)
// - Сила двигуна (prperty: EnginePower)
// - Гальмування (property: BrakePower)
// - Нахил/баланс (property: BalanceControl)
// - Зчеплення з дорогою (property: Grip)
// - Аеродинаміка (property: AirControl)
// - Гравітація та інерція
// - Вплив погоди на фізику
```

#### `StuntDetector.cs`
```csharp
// Виявлення трюків у повітрі
// - Детектує обертання (forward/backward flip)
// - Детектує бокові перевороти
// - Рахує комбо-множник
// - Визначає "ідеальне приземлення"
// - Нараховує очки
```

#### `CameraController.cs`
```csharp
// Керування камерою
// - Третя особа (плавне слідування)
// - Перша особа (з очей гонщика)
// - Перемикання між режимами
// - Ефект тряски при ударах
// - Динамічний FOV при швидкості
```

---

### 3. Hero System

#### `HeroData.cs` (ScriptableObject)
```csharp
// Дані героя (зберігаються як ScriptableObject)
[CreateAssetMenu(fileName = "Hero_", menuName = "Game/Hero")]
public class HeroData : ScriptableObject
{
    public string heroName;
    public GameObject heroModel;
    public Animator heroAnimator;
    
    // Базові характеристики
    public float speed;
    public float balance;
    public float stuntBonus; // множник очків
    public float acceleration;
    public float grip;
    
    // Пасивна здібність
    public PassiveAbility passiveAbility;
    
    // Анімації
    public RuntimeAnimatorController riderAnimations;
    
    // Умови відкриття
    public int requiredTournament;
    public bool isUnlocked;
}
```

#### `HeroManager.cs`
```csharp
// Керування героями
// - Завантаження доступних героїв
// - Застосування пасивних здібностей
// - Збереження вибору гравця
// - Відкриття нових героїв
```

#### `PassiveAbility.cs`
```csharp
// Базовий клас пасивної здібності
public abstract class PassiveAbility : MonoBehaviour
{
    public abstract string abilityName { get; }
    public abstract void ApplyPassiveBonus(MotorcycleStats stats);
}

// Приклади:
// AirStuntBonus : +10% до повітряних трюків
// BetterBraking : -15% гальмівний шлях
// NitroSpeedBonus : +5% до швидкості нітро
// LandingStability : +20% стабільності приземлення
// ReputationBonus : +10% до очків репутації
```

---

### 4. Equipment System

#### `EquipmentData.cs` (ScriptableObject)
```csharp
[CreateAssetMenu(fileName = "Equip_", menuName = "Game/Equipment")]
public class EquipmentData : ScriptableObject
{
    public string itemName;
    public EquipmentSlot slot; // Helmet, Suit, Gloves, Boots, Part
    public Rarity rarity; // Common, Rare, Epic, Legendary
    public GameObject model;
    
    // Бонуси
    public float speedBonus;
    public float balanceBonus;
    public float gripBonus;
    public float accelerationBonus;
    
    // Рівень покращення
    public int currentLevel;
    public int upgradeCost; // очки репутації
    
    // Додаткові ефекти (залежно від рідкості)
    public List<Effect> additionalEffects;
}
```

#### `EquipmentManager.cs`
```csharp
// Керування спорядженням
// - Екіпіровка предметів у слоти
// - Підрахунок загальних бонусів
// - Прокачування предметів
// - Збереження/завантаження
```

---

### 5. Card System

#### `CardData.cs` (ScriptableObject)
```csharp
[CreateAssetMenu(fileName = "Card_", menuName = "Game/Card")]
public class CardData : ScriptableObject
{
    public string cardName;
    public Sprite cardIcon;
    public string description;
    
    // Параметри
    public float duration; // тривалість ефекту
    public float cooldown; // час відновлення
    public bool hasSuccessCondition; // чи є умова успіху
    
    // Ефект
    public CardEffectType effectType;
    public float effectValue;
    
    // Кулдаун в грі (не зберігається)
    [HideInInspector] public float currentCooldown;
}
```

#### `CardManager.cs`
```csharp
// Керування картами під час заїзду
// - Активація карти (клавіші 1-5)
// - Відстеження кулдаунів
// - Перевірка умов успіху
// - Лічильник невдач (3 = Game Over)
// - Застосування ефектів через CardEffectApplier
```

#### `CardAbility.cs`
```csharp
// Базовий клас ефекту карти
public abstract class CardAbility : MonoBehaviour
{
    public CardData cardData;
    
    public abstract void Activate();
    public abstract void Deactivate();
    public abstract bool CheckSuccessCondition();
}

// Приклади реалізації:
// NitroBoost : Тимчасовий буст швидкості
// PerfectLanding : Автоматичний баланс при приземленні
// TimeSlow : Сповільнення часу (Time.timeScale)
// Shield : Захист від одного падіння
// DoublePoints : x2 очки за трюки
```

#### `CardEffectApplier.cs`
```csharp
// Застосовує ефекти карт до мотоцикла/гравця
// - ModifyStats (швидкість, баланс, etc.)
// - ApplyPhysicsModifier (гравітація, тертя)
// - TriggerParticleEffect (нітро-полум'я)
// - ActivateShield (захист від падіння)
```

---

### 6. Level Generation System

#### `LevelGenerator.cs`
```csharp
// Процедурна генерація траси
// - Використовує seed для відтвореності
// - Генерує сегменти траси послідовно
// - Гарантує прохідний шлях до фінішу
// - Збільшує складність з прогресом

public class LevelGenerator : MonoBehaviour
{
    public int seed;
    public List<TrackSegment> segmentPrefabs;
    public int segmentCount; // кількість сегментів
    public float segmentLength;
    
    public void GenerateTrack()
    {
        // 1. Встановити seed
        // 2. Обрати сегменти з пулу
        // 3. Розмістити послідовно
        // 4. Додати перешкоди
        // 5. Додати фінішну лінію
        // 6. Налаштувати biome environment
    }
}
```

#### `TrackSegment.cs`
```csharp
// Базовий клас сегменту траси
public abstract class TrackSegment : MonoBehaviour
{
    public SegmentType type; // Straight, Curve, Ramp, Jump
    public float length;
    public float width;
    public List<ObstacleSpawnPoint> obstaclePoints;
    public Transform connectionPoint; // для з'єднання з наступним
    
    public abstract void Configure(Biome biome);
}
```

#### `BiomeGenerator.cs`
```csharp
// Генерація оточення біому
// - Завантажує prefab environment
// - Налаштовує матеріали поверхонь
// - Застосовує текстури та декорації
// - Налаштовує освітлення біому
```

#### `DynamicElementController.cs`
```csharp
// Керування динамічними елементами
// - Рухомі перешкоди (платформи, вантажівки)
// - Обвалення трамплінів
// - Зони з різним зчепленням
// - Анімація елементів
```

#### `WeatherController.cs`
```csharp
// Система погоди
// - Дощ (слизько, -20% зчеплення)
// - Піщана буря (-15% видимість, -10% зчеплення)
// - Сніг (-30% зчеплення)
// - Ясно (без ефектів)
// - Перехід між станами погоди
// - Візуальні/звукові ефекти
```

---

### 7. AI System

#### `AIBotController.cs`
```csharp
// Контролер AI-суперника
// - Керує мотоциклом бота
// - Дотримується racing line
// - Виконує трюки (прості)
// - Використовує карти (спрощено)
// - Адаптується до рівня гравця

public class AIBotController : MonoBehaviour
{
    public MotorcyclePhysics aiPhysics;
    public AIDifficulty difficulty;
    
    void Update()
    {
        // 1. Отримати racing line
        // 2. Розрахувати оптимальну швидкість
        // 3. Уникнути перешкод
        // 4. Виконати трюк на рампах
        // 5. Адаптувати складність
    }
}
```

#### `AIDifficultyScaler.cs`
```csharp
// Адаптація складності AI
// - Базується на рівні гравця
// - Базується на прогресі турнірів
// - Налаштовує швидкість, реакцію, трюки
```

#### `AIRacingLine.cs`
```csharp
// Розрахунок оптимальної траєкторії
// - Генерує waypoints по трасі
// - Показує AI де їхати
// - Враховує перешкоди
```

---

### 8. Progression System

#### `PlayerProgress.cs`
```csharp
// Збереження прогресу гравця
// - Поточний рівень
// - Очки репутації
// - Відкриті герої
// - Відкриті карти
// - Спорядження та рівні
// - Пройдені турніри
// - Статистика (заїзди, трюки, перемоги)

public class PlayerProgress : MonoBehaviour
{
    public int playerLevel;
    public int reputationPoints;
    public List<HeroData> unlockedHeroes;
    public List<CardData> unlockedCards;
    public List<EquipmentData> equipment;
    public int completedTournaments;
    public PlayerStats stats;
}
```

#### `ReputationManager.cs`
```csharp
// Керування очками репутації
// - Нарахування за дії
// - Перевірка рівня гравця
// - Відкриття нового контенту
```

#### `TournamentManager.cs`
```csharp
// Керування турнірами
// - Поточний турнір
// - Прогрес по заїздах
// - Перевірка умов відкриття наступного
// - Бос-заїзд
```

#### `LevelSystem.cs`
```csharp
// Система рівнів гравця
// - Розрахунок необхідних очків для рівня
// - Нагороди за новий рівень
// - Відкриття контенту
```

---

### 9. UI System

#### `HUD/Speedometer.cs`
```csharp
// Спідометр на екрані
// - Поточна швидкість (км/год)
// - Анімована стрілка/число
// - Індикатор нітро
```

#### `HUD/StuntScoreDisplay.cs`
```csharp
// Відображення очків за трюки
// - Спливаючі числа при трюках
// - Комбо-множник (x2, x3, x5)
// - Загальна сума очків за заїзд
```

#### `HUD/CardDisplay.cs`
```csharp
// Відображення карт у HUD
// - Іконки карт з кулдаунами
// - Індикатор невдач (3 серця/хрести)
// - Підсвітка доступних карт
```

#### `Menus/HeroSelectMenu.cs`
```csharp
// Меню вибору героя
// - Список доступних героїв
// - Показ характеристик
// - Показ пасивної здібності
// - Заблоковані герої (з умовою відкриття)
```

---

### 10. Audio System

#### `AudioManager.cs`
```csharp
// Головний аудіо-контролер
// - Гучність SFX/Music
// - Пули аудіо-джерел
// - Пріоритети звуків
// - Fade in/out музики
```

#### `EngineSound.cs`
```csharp
// Звук двигуна
// - Pitch змінюється з швидкістю
// - Гучність залежить від газу
// - Звук гальмування/дрифту
```

---

## 🔄 Game Flow (Послідовність дій)

```
Гравець запускає гру
        ↓
    MainMenu
        ↓
   TournamentSelect
        ↓
   HeroSelect (обирає героя)
        ↓
EquipmentCustomize (налаштовує байк/спорядження)
        ↓
   Loading (генерація траси)
        ↓
     RACING
        ↓
  ┌───────────────┐
  │  Player vs AI │
  │   Заїзд       │
  └───────┬───────┘
          ↓
   ┌──────┴──────┐
   ↓             ↓
Victory       GameOver
   ↓             ↓
RewardPopup   Retry/Quit
   ↓
NextTournament?
   ↓
   Yes → Repeat
   No → MainMenu
```

---

## 💾 Система збереження

### `SaveSystem.cs`
```csharp
// Зберігає дані у JSON
// - PlayerProgress.json
// - Settings.json
// - Equipment.json
// - Unlocks.json

// Структура збереження:
{
    "playerLevel": 5,
    "reputationPoints": 1250,
    "unlockedHeroes": ["Arsen", "Bureviy"],
    "unlockedCards": ["Nitro", "Shield"],
    "equipment": [...],
    "completedTournaments": [1, 2, 3],
    "playerStats": {
        "totalRaces": 45,
        "totalWins": 32,
        "bestTime": 125.4,
        "totalStunts": 156
    }
}
```

---

## 🌐 Веб-білд (WebGL)

### Оптимізації для WebGL
```
1. Asset Compression:
   - Texture: ASTC/ETC2
   - Models: Draco compression
   - Audio: Vorbis

2. Graphics Settings:
   - Shadow distance: Short
   - Anti-aliasing: Disabled
   - Post-processing: Minimal

3. Memory:
   - Object pooling для сегментів
   - Async loading
   - Progressive loading

4. Code:
   - IL2CPP (менший розмір)
   - Code stripping
   - Managed stripping level: High
```

---

## 🎯 Recommended Unity Packages

```json
{
  "dependencies": {
    "com.unity.ugui": "UI System",
    "com.unity.inputsystem": "New Input System",
    "com.unity.textmeshpro": "Text Rendering",
    "com.unity.cinemachine": "Camera System",
    "com.unity.postprocessing": "Post-processing",
    "com.unity.physics": "Physics (optional)",
    "com.unity.addressables": "Asset Management",
    "com.unity.burst": "Performance (if using DOTS)",
    "com.unity.collections": "Data Structures"
  }
}
```

---

## 🔧 Key Technical Decisions

### 1. ScriptableObject для даних
- Використовується для: Hero, Card, Equipment, Biome, Tournament
- Переваги: Легко налаштовувати в Editor, префаби даних

### 2. Event-driven архітектура
- EventBus для loose coupling між системами
- Компоненти підписуються на події, а не посилаються один на одного

### 3. Object Pooling
- Для: Track segments, obstacles, particles
- Переваги: Уникаємо GC spikes, краща продуктивність

### 4. State Machine
- GameManager використовує стан для контролю потоку
- Кожен стан має: Enter, Update, Exit

### 5. Процедурна генерація з Seed
- Гравці можуть ділитися seed для однакових трас
- Seed зберігається в історії заїздів

---

## 📊 Memory & Performance Budget (ПК/WebGL)

| Metric | Target | Notes |
|--------|--------|-------|
| RAM Usage | < 2 GB (PC), < 512 MB (Web) | Memory profiling required |
| Draw Calls | < 2000 | Use batching, LODs |
| Triangles | < 2M (PC), < 500K (Web) | Asset optimization |
| Physics Objects | < 50 active | Use object pooling |
| Audio Sources | < 20 | Pool and reuse |
| Active Particles | < 10 systems | GPU particles preferred |

---

## 🚀 Development Phases

### Phase 1: Core (2-4 weeks)
- [x] Motorcycle physics
- [x] Player input & camera
- [x] Basic track generation
- [x] Stunt detection

### Phase 2: Systems (2-3 weeks)
- [x] Hero system
- [x] Equipment system
- [x] Card system
- [x] Progression system

### Phase 3: AI & Content (2-3 weeks)
- [x] AI bot controller
- [x] 6 biomes
- [x] 7 tournaments
- [x] Weather system

### Phase 4: Polish (2-3 weeks)
- [x] UI/UX
- [x] Audio
- [x] VFX
- [x] WebGL optimization

### Phase 5: Testing & Release (1-2 weeks)
- [x] Bug fixing
- [x] Performance profiling
- [x] WebGL build testing
- [x] Release

---

*Документ версії 1.0 — Архітектура для розробки "Moto Stunt Champions" на Unity*
