# Applied Cybersecurity Challenge Portfolio

A portfolio case study covering a series of authorised security challenges across web applications, network services, cryptography, file handling, memory safety and social engineering awareness.

The project documents how each weakness was identified, why it was exploitable, and which defensive controls would reduce the risk in a real system.

## Project overview

This project involved analysing several deliberately vulnerable services exposed through different ports in a controlled university lab environment.

The work focused on:

- reconnaissance and service identification;
- authentication weaknesses;
- weak password and recovery mechanisms;
- cryptographic key-management failures;
- file-service input validation;
- path traversal and null-byte handling;
- memory-safety failures;
- insecure session and cookie validation;
- SQL injection;
- information disclosure through error handling;
- social-engineering and process weaknesses;
- practical remediation recommendations.

> All testing was conducted in an authorised educational environment. Real service addresses, recovered flags, credentials and identifying assessment details should be removed before publishing the repository.

## Key skills demonstrated

- Web application security testing
- Network service interaction
- Python socket programming
- Pwntools-based client development
- Authentication and session analysis
- Cryptographic weakness assessment
- AES and SHA-256 usage analysis
- Path traversal and null-byte injection research
- Buffer-overflow and information-disclosure analysis
- SQL injection testing
- Secure error-handling review
- Social-engineering risk analysis
- Security remediation and defensive design
- Technical reporting with evidence

## Challenge areas

## 1. Weak credentials and password guessing

One web login relied on a predictable administrator username and a commonly used password.

The weakness was not a sophisticated cryptographic failure; it was poor credential hygiene combined with a lack of effective protection against repeated guesses.

### Security lessons

Recommended controls include:

- rate limiting;
- temporary account lockouts;
- breached-password and common-password checks;
- long passphrases;
- multi-factor authentication;
- login monitoring and anomaly detection.

This demonstrates how basic authentication weaknesses can undermine an otherwise functioning application.

## 2. Predictable cryptographic key generation

A network service derived an AES key by combining a known prefix with a small, guessable suffix and hashing the result with SHA-256.

Although SHA-256 itself is cryptographically strong, the input had very low entropy. The effective search space was small enough to enumerate.

The analysis process involved:

1. connecting to the service;
2. collecting the encrypted response;
3. generating candidate key strings;
4. hashing each candidate with SHA-256;
5. using the digest as an AES key;
6. decrypting with AES-ECB;
7. checking candidate plaintext for a known structure.

### Security lessons

- Cryptographic strength depends on key entropy, not only the chosen algorithm.
- Human-memorable secrets should not be converted directly into encryption keys.
- Key derivation should use a suitable password-based KDF when passwords are unavoidable.
- High-entropy keys should be generated using a cryptographically secure random source.
- AES-ECB should generally be avoided because it provides no semantic security across repeated blocks.
- Secrets should be stored and distributed using a dedicated key-management process.

## 3. Path traversal and null-byte handling

A custom file service accepted `LIST` and `FILE` commands with length-prefixed arguments.

The analysis identified two connected problems:

- insufficient path validation;
- inconsistent handling of embedded null bytes between validation logic and lower-level file APIs.

A directory-listing request first exposed the available files. A crafted file request then demonstrated how inconsistent string handling could bypass the intended path restrictions.

### Security lessons

Defensive measures include:

- rejecting embedded null bytes;
- canonicalising paths before validation;
- checking the final resolved path against an approved root directory;
- using allowlisted filenames or file identifiers;
- avoiding direct user control over filesystem paths;
- applying least-privilege permissions to the service account.

## 4. Buffer overflow and memory disclosure

An echo-style service accepted more input than its internal buffer could safely hold.

The service then returned data from a caller-controlled offset, allowing adjacent memory to be exposed.

This demonstrated two common classes of memory-safety failure:

- out-of-bounds writes;
- out-of-bounds reads.

### Security lessons

Recommended protections include:

- validating all lengths before copying;
- using size-aware APIs;
- rejecting oversized input;
- checking requested echo offsets and lengths;
- compiling with modern hardening features;
- using memory-safe languages for network-facing parsers where practical;
- testing with AddressSanitizer and fuzzing.

## 5. Information leakage through unhandled exceptions

A file service produced sensitive output when asked for a nonexistent resource.

The issue was not necessarily memory corruption. It was a failure in exception handling where an error path exposed information that should never have been returned to the client.

### Security lessons

- Catch expected file and parsing errors.
- Return generic, non-sensitive error messages.
- Keep diagnostic detail in server-side logs.
- Test negative and malformed-input paths.
- Ensure crash handlers do not expose secrets, stack traces or internal state.

## 6. Insecure client-side authentication state

A web application relied on a simple cookie value to represent administrative access.

Because the application trusted a client-controlled value without securely validating it against server-side session state, modifying the cookie was sufficient to reach a protected page.

### Security lessons

A secure design should use:

- random, high-entropy session identifiers;
- server-side session validation;
- signed and integrity-protected tokens where appropriate;
- `HttpOnly`, `Secure` and suitable `SameSite` cookie attributes;
- explicit server-side authorisation checks on every privileged request;
- session expiry and revocation.

## 7. SQL injection

A search page appeared to concatenate user input directly into an SQL query.

By breaking out of the quoted value and introducing a tautological condition, the query returned rows that should not have been exposed.

### Security lessons

The primary defence is parameterised queries.

Additional controls include:

- prepared statements;
- typed input validation;
- least-privilege database accounts;
- limiting returned fields and rows;
- avoiding verbose database errors;
- logging suspicious query patterns;
- secure ORM usage.

Input sanitisation alone should not be treated as the main defence.

## 8. Weak security questions and account recovery

One login flow exposed a password after the user answered a security question based on publicly available biographical information.

This combined several weaknesses:

- a predictable administrator username;
- a single knowledge-based recovery question;
- a publicly discoverable answer;
- password disclosure rather than secure reset.

### Security lessons

- Do not use public biographical facts as authentication secrets.
- Never reveal an existing password.
- Use expiring password-reset links.
- Require verified out-of-band recovery.
- Apply MFA for privileged accounts.
- Add rate limiting and monitoring to recovery flows.

## 9. Social-engineering and approval-process risk

The final exercise examined how public organisational information, trusted domains and weak internal approval processes can be combined to obtain sensitive information.

The core weakness was procedural rather than technical: an approval code could be requested and delivered through ordinary email without strong identity verification.

### Security lessons

Organisations should:

- use dedicated approval systems;
- verify requester identity through an authenticated workflow;
- require MFA for sensitive approvals;
- avoid sending authorisation codes through normal email;
- display and verify the requesting account, not only the display name;
- train staff to recognise impersonation and pretexting;
- log approval requests and decisions;
- require secondary confirmation for high-risk actions.

## Methodology

The general workflow used across the challenges was:

```text
1. Identify the protocol or application type.
2. Observe normal behaviour and error messages.
3. Form a hypothesis about the trust boundary or input-validation weakness.
4. Create the smallest test that can confirm or reject the hypothesis.
5. Record the response and supporting evidence.
6. Explain the root cause.
7. Recommend controls that address the cause rather than only the symptom.
```

Python was used to interact with custom TCP services, construct binary or length-prefixed requests, process encrypted responses and automate repetitive checks.

Browser developer tools were used to inspect:

- page structure;
- application routes;
- cookies;
- request parameters;
- visible SQL-style query behaviour;
- authentication state.

## Technologies and tools

- Python
- Pwntools
- Python sockets
- PyCryptodome
- AES
- SHA-256
- Browser developer tools
- HTTP
- TCP
- SQL
- Manual reconnaissance
- Secure coding analysis

## Repository guidance

A portfolio-safe repository could contain:

```text
.
├── README.md
├── sanitised-writeup.pdf
├── examples/
│   ├── crypto_keyspace_demo.py
│   ├── safe_length_prefixed_client.py
│   └── parameterised_query_example.md
└── remediation/
    ├── authentication.md
    ├── file_handling.md
    └── secure_sessions.md
```

Avoid publishing:

- live service addresses;
- recovered flags;
- working credentials;
- personal email addresses;
- screenshots containing private information;
- assessment-specific targets;
- complete scripts that remain directly usable against reused university infrastructure;
- social-engineering emails involving real people.

## Running the portfolio examples

Because the original targets were course-controlled services, the public portfolio version should use local demonstrations or mocks.

A suitable setup is:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install pwntools pycryptodome
```

Then run only the sanitised local examples included in the repository:

```bash
python examples/crypto_keyspace_demo.py
python examples/safe_length_prefixed_client.py
```

Do not configure the public repository to connect to the original university hosts or ports.

## Real-world relevance

The vulnerabilities explored here are common across:

- internal business applications;
- legacy network services;
- file-processing systems;
- administrative portals;
- IoT services;
- custom authentication systems;
- database-backed web applications;
- approval and recovery workflows.

The project demonstrates that security failures often emerge from several layers at once: weak technical controls, unsafe implementation choices, poor secret management and unreliable human processes.

## Limitations

- The work was performed against deliberately vulnerable educational services.
- Some findings were based on observed behaviour rather than access to source code.
- Not every challenge was completed.
- Several demonstrations were manual rather than packaged into reusable tests.
- The original report contains assessment identifiers and sensitive challenge outputs that should be removed before publication.
- The conclusions apply to the tested lab behaviour and should not be generalised to unrelated production systems without further evidence.

## Potential improvements

- Rewrite each challenge as a local Docker-based lab.
- Add automated unit tests for the defensive examples.
- Include secure and insecure implementations side by side.
- Map each weakness to CWE and OWASP categories.
- Add packet captures for the custom TCP protocols.
- Improve evidence collection and reproducibility.
- Separate confirmed root causes from behaviour-based hypotheses.
- Add concise executive summaries for non-technical readers.
- Build remediation checklists for developers and system owners.

