<p align="center">
  <img src="images/network-walks-logo.png" alt="Network Walks" width="320">
</p>

# Week 2 — Project Module 2: Footprinting & Reconnaissance with the Google Hacking Database (GHDB)

This project documents a footprinting and reconnaissance exercise using **Google Dorks** from the
**Google Hacking Database (GHDB)**. The goal was to practise *passive* information gathering —
discovering what is publicly exposed on the internet using nothing but crafted search-engine queries,
without ever sending traffic to the targets themselves.

> ⚠️ **Responsible-use note.** Task 1 deals with internet-exposed cameras. The live links discovered
> during the exercise have been **redacted** in this public write-up. Publishing live, accessible links
> to other people's devices would facilitate unauthorised access and violate their privacy — and in
> most jurisdictions (including Nigeria's Cybercrime Act, 2015) accessing a system without authorisation
> is a criminal offence. What is shown here is the **methodology**: the dork used and the type of device
> it surfaced. The dorks themselves are already published publicly in the GHDB.

---

## Task 1 — Locating internet-exposed security cameras (methodology only)

**Objective:** Use GHDB dorks to identify how misconfigured, internet-facing cameras become publicly
discoverable, and document the dork used for each case. **Live target links are intentionally redacted.**

| No. | Device / platform surfaced | Relevant Dork | Login prompt present? |
|----|-----------------------------|---------------|-----------------------|
| 1  | webcamXP server             | `intitle:"webcamXP" inurl:8080` | No |
| 2  | Generic networked webcam    | `intitle:"Webcam" inurl:WebCam.htm` | No |
| 3  | IP camera web UI            | `intitle:"Device(IP CAMERA)" "language" -com\|net` | Yes |
| 4  | IP camera web UI            | `intitle:"Device(IP CAMERA)" "language" -com\|net` | Yes |
| 5  | Multi-view webcam page      | `inurl:/multi.html intitle:webcam` | No |
| 6  | webcamXP server             | `intitle:"webcamXP" inurl:8080` | No |
| 7  | webcamXP server             | `intitle:"webcamXP" inurl:8080` | No |
| 8  | webcamXP server             | `intitle:"webcamXP" inurl:8080` | Yes |
| 9  | Yawcam server               | `intitle:"yawcam" "It's a webcam!" "user" "pass"` | Yes |
| 10 | Multi-view webcam page      | `inurl:/multi.html intitle:webcam` | No |

**Key takeaway (defender's view):** these devices are discoverable only because of weak configuration —
default or missing credentials, unnecessary remote web access, and unpatched firmware. The fix is to
change default passwords, disable internet-facing web UIs that aren't needed, place cameras behind a VPN,
and keep firmware updated so the device is never indexed in the first place.

---

## Task 2 — Locating downloadable Mathematics eBooks (PDF)

**Objective:** Use GHDB dorks to find legally downloadable, publicly available mathematics eBooks and
lecture notes in PDF format.

| No. | Link | Relevant Dork |
|----|------|---------------|
| 1  | https://www.skylineuniversity.ac.ae/pdf/math/ | `intitle:index.of "parent directory" mathematics pdf` |
| 2  | https://education.giakonda.org.uk/Maths/math7.pdf | `intitle:index.of "parent directory" mathematics pdf` |
| 3  | https://people.tamu.edu/~florent/teaching/lecture_notes/300lecture_notes.pdf | `intitle:"lecture notes" mathematics filetype:pdf` |
| 4  | https://viterick.wordpress.com/wp-content/uploads/2010/10/a-first-course-in-linear-algebra-rob-beezer.pdf | `intitle:"a first course in" "linear algebra" filetype:pdf` |
| 5  | https://mcs.une.edu.au/~pmth213/Lectures/Lecture%20Notes%20.pdf | `intitle:"a first course in" "linear algebra" filetype:pdf` |
| 6  | https://www.math.stonybrook.edu/~aknapp/download/b2-alg-inside.pdf | `inurl:handouts math filetype:pdf` |
| 7  | https://www.siyavula.com/downloads/books/maths/Gr9A_Mathematics_Learner_Eng.pdf | `inurl:handouts math filetype:pdf` |
| 8  | https://www-labs.iro.umontreal.ca/~grabus/courses/ift6760_files/LANotes.lerner.pdf | `allintitle: linear algebra lecture notes pdf` |
| 9  | https://people.math.wisc.edu/~angenent/Free-Lecture-Notes/free221.pdf | `"GNU Free Documentation License" mathematics filetype:pdf` |
| 10 | https://dn710709.ca.archive.org/0/items/LinearAlgebraAntonApplicationsVersion11thC2014Txtbk/Linear%20Algebra%20Anton%20%20Applications%20Version%2011th%20c2014%20txtbk.pdf | `site:archive.org mathematics textbook "public domain"` |

---

## Tools & concepts used

- **Google Hacking Database (GHDB)** — public repository of search queries (Exploit-DB / OffSec)
- **Google Dorks / advanced operators** — `intitle:`, `inurl:`, `filetype:`, `site:`, `index.of`
- **Passive reconnaissance** — gathering public information without interacting with the target

---

*Completed as part of the Network Walks cybersecurity training programme.*
