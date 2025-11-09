# Reflected XSS — web-xyz.portswigger.net
**Date:** 2025-11-09  
**Author:** Mubashir

## Summary
Reflected XSS found at `/path`. Payload executes JavaScript alert showing attacker-controlled input.

## Steps to reproduce
1. Open: `https://web-xyz.portswigger.net/path?q=<script>alert(1)</script>`  
2. Observe alert and reflected payload in HTML source.  
3. PoC screenshot: `poc_xss_1.png`

## Impact
Potential for session theft, phishing, or UI manipulation depending on context.

## Recommended Fix
Properly encode user-controlled output, use context-aware escaping, and implement Content Security Policy (CSP).

## Tools
Burp Suite, browser devtools
