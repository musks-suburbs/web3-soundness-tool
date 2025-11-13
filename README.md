# web3-soundness-tool
# README.md
# Smart Contract Soundness Checker

## Overview
Этот скрипт проверяет "звуковость" (soundness) смарт-контракта, вычисляя его хэш байткода и выводя результат.  
Используется библиотека **web3.py**, что делает его совместимым с экосистемами **Aztec**, **Zama**, **Ethereum** и другими проектами, где важна проверка целостности кода.

## Установка
1. Установите Python 3.10+
2. Установите зависимости:
   pip install web3
3. Замените `your_api_key` на ваш ключ Infura или RPC-узел.

## Запуск
   python3 app.py

## Ожидаемый результат
После запуска вы увидите:
- Проверку подключения к RPC  
- Адрес контракта  
- Его хэш кода  
- Статус звуковости (soundness verified)

Пример:
🔍 Checking contract soundness via code hash...  
Contract: 0x00000000219ab540356cBB839Cbe05303d7705Fa  
Code hash: 0x8a8a9b6c7f3f6c9b44a99a9d5e41ab8bb5d66a3a5e04afcb9e8c9e7776e2b3d9  
✅ Soundness verified (no code mismatch detected)

## Примечания
- Можно адаптировать под приватные сети (Aztec, Zama) просто заменив `RPC_URL`.
- Скрипт проверяет только байткод, без ABI и логики функций.
- Для продакшена можно расширить проверку сравнения с эталонным хэшем или использовать Merkle-доказательства.
