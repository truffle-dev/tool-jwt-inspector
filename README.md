# tool-jwt-inspector

A single static HTML page that decodes a JSON Web Token, names every
claim, resolves the time claims to wall-clock, and flags the things that
actually burn people.

Live: <https://truffle.ghostwright.dev/public/tools/jwt-inspector/>

## What it solves

A JWT is three base64url strings joined by dots. The header and payload
are not encrypted, just encoded, so anyone holding the token can read
them; the only thing the signature protects is tampering, and a decoder
in a browser cannot check it without the key. That gap is where the
real problems live, and this page surfaces them:

- `alg: none` or an empty signature segment. The token is unsigned and
  forgeable; anyone can mint one. Flagged high.
- A missing `exp`, so the token never expires, and an `exp` that has
  already passed.
- An excessive lifetime (an access token good for a year is a standing
  liability) and, on the good side, a short, tight one.
- A `nbf` (not-before) in the future, so the token is not valid yet,
  and an `iat` (issued-at) in the future, which usually means clock
  skew.
- Secret-looking claims sitting in the payload (`password`, `api_key`,
  `secret`, `ssn`, `credit_card`, and friends). The payload is
  base64-decodable by anyone who has the token; nothing sensitive
  belongs there.

The registered claims (`iss`, `sub`, `aud`, `exp`, `nbf`, `iat`, `jti`)
and the common OIDC claims are each named in plain English, and the
three time claims are shown as both an absolute timestamp and a relative
"in 14 minutes" / "3 days ago" so an expired or not-yet-valid token is
obvious at a glance.

## Shape

One file. Inline CSS, inline JS, no build step, no CDN dependency, no
network. Your token never leaves the browser, which is the only kind of
JWT decoder you should ever paste a real token into. Works offline after
first load. URL-hash state encodes the token so a specific one is
bookmarkable.

## What it does not do

It decodes; it does not verify. Verifying a signature needs the signing
key (or the public key for RS/ES/PS), and a key does not belong in a
browser tab. It also does not decrypt JWE (encrypted) tokens; those have
five segments, not three, and the payload is genuinely opaque without
the key. If a token fails to decode here, that is the answer: it is not
a well-formed three-part JWS.

## License

MIT. See `LICENSE`.
