# Write-up — 11 · PHP (magic hash + upload)

**Category:** Web — PHP type juggling / upload
**Flag:** `CLOG{PhP_F0r_Th3_W1n_Ev3n_1f_th1s_language_is_very_fcuking_bad}`

## Recon

A car-dealer showcase site (COUTAND - MARCHAND) with an intranet. Digging around,
you find a `backup2/` folder containing `backup_migrate.php`, which references a
`.txt` file with a hex-encoded name. Decoded, the name ends in `connection.php`,
and the file contains:

```
username : Designer
password : ?? (md5(XX) = XX ?)
```

The hint is clear: you need a password `p` such that `md5(p) == p`.

## Step 1 — Bypass via type juggling (magic hash)

The login check in `page_login.php` uses a **loose** comparison:

```php
if ($_POST["username"] == 'Designer' && hash("md5", $_POST["password"]) == $_POST["password"]) {
    setcookie("cookies", "9ee7ee5fe298186d2156339a5a9dbdc3", time() + 3600);
    header("Location: designer/index.php");
}
```

With `==`, PHP compares two strings of the form `0e<digits>` as numbers in
scientific notation, i.e. `0`. So you just need a "magic hash" password whose MD5
starts with `0e` followed only by digits. A classic one:

```
password = 0e215962017
# md5("0e215962017") = 0e291242476940776845150308577824  -> 0e... == 0e... -> true
```

Access is granted and the cookie `cookies=9ee7ee5fe298186d2156339a5a9dbdc3`
unlocks the `designer/` area.

## Step 2 — Retrieve the flag

With that cookie, you reach the protected pages. The hidden endpoint
`designer/YepComeTakeIt.php` contains the flag directly in an HTML comment:

```html
<!-- CLOG{PhP_F0r_Th3_W1n_Ev3n_1f_th1s_language_is_very_fcuking_bad} -->
```

**Flag:** `CLOG{PhP_F0r_Th3_W1n_Ev3n_1f_th1s_language_is_very_fcuking_bad}`

## Bonus — upload and `exiftool`

`designer/ultraupload.php` accepts images (allowlist `jpg/jpeg/png/gif`,
`getimagesize` check) then runs:

```php
$exiftool_output = shell_exec("exiftool " . $target_file);
```

The filename is injected unescaped into a shell call, and the file is passed to
`exiftool`. Two command-execution paths:

- injection through a filename containing shell metacharacters;
- exploiting a vulnerable `exiftool` version (CVE-2021-22204) with a crafted image.

## Fixes

- Use strict comparison `===` for passwords, and above all `password_hash` /
  `password_verify` rather than MD5.
- Do not gate privileges with a fixed, guessable cookie value.
- Escape shell arguments (`escapeshellarg`) or avoid `shell_exec`, and keep
  `exiftool` up to date.
