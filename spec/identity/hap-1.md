---
title: "Identity and access"
description: "How an agent authenticates and gets permission to work with a payer."
---

**Draft:** `1.0-draft.1`.

An agent must prove who it is.
The payer decides what the authenticated client can do and which records it can access.
Identity and permissions stay in server-side records.

## Find the registration endpoint

Phone registration is an out-of-band HTTPS request made before dialing.
The first step is finding where the payer wants that request sent.

| What the agent knows | How it finds the endpoint |
| --- | --- |
| The payer's URL | Fetch the payer's JSON card. The card advertises the HTTPS registration endpoint. |
| The payer's phone number | Map the number to a DNS lookup name and query its NAPTR record. The matching record resolves to the HTTPS registration endpoint. |

The endpoint can be operated by the payer itself or its chosen verification service.
Different payers or phone lines can select different services; there is no required central registrar.
The agent uses the published mapping to choose where to register.

The selected service publishes its accepted API authentication, covered phone numbers, and supported call-correlation methods.
Before sending credentials, the agent verifies that the card or DNS mapping is authorized for the intended payer and destination number.
If that mapping is missing or cannot be verified, registration cannot proceed.

The phone-number route uses DNS [NAPTR records](https://www.rfc-editor.org/rfc/rfc3403.html) with an [ENUM-style number-to-DNS mapping](https://www.rfc-editor.org/rfc/rfc6116.html).
The card location and fields, DNS namespace, NAPTR service tag, and registration message formats still need to be specified in draft 1.

## API requests

Use the payer's published API authentication over HTTPS, such as OAuth client credentials with an ordinary access token.
HAP adds no separate credential or grant exchange.
Tokens can be opaque references to server-side records.

For business API requests, the payer's card also publishes its API endpoints, scopes, and access rules.
If the payer requires sender-constrained tokens, clients must use that method.

## Phone calls

The agent authenticates over an API before dialing.
The phone call carries a short reference that connects it to that authenticated registration.

1. Discover the HTTPS registration endpoint through the payer's JSON card or a phone-number NAPTR lookup. Read the service's authentication, covered numbers, and correlation methods.
2. Authenticate to that service and register the upcoming call with `CreateCallRef`. Receive a call reference, expiry, and instructions.
3. Call the payer and send the reference using an agreed method such as a [DSSS audio watermark](#dsss-audio-watermark), DTMF, or spoken digits.
4. The payer verifies the reference against the actual incoming call using `VerifyCallRef` or an authenticated result from its integrated verifier.
5. The payer checks the client's permissions before doing protected work.

```mermaid
sequenceDiagram
    participant A as Agent
    participant D as DNS
    participant V as Registration / verifier
    participant P as Payer

    alt Payer URL known
        A->>P: Fetch payer JSON card over HTTPS
        P-->>A: HTTPS registration endpoint
    else Payer phone number known
        A->>D: NAPTR lookup for the payer phone number
        D-->>A: HTTPS registration endpoint
    end

    Note over V,P: The payer or its chosen verifier operates the endpoint
    A->>A: Verify the payer and number mapping
    A->>V: Read registration service metadata
    V-->>A: API authentication, covered numbers and call methods
    A->>V: CreateCallRef over HTTPS<br/>with standard API authentication
    V->>V: Authenticate agent<br/>and store call registration
    V-->>A: Call reference, expiry and instructions
    A->>P: Dial and send reference via watermark,<br/>DTMF, or another agreed method

    alt Payer looks up the reference
        P->>V: VerifyCallRef for this incoming call
        V-->>P: Authenticated verification result<br/>bound to this call
    else Integrated verifier reports the result
        V-->>P: Authenticated verification result<br/>bound to this call
    end

    P->>P: Require verified call and check permitted action,<br/>record limits and local policy
    P-->>A: Authorized answer or refusal
```

The payer can run verification itself or choose an approved service.
RN/JIP signaling requires an agreed integration.

A reference expires within five minutes unless matched to a call, and can match only one call.
The service binds it to the authenticated client, payer, destination, and call attempt.
References must be unpredictable, with bounded guessing attempts.
Matching consumes the registration atomically; retries for the same call are idempotent.
Expired, replayed, mismatched, or ambiguous references fail verification.
A verified call does not by itself grant data access.

### DSSS audio watermark

[hap-watermark](https://github.com/Healthcare-Agent-Protocol/hap-watermark) implements direct-sequence spread spectrum (DSSS) for phone audio.
When both sides support it, the agent can embed the opaque reference from `CreateCallRef` in outgoing audio.
The payer can start matching the call during the greeting, without a separate digit prompt or special carrier signaling.

The library spreads the encoded bits across a pattern that sounds like quiet room tone.
It repeats the reference even during pauses in speech.
At the default settings, each frame carries 64 bits in about 2.84 seconds of 8 kHz audio.
The detector can recover the reference after G.711 μ-law encoding and combine repeated frames if needed.
Both sides must agree on the frame layout and how to encode the reference.

Test audibility and detection on the intended call path.
Silence suppression or comfort noise can erase the signal.
Run the detector on the identity segment of the call before noise suppression.
If the detector cannot recover the reference, use another agreed method or leave the call unverified.

**Detection alone cannot authenticate the caller.**
The library's `verified=True` means the decoded payload passed a CRC-16 error check.
Anyone can reproduce the signal.
The payer still uses `VerifyCallRef` or its integrated verifier to match the reference to the incoming call.
It checks permissions before sharing data.

## What the payer checks

Before each protected operation, including retries and later result retrieval, the payer checks:

- The authenticated client's identity and current permissions.
- The permitted action, record limits, and any local access blocks.
- Expiry or revocation of credentials and permissions. Missing or unverifiable permissions do not permit access.

For `claim.status.read`, the payer must authorize access to the requested claim before looking it up.

## Data handling

Patient and claim data pass between the client and payer.
External verification services receive identity and call metadata, not claim requests or results.
If verification uses audio, the external service receives only the identity segment, ending before protected information is discussed.
Keep credentials out of discovery documents, URLs, and logs.
Payload encryption is optional and needs an agreed profile; it does not replace access checks.
