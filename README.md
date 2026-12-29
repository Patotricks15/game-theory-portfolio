# Game Theory ML Projects

A portfolio of independent projects that apply game theory and mechanism design to data and simulations: auctions, pricing, contracts, signalling, attribution, matching, adversarial learning, traffic, networks, and public goods.

Each project is its own GitHub repository with a reproducible pipeline, offline tests, an executed notebook, a FastAPI service, and a README that states its data, model, and limitations. There is no CI/CD.

## System design overview

This conceptual workflow describes the shared structure of the studies, not
an integrated production platform. Some inputs and agents are simulated.

```mermaid
flowchart LR
    A["Observed data or simulated scenarios"] --> B["Validate inputs and define participants"]
    B --> C["Specify strategies, incentives and constraints"]
    C --> D["Estimate payoffs or behavioral parameters"]
    D --> E["Choose auction, matching, allocation or game"]
    E --> F["Solve or simulate candidate outcomes"]
    F --> G["Compare baselines, equilibrium and welfare"]
    G --> H["Sensitivity and assumption checks"]
    H --> I["Decision report or API"]
    I --> J["Observed or simulated outcomes"]
    J --> K["Review assumptions and update scenarios"]
    K --> C
```

Simulation outcomes are conditional on the specified rules and assumptions;
they are not evidence of observed behavior.

## Projects

| # | Name | Dataset | Main method | Repository |
|---|------|---------|-------------|-------------|
| 1 | Ad Auction Bidding Strategy | zurfer/rtb (real-time bidding logs) | Logistic regression for conversion value, second-price auction simulation | [ad-auction-bidding-strategy](https://github.com/Patotricks15/ad-auction-bidding-strategy) |
| 2 | Reserve Price Optimization | Online auctions dataset | Lognormal valuation proxy, reserve price search | [reserve-price-optimization](https://github.com/Patotricks15/reserve-price-optimization) |
| 3 | Insurance Moral Hazard | Auto insurance claims data | Logistic regression on deductible and fraud outcomes, placebo test | [insurance-moral-hazard](https://github.com/Patotricks15/insurance-moral-hazard) |
| 4 | Education Wage Signalling | Wages by education, USA 1973–2022 | Mincer-style regression, sheepskin effect | [education-wage-signaling](https://github.com/Patotricks15/education-wage-signaling) |
| 5 | Shapley Channel Attribution | Multi-touch attribution dataset | Exact Shapley values over marketing channels | [shapley-channel-attribution](https://github.com/Patotricks15/shapley-channel-attribution) |
| 6 | Cooperative Revenue Sharing | Simulated supply-chain game | Core non-emptiness, Shapley allocation, Monte Carlo | [cooperative-revenue-sharing](https://github.com/Patotricks15/cooperative-revenue-sharing) |
| 7 | Driver–Passenger Matching | NYC yellow taxi trips, Jan 2016 (one month) | Gale–Shapley vs greedy vs welfare-maximising matching, simulated market | [driver-passenger-matching](https://github.com/Patotricks15/driver-passenger-matching) |
| 8 | School Choice Matching | Simulated student and school preferences | Deferred Acceptance vs Boston vs Top Trading Cycles | [school-choice-matching](https://github.com/Patotricks15/school-choice-matching) |
| 9 | Adversarial Spam Filter | SMS Spam Collection | Attacker–defender game with retraining, saturation stop | [spam-filter-attacker-defender](https://github.com/Patotricks15/spam-filter-attacker-defender) |
| 10 | IDS Evasion Game | Adversarial samples for NIDS (attacks only) | Stackelberg game with detection threshold | [ids-evasion-game](https://github.com/Patotricks15/ids-evasion-game) |
| 11 | Wardrop Traffic Equilibrium | Smart city traffic flow | BPR cost fit, price of anarchy | [wardrop-traffic-equilibrium](https://github.com/Patotricks15/wardrop-traffic-equilibrium) |
| 12 | Network Coordination and Diffusion | SNAP Twitter graph (subgraph) | Best-response dynamics on networks, Nash equilibrium checks | [network-coordination-diffusion](https://github.com/Patotricks15/network-coordination-diffusion) |
| 13 | Public Goods Contribution | Simulated public goods game | Nash vs social optimum, punishment mechanism | [public-goods-contribution](https://github.com/Patotricks15/public-goods-contribution) |

## Key limitations

- **Simulated games.** Projects 6, 7, 8, 13, and the auction simulation in project 1 use simulated agents or markets. Their results describe the model and its parameters, not observed behaviour. Each README reports sensitivity checks.
- **Weak data fit.** Projects 3, 4, and 11 use datasets that only partly match the game. Their READMEs say so. Project 3's causal reading is weakened by a significant placebo test.
- **Missing variables.** The auction dataset has no bid, price, or win columns, so bid shading on observed bids was not testable. Project 2 uses the highest bid per bidder as a valuation proxy, and no reserve beat the baseline on test data.
- **Partial samples.** Project 7 uses one month of taxi data. Project 12 uses a prefix-based subgraph of SNAP, not a random sample.
- **Adversarial and identification assumptions.** Project 9's retraining gains are optimistic because the same test set selects the best model. Project 10's benign class is simulated, and its threshold is not robust under sensitivity analysis.
- **Licences unverified.** Kaggle returned inconsistent or missing licence information for some datasets. Each project's `data/README.md` flags the licence to verify before reuse. Raw data is not published in any repository.

## Scope

This is part of a multi-plan portfolio. Each repository listed above is self-contained and can be cloned, tested, and run independently.
