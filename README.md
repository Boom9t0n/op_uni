import os
from uniswap import Uniswap
from web3 import Web3

# Настройки
PRIVATE_KEY = os.environ.get('PRIVATE_KEY')  # Твой приватный ключ (0x...)
RPC_URL = 'https://mainnet.optimism.io'  # RPC для Optimism
WETH_ADDRESS = '0x4200000000000000000000000000000000000006'  # WETH на Optimism
USDC_ADDRESS = '0x0b2C639c533813f4Aa9D7837CAf62653d097Ff85'  # USDC на Optimism
AMOUNT_ETH = 0.1  # Количество ETH для свапа (в ETH)
SLIPPAGE = 0.05  # 5% slippage tolerance
FEE = 3000  # Pool fee (0.3%) для Uniswap V3

# Подключение к сети
w3 = Web3(Web3.HTTPProvider(RPC_URL))
print(f"Подключено к сети: {w3.is_connected()}")

# Инициализация Uniswap (V3 по умолчанию)
uniswap = Uniswap(address=Web3.to_checksum_address(w3.eth.account.from_key(PRIVATE_KEY).address),
                   private_key=PRIVATE_KEY,
                   provider=RPC_URL,
                   version=3,  # Uniswap V3
                   fee=(FEE,))  # Fee tier

# Баланс ETH
balance = w3.eth.get_balance(uniswap.address)
print(f"Баланс ETH: {w3.from_wei(balance, 'ether')} ETH")

# Выполнение свапа: ETH -> USDC
try:
    tx_hash = uniswap.make_trade(WETH_ADDRESS, USDC_ADDRESS, w3.to_wei(AMOUNT_ETH, 'ether'), fee=FEE, slippage=SLIPPAGE)
    print(f"Свап выполнен! Hash транзакции: {tx_hash.hex()}")
    print(f"Проверь на https://optimistic.etherscan.io/tx/{tx_hash.hex()}")
except Exception as e:
    print(f"Ошибка свапа: {e}")
