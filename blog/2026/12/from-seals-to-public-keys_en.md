---
title: "From Seals to Public Keys — The Past and Future of Proving Who We Are"
description: "How we've proved who we are over the centuries, and what it would take to build a digital identity that lasts a lifetime."
aiGenerated: "translate"
pubDate: 2026-12-12
tags: ["digital-identity", "cryptography", "privacy", "decentralization"]
---

A thousand years ago, if I wanted a friend in a distant town to know that a letter really came from me, I might have stamped it with a seal bearing my name.

A hundred years ago, if I wanted to prove who I was to a stranger, I might have shown them a government-issued ID.

Today I can generate a key pair and sign the letter with my private key. As long as my friend already knows which public key is mine, they can verify the signature themselves and check whether anyone has tampered with the letter.

All three have to do with some very old questions.

- How do I prove I am who I say I am?
- How do I show that I approved a particular statement or action?
- How can someone else credibly vouch for my identity and my attributes?
- How much of my identity do I have to reveal to earn someone's trust?
- When the technology I use to prove my identity fails, how do I show that I'm still the same person?

A while ago I built [Soul-DID](https://github.com/SoraShu/Soul-DID), a decentralized identity system based on blockchain technology and public key cryptography. Revisiting that project, I gradually came to realize how far the question of digital identity extends beyond computer science.

We've spent thousands of years trying to work out the relationship between identity, trust, and power. The question has followed us into the information age.

---

## Before Identity Documents

In a small enough community where everyone knows everyone else, nobody needs to carry ID. Your identity lives in other people's memories. They know your name, what you look like, who your relatives are, where you live, and what you've done. Draw the community as a graph and each person becomes a node. The edges tell you who knows and trusts whom. The whole network holds the information that might otherwise sit in a central database.

```
       A
      / \
     B   C
      \ /
       D
```

Say I'm A and I'm writing to D for the first time. D has never met me but can ask B and C about me separately. Whether D trusts their judgment is another matter. This reminds me of the web of trust in modern cryptography.

The trouble is getting that trust to travel beyond the circle of people who know you. If I leave my village for an unfamiliar city hundreds of kilometers away, I can hardly take everyone who knows me along for the trip. I need something I can carry that lets me draw on their trust even when they're nowhere around.

## How Trust Took Physical Form in Ancient China

### Personal Seals as an Early Form of Signing

[Seals in ancient China](https://www.dpm.org.cn/collection/seals/p/18.html) fell into two broad categories, official and personal. The personal ones interest me most. A seal carved with someone's name could identify that person on a letter or document, or in any setting where they needed to put their reputation behind their word. There's a rough parallel with digital signatures today.

| Personal seals | Public key cryptography |
|---|---|
| The seal itself | A private key |
| A known sample of the seal's impression | A public key for verifying signatures |
| Stamping a document | Signing a message |
| Comparing impressions | Verifying a signature |
| Keeping the seal safe | Managing private keys |
| Theft of the seal | Compromise of a private key |
| Replacing the seal | Key rotation |
| Canceling a registered impression | Key revocation |

There's an obvious limit to the analogy. Suppose I write to a friend promising to lend them a hundred taels of silver and stamp my name at the bottom of the letter. Someone changes a single Chinese character from 百 (hundred) to 千 (thousand). What happens to the impression at the bottom of the page?

The impression depends mainly on the seal $S$ itself. When I use a private key $sk$ to sign a letter $m$, the contents of the letter enter into the calculation too. In simplified form, the two operations look like this.

$$
\begin{aligned}
s &\leftarrow \operatorname{Seal}(S)\\
\sigma &\leftarrow \operatorname{Sign}(sk,m)
\end{aligned}
$$

Change even that one character in the letter and the original digital signature will fail to verify.

People did find ways to tie a seal more closely to a document. They sealed letters shut and stamped across the seams between sheets. Both made tampering easier to detect, though much still depended on the physical materials and the examiner's skill.

Even so, the personal seal served a purpose that helps explain the appeal of digital signatures thousands of years later.

**I can put my own name and reputation behind a statement and give others a way to tell that it came from me and that I meant to sign it.**

### Official Seals, Tallies, and Proof of Authority

Official seals, tiger and fish tallies, and even some ornaments people wore could signify rank, office, or a power someone had been granted.

An official leaving office might have to return the official seal so a successor could use it. The seal went with the office and the powers it carried.

One of the key questions a tiger tally helped answer was “Do you have the authority to mobilize troops?” You can already see the distinction between identity and permission.

In the language of computer security, a seal that changes hands with the office brings to mind role-based access control (RBAC). Presenting a tally to exercise a particular power reminds me of capabilities and delegation.

### Travel Permits and the Authority Behind Them

Another family of credentials included travel documents in the Qin and Han dynasties, the *guosuo* of the Tang dynasty, and the *luyin* of the Ming.

An authority would issue a document attesting to the bearer's identity or right to travel. An official seal was one way to show whose authority stood behind it.

Take Shi Randian, a merchant who did business in Guazhou during the Tang dynasty. When he was ready to head back to Anxi, he applied to the local authorities in Guazhou for a [*guosuo*](https://www.jinshasitemuseum.com/seardetail/4462). You can still see the red impressions of the seals of Guazhou, Shazhou, and Yizhou on the document. Here's who did what on that journey.

```text
       Issuer
  Guazhou authorities
          │
    Issue a permit
          │
          ▼
       Holder
     Shi Randian
          │
   Present the permit
          │
          ▼
      Verifier
  Checkpoint official
```

The resemblance to the three roles in today's verifiable credentials (VCs) is striking. We have an issuer, a holder, and a verifier.

Even an official who recognized the seal still had to work out whether the traveler standing there was entitled to use the permit. In [a case recounted in the *Taiping Yulan*](https://www.jiangmen.gov.cn/bmpd/jmswhgdlytyj/zwgk/gzdt/content/post_3137189.html), a man named Zhao Li borrowed someone else's *guosuo* to go to Luoyang for medical treatment. He got through on the way there. He was caught on the way back.

**Credentials let trust travel across distances and beyond the circle of people we know.** “Is this credential genuine?” and “Is the person presenting it entitled to use it?” are still two separate questions.

By this point in the story, we can already see two ways of establishing trust operating side by side.

| Aspect | Signing on your own behalf | Third-party attestation |
|---|---|---|
| Examples | Personal seals | Official seals, travel permits, government documents |
| Who controls it | The individual | An authority |
| What it establishes | Who made a statement or authorized an action | Identity, an attribute, or a grant of authority |
| Modern equivalents | Digital signatures | Digital certificates, verifiable credentials |

## How Governments Standardized Identity Documents

Industrialization, greater mobility, the spread of photography, and the growth of modern government bureaucracies all helped make identity documents more uniform. After World War I, a series of passport conferences organized by the League of Nations in the 1920s helped establish international standards for modern passports. Population registers, ID numbers, photographs, fingerprints, and security printing also gave governments the means to establish and manage legal identities on a much larger scale.

The most consequential change went beyond replacing seals and assorted papers with standardized documents. Governments gradually became the main authorities responsible for recording and attesting to legal identity. A single administrative system could confirm someone's name, nationality, and date of birth. That gave people a way to establish trust among strangers far from home.

The technology available to individuals for signing documents seems to have made much less progress. Governments could draw on security printing, photographs, and official records to issue IDs that others had good reason to trust. Ordinary people still relied largely on handwritten signatures, personal seals, notarization, or witnesses to show that they'd signed a document.

Traditional signatures could of course carry legal weight, and personal seals survived well into the modern era. Japan still has an official system for [registering personal seals and issuing certificates of registration](https://www.city.yokohama.lg.jp/lang/residents/living-guide/notification/inkan-register.html). A seal registered this way is known as a *jitsuin*.

Here's what stands out to me.

**We standardized identity documents long before we gave ordinary people a widely available, highly reliable way to sign things for themselves.**

That gap persisted for a long time.

## How Online Platforms Came to Manage Our Identities

When the internet caught on, public key cryptography didn't immediately take over the business of proving who we were. What we got first was the online account.

An internet account can be simply abstracted as:

$$
Account=(Identifier,Credential,History)
$$

Here, the _Identifier_ serves as the account identifier, the _Credential_ acts as the proof used for authentication, and the _History_ represents the record of behaviors accumulated by the account over time.

In the early days of the internet, my online identity could be quite independent of my legal identity. I could have accounts on forums, in games, with email providers, and in all sorts of other communities without ever telling anyone my real name. Even under a pseudonym, I could build a reputation over time and become someone others would recognize from one encounter to the next.

For the most part, though, platforms controlled how we established and managed those identities. They assigned account identifiers, checked login credentials, and had the power to suspend or close accounts. As single sign-on caught on, some of the larger platforms also became identity providers (IdPs) for other services. [OpenID Connect](https://openid.net/specs/openid-connect-core-1_0.html), for instance, adds authentication to the OAuth 2.0 authorization framework.

If I use the same platform account to sign in to several websites, each site can tell that the platform has authenticated me. Whether any of them learns my real name is a separate matter. Governments have largely retained control over legal identity, while commercial platforms manage a great many of our online accounts.

### When Digital and Legal Identities Meet Again

As more of our banking, shopping, social lives, and even public services moved online, digital and legal identities began to converge again. Many services started requiring real-name verification to prevent fraud, meet regulatory requirements, and establish who was responsible when something went wrong.

In China, for example, Article 26 of the Cybersecurity Law of the People's Republic of China requires network operators to ask users for their real identity information when providing services such as internet access, domain name registration, online publishing, and instant messaging.

One common approach is to check whether three pieces of information match. A platform might ask for either of these combinations.

- A name, a national ID number, and a mobile phone number
- A name, a national ID number, and a bank card number

The platform collects those details and checks them against the relevant records, either directly or through a verification service.

There's a problem here. Names, ID numbers, and phone numbers are attributes or identifiers. They make poor authentication secrets. A match tells the platform that the three details go together in a particular set of records. It still has to establish whether the person at the keyboard is the person in those records. That's often where a code sent by text message, facial verification, or some other form of authentication comes in.

There's another obvious problem. Every time I sign up for a platform that does this check, I have to hand over the same set of sensitive details all over again. If my password leaks, I can change it. I'm going to have a much harder time doing that with my national ID number.

There's a certain irony to the design.

**To prove who we are, we keep making and distributing copies of the very information we're trying to protect.**

## What If Platforms Only Got the Result?

How much information does a platform actually need to verify someone's identity?

Suppose all it needs to know is whether someone has a verified legal identity. A result it can trust would do. It may have no use for the person's real name, national ID number, or other personal details.

On July 15, 2025, China's *Measures for the Administration of the National Online Identity Authentication Public Service* took effect. Individuals can choose to apply for an online ID number and a digital identity credential. Under Article 8, when a platform has a legal duty to verify a user's identity but no need to retain information from their official ID, the public service must provide only the verification result.

Conventional real-name verification

```text
User ── Full ID details ──> Platform
                               │
                        Request a check
                               │
                               ▼
                       Official records
```

Verification through the national service

```text
User ── ID check ──> Public service
                           │
                   Verification result
                           │
                           ▼
                        Platform
```

The most tangible difference for me is that a platform can say “This user passed a real-name check” without ever learning my national ID number. That's data minimization in practice.

There's an important qualification. Some laws or administrative regulations do require a platform to obtain and retain information from a user's official ID. Under the same article, once the user has authorized the disclosure or given separate consent, the public service must limit what it provides to the minimum necessary.

### Centralization and Privacy Are Separate Questions

A shared authentication service can reduce the number of platforms that receive sensitive data. That gives those platforms fewer opportunities to leak it. How easily someone can track my activity is a different question.

If every platform sends its authentication requests through the same identity provider, the provider may be in a position to observe my sign-ins across platforms. And if every platform gets the same identifier for me, the platforms may be able to link my activities even if none of them knows my real name.

So when I try to assess how well an identity system protects privacy, I like to ask several questions separately.

| Property | Question |
|---|---|
| Confidentiality | Can unauthorized parties see my identity data? |
| Data minimization | Do I disclose only what's necessary? |
| Unlinkability | Can someone link the identities I use in different settings? |
| Unobservability | Can a third party see when I use my identity? |
| User control | Do I get to decide how my credentials are used? |

A centralized system can do an excellent job of minimizing disclosure. A decentralized system can offer very little privacy if it records everything on a public ledger.

### A Different Identifier for Each Platform

An identity provider can make it harder to link a user's accounts across platforms by issuing pairwise pseudonymous identifiers (PPIs).

Here's a simplified example. Let $u$ be the provider's internal identifier for a user and $p_i$ its identifier for platform $i$. The provider can use a secret key $K$ it holds to derive an identifier specific to that user and platform.

$$
\mathrm{ID}_i = \operatorname{HMAC}(K,\operatorname{Encode}(u,p_i))
$$

The encoding function $\operatorname{Encode}$ has to make it unambiguous where one field ends and the other begins.

I now have three different identifiers on platforms A, B, and C, each stable on its own platform. Each platform can recognize me when I return. Comparing identifiers alone tells them very little about what I do elsewhere. The provider can still derive all three identifiers, of course, and other attributes might give the platforms a way to link the accounts again. Still, the design separates two requirements we often take for granted as a pair.

**A system can identify me uniquely without requiring me to use the same identifier everywhere I go.**

## What Public Key Cryptography Gives Back to Individuals

Modern public key cryptography gives each of us a new ability.

I can generate my own key pair.

$$
(sk,pk)\leftarrow\operatorname{KeyGen}()
$$

I can use the private key to sign any message.

$$
\sigma\leftarrow\operatorname{Sign}(sk,m)
$$

Anyone with the right public key can independently verify the signature.

$$
\operatorname{Verify}(pk,m,\sigma)=\mathrm{true}
$$

My private key stays with me throughout, and I don't need an authority on hand every time I sign something.

Thousands of years on, there's an echo of the personal seal here. Once again, I have a tool I can use on my own to sign a statement, and a stranger can check its authenticity and integrity.

Back to that letter. Suppose my friend has never seen my public key before. Inside the envelope they find a slip of paper that says “Here's my public key.” How reassured should they be when the signature checks out? Anyone can generate a key pair and put my name on the letter. All my friend has established so far is that the signature on this message verifies under the enclosed key. That leaves several questions open.

- Does that public key actually belong to me?
- Has anyone else gotten hold of the private key and used it?
- Did I actually intend to sign?
- Am I a citizen of a particular country, or do I hold a particular degree?

Signing something myself and getting a third party to vouch for me are still two different things.

Traditional public key infrastructure (PKI) offers one way to address the first question. A certificate authority (CA) checks the relevant information and puts an identifier, such as a name or domain name, alongside the public key in a certificate. The CA signs those details with its own private key. Let $T_A$ be the part of the certificate to be signed and $\sigma_{\mathrm{CA}}$ the CA's signature over it.

$$
\begin{aligned}
T_A &= (\mathrm{ID}_A,pk_A,\ldots)\\
\sigma_{\mathrm{CA}} &\leftarrow \operatorname{Sign}(sk_{\mathrm{CA}},T_A)
\end{aligned}
$$

If the certificate chain leads back to a root certificate my friend already trusts, they have a basis for checking whose key it is.

In that sense a digital certificate and a document bearing an official seal rely on much the same arrangement of trust. Cryptography gives us stronger tools both for signing on our own behalf and for obtaining an authority's endorsement.

## Who Controls My Identity and Who Vouches for Me?

Soul-DID, the project I mentioned at the start, runs on Ethereum-compatible blockchains. I used a soulbound token that can't be transferred directly to represent a user's decentralized identifier (DID). Users can authenticate with a separate DID key, and trusted issuers can issue them verifiable credentials.

I wrote a restriction into the [contract](https://github.com/SoraShu/Soul-DID/blob/main/src/SoulboundDID.sol) that lets each wallet address register just one DID. The same person can have several wallet addresses, though. There's quite a gap between “one DID per address” and “one DID per person.”

I was curious about how to register an identity on a blockchain, but there was a bigger question behind the project.

**Does the institution that vouches for who I am in the physical world also have to create and control my digital identity?**

In some traditional identity systems, a single institution creates the identifier, checks the information, issues the credential, and manages its status. Suppose we give individuals the power to create and control their own identifiers. Who should do the rest?

One institution manages everything

```text
Issuing authority
   │
   ├── Creates an identifier
   ├── Checks identity details
   ├── Issues a credential
   └── Manages its status
              │
              ▼
          Individual
```

I control my identifier and others vouch for specific facts

```text
I create and control my digital identity
                   ▲
                   │
Government ───── Citizenship
University ───── Degree
Bank ─────────── Creditworthiness
Employer ─────── Employment
Other people ─── Personal relationships
```

In the decentralized identity system I have in mind, I can set up my own digital identifier. Different institutions can then attest to the facts they're qualified to verify. A government can confirm that I'm a citizen. A university can confirm that I earned a degree there. Neither needs control of my identifier to do that.

### Who Decides Whom to Trust?

Soul-DID keeps an [Issuer Registry](https://github.com/SoraShu/Soul-DID/blob/main/src/IssuerRegistry.sol) of trusted credential issuers. Who gets to manage the registry? Who decides which institutions deserve our trust?

In the current implementation, that power belongs to accounts with the administrator role. It brings up a fundamental issue with decentralized identity systems.

**Even when identity registration and data storage are decentralized, control over trust policy can still be centralized.**

A smart contract can check which address in the registry matches the signature on a credential. Someone still has to decide who controls that address and whether they're qualified to issue that kind of credential.

I doubt a more general identity system would need a single global list of issuers trusted for every purpose. Different verifiers could set their own policies according to their needs. I'd like to be able to say what I trust an issuer *for*. A single global Boolean can't express that.

## From “Who Are You?” to “Do You Qualify?”

The traditional way to prove something about yourself often starts with revealing who you are.

Say a shopkeeper needs to check whether the person at the counter is at least 18. The customer hands over an ID with their name, ID number, date of birth, and photograph on it. The age requirement boils down to a single true-or-false proposition.

$$
\operatorname{Age}(\mathrm{Person})\geq 18
$$

The shopkeeper might also want to check the photograph in case the customer has borrowed someone else's ID. Even then, there's no reason to write down the customer's name and ID number.

In Soul-DID I implemented a verifier called [AgeOver18Verifier](https://github.com/SoraShu/Soul-DID/blob/main/src/verifiers/AgeOver18Verifier.sol). One detail I find interesting is that the field for additional credential data *has to be empty*. The issuer checks the person's age off-chain. The [contract](https://github.com/SoraShu/Soul-DID/blob/main/src/verifiers/BaseVCVerifier.sol) verifies the issuer's signature on the claim that the person associated with this DID is at least 18. Their date of birth never needs to go on-chain.

Anyone can still look up the verification result on the blockchain and see which DID it belongs to. I've minimized the amount of attribute data disclosed, but the link to the identity is still public.

Zero-knowledge proofs (ZKPs) give us another option. Suppose an issuer gives me a credential containing my date of birth just once. With a protocol that supports the right kind of proof, I can show both that the issuer's signature is valid and that the date of birth on the credential meets whatever age requirement applies this time. The shopkeeper never learns my birthday, and the issuer doesn't have to issue a separate credential for every age limit.

| Use case | Conventional approach | What I could prove with less disclosure |
|---|---|---|
| Age check | Show my ID | I'm at least the required age |
| Job application | Submit my full academic record | I hold a particular degree |
| Financial services | Disclose my exact income | My income meets a threshold |
| Local services | Give my full home address | I live in the area served |
| Real-name verification | Give my name and ID number | I have a verified legal identity |
| Voting | Disclose my full identity | I'm eligible and haven't voted already |

A zero-knowledge proof alone guarantees neither anonymity nor unlinkability. It can't tell us whether a person has more than one identity in the system, either. All of that depends on the design of the protocol as a whole. What interests me here is the change in the question we ask.

**Before a system asks “Who are you?” it ought to ask “What do I actually need to know about you?”**

Some situations do call for the ability to trace an action back to a person. It's possible to design cryptographic mechanisms that let someone recover the link to a real-world identity under specific authorization conditions.

Holding someone accountable for an action is quite different from being able to track them all the time. Who should be allowed to recover that link? Under what conditions? Should several independent institutions have to agree? Cryptography alone has no answers to those questions.

## How Long Can We Trust Cryptography?

Suppose a university issues me a digital diploma today. I know the university's public key and can verify the signature right now. Will the same procedure convince someone else fifty years from now?

On December 5, 2026, OpenAI and Anthropic released a [joint statement](https://openai.com/index/joint-statement-recent-advances-cryptography/). While testing unreleased AI models, researchers at the two companies had independently found weaknesses in the mathematics underlying some of the cryptography in use today. Both companies called for a faster transition to post-quantum cryptography.

The statement explicitly says that the findings don't affect NIST's post-quantum standards. It doesn't name the algorithms involved. The statement alone gives us no grounds to conclude that anyone has found a practical way to break RSA-2048 or Ed25519.

Even setting that news aside, advances in quantum computing and mathematics have been giving us much the same warning for years.

**There's no absolute, permanent guarantee of security in modern public key cryptography.**

| Algorithm | Main mathematical basis for security |
|---|---|
| RSA | The RSA problem, closely related to factoring large integers |
| ECDSA | The elliptic curve discrete logarithm problem |
| Ed25519 | The elliptic curve discrete logarithm problem |
| SM2 | The elliptic curve discrete logarithm problem |
| ML-DSA | Hard problems on module lattices |
| SLH-DSA | Security assumptions about hash functions |

On a sufficiently powerful fault-tolerant quantum computer, Shor's algorithm would pose a fundamental threat to RSA and today's elliptic curve cryptosystems. Post-quantum algorithms are designed to withstand known classical and quantum attacks. Nobody can predict what new mathematical techniques we'll discover.

So whenever I hear “This algorithm is secure,” I want to ask a few more questions. What attack model are we assuming? How much computing power does the adversary have? How long do we need the algorithm to protect this particular piece of data?

In an ordinary communications system we can periodically change keys and algorithms. A person's identity may have to last nearly a century. We may need to verify a will, a degree certificate, a property record, or some other historical document for even longer.

**My identity may well have to outlive the algorithms I use to prove it.**

## The Problem of Time in Digital Signatures

Here's a thought experiment. In 2026 I use Ed25519 to sign a document $M$.

$$
\sigma \leftarrow \operatorname{Sign}_{\mathrm{Ed25519}}(sk,M)
$$

Suppose that by 2040 an attacker can forge Ed25519 signatures without knowing the private key. I've picked the dates and the algorithm purely for the sake of the example.

The attacker can write a different document $M'$ and produce a signature $\sigma'$ that also passes verification.

Anyone checking both signatures with my public key gets the same answer twice.

$$
\begin{aligned}
\operatorname{Verify}(pk,M,\sigma)&=\mathrm{true}\\
\operatorname{Verify}(pk,M',\sigma')&=\mathrm{true}
\end{aligned}
$$

Without other evidence, how can the verifier tell which document actually dates from 2026? The attacker can write “2026” at the bottom of the new document just as easily as I could on the original.

With encrypted communications, the familiar worry is that someone will save the ciphertext today and read it once the encryption is broken. That's “Harvest Now, Decrypt Later.” For digital signatures, I'd sum up the risk this way.

**Forge Later, Backdate Earlier.**

### Establishing When Evidence Existed

One option is to encode the original document and its signature together and hash the result while the signature algorithm is still secure.

$$
h=H(\operatorname{Encode}(M,\sigma))
$$

Suppose I send that digest to a trusted timestamping service in 2026 and keep the timestamp it gives me. I now have evidence that **the document and its signature both existed by the time recorded in the timestamp.** The timestamp alone can't tell anyone whether I signed at that very moment or several days earlier.

But the timestamp itself carries a digital signature. What happens when the algorithm used to sign it goes out of date too?

```text
2026 ── Original document and signature
  │
  ├──── Obtain a trusted timestamp
  │
2030 ── Renew with a new algorithm
  │
2035 ── Renew the evidence again
  │
2040 ── Original signing scheme fails
```

Even if the original signature algorithm is eventually broken, the historical evidence may still carry weight. That depends on whether we can still trust the chain of evidence and establish both whose key it was and what its status was at the time of signing.

[RFC 4998](https://www.rfc-editor.org/rfc/rfc4998.html) distinguishes two cases in long-term archiving. If we need to replace the algorithm used to sign a timestamp, we can apply a fresh timestamp to the old one. If the hash algorithm used to build the hash tree is also nearing the end of its useful life, we need to retrieve the original data and the existing evidence, recompute the hashes, and obtain a new timestamp.

**We have to renew the protection on the evidence while the original security assumptions still hold.** If I wait until 2040 to timestamp the two documents for the first time, I'm still no closer to knowing which one existed in 2026.

## From Algorithm Security to Cryptographic Agility

If every algorithm has a limited working life, tying an identity system permanently to any one of them seems unwise. Alongside the move to post-quantum cryptography, I'd also consider signing the same message several times using algorithms that rest on different mathematical assumptions.

Suppose I use three keys to sign the same message $M$.

$$
\begin{aligned}
\sigma_1 &\leftarrow \operatorname{Sign}_{\mathrm{Ed25519}}(sk_1,M)\\
\sigma_2 &\leftarrow \operatorname{Sign}_{\text{ML-DSA}}(sk_2,M)\\
\sigma_3 &\leftarrow \operatorname{Sign}_{\text{SLH-DSA}}(sk_3,M)
\end{aligned}
$$

For now I just want to compare verification thresholds. Assume all three public keys are reliably bound to the same identity, the main risks to the three algorithms are independent, and I've kept all three private keys safe. The equations leave out the protocol details. In practice, the signatures would also have to protect the choice of algorithms, the purpose of the signatures, and the verification threshold. Otherwise, someone might strip off a signature and persuade the verifier to accept a lower threshold.

| Signatures required | Minimum algorithms to break for a forgery | Most keys I can lose and still sign |
|---|---|---|
| 1 of 3 | 1 | 2 |
| 2 of 3 | 2 | 1 |
| 3 of 3 | 3 | 0 |

Under a 3-of-3 policy, as long as one algorithm holds up, an attacker can't put together all three signatures. The price I pay is that if I lose just one private key, I can't sign a new document that meets my own requirements either.

If a whole family of mathematical problems turns out to be easier than we thought, several elliptic curve standards might all be in trouble at once. Combining elliptic curve, lattice-based, and hash-based signatures gives us a better chance of spreading that risk.

Hybrid cryptography has limits, too. Algorithms can share underlying assumptions, and their implementations can share bugs. The choice also affects signature size, computational cost, the complexity of key management, and our options for recovery.

That's why I'm more interested in **cryptographic agility** than in finding an algorithm that will stay secure forever. I want an identity system that lets me change keys, migrate to new algorithms, retire verification methods I can no longer trust, and preserve old evidence, all while keeping my identity intact.

One easily overlooked detail is that a key migration is itself an action we need to authenticate. Once the old algorithm has been broken, a statement signed with the old key alone gives us little assurance that the new key belongs to the same person who used to control the identity.

We need to plan for algorithm migration from the outset, along with independent ways to recover an identity and more than one basis for trusting it.

## The Ship of Theseus and the Continuity of Identity

If my digital identity is permanently tied to one public key and I lose the corresponding private key, have I lost my identity too?

If I register my digital identity on a blockchain and that blockchain shuts down, do I cease to have that identity?

If all my digital credentials depend on an algorithm that's no longer secure, should that invalidate the relationships I've built and the record of what I've done?

The person behind all those records is still here.

I think a better identity system would draw a few distinctions.

- My **identity** is who I am and what makes me the same person over time.
- An **identifier** is a way to refer to that identity.
- A **credential** contains a verifiable claim about that identity.
- A **key** is a tool I use to authenticate myself and sign things.

Each should have a lifetime of its own.

| What we're keeping track of | How long it lasts or how it changes |
|---|---|
| Personal identity | A lifetime, with some records surviving the person's death |
| Identifiers | Can stay stable for years, and one person can have several |
| Identity attributes | Change as a person's circumstances change |
| Verifiable credentials | Can be issued, renewed, or revoked |
| Keys | Can be rotated, revoked, or recovered |
| Cryptographic algorithms | Become obsolete as technology advances |
| Underlying infrastructure | Can be migrated or replaced |

This brings me back to the thought experiment of the Ship of Theseus.

**If you gradually replace every part of a ship, is it still the same ship when you're done?**

Suppose we replace the keys, the cryptographic algorithms, the storage, the authentication mechanisms, and even the blockchain underlying a digital identity. What makes it the same identity after all that?

Maybe every part can change as long as we have credible evidence of continuity at each step.

I shouldn't have to keep the same public key for life. **An identity should be a history we can keep verifying.**

### What If I Lose All My Keys?

Suppose I lose every private key and every backup. Should there be some other way for me to recover my digital identity?

Keeping every third party out gives me a great deal of control. It also means that a single accident could wipe out my digital life for good. If I can get my identity back with the help of relatives, friends, a government, another trusted institution, or a recovery committee I chose in advance, we're relying on social relationships again.

I find that rather interesting.

We started out trusting people we knew. We went through seals, identity documents, online platforms, and cryptography, only to find that we might need to turn to the people we know to keep our digital identities going.

Perhaps cryptography can only give us ways to express and preserve trust. We still have to supply the trust ourselves.

## Rethinking the Identity Systems We Build

If I were starting over with Soul-DID, I'd be tempted to take it beyond registering identities on a blockchain. I'd like to build a more general infrastructure for trust that could preserve the continuity of an identity over the long haul.

I picture seven layers. Starting at the bottom, they'd handle identifiers and resolution, key rotation and algorithm migration, authentication and signing, attestations and credentials, privacy and presentation, historical evidence, and finally governance and trust policy.

![The seven layers of the proposed Soul-DID architecture, from identifier resolution to governance and trust policy.](./img/identity-layers_en.svg)

A blockchain could support some of these layers. I'd want to be able to replace it without taking the whole identity system down with it. And I'd be surprised if the move to post-quantum cryptography were the last algorithm migration we'd ever need.

Alongside decentralized identity, there's another goal I think is just as interesting to pursue. I'd call it *algorithm-independent identity*.

We'll always have to make some assumptions about the security of the cryptography we use. What I want is the freedom to revise those assumptions without breaking the continuity of anyone's identity.

Imagine that over the next hundred years RSA is broken, elliptic curve cryptography fails, and some lattice-based schemes fall too. Ethereum has long since shut down. Even the institutions that originally issued the credentials are gone. Could we still verify the documents someone signed, the degrees they earned, and the relationships they formed online back in 2026? If we can't, the digital identities we're building today may still have a long way to go before they can last a lifetime.

## A Few Closing Thoughts

Looking back at how people have proved who they are over the centuries, I keep noticing the same pattern. We've gradually learned to separate things we once assumed had to go together.

| What we've learned to separate | What that lets us do |
|---|---|
| Trust and location | Establish trust beyond the circle of people we know |
| Identity and its physical medium | Prove who we are without depending on a particular physical object |
| Control of an identity and an authority's endorsement | Control our own identifiers while institutions vouch for specific attributes |
| Verifying a fact and disclosing the underlying data | Prove what's needed while keeping other information private |
| Continuity of identity and the choice of cryptographic algorithm | Keep an identity across generations of keys and technology |

History took a much messier path than this table suggests. Technologies, institutions, and social needs kept shaping one another along the way.

We can mix centralized and decentralized approaches, and there's no need to do away with every authority. I'd much rather ask what we're relying on in each case, who controls it, who can verify it, and how we can restore trust when it breaks down.

In the identity system I'd like to have, I could establish and maintain my own digital identity, sign statements on my own behalf, obtain verifiable attestations from different people and institutions, and prove that I meet a particular requirement without giving away unrelated details.

I'd also want that identity to outlast individual algorithms, devices, institutions, and even the infrastructure underneath it all. People have been using seals for thousands of years. Modern public key cryptography has been around for barely half a century.

We already have ways of signing things that are harder to forge and easier to verify than an ancient seal. Have we built an identity system with anything like the staying power of the seal itself? I think that's a question worth pursuing.

---

## References and Further Reading

1. Sara Kalm, [*Standardizing Movements: The International Passport Conferences of the 1920s*](https://lucris.lub.lu.se/ws/portalfiles/portal/36018821/WP19_Kalm.pdf), 2017.
2. John Torpey, [*The Invention of the Passport: Surveillance, Citizenship and the State*](https://www.cambridge.org/core/books/the-invention-of-the-passport/92242092DFC0BEEDD5486AA7B858F91B).
3. [*Cybersecurity Law of the People's Republic of China*](https://sdca.miit.gov.cn/zwgk/fgbz/art/2026/art_4815dd4ec11d454783b83a91502a3cc7.html), Article 26.
4. [*Measures for the Administration of the National Online Identity Authentication Public Service*](https://www.cac.gov.cn/2025-05/23/c_1749711107835487.htm), Articles 4 and 8.
5. NIST SP 800-63-4, [*Digital Identity Guidelines*](https://doi.org/10.6028/NIST.SP.800-63-4).
6. NIST SP 800-63C-4, [*Digital Identity Guidelines: Federation and Assertions*](https://doi.org/10.6028/NIST.SP.800-63c-4).
7. W3C, [*Decentralized Identifiers (DIDs) v1.0*](https://www.w3.org/TR/did-core/).
8. W3C, [*Verifiable Credentials Data Model v2.0*](https://www.w3.org/TR/vc-data-model-2.0/).
9. ERC-5192, [*Minimal Soulbound NFTs*](https://eips.ethereum.org/EIPS/eip-5192).
10. NIST FIPS 204, [*Module-Lattice-Based Digital Signature Standard*](https://doi.org/10.6028/NIST.FIPS.204).
11. NIST FIPS 205, [*Stateless Hash-Based Digital Signature Standard*](https://doi.org/10.6028/NIST.FIPS.205).
12. IETF RFC 4998, [*Evidence Record Syntax (ERS)*](https://www.rfc-editor.org/rfc/rfc4998.html).
13. IETF RFC 9955, [*Hybrid Signature Spectrums*](https://www.rfc-editor.org/rfc/rfc9955.html).
14. OpenAI & Anthropic, [*Joint Statement from OpenAI and Anthropic on Recent Advances in Cryptography*](https://openai.com/index/joint-statement-recent-advances-cryptography/), December 5, 2026.
