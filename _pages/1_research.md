---
layout: page
permalink: /research/
title: research
---

My research statement is available [here](/assets/pdf/Higgins_Professional_Statement.pdf).

### publications

[FinTech Lending to Borrowers with No Credit History](https://www.sciencedirect.com/science/article/pii/S0304405X26001844) 
(with 
[Laura Chioda](https://lchioda.github.io/), 
[Paul Gertler](https://www.paulgertler.com/),
and 
[Paolina Medina](https://sites.google.com/site/paolinamedinapalma/)).
_Journal of Financial Economics_ 187, 104413, 2027.
- <details><summary>Abstract</summary><p>Despite the promise of FinTech lending to expand credit access to populations without a formal credit history, FinTech lenders primarily lend to applicants with a formal credit history and rely on conventional credit bureau scores as an input to their algorithms. Using data from a large FinTech lender in Mexico, we show that alternative data from digital transactions through a delivery app are effective at predicting creditworthiness for borrowers with no credit history. Using account-by-month level data on revenues and costs, a machine learning model predicting profits generates similar profits as a model predicting default.</p></details>
- <details><summary>Details and key findings</summary>
  <p><strong>Citation:</strong> Laura Chioda, Paul Gertler, Sean Higgins, and Paolina C. Medina. "FinTech Lending to Borrowers with No Credit History." <em>Journal of Financial Economics</em> 187 (January 2027): 104413.</p>
  <p><strong>DOI:</strong> <a href="https://doi.org/10.1016/j.jfineco.2026.104413">10.1016/j.jfineco.2026.104413</a></p>
  <p><strong>Status:</strong> The paper is published in the <em>Journal of Financial Economics</em>, volume 187 (January 2027), article 104413. This version supersedes NBER Working Paper 33208 and earlier drafts.</p>
  <p><strong>Setting:</strong> Mexico. The lender is RappiCard Mexico, a FinTech credit card issuer that started as a joint venture between the bank Banorte and the delivery platform Rappi. The cards were originated between January 2021 and May 2024 to applicants who had no prior credit card and who had no formal credit history (or too limited of a credit history for the credit bureau to generate a credit score).</p>
  <p><strong>Data and method:</strong> The analysis sample has 146,036 borrowers whom the lender approved using parsimonious rules. For features, the authors observe transaction-level data from the delivery app, digital footprints and applicant characteristics, and a couple of other data sources that turn out to not matter. For the model's outcomes, the authors observe delinquency and default, as well as each component of the lender's revenues and costs by account and month. They train XGBoost models to predict default (more than 60 days overdue during the first 12 months) or account-level profits, using approval thresholds that maximize the lender's profits in the training sample.</p>
  <p><strong>Key findings:</strong> The default model achieves an out-of-sample AUC of 0.791 for borrowers with no credit score. The delivery-app transactions data are the most important data source: a model without them generates 31.4% as much profit as the full model, has an AUC of 0.654, and approves 49.5% of applicants, compared with 69.4% approved by the full model. A model trained to predict profits generates total profits similar to those of the default model (the 95% confidence interval for the ratio of default-model profits to profits-model profits is [0.900, 1.016]), and it approves fewer applicants (61.0% compared with 69.4%).</p> 
  <p><strong>Limitations:</strong> The models are trained and evaluated on applicants whom the lender approved, and the authors do not attempt to predict what interest rate the lender should charge.</p>
  <p><strong>What this paper does that related papers do not:</strong> Most studies of alternative data in FinTech lending use samples in which all or a majority of applicants have a credit score, whereas all applicants in this sample lack a formal credit score. Other studies of alternative data predict default and lack borrower-level profit data. This paper has data on each component of the lender's revenues and costs for each account, so the authors can compare models that predict default with models that predict profits, set each model's approval threshold at the level that maximizes the lender's profits, and evaluate every model by the total profits it generates for the lender.</p></details>
- [Ungated PDF](/assets/pdf/ChiodaGertlerHigginsMedina_FinTechLendingToBorrowersWithNoCreditHistory.pdf) – [Online Appendix](https://ars.els-cdn.com/content/image/1-s2.0-S0304405X26001844-mmc1.pdf) – [full text (.md)](/assets/md/ChiodaGertlerHigginsMedina_FinTechLendingToBorrowersWithNoCreditHistory.md) – [replication package](https://data.mendeley.com/datasets/yjvpj8z67v/2)
- Media coverage: 
[Kellogg Insight](https://insight.kellogg.northwestern.edu/article/building-credit-at-your-doorstep); 
[Yahoo Finance](https://finance.yahoo.com/small-business/articles/building-credit-doorstep-171200910.html); 
[MIT Technology Review](https://www.technologyreview.com/s/614721/theres-an-easy-way-to-make-lending-fairer-for-women-trouble-is-its-illegal/); 
[Financial Alliance for Women](https://financialallianceforwomen.org/news-events/gender-differentiated-credit-scoring-a-potential-game-changer-for-women/);
[Center for Effective Global Action](https://medium.com/center-for-effective-global-action/algorithms-and-impact-early-cega-evidence-on-digital-credit-featured-at-the-assa-ef2d13c89d4d)

[Financial Technology Adoption: Network Externalities of Cashless Payments in Mexico](https://www.aeaweb.org/articles?id=10.1257/aer.20201952). 
_American Economic Review_ 114(11), 3469–3512, 2024. 
- <details><summary>Abstract</summary><p>Do coordination failures constrain financial technology adoption? Exploiting the Mexican government's rollout of 1 million debit cards to poor households from 2009--2012, I examine responses on both sides of the market, and find important spillovers and distributional impacts. On the supply side, small retail firms adopted point-of-sale terminals to accept card payments. On the demand side, this led to a 21% increase in other consumers' card adoption. The supply-side technology adoption response had positive effects on both richer consumers and small retail firms: richer consumers shifted 13% of their supermarket consumption to small retailers, whose sales and profits increased.</p></details>
- [Ungated PDF](/assets/pdf/Higgins_2024_AER_Financial_technology_adoption_Network_externalities_of_cashless_payments_in_Mexico.pdf) – [Online Appendix](https://assets.aeaweb.org/asset-server/files/21624.pdf) – [presentation slides](https://assets.aeaweb.org/asset-server/files/21625.pdf) – [replication package](https://www.openicpsr.org/openicpsr/project/202904/version/V1/view)
- Summary: [VoxDev](https://voxdev.org/topic/technology-innovation/wide-ranging-benefits-fostering-financial-inclusion-mexico); [IPA](https://poverty-action.org/assessing-adoption-point-sale-technology-corner-stores-mexico); [World Bank Development Impact Blog](https://blogs.worldbank.org/impactevaluations/fintech-adoption-and-its-spillovers-guest-post-sean-higgins)
- Video: [SFS Cavalcade](https://iu.mediaspace.kaltura.com/media/1_qmermprc) (25 minute presentation, plus discussion and Q&A)
- Media coverage: [Kellogg Insight](https://insight.kellogg.northwestern.edu/article/debit-cards-helping-low-income-households-save)
- Best Paper in Corporate Finance, SFS Cavalcade North America 
- PBCSF Award for the Best Paper in FinTech, WFA 
- Best Paper Award, GSU-RFS FinTech Conference 

[How Debit Cards Enable the Poor to Save More](https://onlinelibrary.wiley.com/doi/10.1111/jofi.13021) (with [Pierre Bachas](https://pierrebachas.weebly.com/), [Paul Gertler](https://www.paulgertler.com/), and [Enrique Seira](https://www.enriqueseira.com/)). 
_Journal of Finance_ 76(4), 1913-1957, 2021. 
- <details><summary>Abstract</summary><p>We study an at-scale natural experiment in which debit cards were given to cash transfer recipients who already had a bank account. Using administrative account data and household surveys, we find that beneficiaries accumulated a savings stock equal to 2% of annual income after two years with the card. The increase in formal savings represents an increase in overall savings, financed by a reduction in current consumption. There are two mechanisms. First, debit cards reduce transaction costs of accessing money. Second, they reduce monitoring costs, which led beneficiaries to check their account balances frequently and build trust in the bank.</p></details>
- [Ungated PDF](https://onlinelibrary.wiley.com/doi/pdf/10.1111/jofi.13021) – [Online Appendix](https://onlinelibrary.wiley.com/action/downloadSupplement?doi=10.1111%2Fjofi.13021&file=jofi13021-sup-0001-InternetAppendix.pdf) – [replication package](https://github.com/skhiggins/BachasGertlerHigginsSeira_JF_replication)
- Summary: [VoxDev](https://voxdev.org/topic/finance/digital-financial-services-go-long-way-evidence-mexico)
- Media coverage: [Kellogg Insight](https://insight.kellogg.northwestern.edu/article/debit-cards-helping-low-income-households-save?utm_content=bufferc5946&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer); 
[Market Watch](https://www.marketwatch.com/story/the-unlikely-tool-that-helps-the-poor-save-2017-03-21)

[Digital Financial Services Go a Long Way: Transaction Costs and Financial Inclusion](https://www.aeaweb.org/articles?id=10.1257/pandp.20181013) (with [Pierre Bachas](https://pierrebachas.weebly.com/), [Paul Gertler](https://www.paulgertler.com/), and [Enrique Seira](https://www.enriqueseira.com/)). _American Economic Association Papers & Proceedings_ 108, 444-448, 2018.
- <details><summary>Abstract</summary><p>Debit cards reduce the travel distance to access bank accounts and can increase financial inclusion. We show that in Mexico, cash transfer beneficiaries who already received their transfers in bank accounts and subsequently received debit cards reduce their median distance to access the account from 4.8 to 1.3 kilometers. They also report being less likely to forgo important activities (childcare, work) to withdraw their transfers. Using account level data, we find a strong correlation between the reduction in travel distance and financial activity: beneficiaries facing the largest reductions in distance increase both their number of withdrawals and their savings balances.</p></details>
- [Ungated PDF](/assets/pdf/BachasGertlerHigginsSeira_DigitalFinancialServices.pdf) – [replication package](https://www.openicpsr.org/openicpsr/project/114434/version/V1/view)
- Summaries of AEA session I organized: [CEGA](
https://medium.com/center-for-effective-global-action/commitment-is-hard-59e6a69481c);
[NYU Wagner Financial Access Initiative](
https://www.financialaccess.org/faiv/2018/1/26/cega-special-edition-a-bit-more-from-aea
)
	
[Can a Poverty-Reducing and Progressive Tax and Transfer System Hurt the Poor?](https://www.sciencedirect.com/science/article/pii/S0304387816300220)
(with [Nora Lustig](https://www.noralustig.org/)). 
_Journal of Development Economics_ 122, 63-75, 2016.	
- <details><summary>Abstract</summary><p>To analyze anti-poverty policies in tandem with the taxes used to pay for them, comparisons of poverty before and after taxes and transfers are often used. We show that these comparisons, as well as measures of horizontal equity and progressivity, can fail to capture an important aspect: that a substantial proportion of the poor are made poorer (or non-poor made poor) by the tax and transfer system. We illustrate with data from seventeen developing countries: in fifteen, the fiscal system is poverty-reducing and progressive, but in ten of these at least one-quarter of the poor pay more in taxes than they receive in transfers. We call this fiscal impoverishment, and axiomatically derive a measure of its extent. An analogous measure of fiscal gains of the poor is also derived, and we show that changes in the poverty gap can be decomposed into our axiomatic measures of fiscal impoverishment and gains.</p></details> 
- [Ungated PDF](/assets/pdf/HigginsLustig_JDE.pdf) – [replication package](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/2EIXNO)
- Media coverage: [Washington Post](https://www.washingtonpost.com/blogs/wonkblog/wp/2013/09/19/the-worlds-leading-development-economists-cant-agree-on-how-to-tackle-inequality/)

<!---
[Comparing the Incidence of Taxes and Social Spending in Brazil and the United States](https://onlinelibrary.wiley.com/doi/10.1111/roiw.12201/abstract) 
(with [Nora Lustig](https://www.noralustig.org/), 
[Whitney Ruble](https://sites.google.com/site/whitneyrublebross/home), and 
[Timothy M. Smeeding](https://www.lafollette.wisc.edu/faculty-staff/faculty/timothy-smeeding)). 
_Review of Income and Wealth_ 62, S22-46, 2016.

[The Effects of Brazil's Taxation and Social Spending on the Distribution of Household Income](https://pfr.sagepub.com/content/42/3/346) 
(with [Claudiney Pereira](https://apps.wpcarey.asu.edu/directory/people/profile.cfm?person=2254613)). 
_Public Finance Review_ 42, 346-67, 2014.
- Media coverage: 
	[Bloomberg Businessweek](https://www.bloomberg.com/news/articles/2014-12-15/why-raising-taxes-on-the-rich-wont-fix-global-inequality); 
	[Folha de São Paulo](https://www1.folha.uol.com.br/fsp/opiniao/155081-injustica-tributaria.shtml); 
	[Le Monde](https://www.lemonde.fr/economie/article/2013/04/02/comment-la-fiscalite-et-les-depenses-sociales-reduisent-les-inegalites_3151930_3234.html)
--->

### working papers

[Using Lotteries to Attract Deposits](/assets/pdf/SavingsLotteries.pdf) (with [Paul Gertler](https://www.paulgertler.com/), Aisling Scott, and [Enrique Seira](https://www.enriqueseira.com/)). [NBER Working Paper 31529](https://www.nber.org/papers/w31529). Revise and resubmit, _Journal of Finance_.
- <details><summary>Abstract</summary><p>Despite the importance of deposit financing for lending, banks in developing countries struggle to attract deposits. In a randomized experiment across 110 bank branches throughout Mexico, a lottery incentive based on net monthly deposits caused a 36% increase in the number of accounts opened and a 21% increase in the number of deposits during the lottery months. Nearly all new accounts (96%) were opened by households previously unbanked at any bank. The temporary two-month incentive had a persistent 2-3 year impact on the flow of deposits and stock of savings, and increased the present value of branch profits by 6%.</p></details>
- Summary: [VoxDev](https://voxdev.org/topic/finance/using-lotteries-attract-deposits-evidence-mexican-banks); [VoxEU](https://cepr.org/voxeu/columns/using-lotteries-attract-deposits-evidence-mexican-banks) <!--- [J-PAL](https://www.povertyactionlab.org/evaluation/impact-lottery-ticket-incentives-saving-mexico) --->
- Media Coverage: [Kellogg Insight](https://insight.kellogg.northwestern.edu/article/when-your-savings-account-is-also-a-lottery-ticket)
<!--- - Video: [IPA](https://www.youtube.com/watch?v=RiwTjomOdVA&feature=youtu.be&t=1952) (25 minute presentation, plus discussion and Q&A)
--->
- [RCT registration](https://www.socialscienceregistry.org/trials/11852)

[Do Behavioral Frictions Prevent Firms from Adopting Profitable Opportunities?](/assets/pdf/BehavioralFirmsProfitableOpportunities.pdf)
(with [Paul Gertler](https://www.paulgertler.com/), [Ulrike Malmendier](https://eml.berkeley.edu/~ulrike/), and [Waldo Ojeda](https://waldotekampa.me/)). 
[NBER Working Paper 33387](https://www.nber.org/papers/w33387). Revise and resubmit, _Econometrica_.
- <details><summary>Abstract</summary><p>Firms frequently fail to adopt profitable business opportunities even when they do not face informational or liquidity constraints. We explore three behavioral frictions that explain inertia among individuals---present bias, limited memory, and distrust---in a managerial setting. In partnership with a FinTech payments company in Mexico, we randomly offer 33,978 firms the opportunity to pay a lower merchant fee. We vary whether the offer has a deadline, reminder, pre-announced reminder, and the size of the fee reduction. Reminders increase take-up by 15%, suggesting a role of memory. Announced reminders increase take-up by an additional 7%. Survey data reveal the likely mechanism: When the FinTech company follows through with the pre-announced reminder, firms' trust in the offer increases. The deadline does not affect larger firms, implying limited or no present bias, but does increase take-up by 8% for smaller firms. Overall, behavioral frictions contribute significantly to explaining profit-reducing firm behavior.</p></details>
- Media coverage: [Kellogg Insight](https://insight.kellogg.northwestern.edu/article/why-small-firms-take-a-pass-on-profitable-opportunities)
- [RCT registration](https://www.socialscienceregistry.org/trials/6540)

[Search and Negotiation with Biased Beliefs in Consumer Credit Markets](/assets/pdf/PriceComparisonTools.pdf) (with 
Erik Berwart, 
[Sheisha Kulkarni](https://www.sheishakulkarni.com/),
and [Santiago Truffa](https://santiagotruffa.cl/)). [NBER Working Paper 35605](https://www.nber.org/papers/w35605). Submitted.
- <details><summary>Abstract</summary><p>How do biased beliefs about the interest rate distribution affect search, negotiation, and loan terms in consumer credit markets? In collaboration with Chile's financial regulator, we conducted a randomized controlled trial with 112,063 loan seekers. Randomly eliciting beliefs about interest rates led participants to search more and obtain lower rates. Most participants underestimated both interest rate levels and dispersion. Showing them a price comparison tool we built using administrative data on the universe of consumer loans caused them to update their beliefs, negotiate more, obtain lower rates without searching more, and be more likely to take out a loan.</p></details>
- Summary: [IPA](https://poverty-action.org/can-interest-rate-comparison-tool-aid-loan-seekers-chile)
- [RCT registration](https://www.socialscienceregistry.org/trials/8553)

[Mental Accounting for Credit: Evidence from a Large-Scale Credit-Limit Experiment](/assets/pdf/HigginsKluender_MentalAccountingForCredit.pdf) (with [Ray Kluender](https://www.raykluender.com/)). Submitted.
- <details><summary>Abstract</summary><p>We test whether consumers engage in mental accounting for credit, that is, whether their borrowing behavior is governed by non-fungible spending categories. We conduct a randomized controlled trial with Cashea, Venezuela's largest consumer credit provider. Cashea provides two distinct credit lines to all of its borrowers: one for grocery stores, pharmacies, and restaurants, and one for all other retail merchants. We randomized 0%, 50%, or 100% credit-limit increases on one or both credit lines for 209,996 active users. For each credit line, we estimate a large same-category monthly marginal propensity to consume (MPC) of 8–10 cents per $1 of additional credit, with a near-zero cross-category MPC, consistent with mental accounting. We present five additional supporting results: (1) the results persist in every post-treatment month; (2) the same-category MPCs represent an increase in total consumption; (3) the results hold separately for both constrained and unconstrained borrowers; (4) we fail to identify any subgroup that treats the relaxation of the budget constraint fungibly; and (5) the results hold separately for each sub-category of consumption within each credit line. We conclude that consumers form mental accounts for credit, with economically large effects on borrowing and the allocation of spending across categories. This has important implications for the regulation of financial technology and the effects of monetary policy.</p></details>
- [RCT registration](https://www.socialscienceregistry.org/trials/16361)
- Marie Curie Prize for Most Creative Paper, Advances with Field Experiments Conference

[Towards a Cashless Economy? Evidence from the Elasticity of Cash Deposits of Mexican Firms](/assets/pdf/BachasHigginsJensen_TowardsACashlessEconomy.pdf) (with [Pierre Bachas](https://pierrebachas.weebly.com/) and [Anders Jensen](https://www.andersditlevjensen.com/)). 
- <details><summary>Abstract</summary><p>Policies that increase the cost of using cash seek to promote the transition towards cashless and traceable transactions, but those that operate through the banking sector may also discourage participation in formal banking. We study this trade-off in the context of Mexico’s tax on cash deposits (2008–2013), which levied a monthly tax on cash deposits while leaving non-cash deposits untaxed. Using account-level data on firms' deposits at a large commercial bank, we find that firms' cash deposits are highly elastic to the tax rate, while substitution towards non-cash deposits is incomplete, leading to a decrease in overall bank deposits. The elasticity of cash deposits is lower among firms in high-robbery areas, consistent with the frequent on-premises robberies reported by firms, and with high crime rates leading firms to prefer not to hold cash on site. We use firm census data to study real effects, and find that more-exposed firms reduce their economic activity in response, consistent with trying to limit the cash they hold on premises due to crime risk. Contrary to its intention, taxing cash caused financial disintermediation and had negative real effects on firms.</p></details>

### work in progress

Government-Backed Small Business Loans During Economic Crises Prevent Job Loss and Increase Sales and Profits (with [Paul Gertler](https://www.paulgertler.com/), [Ana María Montoya](https://gobierno.uai.cl/profesor/ana-maria-montoya/), [Eric Parrado](https://www.iadb.org/en/who-we-are/how-we-are-organized/eric-parrado-herrera), and [Raimundo Undurraga](https://sites.google.com/site/raimundoundurragar/research)). Email for slides; draft coming soon.
- <details><summary>Abstract</summary><p>We use a randomized controlled trial with 10,072 small and medium enterprises (SMEs) to examine the impact of a government-backed loan program for small businesses in Chile during the COVID pandemic. In collaboration with a commercial bank in Chile, we randomized half of these 10,072 SMEs to receive loan offers in March-June 2021 during Chile’s most widespread lockdowns. Take-up of the loans was 27%, and the total amount of credit that treated firms (compared to control firms) had across all lenders increased one-for-one with the loans from our experiment. Using linked employer-employee administrative data, we find that while control firms fired employees during lockdown, treated firms did not, leading to 5% higher employment in treated firms over the first year of the experiment. Treatment effects on employment persisted for at least 8 months after firms permanently exited lockdown. In data from a short-term follow-up survey 1-2 years after treatment, treated firms have 24% higher sales and 27% higher profits.</p></details> 
- [RCT registration](https://www.socialscienceregistry.org/trials/7534)

<!---
Impacts of a Consumer Credit Platform on Competition and Credit Terms (with [Xavier Giné](https://sites.google.com/site/decrgxaviergine/home), [Dean Karlan](http://deankarlan.com/), and [Jonathan Zinman](https://economics.dartmouth.edu/people/jonathan-zinman)). Piloting under way.
--->

<!---
initial blog:
https://www.thinkforwardinitiative.com/stories/the-impact-of-price-comparison-tools-in-consumer-credit-markets-on-financial-decision-making
--->

<!---
[Gender-Differentiated Digital Credit Algorithms Using Machine Learning](https://medium.com/center-for-effective-global-action/gender-differentiated-credit-scores-bridging-the-gender-gap-in-access-to-credit-87e040318cdb)
(with [Joshua Blumenstock](http://www.jblumenstock.com/), [Laura Chioda](http://www.worldbank.org/en/about/people/l/laura-chioda), and [Paul Gertler](https://www.paulgertler.com/)).
- Media coverage: 
[MIT Technology Review](https://www.technologyreview.com/s/614721/theres-an-easy-way-to-make-lending-fairer-for-women-trouble-is-its-illegal/); 
[Financial Alliance for Women](https://financialallianceforwomen.org/news-events/gender-differentiated-credit-scoring-a-potential-game-changer-for-women/);
[Center for Effective Global Action](https://medium.com/center-for-effective-global-action/algorithms-and-impact-early-cega-evidence-on-digital-credit-featured-at-the-assa-ef2d13c89d4d)
--->

