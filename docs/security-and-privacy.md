# Security and Privacy

## Sign-in and API access

User sign-in establishes an account session. Developer API keys are separate integration credentials and should be stored only in trusted server-side environments. Never commit them or embed them in browser or mobile bundles.

## Asset authorization

An API key alone cannot authorize a swap or withdrawal. The account owner must review and approve the requested operation through the supported authorization flow. Confirm the latest request details before approval.

## Account separation

AI usage and DeFi operations use separate Bunkers. Do not treat AI trial credit as an asset balance, and do not send deposits to an owner wallet.

## Public-chain visibility

Pseudonymous feed summaries omit account identifiers and conversation content, but on-chain activity remains public. Do not describe blockchain transactions as anonymous.

## Security limitations

No documentation, source repository, or local test result is a security audit or a guarantee against loss. Verify live service readiness and contract information independently.
