# Mila SSH 2FA fallback

## Problem
When connecting to Mila login nodes over SSH with keyboard-interactive MFA, the user usually receives an 'Accept'/'Decline' push notification on the authenticator app, but the prompt may ask for an OTP instead of, or in addition to, sending a push notification:

```text
Enter your OTP
```

or:

```text
please enter otp: , Please confirm the authentication on your mobile device!
```

## Solution
1. If the SSH client asks for an OTP, try entering the current 6-digit TOTP code from the authenticator app.  
   TOTP is itself a form of 2FA and can be used when push notifications are not received or do not work.

2. Verify the username in both the command and `~/.ssh/config`. A typo in the username can cause repeated OTP prompts and failed authentication.

3. If the current 6-digit TOTP code is still rejected (for example repeated `Enter your OTP` prompts or `Permission denied (keyboard-interactive)`), the 2FA token may need to be recreated/reissued. Support may provide a new QR code; if it still does not work, support may offer a short troubleshooting session. If you need help accessing `mfa.mila.quebec`, contact IT support at `https://it-support.mila.quebec/`.

## Notes
- Push notifications may fail under some circumstances, so a classical 6-digit OTP/TOTP fallback is useful.
- The TOTP code can also be used as a password on `mfa.mila.quebec` if the push-notification method needs to be modified or recreated.