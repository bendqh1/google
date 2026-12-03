## User

Can't manage my account from another device I own; either or both security codes are rejected.

I am trying to manage my account (this account I am now logged in with), from a PC which different than the cellphone I used to create that account. Even though, I own both devices.

When I try to manage my account, I am being asked to open the aforementioned cellphone, and then go to:

Settings > Google > My account > Manage my Account > Security and sign-in > Security Code

I got the two codes and wrote the first one but it didn't work; I recreated the codes and tried again but it didn't work; I recreated the codes again and this time wrote both together (one long string) but it didn't work. Nothing seems to me to work.

I am thus prevented to manage my account from my PC which is far more convenient for me and so I ask how to solve that problem and what could be a workaround? I wouldn't mind disconnecting my account from the original device in which it was made and make it a "deviceless" account if I can.

Details

---

Short answer.

## Assistant

The problem is likely that Google is asking for a security verification code that is device-specific or time-sensitive, rather than a conventional password or recovery code.

Here is what I recommend:

1. **Check the code type.** Make sure you are using Google's *Security Code* generated on your original Android phone, not Google Authenticator codes, backup codes, or two-step verification codes. These are different things.

2. **Check your phone's date and time.** Set Date & Time to *Automatic*. An incorrect clock can cause verification failures.

3. **Try another verification method.** On your PC, look for *Try another way* or *Use another method*. You may be able to verify using your password, a recovery email, SMS, or a passkey.

4. **Try Google's account recovery:** https://accounts.google.com/signin/recovery

5. **Don't disconnect your original phone yet.** First establish another working verification method on your Google account.

### Can you make your Google account device-independent?

Yes. A Google account is not permanently tied to the phone on which it was created. You can manage it from a PC without keeping that phone registered, provided you have configured alternative authentication methods.

**My recommendation:** First, try another verification method rather than regenerating security codes.

One important question: Are you trying to manage your **Google account itself**, or your **OpenAI/ChatGPT account using Google sign-in**? The solution differs considerably.

## User

> The problem is likely that Google is asking for a security verification code that is device-specific or time-sensitive, rather than a conventional password or recovery code.

It's neither; on my Windows 11 Home I am asked for the codes that are on the relevant cellphone, and indeed, the codes are taken from that cellphone, so it's not device specific.

Time is also not the problem as the codes are valid for many minutes.

---

> 1. Check the code type. Make sure you are using Google's Security Code generated on your original Android phone, not Google Authenticator codes, backup codes, or two-step verification codes. These are different things.

These are the Android cellphone codes indeed (explained above).

> 2. Check your phone's date and time. Set Date & Time to Automatic. An incorrect clock can cause verification failures.

It is set to automatic.

> 3. Try another verification method. On your PC, look for Try another way or Use another method. You may be able to verify using your password, a recovery email, SMS, or a passkey.

When I try to scan a QR code for a PASSKEY, I end up in Google Chrome, specifically in a Google search with that PASSKEY as a search query, and nothing happens; other than that, I don't have any other way to do that.

> 4. Try Google's account recovery: https://accounts.google.com/signin/recovery

It didn't change the situation one bit, when done from my PC (it didn't change the account to be associated with my PC with or without keeping the association with my cellphone).

> 5. Don't disconnect your original phone yet. First establish another working verification method on your Google account.

But I don't want another verification method; I want to disconnect the original device and that's it.

Short answer.

> One important question: Are you trying to manage your Google account itself, or your OpenAI/ChatGPT account using Google sign-in? The solution differs considerably.

Google account itself.

Very short answers.

## Assistant

Understood. You want to remove the original Android phone as a security requirement, not replace it with another verification method.

**Unfortunately, Google does not offer a completely device-independent account option that bypasses its security verification requirements.**

My suggested approach:

1. On your PC, visit https://myaccount.google.com/security.
2. If Google insists on phone verification, there is no supported way to force removal of that requirement.
3. You must first regain access to the security settings, then remove the phone under **Your devices** and review the two-step verification settings.

**One important distinction:** Removing the phone from your list of devices does not necessarily remove it as a security verification device.
