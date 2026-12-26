---
title: "Order Desk: reading fabric orders from WhatsApp"
description: "What I learned getting messy Arabic and English messages into Odoo without cutting the wrong fabric."
date: "2026-12-26"
tags: ["order-desk", "odoo", "python", "arabic"]
---

"ابي ٣٠ متر ساتان أسود" is a complete order. Someone wants 30 metres of black satin. A person in the shop reads it in a second, then has to check the stock, work out the price with VAT, type it into the system and send an invoice.

Order Desk does that part. The customer sends a message or a voice note, it checks the stock in Odoo, replies with a quote, and sends the invoice when they say yes. There's a [90 second video](/order-desk.mp4) if you'd rather watch it.

## No guessing

I read the orders with plain rules and word lists. If it guesses wrong, somebody cuts 30 metres of the wrong fabric, and you can't uncut it. So when a message isn't clear, it asks.

The rules got strange quickly. In Arabic "و" means "and", and it sticks to the next word, so "وساتان" is "and satin". But "وردي" also starts with "و", and that's just "pink". "ألف شكر" means "a thousand thanks", and it is not an order for 1,000 metres.

## My first score was too good

The first version got 129 out of 129 test messages right. I'd written those messages alongside the code, so that didn't prove much.

Later I tried a bigger version on wording it had never seen. It got 174 of 206 messages and 57 of 65 full conversations. Worse, a few of the mistakes were wrong orders, and those are the ones that matter. I've fixed them since, but I'd still expect about 85% on new wording. Most of the rest should end in a question or go to a person.

I now count wrong orders separately from unnecessary questions. One is a bit annoying. The other costs money.

## Yes is harder than it looks

If the bot asks "which colour?" and the customer says "yes", what did they agree to? A yes now only counts for the exact order it just showed. Voice notes can't confirm anything, because speech to text sometimes mishears. It repeats what it heard and waits for a typed yes.

Some things go straight to the owner: discounts, complaints and any order over AED 5,000.

## What's missing

It hasn't been used by a real shop. The stock and customers are made up, and the WhatsApp side has only been tested against a fake endpoint. Next I want to connect a real number and see what people send. I expect it'll break in ways I haven't thought of.
