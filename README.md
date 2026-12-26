# is btguard safe? What its current security, privacy policy and pricing really tell you

**BTGuard is not something I would trust with sensitive privacy needs today.** It offers useful torrenting features and a much broader product than older reviews describe, but its no-logs claims are unverified, important logging questions remain unanswered, its ownership and jurisdiction information is inconsistent, and there are enough gaps in its security and transparency disclosures to justify caution.

It is not accurate to judge the current service solely by its old reputation. BTGuard now publishes support for WireGuard, apps for major platforms, a kill switch, port forwarding, split tunnelling and stealth protocols. Those are meaningful changes on paper. They are not independent proof that the service works or protects users as advertised.

**My buying advice is straightforward:**

- Choose **BTGuard VPN + Proxy** only if its feature set suits you and you are comfortable with unverified privacy claims.
- Choose **BitTorrent Proxy** if you only need to anonymize traffic from a proxy-compatible torrent client and understand that it is not whole-device protection.
- Look elsewhere if you want an independently audited no-logs policy, a clearly published refund policy, predictable renewal terms, or a provider with an unambiguous corporate and jurisdictional identity.

The BTGuard links in this article are affiliate links. I may earn a commission if you buy through them, so you should know that my commercial interest is best served by recommending a plan you will keep—not by talking you into a subscription you later regret.

## BTGuard plans and prices: what you can verify before signing up

BTGuard currently separates its offering into two services: **BitTorrent Proxy** and **VPN + Proxy**. The important difference is not simply price. The proxy covers compatible torrent traffic; the full plan covers the device and includes BTGuard’s VPN apps and connection-security features.

Publicly available pricing shows starting monthly equivalents rather than a complete, transparent checkout breakdown. In particular, the billing term behind the lowest advertised rate is not stated in the public price listings, and renewal terms are not clearly disclosed before signup. The monthly App Store listing gives a firmer reference point for full VPN access: **US$9.99 per month**.

| Plan | Published price and billing period | Key differences | Purchase |
| --- | --- | --- | --- |
| **BitTorrent Proxy** | **From US$4.16/month**, equivalent to €3.58/month. This is the starting rate for the longest term; the public listings do not specify that term. | Anonymizes torrent traffic through a SOCKS5 proxy. No whole-device VPN encryption, VPN apps, stealth protocols, kill switch, port forwarding or split tunnelling under this tier. Includes unlimited bandwidth, browser extension and bmail.pro email. Intended for a torrent client rather than simultaneous protected devices. | [ Check BTGuard BitTorrent Proxy and see the live checkout terms](https://btguard.com/?ref=vipgo) |
| **VPN + Proxy** | **From US$5.83/month**, equivalent to €5.01/month, on an unspecified starting plan length. The **App Store monthly price is US$9.99/month**. | Whole-device VPN protection, VPN apps for Windows, macOS, iOS, Android and Android TV, WireGuard and other protocols, stealth options, kill switch, port forwarding and split tunnelling. Also includes torrent proxy access, browser extension, bmail.pro email and up to **20 simultaneous devices**. | [ Get BTGuard VPN + Proxy with apps, kill switch and full-device encryption](https://btguard.com/?ref=vipgo) |

Before paying, check four things on the live order page:

1. **Total charged today**, rather than only the monthly equivalent.
2. **Billing term and renewal amount.** Longer-term subscriptions renew at the standard price according to current pricing information, but the relevant renewal terms are not consistently visible before signup.
3. **Cancellation method.** Current subscription information says monthly plans renew; card cancellations go through support, while PayPal subscriptions can be cancelled in PayPal.
4. **Refund eligibility.** Do not assume there is a money-back guarantee. A refund window is not clearly published in the available official materials, and refund requests are described as something handled through support.

If the checkout does not show you those terms clearly, stop there. A low starting price is not a bargain when the billing length, renewal cost or refund conditions are difficult to establish.

## What BTGuard does to protect your connection

On paper, the current **VPN + Proxy** plan has most of the baseline features expected from a modern VPN.

### Current protocols

BTGuard’s published list includes:

- **WireGuard**, its recommended modern protocol
- **OpenVPN**
- **IKEv2**
- **PPTP**, retained for older devices
- **REALITY and Hysteria2** for its stealth mode

Avoid PPTP. It remains on the protocol list for compatibility, not because it is a sensible choice for protecting confidential traffic. Use WireGuard where it works reliably for you, or OpenVPN with appropriate modern settings.

Stealth mode is designed to make VPN traffic resemble ordinary HTTPS traffic and resist deep packet inspection. BTGuard specifically mentions hotel, campus and workplace networks, as well as restrictive countries. That is a reasonable description of its intended use, but it is not a guarantee that it will bypass every national firewall. The documentation discusses censorship resistance; there is no strong body of current independent testing here establishing reliability in China or similar environments.

### Kill switch, port forwarding and split tunnelling

The current VPN tier lists all three. That matters for torrenting: a kill switch is intended to block traffic when the VPN connection drops, port forwarding can improve peer connectivity, and split tunnelling lets you decide which apps use the VPN.

These features belong to **VPN + Proxy**, not BitTorrent Proxy. Buying the cheaper proxy plan and expecting a system-wide kill switch would be a category mistake.

Even with a kill switch, do not treat it as infallible. Test it yourself by starting a non-sensitive download, disconnecting the VPN manually and checking whether traffic continues. Then verify your apparent IP address and DNS resolvers both before and after reconnecting.

### Servers and device limits

BTGuard currently lists **33 locations across 27 countries**, rather than the three-country service described in older reviews. The countries listed include Australia, Brazil, Canada, France, Germany, India, Japan, the Netherlands, Singapore, Switzerland, the United Kingdom, the United States and others.

A location count is not the same as a server count. BTGuard does not publish a clear server total. It also does not clearly disclose whether all locations are physical, whether every server runs entirely from RAM, or what hardware ownership arrangement applies. Some BTGuard hostnames appear on other companies’ networks, despite Netcrawled LLC itself being involved in hosting.

The current VPN + Proxy documentation allows **up to 20 simultaneous devices**. Older claims of unlimited connections from one location should not be relied upon.

## The biggest question: does BTGuard keep logs?

BTGuard says it keeps **no traffic logs and no connection logs**. Its current feature page says this policy has existed since 2008, and elsewhere describes that no-logs position as “proven over 18 years.”

There is a problem with the word “proven”: the evidence offered does not match the strength of the claim.

- **No independent no-logs audit is published.**
- No public court case or server-seizure record is cited as proof of the policy.
- No transparency report is published.
- No warrant canary is published.
- A recent structured review scored BTGuard at passing only **1 of 6 privacy checks**, with two serious and seven minor red flags.

“No logs” can also mean different things in practice. A provider may not record browsing content or torrent activity while still retaining account, billing, bandwidth or technical session information. The unanswered questions are just as important as the reassuring headline.

BTGuard’s current privacy material does not clearly resolve whether it records:

- the IP address you connect from
- data usage associated with an account
- enough session information to link activity to a particular user

Older tests and knowledge-base material also pointed to bandwidth tracking and other administrative data. Those historical findings do not prove that the same practice continues now, but they make the current lack of precise definitions more consequential.

The privacy policy does explain some ordinary account-data handling. It says personal information is retained while your account is active, or longer where needed for legal and accounting obligations, and then deleted. It also says passwords are stored as strong one-way hashes and VPN/proxy session credentials are stored hashed and can be revoked.

Those are sensible security practices. They are not the same as proving that a VPN service logs nothing.

App Store privacy labeling adds another small note of caution: **“Data Linked to You”** appears in the listing. That label alone does not establish traffic logging, and Apple’s categories can cover account information. It does reinforce that a VPN app’s privacy story is broader than the sentence “we keep no connection logs.”

## Jurisdiction and ownership are less clear than they should be

BTGuard is operated by **Netcrawled LLC**, a company that has appeared in its terms since 2011. Netcrawled also sells VPS and dedicated-server hosting.

Older reviews consistently describe Netcrawled as Canadian. Current jurisdiction research, however, points to the **United States**, citing a Google Play developer address in Coolidge, Arizona. Other published profiles still label the provider Canadian.

I would not try to turn that conflict into a neat legal conclusion. It does mean buyers are not getting a consistently presented corporate story. There is also limited public information about who personally runs the company or whether ownership has changed over time.

For surveillance-alliance concerns, the distinction between Canada and the United States does not produce a meaningfully more reassuring answer: **both are Five Eyes countries**. Being in Five Eyes does not by itself prove that BTGuard logs users or hands over data, and being outside it would not prove the opposite. It matters mainly because jurisdiction makes vague logging and ownership disclosures more important, not less.

## How much of the alarming old BTGuard reputation still applies?

A lot of BTGuard coverage on search results describes a radically different product. Treating every old test as a current test result would be misleading—but ignoring that history would also be careless.

### Older tests found serious problems

Hands-on reviews from 2018 through 2020 reported a mixture of issues:

- OpenVPN configurations using **BF-CBC** encryption, an outdated cipher vulnerable to the SWEET32 attack
- **TLSv1** for the control channel, where newer services had moved to newer TLS versions
- No configured server-certificate verification method in the configuration examined by one reviewer
- An **RSA-1028** handshake in other reviews, considered weak by contemporary standards
- No kill switch
- Failed IP or DNS leak tests
- One leak-testing review finding a DNS leak while another DNS test passed
- Manual setup through old OpenVPN clients, with no native BTGuard applications
- Speed drops ranging from inconvenient to extreme, depending on route and test
- A “Singapore” server whose IP and network-latency evidence placed it close to the Netherlands rather than Singapore

Streaming results were mixed even then. Netflix Canada worked in one test, while other reviews could not use Netflix. Amazon Prime Video and Disney+ were blocked in TechRadar’s test. Those results are too old and location-dependent to predict current streaming performance, and streaming is not a good reason to buy BTGuard now.

There were also historical complaints about passwords being sent or stored without adequate protection. Current policy statements describe one-way password hashing and hashed, revocable VPN/proxy credentials, but current documentation is not a forensic audit of past practice.

### What can fairly be said about those findings now

The old tests **do not prove that the present WireGuard or OpenVPN configurations use the same weak settings**. Nor do they prove that current leak protection fails. The service’s published apps, protocols and features have plainly changed.

They do show a long-standing gap between BTGuard’s marketing and externally verifiable engineering. A provider asking for trust after that history should meet a higher evidentiary standard: current independent audits, clear configuration documentation, published security practices and responsive support. BTGuard does not currently meet that standard.

That is also why its small privacy and security scores matter. VPNRadarLab, which scores published information rather than running its own connection tests, gave BTGuard **3.41/10 overall**, including **2.3/10 for privacy and jurisdiction** and **2.5/10 for security and protocols** in its October 2026 check. Another detailed review marked it as no longer actively maintained or reviewed. These assessments are not connection tests, but they are useful signals about transparency and verification.

## Security disclosures, apps and the browser extension

BTGuard’s broader security-transparency posture is thin:

- No independent security audit is published.
- No bug bounty is documented.
- No security.txt file or clear public vulnerability-disclosure policy was found; security bugs are directed toward the members’ support area.
- It is not stated whether servers use RAM-only operation.
- Open-source client claims are not consistently supported by clear public repository documentation in the material available.

For the Android app, a recent review checked **version 1.0.42 from October 2026** against Exodus Privacy’s tracker list and found no third-party trackers. The privacy policy also rules out third-party analytics in apps. That is a positive point, though it leaves unanswered whether the apps send telemetry of BTGuard’s own. App data practices are described as unknown in that respect.

### The browser extension has a relatively clear data footprint

BTGuard’s privacy policy is much more specific about its browser extension than about VPN connection logging. It says the extension stores on your device:

- your BTGuard username
- short-lived session tokens
- a random identifier for that installation
- an encrypted, revocable per-device proxy credential

It says your account password is used once at sign-in, sent to BTGuard over TLS and not stored by the extension. It also states that the extension does **not** collect browsing history, visited pages, page content, bookmarks or keystrokes, and contains no analytics or telemetry.

The extension communicates with BTGuard for account, session and gateway authentication. If you use its built-in bmail.pro mail panel, it also communicates with bmail.pro. It is designed to include WebRTC leak hardening, and logging out is supposed to revoke the device credential and remove extension data.

Those are stronger, more falsifiable privacy statements than the general VPN no-logs slogan. Still, remember what the product is: an **HTTPS Connect browser proxy**. It protects browser traffic routed through it, not every application on your computer.

## Torrenting safety: proxy or full VPN?

For torrenting, BTGuard’s best argument is product fit rather than proven privacy superiority.

The proxy integrates with clients including qBittorrent, uTorrent, Flud, BiglyBT and Tixati. It offers unlimited bandwidth over a 10 Gbps backbone, and BTGuard says it applies the same no-traffic-log policy to proxy activity. There is also an easier setup option for qBittorrent alongside manual configuration.

The limitation is scope. A torrent proxy protects only applications and traffic configured to use it. It does not encrypt your whole device, and it will not automatically cover another browser, app or connection. If your client bypasses the proxy or the proxy connection fails, protection depends on the client’s own settings and network behavior.

If you buy the proxy tier, bind traffic to the proxy where your torrent client supports it, then test with the VPN disconnected to make sure traffic is not quietly taking your ordinary connection. Confirm your public IP through a non-torrent tool as well. A working download is not evidence that your real IP is hidden.

For broader P2P protection, **VPN + Proxy** is the more coherent tier because it includes device-wide encryption and a kill switch. It costs more and still carries the same unverified logging questions, so the upgrade improves network coverage rather than proving better privacy governance.

BTGuard once offered a preconfigured uTorrent bundle and attracted attention through BitTorrent-focused recommendations. That history explains its reputation; it is not evidence that its current bundle or clients provide stronger anonymity.

## Support, cancellation and refund risk

Support is largely a knowledge base plus ticket-based assistance. Older reviewers reported unanswered tickets and said users had to log in before submitting one. Current materials do not give a clear guaranteed response time or 24/7 support promise. Recent information directs cancellation and other account changes through support, which makes responsiveness financially relevant rather than merely annoying.

Do not rely on a free trial or a generous no-questions-asked refund. Neither is clearly established in the current terms available before purchase. The safest buying method is to treat the first payment as potentially non-refundable and verify every condition before submitting payment.

If you do buy and decide to cancel:

- Check whether auto-renewal is enabled immediately after purchase.
- Cancel card subscriptions through support and keep the ticket confirmation.
- Cancel PayPal subscriptions inside PayPal as well.
- Save your plan, total price, term and renewal terms at checkout.
- If requesting a refund, submit the request promptly and through the documented support route rather than assuming simply deleting the app cancels billing.

## Who should consider BTGuard, and who should avoid it?

**BTGuard may suit you if** your priority is inexpensive torrent-proxy access, you like the bundled browser extension and bmail.pro email, or you want one account combining torrent proxy access with a full VPN. The 20-device limit on VPN + Proxy is also practical for a household.

**It is a weak choice if** your threat model includes aggressive copyright monitoring, account exposure, sensitive research, journalism, political activism or anything else where a single leak could matter. That is not because its current apps are proven to leak. It is because the provider asks you to accept too many unverified assurances for those stakes.

For general privacy, a provider with a recent independent no-logs audit, clear ownership and jurisdiction, published renewal terms and a contractual refund window is a safer purchase. Proton VPN is one commonly compared alternative with stronger transparency credentials; established large providers can also be better for streaming and server choice. Their prices may differ, and some will be more expensive on short plans, but price alone should not drive this decision. BTGuard’s starting rate is only attractive if you can see and accept the actual term and renewal price.

## The verdict

BTGuard is **not demonstrably unsafe in every configuration**, but neither is it safe enough to recommend on trust. Its current feature list has improved well beyond the three-server, manual-setup product that dominates older reviews. Its evidence of privacy has not kept pace with that marketing.

If you decide the torrent-focused feature set is worth the trade-off, compare the live terms before committing. The [👉 BTGuard plan page and current checkout options](https://btguard.com/?ref=vipgo) are the place to verify the total price and subscription details for your account. My recommendation is to avoid the lowest proxy tier for anything requiring full-device protection, avoid PPTP entirely, and treat BTGuard’s no-logs promise as an unverified policy statement rather than an audited fact.
