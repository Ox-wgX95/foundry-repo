Бачу, це класичний **Foundry Fund Me** (перший серйозний проєкт з курсу Cyfrin Updraft від Патріка Коллінза), з використанням Chainlink Price Feeds, скриптів деплою (`DeployFundMe.s.sol`, `HelperConfig.s.sol`, `Interactions.s.sol`), тестів та `Makefile`.

Оскільки для GitHub-репозиторіїв стандарт — англійська мова (це великий плюс для портфоліо), нижче готовий, структурований `README.md` англійською. Просто скопіюй і встав у свій файл.

```markdown
# Foundry Fund Me

A decentralized crowdfunding smart contract built with **Foundry**, allowing users to fund the contract in ETH (with a minimum USD threshold enforced via **Chainlink Price Feeds**) and enabling the contract owner to withdraw the accumulated funds.

*Built as part of the Cyfrin Updraft Foundry Fundamentals course.*

---

## Table of Contents

- [Features](#features)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Usage](#usage)
  - [Build](#build)
  - [Testing](#testing)
  - [Deployment](#deployment)
  - [Interacting with the Contract](#interacting-with-the-contract)
- [Gas Optimization](#gas-optimization)
- [License](#license)

---

## Features

- **USD-Denominated Minimum Funding:** Uses Chainlink `AggregatorV3Interface` to fetch real-time ETH/USD prices and enforce a minimum contribution of $5 USD.
- **Multi-Chain Support (`HelperConfig`):** Automatically detects the active network (Sepolia, Ethereum Mainnet, or local Anvil) and uses the corresponding Chainlink price feed address or deploys a mock price feed (`MockV3Aggregator`) locally.
- **Gas-Optimized Storage & Withdrawals:** Implements `constant` and `immutable` variables, custom errors (`FundMe__NotOwner`), and a `cheaperWithdraw()` function to minimize storage reads (`SLOAD`).
- **Automated Scripts:** Includes Foundry scripts for deployment and direct on-chain interactions (`FundFundMe` and `WithdrawFundMe`).
- **Comprehensive Test Suite:** Covers unit tests, integration tests, and forked network testing.

---

## Project Structure

```text
├── script/
│   ├── DeployFundMe.s.sol      # Deployment script
│   ├── HelperConfig.s.sol      # Network-specific configuration & mock deployment
│   └── Interactions.s.sol      # Scripts to fund and withdraw from the deployed contract
├── src/
│   ├── FundMe.sol              # Main crowdfunding smart contract
│   └── PriceConverter.sol      # Library for ETH/USD conversion using Chainlink
├── test/
│   ├── integration/
│   │   └── InteractionsTest.t.sol
│   ├── mocks/
│   │   └── MockV3Aggregator.sol
│   └── unit/
│       └── FundMeTest.t.sol
├── .env.example                # Environment variables template
├── foundry.toml                # Foundry configuration
└── Makefile                    # Shortcuts for common build, test, and deploy commands

```

---

## Getting Started

### Prerequisites

* [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* [Foundry](https://getfoundry.sh/) (`forge`, `cast`, `anvil`)

### Installation

1. Clone the repository:
```bash
git clone [https://github.com/Ox-wgX95/foundry-repo.git](https://github.com/Ox-wgX95/foundry-repo.git)
cd foundry-repo

```


2. Install dependencies (Chainlink contracts & Foundry DevOps):
```bash
forge install

```


3. Set up your environment variables by copying `.env.example` to `.env`:
```bash
cp .env.example .env

```


Fill in your `SEPOLIA_RPC_URL`, `PRIVATE_KEY`, and `ETHERSCAN_API_KEY`.

---

## Usage

### Build

Compile the smart contracts:

```bash
forge build

```

### Testing

Run the full test suite:

```bash
forge test

```

Run tests against a forked network (e.g., Sepolia):

```bash
forge test --fork-url $SEPOLIA_RPC_URL

```

Check test coverage:

```bash
forge coverage

```

### Deployment

**Local Anvil Network:**
Start a local node in a separate terminal:

```bash
anvil

```

Deploy the contract:

```bash
forge script script/DeployFundMe.s.sol --rpc-url [http://127.0.0.1:8545](http://127.0.0.1:8545) --private-key <ANVIL_PRIVATE_KEY> --broadcast

```

**Sepolia Testnet (using Makefile):**

```bash
make deploy ARGS="--network sepolia"

```

### Interacting with the Contract

You can fund or withdraw from the most recently deployed contract using the interaction scripts:

```bash
# Fund the contract
forge script script/Interactions.s.sol:FundFundMe --rpc-url $SEPOLIA_RPC_URL --private-key$PRIVATE_KEY --broadcast

# Withdraw funds (Owner only)
forge script script/Interactions.s.sol:WithdrawFundMe --rpc-url $SEPOLIA_RPC_URL --private-key$PRIVATE_KEY --broadcast

```

---

## Gas Optimization

Generate a gas snapshot to track contract execution costs:

```bash
forge snapshot

```

---

## License

This project is licensed under the MIT License.

```

### Кілька порад перед тим, як закомітити:
1. **Перевір шляхи в `Project Structure`:** у тебе на скріншоті папки `script`, `src`, `test` згорнуті[cite: 1]. Якщо ти не ділив `test` на підпапки `unit/` та `integration/`, просто поправ цей блок під свої реальні назви файлів.
2. **Перевір команди в `Makefile`:** я додав приклад `make deploy ARGS="--network sepolia"`, бо саме так Патрік робить у курсі — переконайся, що у твоєму `Makefile` цілі називаються так само.
3. **Назва репозиторію:** якщо це портфоліо-репозиторій, можеш перейменувати `foundry-repo` на `foundry-fund-me` у налаштуваннях GitHub (і оновити посилання в секції *Installation*), щоб рекрутерам одразу було зрозуміло, що всередині[cite: 1].

```
