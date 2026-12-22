# Combat Validation & Utility Modules

Documentation for the server-side combat support modules (`KnockbackValidator`, `HitValidator`, and `HoldRunner`). These three modules are designed to separate validation logic, network ownership management, and hold loops so that main scripts like `DefaultM1` remain clean and easy to maintain.

## Folder Structure

It is recommended to place these modules inside `ServerScriptService/Modules`:

```
ServerScriptService/
└── Modules/
    ├── KnockbackValidator.luau
    ├── HitValidator.luau
    └── HoldRunner.luau
```

**Dependencies:**
* `ReplicatedStorage.Packages.Trove` (required for `KnockbackValidator` and `HoldRunner`)

---

## 1. KnockbackValidator

Manages temporary network ownership assignment to the attacker when hitting an NPC, monitors the NPC's movement every `Heartbeat` to prevent speed/teleport exploits, and performs a rollback if movement exceeds tolerance limits.

### API

#### `KnockbackValidator.start(attacker: Player, targetChar: Model, options: KnockbackOptions?)`
Starts knockback validation on an NPC target. Does nothing if the target is a player character.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `attacker` | `Player` | The player applying the knockback. |
| `targetChar` | `Model` | The NPC character model being hit. |
| `options` | `KnockbackOptions?` | Optional: `{ Force: number?, UpForce: number?, Duration: number? }`. |

**Default Values:**
* `Force`: `50`
* `UpForce`: `5`
* `Duration`: `0.5` seconds

#### `KnockbackValidator.revoke(targetChar: Model, targetHRP: BasePart, rollbackCFrame: CFrame?)`
Stops knockback validation on the target. If `rollbackCFrame` is provided, the target is restored to the last safe position with a `0.2` second recovery phase before network ownership is reset to `Auto`.

#### `KnockbackValidator.destroy()`
Cleans up all `Trove` instances, owner tokens, and resets the module's internal state.

---

## 2. HitValidator

A stateless module to validate client-reported hits on the server based on animation timing windows, reach distance, and facing direction (dot product), with ping compensation (`0` to `0.4` seconds).

### API

#### `HitValidator.getAliveParts(character: Model?): (BasePart?, Humanoid?)`
Returns the `HumanoidRootPart` and `Humanoid` if the character is valid and `Health > 0`; otherwise returns `nil, nil`.

#### `HitValidator.validate(attacker: Player, targetChar: Model, swing: SwingData, config: ComboConfig): Humanoid?`
Validates whether a hit is legitimate. Returns the target's `Humanoid` if valid, or `nil` if validation fails.

**Parameters:**
* `swing`: `{ startTime: number, combo: number, cooldown: number, hitTargets: { [Model]: boolean } }`
* `config`: `{ Damage: number, Cooldown: number, MarkerTime: number, HitboxDuration: number, Reach: number }`

**Validation Criteria:**
1. Hit elapsed time is between `MarkerTime - ping - 0.15` and `MarkerTime + HitboxDuration + ping + 0.25`.
2. Target is not the attacker's own character.
3. Both attacker and target are alive.
4. Distance is `<= Reach + (ping * 30)`.
5. Target is not behind the attacker (`LookVector:Dot(flatDir) >= -0.2`).

---

## 3. HoldRunner

A utility for managing repeating action loops while a player holds an input (such as holding M1), with automatic thread cleanup powered by `Trove`.

### API

#### `HoldRunner.new(parentTrove: any, onTick: (player: Player) -> number?): HoldRunnerObject`
Creates a new `HoldRunner` instance.
* `parentTrove`: The parent `Trove` from which each player's sub-trove will be extended.
* `onTick`: Function executed on each cycle. Return a `number` to specify the `task.wait` delay, or `nil` to stop the loop.

#### `holdRunner:Start(player: Player)`
Starts the hold loop for the player. Ignored if a loop is already running for that player.

#### `holdRunner:Stop(player: Player)`
Stops the player's hold loop and cancels the running thread.

#### `holdRunner:Destroy()`
Stops all active hold loops.

---

## Integration Example (`DefaultM1`)

```luau
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ServerScriptService = game:GetService("ServerScriptService")

local Trove = require(ReplicatedStorage.Packages.Trove)
local KnockbackValidator = require(ServerScriptService.Modules.KnockbackValidator)
local HitValidator = require(ServerScriptService.Modules.HitValidator)
local HoldRunner = require(ServerScriptService.Modules.HoldRunner)

local serviceTrove = Trove.new()
local holdRunner = HoldRunner.new(serviceTrove, function(player: Player): number?
	if not HitValidator.getAliveParts(player.Character) then
		return nil
	end
	-- Run swing logic & return cooldown
	return 0.5
end)

serviceTrove:Connect(Players.PlayerRemoving, function(player: Player)
	holdRunner:Stop(player)
end)

-- When a hit is received:
-- local targetHum = HitValidator.validate(player, targetChar, swing, config)
-- if targetHum then
--     targetHum:TakeDamage(config.Damage)
--     KnockbackValidator.start(player, targetChar, { Force = 55, UpForce = 8 })
-- end
```
