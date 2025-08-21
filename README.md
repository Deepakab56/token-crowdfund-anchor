# 🎯 Solana Token Fundraiser Program (Anchor)

A crowdfunding Solana Program built on Solana using Anchor framework. This program allows users to contribute SPL tokens to a fundraiser, track contributions, and receive refunds if funding goals are not met within a set duration.

## 🚀 Features

- Initialize a fundraiser with a token goal and time limit
- Contribute SPL tokens to the fundraiser
- Check if funding goals are reached
- Refund contributors if goal not met by deadline

## 🧱 Program Structure

### Instructions

- `initialize`: Sets up the fundraiser with goal and duration.
- `contribute`: Allows users to send SPL tokens as contributions.
- `check_contributions`: Checks the current contribution status.
- `refund`: Allows contributors to get a refund if conditions are met.

### Modules

- `state`: Account structures and program state
- `instructions`: Instruction handlers
- `error`: Custom errors
- `constants`: Program constants


