---
title: Cast Commands I Usually Use
date: 2026-12-17T21:31:00+07:00
tags: [cast, foundry]
---

When I test smart contracts, or when I want to send a transaction or call a smart contract function, I use the cast command from Foundry.

Here are some commands that I usually use:

```bash
cast wallet new
```

This command creates a new keypair for you, a wallet address and the private key for that address.

If you want to create several wallets, you can add `-n <number>` 

For example, to create three wallets:

```bash
cast wallet new -n 3
```

You get three keypairs. Cast only prints them to the terminal, it doesn't save them anywhere.

To save a wallet so that you can use it later, import it into the Foundry keystore:

```bash
cast wallet import <account-name> 
```

I recommend adding `--interactive`, with this flag cast ask you to paste the private key and set a password, so the key does not show up in your shell history.

Then you can use the stored wallet to send a transaction with `cast`:

```bash
cast send $CONTRACT_ADDRESS "contract_function(address,uint256)" 0xAddress 1000 --rpc-url $RPC --account <wallet-account>
```

If you only want to call a function without signing or publishing a transaction, you can use `cast call`.

```bash
cast call $CONTRACT_ADDRESS "contract_function()" --rpc-url $RPC
```

These are some commands I usually use to interact with smart contracts using the CLI.
