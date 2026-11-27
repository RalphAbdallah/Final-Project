# splIT: Wireframes

Low-fidelity layouts of the main screens, at phone width (390 px). Colors, type and spacing are in [DESIGN.md](DESIGN.md). On wider screens, the app stays a 480 px column in the middle.

Routes are in `client/src/App.jsx`. 🔒 = needs a logged-in payer (`RequireAuth` shows the log-in form instead).

Two areas:
- **Payer** (has an account): Home → New bill → Share → Bill screen (track who has paid) → Profile.
- **Guest** (no account): opens the link or QR code → types a name → claims items → tip → pay.

---

## 1. Landing: `/` (logged out)

```
┌──────────────────────────────┐
│                              │
│                              │
│            splIT             │
│   Split a receipt in under   │
│          a minute.           │
│                              │
│                              │
│ ┌──────────────────────────┐ │
│ │          Log in          │ │  lime
│ └──────────────────────────┘ │
│ ┌──────────────────────────┐ │
│ │    Create an account     │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘
```

## 2. Log in / Create an account: `/login`, `/signup`

```
┌──────────────────────────────┐
│ ‹                            │
│ Log in                       │  big title
│                              │
│ Email                        │
│ ┌──────────────────────────┐ │
│ └──────────────────────────┘ │
│ Password                     │
│ ┌────────────────────────👁┐ │  show / hide
│ └──────────────────────────┘ │
│    Incorrect email or password.  (red, only on error)
│                              │
│ ┌──────────────────────────┐ │
│ │          Log in          │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘
```
Sign-up adds a Name field, then goes to **Get paid**.

## 3. Get paid: `/get-paid` 🔒

```
┌──────────────────────────────┐        ┌──────────────────────────────┐
│ How do you accept money?     │        │ ‹                            │
│                              │        │ Link your                    │
│ [W] Whish Money          ✓   │        │ [W] Whish Money account      │
│ [O] OMT Pay                  │  ───▶  │                              │
│ [N] Neo Bank Audi            │        │ 1  Open the Whish app        │
│ [S] Suyool               ✓   │        │ │                            │
│                              │        │ 2  Tap Whish Me → Share QR   │
│ Cash always works.           │        │ │                            │
│                              │        │ 3  Save the image            │
│ ┌──────────────────────────┐ │        │                              │
│ │         Continue         │ │        │ ┌──────────────────────────┐ │
│ └──────────────────────────┘ │        │ │   Upload the QR image    │ │
└──────────────────────────────┘        │ └──────────────────────────┘ │
                                        └──────────────────────────────┘
```
The browser reads the QR code and saves the link inside it.

## 4. Home (payer dashboard): `/` (logged in)

```
┌──────────────────────────────┐  dark
│ Hi Ralph                 (👤)│  → Profile
│                              │
│ Still owed to you            │
│ $ 42.80                      │
│                              │
│ ──────────────────────────── │
│ Castle            $116.98    │
│ 26 Nov · 3 guests  $42.80 owed  (amber)
│ ──────────────────────────── │
│ Bistro             $38.00    │
│ 20 Nov · 2 guests   All paid │
│ ──────────────────────────── │
│                              │
│ ┌──────────────────────────┐ │
│ │         New bill         │ │  lime
│ └──────────────────────────┘ │
│ ┌──────────────────────────┐ │
│ │    Try a sample bill     │ │  only when the server has no OpenAI key
│ └──────────────────────────┘ │
└──────────────────────────────┘
```

## 5. New bill: `/bills/new` 🔒

Step 1, photos → step 2, check the bill (what the AI read; everything editable).

```
┌──────────────────────────────┐        ┌──────────────────────────────┐
│ ‹  New bill                  │        │ ‹  Check the bill            │
│                              │        │ Place  [Castle            ]  │
│ ┌──────┐ ┌──────┐ ┌──────┐   │        │ Date   [2026-11-26        ]  │
│ │  1   │ │  2   │ │  +   │   │        │ Currency [USD | LBP]         │
│ │photo │ │photo │ │      │   │  ───▶  │                              │
│ └──────┘ └──────┘ └──────┘   │        │ Items                        │
│   (unclear photo: red edge)  │        │ 2× Pizza          $20.00  ›  │
│                              │        │ 1× Burger         $12.00  ›  │
│ ┌──────────────────────────┐ │        │ + Add an item                │
│ │    Choose from photos    │ │        │ ──────────────────────────── │
│ └──────────────────────────┘ │        │ Subtotal          $32.00     │
│ ┌──────────────────────────┐ │        │ Tax (11%)          $3.52  ›  │
│ │       Read receipt       │ │        │ Service            $1.60  ›  │
│ └──────────────────────────┘ │        │ Bill total        $37.12     │
└──────────────────────────────┘        │ ┌──────────────────────────┐ │
                                        │ │       Create bill        │ │
                                        │ └──────────────────────────┘ │
                                        └──────────────────────────────┘
```
Tapping an item opens a bottom sheet (name, quantity, unit price).

## 6. Share: `/bills/:id/share` 🔒

```
┌──────────────────────────────┐
│ ‹  Castle                    │
│                              │
│      ┌────────────────┐      │
│      │ ▄▄▄ ▄ ▄▄ ▄▄▄  │      │
│      │ █ █ ▀▄▀ █ █   │      │  QR code of /b/<shareToken>
│      │ ▀▀▀ ▄▀▄ ▀▀▀  │      │
│      └────────────────┘      │
│   Scan to claim your items   │
│                              │
│ ┌──────────────────────────┐ │
│ │        Copy link         │ │  lime
│ └──────────────────────────┘ │
│ ┌──────────────────────────┐ │
│ │          Share           │ │  phone's share sheet (https only)
│ └──────────────────────────┘ │
└──────────────────────────────┘
```

## 7. Payer bill: `/bills/:id` 🔒

```
┌──────────────────────────────┐  dark top
│ ‹            (Edit) (Share)  │
│ Castle                       │
│ Bill total                   │
│ $ 116.98                     │  turns green once covered
│ Subtotal $116.16 + tips $0.82│  only when someone tipped
├──────────────────────────────┤  white sheet
│ People                       │
│ (M) Maya · Whish  $30.54 Paid│
│ (J) Jason · Cash  $21.10 Unpaid
│ Unpaid (not claimed)  $12.00 │  red
│                              │
│ Your items                   │
│ Pizza  $10.00   [ − 1 + ]    │
│ Salad   $8.00   [ Claim ]    │
│ Your tip              Add ›  │
│                              │
│ Receipt  [img] [img]         │
│ Subtotal · Tax · Service ·   │
│ Tips · Bill total            │
├──────────────────────────────┤
│ ┌──────────────────────────┐ │  dock
│ │          Submit          │ │  locks tips (→ red "Undo submit")
│ └──────────────────────────┘ │
└──────────────────────────────┘
```
Tapping a person opens a sheet: their amount, **Mark as paid** / **Mark as not paid**, **Remove from bill**. **Edit** (`/bills/:id/edit`) is the Check the bill screen again, with **Delete** at the bottom.

## 8. Guest bill: `/b/:shareToken` (no account)

```
┌──────────────────────────────┐  dark top
│ Castle · paid by Ralph       │
│ Your share                   │
│ $ 17 .40                     │
│ Items $15.00 + tax and service $2.40
├──────────────────────────────┤  white sheet
│ ┌───────────────────┐┌─────┐ │  before joining only
│ │ Your name         ││Join │ │
│ └───────────────────┘└─────┘ │
│ Items           10 of 15 claimed
│ Pizza $10.00  (R)(M) [ − 1 + ]│  lime tint = yours
│ Burger $12.00  (J)  [Claim]  │  greyed when all taken
│ Salad  $8.00        [Claim]  │
│ Unpaid                $12.00 │  red
├──────────────────────────────┤
│ ┌──────────────────────────┐ │  dock (once joined)
│ │           Done           │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘
```
Reopening the link skips the name: the guest token is in `localStorage`. "Not you?" joins as someone else.

## 9. Tip → Pay (one bottom sheet, two steps)

```
┌──────────────────────────────┐        ┌──────────────────────────────┐
│ Tip                       ×  │        │ Pay Ralph                 ×  │
│ ┌──────────────────────────┐ │        │ $ 20.00            [Copy]    │
│ │ Tip amount               │ │        │                              │
│ └──────────────────────────┘ │  ───▶  │ Payment method               │
│ ┌───────────┐ ┌───────────┐  │        │ (•) Cash                     │
│ │   $18     │ │   $20     │  │        │ ( ) [W] Whish Money          │
│ │   +$0.60  │ │   +$2.60  │  │        │ Hand Ralph $20.00 in cash.   │
│ └───────────┘ └───────────┘  │        │                              │
│ [  No tip  ]   [   Add   ]   │        │ (wallet: Open Whish → the    │
└──────────────────────────────┘        │  payer's own Whish link)     │
                                        └──────────────────────────────┘
```
Once the payer marks the guest as paid, the dock shows "✓ Paid · $20.00".

## 10. Profile: `/profile` 🔒

```
┌──────────────────────────────┐
│ ‹  Profile                   │
│ Payment methods        Edit  │  → Get paid
│ [W] Whish Money              │
│ [S] Suyool                   │
│                              │
│ Account                      │
│ Name             Ralph    ›  │
│ Email     ralph@…         ›  │
│ Change password           ›  │
│                              │
│ Log out                      │
│ Delete account               │  red, asks to confirm
└──────────────────────────────┘
```
