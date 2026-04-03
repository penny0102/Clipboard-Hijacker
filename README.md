# Clipboard Crypto Monitor

A Python-based clipboard monitoring tool that detects cryptocurrency addresses and replaces them with a placeholder.

## ⚠️ DISCLAIMER
**This project is for educational purposes only.** The code as written could be used for malicious intent (replacing copied crypto addresses). The author does not condone any illegal or unethical use. Use responsibly and only in controlled environments where you have explicit permission.

## Features
- Monitors clipboard content in real-time
- Detects various cryptocurrency address patterns using regex
- Automatically replaces detected crypto addresses with a placeholder ("11")
- Runs continuously until manually stopped

## Supported Patterns (Partial List)
The regex patterns detect addresses for:
- Bitcoin (legacy, SegWit, Bech32: bc1, tb1, bcrt1)
- Ethereum (0x format and 64-character hex)
- Litecoin (ltc1)
- Dogecoin (D...)
- Ripple (r...)
- Monero (4|8...)
- Binance Coin (bnb1...)
- Cosmos (cosmos1...)
- Cardano (addr1...)
- Bitcoin Cash (bitcoincash:q|p...)
- Avalanche (X-avax, P-avax)
- Solana (Base58: [1-9A-HJ-NP-Za-km-z]{32,44})
- Tezos (tz1, tz2, tz3)
- Tron (T...)
- And many more including domain-like patterns

## Requirements
- Python 3.x
- Windows OS (uses win32clipboard)
- pywin32 package

## Installation
```bash
git clone https://github.com/penny0102/Clipboard-Hijacker.git
pip install pywin32