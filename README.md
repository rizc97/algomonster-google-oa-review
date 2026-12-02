# AlgoMonster Google OA: What the Real Questions Look Like, Which Problems Are Free, and Is the $99 Pro Plan Worth It?

Short answer first: yes, AlgoMonster has a dedicated set of problems tagged for the Google Online Assessment, and the question pages themselves are public. You can read the full statements, constraints and examples without paying anything. What sits behind the paywall is the worked solutions and the pattern lessons around them. Pro was listed at $99 a year or $189 for lifetime on AlgoMonster's subscribe page in the most recent October 2026 checks, with a free plan alongside.

This piece does three things the ranking articles usually skip. It walks through two actual Google OA problems on the site in full detail, so you can judge the difficulty and style for yourself before spending a cent. It maps out what the Google OA section covers beyond those two. And it lays out all three plans with current pricing, plus the billing quirks that have tripped people up, so you can decide with real numbers instead of marketing copy.

> Most readers land in one of two camps. If you just want to see what Google OA questions look like, the free problem pages already cover that and no subscription is needed. If you're prepping for the Google hiring loop seriously and want solutions plus structured pattern drills, Pro Yearly at $99 is the plan that fits; Lifetime at $189 only pays off if you expect to interview again a couple of years from now. 👉 [Check the three plans and live prices on AlgoMonster's subscribe page](https://algo.monster/subscribe?fpr=li69)

## All three plans at a glance

| Plan | Price | Billing | What you get | Good fit | Link |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | None | Free content, limited AI assistant usage, community support | Sampling the Google OA problem pages | [Start on the free plan](https://algo.monster?fpr=li69) |
| Pro Yearly | $99 (shown as roughly $8.25/mo, listed at 50% off) | Annually | Every pattern, lesson and problem; 3,000+ editorials and 500+ lessons across 6 courses; unlimited AI assistant and Speedrun; monthly-refreshed company question sets | Most people seriously prepping | [Get Pro Yearly at $99](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | $189 one-time, against a listed $378 | Single payment | Everything in Pro Yearly, plus lifetime updates | Engineers who expect to interview again years later | [Get Pro Lifetime for $189](https://algo.monster/subscribe?fpr=li69) |

Three footnotes matter as much as the table. There is no monthly plan, so full access means paying for at least a year up front. Both paid plans are shown at 50% off with "limited-time offer" wording, but the page gives no date when the offer ends. And partner courses, such as Quant Interview Prep, are sold separately, so the plans don't cover everything on the site.

## What a real AlgoMonster Google OA problem looks like

Both Google OA pages on the site follow the same structure: problem statement, Constraints, Examples, an interactive "Try it yourself" editor, then a Solution section. Here are the two problems in full, taken directly from the pages.

### Largest Subarray

The problem defines a comparison between arrays. Array A is greater than array B if, at the first position where they differ, A has the larger value. The page's own example: `A = [3, 4, 9, 6, 8]` is greater than `B = [3, 4, 8, 6, 7]` because the first non-matching element is larger in A (`A[2] > B[2]`).

Your task: given an array `arr` of `n` integers and an integer `k`, return the largest contiguous subarray of length `k` among all possible contiguous subarrays of that length.

The constraints are small: `1 <= k <= n <= 100` and `1 <= arr[i] <= 1000`. The worked example asks for the largest subarray of `[1, 4, 3, 2, 5]` with `k = 4`. There are two candidates, `[1, 4, 3, 2]` and `[4, 3, 2, 5]`, and the answer is `[4, 3, 2, 5]` because 4 beats 1 at the first position. 👉 [Try the Largest Subarray problem yourself](https://algo.monster/problems/google_oa_largest_subarray?fpr=li69)

### Rings on Rods

This one is tagged "Google Online Assessment 2021 (OA)" right in the title. You have 10 rods numbered 0 through 9 and three ring colors: red, green and blue. A rod scores one point when it holds at least one ring of each color.

Input is a string of length 2N, where every two characters describe one ring. The first character is the color (R, G or B) and the second is the rod number, so "R8" means a red ring goes on rod 8. The example input `B2 R5 G2 R2` produces an output of 1, because rod 2 collects all three colors. 👉 [Open the Rings on Rods problem](https://algo.monster/problems/google-oa-rings-on-rods?fpr=li69)

What do these two tell you about the Google OA style? The rules are stated plainly and can be simulated directly. Constraints stay tiny (n up to 100 in the first problem), which signals that a straightforward brute-force or simulation approach is acceptable. Rings on Rods is string parsing plus counting. Neither problem demands heavy data-structure machinery, which matches what people report about Google's early-stage online assessment in general.

## How much does the Google OA section cover?

Beyond those two, AlgoMonster tags other problems to Google OA, and the titles alone show the spread: partitioning an array into the minimum number of strictly decreasing subsequences, slicing a cake fairly between guests, finding the smallest integer whose digits follow a given rule, minimizing an array's amplitude by changing at most a few elements, simulating watering plants with a ladle, and a scratch-card problem about minimizing the cost of hitting a matching pair. That spans greedy cuts, simulation, digit math and cost-minimization, so the section isn't just two easy warmups.

One expectation to calibrate: the pages that are fully verified carry year tags, with 2021 being the most recent one visible. If you're looking for last quarter's leaked OA set, that's a different product category, and I'd treat any site promising it with skepticism anyway.

## Is Pro worth paying for, specifically for Google OA prep?

Here's the split I'd use.

The problem statements are free to read, so if your question is "what does a Google OA question even look like," you already have your answer and should spend $0. Read the two problems above, attempt them in the free in-browser editor, and you'll know whether this style suits your prep.

Paying earns you the solutions and everything around them. AlgoMonster's pricing page lists 3,000+ editorials and 500+ lessons across 6 courses in Pro, plus monthly-refreshed company question sets. If you're earlier in your prep and your real bottleneck is recognizing which pattern applies to an unfamiliar problem, the structured course is where the value is, and the Google OA problems become practice material inside a larger system. For a competitor reference point: LeetCode is primarily a problem bank of 3,000+ questions with Premium at $35 a month, and NeetCode offers free curated lists (Blind 75, 150, 250) with a video per problem alongside a paid Pro tier. Neither organizes problems into tagged Google OA sets the way AlgoMonster's dedicated pages do. If your pattern recognition is already solid and you only want fresh Google-specific questions, none of these platforms is a guaranteed source for that, so size your expectations before paying any of them.

If you've decided the structured route fits, the yearly plan is where most people should land. 👉 [Start Pro Yearly at $99 on AlgoMonster](https://algo.monster/subscribe?fpr=li69)

## The billing details people get burned by

This is the weakest part of the product, and it's worth reading before you click buy.

The Terms and Conditions page had no refund, cancellation or renewal section when checked in October 2026; the pricing page says only "Cancel or upgrade anytime." On AlgoMonster's own forum, users report yearly renewals they didn't expect. One user said in February 2026 that cancelling stopped only the next billing period and did not refund the charge already taken. Refund outcomes through `support@algo.monster` have been mixed: one user in a thread running from 2024 to 2026 got a refund by emailing that address, another said the same address never replied.

Prices also move. AlgoMonster's own platform-comparison blog post has listed the annual price at $119 while the pricing page showed $99, and third-party breakdowns from earlier in 2026 quoted figures as high as $149 a year and $459 for lifetime. Whatever number you read anywhere, including here, treat it as that day's price and confirm the live figure at checkout.

Two habits solve most of this risk. Set a calendar reminder a week before your renewal date. And screenshot the pricing page when you pay, so you have a record of what was promised.

## FAQ

**Does AlgoMonster have actual Google OA questions?** Yes. The site runs dedicated pages tagged for Google Online Assessment, including ones explicitly labeled 2021, with full statements, constraints and examples visible for free.

**Are the solutions free?** No. The editorials are listed as part of Pro on the pricing page. Free accounts get the problem content and a limited AI assistant.

**Is there a free trial of Pro?** No trial is advertised. The free plan is the practical way to test the platform before committing to a year.

**How do the three plans compare on total cost?** Pro Yearly costs $99 per year, so two years run $198. Lifetime costs $189 once. The break-even sits just under two years, which is why Lifetime only makes sense if you genuinely expect to still be using it then.

## Who should pay, and who shouldn't

Only curious about Google OA format? Use the free problem pages and stop there. Learning DSA patterns from scratch on a 4-to-8-week timeline? Pro Yearly at $99 is the right purchase, and skip Lifetime. Expecting to interview again over multiple years or job switches? The $189 Lifetime beats paying $99 twice. Already strong and hunting recent Google questions specifically? Lower your expectations for any prep site, including this one, and lean on the monthly company question sets rather than assuming they mirror the current OA.

Before you pay, do two things: confirm the live price on the subscribe page rather than trusting any article's figure, and set that renewal reminder the same day. 👉 [See the live pricing and plans on AlgoMonster](https://algo.monster/subscribe?fpr=li69)
