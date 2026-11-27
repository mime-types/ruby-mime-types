# `mime-types` Security

## LLM-Generated Security Report Policy

Absolutely no security reports will be accepted that have been generated
solely by LLM agents. There must be a human that confirms the issue.

## Supported Versions

Security reports are accepted for the most recent major release, with a
limited window of support after the initial major release.

- Bug reports will be accepted up to three months after release.
- Security reports will be accepted up to six months after release.

All issues raised must be demonstrated on the minimum supported Ruby version.

## Reporting a Vulnerability

Report vulnerabilities via the [Tidelift security contact][tidelift]. Tidelift
will coordinate the fix and disclosure.

Alternatively, create a [private vulnerability report][advisory] with GitHub
or send an email to [security@ruby.halostatue.ca][email] with the text
`mime-types` in the subject. Emails sent to this address should be encrypted
using [age][age] with the following public key:

```text
age1fc6ngxmn02m62fej5cl30lrvwmxn4k3q2atqu53aatekmnqfwumqj4g93w
```

[advisory]: https://github.com/halostatue/ruby-mime-types/security/advisories/new
[age]: https://github.com/FiloSottile/age
[email]: mailto:security@ruby.halostatue.ca
[tidelift]: https://tidelift.com/security
