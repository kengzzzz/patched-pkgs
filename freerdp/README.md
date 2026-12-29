# freerdp

FreeRDP 3.35.0 built with the options of Arch's `2:3.33.1-2`, with three patches
for WebAuthn redirection and one keyboard fix.

Arch passes the deprecated `WITH_VAAPI=ON`. It had no effect in 3.33.1, but in
3.35.0 it turns on the experimental hardware video codecs. This build sets
`WITH_FFMPEG_HWACCEL=OFF` instead.

## 0002: no FIDO2 PIN when the server says UV is not required

FreeRDP asked for the PIN on every GetAssertion, even for second-factor
logins. Windows sends that choice in the request `flags`, which FreeRDP
ignored.

The patch skips the PIN when all of these hold:

- `CTAPCLT_UV_NOT_REQUIRED_FLAG` is set
- no flag asks for or prefers UV or a client PIN
- the request asks for user presence and not for `uv`

A request without user presence is a silent check. FreeRDP 3.35.0 sends it to
the key with no PIN and no touch, and the signature says so. If the key answers `FIDO_ERR_PIN_REQUIRED`, or `FIDO_ERR_NO_CREDENTIALS`
with credProtect, the patch asks for the PIN and tries again. MakeCredential
is unchanged.

Drop it once upstream uses the request flags to decide on the PIN.

## 0003: WebAuthn PRF for passkey unlock

FreeRDP ignored the hmac-secret salts Windows sends with a GetAssertion, so
WebAuthn PRF never worked over RDP. Password manager "unlock with passkey"
failed with no PRF result.

Windows sends the salts already hashed in `hmacSecretSaltValues` and expects
the outputs in `deviceInfo.credWithHmacSecretArray` (MS-RDPEWA 2.2.1 and
2.2.2.1). The patch passes the global salt to libfido2's hmac-secret
extension and returns the output. Details:

- Only keys that list hmac-secret get the salt, and only when the request
  asks for user presence.
- PRF needs user verification, so 0002 never skips it for a request with a
  salt. That is the PIN, or the key's own check such as a fingerprint.
- The output goes back only when the assertion has the UV flag, a
  credential ID and an output as long as the salt.
- Per credential salts (`evalByCredential`) are not supported. Such a
  request gets no PRF, so a wrong salt never gives a wrong key.
- The TRACE dump of the reply is skipped when it holds a PRF output.

Drop it once upstream rdpewa handles `hmacSecretSaltValues`.

## 0005: account choice for passkey login

With several passkeys for one site on a key, FreeRDP always signed in with the
first one the key returned. MS-RDPEWA has no command for the next assertion, so
Windows cannot ask for the other accounts. The RDP client has to choose.

The patch adds a `ChooseFidoCredential` callback in the last free slot of the
`freerdp` struct, so the struct size and other offsets stay the same. The SDL3
client shows it as a list of account names. The reply and the PRF output come
from the chosen account. Details:

- The list shows only for a GetAssertion with user presence, no allowList and
  more than one credential.
- Names show only for assertions with the UV flag. Otherwise the list says
  "Account 1", "Account 2" in the key's order.
- Cancel fails the request like a cancelled PIN prompt.
- Only one list or PIN prompt is open at a time. Another request waits for it.
- When the session window has the focus, the list is a modal dialog of it, like
  the PIN prompt. Keys and clicks in other windows never change, accept or
  cancel the list. This also covers the smartcard logon choice, which uses the
  same list.
- Clients without the callback keep the first account.

Limit: the list takes the keyboard focus when it opens, with the first account
selected. A Return typed after that accepts this account, even if it was meant
for the session.

Drop it once upstream rdpewa lets the user choose between several credentials.

## 0006: no stuck modifier after closing with a shortcut

A compositor shortcut like Super+Q sends Super to the session, then closes the
window. The SDL3 client stopped the session at once and never sent the
release. Windows kept Super down, so the next connection to that session
started with it held, and L locked the remote machine.

The patch sends a release for each held Ctrl, Shift, Alt and Super key before
the client stops the session. This covers a window close and the disconnect
hotkey. It does not cover `kill`, which stops the session before the client can
send anything.

3.35.0 can send input on a dynamic channel (MS-RDPECI). Those sends wait in a
queue that the disconnect drops, so the release would be lost again. This build
sets `CHANNEL_RDPECI=OFF`, which keeps input on the main channel. The channel is
meant for the UDP transport, which this build does not include.

Drop it once the upstream SDL3 client releases held keys before it
disconnects.

## Rollback

Run `sudo pacman -S freerdp`, then restart running FreeRDP clients.
