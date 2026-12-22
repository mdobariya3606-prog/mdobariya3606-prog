<img src="assets/banner.svg" alt="Meet Dobariya, backend developer working in PHP and Java, Surat, India. A grid of 298 squares, each standing for 1,000 products in a store I worked on." width="100%">

I work on the parts of software where *almost* right isn't good enough: money, stock, prices and private files.

**[Email me](mailto:mdobariya568@gmail.com)** or find me on [LinkedIn](https://www.linkedin.com/in/meet-dobariya-gj05/) and [LeetCode](https://leetcode.com/u/meet_5181/).

## Four questions my projects answer

### What if two people send each other money at the same moment?

Lock both accounts carelessly and each transfer waits for the other forever. [Banking Services](https://github.com/mdobariya3606-prog/banking-services-system) always locks the lower account number first, and a test runs 40 opposing transfers in parallel to prove it.<br>
<sub>Java, Spring Boot, JPA, MySQL</sub>

### What if two customers buy the last item?

[CraveSupply](https://github.com/mdobariya3606-prog/crave-supply) locks the products at checkout, checks the stock again, then saves the order and reduces stock in one transaction. Cancelling an order returns its stock exactly once.<br>
<sub>PHP, Laravel, MySQL</sub>

### What if the server is down when a sale should end?

[Campaign Lifecycle Management](https://github.com/mdobariya3606-prog/campaign-lifecycle-management-system) catches up as soon as it restarts. Prices are always worked out from an untouched base price, so they never drift, even when sales overlap.<br>
<sub>Java, Spring Boot, MySQL</sub>

### Who is allowed to open this file?

[DocVault](https://github.com/mdobariya3606-prog/doc-vault) is private document sharing with no public links. Every request for a file passes through one permission check, and automated tests try to open other people's files.<br>
<sub>PHP, MySQL, Docker</sub>

<a href="https://github.com/mdobariya3606-prog/doc-vault"><img src="assets/docvault.png" alt="DocVault's My files page, with folders and a list of documents" width="100%"></a>

## Client work

The code is private, but I'm happy to talk through how it works.

**An online store with about 298,000 products.** I worked on the integrations that bring in products from several suppliers, the pricing rules and margins for each one, and bulk updates across the catalogue.

**A WooCommerce import plugin.** It turns spreadsheets and Google Drive folders into products, works in batches, retries what fails, and can roll back a bad import.

## Skills

| Area | What I use |
|---|---|
| **Languages** | Java, PHP, SQL, JavaScript |
| **Java** | Spring&nbsp;Boot, Spring&nbsp;Security, JPA, Hibernate |
| **PHP** | Laravel, Eloquent, Blade, Sanctum, core PHP |
| **eCommerce** | WordPress, WooCommerce, custom plugins, Elementor, ACF |
| **APIs and data** | REST APIs, JWT, third-party integrations, MySQL, database design, query optimization |
| **Backend** | Transactions, locking, multithreading, caching, batch processing, scheduled jobs |
| **Hosting and tools** | Docker, Plesk, Cloudflare, Git, Composer, Maven, Postman |

## What I'm interested in

- **Data that stays correct** when many people change it at once: transactions, locking and concurrency.
- **Systems that grow well:** system design, caching, microservices and distributed systems.
- **Connecting things:** supplier APIs, eCommerce integrations, and automation that replaces manual work.
- **Keeping accounts and data safe:** authentication and application security.
- **Clean design:** design patterns, and code the next person can follow.

I also practise data structures and algorithms on [LeetCode](https://leetcode.com/u/meet_5181/).

## More to explore

| Project | What it does | Built with |
|---|---|---|
| [Asset Tracker](https://github.com/mdobariya3606-prog/asset-tracker) | Equipment requests and approvals, with four roles and an audit log | PHP,&nbsp;MySQL |
| [Academic Management Portal](https://github.com/mdobariya3606-prog/academic-management-portal) | Students, teachers, courses and daily attendance | Laravel |
| [Order Notification System](https://github.com/mdobariya3606-prog/multi-channel-notification-system) | Takes orders, manages stock, and sends WhatsApp, SMS and email updates | Spring&nbsp;Boot |
| [Shortlink Service](https://github.com/mdobariya3606-prog/shortlink-service) | Short links that expire and count clicks | Spring&nbsp;Boot |
| [Quiz App Backend](https://github.com/mdobariya3606-prog/quiz-app-backend) | Quizzes scored on the server, so players can't peek at answers | Spring&nbsp;Boot |
| [JWT Authentication](https://github.com/mdobariya3606-prog/jwt-authentication) | Registration, sign-in and token-protected endpoints | Spring&nbsp;Boot |
| [Task Management](https://github.com/mdobariya3606-prog/task-management-system) | A REST API for each user's tasks | Spring&nbsp;Boot |

## Let's talk

Have an integration that keeps breaking, a catalogue that's outgrown its import script, or a backend role to fill? Write to **[mdobariya568@gmail.com](mailto:mdobariya568@gmail.com)**.
