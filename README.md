# PaymentFit

Card payments for owner-run shops: one price per revenue tier, a free statement check, and a POS display that can earn ad revenue.

## Architecture

```mermaid
flowchart TD
    U[Users: merchant, sales and support, advertiser]
    A[Apps: upload page, CRM, POS and display, ad dashboard]
    S[Core services: fee analysis, lead scoring, ad server, billing]
    E[External: payment partner, OCR and LLM, data and ad sources]
    U --> A --> S --> E
```

The licensed payment partner runs the terminal and handles all funds. PaymentFit only reads transaction and payout data.

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/f2980619-6ea4-4d52-b3cd-9954b5c60f03" />

## Components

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

