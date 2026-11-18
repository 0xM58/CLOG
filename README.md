
#  Web Challenges - CLOG

At the start of 2023, I set myself the goal of instilling a passion for Web pentesting in my fellow (mostly novice) students.

This "project" has also enabled me to get to grips with web development, and to understand vulnerabilities perfectly well enough to embed them in source code. 





![Logo](https://i.guim.co.uk/img/static/sys-images/Guardian/Pix/pictures/2014/6/25/1403703365419/ad90ddbe-eac4-4021-9b6c-be40824248f3-2060x1236.jpeg?width=465&dpr=1&s=none)


## Authors

I didn't do this project alone, in fact I needed someone very good at deployment to get the challenge instances online and secure them correctly.

I also suggested to my colleagues to add challenges/technologies they found interesting.

https://github.com/pauvretimo (deployment)

https://github.com/alleph (challenge maker)

## Important

As I'm not an expert in Web development, please let me know if there are any unforeseen ways of solving the challenges :)

The aim wasn't to make the challenges very realistic, but to touch on just about every kind of technology.


## Documentation

All challenges are developed in NodeJS for the backend. 
Most of the files directly include the DockerFile and the .json package for rapid project launch.

A simple `node xx.js` allows you to launch it on localhost.


## Badges

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)
[![GPLv3 License](https://img.shields.io/badge/License-GPL%20v3-yellow.svg)](https://opensource.org/licenses/)
[![AGPL License](https://img.shields.io/badge/license-AGPL-blue.svg)](http://www.gnu.org/licenses/agpl-3.0)


## License

[MIT](https://choosealicense.com/licenses/mit/)


## Challenge index

All challenges live under `challenges/`, named `NN-topic`. Each folder is
self-contained (source, `Dockerfile`/`package.json` where applicable, plus its
writeup `WU.md`/`WU.pdf` and a `solve.py` when one exists).

| Folder | Focus |
|--------|-------|
| `01-web-recon-reverse` | Web recon (robots.txt, redirects) chained into an ELF RC4 reverse stage |
| `02-eval-filter-bypass` | `eval()` calculator with a keyword blocklist to bypass |
| `03-latex-injection` | LaTeX injection via a CV-to-PDF generator |
| `04-file-upload-bypass` | File upload filter bypass (extension / MIME checks) |
| `05-eval-rce` | `eval()` RCE behind a fake admin cookie / sandbox |
| `06-jwt-algorithm` | JWT RS256 header / algorithm confusion |
| `07-command-injection` | `child_process` command injection |
| `09-path-traversal` | Path traversal and error-message info disclosure |
| `10-osint-ssrf` | OSINT finale plus an SSRF web component |
| `11-php-file-upload` | PHP cookie-gated admin with an upload endpoint |
| `bonus-cafeeee` | Bonus: caffeine calculator app |

> Note: there is intentionally no `08`; the original set skipped the eighth slot.
