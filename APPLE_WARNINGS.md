# Apple Developer TOS - Simplified Summary

This document summarizes the Apple Developer Program License Agreement and outlines circumstances when Apple may take action against you.

---

## What You're Agreeing To

1. **Limited License**: Apple grants you a non-exclusive, revocable license to use their tools (Xcode, SDKs, services) solely to develop apps for Apple platforms

2. **Annual Fee**: You pay ~$99/year (non-refundable) to participate in the program

3. **Distribution Control**: Your apps can only be distributed through:
   - App Store (if Apple approves)
   - TestFlight (for beta testing)
   - Ad Hoc distribution (limited devices)
   - Custom App Distribution (enterprise)

---

## When Apple Can/Will Come After You

### Immediate Termination Triggers (No Cure Period)

1. **Confidentiality Breach**: Disclosing pre-release software, betas, or FPS deployment keys
2. **Patent Lawsuit**: If you sue Apple for patent infringement
3. **Sanctions**: If you or controlling parties become subject to sanctions
4. **Fraud/Deception**:
   - Hiding functionality from App Review
   - Fake reviews
   - Payment fraud
   - Misrepresenting your app's nature

### 30-Day Cure Period Violations

- Most other agreement breaches give you 30 days to fix after notice

### Certificate Revocation (Kills Your App Distribution)

Apple can revoke your certificates if:
- Your certificates/keys are compromised
- Your app contains malware or harmful code
- Your app harms Apple devices or networks
- You breach any agreement terms
- Apple deems it "prudent or necessary"

### App Rejection/Removal Reasons

1. **Technical**:
   - Using private/undocumented APIs
   - Downloading executable code that changes app behavior
   - Not staying compatible with current OS versions

2. **Content**:
   - Objectionable/inappropriate content
   - Malware or harmful code
   - Copyright/trademark infringement

3. **Privacy Violations**:
   - Collecting data without consent
   - Using location/health data inappropriately
   - Tracking users who opted out
   - No privacy policy

4. **Business Practices**:
   - Circumventing In-App Purchase for digital goods
   - Bait-and-switch pricing
   - Consumer misrepresentation
   - Name squatting on app names

5. **Regulatory Non-Compliance**: FDA, FTC, FCC, etc.

---

## Key Protections Apple Has

1. **Indemnification**: You must defend and pay for any lawsuits against Apple arising from your app (IP infringement, user complaints, data breaches, etc.)

2. **No Warranty**: Apple provides everything "AS IS" - they're not liable for bugs, downtime, data loss, or anything else

3. **$50 Liability Cap**: Apple's maximum liability to you is $50 total

4. **Unilateral Changes**: Apple can change terms, APIs, or services at any time without notice

5. **Jurisdiction**: Disputes go to Northern District of California courts (or Ireland for EU matters)

---

## Data/Privacy Red Flags

- **Never** collect data without user consent
- **Never** use device identifiers to uniquely track users/devices
- **Never** share HealthKit, MotionFitness, or Face data with advertisers
- **Never** use location data after user revokes consent
- **Always** have a privacy policy
- **Always** notify users of data breaches

---

## The Bottom Line

Apple can terminate your developer account and remove your apps for:
- **Fraud** (fake reviews, hidden features, misleading users)
- **Malware** (any harmful code)
- **Privacy violations** (data misuse)
- **IP infringement** (copyright, trademark, patents)
- **Breaking their rules** (using wrong APIs, bypassing IAP, etc.)
- **Regulatory issues**
- **At their discretion** ("prudent or necessary")

The agreement heavily favors Apple - they can reject apps for any reason, change terms anytime, revoke certificates at will, and their liability is capped at $50 while you indemnify them for everything.

---

*Summary generated from Apple Developer Program License Agreement documents.*
