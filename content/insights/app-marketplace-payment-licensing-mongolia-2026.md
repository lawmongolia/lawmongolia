---
title: 'Payments inside a marketplace app: where Mongolian licensing risk begins'
description: 'A Mongolian fintech regulatory guide on merchant payments, marketplace settlement, customer balances, e-money and the legal roles of payment partners.'
author: itgel-galsanjamts
date: '2026-12-02'
updated: '2026-12-02'
category: Fintech and Payment Regulation
slug: app-marketplace-payment-licensing-mongolia-2026
lang: en
relatedServices:
  - fintech-financial-regulation
  - technology-digital-platforms
  - corporate-commercial
translation: app-tulbur-huleen-avah-zovshoorol-2026
draft: false
---

Adding a payment button to a mobile app can be straightforward engineering. Designing the flow of customer money behind that button is a regulatory decision. Once a platform begins receiving, holding or directing funds for multiple merchants, the legal analysis is different from that of a business simply accepting payment for its own goods.

This distinction matters to Mongolian marketplaces, delivery platforms, service aggregators, subscription businesses and fintech founders. A bank integration does not automatically make every activity lawful, but displaying a payment option does not automatically make a merchant a licensed payment service provider either. **The actual roles and movement of funds matter more than the user interface.**

## Three interfaces that look alike but operate differently

Consider three illustrative business models.

**A retailer selling its own products.** The customer orders goods from the retailer and pays through a bank or authorised payment provider. The retailer receives the sale proceeds. The firm may be acting as a merchant, while a regulated partner performs payment functions. The contracts and actual flow of money must substantiate that role.

**A marketplace collecting on behalf of many sellers.** Customer payments arrive in an account controlled by the platform, which deducts its commission and distributes the balance to individual merchants. This model introduces questions about receipt of third-party funds, transfer authority, settlement timing and who owes money to whom. It requires a more careful classification against payment-services regulation.

**An app holding customer balances.** Users top up accounts and later spend stored value with participating third-party merchants. Here the central questions include whether value is electronically stored, backed by funds, accepted by third parties and convertible into cash. Depending on the features, e-money rules may become relevant.

These examples are not definitive licensing classifications. Even small changes to the business model, allocation of funds or contractual rights can alter the legal conclusion.

## What Mongolia's National Payment System Law actually requires

[Article 10.1 of the National Payment System Law](https://legalinfo.mn/mn/detail?lawId=12668&type=2) identifies distinct licences and permissions overseen by the Bank of Mongolia. They include payment services, related activities, payment systems, payment instruments, money remittances, electronic fund transfers and issuance of electronic money. These are not interchangeable permissions covered by a generic 'fintech licence'.

[Article 16.1](https://legalinfo.mn/mn/detail?lawId=12668&type=2) prohibits the unauthorised performance of activities for which relevant permission is required. It does **not** mean that every e-commerce business using a bank's checkout must obtain every payment licence. The first step is to establish what the app operator itself does, what a regulated financial institution does and whether a separate activity has been introduced between them.

A platform should examine whether it is merely providing a technical interface, acting as a merchant, receiving and transferring funds for others, operating a payment-related system or undertaking a regulated agent function. Describing a service as 'software only' does not settle that question if the actual conduct and contracts say otherwise.

## A 'wallet' label does not itself determine whether something is e-money

[Article 35.2 of the National Payment System Law](https://legalinfo.mn/mn/detail?lawId=12668&type=2) describes characteristics that electronic money must possess together. The value must be stored electronically, backed by monetary funds, accepted for payment by a third party beyond the issuer and its customer, and freely convertible between electronic money and monetary funds.

A loyalty point, prepaid access to the operator's own service, a book-entry merchant credit and a general-purpose stored-value wallet can look similar on a phone screen while creating materially different legal obligations. The treatment depends on how the value is acquired, redeemed and accepted, and on whose obligation the balance represents.

When credit products are added, separate lending, disclosures and safeguarding questions arise. In particular, the statutory e-money framework should not be confused with a general financing source for the issuer's lending business. Product design should make these distinctions before customers are invited to deposit money.

## The most important evidence is the settlement flow

Map a typical transaction from start to finish: customer instruction, account debited, receiving entity, any temporary holding of funds, commission deduction, refund rights, merchant payout and final reconciliation. Then annotate each participant with its legal capacity and licences.

This often exposes an inconsistency between commercial agreements. A merchant agreement might say the platform is only an intermediary while the settlement instructions give the platform complete discretion over third-party money. A banking contract might place chargeback risk on one party while the consumer terms promise refunds from another. Those discrepancies are not resolved by changing a few definitions.

The [Bank of Mongolia's Payment System Regulation](https://legalinfo.mn/mn/detail?lawId=16759495194421) addresses contractual arrangements involving payment service providers, merchants, agents and outsourcing service providers. The applicable role and obligations must be established for the specific arrangement rather than inferred from a general label.

## Six questions to answer before launch

1. Which entity legally receives customer funds at each stage?
2. Does the platform ever hold, control, transfer or owe money to a third-party merchant?
3. Who bears a refund, failed settlement, reversal or chargeback?
4. What exactly is stored in any in-app balance, and where may it be spent?
5. Which licensed institution performs the regulated service, and what does its contract actually authorise?
6. Do the agreements, operational logs, customer terms and accounting treatment tell the same story?

The business should also consider personal data, cybersecurity, anti-money laundering obligations where applicable and the allocation of compliance responsibility. Those questions are most efficient to answer alongside product architecture, not in a rushed compliance review immediately before launch.

A well-prepared legal assessment begins with a money-flow diagram and a transaction-by-transaction responsibility table. It should result in a clear description of which activities can be performed under the proposed arrangement, which require separate authorisation and which features should be redesigned.

LawMongolia provides [fintech and financial regulatory advice](/services/fintech-financial-regulation) and [technology contract support](/services/technology-digital-platforms) for companies building payment-enabled platforms. Businesses can [request a review of their proposed payment flow](/contact) before committing to a launch structure.

*This article is general regulatory information, not a licence determination for a particular marketplace or wallet. A reliable conclusion requires examination of the operating model, contractual rights, existing permissions and current Bank of Mongolia regulations.*
