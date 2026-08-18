# @\_\_NPM_SCOPE\_\_/oidc-rehearsal

A throwaway package. It exists to rehearse one protocol once, and it does nothing
else — importing it returns a string.

The protocol is npm's staged publishing over a GitHub Actions OIDC identity. A
publisher elsewhere is about to depend on five pieces of npm behaviour that no
local test can reach, because they happen inside npm:

- a GitHub OIDC identity authenticates `npm stage publish`;
- a trusted publisher restricted to staging refuses an ordinary publish;
- a staged version can be rejected;
- the same version and the same bytes can then be staged again;
- a staged version stays unavailable until somebody approves it.

Rehearsing those on a package nobody installs is cheaper than finding them out
on a real release, which is the only reason this name exists.

Rehearsal versions are published under the `rehearsal` dist-tag and must not
advance `latest`. npm created an unavoidable `latest` tag when the package was
bootstrapped, so a bare install may resolve only to the inert `0.0.0` stub.

Do not depend on this.
