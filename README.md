<table>
  <tr>
    <td valign="top" width="65%">
      <h2>About Me</h2>
      <p>I'm a <strong>Cybersecurity Analyst and Threat Intelligence Specialist</strong> with hands-on experience in offensive security, threat hunting, and vulnerability research.</p>
      <h3>Core Areas of Work</h3>
      <ul>
        <li>Threat Intelligence</li>
        <li>Vulnerability Research</li>
        <li>Offensive Security</li>
        <li>Malware Analysis &amp; Reverse Engineering</li>
      </ul>
    </td>
    <td valign="top" width="35%" align="right">
      <img src="https://github.com/user-attachments/assets/9848a625-dc80-4089-af9d-31bf2bb9fd07" alt="Cybersecurity animation"/>
    </td>
  </tr>
</table>

---

## Discovered CVEs (18)

Vulnerabilities I discovered and reported. Open an entry for technical details and references.

<details>
<summary><strong>CVE-2026-160132</strong>: css-select through 7.0.0 Denial of Service via General Sibling Combinator</summary>

<br>

> **Component:** fb55/css-select  
> **Affected Versions:** `<= 7.0.0`  
> **Severity:** High (8.7, CVSS 4.0, CVE.org)  
> **CVSS Vector:** `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N`  
>
> **CVE Published:** 2026-12-26 (CVE.org)  
> **Status:** `DISCLOSED`  
>
> **References**
>
> [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-160132), [Issue (GitHub)](https://github.com/fb55/css-select/issues/1994), [Proposed fix (PR #1995)](https://github.com/fb55/css-select/pull/1995), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-160132/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-156578</strong>: css-select 6.0.0 through 7.0.0 Denial of Service via Uncached Descendant Combinator</summary>

<br>

> **Component:** fb55/css-select  
> **Affected Versions:** `>= 6.0.0, <= 7.0.0`  
> **Severity:** High (8.7, CVSS 4.0, CVE.org)  
> **CVSS Vector:** `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N`  
>
> **CVE Published:** 2026-12-21 (CVE.org)  
> **Status:** `DISCLOSED`  
>
> **References**
>
> [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-156578), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156578), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-156578/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-154293</strong>: XStream RecordConverter security whitelist bypass leading to remote code execution</summary>

<br>

> **Component:** x-stream/xstream (RecordConverter)  
>
> **Severity:** Critical (9.2, CVSS 4.0, CVE.org)  
> **CVSS Vector:** `CVSS:4.0/AV:N/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N`  
>
> **CVE Published:** 2026-12-17 (CVE.org)  
> **Status:** `DISCLOSED`  
>
> **References**
>
> [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-154293), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154293), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-154293/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-154294</strong>: XStream collectionUpdateLimit guard bypass leading to denial of service</summary>

<br>

> **Component:** x-stream/xstream (CollectionConverter)  
>
> **Severity:** High (8.7, CVSS 4.0, CVE.org)  
> **CVSS Vector:** `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N`  
>
> **CVE Published:** 2026-12-17 (CVE.org)  
> **Status:** `DISCLOSED`  
>
> **References**
>
> [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-154294), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154294), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-154294/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-106550</strong>: Denial of service in node-convict config.set()</summary>

<br>

> **Component:** mozilla/node-convict  
> **Affected Versions:** `>= 6.2.2`  
>
> **CVE Published:** 2026-10-06 (CERT/CC)  
> **Status:** `DISCLOSED`  
>
> **References**
>
> [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-106550), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-106550/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-14978</strong>: .terraformignore exclusion bypass in HashiCorp go-slug</summary>

<br>

> **Component:** hashicorp/go-slug  
> **Affected Versions:** `>= 0.4.0, <= 0.18.2`  
> **Fixed in:** `0.18.3`  
>
> **Severity:** Medium (5.5, CVSS 3.1, IBM CNA)  
> **CVSS Vector:** `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:N/A:N`  
>
> **Advisory Published:** 2026-08-19 (IBM)  
> **Status:** `PATCHED` and `DISCLOSED`  
>
> **References**
>
> [Advisory (IBM)](https://www.ibm.com/support/pages/node/7284170), [HashiCorp HCSEC-2026-31](https://discuss.hashicorp.com/t/hcsec-2026-31-go-slug-vulnerable-to-exclusion-bypass-in-terraformignore-handling/77668), [Advisory (GitHub)](https://github.com/hashicorp/go-slug/security/advisories/GHSA-vvjm-v4gp-jj5c), [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-14978), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14978), [Advisory (CERT/CC)](https://kb.cert.org/vuls/id/604762), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-14978/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-45110</strong>: File overwrite and directory exclusion bypass in libarchive</summary>

<br>

> **Component:** libarchive  
>
> **Severity:** Medium (6.9, CVSS 4.0, CVE.org)  
> **CVSS Vector:** `CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N`  
>
> **Advisory Published:** 2026-11-16 (CERT/CC)  
> **CVE Published:** 2026-12-22 (CVE.org)  
> **Status:** `DISCLOSED`  
>
> **References**
>
> [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-45110), [Advisory (CERT/CC)](https://kb.cert.org/vuls/id/604762), [Proposed fix (PR #3359)](https://github.com/libarchive/libarchive/pull/3359), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-45110/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-76164</strong>: Authenticated SSRF in the AIL Framework crawler</summary>

<br>

> **Component:** ail-project/ail-framework  
> **Affected Versions:** `< 7.0`  
> **Fixed in:** `7.0`  
>
> **Severity:** High (7.1, CVSS 4.0, CIRCL CNA)  
> **CVSS Vector:** `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:L/SI:N/SA:N`  
>
> **Advisory Published:** 2026-08-19 (CIRCL)  
> **Status:** `PATCHED` and `DISCLOSED`  
>
> **References**
>
> [Advisory (CIRCL / GCVE)](https://vulnerability.circl.lu/vuln/gcve-1-2026-20012), [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-76164), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-76164/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-13723</strong>: Arbitrary file overwrite in app-builder via symlink following</summary>

<br>

> **Component:** develar/app-builder  
> **Affected Versions:** `<= 4.2.0`  
> **Upstream Fix:** No upstream release identified in the CERT/CC advisory; downstream mitigations are documented.  
>
> **Severity:** Medium (6.5, CVSS 3.1, CISA-ADP, via NVD)  
> **CVSS Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:L`  
>
> **Advisory Published:** 2026-07-29 (CERT/CC)  
> **Status:** `DISCLOSED`  
>
> **References**
>
> [Advisory (CERT/CC)](https://kb.cert.org/vuls/id/293714), [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-13723), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13723), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-13723/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-39359</strong>: Unauthenticated path traversal in Wazuh authd</summary>

<br>

> **Component:** wazuh / wazuh-manager  
> **Affected Versions:** `>= 4.0.0, < 4.10.4` or `>= 4.11.0, < 4.14.5`  
> **Fixed in:** `4.10.4; 4.14.5`  
>
> **Severity:** High (7.5, CVSS 3.1, GitHub CNA)  
> **CVSS Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`  
>
> **Advisory Published:** 2026-07-16 (GitHub)  
> **Status:** `PATCHED` and `DISCLOSED`  
>
> **References**
>
> [Advisory (GitHub)](https://github.com/wazuh/wazuh/security/advisories/GHSA-6q95-fcwc-4h44), [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-39359), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-39359), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-39359/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-59890</strong>: MANIFEST.in exclusion bypass in setuptools</summary>

<br>

> **Component:** pypa/setuptools  
> **Affected Versions:** `< 83.0.0`  
> **Fixed in:** [83.0.0](https://github.com/pypa/setuptools/releases/tag/v83.0.0)  
>
> **Severity:** Medium (6.1, CVSS 3.1, GitHub CNA)  
> **CVSS Vector:** `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:L/A:N`  
>
> **Advisory Published:** 2026-07-04 (GitHub)  
> **Status:** `PATCHED` and `DISCLOSED`  
>
> **References**
>
> [Advisory (GitHub)](https://github.com/pypa/setuptools/security/advisories/GHSA-h35f-9h28-mq5c), [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-59890), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-59890), [Patch](https://github.com/pypa/setuptools/commit/dd9f436a36486b4cb8a4c70a2321548b0be09b8f), [Advisory (CERT/CC)](https://kb.cert.org/vuls/id/604762), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-59890/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-56448</strong>: Path traversal in AIL Framework investigation downloads</summary>

<br>

> **Component:** ail-project/ail-framework  
> **Affected Versions:** `<= 6.8.0`  
> **Patch:** [0041456](https://github.com/ail-project/ail-framework/commit/0041456af25da0cdea1c1c4624e46baff2731d8f)  
>
> **Severity:** High (8.3, CVSS 4.0, CIRCL CNA)  
> **CVSS Vector:** `CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N/S:P`  
>
> **Advisory Published:** 2026-06-22 (CIRCL)  
> **Status:** `PATCHED` and `DISCLOSED`  
>
> **References**
>
> [Advisory (CIRCL / GCVE)](https://vulnerability.circl.lu/vuln/gcve-1-2026-20088), [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-56448), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-56448/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-49401</strong>: Permission bypass in Deno via Unicode path normalization</summary>

<br>

> **Component:** deno  
> **Affected Versions:** `< 2.7.14`  
> **Fixed in:** `2.7.14`  
>
> **Severity:** High (8.4, CVSS 3.1, NVD)  
> **CVSS Vector:** `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N`  
>
> **Advisory Published:** 2026-05-27 (GitHub)  
> **Status:** `PATCHED` and `DISCLOSED`  
>
> **References**
>
> [Advisory (GitHub)](https://github.com/denoland/deno/security/advisories/GHSA-8xpq-cjcf-3wh9), [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-49401), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-49401), [Advisory (CERT/CC)](https://kb.cert.org/vuls/id/604762), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-49401/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-42304</strong>: Denial of service in Twisted DNS name decompression</summary>

<br>

> **Component:** Twisted (twisted.names)  
> **Affected Versions:** `< 26.4.0rc2`  
> **Fixed in:** `26.4.0rc2`  
>
> **Severity:** High (7.5, CVSS 3.1, GitHub CNA)  
> **CVSS Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H`  
>
> **Advisory Published:** 2026-04-29 (GitHub)  
> **Status:** `PATCHED` and `DISCLOSED`  
>
> **References**
>
> [Advisory (GitHub)](https://github.com/twisted/twisted/security/advisories/GHSA-grgv-6hw6-v9g4), [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-42304), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-42304), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-42304/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-33487</strong>: XML signature verification bypass in goxmldsig</summary>

<br>

> **Component:** russellhaering/goxmldsig  
> **Affected Versions:** `< 1.6.0`  
> **Fixed in:** `1.6.0`  
>
> **Severity:** High (7.5, CVSS 3.1, GitHub CNA)  
> **CVSS Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N`  
>
> **Advisory Published:** 2026-03-18 (GitHub)  
> **Status:** `PATCHED` and `DISCLOSED`  
>
> **References**
>
> [Advisory (GitHub)](https://github.com/russellhaering/goxmldsig/security/advisories/GHSA-479m-364c-43vc), [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-33487), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-33487), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-33487/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-33242</strong>: Path traversal and API gateway bypass in Salvo</summary>

<br>

> **Component:** salvo / salvo-proxy  
> **Affected Versions:** `>= 0.39.0, < 0.89.3`  
> **Fixed in:** `0.89.3`  
>
> **Severity:** High (7.5, CVSS 3.1, GitHub CNA)  
> **CVSS Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`  
>
> **Advisory Published:** 2026-03-18 (GitHub)  
> **Status:** `PATCHED` and `DISCLOSED`  
>
> **References**
>
> [Advisory (GitHub)](https://github.com/salvo-rs/salvo/security/advisories/GHSA-f842-phm9-p4v4), [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-33242), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-33242), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-33242/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-29091</strong>: Code injection in locutus call_user_func_array</summary>

<br>

> **Component:** locutus  
> **Affected Versions:** `< 3.0.0`  
> **Fixed in:** [3.0.0](https://github.com/advisories/GHSA-fp25-p6mj-qqg6) (GitHub Advisory Database)  
>
> **Severity:** High (8.1, CVSS 3.1, GitHub CNA)  
> **CVSS Vector:** `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H`  
>
> **Advisory Published:** 2026-03-03 (GitHub)  
> **Status:** `PATCHED` and `DISCLOSED`  
>
> **References**
>
> [Advisory (GitHub)](https://github.com/locutusjs/locutus/security/advisories/GHSA-fp25-p6mj-qqg6), [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-29091), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-29091), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-29091/README.md)<br><br>

</details>

<details>
<summary><strong>CVE-2026-23950</strong>: Unicode path reservation race condition in node-tar</summary>

<br>

> **Component:** node-tar (npm: tar)  
> **Affected Versions:** `< 7.5.4`  
> **Fixed in:** `7.5.4`  
>
> **Severity:** High (8.8, CVSS 3.1, GitHub CNA)  
> **CVSS Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:H/A:L`  
>
> **Advisory Published:** 2026-01-19 (GitHub)  
> **Status:** `PATCHED` and `DISCLOSED`  
>
> **References**
>
> [Advisory (GitHub)](https://github.com/isaacs/node-tar/security/advisories/GHSA-r6q2-hw4h-h46w), [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-23950), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-23950), [Write-up (GitHub)](https://github.com/tomasilluminati/security-research/blob/main/CVE-2026-23950/README.md)<br><br>

</details>

---

## Publications

- **CERT/CC [VU#604762](https://kb.cert.org/vuls/id/604762)**, credited reporter. Unicode filename equivalence flaws on macOS (APFS) affecting libarchive, Deno, setuptools and go-slug. Covered by [Cybernews](https://cybernews.com/security/macos-filename-trick-sensitive-file-overwrite/).

---

## Certifications

<table align="center">
  <tr>
    <td align="center" valign="top" width="280">
      <a href="https://certs.academy.trmlabs.com/36cf497d-87ec-40ad-ae5a-742665b7967a#acc.pKrDX5ER">
        <img src="https://templates.images.credential.net/17110444639908005608251053983313.png" alt="TRM Crypto Seizure Specialist (TRM-CSS) badge. Verify credential" height="150"/>
        <br>
        <strong>TRM-CSS</strong>
      </a>
      <br>
      Crypto Seizure Specialist
      <br>
      <sub>TRM Labs</sub>
    </td>
    <td align="center" valign="top" width="280">
      <a href="https://www.credly.com/badges/8d3185ef-4fd7-4823-a1d1-02ce52e58725/public_url">
        <img src="https://images.credly.com/size/680x680/images/4377e6e3-3297-4e3a-b8b8-e1ae89b8b0a8/image.png" alt="Certificate of Cloud Security Knowledge (CCSK v5) badge. Verify credential" height="150"/>
        <br>
        <strong>CCSK v5</strong>
      </a>
      <br>
      Certificate of Cloud Security Knowledge
      <br>
      <sub>Cloud Security Alliance</sub>
    </td>
  </tr>
</table>

---

## Community & Affiliations

<div align="center">

[![OWASP](https://img.shields.io/badge/OWASP%20Rosario-Chapter%20Leader-000000?style=for-the-badge&logo=owasp&logoColor=white)](https://owasp.org/)
[![OSINT.UK](https://img.shields.io/badge/OSINT.UK-Member-4B0082?style=for-the-badge&logoColor=white)](https://www.osint.uk/)
[![OSMOSIS](https://img.shields.io/badge/OSMOSIS-Member-9dc155?style=for-the-badge&logo=osmosis&logoColor=black)](https://osmosisassociation.org)
[![IAFIE](https://img.shields.io/badge/IAFIE-Member-F5A742?style=for-the-badge&logoColor=white)](https://iafie.org)
[![IALEIA](https://img.shields.io/badge/IALEIA-Member-ebc034?style=for-the-badge&logoColor=white)](https://www.ialeia.org)
[![ISOC](https://img.shields.io/badge/ISOC%20UK-Member-1D248A?style=for-the-badge&logoColor=white)](https://www.internetsociety.org/)
[![ISOC](https://img.shields.io/badge/ISOC%20Argentina-Member-1D248A?style=for-the-badge&logoColor=white)](https://www.internetsociety.org/)
[![ISOC](https://img.shields.io/badge/ISOC%20Switzerland-Member-1D248A?style=for-the-badge&logoColor=white)](https://www.internetsociety.org/)
[![ISOC](https://img.shields.io/badge/ISOC%20US%20Washington-Member-1D248A?style=for-the-badge&logoColor=white)](https://www.internetsociety.org/)
[![ASIS](https://img.shields.io/badge/ASIS-Member-red?style=for-the-badge&logoColor=red)](https://www.asisonline.org)

</div>

![Footer](https://github.com/user-attachments/assets/04d7f544-4a4c-429f-b08d-1340f1788a3a)
