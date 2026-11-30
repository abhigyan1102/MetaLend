# Your mission

You are a security auditor. MetaLend, a Solana lending protocol, launched in a hurry and its developers left mistakes behind. Your job:

1. **Find vulnerabilities** through code review and testing.
2. **Exploit them** with proofs of concept: at least two, ideally three or more.
3. **Document your findings** with clear, actionable explanations.

Download the starter code with the button above. It contains the MetaLend program, a README with the protocol's business requirements, and happy-path tests.

# Protocol overview

MetaLend is a flexible lending protocol with:

- Multi-asset support (any SPL token)
- Permissionless market creation
- Interest-bearing cTokens for suppliers
- Cross-asset borrowing with collateral
- A liquidation system for bad debt
- Flash loans for arbitrage

# Getting started

Required Anchor CLI: **v0.31.1**.

```bash
yarn install
anchor build
anchor test
```

Start with these files:

- `programs/capstone/src/lib.rs`: entry points for every instruction
- `programs/capstone/src/state.rs`: account structures and data layout
- `programs/capstone/src/instructions/`: the core business logic

A PoC should read like a story: set up, attack, prove it worked, show the impact.

```typescript
it("EXPLOIT: PDA collision", async () => {
  // 1. Set up the conditions
  // 2. Run the attack
  // 3. Check the exploit worked
  // 4. Show the impact (funds stolen, etc.)
});
```

# What to hand in

A `SECURITY_REPORT.md` with, for every vulnerability:

1. **Title**: a clear, descriptive name
2. **Severity**: High, Medium, Low or Informational
3. **Location**: file and line numbers
4. **Description**: what the vulnerability is and why it exists
5. **Impact**: what an attacker could achieve
6. **Proof of concept**: which PoC demonstrates it
7. **Recommendation**: how to fix it properly

Your proofs of concept go in a `poc/` folder, in any language (TypeScript tests, Rust, scripts). You don't need to send the program back.

# How to submit

Due **11 December 2026, 23:59 UTC**. Late uploads are accepted until **18 December 2026, 23:59 UTC** and are marked Late.

1. Make one .zip with `SECURITY_REPORT.md` in the top folder and your `poc/` folder next to it.
2. Leave out `node_modules/` and `target/`. The zip can be up to 50 MB.
3. Upload it on this page. You'll get a receipt by email.
4. You can upload a new version any time before the deadline. We grade the latest one.

# How we grade

Your reviewer reads your report, runs your PoCs and gives you three things:

- **Grade**: a letter from A+ to F.
- **Points**: the sum of everything below. There is no maximum, so every extra real finding counts.
- **Issues found**: how many of the known vulnerabilities in MetaLend your report covers.

Where points come from:

| What | Points |
|------|--------|
| Each valid finding | more for a higher true severity, less for Low and Informational |
| Report quality: clear root cause, impact and recommendation | up to 20 |
| Proofs of concept that run and prove the point | up to 10 |
| Handed in on time | 5 |

You also get your reviewer's full written report: what you found, what you missed, what your PoCs prove and where to improve. Grades appear on this page once they are released, and you get an email.

# Hints

1. **Start simple**: look for obvious issues like missing `require!` checks.
2. **Follow the money**: focus on functions that move tokens or change balances.
3. **Question everything**: why is this check here? What if it weren't?
4. **Think economically**: what would make this profitable to exploit?
5. **Test edge cases**: zero amounts, maximum values.
6. **Read the docs**: knowing Anchor's security features helps you spot bypasses.

# Rules

- **This code is vulnerable on purpose.** Don't reuse its patterns in real protocols.
- **Work on your own.** This is an individual assessment.
- **Ask if something is unclear**, but not for hints about specific vulnerabilities.
- **Show your thinking**, not just your answers.
- **Do not use LLMs to find vulnerabilities.** General Solana and Anchor questions are fine. We check for this, and it means disqualification.
- **Code marked `CAPSTONE_SAFE` is assumed safe.** Some details are hardcoded and marked that way: don't report them.
