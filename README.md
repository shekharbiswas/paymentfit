# PaymentFit

Card payments for owner-run shops: one price per revenue tier, a free statement check, and a POS display that can earn ad revenue.

## Architecture

```mermaid
flowchart LR
    U[Users] --> A[Apps] --> S[Core services] --> E[External]
```

| Users | Apps | Core services | External |
|---|---|---|---|
| Merchant | Upload page, POS display | Fee analysis, billing | Payment partner |
| Sales and support | CRM | Lead scoring | OCR and LLM, directories |
| Advertiser | Ad dashboard | Ad server | Ad platforms |

The licensed payment partner runs the terminal and handles all funds. PaymentFit only reads transaction and payout data.

## Components

<img width="600" height="350" alt="image" src="https://github.com/user-attachments/assets/f2980619-6ea4-4d52-b3cd-9954b5c60f03" />

| Component | Job |
|---|---|
| Upload page | Merchant sends a photo or PDF of the statement |
| Fee analysis | Extracts fees, works out the effective rate, creates the offer |
| CRM | Leads, appointments, human review queue |
| Lead scoring | Removes chains and excluded sectors, sets priority |
| POS and display | Checkout, merchant offers, ad spots |
| Ad server | Delivers spots, counts one impression per payment |
| Billing | Matches payouts, issues merchant ad credits |

## Roadmap

1. **MVP:** upload page, fee analysis (by hand first), simple CRM.
2. **Pilot (20 merchants):** POS display with the merchants' own offers only.
3. **Neighbourhood network:** merchants book spots on each other's displays.
4. **Brands:** connect ad platforms once the network is large.

## Rules

- A person checks every statement result before it is sent.
- No ads while the customer is paying.
- No cameras or person recognition.

## Open points

- Payment partner, and whether it provides an API or export
- Buy or build the POS
- Data storage, deletion period and consent (lawyer)
- Business card surcharge and minimum revenue


