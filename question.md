**Part 1: Partner selection and load balancing**

Stripe operates globally and integrates with numerous partners to facilitate paying out funds to merchants. To ensure reliability, Stripe maintains partner redundancy so that a partner is always available to pay out funds in a particular market or region.

In this problem, implement a subset of Stripe’s payout partner selection logic, which selects a partner when a merchant initiates a payout.

The pseudocode function signature is:

```text
function route_payout(
    routing: Routing,
    availability: Availability,
    country: string,
    currency: string
) -> string
```

`country` is the destination country of the bank account for the payout. `currency` is the currency of the payout amount.

The function returns a string representing the chosen partner’s name.

**Routing**

The `routing` parameter is a routing tree that encodes partner selection based on various attributes:

```text
{
    country: {
        currency: [partner]
    }
}
```

Example:

```python
routing = {
    'US': {
        'eur': ['bank_corp'],
        'usd': ['treasury_inc', 'nearstay']
    },
    'GB': {
        'gbp': ['royal_money', 'bank_corp']
    }
}
```

**Availability**

Partners may experience downtime and may not be able to honor the payout instructions Stripe sends. Stripe maintains information on partner availability and routes payouts to available partners.

Availability is encoded as a dictionary:

```text
{
    partner: boolean
}
```

A partner ID maps to a boolean indicating availability: `True` means available; `False` means unavailable.

Example:

```python
availability = {
    'treasury_inc': False,
    'bank_corp': True
}
```

**Task**

Implement `route_payout` such that the selected partner meets these conditions:

- Matches the `country` and `currency` parameters.
- Is available.
- If a partner is absent from the availability dictionary, consider it available.

To ensure reliability and redundancy, Stripe tries to avoid overloading any particular partner. A load balancing system should evenly split payouts across available partners.

Given a series of payouts for a particular `(country, currency)` combination, ensure the load is evenly split across its available partners.

For example, given these payouts, executed in order:

```python
payouts = [
    ('US', 'usd'),
    ('US', 'usd'),
    ('US', 'usd'),
    ('US', 'usd'),
    ('US', 'eur'),
    ('US', 'eur')
]
```

And this routing and availability:

```python
routing = {
    'US': {
        'eur': ['bank_corp'],
        'usd': ['treasury_inc', 'nearstay']
    },
    'GB': {
        'gbp': ['bank_corp', 'royal_money'],
        'usd': ['bank_corp', 'royal_money']
    }
}

availability = {
    'treasury_inc': True,
    'nearstay': True,
    'bank_corp': True
}
```

The expected partners chosen are:

```python
[
    'treasury_inc',  # treasury_inc: 1
    'nearstay',      # treasury_inc: 1, nearstay: 1
    'treasury_inc',  # Previous split was 50/50; either available partner may be chosen.
    'nearstay',      # treasury_inc: 2, nearstay: 2
    'bank_corp',     # Receives 100% of ('US', 'eur') payouts.
    'bank_corp'      # Only available partner for ('US', 'eur').
]
```

**Additional supplied test examples**

The basic routing examples select:

```python
routing = {
    'US': {
        'eur': ['bank_corp'],
        'usd': ['treasury_inc', 'nearstay']
    },
    'GB': {
        'gbp': ['bank_corp', 'royal_money'],
        'usd': ['bank_corp', 'royal_money']
    }
}

# Expected: 'bank_corp'
route_payout(
    routing,
    {'treasury_inc': False, 'bank_corp': True},
    'US',
    'eur'
)

# Expected: 'royal_money'
route_payout(
    routing,
    {'royal_money': True, 'bank_corp': False},
    'GB',
    'usd'
)
```

The load balancing test setup is:

```python
availability = {
    'treasury_inc': True,
    'nearstay': True,
    'bank_corp': True,
    'nexus_llc': False
}

routing = {
    'US': {
        'eur': ['bank_corp'],
        'usd': ['treasury_inc', 'nearstay']
    },
    'GB': {
        'gbp': ['bank_corp', 'royal_money'],
        'usd': ['bank_corp', 'royal_money']
    },
    'DE': {
        'eur': ['nexus_llc', 'de_bank']
    }
}

# Format: (test_case, expected_output)
test_case1 = [
    (('US', 'usd'), 'treasury_inc'),
    (('US', 'usd'), 'nearstay'),
    (('US', 'usd'), 'treasury_inc'),
    (('US', 'usd'), 'nearstay')
]
```

**Part 2: Configurable traffic splits**

Some partners can handle more load than others. Stripe needs a way to route traffic based on the proportion of payouts each partner should handle.

Extend `route_payout` to accept a new parameter, `traffic_split_config`.

This parameter encodes the desired percentage of payouts for a `(country, currency)` pair that should be routed through a given partner:

```text
{
    (country, currency): {
        partner: percentage
    }
}
```

Example:

```python
traffic_split_config = {
    ('US', 'usd'): {
        'treasury_inc': 0.5,
        'nearstay': 0.5
    },
    ('GB', 'gbp'): {
        'bank_corp': 0.7,
        'royal_money': 0.3
    }
}
```

The traffic split system aims to minimize the absolute percentage difference for all available partners for a given `(country, currency)` combination.

For example, given these payouts, executed in order:

```python
payouts = [
    ('GB', 'gbp'),
    ('GB', 'gbp'),
    ('GB', 'usd'),
    ('GB', 'gbp'),
    ('GB', 'gbp')
]
```

And this configuration:

```python
routing = {
    'GB': {
        'gbp': ['bank_corp', 'royal_money'],
        'usd': ['bank_corp', 'royal_money']
    }
}

availability = {
    'royal_money': True,
    'bank_corp': True
}

traffic_split_config = {
    ('GB', 'gbp'): {
        'bank_corp': 0.7,
        'royal_money': 0.3
    },
    ('GB', 'usd'): {
        'bank_corp': 0.3,
        'royal_money': 0.7
    }
}
```

The expected partners chosen are listed below. Percentages show the current distribution of selections for the relevant `(country, currency)` combination:

```python
[
    'bank_corp',    # GBP: bank_corp=100%
    'royal_money',  # GBP: bank_corp=50%, royal_money=50%
    'royal_money',  # USD: royal_money=100%
    'bank_corp',    # GBP: bank_corp≈66%, royal_money≈33%
    'bank_corp'     # GBP: bank_corp=75%, royal_money=25%
]
```

Implement `route_payout` with these additional requirements:

- Minimize the absolute percentage difference for all available partners for a given `(country, currency)` combination.
- If multiple choices tie when minimizing that difference, any tied available partner can be chosen.
- Traffic may exceed or fall below the configured split, but the absolute percentage difference must be minimized.
- You may assume any partner with a traffic split configuration is available.
- You may assume the percentages within a traffic split always add up to 100%.

All requirements from Part 1 must be respected.
