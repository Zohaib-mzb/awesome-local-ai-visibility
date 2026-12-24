# Local AI Visibility Checklist

25 steps in priority order. Do them top to bottom: the first ten matter more than everything after them.

## 1. Listings (week 1)

- [ ] **Claim and verify your Google Business Profile.** It feeds AI Mode, AI Overviews, Ask Maps and Gemini directly.
- [ ] **Fill every field.** Primary category, all additional categories that truly apply, services with descriptions, hours, holiday hours, attributes, photos and a specific business description.
- [ ] **Claim Bing Places for Business.** You can import from Google. ChatGPT and Copilot rely heavily on Bing data.
- [ ] **Claim Apple Business Connect.** It powers Apple Maps and Siri.
- [ ] **Make your name, address and phone identical everywhere.** Website, Google, Bing, Apple, Facebook, Yelp and industry directories. AI systems trust consistent facts and skip conflicting ones.
- [ ] **Review Ask Maps call settings.** In Business Profile, check the setting for automated calls from Google on behalf of customers, and make sure someone can answer them.

## 2. Website basics (week 1-2)

- [ ] **Allow AI search bots.** Check robots.txt for OAI-SearchBot, Claude-SearchBot, PerplexityBot, Googlebot and Bingbot. See the [template](templates/robots.txt).
- [ ] **Check your firewall and CDN.** Many hosts block AI bots by default. robots.txt cannot override a firewall block.
- [ ] **Put key facts in plain HTML text.** Services, prices or price ranges, service area, hours and phone should be readable without JavaScript, not only inside images or widgets.
- [ ] **Create one page per service.** "Drain cleaning in Toronto" beats one long "Services" page. Each page should answer who, what, where, how much and how fast.
- [ ] **Add LocalBusiness structured data.** Use the most specific type. See the [template](templates/local-business-schema.html) and test it with the Rich Results Test.
- [ ] **Add a short FAQ to each service page.** Answer the questions customers actually ask on the phone, in one or two sentences each.
- [ ] **Publish an About page with real people.** Owner name, licences, insurance, years in business and photos of the team.

## 3. Trust signals (ongoing)

- [ ] **Ask every happy customer for a review.** Google first, then the review site that matters most in your industry.
- [ ] **Reply to every review.** Mention the service and the area naturally in replies.
- [ ] **Get listed where your industry is listed.** Chamber of commerce, trade associations, local news, "best of" lists and niche directories.
- [ ] **Earn mentions on other sites.** Local news, partner businesses, suppliers and community events. AI answers often cite third-party pages, not only yours.
- [ ] **Keep posting on your Business Profile.** Offers, updates and new photos show the business is active.

## 4. Agent readiness (month 2)

- [ ] **Add an llms.txt file.** Optional and low cost. See the [template](templates/llms.txt).
- [ ] **Turn on IndexNow.** Many CMS and SEO plugins support it, so Bing learns about changes the same day.
- [ ] **Run Lighthouse and Is Your Site Agent-Ready.** Fix the accessibility and structure issues they report.
- [ ] **Offer online booking if you take appointments.** Agents such as Ask Maps can only book what is bookable online.

## 5. Measure (monthly)

- [ ] **Check the Generative AI report in Google Search Console.**
- [ ] **Check AI Performance in Bing Webmaster Tools.**
- [ ] **Ask the assistants yourself.** Each month, ask ChatGPT, Gemini, Perplexity and Google AI Mode "best [service] in [city]" from a private window and note who gets named. Answers change between attempts, so ask several times and look at the trend.
