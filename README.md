# CLOG: Web Security Challenges

A collection of deliberately vulnerable web applications built in 2023 and 2024 for students of the Software Cybersecurity programme (CyberLog) at ENSIBS, a French engineering school.

The goal was to give students, many of them new to the field, a hands-on introduction to web penetration testing. The challenges favour variety of techniques and technologies over strict realism.

> [!WARNING]
> These applications are vulnerable by design, and several allow remote code execution. Run them only in an isolated environment and never expose them to the internet.

## Challenges

Each folder in `challenges/` contains the source code and a write-up (`WU.md` or `WU.pdf`), except the bonus app. **Write-ups contain full solutions and flags.** Some are in French.

| # | Folder | Topic | Stack | Port |
|---|--------|-------|-------|------|
| 01 | `01-web-recon-reverse` | Web reconnaissance chained with an ELF/RC4 reverse engineering stage | PHP, MySQL | 8088 |
| 02 | `02-eval-filter-bypass` | Bypassing a keyword blocklist in an `eval()` calculator | Node.js | 3000 |
| 03 | `03-latex-injection` | LaTeX injection in a CV-to-PDF generator | Node.js, LaTeX | 4444 |
| 04 | `04-file-upload-bypass` | File upload filter bypass | Node.js | 3000 |
| 05 | `05-eval-rce` | Forged admin cookie, SSRF and `eval()` RCE | Node.js | 3000 |
| 06 | `06-jwt-algorithm` | JWT verification bypass through JWK key injection | Node.js | 3000 |
| 07 | `07-command-injection` | Multi-step intranet: IDOR, logic flaw and brute force | Node.js | 3000 |
| 09 | `09-path-traversal` | Path traversal and information disclosure | Node.js | 3000 |
| 10 | `10-osint-ssrf` | OSINT investigation followed by a web stage | Node.js | 4444 |
| 11 | `11-php-file-upload` | PHP type juggling and file upload | PHP | - |
| - | `bonus-cafeeee` | Caffeine calculator (not a security challenge) | HTML, JavaScript | - |

There is no challenge 08.

## Getting started

### Node.js challenges (02 to 10)

Requires Node.js 18 or later. For challenge 10, use the `WEB/` subfolder. Challenge 03 also needs a LaTeX distribution to generate PDFs.

```bash
cd challenges/06-jwt-algorithm
npm install
node server.js
```

The entry point is `server.js`, except for 02 (`.server.js`) and 03, 07 and 10 (`app.js`).

Challenges 03, 05, 06, 07 and 09 also include a `Dockerfile`:

```bash
docker build -t clog-06 challenges/06-jwt-algorithm
docker run --rm -p 127.0.0.1:3000:3000 clog-06
```

### Challenge 01

```bash
cd challenges/01-web-recon-reverse
docker compose -f docker-compose-dev.yml up --build
```

## Authors

- [M58](https://github.com/0xM58): project lead and challenge author
- [PauvreTimo](https://github.com/pauvretimo): deployment and infrastructure
- [Alleph](https://github.com/alleph): challenge author
- Fabien: web part of challenge 01

Found an unintended solution? Please open an issue.

## License

Released under the [MIT License](LICENSE).
