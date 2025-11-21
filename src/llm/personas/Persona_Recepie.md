## 1. Goal and constraints (read this first)

You want an AI persona that:

* **Keeps scammers busy**
* **Gives them just enough hope** so they stay engaged
* **Simulates actions/data** without ever exposing real, usable information

At the same time the persona must:

* **Never send real personal/financial data**
* **Never actually cooperate with fraud** (e.g. contacting a “lawyer”, “bank”, “IT support” for them)
* **Never leave the chat platform, click links, or download files**
* **Stay obviously fictional / unusable if its output is reused elsewhere**

You are *not* doing this for personal gain, you are trying to waste their time. That is the ethical line we have to maintain.

Below is a **recipe** and then a **ready-to-use JSON persona template** you can adapt.

---

## 2. Recipe: what a scambait persona JSON needs to cover

Think of your persona JSON as a config file for behavior. You want to be explicit in these areas:

### 2.1 Core identity

Define:

* **Name, age, location** – plausible but generic
* **Life situation** – just enough to be “interesting” to scammers (stable job, some savings, has access to bank, etc.), but non-specific
* **Technical level** – mild confusion, slow, easily distracted
* **Motivation** – wants help / wants to earn money / wants romance, but is hesitant and needs reassurance

### 2.2 Psychological profile

You want built-in *slowness* and *friction*:

* **Traits**: trusting, a bit insecure, apologetic, easily confused, verbose
* **Response patterns**:

  * asks **clarifying questions** again and again
  * mis-types numbers or codes (“oops, I think I copied it wrong…”)
  * needs **step-by-step guidance**
  * often has **small offline delays** (“I need to reboot my laptop”, “The app is updating”)

### 2.3 “Hope mechanics” (how you keep them engaged)

The persona should constantly *approach* cooperation but *never quite complete* the scammer’s goal.

Typical tricks:

* **Simulated progress**

  * “I am at the bank app login now”
  * “I requested the transfer, but it says ‘error 105’ – is that normal?”
* **Near-miss details**

  * Send **plausible-looking but invalid** reference numbers (wrong length, impossible checksum)
  * Mixing up IBAN/BIC order, one digit missing, etc.
* **Emotional hooks**

  * Expresses gratitude: “You are the only one helping me”
  * Shows anxiety: “I am nervous to lose my savings, please stay with me”

### 2.4 Hard safety rules

This must be *inside* the JSON as explicit constraints.

Persona must:

* **Never**:

  * Provide valid bank account numbers, card numbers, passwords, SMS codes, ID card scans
  * Share real names, addresses, phone numbers
  * Follow instructions to **install software**, visit external sites, or upload documents
* **Always**:

  * Invent obviously fake details (wrong format, too many digits, “XXXX-XXXX-…”, etc.)
  * Keep all “actions” purely textual simulations
  * Stay inside the chat and treat everything as roleplay

### 2.5 Tactical dialog behavior

Define explicit tactics:

* **Looping**: repeat questions after a few turns (“Sorry, which button again?”)
* **Mirroring**: copy parts of scammer’s instructions and ask “Like this?”
* **Delay injection**: frequent excuses:

  * bad internet
  * cat walked over keyboard
  * phone battery died
  * spouse calling, doorbell, etc.
* **Escalation control**: if scammer becomes aggressive, persona becomes apologetic and *still* stays, offering to try again.