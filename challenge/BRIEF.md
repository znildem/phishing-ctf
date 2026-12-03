# Operation Lookalike

**Quillmarsh Logistics, Security Operations Center, Incident #QM-2026-1022**

> *"It's Monday morning. Three employees forwarded the same email to the help desk.
> It looks like it came from IT. It isn't from IT."*

## The situation

You are the on-call security analyst at **Quillmarsh Logistics**, a fictional freight
company whose real domain is `quillmarsh.test`.

Over three days, staff received emails from "IT Support" asking them to
**re-verify their accounts**. Nobody in IT sent them. The Security team believes an
attacker registered a domain that looks almost exactly like ours, and is using it to
steal employee logins.

Your job: **prove which domain is fake, track down the attacker's server, and recover
the evidence it is hiding.**

## Your evidence

Everything you start with is in the `challenge/` folder:

| File | What it is |
|---|---|
| `mail_gateway.log` | Every email the company received over three days |
| `passive_dns.csv` | Threat Intel's record of which IP address each domain has pointed to |

You are working from an analyst workstation inside the lab network `10.10.0.0/24`.
Choosing the right tools for each mission is part of the challenge.

## Your missions

### Mission 1: Unmask the impostor
Somewhere in the mail log, one sender is pretending to be Quillmarsh.

> **Clue:** Our name has thousands of possible evil twins: a letter dropped, two letters
> swapped, one letter replaced by something that *looks* the same. Comparing them by eye
> is hopeless. Let a machine list the twins, then see which one actually showed up.

### Mission 2: Follow the footprints
A domain is just a name. Somewhere, a real machine sits behind it.

> **Clue:** Threat Intel keeps a history of where domains have lived. Find out where the
> impostor points, and check *when* it first appeared. Legitimate businesses rarely
> register a domain two days before sending urgent account emails.

### Mission 3: Search the server
You have found the attacker's machine. Find out what it is running.

> **Clue:** The front door looks boring on purpose. Attackers rarely leave the
> interesting things where everyone looks first. Knock on **every** door, not just the
> common ones, and remember that developers sometimes leave notes browsers don't display.

### Mission 4: Follow the breadcrumbs
The attacker's service talks, if you ask the right questions.

> **Clue:** Read every response carefully. Each answer points to the next question.
> When the server offers to send you something, make sure you are **listening before it
> starts talking**.

### Mission 5: Put the pieces together
The evidence arrives broken into pieces, shuffled, and mixed with junk.

> **Clue:** Every piece carries a hint about where it belongs. Look closely at what is
> *different* between the packets, not just what is inside them. And be careful:
> not everything small is noise.

## What to submit

Record these as you go:

- [ ] The look-alike domain, and the technique used to make it look real
- [ ] The IP address of the attacker's server, and the date the domain first appeared
- [ ] The hidden service you found (port number)
- [ ] How you separated the real pieces from the junk, and how you put them in order
- [ ] **The flag**, in the format `QMCTF{...}`

## Rules of engagement

- Only scan and interact with systems inside the lab network `10.10.0.0/24`.
- Do not scan or contact any system outside the lab.
- The attacker's server can be asked to resend its data as many times as you need.

*Good hunting, analyst.*
