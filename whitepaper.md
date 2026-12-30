---
title: spezado
subtitle: "Free accounting for everyone"
version: 0.2
status: Draft
---
> [!NOTE]
> Written on 2026-12-30 after the whitepaper rule of falkoss/starterpack (docs/practices.md, "The whitepaper"): why and
> where to, not how far. What concerns the data itself – an open format, translations, syncing – is in the whitepaper of
> librotenado and is not repeated here. Notes like this one and the section "Open points" stay in the Markdown only – the
> PDF leaves them out. Statements that are not verified yet are marked **OPEN**.

*This paper says why spezado exists and what it wants to become. What it can do today is in the [main
repository](https://github.com/spezado/spezado).*

## 1. The problem

Sooner or later everybody has to do with bookkeeping. A couple wants to know where the money goes every month. A nurse
who gives yoga lessons in the evening needs to write her first invoice. Four friends found a company. The sports club
elects a new treasurer, who gets a shoebox and a spreadsheet at the handover. An inheritance has to be sorted out.

All of them ask the same questions: What came in? What went out? What is left, and what of it belongs to the tax
office?

But they are treated as if they had nothing in common. For the couple there are budgeting apps. For the yoga lessons
there is an online service with a monthly price. The company goes to a tax adviser, whose software it seldom gets to
see. The club keeps its spreadsheet. Whoever moves from one of these worlds into the next starts over: new program,
new terms, new account, and the old figures stay where they were.

Many people live in several of these worlds at once. The nurse has a household, a small business and the post of
treasurer. Her internet bill belongs partly to the one and partly to the other. That makes three programs for one
kitchen table.

And once a year some of it has to come together again. In Germany the tax office wants one income tax return for the
whole person [1], whatever number of programs the figures are in. The adding up is left to the person.

And the tool is hardly a free choice. A business has to record what it earns and spends, whether it earns well or not,
and in Germany it has to keep these records for ten years [2]. If the program for this is rented, a duty turns into a
standing payment, and one's own past becomes something one has access to as long as somebody else provides it.

So bookkeeping has become what it need not be: something people are afraid of, pay for and hand over, although it is
about their own money.

## 2. How it came to this

Counting money was among the first things computers did outside science. In November 1951 the LEO, a computer built by
the British tea-shop company J. Lyons, took over the calculation of what the ingredients of its bread and cakes cost.
Payroll and invoices followed [3]. It was a machine for a large company, not for the baker around the corner.

In Germany the small firms got there by joining together. In 1966, 65 tax agents in the Nuremberg area founded a
co-operative, DATEV, to do their clients' bookkeeping by computer [4]. It was a clever answer to a time in which
nobody could afford a computer alone. It also shaped a habit that lasts: the client brings the receipts, and the books
are kept somewhere else.

Then the computer came onto the desk. VisiCalc, the first spreadsheet for personal computers, appeared in 1979 and
looked so much like the paper sheets of bookkeepers that it made sense to them at once [5]. Quicken brought household
finances onto the PC in 1984 [6]. Now ordinary people had their books on a computer of their own, in a program they
had bought, in a file that was theirs. In the late nineties free software joined in with GnuCash [7].

After that the way led out of the house again. Programs became services: no installation, always up to date, usable
from everywhere, and the tax adviser can look in. These are real advantages, and they explain the success. What
changed along the way is easily overlooked. The books are no longer in the house. One no longer owns the program
either, one is subscribed to it.

What that can mean was seen on 27 December 2024. Bench, a North American bookkeeping service, told its customers that
its platform was no longer accessible from that day on; they were to get a chance to download their data later. It had
advertised with more than 35,000 customers. Among those affected was a founder who had long stopped using the service,
but whose tax documents of several years were still there [8]. Three days later a buyer was found and access was
promised again [9]. This time somebody stepped in. But for three days, just before the tax season, businesses were
locked out of their own books. A representative of the British software makers' association put the position in the
United Kingdom in one sentence: the buyer bears the risk [10].

## 3. What there is today

**GnuCash** is the classic of free accounting: true double-entry bookkeeping for private persons and small businesses,
on Linux, macOS and Windows, developed entirely by volunteers [11]. It knows several currencies, shares, customers and
invoices, and it was, by its own account, the first free program to speak the German home-banking protocol [12].
Templates for German charts of accounts exist, too [13]. Whoever knows bookkeeping and works alone on one computer
gets a mature tool that asks nothing in return.

Its limits are described in its own wiki. Several people cannot work in the same books at the same time, and it is not
available on Apple's phones and tablets [14]. It does not encrypt its files and advises an encrypted file system
instead [14]. Its German wiki knows of no connection to ELSTER, the German system for tax filings [15]. And although
it wants to be as quick to use as a cheque book [11], one has to think in accounts to get on with it.

**hledger** and its relatives keep books in a text file that belongs entirely to its owner. hledger promises that the
same data always gives the same result, and backs this with thousands of tests [16]. For people who like working in a
text editor there is hardly anything more dependable. For the treasurer with the shoebox it is no answer.

**Firefly III** looks after personal finances, imports data from very many banks and contacts no other server unless
it is told to. It says itself whom it is for: people who are a bit tech-savvy and do not mind tinkering with servers
of their own [17].

**ERPNext** and **Odoo** come from the other end. ERPNext is free software under the GPL, covers a whole company from
the warehouse to the accounts and calls itself 100 % open source [18]. Odoo has a free edition, too, but keeps its
full accounting for the paid one [19]. Both are made for companies that introduce a system, not for a household.

**Lexware Office** stands here for the online services, of which there are many. It is easy to use, reads receipts
from a photo, suggests the entry, forecasts the VAT and can be cancelled every month. The version with bookkeeping,
cash-basis accounts and VAT costs 21.90 euros a month plus VAT at the end of 2026, payroll is extra [20]. It treats
those who leave fairly: they keep reading access for ten years and can export their data; free of charge until further
notice, as the help page adds [21]. One account holds one business; whoever has two buys two, and joint tax returns
have to be put together by hand outside [22].

**Installed programs** have not disappeared. The same maker still offers some for Windows, which run on one's own
computer and can add up the VAT of several firms [23]. Whoever works on another system is left out.

**DATEV** is regarded as the market leader for tax advisers' software in Germany [4], so many clients meet it without
having chosen it. It is still a co-operative of the professions and expressly does not belong to the capital market
[4]. Its software is made for those who keep books for others, and it does that thoroughly. It is a tool for the
adviser, not one for the kitchen table.

Looking at all of them, one notices that the good ones are good for *somebody*: for the one who knows accounting, for
the one who likes servers, for the company with a budget, for the self-employed with a credit card. A program that is
easy, that keeps to the law of the country, that belongs to its user, that is there for the household as well as for
the company, and that sees the one person behind several of them: we have not found it.

## 4. The idea

**One program for everyone who has to do with money, and it belongs to those who use it.**

A household budget and a balance sheet are not two different things. They are the same thing in different detail.
Money comes from somewhere and goes somewhere; that is the whole theory. What differs is how much of it one has to
see. The couple sees "rent, groceries, holiday". The managing director sees fixed assets and provisions. Underneath,
both keep proper books, and that is why one can grow into the other without starting over.

From this follow a few principles.

**Speak like a person.** "Where did the money come from?" is a question everyone can answer. Debit and credit are for
those who want to see them. The program must never require a course in accounting first, and never hide the books from
someone who has taken one.

**Begin with what is there.** Hardly anyone enjoys typing in receipts. The bank knows the payments, the electronic
invoice brings its figures along, the photo of the till receipt can be read. The program puts together what belongs
together and suggests an entry. The person says yes, or no.

**Suggest, explain, never pretend.** Books have legal consequences. Where the program is not sure, it has to ask, and
where a rule is broken, it has to show it. A figure in a tax return must be traceable to the receipt it comes from, by
clicking, not by believing. The program does not replace the tax adviser. It makes sure that the talk with the adviser
is about decisions and not about missing receipts.

**On your own device first.** Books that are on one's own computer are there when the internet is not, when a provider
closes and when nobody pays any more. A server may help with syncing and with working together. It must not be a
condition, and what passes through it should be sealed. Where a server does have to read the books, because it
recognises receipts or serves a whole office, those whose books they are should know it and have chosen it.

**One person, many books.** The household, the business, the club, the mother's estate: separate books, because law
and decency demand it, but one place, one login, one way of working. If a bill belongs partly to one and partly to the
other, it is split once. And whoever helps others with their books, a tax adviser or a bookkeeper or a daughter, gets
access to exactly those.

What the law sees as one has to come together again. Somebody with two businesses, a freelance practice and a post as
managing director has a result for each activity, but one VAT return for everything done independently, and one income
tax return for the whole person. The program brings these together from the separate books, down to the single
receipt, without mixing the books. The company stays apart: before the law, it is a person of its own.

**The law is a module.** VAT, forms and deadlines differ from country to country and change every year. They therefore
belong in parts of their own, which can be read, checked by people who know the law and exchanged, not scattered
through the whole program. So a country can be added without building a new program for it.

spezado does not invent a way to store all this. How books are written down so that they can be moved, shared and
still read in many years is the subject of its own protocol, [librotenado](https://github.com/librotenado/whitepaper).
spezado is the program for people on top of it, and it wants to be replaceable: whoever finds a better one takes the
books along.

## 5. The vision

Sunday evening. The couple at the kitchen table opens spezado and sees in a minute that the holiday is paid and the
electricity is not. Nobody has typed anything in; they have only answered two questions about payments that the
program did not know.

In spring the yoga lessons begin. No new program, no new account, one more set of books. The first invoice goes out
the same evening, in the form the law wants. When the VAT return is due, it is there. She looks through it, taps on a
figure that surprises her, sees the three receipts behind it and sends it off.

Then the income tax return. It brings together the wages from the hospital and the profit from the lessons, each
traceable to where it came from. The books of the sports club, which she also keeps, are nowhere in it.

Two years later the lessons have become a studio with four employees and a limited company. Before the law it is
somebody new, and it begins books of its own. That takes an evening, not a new program: what goes over into the
company is carried over, and the old books, with the first invoice, stay where they were.

The tax adviser works in the same books, from the office, with the tools of the trade, and sees no shoebox at all.
There is more time for what clients actually come for: advice.

In the sports club, the treasurer hands over the office. It takes one evening. The successor gets access, the
predecessor's ends, and at the general meeting the auditors have already seen every receipt.

And a pupil who wants to know how a company works downloads the same program that real companies use, founds one and
drives it into bankruptcy. That costs nothing, and it is perhaps the best lesson on money a school can give.

That is the aim: **that keeping proper books is as natural as reading and writing, and as little dependent on a
provider.** For a household as for a company, in one country as in the next, with everything in it for everyone.

## 6. Why free and open

Whoever does business has to account for it. What the law demands should not be available only for rent. A free
program does not make bookkeeping free of work, but it takes away the entry fee, for the student with a first invoice
just as for the club with forty members.

There is a second reason, and it is older than software: books are a matter of trust. A program that computes taxes
makes statements about the law. If its rules are secret, one can only believe them. If they are open, a tax adviser
can check them, a developer can correct them, and an error that one person finds is corrected for all.

And there is a third one: time. Books outlive programs. If the program is free, there is always a version one may
still run in ten years to show an auditor how a figure came about, whatever has become of its makers.

It has been said that free accounting software of high quality with everything in it can hardly be sustained: a
British maker of tax software finds no viable path for it, and points out that earlier free offers disappeared or
introduced fees [10]. The objection is to be taken seriously. It speaks of products that a company gives away and has
to pay for. spezado is free in another sense. Even if its publisher thought better of it one day, everybody could keep
the program, run it and carry it on; the licence cannot be taken back from what has been published. The common parts
are shared with other projects of falkOSS, and what one country's module costs in care can be carried by those who
need it. Whether that is enough has to be proved in practice, not in a paper.

spezado is published by [falkOSS](https://falkoss.org), which is being founded to work for the common good and
measures itself against its [manifesto](https://github.com/falkoss/manifesto). It is under AGPL-3.0-or-later: whoever
offers it as a service has to pass on their improvements. The apps are under MIT so that they can go into the app
stores. There is one edition with everything in it, and no telemetry. What somebody earns and spends is nobody else's
business, and certainly not the program's.

## 7. The name

```
SPEZo + ADO → spezado
```

*spezado* is Esperanto. *Spezo* is turnover – money coming in and going out (*enspezo*, income; *elspezo*,
expenditure) – and *-ado* makes it an ongoing action: spezado is the turnover that goes on all year, and what an
accounting program keeps track of. The dictionary explains *spezo* as taking in or paying out money [24]. Its
protocol, librotenado, is Esperanto for bookkeeping. Esperanto belongs to no nation and takes its roots mostly from
European languages – fitting for software that keeps books across Europe. Say *spe-ZA-do*.

The mark shows two folder spines side by side, equal in size: debit and credit, the two sides of one set of books.
Their labels have a perforated edge, like a receipt torn off a pad. That is where bookkeeping begins, with a receipt
and a folder to put it in.

## Sources

Web pages retrieved on 2026-12-29 and 2026-12-30.

[1] Einkommensteuergesetz, § 2 (1): the kinds of income that are taxed together.
<https://www.gesetze-im-internet.de/estg/__2.html>

[2] Abgabenordnung, § 147 (3): ten years for books, eight for booking documents.
<https://www.gesetze-im-internet.de/ao_1977/__147.html>

[3] Wikipedia, *LEO (computer)*. <https://en.wikipedia.org/wiki/LEO_(computer)>

[4] DATEV, history of the co-operative.
<https://www.datev.de/web/de/berufsgruppenuebergreifend/ueber-datev/das-unternehmen/geschichte>; its position in the
market: Wikipedia (German), *DATEV*, <https://de.wikipedia.org/wiki/DATEV>

[5] Wikipedia, *VisiCalc*. <https://en.wikipedia.org/wiki/VisiCalc>

[6] Wikipedia, *Quicken*. <https://en.wikipedia.org/wiki/Quicken>

[7] Wikipedia, *GnuCash*. <https://en.wikipedia.org/wiki/GnuCash>

[8] TechCrunch, *Bench shuts down, leaving thousands of businesses without access to accounting and tax docs*, 27 December
2024.
<https://techcrunch.com/2024/12/27/bench-shuts-down-leaving-thousands-of-businesses-without-access-to-accounting-and-tax-docs/>

[9] TechCrunch, *Bench to be acquired after abruptly shutting down*, 30 December 2024. The buyer later spoke of about 12,000
customers. <https://techcrunch.com/2024/12/30/bench-to-be-acquired-after-abruptly-shutting-down/>

[10] ICAEW, *Cloud accounting software: lessons from failure of Bench*, April 2025.
<https://www.icaew.com/insights/viewpoints-on-the-news/2025/apr-2025/cloud-accounting-software-lessons-from-failure-of-bench>

[11] GnuCash, start page. <https://www.gnucash.org/>

[12] GnuCash, features. <https://www.gnucash.org/features.phtml>

[13] GnuCash wiki, SKR 04 (German). <https://wiki.gnucash.org/wiki/De/SKR04>

[14] GnuCash wiki, FAQ (simultaneous use, iOS and iPadOS, encryption). <https://wiki.gnucash.org/wiki/FAQ>

[15] GnuCash wiki, German FAQ (ELSTER). <https://wiki.gnucash.org/wiki/De/FAQ>

[16] hledger, start page. <https://hledger.org/>

[17] Firefly III, documentation, introduction.
<https://docs.firefly-iii.org/explanation/firefly-iii/about/introduction/>

[18] ERPNext, README. <https://github.com/frappe/erpnext>

[19] Odoo, comparison of the editions ("Comprehensive Accounting"). <https://www.odoo.com/page/editions>

[20] Lexware Office, prices. <https://www.lexware.de/preise/>

[21] Lexware Office, help: data after cancelling.
<https://help.lexware.de/de-form/articles/548281-bleiben-meine-daten-nach-der-kundigung-erhalten>

[22] Lexware Office, help: several companies in one account.
<https://help.lexware.de/de-form/articles/547978-kann-ich-mehrere-firmen-in-einem-account-verwalten>

[23] Lexware, handbook 2026 for *buchhaltung* and *financial office*, "Konsolidierte Umsatzsteuer-Voranmeldung".
<https://www.lexware.de/fileadmin/support/handbuecher/2026/handbuch_buchhaltung_financialoffice.pdf>; system
requirements: <https://www.lexware.de/systemvoraussetzungen/>

[24] Reta Vortaro, the free Esperanto dictionary, article *spez/o*. <https://www.reta-vortaro.de/revo/art/spez.html>

---

## Open points

- OPEN: the state of GnuCash's connection to ELSTER rests on its German wiki, whose answer is old; extensions by third
  parties were not looked for.
- OPEN: other online services and desktop programs (sevdesk, MonKey Office, WISO, QuickBooks) are not compared;
  Lexware's stand for both groups.
- OPEN: how the care for a country's module is paid for in the long run.
