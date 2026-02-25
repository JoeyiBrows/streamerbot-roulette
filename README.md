# Roulette Game - Commands & Bet Types

## Commands

### !spin - Spin the Wheel
Spin the roulette wheel with a specific bet amount and bet type.

**Usage:**
```
!spin <amount> <bet>
```

**Example:**
```
!spin 100 red
!spin 50 17
!spin 25 dozen1
```

### !letitride - Let It Ride
Re-bet your previous winning bet, adding the winnings to create a larger bet amount.

**Usage:**
```
!letitride
```

**Requirements:**
- Your last bet must have been a WIN
- You must have enough coins to cover the new bet amount (original bet + winnings)

**Example:**
- You bet 100 coins on "red" and WON 100 coins
- You now have 100 + 100 = 200 coins to wager
- Using !letitride will spin with a 200 coin bet on "red"

---

## Bet Types & Payout Ratios

### Even Money Bets (1:1 Payout)
Win what you bet. If you bet 100 coins, you win 100 coins.

| Bet Type | Description |
|----------|-------------|
| `red` | Wins if wheel lands on a red number (1-36, excluding 0) |
| `black` | Wins if wheel lands on a black number (1-36, excluding 0) |
| `odd` | Wins if wheel lands on an odd number (1-36, excluding 0) |
| `even` | Wins if wheel lands on an even number (1-36, excluding 0) |
| `high` | Wins if wheel lands on 19-36 (excluding 0) |
| `low` | Wins if wheel lands on 1-18 (excluding 0) |

**Example:** Bet 100 on red → Win → Gain 100 coins → New balance increases by 100

---

### Dozens (2:1 Payout)
Win double your bet. If you bet 100 coins, you win 200 coins.

| Bet Type | Description |
|----------|-------------|
| `dozen1` | Numbers 1-12 |
| `dozen2` | Numbers 13-24 |
| `dozen3` | Numbers 25-36 |

**Example:** Bet 100 on dozen1 → Win → Gain 200 coins → New balance increases by 200

---

### Columns (2:1 Payout)
Win double your bet. If you bet 100 coins, you win 200 coins.

| Bet Type | Description |
|----------|-------------|
| `column1` | Numbers in column 1 (1, 4, 7, 10, 13, 16, 19, 22, 25, 28, 31, 34) |
| `column2` | Numbers in column 2 (2, 5, 8, 11, 14, 17, 20, 23, 26, 29, 32, 35) |
| `column3` | Numbers in column 3 (3, 6, 9, 12, 15, 18, 21, 24, 27, 30, 33, 36) |

**Example:** Bet 100 on column2 → Win → Gain 200 coins → New balance increases by 200

---

### Straight Number Bet (35:1 Payout)
Win 35 times your bet. If you bet 100 coins, you win 3,500 coins. High risk, high reward!

| Bet Type | Description |
|----------|-------------|
| `0` to `36` | Pick a specific number (37 possible outcomes) |

**Example:** Bet 100 on 17 → Win → Gain 3,500 coins → New balance increases by 3,500

---

## Payout Summary Table

| Bet Category | Examples | Payout Ratio | Win Amount (if bet 100) |
|--------------|----------|--------------|------------------------|
| Even Money | red, black, odd, even, high, low | 1:1 | +100 coins |
| Dozens | dozen1, dozen2, dozen3 | 2:1 | +200 coins |
| Columns | column1, column2, column3 | 2:1 | +200 coins |
| Straight | 0-36 | 35:1 | +3,500 coins |

---

## Important Notes

- **Zero (0):** The green zero is a losing outcome for almost all bets (except direct bets on 0)
- **Losing Bet:** If you lose, your bet amount is deducted from your balance
- **Let It Ride Requirements:** Only available after a WIN. The new bet amount = original bet + winnings from the last spin

