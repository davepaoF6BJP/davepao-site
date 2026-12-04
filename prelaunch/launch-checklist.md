# Pre-launch checklist (draft stays noindex, nofollow until Dave approves launch)

Ready in the repo now: page titles and descriptions, canonical (https://davepao.com/), Open Graph and Twitter card tags, JSON-LD (WebSite and Person), custom 404.html, skip link, alt text on both images, one h1 with h2/h3 below it.
Ready but not live (this folder): robots.live.txt, sitemap.xml.

At launch, only when Dave says go:
1. Replace /robots.txt with prelaunch/robots.live.txt; move prelaunch/sitemap.xml to /sitemap.xml (add each post URL that exists).
2. Remove `<meta name="robots" content="noindex, nofollow">` from index.html and every other page (404.html keeps noindex).
3. Add CNAME file and set the custom domain in GitHub Pages settings; verify the domain in GitHub account settings (a TXT record is added at DNS).
4. DNS: change only the A/AAAA/CNAME web records. Leave MX, SPF and any DKIM/DMARC records at Hostinger untouched.
5. Tick Enforce HTTPS once GitHub issues the certificate.
6. Re-run the link check, submit the sitemap in Search Console.

Existing DNS snapshot, read-only, 4 Dec 2026 (for comparison after launch):
- A: 77.37.76.18, 148.135.128.108; AAAA: 2a02:4780:4f:c4ea:5104:4414:a7e4:f2a5, 2a02:4780:50:200:bf4a:a7b5:724:c445
- www CNAME: www.davepao.com.cdn.hstgr.net.
- MX: 5 mx1.hostinger.com., 10 mx2.hostinger.com.
- TXT: v=spf1 include:_spf.mail.hostinger.com ~all
- NS: ns1.dns-parking.com., ns2.dns-parking.com.
