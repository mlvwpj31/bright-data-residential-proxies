# Bright Data Residential Proxies Review: What $8/GB Actually Buys, Who the KYC Rule Locks Out, and When the $499 Plan Beats Pay-As-You-Go

Bright Data sells residential traffic at $8 per GB with no commitment, and its monthly tiers start at $499 for 141GB. Since July 7, 2026, new residential zones open only for registered companies that clear a human KYC review, so individuals and hobby projects can no longer buy into the 400M+ IP pool across 195 countries at all. Below is what each plan includes, what the price looks like after the promotional discount ends, the independent performance numbers with their test dates, and the cases where a cheaper provider is the better purchase.

> **Quick pick:** under roughly 60GB a month, stay on pay-as-you-go at $8/GB and skip the commitment. Above that, the $499 tier (141GB) is the entry point most teams want, provided you have a company registration and a corporate email domain ready for KYC.
> 👉 [Check the current residential plan prices](https://get.brightdata.com/1i6720kvc3fm)

## Every Bright Data proxy plan on the pricing page

Prices below are list prices from Bright Data's own pricing pages, before the residential promotional discount. Residential monthly commitments are charged on the 1st and unused volume does not roll over.

| Plan | What you get | Price | Best for | Link |
| --- | --- | --- | --- | --- |
| Residential, pay-as-you-go | Billed per GB, 400M+ IPs, 195 countries, targeting to ZIP and ASN | $8/GB list, $4/GB during the ~3-month promo | Testing, spiky or low-volume work | [Start pay-as-you-go](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, $499/mo | 141GB included per month | $499/month | Steady use around 60–140GB | [See the $499 tier](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, $999/mo | 332GB included per month | $999/month | Teams running 150–330GB | [See the $999 tier](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, $1,999/mo | 798GB included per month | $1,999/month | Continuous large-scale collection | [See the $1,999 tier](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, enterprise | Custom volume and terms | Quote | Multi-petabyte operations | [Request enterprise pricing](https://get.brightdata.com/1i6720kvc3fm) |
| ISP proxies, per IP | 10 shared static residential IPs, 100GB per IP monthly fair use, country-level targeting only | $1.8/IP | Long sessions, account work, ad verification | [Compare ISP plans](https://get.brightdata.com/1i6720kvc3fm) |
| ISP proxies, per GB | Same network billed by traffic | $8/GB | Unpredictable ISP volume | [See ISP per-GB pricing](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter, per IP | 10 shared IPs at $1.4/IP, 100GB per IP fair use; dedicated from 10 IPs at $22/mo up to 1,000 IPs at $1,300/mo | From $1.4/IP | High-volume requests to lightly protected sites | [Compare datacenter plans](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter, per GB | Same network billed by traffic | $0.60/GB | Cheap bandwidth, no IP management | [See datacenter per-GB pricing](https://get.brightdata.com/1i6720kvc3fm) |

Two add-on costs matter at scale. The first 50 zones are free and each extra zone is $5/month. Dedicated residential IP groups (6 to 90 IPs locked to domains you choose) carry a fixed monthly charge on top of per-GB billing. Minimum top-up is $10, and the first deposit is matched dollar for dollar up to $500.

## Does the $499 plan save money, and when does it stop?

At $8/GB, $499 of pay-as-you-go buys about 62GB. That is the break-even point: if you consistently push more than roughly 62GB a month at list price, the 141GB plan is cheaper than metered traffic. During the promotional period the math flips, because $499 of discounted traffic at $4/GB buys about 125GB, only slightly less than the plan's 141GB.

The discount itself is the trap. It runs about three months, and reviewers who track the tiers calculate that the $999 plan works out to roughly $3/GB during the promo and about $6/GB afterwards, so the same $999 buys around 166GB instead of 332GB. Keeping 332GB after the promo means stepping up to the $1,999 tier. On pay-as-you-go, the rate returns to $8/GB against a market median of $3.75/GB for a 5GB package in Proxyway's 2026 pricing survey.

Volume that goes unused is gone. A $499 plan that moves 50GB still costs $499, and there is no rollover into the next month. If you join mid-month, the commitment is prorated.

Two billing details catch people on the API products rather than the proxies. Web Unlocker bills only successful requests by default, but once you enable custom headers or cookies, failed requests are billed too. Per-record products have no built-in ceiling: in December 2025, StationX's Nathan House ran an uncapped dataset scrape that returned 682,000 records and a $1,023 bill, which Bright Data refunded even though, by his account, the terms did not require it. Zone-level daily spend caps exist, but they recalculate every 15 minutes, so a runaway job can overshoot by a quarter of an hour of traffic. Bright Data's docs also say you get a warning email at 85% of your balance and the account is suspended at 100% unless funds are added.

👉 [Set up a pay-as-you-go account and cap your first zone](https://get.brightdata.com/1i6720kvc3fm)

## The KYC rule changed who can buy residential proxies

New residential zones require KYC approval, and only registered companies qualify. You sign up on behalf of a legal entity, verify a corporate email domain, and submit something like a certificate of incorporation. Gmail and Outlook addresses are rejected outright. Every application goes to Bright Data's compliance team for human review, with turnaround quoted at up to 48 hours, and approval is never automatic.

The KYC check is not available inside the free trial, so you have to fund the account before you can even apply. Budget a couple of business days into your project timeline. PCMag hit the same wall in testing: its account could not reach websites through the browser extension until KYC was complete, and Bright Data told them there are no exceptions, even for product reviews.

Existing customers did not escape. Residential and mobile zones created on or before July 7, 2026 were retired in two waves, on November 16 and November 30, 2026, with KYC-verified accounts exempt and ISP proxies offered as a migration path.

Approved use also narrows what the residential network will do. Traffic to search engines bypasses the residential peers and gets routed to Bright Data's SERP API instead. Government websites are blocked across every network. Ports 80 and 443 plus a short list are open by default, and anything else needs a compliance review. ISP proxies, datacenter proxies, and Web Unlocker remain available without KYC, which makes them the practical entry point for individuals and for companies still waiting on review.

👉 [See the ISP and datacenter options that skip KYC](https://get.brightdata.com/1i6720kvc3fm)

## Targeting and sessions: strong on geography, weak on stickiness

Country, state, city, ZIP code, and ASN targeting are free on every plan and can be set as username parameters, request headers, or zone defaults. The documentation also lists carrier targeting (for example `-carrier-vodafone`) and operating-system targeting (`-os-windows`, `-os-android`). Pool options include shared IPv4, a shared IPv6 pool of roughly 150,000 peers, a combined IPv4+IPv6 "Mega Pool", and dedicated residential IP groups. An optional toggle mixes about a million ISP IPs into the rotating pool for variety, at the cost of tighter location accuracy.

Rotation is per request by default. A session ID in the username pins the same peer, and the docs say that assignment survives up to five minutes of idle time; Bright Data suggests a small keep-alive request every 30 seconds to hold it longer. There is no fixed 30-minute sticky setting of the kind some competitors expose, which matters if your workflow depends on a long-lived session from one IP. Protocols are HTTP, HTTPS, and SOCKS5, with HTTP/3 over QUIC mentioned on the residential product page.

## Performance: advertised numbers versus independent tests

Bright Data advertises a 99.95% success rate, roughly 0.7-second average response, and 99.99% network uptime. Independent testing tells a more granular story, and the dates matter.

Proxyway's March 2024 test, 1.2 million requests over 21 days, returned 885,512 unique IPs, 98.59% of them residential. Success rates were 98.96% globally and 99.14% in the US on the test server, 96.75% on Amazon, and 72.50% on Instagram. Response times were 1.12 seconds on the test server, 4.51 seconds on Amazon, and 12.56 seconds on Instagram. IPQualityScore fraud scores came in at 44.52 globally and 71.76 for US IPs.

ProxyPerf's October 2026 figures, month to date, put residential reliability at 98.3%, fifth among 13 providers, with 3.0-second latency, last among the 13.

The contract is looser than the marketing. Bright Data advertises 99.99% uptime, while its SLA promises only "commercially reasonable efforts" to reach 99.9%. If you are building an SLA commitment for your own customers on top of this network, that gap is the number to quote internally, not the banner figure.

## Privacy, reputation, and what reviewers actually complain about

PCMag dropped Bright Data by one star in its November 28, 2026 review, citing revised user-data logging, the sale of publicly available personally identifiable information, and the discontinuation of the mobile proxy line. The review points to a "sold data identifiers" section in the privacy policy that contradicts earlier statements that the company sells no personal information. Bright Data's response, quoted in the same review, is that the section refers to personal information already public on the web, that anyone whose email is associated with a collected record gets notified and can request removal, and that the company complies with GDPR and CCPA. PCMag also notes that Bright Data gathers information such as customers' work history from online sources for fraud prevention, a level of collection it says it has not seen from enterprise rivals. Its enterprise Editors' Choice went to Oxylabs.

Residential IPs come through the Bright SDK embedded in partner apps, where users opt in through a consent screen, can exit with two clicks, and receive something in return such as an ad-free version of the app. Bright Data says it does not collect end-user data from that arrangement.

User reviews split along predictable lines. Five-star reviews often mention support quality, including a case where the support director replied to a public complaint and offered a direct meeting. Critical reviews focus on the refund policy, ISP and residential proxy quality, and frequent bugs in the open-source Proxy Manager. Compliance certifications include ISO 27001, SOC 2/3, and CSA STAR, and the acceptable use policy bans adult, gambling, and crypto use cases.

## Who should not buy Bright Data residential proxies

Individuals and hobby projects cannot buy residential access at all now. Anyone who needs mobile proxies is out too: Bright Data stopped selling them to new customers during 2026, and old mobile zones were part of the November retirement waves, even though some pricing FAQ text still lists mobile alongside the other networks.

If you need a fixed long sticky session, a free plan, or a per-GB price near the market median, other providers are cheaper and simpler. Verified entry prices look like this:

| Provider | Residential pool | Entry price |
| --- | --- | --- |
| Oxylabs | 175M+ IPs | $6/GB, Starter at $30/mo |
| Decodo | 115M+ IPs | $3.75/GB pay-as-you-go |
| Webshare | 80M+ IPs | $3.50/GB, free plan with 10 datacenter proxies |
| DataImpulse | 90M+ IPs | $1/GB, $5 for 5GB |
| Proxy-Seller | 47M+ IPs, 220+ locations | $3.5/GB |

Bright Data's case rests on pool size, ZIP and ASN targeting, and the bundled scraping stack: Web Unlocker at $1.50 per 1,000 successful requests, SERP API from $1 per 1,000 requests, Scraper APIs from $0.75 per 1,000 records, Browser API from $5/GB, and datasets at $250 per 100,000 records. If your pipeline needs proxies plus managed unblocking plus ready-made datasets under one contract, that bundle is the reason to pay the premium.

## FAQ

**Can I get a refund?** Generally no. Subscription fees are non-refundable and exceptions are handled case by case through support. Promotional bonus funds are never refundable.

**Is there a free trial?** New accounts start in a 7-day Playground mode with speed, bandwidth, and request limits. There is a one-time $2 signup credit valid for 7 days, and adding a payment method starts a 30-day Limited Trial with a $5 credit; the card is not charged at that point. Expect a few dollars of usable traffic, not a free month, and note the 30-day trial is not offered in every country.

**Can an individual buy residential proxies?** No. Residential requires a registered company, a corporate email domain, and KYC approval. ISP proxies, datacenter proxies, and Web Unlocker have no KYC requirement.

**How do I get the promotional rate?** Bright Data runs roughly 50% off residential for about three months, advertised on its own pricing page. Codes circulating on coupon sites are not confirmed on the official page, so apply whatever the checkout shows and note the expiry date.

**Are mobile proxies still available?** Not for new customers. Existing mobile zones were retired alongside pre-July residential zones in November 2026.

## How to decide

If you are a registered company moving 60 to 140GB a month and you need ZIP or ASN targeting, take the $499 residential tier and confirm the promotional rate's end date before you commit. If you are testing or running under 60GB, stay on pay-as-you-go at $8/GB and avoid the rollover problem entirely. If you are an individual, a hobby project, or a team that needs residential IPs this week, buy ISP or datacenter proxies instead, or use a provider that does not require corporate KYC.

Before you pay, check three things: whether your company documents will clear KYC within your project timeline, how much of your monthly volume is genuinely recurring (unused commitment is lost), and the exact date your discount expires.

👉 [Compare Bright Data's residential, ISP, and datacenter plans](https://get.brightdata.com/1i6720kvc3fm)
