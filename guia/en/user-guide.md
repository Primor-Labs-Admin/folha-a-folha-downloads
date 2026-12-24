# Folha a Folha: user guide

Version described: **1.0.2** (Windows, Linux and Android). Updated on 24 Dec 2026.

This guide has two readers: **people** who install and use Folha a Folha, and **support assistants** (including AI) who answer customers' questions. The illustrated step-by-step is in the [manual on the website](https://www.primorlabs.com.br/en/manual.html); plans and prices are at [primorlabs.com.br/en/precos.html](https://www.primorlabs.com.br/en/precos.html). This text only states what is safe to say; where something depends on the customer's device or was not tested, it says so.

## 1. What it is

Folha a Folha controls **print quotas per person and per printer**, in schools, companies and homes. It runs on a computer at your own site (Windows or Linux), with no cloud. The team uses it from the browser of a phone or computer, or through the client with its own window (Windows and Linux).

- **System computer:** the computer at the site where the program runs and where the real printers are installed. It must stay on and connected.
- **Manager:** whoever administers (printers, quotas, team, rules, reports). There can be more than one.
- **User:** a person with a quota. This is what the plan counts.

## 2. Installing

Every download comes with **30 free days**, no card needed. To download, the product page asks for an **email and a Brazilian CPF or CNPJ number** (to record the download; there is no payment at this step) and then gives the file link, valid for 15 minutes, together with the checksum (SHA256). It is always the latest version.

**Windows (10 version 1903 or newer, or 11; 64-bit).** Single installer `Folha-a-Folha-Windows-Setup.exe`: asks for administrator permission (allows the program through the Windows firewall on private networks), installs server and client (or just one), brings Python and SumatraPDF, and downloads Poppler and Ghostscript from their official sites at the end (internet needed). The Windows network must be set to **Private**. The installer is **not signed yet**: SmartScreen may warn about an "unknown publisher".

**Linux (Ubuntu, Linux Mint, Debian and derivatives; 64-bit, with systemd and CUPS).** `sudo apt install ./Folha-a-Folha-Linux.deb`. The installer asks whether to hide the real printers (default: no). The `folha-a-folha` service starts by itself. Optional: LibreOffice (Word, Excel, PowerPoint), Poppler (preview), sane-utils (scanner), avahi (Wi-Fi announcement). `ufw` firewall: `sudo ufw allow 8080/tcp`.

**Address:** `http://computer-IP:8080` (on the computer itself, `http://localhost:8080`). Reserving the computer's IP on the router is recommended.

**First sign-in:** the app asks for the language, the installation type ("This place only" is the usual one), the kind of place (school, company or other organization) and the place name, and creates the manager account (username and a password of 8 or more characters).

**Data:** kept outside the program folder. Windows: `C:\ProgramData\Primor Labs\Folha a Folha\dados`. Linux: `/var/lib/folha-a-folha`. Never delete it.

**Updating:** copy the data folder (on Linux, with the service stopped), download the new version and install it the same way (new installer on Windows; the same `apt install` command with the new `.deb` on Linux), check the version in the footer of the sign-in screen and reload (F5) open tabs. Updating was designed to keep the data, but **the backup beforehand is still the guarantee**.

## 3. The manager's first steps

1. Management, Printers, **Edit**: name, this computer's printer, group monthly quota, cost per page (optional). **Test mode** charges quota without printing on paper.
2. Management, Team: add people or approve **Create my account** requests. For many people at once, use **Import team from a spreadsheet** (.csv or .xlsx) or **Sync with the company directory** (LDAP / Active Directory, read-only). Both show a **preview** before saving, delete nobody, respect the plan's user limit (if it is exceeded, nothing is imported) and give each new person a temporary password, shown once. Send only name and username (or email); the organization is responsible for how the team's personal data is used (this is not legal advice).
3. Printers, **Split equally** or adjust each person's quota in Team.
4. Management, Settings, **Print control**: how to ask what each print is for (free text or list).
5. Installation style: **As a printer** (recommended) or **Browser only**.
6. Management, Month summary, **Print poster** (place name, QR code and address).
7. Test each device; then **Delete test prints** (Settings).

**Adding the "Folha a Folha" printer on each device** (only in the "as a printer" style): address in Management, Printers, in the form `http://IP:8080/ipp/print`. Windows: Add printer, "Select a shared printer by name", driver **Microsoft IPP Class Driver**. Linux: it shows up by itself or `sudo lpadmin -p Folha_a_Folha -E -v ipp://IP:8080/ipp/print -m everywhere`. Android: default print service turned on. **iPhone and iPad do not see the printer**: they send the file from the Print screen.

## 4. Quotas and exchanges

- A printed page counts **1**; **double-sided counts 2**.
- Warning at **80%**; blocks when it ends.
- The quota **restarts on the 1st of each month** and **does not carry over**.
- The sum of people's quotas never goes over the printer's **group quota**; what was given to nobody is the **reserve**.
- If the printer fails, the page **is not charged**. On Linux the app follows the queue and gives back by itself; on Windows the manager gives back in Reports, **Return pages**.
- Short of balance: ask the manager for an **increase** (approves all, part, or declines with a reason), or ask colleagues or the reserve for pages. The manager can also release or take pages from someone in the current month and allow a negative quota up to a limit.
- **Exchanges** (Management, Exchanges), three rules: **with a limit** (default: pass up to 50% of your own quota and receive up to 100%), **free between colleagues**, and **through the reserve** (up to 20 pages per person per month immediately; above that the manager decides).
- Exchanged pages are valid only for the month. **Selling or swapping pages for money is not allowed.**

## 5. Printing and scanning

**Printing.** Two ways: (a) from any program, through the "Folha a Folha" printer, then release the document in the app **on the same device**; (b) sending the file on the Print screen. Accepts PDF, JPG, PNG and Word, Excel, PowerPoint and LibreOffice files (office files need **LibreOffice** on the system computer; formatting may change a little). Other types: save as PDF.

- **Preview** of the sheets as they will come out, with confirmations (pages, sides, orientation, copies) before spending quota.
- **Proof:** print only the 1st sheet or 1 copy and decide whether to print the rest.
- **Several files** (up to 20) and **Release all**; the quota is checked for the total before sending: either everything fits, or nothing is sent.
- **Layout:** photos (1, 2, 4, 6 or 9 per sheet), banner over up to 16 sheets, 1, 2 or 4 PDF pages per sheet.
- **Size on the sheet:** Fit to sheet (default), Original 100%, or 25% to 200%.
- **Print as image:** for digital signatures that come out crooked on paper (slower; needs Poppler, MuPDF or Ghostscript).

**Scanning.** Uses the system computer's scanner (WIA on Windows, SANE on Linux), produces a multi-page PDF or an image and **does not use quota**. Features depend on the customer's scanner driver.

## 6. Management

Month summary (quota, distributed, printed, cost and month-by-month saving), cross-check with the printer's counter (SNMP by IP, or manual entry on a USB printer), **Reports** by period with filters, points of attention, spreadsheet and PDF (the PDF does not include file names), **Reports of abuse** (blocking, reporting a message, word filter), poster with a QR code, and Settings (kind of place, screen lock, privacy, license).

**Privacy.** The app **does not keep the content of files** (deleted after printing, within 12 hours if sent through the app, or at the queue deadline, 4 hours by default). The manager sees file name, pages, date, printer, cost and purpose, not the content. Data stays on the customer's computer; the only thing that leaves it is the license check. Account deletion: the name becomes "Person removed" and messages and file names are deleted.

## 7. License and plans

- With no key: **30 days**, in full, from installation.
- Key (starts with `FAF1.`) in Management, Settings, **License and activation**, **Activate**.
- Plans per **user** (a person with a quota): Casa up to 5, Pequeno 15, Médio 40, Grande 100, Rede 250. Over the limit: a warning for 30 days and then only adding new people is blocked; nobody stops printing. Prices: the website's pricing page.
- Expiry: a notice 15 days before and 15 days of grace; after that printing and releasing stop until a renewal key is pasted. **Nothing is deleted.**
- Every 7 days the app checks over the internet that the license is still active, sending only the license number, a computer code, the version and the system. With no internet it keeps going for 15 days. A license is valid on **one computer at a time** (**Use on this computer** to switch).

## 8. Common problems

| Symptom | What to check |
| --- | --- |
| Phone cannot open the address | Same Wi-Fi; program running; Private network and firewall allowed (Windows); `ufw allow 8080/tcp` (Linux); an address starting with `127.` only works on the computer itself |
| "Folha a Folha" printer does not show up | Style must be "As a printer"; some networks block the announcement: add it by address |
| I printed and it did not show in the app | Open the app on the same device; own computer login: the manager enters the name on their record in Team |
| "Printing is stopped" | Trial or license expired: paste the key; or **Use on this computer** / **Check now**. If the message says the license is **in use on another computer**, the key works on one computer at a time: **Use on this computer** moves the license here, and the other one stops |
| "Invalid key" | Paste the whole key, from `FAF1.` to the end |
| Word/Excel/PowerPoint refused | Install LibreOffice or save as PDF |
| Preview without drawn sheets | Install Poppler, MuPDF or Ghostscript |
| Scanner does not appear | Linux: `scanner` and `lp` groups, `sane-utils`; Windows: scanner working in Windows (WIA); models vary |
| Print button greyed out | Tick the preview confirmations; say what it is for |
| Old screen after updating | Reload the page (F5) |

## 9. Limits and what was tested (do not promise beyond this)

- Does not control **copying on the glass** of a multifunction printer.
- Only controls what goes through it: someone who prints straight to the real printer is only counted if it is closed to everyone except the system computer. On Linux the main manager can hide the printers; for network printers, lock them on the printer itself (rented printer: agree with the rental company).
- Depends on the system computer staying on.
- Windows: charged on sending and manual give-back; Linux: follows the queue and gives back by itself.
- **Tested:** the Windows installer on a real Windows and the Linux package on a real Ubuntu, both with a real printer and scanner; the Android APK on a real phone; team import from a .csv spreadsheet on Windows. **Not covered:** a .xlsx made in Excel, a real Active Directory, the Linux own window and tray icon on every desktop environment, every printer and scanner model, screen readers, varied phones. Ask the customer to test with their own devices before depending on the system.
- **Android:** an app installed directly from the APK, **outside the Google Play store** (it is not on the store yet); it only opens the server's screen, which still needs Windows or Linux on the same network. If you installed the old test APK, uninstall it before installing the new one. **iPhone and iPad:** browser only, without the Folha a Folha printer. There is no iPhone app.
- The Windows installer is not signed.

## 10. For support assistants (including AI)

- Answer in plain, direct language. Ask first: **operating system, version (footer of the sign-in screen), the exact message and what the person did**.
- Use only what is in this guide and in the manual. If you do not know, say so and point to support: **contato@primorlabs.com.br**.
- **Do not promise** a fix, a deadline, compatibility with a printer or scanner model, or behavior on a device that was not tested. Say what was only simulated.
- **Do not ask for** passwords, the full activation key, or data about students or employees. Never tell anyone to delete the data folder.
- **Price, discount, billing and refunds:** point to the pricing page and to support; do not invent amounts.
- **Cancellation and withdrawal:** people who buy through the site have 14 days to withdraw and get their money back. The request is made by email to support; the steps are on the site's "How to cancel" page (primorlabs.com.br/en/como-cancelar.html). The 14 days count only from the first purchase, not from each monthly payment. After that there is no refund: the customer uses the app until the end of the period already paid. People who pay by card on a subscription can stop the renewal at any time, with no refund, through the same route (the How to cancel page). Do not promise a bank refund time.
- **Law and taxes:** Primor Labs is not a lawyer or an accountant; recommend consulting a professional.
- **Competitors:** verifiable facts only; no adjectives and no quotes from other companies.
- **Never** say the app is fully accessible to screen readers, that it works as a printer on iPhone, or that the Android app is on the Google Play store.

Contact: contato@primorlabs.com.br
