# Phishing Email Analysis Report

## 1. Objective

The objective of this task is to identify common characteristics of phishing emails by examining the sender, subject, email content, links and header information.

## 2. Sample Email Analysis

**Sender:** security@bank-account-alert.example  
**Subject:** URGENT! Your Bank Account Will Be Blocked

### Phishing Indicators

1. **Suspicious sender:** The sender address does not establish that it belongs to a genuine bank.
2. **Urgent subject:** The subject creates fear by claiming that the bank account will be blocked.
3. **Threatening language:** The email threatens permanent account suspension within 24 hours.
4. **Immediate action:** It pressures the recipient to verify the account immediately.
5. **Generic greeting:** It uses "Dear Customer" instead of the recipient's name.
6. **Suspicious link:** The link uses an example.com placeholder rather than a verified bank website.

## 3. URL Analysis

The email contains the following URL:

https://example.com/verify-account

The URL was not opened or redirected. 
Therefore, the final destination and any URL mismatch could not be verified.
## 4. Analysis of a Second Simulated Header Sample

A separate training email header claiming to be from Microsoft 365 was examined.

### Findings

1. The From address claims to be security@microsoft.com.
2. The Return-Path uses compromised-shop.example.
3. The Reply-To address differs from the claimed sender.
4. SPF passed for the Return-Path domain.
5. DKIM authentication is missing.
6. DMARC authentication failed for microsoft.com.
7. The Message-ID uses a different domain.

### Conclusion

These discrepancies are indicators of possible email spoofing or impersonation.

**Note:** These findings are based on supplied simulated headers, not a real received email.

## 5. Overall Conclusion

The samples demonstrate common phishing characteristics such as urgency, threatening language, suspicious sender details, misleading links and email authentication discrepancies.

Users should verify the sender, avoid clicking suspicious links and never share passwords or sensitive information through unverified emails.

## 6. Tools Used

- Kali Linux Terminal
- grep command
- nano text editor
- Sample email text and simulated email headers

## 7. Spelling and Grammar

No obvious spelling or grammatical errors were identified in the sample email.
