See also the master [Security Policy](https://github.com/jruby/jruby/blob/master/SECURITY.md).

This page documents the process we will follow for doing a security release.

If a vulnerability is reported to us privately:

* We will respond to the report with in 24 hours.
* Security issues that are indeed JRuby bugs will be handled through the GitHub Security Advisory (GHSA) process and eventually assigned a CVE.
* We will make a best effort to release a fix quickly. Higher-severity issues will be given priority over other development and release tasks.
* Once a fix is available to the general public, we will embargo the technical detail disclosure (GHSA) for up to one week, depending on exposure and risk.
* JRuby users with active support contracts through [Headius Enterprises](https://headius.com) will be notified early to assist in mitigating any risk and allow them to update affected systems. Such users will also be notified of the vulnerability within those first 24 hours.
* Once the embargo is lifted, the GHSA and CVE will be published for the general public.

If a vulnerability is already at large:

* We will respond to the report within 24 hours and begin the GHSA process as soon as the vulnerability has been verified.
* For high-severity issues we will dedicate all efforts to releasing a fix as quickly as possible.
* Commercial support customers will be informed of the report immediately and we will work with them directly to mitigate issues until a fix can be deployed.

The security release process includes the typical steps for releasing JRuby, as well as the following:

* GHSA creation with the assistance of other JRuby contributors, the original reporter, and any external stakeholders that make sense to include.
* A report sent to the [oss-security "distros" list](https://oss-security.openwall.org/wiki/mailing-lists/distros#list-policy-and-instructions-for-reporters) with appropriate information.
* Direct support for any commercial support customers affected by the vulnerability.
