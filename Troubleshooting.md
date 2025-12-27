# Troubleshooting Guide

Having issues with CrowdUp? Find solutions to common problems below.

---

## Table of Contents

1. [Account Issues](#account-issues)
2. [Login & Sign Up](#login--sign-up)
3. [App Not Loading](#app-not-loading)
4. [Posts & Content](#posts--content)
5. [Messaging Issues](#messaging-issues)
6. [Settings & Preferences](#settings--preferences)
7. [Performance Issues](#performance-issues)
8. [General Tips](#general-tips)
9. [Still Need Help?](#still-need-help)

---

## Account Issues

### I Can't Create an Account

**Error: "Email already in use"**
- This email is already registered on CrowdUp
- Try logging in instead: click "Sign In"
- If you forgot your password, use "Forgot Password?"
- If you lost access to that email, contact support

**Error: "Username already taken"**
- Try a different username (add numbers or underscores)
- Usernames are unique to each person
- Example: `john_smith_23` instead of `john_smith`

**Error: "Password doesn't meet requirements"**
- Password must be at least 8 characters
- Try adding:
  - Numbers (0-9)
  - Special characters (!@#$%^&*)
  - Mix of uppercase and lowercase

**Error: "Invalid email address"**
- Make sure email is in correct format: `yourname@example.com`
- No special characters except period, hyphen, underscore
- Check for typos

**Email verification not received**
- Check spam/junk folder
- Wait 5 minutes (server delay)
- Click "Resend verification email" on login page
- Try a different email address

---

## Login & Sign Up

### I Can't Log In

**Error: "Invalid email or password"**
- Double-check both email and password
- Passwords are case-sensitive (capital letters matter)
- Password must be at least 8 characters
- Make sure CAPS LOCK isn't on

**Error: "Account not verified"**
- You need to verify your email before logging in
- Check your email inbox (and spam folder)
- Click the verification link in the email
- If not received, click "Resend verification email"

**Error: "Account suspended"**
- Your account has been temporarily or permanently disabled
- Check your email for details about why
- Contact support if you believe this was a mistake

**I forgot my password**
1. Click "Forgot Password?" on the login page
2. Enter your email address
3. Check your email for reset link
4. Click the link and create new password
5. Log in with new password

> **Tip:** Password reset links expire after 24 hours. Request a new link if yours expired.

**"Password reset link expired"**
- Reset links only work for 24 hours
- Go back to "Forgot Password?" and request a new link
- Check that you're using the most recent link sent

**I keep getting logged out**
- Clear your browser cookies and cache:
  - **Chrome:** Settings → Privacy → Clear browsing data
  - **Firefox:** Preferences → Privacy → Clear data
  - **Safari:** Safari menu → Clear history
- Try a different browser
- Make sure cookies are enabled
- Disable browser extensions that might interfere

---

## App Not Loading

### The app is blank or stuck on a white screen

**Try these steps:**
1. **Refresh the page** — Press `F5` or `Cmd+R`
2. **Do a hard refresh** — Press `Ctrl+Shift+R` (Windows) or `Cmd+Shift+R` (Mac)
3. **Clear browser cache:**
   - Chrome: Settings → Privacy → Clear browsing data
   - Firefox: Preferences → Privacy → Clear data
   - Safari: Safari menu → Clear history
4. **Close and reopen browser**
5. **Try a different browser** (Chrome, Firefox, Safari)

**Still not loading?**
- Check your internet connection (try opening google.com)
- Disable browser extensions temporarily
- Try incognito/private browsing mode
- Check if CrowdUp status page shows any outages

### "Failed to load" or network error

**Steps to fix:**
1. Check your **internet connection**
   - Open a different website to test
   - Try connecting to WiFi instead of mobile data (or vice versa)
2. **Disable VPN** if you're using one
3. **Disable proxy settings** in your browser
4. **Clear DNS cache:**
   - Windows: Open Command Prompt, type `ipconfig /flushdns`
   - Mac: Open Terminal, type `sudo dscacheutil -flushcache`
5. **Check firewall/antivirus** — might be blocking CrowdUp
6. Try accessing from a **different network** (phone hotspot vs WiFi)

### Page loads but features aren't working

**Common fixes:**
1. **Refresh the page** — `F5` or `Cmd+R`
2. **Clear browser data** — See "Clear browser cache" above
3. **Check JavaScript is enabled:**
   - Chrome: Settings → Privacy and security → Site settings → JavaScript (make sure it's Allowed)
   - Firefox: Type `about:config` in address bar, search `javascript.enabled` (make sure it's `true`)
   - Safari: Develop menu → Disable JavaScript (make sure it's unchecked)
4. **Disable extensions** — Some extensions block features
5. **Update your browser** — Outdated browsers can cause issues

### Mobile app crashing

**For users on mobile:**
1. **Close the app completely** — Swipe it away from multitasking view
2. **Clear app cache:**
   - Android: Settings → Apps → CrowdUp → Storage → Clear Cache
   - iOS: Settings → General → iPhone Storage → CrowdUp (offload and reinstall)
3. **Update to latest browser version**
4. **Restart your phone**
5. **Delete and reinstall browser** (last resort)

---

## Posts & Content

### My post isn't showing up

**Did you publish successfully?**
- Click "Create Post" and check if it appears in your posts
- A popup should confirm "Post published successfully"
- If not confirmed, try publishing again

**Post appears but others can't see it**
- The post might be **under review** (takes 5-10 minutes)
- Check your **Settings → Privacy** — might be set to private
- Check **post visibility** — you can set posts to private

**Newly published posts missing**
- Wait a few minutes — posts take time to appear in feed
- Refresh your browser (`F5`)
- Check that post appears on **your profile**
- Try filtering by "Recent" instead of "Trending"

**My post was deleted**
- Posts are deleted when:
  - You click delete (can't be undone)
  - Admin removes inappropriate content (you'd receive notification)
- Check your email for notifications
- Contact support if deleted without your action

**Post not getting upvotes/comments**
- Wait a bit — engagement takes time
- Make sure title and content are clear
- Check you used right category
- Share post on social media to boost visibility
- Review [Features.md](Features.md) for posting best practices

**I can't see other people's posts**

- **Feed is empty?**
  1. Follow more users and categories
  2. Switch feed view: Recent → Trending
  3. Browse categories directly
  4. Search for specific topics

- **Posts are loading slowly?**
  1. Check your internet connection
  2. Clear browser cache
  3. Try a different browser
  4. Disable extensions

---

## Messaging Issues

### I can't send messages

**Error: "Failed to send message"**
1. Check your **internet connection**
2. **Refresh the page** — `F5`
3. Try sending again
4. If still failing, clear browser cache
5. Try a **different browser**

**Message sent but other person doesn't see it**
- Network delay — wait a minute
- Check if they **blocked you**
- Check your **Settings → Privacy → Messages** — receiver might have restrictions

### I can't receive messages

**I'm not getting message notifications**
1. Check **Settings → Notifications → Messaging** is enabled
2. Check if notifications are muted in browser
3. Check if person messaging you has **blocked messages to you**

**I blocked someone by accident**
1. Go to **Settings → Privacy → Blocked users**
2. Find the user you blocked
3. Click **Unblock**
4. They can message you again

**Can't find a conversation**
1. Search for the user's name in messages
2. If conversation deleted, click **New message** and search user
3. Message history might be archived (check archive folder)

### Messaging not real-time

**Messages delayed**
1. Check **internet connection**
2. **Refresh the page**
3. Close and reopen the conversation
4. Try accessing messages in a **new browser tab**

---

## Settings & Preferences

### Settings not saving

**Changes not persisting?**
1. **Check internet connection** — must be connected to save
2. **Refresh after saving** — `F5` to verify changes saved
3. **Clear browser cache** and try again
4. Try **different browser**
5. Make sure you **clicked "Save"** button

### Can't change password

**Error when updating password**
1. Make sure new password is at least 8 characters
2. New password must be different from old password
3. Check that password has mixed case and numbers
4. Clear browser cache and try again

**Passwords don't match**
- Type new password carefully (no typos)
- Make sure CAPS LOCK isn't on
- Copy-paste if typing long password

### Privacy settings not working

**Profile still showing when set to private**
- Wait 5 minutes — takes time to update across system
- Refresh the page
- Check that you clicked "Save"
- Clear browser cache

**Still seeing private profile?**
- You might be logged in as yourself (you always see full profile)
- Log out and check on another account
- Try incognito/private browsing mode

---

## Performance Issues

### Website is slow

**Steps to improve speed:**
1. **Check internet speed** — Try speedtest.net
2. **Close other browser tabs** — Free up memory
3. **Disable browser extensions** — Can slow down page
4. **Clear browser cache:**
   - Chrome: Settings → Privacy → Clear browsing data
   - Firefox: Preferences → Privacy → Clear data
5. **Update browser** to latest version
6. **Restart computer**
7. **Try different browser** (Chrome usually fastest)

### Images not loading

**Photos/avatars are broken?**
1. **Refresh the page** — `F5`
2. **Clear browser cache** (see steps above)
3. **Check internet connection**
4. **Hard refresh** — `Ctrl+Shift+R` (Windows) or `Cmd+Shift+R` (Mac)
5. Try **different browser**

### Buttons or links not working

**Click doesn't do anything?**
1. **Wait** — page might still be loading
2. **Refresh the page** — `F5`
3. **Clear browser cache**
4. **Disable extensions** — Some block functionality
5. Make sure **JavaScript is enabled** (see "Page loads but features aren't working" above)

---

## General Tips

### Before contacting support

✅ Try these first:
1. **Refresh the page** — `F5` or `Cmd+R`
2. **Clear browser cache** — Instructions above
3. **Hard refresh** — `Ctrl+Shift+R` or `Cmd+Shift+R`
4. **Try a different browser** — Chrome, Firefox, Safari
5. **Check internet connection** — Open google.com
6. **Restart your computer**
7. **Try incognito/private mode**
8. **Disable browser extensions**

### Browser compatibility

**Best experience with:**
- ✅ Chrome (latest version)
- ✅ Firefox (latest version)
- ✅ Safari (latest version)
- ✅ Edge (latest version)

**May have issues with:**
- ❌ Internet Explorer (too old, not supported)
- ❌ Very old browser versions

### Internet connection

CrowdUp requires a stable internet connection:
- Minimum: 1 Mbps for basic use
- Recommended: 5+ Mbps for smooth experience
- WiFi preferred over mobile data for stability

### Device requirements

**Desktop/Laptop:**
- Any modern computer (Windows, Mac, Linux)
- 1GB RAM minimum
- Any modern browser

**Mobile/Tablet:**
- iOS 12+ or Android 6+
- Any modern mobile browser
- Tablets work great too!

---

## Still Need Help?

### Where to get help

1. **Check this guide** — You might find your issue above
2. **Review [Features.md](Features.md)** — Learn how features work
3. **Visit [Getting-Started.md](Getting-Started.md)** — Setup help
4. **GitHub Issues** — Report bugs or suggest features
   - [CrowdUp GitHub](https://github.com/CrowdUp-org/crowdup/issues)
5. **Community channels** — Ask fellow users

### Reporting a bug

When reporting a bug, include:
- **What were you doing** when the issue occurred?
- **What happened** (error message, if any)?
- **What should have happened?**
- **Browser and OS** you're using
- **Steps to reproduce** the issue
- **Screenshots** if helpful

### Contact support

- Open issue on [GitHub](https://github.com/CrowdUp-org/crowdup/issues)
- Or reach out through community channels

---

## Additional Resources

- **Getting Started:** [Getting-Started](Getting-Started.md)
- **Features Guide:** [Features](Features.md)
- **Home:** [Home](Home.md)

---

**Last updated:** December 2025
