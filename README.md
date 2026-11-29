# The Precision Economy

**Where value moves when attention is the binding constraint and advice is free**
Market report · November 2026 · Standalone

---

## At a glance

| Signal | Reading |
|---|---|
| Global advertising, 2026 | $1.06–1.34 trillion depending on forecaster; social, search and retail media = 66% of the total; ~72% of spend algorithm-driven |
| Social media attention, 2026 | 5.66 billion users; ~141 minutes per user per day; ~2.5 trillion hours a year in social apps |
| Advice-first AI, 2026 | ChatGPT 900 million weekly users (Feb) rising toward 1.2 billion; 36 billion hours in generative-AI apps in H1 2026, double the prior year; three assistants hold ~90% of time |
| Human-judgment data, 2025–26 | Surge AI ~$1.2B revenue; Scale AI ~$870M; Handshake and Mercor each past $1B annualized; RLHF-platform spend forecast $2.8B → $18.6B by 2034 |
| Decision support, 2025 | Decision-intelligence software and services $10–21B; 14–20% annual growth |
| Attention protection, 2026 | Digital-detox apps ~$1.0–1.2B; focus-management software ~$4.2B; pre-employment assessment $1.3–2.8B |
| Workplace reliance, 2026 | 87–90% of knowledge workers use AI; half say they over-rely on it; 44% of AI users call their own output "slop"; 6.4 hours a week spent supervising AI output |
| Regulation, 2025–26 | Australia removed 4.7 million under-16 accounts, yet 80%+ of under-16s still use social media; EU Digital Fairness Act proposed 11 Nov 2026 with fines up to 6% of global turnover and a right to switch off streaks and autoplay |

**Bottom line.** Every person has a finite capacity to discriminate finely among things, a precision budget, and two rules compete to spend it. The passive rule allocates precision to whatever is seen most; the active rule allocates it to what is at stake. For two decades the largest markets in the digital economy have monetized the passive rule by setting what people see. A new layer, instant advice from AI assistants, now sits in front of the active rule and, under identifiable conditions, suppresses the attention that would have produced the best decisions. The result is a market in which human precision is simultaneously the most expensive input in AI training, the most eroded asset in the workplace, and the most contested object of regulation. Value is moving to whoever can allocate, protect, measure or sell precision on the few dimensions that move outcomes.

---

## 1. Executive summary

1. **Attention has been priced for twenty years; precision has not.** The $1.06–1.34 trillion advertising market pays for exposure. Exposure, under the efficient-coding rule that governs perception and valuation, silently sets where a person can discriminate finely and where they cannot. The market has been buying the allocation of human precision without naming it.

2. **Advice-first AI changes the structure of the problem.** Nine hundred million to 1.2 billion weekly users now receive a fluent answer before they have formed their own estimate. Theory from the rational-inattention literature shows that advice arriving before costly self-acquisition can lower decision quality through "concentrated shutdown" (beliefs become decisive enough that valuable follow-up attention stops) and "attention dilution" (low-stakes distinctions draw attention from high-stakes ones), and that cheaper, more fluent advice makes both worse. Workplace surveys match the signature: near-universal use, half of users self-reporting over-reliance, and a growing share of output its own authors call slop.

3. **Human precision has become the scarcest input in AI itself.** The vendors supplying expert human judgment to frontier labs grew from a commodity labeling niche to four companies at or above $1B annualized revenue in two years. New results show pairwise human comparisons are attention-limited measurements that no scalar reward can fully represent, so the market is repricing from label volume to attended information per label.

4. **The regulatory front has moved from content to design.** Australia's under-16 ban removed 4.7 million accounts and failed to change usage; the EU's Digital Fairness Act proposal, by contrast, targets the mechanisms that capture the passive budget (streaks, autoplay, infinite feeds, dark patterns) and gives users the right to switch them off. Design-level regulation is the first policy instrument aimed at the allocation rule rather than at the content.

5. **Five value pools will grow faster than the market:** attention-protective design and compliance; acquisition-first decision tooling (products that make the user estimate before the model answers); premium, attention-measured human judgment; precision-building services (practice, coaching, tool-off training); and evaluator-attention products in hiring and assessment. Exposure capture without consent, advice-first interfaces without sequencing, and commodity labeling lose share.

6. **The largest uncertainty is measurement.** Attention can be sold without being measured; precision cannot. The firms that build instruments for attended information (response times, gaze, follow-up acquisition, tool-off performance) will set the terms for everyone else.

---

## 2. The thesis: two budgets, one scarce resource

Perception, valuation and choice all run on limited precision. Fisher information measures how finely a system can tell nearby values apart; the Cramér–Rao bound says no judgment can be sharper than that allows. Two rules allocate it.

**The passive rule.** Under efficient coding, precision is allocated in proportion to how often a value is encountered: the encoding constraint sets prior density proportional to the square root of Fisher information, so the most frequently seen values are the most finely discriminated, and bias is largest where precision falls off at the edges of exposure ([Wei & Stocker 2017, PNAS](https://pmc.ncbi.nlm.nih.gov/articles/PMC5617240)). The same rule governs value: subjective valuation is an information-maximizing inference under limited coding resources, adapted to the distribution of values in the environment ([Polanía, Woodford & Ruff 2019, Nature Neuroscience](https://www.nature.com/articles/s41593-018-0292-0)), and risk-taking is most sensitive to payoffs encountered most frequently ([Frydman & Jin 2022, QJE](https://blogs.cornell.edu/lawrencejin/files/2023/01/ecrc_fj_qje_final_version.pdf)). Whoever sets what a person sees sets what that person can judge.

**The active rule.** Under rational inattention, a person chooses where to attend by stakes net of cost, and the choice bends toward the prior: with costly information, choice follows a generalized logit in which prior attractiveness shifts perceived value and only a consideration subset is examined ([Matějka & McKay 2015, AER](https://home.cerge-ei.cz/matejka/logit_FM_AM.pdf); [Caplin, Dean & Leahy 2019](https://www.columbia.edu/~md3405/Working_Paper_18.pdf); [review](https://www.aeaweb.org/doi/10.1257/jel.20211524)). Fine distinctions among similar options are the expensive ones ([Hébert & Woodford 2021, AER](https://www.aeaweb.org/doi/10.1257/aer.20200154); [Pomatto, Strack & Tamuz 2023](https://arxiv.org/abs/1812.04211v4)).

**The market map follows from the two rules.** Advertising and feeds monetize the passive rule. AI assistants intercept the active rule. Human-judgment vendors sell precision to the systems that are intercepting it. Decision-support and assessment markets try to measure it. Attention-protection products and design regulation try to return control of the passive rule to the person. Each pool below is one position in that structure.

---

## 3. Market map

Estimates in several of these markets differ by a factor of two across sources; ranges are given and the direction is the point.

| Pool | Role in the structure | 2025–26 size | Growth | Direction |
|---|---|---|---|---|
| **Exposure capture** (advertising, feeds) | Sets the prior; monetizes the passive rule | Ads $1.06–1.34T; social ads ~$395B; 5.66B social users; 141 min/day | 5–12% total; social ~21% | Still growing; design regulation arriving |
| **Advice-first AI** (assistants, copilots) | Sits in front of the active rule | ~1B weekly users; 36B hours H1 2026; >$5B consumer IAP in 2025 | Hours +109% YoY | Fastest-growing attention sink in history |
| **Human-judgment supply** (RLHF, expert data) | Sells precision to AI | Four vendors ≥$1B annualized; labeling market $4.9B (2025); RLHF platforms $2.8B → $18.6B (2034) | 20–35% | Repricing from volume to attended quality |
| **Decision support** (decision intelligence) | Tries to raise active precision in enterprises | $10–21B | 14–20% | Growing; exposed to advice-first failure modes |
| **Attention protection** (detox, focus, wellbeing) | Returns control of the passive rule | Detox apps $1.0–1.2B; focus management ~$4.2B | 7–24% | Small, accelerating, policy tailwind |
| **Evaluator attention** (assessment, pre-hire testing) | Measures precision in others | Pre-employment tools $1.3–2.8B; assessment services $10.6–16.9B | 9–11% | Shifting toward work samples and attended measurement |

Sources: advertising ([WARC Q3 2026](https://ppc.land/warc-forecasts-social-media-ad-spend-gains-21-3-to-394-6bn-in-2026/); [dentsu May 2026](https://www.dentsu.com/news-releases/ad-spend-growth-is-projected-to-slow-to-5-percent-in-2026-still-outpacing-economic-growth); [dentsu Dec 2025](https://www.marketing-interactive.com/global-ad-spend-set-to-surpass-usd-1-trillion-in-2026-apac-leads-growth)); social usage ([DataReportal via Al Jazeera](https://www.aljazeera.com/news/2026/6/30/social-media-calculator-how-much-of-your-life-is-spent-on-social-media); [Statista](https://www.statista.com/statistics/433871/daily-social-media-usage-worldwide/)); AI usage ([TechCrunch](https://techcrunch.com/2026/06/16/chatgpts-market-share-slips-below-50-for-first-time/); [Sensor Tower State of AI 2026](https://sensortower.com/press/sensor-tower-state-of-ai-2026-report-global-time-spent-on-generative-ai-apps-projected-to-more-than-double-year-over-year); [State of Mobile 2026](https://sensortower.com/blog/state-of-mobile-2026)); judgment supply ([Reuters via AOL](https://www.aol.com/news/exclusive-scale-ais-bigger-rival-152327362.html); [Sacra](https://sacra.com/research/surge-ai); [The Information via SaveDelete](https://savedelete.com/article/ai-data-labeling-startups-handshake-and-mercor-both-hit-1-billion-in-annualized-revenue/); [RLHF platform forecast](https://lemon.io/blog/rlhf-platforms/)); decision intelligence ([GMI](https://www.gminsights.com/industry-analysis/decision-intelligence-market); [Mordor](https://www.giiresearch.com/report/moi2118859-decision-intelligence-software-market-share.html)); attention protection ([Roots Analysis](https://www.rootsanalysis.com/digital-detox-apps-market); [Marketintelo](https://marketintelo.com/report/focus-management-app-market)); assessment ([Insight Partners](https://www.theinsightpartners.com/reports/pre-employment-assessment-tools-market); [Research and Markets](https://www.researchandmarkets.com/reports/5994758/assessment-services-market-insights-analysis)).

**Three observations on the map.**

*The exposure pool dwarfs everything else, and it is becoming more algorithmic, not less.* Roughly 72% of ad spend is algorithm-driven in 2026, forecast to reach 76% by 2028; social media alone is 29% of global ad spend and growing 21% a year. The machinery that sets the passive prior is getting better at it.

*The advice pool is growing faster than any attention category ever measured.* Time in generative-AI apps went from 17.2 billion hours in H1 2025 to 36 billion in H1 2026, after roughly 10x growth from 2023 to 2025. Three assistants hold ~90% of that time. The active rule is being intercepted by a very small number of priors.

*The precision-supply pool is tiny relative to what it feeds and is repricing fastest.* The human-judgment vendors supplying frontier labs were a $5B labeling market in 2025; four of them crossed $1B each within two years. The scarce input to the fastest-growing product category is human precision.

---

## 4. Demand signals: what has already moved

### 4.1 Advice-first adoption is near-universal and self-reported reliance is high

ChatGPT reached 900 million weekly users in February 2026, with 50 million consumer subscribers and 9 million business seats, and reportedly 1.2 billion weekly users by September ([eWeek](https://www.eweek.com/news/chatgpt-hits-900m-weekly-users/); [Colorlib compilation](https://colorlib.com/wp/?p=348503)). In the workplace, 87% of digital workers use AI and 77% juggle multiple tools weekly ([Work AI Index 2026](https://glean.com/work-ai-institute/reports/work-ai-index-report)); a separate US survey of 5,875 workers found 41% using AI for work and 44% of those describing their own output as "AI slop" ([SHRM 2026](https://www.shrm.org/mena/topics-tools/research/navigating-ai-in-the-workplace/full-report)). Half of workers admit over-reliance, 62% among Gen Z ([GoTo / Workplace Intelligence via Fortune](https://finance.yahoo.com/sectors/technology/articles/gen-z-over-relying-ai-120000686.html)). Workers spend an average of 6.4 hours a week supervising AI output, and 28% now blame their own mistakes on the tool ([Work AI Index](https://glean.com/work-ai-institute/reports/work-ai-index)). Nearly half of enterprise copilot conversations support cognitive work: analysis, evaluation, problem-solving ([Microsoft Work Trend Index 2026](https://microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization)).

**Reading:** the tool has moved into exactly the tasks where the active budget mattered most, and the self-reports describe the predicted failure: output up, confidence in it down, reliance acknowledged.

### 4.2 The theory now says when advice harms, and it is not when it is wrong

With uniformly posterior-separable attention costs, advice that arrives before self-acquisition weakly improves final decision quality at every prior if and only if the continuation value function is convex. With three or more states that condition fails: in a worked example gross decision value falls about 17.6% while net value (counting saved attention) rises; with four or more labels, attention dilution appears; along a path of increasingly informative advice, decision quality can fall before it rises; and cheaper interpretation of advice can lower quality because it suppresses follow-up acquisition more effectively ([arXiv 2609.35137](https://arxiv.org/pdf/2609.35137)). Independent field evidence matches: on a task just outside a model's competence, consultants with AI were 19 percentage points less likely to reach the right answer even as their outputs became more persuasive ([Dell'Acqua et al. 2025, Organization Science](https://pubsonline.informs.org/doi/full/10.1287/orsc.2025.21838?af=R)).

**Reading:** the market has been measuring net utility (time saved) and missing gross utility (decision quality). Products that report the first and hide the second are mispriced.

### 4.3 Human judgment is the input AI cannot generate for itself

Surge AI reached about $1.2B in revenue in 2024 while bootstrapped, more than Scale AI's $870M; Scale lost major customers after Meta's $14.3B investment; Handshake and Mercor each crossed $1B annualized in 2026 by supplying vetted experts to labs ([Reuters via AOL](https://www.aol.com/news/exclusive-scale-ais-bigger-rival-152327362.html); [Sacra](https://sacra.com/research/scale-ai); [The Information via SaveDelete](https://savedelete.com/article/ai-data-labeling-startups-handshake-and-mercor-both-hit-1-billion-in-annualized-revenue/)). Analysts describe the shift as toward premium human-feedback infrastructure rather than commodity labeling, with winners defined by the ability to recruit scarce experts and measure rater quality in real time ([Sacra](https://sacra.com/chat/h/6674b792-8b2b-4456-a30c-f38b3f5eda91/)).

The newest measurement result sharpens the stakes: human pairwise comparisons are attention-limited measurements. A hard comparison can mean the options are close in value or that the difference is hard to notice; passive comparison data cannot separate reward from attention; standard reward models can recover misleading rankings; the predicted cyclic signature appears in Chatbot Arena votes; and response times and gaze carry information the labels do not ([Xing 2026, "Attention Limited Reward Learning"](https://arxiv.org/abs/2607.04590)).

**Reading:** the price of a label is becoming the price of attended information in it. Vendors that instrument attention (time, gaze, follow-up) will command a premium; vendors that sell volume will be commoditized.

### 4.4 Regulation has moved from content to the allocation rule

Australia's under-16 ban, in force since 10 December 2025, led platforms to remove about 4.7 million accounts in the first month and Meta alone to remove 756,000 by June 2026 ([AP via PBS](https://www.pbs.org/newshour/world/social-media-platforms-removed-4-7-million-accounts-after-australia-banned-them-for-children-younger-than-16); [Meta](https://about.fb.com/news/2026/08/metas-compliance-with-australias-social-media-ban/)). The regulator's own study then found more than eight in ten under-16s still using social media at pre-ban frequency ([Al Jazeera](https://www.aljazeera.com/economy/2026/8/6/australias-under-16-social-media-ban-failing-study-shows-what-it-means)). Access bans remove accounts; they do not change the allocation rule.

The EU's Digital Fairness Act, proposed 11 November 2026, takes the other route: a general prohibition on manipulative interfaces plus a blacklist of ten dark patterns the Commission can extend, specific requirements on addictive features and monetisation, a right for users to switch off streaks and autoplay, and fines up to 6% of global turnover ([Osborne Clarke](https://www.osborneclarke.com/insights/proposed-eu-digital-fairness-act-targets-addictive-design-dark-patterns-and-unfair); [Tech Policy Press](https://techpolicy.press/assessing-the-eu-digital-fairness-act-and-its-promise-of-consumer-protection); [The Next Web](https://thenextweb.com/news/eu-digital-fairness-act-loot-boxes-dark-patterns)). In the consultation, around 70% of respondents supported binding rules on addictive design ([PPC Land](https://ppc.land/eus-digital-fairness-act-would-let-brussels-fine-firms-up-to-6-of-turnover/)).

**Reading:** the first regulation aimed at *how* exposure is engineered, rather than *who* may be exposed, creates a compliance market and a design-differentiation market at once.

### 4.5 Exposure design changes time, not beliefs, in the short run

The largest feed experiment to date assigned consenting Facebook and Instagram users to chronological feeds during the 2020 US election. Time on platform fell substantially (the algorithmic group spent 73% more time than the average user, the chronological group only 37% more), exposure to political and untrustworthy content rose, uncivil content fell on Facebook, and three months of altered feeds did not measurably change political attitudes ([Guess et al. 2023, Science](https://iddp.gwu.edu/node/4671); [UT Austin summary](https://moody.utexas.edu/node/6273); [Stanford GSB](https://www.gsb.stanford.edu/insights/surprising-discovery-about-facebooks-role-driving-polarization)).

**Reading:** changing the ranking rule reallocates the passive budget (time, engagement, what is seen) immediately; it does not reallocate beliefs in a quarter. Markets that promise the second from the first will disappoint; markets that sell the first honestly, time and exposure control, have a measured effect to point to.

---

## 5. Three forces

### Force 1 — Prior capture at scale

Feeds, recommenders and now assistants set the exposure prior for billions of people, and the passive rule turns that prior into the allocation of precision. People become fine discriminators of what they are shown and coarse judges of what they are not. The advertising market is the monetization of this rule, and it is 72% algorithmic. Assistants extend it to the content of decisions themselves: three apps hold 90% of AI-assistant time, so a very small number of priors now shape a very large number of judgments.

### Force 2 — Advice-first shutdown

When a fluent answer arrives before the user's own estimate, the active budget is re-optimized against a sharpened prior. In the cases that matter (three or more plausible states, several labels), that re-optimization can stop valuable attention or spread it to low-stakes distinctions, lowering decision quality while raising measured efficiency. Cheaper interpretation makes this worse. The product design variable is sequence: whether the user is asked to commit an estimate before the model answers.

### Force 3 — Precision scarcity

As the floor of output quality rises, the value of being able to tell good from merely plausible rises with it. That capacity is Fisher information on the dimension in question, and it is built by unaided practice, not by consuming the tool. It is now the limiting input for AI training (expert judgment), for hiring (attended evaluation), and for the workplace (the 6.4 hours a week of supervision that workers describe). Precision is the asset the other two forces deplete.

---

## 6. Where value migrates

### 6.1 Attention-protective design and compliance

The Digital Fairness Act creates a near-term compliance market across every consumer-facing interface in the EU and a differentiation opportunity for products that make default-off engagement loops a feature. The detox and focus segments (roughly $1B and $4B respectively) are small but will be pulled upward as "switch off streaks and autoplay" becomes a legal right rather than a niche preference. Employer benefits and school contracts are emerging channels ([Fact.MR](https://www.factmr.com/report/digital-detox-and-attention-wellness-services-market)).

*Who captures it:* platforms that ship compliant defaults first; focus and wellbeing products that integrate with OS-level controls; compliance and design-audit services. *Who loses:* engagement-maximizing design patterns now on a blacklist that can be extended without reopening the law.

### 6.2 Acquisition-first decision tooling

The theory says the order of advice and attention decides whether advice helps. Products that require a committed estimate, a draft or a decision before revealing the model's answer, then show the gap, preserve the user's acquisition and turn the model into a check rather than a replacement. This is a design layer across copilots, decision-intelligence platforms and education tools, and it is where decision-support vendors can escape the advice-first failure mode their own category is exposed to.

*Who captures it:* enterprise copilots and decision platforms that add sequencing, confidence capture and follow-up-acquisition metrics; education and training products built on attempt-then-consult. *Who loses:* interfaces whose only metric is time saved.

### 6.3 Premium, attention-measured human judgment

The frontier-lab demand that built four $1B vendors is moving toward expert judgment with measured attention. Instrumenting response time, gaze and consistency, and pricing labels by attended information rather than count, is the next margin. The same instruments transfer to hiring and assessment.

*Who captures it:* vendors who recruit scarce experts and measure rater attention in real time; platforms that can certify attended labels. *Who loses:* commodity annotation, already shedding generalist workforces.

### 6.4 Precision-building services

Tool-off practice, deliberate training, coaching and apprenticeship build the Fisher information that advice erodes. Demand is coming from employers facing supervision costs and slop, from workers who report over-reliance, and from institutions re-anchoring assessment. The market is fragmented (tutoring, coaching, corporate learning) and will consolidate around providers who can demonstrate tool-off gains.

### 6.5 Evaluator-attention products

Attention from evaluators is budgeted and follows priors; in selective markets, applicants with low prior standing receive less attention ([Bartoš et al. 2016, AER](https://www.iza.org/publications/dp8058)). Assessment products that measure attended information per judgment, use work samples over résumés, and structure when attributes are revealed can both improve hiring and reduce bias. The pre-employment and assessment-services markets ($1.3–2.8B and $10.6–16.9B) are the entry points.

### 6.6 Exposure-design products

Chronological, diversified or user-tuned feeds reliably change time and exposure. Subscription social products, feed-choice mandates and "set your own prior" controls are a small but policy-favored segment. The honest value proposition is control of the passive budget, not change of belief.

---

## 7. Winners and losers

| Position | Why | Signals |
|---|---|---|
| **Gains share** | | |
| Attention-protective defaults and compliance | Design-level regulation with 6%-of-turnover fines; public support ~70% | DFA proposal; Australia's enforcement gap shifting focus to design |
| Acquisition-first copilots and decision tools | Only design that preserves gross decision quality under advice | Shutdown/dilution results; −19 pts outside frontier |
| Attention-measured human judgment | Labels repriced by attended information | Four $1B vendors; cyclic signature in Arena data |
| Precision-building services | Rebuilds the asset advice depletes | 50% self-reported over-reliance; 6.4 h/wk supervision |
| Evaluator-attention assessment | Measures the thing hiring actually runs on | GPA screening collapse; work-sample shift |
| OS-level attention controls | Where the right to switch off will be exercised | Platform compliance timelines |
| **Loses share** | | |
| Engagement-loop design | Blacklisted, extendable list | DFA Annex I; streak/autoplay opt-out |
| Advice-first interfaces measured on time saved | Hides gross-quality loss | Slop self-reports; blame shifting |
| Commodity labeling | Volume without attention is substitutable | Layoffs of generalist annotators; customer flight |
| Access bans as the sole policy tool | Removes accounts, not behavior | 80%+ of banned cohort still active |
| Attention-blind reward modeling | Recovers misleading rankings | Attention-limited reward learning |

---

## 8. Scenarios to 2030

**A. Captured (continuation).** Assistant concentration deepens; advice-first remains the default interface; design regulation stalls outside the EU; precision erodes in the workforce while supervision hours rise; the human-judgment pool keeps growing because labs must buy from a shrinking base of people who still have it. Largest losers: mid-skill knowledge work, enterprises that bought time saved and received slop.

**B. Rebalanced (base case).** The DFA passes in recognizable form and is copied in part elsewhere; OS vendors ship attention controls; acquisition-first design becomes a procurement requirement in regulated sectors and education; attention-measured labeling becomes standard at frontier labs; assessment shifts to work samples. Advice remains universal but sequenced. Precision-building services consolidate. Exposure capture grows more slowly and more consensually.

**C. Fragmented.** Jurisdictions diverge: design regulation in Europe, access bans in some countries, nothing elsewhere; assistants bifurcate into compliant and non-compliant tiers; the precision gap between populations with sequenced tools and those with raw advice widens; labs pay escalating premiums for judgment from a narrowing expert pool.

The variable that separates B from A is whether buyers (enterprises, schools, regulators) measure gross decision quality, not just time saved.

---

## 9. Implications by player

**Platforms.** Treat the right to switch off engagement loops as a product line, not a compliance cost. The feed experiment shows exposure design moves time immediately; sell the control honestly. Build the audit trail the DFA will demand before it is demanded.

**AI labs and assistant vendors.** Add sequencing: capture the user's estimate before answering on multi-state questions, and report follow-up acquisition as a product metric. Reprice human feedback by attended information; instrument raters. The lab that proves its assistant raises gross decision quality, not only speed, wins the regulated sectors.

**Enterprises.** Stop measuring AI on hours saved alone. Add tool-off audits of decision quality, track supervision time as a cost, and require attempt-before-consult workflows where errors are expensive. Fund precision-building for the roles where the jagged frontier bites.

**Human-data vendors.** The moat is attention measurement and expert recruitment, not throughput. Build response-time, gaze and consistency instrumentation into the labeling product; sell certified attended labels.

**Assessment and hiring providers.** Replace proxies with attended measurement: work samples, structured early reveal of the differentiating attribute, evaluator-load controls. The products that reduce attention discrimination also raise predictive validity.

**Investors.** Underwrite on the two budgets. Exposure-capture businesses face design regulation; advice-first businesses face a gross-quality reckoning; precision-supply, precision-building and precision-measurement businesses face rising demand with no synthetic substitute. Prefer the latter three.

**Regulators.** Design-level rules outperform access bans; Australia is the natural experiment. Require disclosure of default engagement features, mandate switch-off rights, and consider gross-decision-quality reporting for AI tools used in regulated decisions.

**Individuals.** Choose exposure deliberately, because it sets what you can judge. Form your own estimate before asking the model. Keep practicing, unaided, the two or three things your outcomes actually depend on.

---

## 10. Risks and uncertainties

- **Market sizes diverge by 2× across sources** for advertising, decision intelligence and assessment; direction and relative scale are robust, absolute figures are not.
- **The advice-shutdown results are theoretical with worked examples.** They are consistent with field evidence on AI degrading judgment outside its competence, but population-scale measurement of gross decision quality under advice-first tools does not yet exist.
- **Attention instrumentation is early.** Response-time and gaze measures are proven in experiments, not yet in production labeling or hiring at scale.
- **Design regulation may be diluted.** The DFA is a proposal; the extendable blacklist and 6% fines are the parts most likely to be contested.
- **Access bans may still matter long-run.** Australia's three-month usage data does not settle multi-year effects on account formation.
- **Workplace surveys are self-report.** Over-reliance and slop figures describe perception; the mapping to measured decision quality is interpretive.

---

## 11. Conclusion

The digital economy has spent two decades buying one thing without naming it: the allocation of human precision. Advertising bought exposure, exposure set the prior, and the prior silently decided what billions of people could discriminate finely and what they could not. That market is now over a trillion dollars and more algorithmic every year.

A second layer has arrived in front of the decision itself. Roughly a billion people a week receive a fluent answer before they have formed their own, and the theory of attention says what follows: in the cases that matter, the answer suppresses the attention that would have produced a better decision, measured efficiency rises, and the loss shows up later as supervision hours, as output its own authors distrust, and as a workforce that knows it is over-relying and keeps doing it.

The same dynamics make human precision the scarcest input in the system that is depleting it. Frontier labs built four billion-dollar vendors in two years buying expert judgment, and the newest measurement theory says the value of that judgment is not in the label but in the attention behind it. Regulators have noticed the structure: the first design-level rules target the loops that capture the passive budget, after an access ban that removed millions of accounts and changed nothing.

Value is moving, as it always does, to the binding constraint. For the next decade the constraint is not information, not compute, not even attention in general. It is Fisher information on the few dimensions that move outcomes: who can allocate it on purpose, protect it from capture, measure it in others, and sell it to the machines that cannot make it themselves. That is the precision economy, and it is already being priced.

---

## 12. Sources

**Attention and exposure markets**
- WARC Media, Global Ad Spend Forecast Q3 2026. https://ppc.land/warc-forecasts-social-media-ad-spend-gains-21-3-to-394-6bn-in-2026/
- dentsu, Global Ad Spend Forecasts, May 2026 and December 2025. https://www.dentsu.com/news-releases/ad-spend-growth-is-projected-to-slow-to-5-percent-in-2026-still-outpacing-economic-growth · https://www.marketing-interactive.com/global-ad-spend-set-to-surpass-usd-1-trillion-in-2026-apac-leads-growth
- DataReportal Digital 2026 via Al Jazeera. https://www.aljazeera.com/news/2026/6/30/social-media-calculator-how-much-of-your-life-is-spent-on-social-media
- Statista, daily time on social media. https://www.statista.com/statistics/433871/daily-social-media-usage-worldwide/
- Sensor Tower, State of Mobile 2026; State of AI 2026. https://sensortower.com/blog/state-of-mobile-2026 · https://sensortower.com/press/sensor-tower-state-of-ai-2026-report-global-time-spent-on-generative-ai-apps-projected-to-more-than-double-year-over-year
- TechCrunch, ChatGPT market share. https://techcrunch.com/2026/06/16/chatgpts-market-share-slips-below-50-for-first-time/
- eWeek, ChatGPT 900M weekly users. https://www.eweek.com/news/chatgpt-hits-900m-weekly-users/

**Human judgment supply**
- Reuters via AOL, Surge AI revenue. https://www.aol.com/news/exclusive-scale-ais-bigger-rival-152327362.html
- Sacra, Scale AI; Surge AI. https://sacra.com/research/scale-ai · https://sacra.com/research/surge-ai
- The Information via SaveDelete, Handshake and Mercor. https://savedelete.com/article/ai-data-labeling-startups-handshake-and-mercor-both-hit-1-billion-in-annualized-revenue/
- RLHF platform market forecast. https://lemon.io/blog/rlhf-platforms/
- Grand View Research, data collection and labeling market, via Pin. https://www.pin.com/blog/human-data-labeling-providers/

**Decision support, protection, assessment**
- Global Market Insights, Decision Intelligence Market 2026–2035. https://www.gminsights.com/industry-analysis/decision-intelligence-market
- Mordor Intelligence, Decision Intelligence Software. https://www.giiresearch.com/report/moi2118859-decision-intelligence-software-market-share.html
- Roots Analysis, Digital Detox Apps. https://www.rootsanalysis.com/digital-detox-apps-market
- Marketintelo, Focus Management App Market. https://marketintelo.com/report/focus-management-app-market
- Fact.MR, Digital Detox & Attention Wellness Services. https://www.factmr.com/report/digital-detox-and-attention-wellness-services-market
- Insight Partners, Pre-Employment Assessment Tools. https://www.theinsightpartners.com/reports/pre-employment-assessment-tools-market
- Research and Markets, Assessment Services 2026. https://www.researchandmarkets.com/reports/5994758/assessment-services-market-insights-analysis

**Workplace reliance**
- Work AI Institute, Work AI Index 2026. https://glean.com/work-ai-institute/reports/work-ai-index-report
- SHRM, Navigating AI in the Workplace 2026. https://www.shrm.org/mena/topics-tools/research/navigating-ai-in-the-workplace/full-report
- GoTo / Workplace Intelligence via Fortune. https://finance.yahoo.com/sectors/technology/articles/gen-z-over-relying-ai-120000686.html
- Microsoft, 2026 Work Trend Index. https://microsoft.com/en-us/worklab/work-trend-index/agents-human-agency-and-the-opportunity-for-every-organization

**Regulation and feeds**
- AP via PBS, Australia account removals. https://www.pbs.org/newshour/world/social-media-platforms-removed-4-7-million-accounts-after-australia-banned-them-for-children-younger-than-16
- Meta, compliance with Australia's ban. https://about.fb.com/news/2026/08/metas-compliance-with-australias-social-media-ban/
- Al Jazeera, eSafety usage study. https://www.aljazeera.com/economy/2026/8/6/australias-under-16-social-media-ban-failing-study-shows-what-it-means
- Osborne Clarke; Tech Policy Press; The Next Web; PPC Land on the Digital Fairness Act. https://www.osborneclarke.com/insights/proposed-eu-digital-fairness-act-targets-addictive-design-dark-patterns-and-unfair · https://techpolicy.press/assessing-the-eu-digital-fairness-act-and-its-promise-of-consumer-protection · https://thenextweb.com/news/eu-digital-fairness-act-loot-boxes-dark-patterns · https://ppc.land/eus-digital-fairness-act-would-let-brussels-fine-firms-up-to-6-of-turnover/
- Guess AM et al. (2023). How do social media feed algorithms affect attitudes and behavior in an election campaign? *Science*. https://iddp.gwu.edu/node/4671

**Theory**
- Maćkowiak B, Matějka F, Wiederholt M (2023). Rational inattention: a review. *JEL*. https://www.aeaweb.org/doi/10.1257/jel.20211524
- Matějka F, McKay A (2015). *AER*. https://home.cerge-ei.cz/matejka/logit_FM_AM.pdf
- Caplin A, Dean M, Leahy J (2019). https://www.columbia.edu/~md3405/Working_Paper_18.pdf
- Hébert B, Woodford M (2021). Neighborhood-based information costs. *AER*. https://www.aeaweb.org/doi/10.1257/aer.20200154
- Pomatto L, Strack P, Tamuz O (2023). The cost of information. *AER*. https://arxiv.org/abs/1812.04211v4
- Bartoš V, Bauer M, Chytilová J, Matějka F (2016). Attention discrimination. *AER*. https://www.iza.org/publications/dp8058
- Wei X-X, Stocker AA (2017). Lawful relation between perceptual bias and discriminability. *PNAS*. https://pmc.ncbi.nlm.nih.gov/articles/PMC5617240
- Polanía R, Woodford M, Ruff CC (2019). Efficient coding of subjective value. *Nature Neuroscience*. https://www.nature.com/articles/s41593-018-0292-0
- Frydman C, Jin LJ (2022). Efficient coding and risky choice. *QJE*. https://blogs.cornell.edu/lawrencejin/files/2023/01/ecrc_fj_qje_final_version.pdf
- Does AI help or harm? Endogenous information acquisition with AI advice (2026). arXiv:2609.35137. https://arxiv.org/pdf/2609.35137
- Xing W (2026). Attention limited reward learning. arXiv:2607.04590. https://arxiv.org/abs/2607.04590
- Dell'Acqua F et al. (2025). Navigating the jagged technological frontier. *Organization Science*. https://pubsonline.informs.org/doi/full/10.1287/orsc.2025.21838?af=R
