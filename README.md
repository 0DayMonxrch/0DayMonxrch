## $ whoami
Computer Science undergraduate building secured backend systems in Go.\
Interned at HCLTech & Qunova Tech before as a Software Engineer.\
Hands-on experience with production infrastructure (AWS) as Technical Lead in College Cybersecurity Club. (CYSCOM, OWASP prev.)\
Specializing in Infrastructure Security.

**Open to intern roles** (fresher) in: SDE/SWE, platform or Infrastructure

## $ Socials:

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dibyadipan) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:dibya.icodes@gmail.com)

## $ Tech Stack:
![Go](https://img.shields.io/badge/go-%2300ADD8.svg?style=flat&logo=go&logoColor=white) ![Python](https://img.shields.io/badge/python-3670A0?style=flat&logo=python&logoColor=ffdd54) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=flat&logo=kubernetes&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=flat&logo=mongodb&logoColor=white) ![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=flat&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=flat&logo=redis&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=flat&logo=githubactions&logoColor=white)  

## $ Featured Projects

<table width="100%">
  <tr>
    <!-- Project 1: Vaultify -->
    <td width="50%" valign="top">
      <h3><a href="https://github.com/0DayMonxrch/vaultify">Vaultify</a></h3>
      <p><em>Zero-Knowledge Credentials &amp; Secret Manager</em> <a href="https://vaultify.dibyadipan.me">[Live Link]</a></p>
      <ul>
        <li>Designed per-project key derivation (Argon2id → AES-256-GCM) from an environment-only master key, so a database dump alone yields no recoverable plaintext.</li>
        <li>Built a Go CLI that injects decrypted secrets into subprocess environments via exec.Cmd, removing .env files and disk writes from secret delivery.</li>
        <li><strong>Pipeline Integration:</strong> Set up GitHub Actions CI with 4 passing checks (linting, container build test, security audit, GoReleaser CLI release) and unit tests for each module.</li>
      </ul>
    </td>
    <!-- Project 2: Warden -->
    <td width="50%" valign="top">
      <h3><a href="https://github.com/0DayMonxrch/warden">Warden</a></h3>
      <p><em>Static Security Scanner for Dockerfiles, Compose &amp; Kubernetes</em> <a href="https://warden.dibyadipan.me">[Live Link]</a></p>
      <ul>
        <li>Built a Go CLI and web app that audit Dockerfiles, Compose files and Kubernetes manifests before deployment, running 39 Trivy rules on embedded OPA plus 8 native rules, including cross-file RBAC attack paths.</li>
        <li>Ran it on 23 sample Compose files from docker/awesome-compose: 246 findings (2 critical, 97 high, 147 medium); missing resource limits, capability drops, no-new-privileges and writable rootfs flagged in all 23 files, and exposed Docker sockets in 2 (8.7%).</li>
        <li><strong>Serverless Deployment:</strong> Shipped on AWS Lambda behind a Cloudflare Worker with Google OIDC + PKCE sign-in, AES-256-GCM sealed sessions, in-memory scans (no uploads stored) and ~330 ms cold starts; GitHub Actions deploys via OIDC with no stored AWS keys and auto-rollback.</li>
        <li><strong>Security Audit:</strong> Threat-modelled and pen-tested it with gosec, govulncheck, fuzzing and PoCs; found and fixed a single-request memory DoS (746 MB → 2 MB peak heap).</li>
      </ul>
    </td>
  </tr>
</table>
