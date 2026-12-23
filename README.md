# Living Proof

**Pensions that pay the living, not the ghosts.**

Every month, a pensioner taps their fingerprint on their phone. That one tap is their proof of
life, and it releases this month's payment on Stellar in the same transaction. No yearly queue
to prove you're alive, and no payouts to ghost workers: if nobody taps, nothing is paid, and the
payer can see who has checked in and who has gone quiet.

Built for [Stellar Hacks: Full Orbit](https://dorahacks.io/hackathon/stellar-hacks-full-orbit/detail) (14–29 December 2026).

## Status

**Work in progress.** This repository was created on 23 December 2026. Everything below is the
plan; this section will say exactly what is finished, what is mocked and what is not done.

## Who it's for

- **Pension funds** that today make retirees appear in person every year to prove they're alive.
- **Aid programs** paying monthly support, which need to know payments reach real, living people.
- **Families abroad** sending monthly support to an elderly parent, who also want to know they're well.

## How it will work

1. **Enroll once.** The payer enrolls each person in person. The person gets a passkey wallet on
   their phone: no seed phrase, and no XLM needed, because fees are sponsored.
2. **Fund.** The payer deposits USDC into the program contract on Stellar.
3. **Tap monthly.** The person taps their fingerprint. The contract checks the passkey signature
   and pays this period's amount to them in the same transaction.
4. **See who's quiet.** The payer's dashboard shows who has checked in this period and who hasn't.
   Missed periods are not paid out.

## How to run

Coming soon: one command that starts the demo on Stellar testnet.

## Honest limits

- A passkey proves that the enrolled phone's owner tapped, not that they are a unique person.
  Enrollment is meant to happen in person, once; the monthly tap replaces the yearly queue.
- Testnet only during the hackathon.

## License

MIT
