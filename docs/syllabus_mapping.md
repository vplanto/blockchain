---
title: "Відповідність матеріалів курсу робочій програмі"
type: reference
---

# Відповідність матеріалів курсу робочій програмі (РП)

> **Декларація курсу.** Академічна доброчесність та авторство матеріалів - у [DISCLAIMER.md](DISCLAIMER.md).

[Зміст курсу](index.md) | [Розширений зміст](rozshyrenyy_zmist_dystsypliny.md) | [Пул екзаменаційних питань](exam.md)

---

Відповідність підготовлено за офіційною робочою програмою **"Спецкурс №2 (за вибором) Децентралізовані системи"** (ОНУ).
4 ECTS, 120 год. (20 лекцій, 20 практичних, 80 самостійної роботи). Підсумковий контроль: залік.

Нижче наведено зв'язок лекцій і практикумів із темами РП.

---

## Змістовий модуль 1 (теми 1-10)

| Тема РП | Назва теми в РП | Матеріали курсу |
| :---: | :--- | :--- |
| 1 | Базові поняття теорії розподілених систем | [Лекція 0](00_intro_distributed_systems.md), [Лекція 1](01_distributed_systems_theory.md) (CAP, BFT) |
| 2 | Побудова сучасних децентралізованих систем | [Лекція 0](00_intro_distributed_systems.md) (Web2/Web3, піраміда абстракції) |
| 3 | Блокчейн та не-блокчейн технології розподіленого реєстру | [Лекція 1](01_distributed_systems_theory.md), [Лекція 2](02_architecture_bitcoin_utxo.md), [симулятори консенсусу](index.md#інтерактивні-симуляції-simulators) |
| 4 | Децентралізовані алгоритми обробки та узгодження | [Лекція 1](01_distributed_systems_theory.md) (Paxos, Raft, VR, pBFT) |
| 5 | Протоколи консенсусу Proof of Work | [Лекція 4](04_consensus_algorithms.md), [pow.html](consensus/byzantine_algos/pow.html) |
| 6 | Протоколи консенсусу Proof of Stake | [Лекція 4](04_consensus_algorithms.md), [pos.html](consensus/byzantine_algos/pos.html) |
| 7 | Інші протоколи консенсусу | [Лекція 1](01_distributed_systems_theory.md) (pBFT, VR), [Лекція 4](04_consensus_algorithms.md) (альтернативні механізми) |
| 8 | Внутрішня побудова та архітектура блокчейна Bitcoin | [Лекція 2](02_architecture_bitcoin_utxo.md) (UTXO, Merkle, Script) |
| 9 | Внутрішня побудова та архітектура блокчейна Ethereum | [Лекція 3](03_architecture_ethereum_evm.md) (EVM, газ, state trie) |
| 10 | DAGblock та DAGchain системи | [Лекція 4](04_consensus_algorithms.md), [Лекція 6](06_scaling_future.md) (DAG та масштабування) |

---

## Змістовий модуль 2 (теми 11-15)

| Тема РП | Назва теми в РП | Матеріали курсу |
| :---: | :--- | :--- |
| 11 | Мова Solidity та розробка смарт-контрактів | [Лекція 5](05_smart_contracts_solidity.md), [p00](workshops/p00_remix_solidity_basics.md) (Remix, HelloWorld, Voter) |
| 12 | Приклади та методи побудови dApps | [Лекція 5.5](05_1_modern_dapps_ecosystem.md), [p03](workshops/p03_solidity_individual_tasks.md), [p04](workshops/p04_foundry_local_dev.md); приклади коду в папці [solidity](https://github.com/vplanto/blockchain/tree/main/solidity) |
| 13 | NFT, невзаємозамінні токени | [p02](workshops/p02_nft_erc721.md) (ERC-721, IPFS, мінтинг) |
| 14 | DeFi, осередки децентралізованих фінансів | [Лекція 7](07_defi_financial_concepts.md), [case_studies.md](case_studies.md), [p01](workshops/p01_security_checks_effects_interactions.md) (безпека) |
| 15 | DAO, децентралізовані автономні організації | [case_studies.md](case_studies.md) (The DAO), [p01](workshops/p01_security_checks_effects_interactions.md) (reentrancy, CEI) |

---

## Питання для поточного та періодичного контролю (з РП)

Робоча програма (п. 11) містить **80 питань** для поточного та періодичного контролю (блокчейн як мережа, генезис-блок, хешування, PoW/PoS, TPS, приватність, форк, DDoS тощо). Централізований **[Пул екзаменаційних питань](exam.md)** об'єднує контрольні блоки лекцій і практикумів із питаннями РП без дублювання. Відповіді наведено в навчальних матеріалах курсу.

Розподіл балів за РП: 10 балів за поточний контроль на лекціях (міні-кейси), 10 балів за проходження курсу з блокчейн-фінансів та криптограмотності та 80 балів за 4 індивідуальні практичні завдання (по 20 балів кожне). Підсумок: 10 + 10 + 80 = 100 балів. Детальний опис - у [individual_tasks.md](individual_tasks.md).
