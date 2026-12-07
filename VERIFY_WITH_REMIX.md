# Verify with Remix

Verify a smart contract on Etherscan using the [Remix](https://remix.ethereum.org/) contract verification plugin.

Source: https://docs.etherscan.io/llms.txt (Etherscan docs, "Verify with Remix").

## Activate

Once you've written and deployed your contract, open the **Plugin Manager** and select **Contract Verification**.

## Add an API Key

The Etherscan verification plugin requires an API key. Click the "Enable" link, add your key, and leave the rest as default.

## Verify

1. Fill in the chain, contract address, and contract name that you deployed.
2. Make sure the Etherscan checkbox is enabled.
3. Click **Verify**. Without this, the contract won't show as verified on Etherscan's explorer.

Once verified, you will see a green ✅.

> This open source integration was shipped by [@manuelwedler](https://github.com/manuelwedler) and the Remix team.
