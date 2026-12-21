---
title: "Практикум p04. Foundry: локальне середовище"
type: workshop
phase: Verification
prerequisites:
  - "Лекція 5.5"
  - "Практикум p00"
  - "Практикум p01"
---

# Практикум p04. Foundry: інженерна розробка смарт-контрактів

> **Декларація курсу.** Академічна доброчесність та авторство матеріалів - у [DISCLAIMER.md](../DISCLAIMER.md).

[Попереднє: Практикум p03](p03_solidity_individual_tasks.md) | [Зміст курсу](../index.md) | [Індивідуальні завдання](../individual_tasks.md)

---

**Мета:** перейти від браузерних IDE (Remix) до професійного локального інструментарію (Foundry); опанувати локальну EVM-симуляцію, автоматизоване тестування інваріантів, фаззинг (fuzzing), профілювання газу, трасування викликів та читання on-chain подій через Python (`web3.py`).

**Передумови:** базове розуміння Solidity (практикуми p00-p01), навички роботи з терміналом, встановлений [Git](https://git-scm.com/) (або хмарний GitHub Codespaces).

---

## Архітектура практикуму: від концепції до валідації

Практикум побудовано за циклом `Concept -> Behavior -> Edge-Cases -> Verification/Tests` і поділено на чотири основні фази плюс референсний Python-шаблон для моніторингу on-chain подій.

---

## Фаза 1: інфраструктурний базис (Environment & Tooling)

**Концепція:** перехід від браузерного компілятора до локального інструментарію на Rust дає високу швидкість, відтворюваність середовища та готовність до CI/CD.

### Завдання 1: підготовка середовища та ініціалізація проєкту

1. **Встановлення.** Відкрийте термінал і завантажте інсталятор Foundry:
   ```bash
   curl -L https://foundry.paradigm.xyz | bash
   ```
2. **Оновлення змінних.** Перезавантажте термінал (або виконайте `source ~/.bashrc`) і встановіть бінарні файли:
   ```bash
   foundryup
   ```
   Перевірте встановлення: `forge --version`.
3. **Ініціалізація.** Створіть стандартний проєкт:
   ```bash
   forge init my-foundry-project
   cd my-foundry-project
   ```

### Запуск у GitHub Codespaces (для слабких ПК або планшетів)

Якщо на вашому пристрої немає змоги встановити Rust/Foundry локально, скористайтеся хмарним середовищем **GitHub Codespaces** (безкоштовний ліміт GitHub Free / Student Pack):

1. Створіть порожній репозиторій на GitHub (або відкрийте свій репозиторій курсу) і натисніть **Code -> Codespaces -> Create codespace on main**.
2. У вбудованому терміналі Codespaces виконайте встановлення Foundry та ініціалізацію проєкту:
   ```bash
   curl -L https://foundry.paradigm.xyz | bash && source ~/.bashrc && foundryup
   forge init my-foundry-project && cd my-foundry-project
   ```
3. Працюйте у браузерному VS Code так само, як локально: запускайте `anvil`, `forge test` і Python-скрипти (`python3 -m pip install web3`) без навантаження на власний ПК.

### Verification (базова перевірка)

Виконайте компіляцію проєкту:
```bash
forge build
```
Переконайтеся, що компіляція завершилася повідомленням `Compiler run successful!`, а байт-код і ABI згенерувалися в теці `out/`.

---

## Фаза 2: читання та мутація стану (Math-to-Code Symmetry)

**Концепція:** смарт-контракт - це набір інструкцій і стану у State Trie мережі, доступ до якого відбувається через RPC-запити. Потрібно чітко розрізняти безкоштовний виклик (`call` - читання стану) і транзакцію (`send` - мутація стану з підписом і газом).

### Завдання 2: взаємодія з мережею без UI

1. **Локальна EVM.** У *новому вікні термінала* запустіть локальну ноду:
   ```bash
   anvil
   ```
   Вона згенерує тестові приватні ключі та локальний RPC URL (`http://127.0.0.1:8545`).
2. **Деплой (Mutation).** У першому терміналі розгорніть базовий контракт `Counter.sol` за допомогою скрипта з теки `script/`:
   ```bash
   forge script script/Counter.s.sol --rpc-url http://127.0.0.1:8545 --broadcast --private-key 0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
   ```
   Зафіксуйте адресу розгорнутого контракту з виводу консолі (наприклад, `0x5FbDB2315678afecb367f032d93F642f64180aa3`).

### Verification (взаємодія через Cast)

Використайте CLI-утиліту `cast`:

1. **Читання стану (без газу):**
   ```bash
   cast call <АДРЕСА_КОНТРАКТУ> "number()"
   ```
2. **Зміна стану (підписана транзакція):**
   ```bash
   cast send <АДРЕСА_КОНТРАКТУ> "increment()" --private-key 0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
   ```
3. **Підтвердження:** повторно виконайте `cast call` і переконайтеся, що значення `number()` зросло.

### Deep Dive: математика транзакції та ECDSA

У блокчейні немає паролів чи сесій - авторизація працює через криптографічний підпис **ECDSA** на кривій `secp256k1`.

1. **Розбір сирих даних транзакції:** візьміть `transactionHash` з виводу `cast send` і виконайте:
   ```bash
   cast tx <ХЕШ_ТРАНЗАКЦІЇ>
   ```
2. **Параметри підпису (`yParity`/`v`, `r`, `s`):**
   - $r$ та $s$ - компоненти підпису, що доводять володіння приватним ключем для конкретного пейлоаду транзакції.
   - `yParity` (раніше `v`, Recovery ID) - вказує, яку з двох симетричних точок кривої обрати під час відновлення публічного ключа (класичне `v` також кодувало `Chain ID` для захисту від Replay Attacks).
3. **Механіка перевірки (`ecrecover`):** сира транзакція не містить поля `from`. EVM бере хеш транзакції ($h$) і компоненти підпису (`yParity`, `r`, `s`), через `ecrecover` відновлює публічний ключ, а останні 20 байтів його Keccak-256 хешу визначають `msg.sender`.

---

## Фаза 3: валідація та спостережуваність (Observability Contract)

**Концепція:** у EVM кожен опкод має ціну в газі. Інженерна перевірка контракту передбачає аналіз трасування викликів і профілю споживання газу.

### Завдання 3: трасування та профілювання газу

1. **Запуск у режимі трасування:**
   ```bash
   forge test -vvvv
   ```
   Фрагмент виводу:
   ```text
   [PASS] test_Increment() (gas: 28783)
   Traces:
     [28783] CounterTest::test_Increment()
       |-- [22418] Counter::increment()
       |   +-- <- [Stop]
       |-- [424] Counter::number() [staticcall]
       |   +-- <- [Return] 1
       +-- <- [Stop]
   ```
   Значення у квадратних дужках показують газ, витрачений на відповідний виклик. `number()` виконується як `staticcall` (лише читання), тоді як `increment()` виконує `SSTORE` і витрачає 22 418 gas.

2. **Звіт щодо газу (Gas Profiler):**
   ```bash
   forge test --gas-report
   ```
   ```text
   | src/Counter.sol:Counter Contract |       |       |        |       |         |
   |----------------------------------+-------+-------+--------+-------+---------|
   | Function Name                    | Min   | Avg   | Median | Max   | # Calls |
   |----------------------------------+-------+-------+--------+-------+---------|
   | increment                        | 43482 | 43482 | 43482  | 43482 | 1       |
   | number                           | 2424  | 2424  | 2424   | 2424  | 257     |
   | setNumber                        | 23784 | 41258 | 43732  | 44068 | 258     |
   ```
   - Різниця між `Min` (`23784`) і `Max` (`44068`) у `setNumber` пояснюється тим, що запис у порожній слот (`0 -> x`) коштує 20 000 gas, а перезапис ненульового слота (`x -> y`) - 5 000 gas.
   - Повна ціна `increment` у звіті (`43482`) дорівнює: `21000` (базова транзакція) + `22418` (виконання функції) + `64` (4 байти селектора у `calldata`, $4 \times 16 = 64$).

### Verification (аналітика)

Зафіксуйте у власних нотатках вартість операції зміни стану (`SSTORE` в `increment()`) порівняно з базовим читанням (`number()`).

---

## Фаза 4: безпека та крайові випадки (Edge-Cases & Fuzzing)

**Концепція:** перевірка одного "щасливого" сценарію недостатня. Інженер формулює **модель загроз (Threat Model)** та інваріанти, які контракт не має права порушити, і запускає автоматичний пошук контрприкладів (Fuzzing).

### Завдання 4: виявлення прихованої вразливості через Fuzz-тест

#### 4.1. Контракт із прихованою помилкою

Створіть файл `src/VulnerableVault.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.13;

contract VulnerableVault {
    mapping(address => uint256) public balances;

    function deposit() external payable {
        balances[msg.sender] += msg.value;
    }

    /// @notice Вивести частину коштів зі сховища
    /// @param amount Сума для виведення (у wei)
    function withdraw(uint256 amount) external {
        // ВРАЗЛИВІСТЬ: unchecked вимикає перевірку underflow
        unchecked {
            balances[msg.sender] -= amount;
        }
        (bool ok, ) = msg.sender.call{value: amount}("");
        require(ok, "Transfer failed");
    }

    function getBalance(address user) external view returns (uint256) {
        return balances[user];
    }
}
```

> **Інваріант безпеки:** баланс користувача після виведення не може перевищувати баланс до виведення (`balances[user]_after <= balances[user]_before`).

#### 4.2. Математика помилки (Integer Underflow)

У Solidity 0.8+ арифметика перевіряється за замовчуванням, але блок `unchecked` вимикає перевірку. Якщо `amount > balances[msg.sender]`, беззнакове ціле `uint256` переноситься за модулем $2^{256}$:

```text
Приклад:
  balances[Alice] = 1 ETH (10^18 wei)
  amount          = 2 ETH (2 * 10^18 wei)

  checked-арифметика:   10^18 - 2*10^18 -> revert
  unchecked-арифметика: 10^18 - 2*10^18 = 2^256 - 10^18 (~1.157 * 10^77 wei)
```

#### 4.3. Fuzz-тест

Створіть `test/VulnerableVault.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.13;

import {Test} from "forge-std/Test.sol";
import {VulnerableVault} from "../src/VulnerableVault.sol";

contract VulnerableVaultTest is Test {
    VulnerableVault public vault;
    address alice = makeAddr("alice");

    function setUp() public {
        vault = new VulnerableVault();
        vm.deal(alice, 10 ether);
        // Імітуємо ліквідність інших користувачів у сховищі
        vm.deal(address(vault), 100 ether);
    }

    /// @notice Перевірка інваріанта: після withdraw() баланс не може зрости
    function testFuzz_WithdrawInvariant(uint256 depositAmt, uint256 withdrawAmt) public {
        depositAmt = bound(depositAmt, 0, 10 ether);
        withdrawAmt = bound(withdrawAmt, 0, 10 ether);

        vm.prank(alice);
        vault.deposit{value: depositAmt}();
        uint256 balanceBefore = vault.getBalance(alice);

        vm.prank(alice);
        (bool success, ) = address(vault).call(
            abi.encodeWithSignature("withdraw(uint256)", withdrawAmt)
        );

        if (success) {
            uint256 balanceAfter = vault.getBalance(alice);
            assertLe(
                balanceAfter,
                balanceBefore,
                "INVARIANT VIOLATED: balance grew after withdrawal!"
            );
        }
    }
}
```

### Verification (виявлення вразливості)

Запустіть фаззинг:
```bash
forge test --match-test testFuzz_WithdrawInvariant -vvv
```

Foundry автоматично знайде контрприклад (`withdrawAmt > depositAmt`), де тест падає з повідомленням `INVARIANT VIOLATED`:

```text
[FAIL: INVARIANT VIOLATED: balance grew after withdrawal!: 115792...639187 > 0; counterexample: args=[0, 749]] testFuzz_WithdrawInvariant(uint256,uint256)
```

> **Висновок:** підхід `Threat Model -> Інваріант -> Fuzzing` автоматично знаходить крайові випадки, які легко пропустити у ручних unit-тестах.

---

### Завдання 5: тестування контролю доступу

Створіть `src/Greeter.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.13;

contract Greeter {
    string public greeting;
    address public owner;

    error Unauthorized();

    constructor(string memory _greeting) {
        greeting = _greeting;
        owner = msg.sender;
    }

    function setGreeting(string memory _greeting) public {
        if (msg.sender != owner) revert Unauthorized();
        greeting = _greeting;
    }
}
```

Створіть тест `test/Greeter.t.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.13;

import {Test} from "forge-std/Test.sol";
import {Greeter} from "../src/Greeter.sol";

contract GreeterTest is Test {
    Greeter public greeter;
    address attacker = address(0x1337);

    function setUp() public {
        greeter = new Greeter("Hello");
    }

    // vm.prank підміняє msg.sender для наступного виклику
    function test_RevertIfNotOwner() public {
        vm.prank(attacker);
        vm.expectRevert(Greeter.Unauthorized.selector);
        greeter.setGreeting("Hacked!");
    }
}
```

### Verification (Access Control)

```bash
forge test --match-path test/Greeter.t.sol -vvv
```

Очікуваний результат: `[PASS] test_RevertIfNotOwner()` - контракт коректно відхилив виклик від сторонньої адреси з помилкою `Unauthorized()`.

---

## Фаза 5: Python-моніторинг on-chain подій (`web3.py` + `eth_getLogs`)

Цей референсний міні-шаблон є опорою для [Завдання 2.2 в індивідуальних завданнях](../individual_tasks.md) та магістерських досліджень (вивантаження реальних подій `Swap` із пулу Uniswap v3 через JSON-RPC).

Встановлення залежності:
```bash
pip install web3
```

Приклад скрипту `monitor_uniswap_v3_swaps.py` (читання останніх подій `Swap` пулу `USDC/WETH 0.05%` у мережі Ethereum Mainnet через `eth_getLogs`):

```python
import os
from web3 import Web3

# Підключення до RPC (Alchemy, Infura або локальний форк Anvil)
RPC_URL = os.getenv("ETH_RPC_URL", "https://eth.llamarpc.com")
w3 = Web3(Web3.HTTPProvider(RPC_URL))
assert w3.is_connected(), "Не вдалося підключитися до RPC-вузла"

# Адреса пулу Uniswap v3 USDC/WETH (0.05% fee tier)
POOL_ADDRESS = Web3.to_checksum_address(
    "0x88e6A0c2dDD26FEEb64F039a2c41296FcB3f5640"
)

# Мінімальний ABI події Swap у Uniswap v3
SWAP_EVENT_ABI = [
    {
        "anonymous": False,
        "inputs": [
            {"indexed": True, "name": "sender", "type": "address"},
            {"indexed": True, "name": "recipient", "type": "address"},
            {"indexed": False, "name": "amount0", "type": "int256"},
            {"indexed": False, "name": "amount1", "type": "int256"},
            {"indexed": False, "name": "sqrtPriceX96", "type": "uint160"},
            {"indexed": False, "name": "liquidity", "type": "uint128"},
            {"indexed": False, "name": "tick", "type": "int24"},
        ],
        "name": "Swap",
        "type": "event",
    }
]

pool = w3.eth.contract(address=POOL_ADDRESS, abi=SWAP_EVENT_ABI)
latest_block = w3.eth.block_number
from_block = max(0, latest_block - 20)

# Запит eth_getLogs за останні 20 блоків
events = pool.events.Swap.get_logs(from_block=from_block, to_block=latest_block)
print(f"Блоки {from_block}-{latest_block}: знайдено {len(events)} подій Swap")

for ev in events[:5]:
    args = ev["args"]
    # amount0 - USDC (6 десяткових), amount1 - WETH (18 десяткових)
    usdc = args["amount0"] / 1e6
    weth = args["amount1"] / 1e18
    print(
        f"block={ev['blockNumber']} tx={ev['transactionHash'].hex()[:12]}... "
        f"USDC={usdc:+.2f} WETH={weth:+.6f} tick={args['tick']}"
    )
```

> **Примітка:** для великих діапазонів блоків публічні RPC-вузли обмежують розмір запиту `eth_getLogs` (зазвичай 10-2000 блоків за один виклик), тому для збору історичних датасетів запити розбивають на батчі з паузами.

---

## Контрольні питання

1. **Чому використовують утиліту `cast` і чим `cast call` відрізняється від `cast send`?**
   <details markdown="1">
   <summary>Еталонна відповідь</summary>

   `cast` дозволяє напряму взаємодіяти зі станом блокчейну через JSON-RPC. `cast call` виконує локальне читання стану без витрат газу і підпису. `cast send` формує криптографічно підписану транзакцію від приватного ключа, витрачає газ і змінює стан мережі.
   </details>

2. **Що показує команда `forge test -vvvv` і чому її відносять до інструментів спостережуваності?**
   <details markdown="1">
   <summary>Еталонна відповідь</summary>

   Прапорець `-vvvv` вмикає детальне трасування виконання: замість бінарного результату `PASS/FAIL` виводиться дерево всіх внутрішніх викликів, аргументів, повернених значень і витрат газу на кожному кроці, що дає змогу діагностувати помилки й оптимізувати газ.
   </details>

3. **Чим інваріантний фаззинг відрізняється від звичайного unit-тесту?**
   <details markdown="1">
   <summary>Еталонна відповідь</summary>

   Unit-тест перевіряє один фіксований сценарій (`assertEq(x, 42)`). Інваріантний фаззинг задає правило, яке має виконуватися для *всіх* допустимих станів і входів (наприклад, баланс після виведення не може перевищувати баланс до виведення), а Foundry автоматично генерує сотні випадкових комбінацій у пошуку контрприкладу.
   </details>
