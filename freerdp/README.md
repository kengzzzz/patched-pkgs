# freerdp

FreeRDP 3.33.1 built like Arch's `2:3.33.1-2`, with four patches for WebAuthn
redirection, one keyboard fix, one camera filter and one build fix.

## 0001: no blocking "Touch the security key" box in the SDL3 client

The SDL3 client shows the touch notification in a blocking message box and
ignores the cancel. Every login needs an extra OK click.

The patch makes the SDL3 notification handler do nothing. The key still
blinks. With several keys plugged in, the key selection box goes too.

Upstream kept the box in FreeRDP PR #12572. Drop this patch once the SDL3
client closes the box on cancel or can hide it.

## 0002: no FIDO2 PIN when the server says UV is not required

FreeRDP asked for the PIN on every GetAssertion, even for second-factor
logins. Windows sends that choice in the request `flags`, which FreeRDP
ignored.

The patch skips the PIN when all of these hold:

- `CTAPCLT_UV_NOT_REQUIRED_FLAG` is set
- no flag asks for or prefers UV or a client PIN
- the request asks for user presence and not for `uv`

The presence check means a server never gets a signature without a PIN or a
touch. If the key answers `FIDO_ERR_PIN_REQUIRED`, or `FIDO_ERR_NO_CREDENTIALS`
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
- PRF needs user verification, so a request with a salt always asks for the
  PIN. 0002 does not skip it.
- The output goes back only when the assertion has the UV flag, a
  credential ID and an output as long as the salt.
- Per credential salts (`evalByCredential`) are not supported. Such a
  request gets no PRF, so a wrong salt never gives a wrong key.
- The TRACE dump of the reply is skipped when it holds a PRF output.

Drop it once upstream rdpewa handles `hmacSecretSaltValues`.

## 0004: build with SDL 3.4.22

3.33.1 expects four SDL events in SDL 3.4.22 that the release does not have,
so the SDL3 client fails to compile. This is upstream commit afaa5ee40. Drop
it with the next FreeRDP release.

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
- Clients without the callback keep the first account.

Drop it once upstream rdpewa lets the user choose between several credentials.

## 0006: no stuck modifier after closing with a shortcut

A compositor shortcut like Super+Q sends Super to the session, then closes the
window. The SDL3 client stopped the session at once and never sent the
release. Windows kept Super down, so the next connection to that session
started with it held, and L locked the remote machine.

The patch sends a release for each held Ctrl, Shift, Alt and Super key before
the client stops the session. This covers a window close, a quit signal and
the disconnect hotkey.

Drop it once the upstream SDL3 client releases held keys before it
disconnects.

## 0007: redirect only selected cameras

`/dvc:rdpecam` offered every local camera to the session, and FreeRDP ignored
the `device:` argument.

The patch is upstream commit 6c559d5d6. `/dvc:rdpecam,device:<name or id>`
offers only the cameras that match. If no camera matches, the session gets
none. `device:*,device:-<name or id>` offers all but one.

A `camerastoredirect` line in the `.rdp` file overrides the command line.

Drop it with FreeRDP 3.35.0, which has the commit.

## Rollback

Run `sudo pacman -S freerdp`, then restart running FreeRDP clients.
