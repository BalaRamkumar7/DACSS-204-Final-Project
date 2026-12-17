Portfolio Project: Does Fourth-Down Aggressiveness Win Football Games?
================
Bala Ramkumar -
December 17, 2026

- [Introduction](#introduction)
- [Data Visualizations](#data-visualizations)
  - [Independent Variable: Fourth-Down
    Aggressiveness](#independent-variable-fourth-down-aggressiveness)
  - [Dependent Variable: Win
    Percentage](#dependent-variable-win-percentage)
  - [Aggressiveness vs. Win
    Percentage](#aggressiveness-vs-win-percentage)
  - [Control Variable: Team Quality](#control-variable-team-quality)
- [Statistical Modeling](#statistical-modeling)
  - [Difference in Means (Welch Two-Sample
    t-test)](#difference-in-means-welch-two-sample-t-test)
  - [Linear Regression (IV Only)](#linear-regression-iv-only)
  - [Linear Regression (With
    Controls)](#linear-regression-with-controls)
- [Summary and Conclusion](#summary-and-conclusion)
  - [Limitations & Future
    Considerations](#limitations--future-considerations)

# Introduction

Over the past decade, NFL analytics departments have argued that coaches
punt and kick field goals far too often, and that going for it on fourth
down is usually worth more in expected points. Dan Campbell and his
Detroit Lions are the most prominent example of this. Other coaches have
listened too, as league-wide go-for-it rates have nearly doubled since
2018. But does being more aggressive than everyone else actually
translate into winning more games?

This project uses play-by-play and schedule data from nflverse
([github.com/nflverse/nflverse-data](https://github.com/nflverse/nflverse-data)),
an open-source project that publishes NFL data going back to 1999. The
play-by-play data has one row per play, including the down, the play
type, the win probability at the snap and the expected points added
(EPA) on the play. The schedules data has one row per game with final
scores. I loaded the 2018-2025 regular seasons in R with the `nflreadr`
package and combined them into one row per team-season, for 256
team-seasons.

> **Hypothesis:** Teams that go for it on fourth down more often than
> the league norm win a higher share of their games than conservative
> teams, even after accounting for team quality.

The worry with a simple comparison is that good teams may go for it more
simply because they are good. A strong offense faces more short fourth
downs and converts them more often, so its coach has more reason to keep
the offense on the field. That’s why the analysis controls for team
quality.

**Variables Used:**

**Dependent Variable**

- **Win percentage:** the share of regular-season games a team won (ties
  count as half a win).

**Independent Variable**

- **Go-for-it rate vs. the league norm:** the percentage of fourth downs
  on which a team ran or passed instead of punting or kicking a field
  goal, minus that season’s league average (in percentage points). Only
  neutral situations are counted, because the team’s win probability was
  between 10% and 90%, and more than two minutes remained in the half.
  This removes desperation fourth downs, where losing teams go for it
  because they have no other choice. Teams above the norm are labeled
  “Aggressive” and teams below it “Conservative”.

**Control Variables**

- **Team quality:** offensive EPA per play minus defensive EPA per play
  allowed, on downs 1-3 only. Leaving out fourth downs keeps this
  measure separate from the IV.
- **Average yards to go on fourth down:** teams that face shorter fourth
  downs have easier decisions to go for it.

# Data Visualizations

### Independent Variable: Fourth-Down Aggressiveness

![](fourth_down_project_files/figure-gfm/iv-plots-1.png)<!-- -->

The typical team went for it on 13.0% of neutral fourth downs (mean
14.0%, SD 5.9 points). The distribution is skewed right, as a small
group of teams went for it on 25-32% of their fourth downs.

![](fourth_down_project_files/figure-gfm/norm-plot-1.png)<!-- -->

The league average rose from 9.3% in 2018 to 17.6% in 2025. A 15%
go-for-it rate was aggressive in 2018 and below average in 2025, so each
team is compared to the average for its own season. By that measure, 109
team-seasons were aggressive and 147 were conservative.

### Dependent Variable: Win Percentage

![](fourth_down_project_files/figure-gfm/dv-plot-1.png)<!-- -->

Win percentage averages exactly 50.0%, because every win is someone
else’s loss. It ranges from 6.2% to 88.2% (SD 19.0 points).

| Variable                            |  Mean |    SD |    Min | Median |   Max |
|:------------------------------------|------:|------:|-------:|-------:|------:|
| Go-for-it rate (%)                  | 13.98 |  5.87 |   3.70 |  12.99 | 31.91 |
| Go-for-it rate vs. norm (pct. pts.) |  0.00 |  5.31 | -10.44 |  -0.87 | 17.86 |
| Win percentage (%)                  | 50.01 | 18.98 |   6.25 |  50.00 | 88.24 |
| Net EPA/play (downs 1-3)            |  0.00 |  0.10 |  -0.23 |  -0.00 |  0.25 |
| Avg. yards to go on 4th down        |  7.75 |  0.76 |   6.17 |   7.69 |  9.64 |

Summary statistics (n = 256 team-seasons)

### Aggressiveness vs. Win Percentage

![](fourth_down_project_files/figure-gfm/iv-dv-plots-1.png)<!-- -->

Aggressive teams won 51.9% of their games on average, compared with
48.6% for conservative teams. The scatter plot shows a slight upward
trend, but the points are widely spread around the line.

### Control Variable: Team Quality

![](fourth_down_project_files/figure-gfm/control-plot-1.png)<!-- -->

Team quality is positively correlated with aggressiveness (r = 0.17),
and it is very strongly correlated with winning (r = 0.87). The colors
show that almost all of the variation in win percentage runs left to
right (team quality), not up and down (aggressiveness). That pattern is
exactly the confounding the hypothesis has to get past.

# Statistical Modeling

### Difference in Means (Welch Two-Sample t-test)

| Group        | Team-seasons | Mean win % |
|:-------------|-------------:|-----------:|
| Aggressive   |          109 |      51.9% |
| Conservative |          147 |      48.6% |

The 3.4-point gap (t = 1.40, p = 0.162) is not statistically
significant. Splitting teams into two groups is a blunt measure, though,
so the regressions below use the full continuous IV.

------------------------------------------------------------------------

### Linear Regression (IV Only)

| Metric        | Value |
|:--------------|------:|
| R²            | 0.027 |
| Adjusted R²   | 0.024 |
| F statistic   |   7.2 |
| Model p-value | 0.008 |
| Observations  |   256 |

Model summary

| Variable                                   | Coefficient | Std. Error |  P-Value |
|:-------------------------------------------|------------:|-----------:|---------:|
| Intercept                                  |      0.5001 |     0.0117 | \< 0.001 |
| Go-for-it rate vs. league norm (pct. pts.) |      0.0059 |     0.0022 |    0.008 |

Coefficients and p-values

On its own, aggressiveness is a statistically significant predictor of
winning (p = 0.008). Each percentage point above the league norm goes
with about 0.59 points of win percentage. For a team 10 points above the
norm, that’s roughly 1.0 extra wins over a 17-game season. But
aggressiveness explains only 2.7% of the variation in win percentage.

------------------------------------------------------------------------

### Linear Regression (With Controls)

| Metric        |    Value |
|:--------------|---------:|
| R²            |    0.765 |
| Adjusted R²   |    0.762 |
| F statistic   |    273.3 |
| Model p-value | \< 0.001 |
| Observations  |      256 |

Model summary

| Variable                                   | Coefficient | Std. Error |  P-Value |
|:-------------------------------------------|------------:|-----------:|---------:|
| Intercept                                  |      0.5350 |     0.0645 | \< 0.001 |
| Go-for-it rate vs. league norm (pct. pts.) |      0.0003 |     0.0012 |    0.812 |
| Team quality (net EPA/play, downs 1-3)     |      1.6274 |     0.0585 | \< 0.001 |
| Avg. yards to go on 4th down               |     -0.0045 |     0.0083 |    0.588 |

Coefficients and p-values

After adding team quality and average yards to go, R² jumps from 0.027
to 0.765. The aggressiveness coefficient drops to 0.03 points and is no
longer significant (p = 0.812). Team quality does nearly all the work:
each 0.1 increase in net EPA per play is worth about 16.3 points of win
percentage.

![](fourth_down_project_files/figure-gfm/coef-plot-1.png)<!-- -->

# Summary and Conclusion

I hypothesized that teams that go for it on fourth down more often than
the league norm win a higher share of their games, even after accounting
for team quality. The results do not support the hypothesis. On their
own, aggressive teams do win more often: the bivariate regression shows
a small but significant positive relationship. But that relationship
disappears once team quality is in the model. Better teams tend to be
more aggressive, and better teams win. Once you compare teams of similar
quality, going for it more often than the league norm isn’t associated
with a meaningfully different win percentage. The controlled model
explains about 76% of the variation in win percentage, almost all of it
from team quality.

This doesn’t mean going for it is a bad decision. Each fourth-down
decision affects only a handful of plays per game, so even a correct,
positive-value strategy would add only a fraction of a win per season.
An effect that small is very hard to detect against everything else that
decides a season.

### Limitations & Future Considerations

**Win percentage is a blunt outcome:** A season is only 16-17 games, and
fourth-down decisions make up a tiny share of the plays. A better next
step is to measure the win probability each team gains or loses on its
fourth-down plays (win probability added, which is in the play-by-play
data). That would test the decisions directly instead of relying on the
season record.

**Aggressiveness isn’t the same as good decision-making:** A team can go
for it often in bad spots, like 4th-and-8 at its own 30, or rarely but
only in the right spots. A stronger IV would compare each decision with
what a fourth-down model recommends, such as the one in the nflverse
`nfl4th` package.

**Possible reverse causation and overlap:** Coaches may get more
aggressive because they trust a strong offense. And an offense that
knows it may use fourth down can play differently on third down, which
could feed into the team-quality measure. Year-to-year models (for
example, whether a change in aggressiveness predicts a change in wins
for the same team) or a coach-level analysis could help separate these
effects.

**Sample size:** With 256 team-seasons, the study can detect only fairly
large effects. Adding earlier seasons would help, but fourth-down norms
were very different before 2018.

------------------------------------------------------------------------

*Data: nflverse play-by-play and schedules, accessed with the `nflreadr`
R package (Ho & Carl),
[github.com/nflverse/nflverse-data](https://github.com/nflverse/nflverse-data).
Win probability and EPA values come from the nflfastR models included in
the play-by-play data.*
