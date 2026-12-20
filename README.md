# Did the ads actually work? An A/B test on 588K users

I built this project to practice A/B testing end to end on real data: check the data, run the significance test, work out what the result means for the business, and put it in a dashboard someone could actually use.

![Dashboard](dashboard/dashboard.png)

Interactive version on Tableau Public: [Marketing Campaign A/B Test Dashboard](https://public.tableau.com/app/profile/kpate304/viz/MarketingCampaignABTestDashboard/ABTestDashboard)

## The question

A company ran an ad campaign and held back a small control group. People in the control group saw a public service announcement (PSA) in the same spot instead of the ad. I wanted to answer two things: did the ad really increase conversions, and if it did, is the increase big enough to matter?

## The data

I used the [Marketing A/B Testing dataset](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing) from Kaggle. It has 588,101 users, one row each, with the group they were in (ad or psa), whether they converted, how many ads they saw, and the day and hour they saw the most ads.

The data was clean: no missing values and no duplicate users. I dropped one leftover index column that didn't mean anything.

The first thing I noticed was the split: 96% ad and 4% psa. That's intentional (the company wanted most people to see the ad), not a broken randomization, so I didn't treat it as a sample ratio mismatch. 23,524 control users is plenty for the overall comparison, but it becomes a problem once you slice the control group into small pieces. More on that below.

## How I tested it

I used a two-sample Z-test for proportions with a significance level of 0.05. The null hypothesis is that the ad makes no difference to the conversion rate.

For the test statistic I used the pooled standard error, because the test assumes there is no difference between the groups. For the 95% confidence interval I used each group's own rate instead, because there I'm estimating how big the difference actually is.

## What I found

|  | Ad | PSA (control) |
|---|---|---|
| Users | 564,577 | 23,524 |
| Conversions | 14,423 | 420 |
| Conversion rate | 2.55% | 1.79% |

The ad group converted 0.77 percentage points higher than the control group, a 43% relative lift. The Z-statistic is 7.37, the p-value is about 1.7 × 10⁻¹³, and the 95% confidence interval for the lift runs from 0.60 to 0.94 points. The interval doesn't come close to zero, so I'm confident the ads made a real difference.

## Is it worth it?

A significant result doesn't automatically mean the campaign is worth paying for, so I tried to size it. Across the 564,577 users who saw the ad, the lift works out to about 4,343 extra conversions (somewhere between 3,360 and 5,326, based on the confidence interval).

The ad group was shown about 14 million ads in total, which is roughly 3,227 impressions for every extra conversion. The dataset doesn't include ad costs or what a conversion is worth, so I can't say for certain the campaign was profitable. What I can give is the rule for deciding: it pays off if 3,227 impressions cost less than one conversion is worth. At a $5 CPM, for example (a made-up number, just to show the math), each extra conversion would cost about $16.

## Day and hour patterns

The ad group converted better than the control group on every day of the week. The gap was widest on Monday and Tuesday and narrowest on Thursday. By hour, both groups peaked in the afternoon, around 3 to 4 pm.

I'd treat these as leads rather than conclusions. Day and hour weren't randomly assigned, and the control group gets very thin once you split it into 24 hours. Hours 3 to 6 have only 23 to 89 control users each, so those points are mostly noise. Hours 0 to 2 are stranger: about 200 control users each and zero conversions, which is lower than I'd expect from chance alone. From this data I can't tell whether that's a data issue or something real.

## My recommendation

Keep the campaign running. The effect is real and large in relative terms. Before spending more on it, I'd want cost and revenue data to confirm the return.

If I kept going with this, I would:

- get ad costs and conversion values to calculate ROI properly
- test afternoon and early-week targeting as a new experiment, instead of assuming the pattern holds
- look into why the control group had zero conversions overnight
- use a bigger control group next time, so results by day or hour can be trusted

## Something I learned along the way

While learning the method, I worked through a reference notebook whose practical-significance check compared the values the wrong way round: it checked whether the minimum effect was larger than the lower bound of the confidence interval, instead of the other way round, which flips the answer. Catching that made me slow down and make sure I understood each formula before applying it to this dataset.

## Follow-up project

I later built an app that explains results like these in plain English: [AI-powered A/B test results explainer](https://github.com/PatelKaran22/ai-powered-ab-test-results-explainer). Python runs the statistics, a local LLM writes the explanation, and code checks every number before anyone reads it.

