script started on 2026-12-08 01:34:46+00:00 [TERM="xterm" TTY="/dev/pts/0" COLUMNS="270" LINES="62"]
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mpwd[27mpwd
[?2004l
/home/user/saved_files/final-exam
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mcat START-HERE.md[27mcat START-HERE.md
[?2004l
# Maplewood SOC Analyst Final Examination
Exam ID: MHS-F26-X2L6P4H9

Use CyLab Webshell to inspect the supplied synthetic evidence only. Do not execute ELF samples or memory bytes. No external targets. Use your assigned package only. Submit final-exam.md and terminal-evidence.md in final-exam/ in your private GitHub portfolio. No prose, reports or screenshots. Record actual commands and output. Do not include credentials.

Extract the ZIP in your webshell using an instructor-approved transfer method. Run commands from the extracted folder. If available, start `script -q terminal-evidence.md` before working and type `exit` when finished; otherwise copy commands and raw output into terminal-evidence.md.

## Week 08 Web traffic
Inspect evidence/http.txt using grep or other shell text tools.

- `08.status`: Status code of the response containing Set-Cookie
- `08.cookie`: Cookie name
- `08.token`: Cookie value
- `08.redirect`: Location header value
- `08.missing`: Missing cookie attribute from Secure, HttpOnly, SameSite

## Week 09 SQL evidence
Inspect evidence/access.log; decode URL parameters using Python urllib.parse.

- `09.event`: Event ID containing UNION injection
- `09.input`: Decoded last_name value for that event
- `09.source`: Source IP of that event
- `09.tautology`: Event ID containing a tautology
- `09.normal`: Event ID containing ordinary input

## Week 10 Binary inspection
Inspect evidence/monitor.elf using file, readelf, strings, xxd and sha256sum. Static only.

- `10.magic`: First four bytes in lowercase hex without spaces
- `10.entry`: ELF entry point in hexadecimal as printed by readelf
- `10.machine`: Machine field exactly as printed by readelf
- `10.marker`: Printable string beginning MHS-BIN-
- `10.hash`: First eight lowercase characters of SHA-256

## Week 11 Memory evidence
Inspect evidence/memory-layout.txt and evidence/memory.hex using Python bytes and struct.

- `11.boundary`: First offset outside buffer in decimal
- `11.return`: Saved return address decoded as lowercase hex with 0x prefix
- `11.nops`: Number of consecutive 0x90 bytes starting at buffer offset zero
- `11.outside`: Number of captured bytes outside buffer
- `11.marker`: ASCII marker in final eight bytes

## Week 12 Reverse engineering
Inspect evidence/pharma.elf using strings, xxd, base64 and sha256sum. Static only.

- `12.magic`: First four bytes in lowercase hex without spaces
- `12.network`: Embedded HTTPS URL
- `12.path`: Embedded /tmp/ path
- `12.decoded`: Decoded base64 content following ENC:
- `12.hash`: First eight lowercase characters of SHA-256

## Week 13 Ledger evidence
Inspect evidence/wallet_history.csv and evidence/ledger-tip.txt using shell or Python CSV tools. Ledger is synthetic.

- `13.hash`: First eight lowercase characters of ledger SHA-256
- `13.total`: Total incoming amount in satoshis
- `13.unmatched`: Receipt ID with no onward transfer referencing it
- `13.confirmations`: Confirmations for unmatched receipt at supplied tip
- `13.fee`: Fee in satoshis of the first onward transfer

[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mls -l evidence/[27mls -l evidence/
[?2004l
total 56
-rw-r--r-- 1 user user   317 Dec  7 22:31 access.log
-rw-r--r-- 1 user user   259 Dec  7 22:31 http.txt
-rw-r--r-- 1 user user     7 Dec  7 22:31 ledger-tip.txt
-rw-r--r-- 1 user user   202 Dec  7 22:31 memory-layout.txt
-rw-r--r-- 1 user user   336 Dec  7 22:31 memory.hex
-rw-r--r-- 1 user user 15624 Dec  7 22:31 monitor.elf
-rw-r--r-- 1 user user 15624 Dec  7 22:31 pharma.elf
-rw-r--r-- 1 user user   227 Dec  7 22:31 wallet_history.csv
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mcat final-exam.md[27mcat final-exam.md
[?2004l
# Final exam

Exam ID: MHS-F26-X2L6P4H9

## 08 Web traffic
08.status:
08.cookie:
08.token:
08.redirect:
08.missing:

## 09 SQL evidence
09.event:
09.input:
09.source:
09.tautology:
09.normal:

## 10 Binary inspection
10.magic:
10.entry:
10.machine:
10.marker:
10.hash:

## 11 Memory evidence
11.boundary:
11.return:
11.nops:
11.outside:
11.marker:

## 12 Reverse engineering
12.magic:
12.network:
12.path:
12.decoded:
12.hash:

## 13 Ledger evidence
13.hash:
13.total:
13.unmatched:
13.confirmations:
13.fee:
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ V~~   [7mcat evidence/http.txt[27mcat evidence/http.txt
[?2004l
GET /portal HTTP/1.1
Host: portal.example.invalid

HTTP/1.1 200 OK
Content-Type: text/html

POST /login HTTP/1.1
Host: portal.example.invalid

HTTP/1.1 302 Found
Location: /portal/x2l6p4h9
Set-Cookie: MHS_X2L6=388d2a6f07221f72384549e0; HttpOnly; SameSite=Lax
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mgrep -nE 'HTTP/|Set-Cookie:|Location:' evidence/http.txt[27mgrep -nE 'HTTP/|Set-Cookie:|Location:' evidence/http.txt
[?2004l
[32m[K1[m[K[36m[K:[m[KGET /portal [01;31m[KHTTP/[m[K1.1
[32m[K4[m[K[36m[K:[m[K[01;31m[KHTTP/[m[K1.1 200 OK
[32m[K7[m[K[36m[K:[m[KPOST /login [01;31m[KHTTP/[m[K1.1
[32m[K10[m[K[36m[K:[m[K[01;31m[KHTTP/[m[K1.1 302 Found
[32m[K11[m[K[36m[K:[m[K[01;31m[KLocation:[m[K /portal/x2l6p4h9
[32m[K12[m[K[36m[K:[m[K[01;31m[KSet-Cookie:[m[K MHS_X2L6=388d2a6f07221f72384549e0; HttpOnly; SameSite=Lax
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mnano final-exam.md[27mnano final-exam.md
[?2004l
[?2004h[?1049h[22;0;0t[1;62r(B[m[4l[?7h[39;49m[?1h=[?1h=[?25l[39;49m(B[m[H[2J[60;129H(B[0;7m[ Reading... ](B[m[60;127H(B[0;7m[ Read 45 lines ](B[m[H(B[0;7m  GNU nano 8.7.1 [115bfinal-exam.md [123b [1;269H(B[m
[61d(B[0;7m^G(B[m Help[61;19H(B[0;7m^O(B[m Write Out[37G(B[0;7m^F(B[m Where Is[55G(B[0;7m^K(B[m Cut[61;73H(B[0;7m^T(B[m Execute[61;91H(B[0;7m^C(B[m Location[109G(B[0;7mM-U(B[m Undo[61;127H(B[0;7mM-A(B[m Set Mark[145G(B[0;7mM-](B[m To Bracket    (B[0;7mM-B(B[m Previous[181G(B[0;7mLeft(B[m Back[61;199H(B[0;7m^Left(B[m Prev Word   (B[0;7m^A(B[m Home[61;235H(B[0;7m^P(B[m Prev Line[253G(B[0;7mM-Up(B[m Scroll Up
[62d(B[0;7m^X(B[m Exit[62;19H(B[0;7m^R(B[m Read File[37G(B[0;7m^\(B[m Replace[62;55H(B[0;7m^U(B[m Paste[62;73H(B[0;7m^J(B[m Justify[62;91H(B[0;7m^/(B[m Go To Line     (B[0;7mM-E(B[m Redo[62;127H(B[0;7mM-6(B[m Copy[62;145H(B[0;7m^B(B[m Where Was[163G(B[0;7mM-F(B[m Next[62;181H(B[0;7mRight(B[m Forward     (B[0;7m^Right(B[m Next Word  (B[0;7m^E(B[m End[62;235H(B[0;7m^N(B[m Next Line[253G(B[0;7mM-Down(B[m Scroll Dow[?7ln[?7h
[2d(B[0;1m[33m# Final exam
[4d[39m(B[mExam ID: MHS-F26-X2L6P4H9
[6d(B[0;1m[33m## 08 Web traffic
[7d[39m(B[m08.status:
[8d08.cookie:
[9d08.token:
[10d08.redirect:
[11d08.missing:
[13d(B[0;1m[33m## 09 SQL evidence
[14d[39m(B[m09.event:
[15d09.input:
[16d09.source:
[17d09.tautology:
[18d09.normal:
[20d(B[0;1m[33m## 10 Binary inspection
[21d[39m(B[m10.magic:
[22d10.entry:
[23d10.machine:
[24d10.marker:
[25d10.hash:
[27d(B[0;1m[33m## 11 Memory evidence
[28d[39m(B[m11.boundary:
[29d11.return:
[30d11.nops:
[31d11.outside:
[32d11.marker:
[34d(B[0;1m[33m## 12 Reverse engineering
[35d[39m(B[m12.magic:
[36d12.network:
[37d12.path:
[38d12.decoded:
[39d12.hash:
[41d(B[0;1m[33m## 13 Ledger evidence
[42d[39m(B[m13.hash:
[43d13.total:
[44d13.unmatched:
[45d13.confirmations:
[46d13.fee:
[2d[?12l[?25h[?25l[?12l[?25h[3d[?25l[?12l[?25h[4d[?25l[?12l[?25h[5d[?25l[?12l[?25h[6d[?25l[?12l[?25h[7d[?25l[?12l[?25h[8d[?25l[?12l[?25h[A[?25l[?12l[?25h0[?25l[?12l[?25h8[?25l[?12l[?25h.[?25l[?12l[?25hs[?25l[?12l[?25ht[?25l[?12l[?25ha[?25l[?12l[?25ht[?25l[?12l[?25hu[?25l[?12l[?25hs[?25l[?12l[?25h:[?25l[?12l[?25h
[8d[?25l[?12l[?25h0[?25l[60d[K[?12l[?25h[8d08[?25l[?12l[?25h.[?25l[?12l[?25hc[?25l[?12l[?25h[?25l[?12l[?25h[?25l[?12l[?25h[?25l[?12l[?25h[?25l[?12l[?25h[7;11H[?25l[1;147H(B[0;7m*[269G(B[m[?12l[?25h[7;11H3[?25l[?12l[?25h0[?25l[?12l[?25h2[?25l[?12l[?25h[?25l[?12l[?25h[8d[?25l[?12l[?25h[A30[?25l[?12l[?25h[?25l[?12l[?25h[?25l[?12l[?25h 302[?25l[?12l[?25h[8d[?25l[?12l[?25h [?25l[?12l[?25hM[?25l[?12l[?25hH[?25l[?12l[?25hS[?25l[?12l[?25h_[?25l[?12l[?25hX[?25l[?12l[?25h2[?25l[?12l[?25hL[?25l[?12l[?25h6[?25l[?12l[?25h[9;10H[?25l[?12l[?25h
[10d[?25l[?12l[?25h[A[?25l[?12l[?25h[8;20H[?25l[?12l[?25h
[9d[?25l[?12l[?25h[10d[?25l[?12l[?25h0[?25l[?12l[?25h[A[?25l[?12l[?25h8[?25l[?12l[?25h.[?25l[?12l[?25ht[?25l[?12l[?25ho[?25l[?12l[?25hk[?25l[?12l[?25he[?25l[?12l[?25hn[?25l[?12l[?25h:[?25l[?12l[?25h [?25l388d2a6f07221f72384549e0[?12l[?25h[?25l[?12l[?25h[10;13H[?25l[?12l[?25h [?25l/portal/x2l6p4h9[?12l[?25h[?25l[?12l[?25h[11;12H[?25l[?12l[?25h [?25lSecure[?12l[?25h[?25l[61;19H [11b[37G [10b[55G(B[0;7mM-D(B[m DOS Format[14X[61;91H [10b[61;111H(B[0;7mA(B[m Append[61;127H [11b[145G[14X[61;167HBackup File [11b[61;199H[18X[61;217H(B[0;7m^T(B[m Browse[K[62;2H(B[0;7mC(B[m Cancel[62;19H [11b[37G [9b[62;55H(B[0;7mM-M(B[m Mac Format[14X[62;91H [12b[111G(B[0;7mP(B[m Prepend[127G [7b[62;145H [11b[163G(B[0;7m^Q(B[m Discard buffer[K[61;226H
[A(B[0;7mWrite to File: final-exam.md [240b [60;29H(B[m[?12l[?25h[?25l[60;128H[1K (B[0;7m[ Writing... ](B[m[K[1;147H(B[0;7m [269G(B[m[60;127H(B[0;7m[ Wrote 45 lines ](B[m[61;19H(B[0;7m^O(B[m Write Out[37G(B[0;7m^F(B[m Where Is[55G(B[0;7m^K(B[m Cut [11b(B[0;7m^T(B[m Execute[61;91H(B[0;7m^C(B[m Location[61;111H(B[0;7mU(B[m Undo  [61;127H(B[0;7mM-A(B[m Set Mark[145G(B[0;7mM-](B[m To Bracket[61;167HPrevious      (B[0;7mLeft(B[m Back[61;199H(B[0;7m^Left(B[m Prev Word   (B[0;7m^A(B[m Home  [61;235H(B[0;7m^P(B[m Prev Line[253G(B[0;7mM-Up(B[m Scroll Up[62;2H(B[0;7mX(B[m Exit  [62;19H(B[0;7m^R(B[m Read File[37G(B[0;7m^\(B[m Replace[62;55H(B[0;7m^U(B[m Paste [9b(B[0;7m^J(B[m Justify[62;91H(B[0;7m^/(B[m Go To Line[111G(B[0;7mE(B[m Redo   [127G(B[0;7mM-6(B[m Copy[62;145H(B[0;7m^B(B[m Where Was[163G(B[0;7mM-F(B[m Next [9b(B[0;7mRight(B[m Forward     (B[0;7m^Right(B[m Next Word  (B[0;7m^E(B[m End[62;235H(B[0;7m^N(B[m Next Line[253G(B[0;7mM-Down(B[m Scroll Dow[?7ln[?7h[?12l[?25h[11;19H[?25l
[60d[J[62d[?12l[?25h[62;1H[?1049l[23;0;0t
[?1l>[?2004l[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mcat final-exam.md[27mcat final-exam.md
[?2004l
# Final exam

Exam ID: MHS-F26-X2L6P4H9

## 08 Web traffic
08.status: 302
08.cookie: MHS_X2L6
08.token: 388d2a6f07221f72384549e0
08.redirect: /portal/x2l6p4h9
08.missing: Secure

## 09 SQL evidence
09.event:
09.input:
09.source:
09.tautology:
09.normal:

## 10 Binary inspection
10.magic:
10.entry:
10.machine:
10.marker:
10.hash:

## 11 Memory evidence
11.boundary:
11.return:
11.nops:
11.outside:
11.marker:

## 12 Reverse engineering
12.magic:
12.network:
12.path:
12.decoded:
12.hash:

## 13 Ledger evidence
13.hash:
13.total:
13.unmatched:
13.confirmations:
13.fee:
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ V [7mcat evidence/access.log[27mcat evidence/access.log
[?2004l
298735 192.0.2.228 GET /appointments?last_name=Jones%27%20-- HTTP/1.1
142477 192.0.2.183 GET /appointments?last_name=%27%20UNION%20SELECT%20NULL%2C7739%2CNULL%20-- HTTP/1.1
800677 192.0.2.114 GET /appointments?last_name=%27%20OR%20%271%27%3D%271 HTTP/1.1
608132 192.0.2.195 GET /appointments?last_name=Smith HTTP/1.1
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mpython3 -c 'from urllib.parse import unquote; print(unquote(open("evidence/access.log").read()))'[27mpython3 -c 'from urllib.parse import unquote; print(unquote(open("evidence/access.log").read()))'
[?2004l
298735 192.0.2.228 GET /appointments?last_name=Jones' -- HTTP/1.1
142477 192.0.2.183 GET /appointments?last_name=' UNION SELECT NULL,7739,NULL -- HTTP/1.1
800677 192.0.2.114 GET /appointments?last_name=' OR '1'='1 HTTP/1.1
608132 192.0.2.195 GET /appointments?last_name=Smith HTTP/1.1

[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [K^C[?2004l
[?2004h[?2004l

[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mnano final-exam.md[27mnano final-exam.md
[?2004l
[?2004h[?1049h[22;0;0t[1;62r(B[m[4l[?7h[39;49m[?1h=[?1h=[?25l[39;49m(B[m[H[2J[60;129H(B[0;7m[ Reading... ](B[m[60;127H(B[0;7m[ Read 45 lines ](B[m[H(B[0;7m  GNU nano 8.7.1 [115bfinal-exam.md [123b [1;269H(B[m
[61d(B[0;7m^G(B[m Help[61;19H(B[0;7m^O(B[m Write Out[37G(B[0;7m^F(B[m Where Is[55G(B[0;7m^K(B[m Cut[61;73H(B[0;7m^T(B[m Execute[61;91H(B[0;7m^C(B[m Location[109G(B[0;7mM-U(B[m Undo[61;127H(B[0;7mM-A(B[m Set Mark[145G(B[0;7mM-](B[m To Bracket    (B[0;7mM-B(B[m Previous[181G(B[0;7mLeft(B[m Back[61;199H(B[0;7m^Left(B[m Prev Word   (B[0;7m^A(B[m Home[61;235H(B[0;7m^P(B[m Prev Line[253G(B[0;7mM-Up(B[m Scroll Up
[62d(B[0;7m^X(B[m Exit[62;19H(B[0;7m^R(B[m Read File[37G(B[0;7m^\(B[m Replace[62;55H(B[0;7m^U(B[m Paste[62;73H(B[0;7m^J(B[m Justify[62;91H(B[0;7m^/(B[m Go To Line     (B[0;7mM-E(B[m Redo[62;127H(B[0;7mM-6(B[m Copy[62;145H(B[0;7m^B(B[m Where Was[163G(B[0;7mM-F(B[m Next[62;181H(B[0;7mRight(B[m Forward     (B[0;7m^Right(B[m Next Word  (B[0;7m^E(B[m End[62;235H(B[0;7m^N(B[m Next Line[253G(B[0;7mM-Down(B[m Scroll Dow[?7ln[?7h
[2d(B[0;1m[33m# Final exam
[4d[39m(B[mExam ID: MHS-F26-X2L6P4H9
[6d(B[0;1m[33m## 08 Web traffic
[7d[39m(B[m08.status: 302
[8d08.cookie: MHS_X2L6
[9d08.token: 388d2a6f07221f72384549e0
[10d08.redirect: /portal/x2l6p4h9
[11d08.missing: Secure
[13d(B[0;1m[33m## 09 SQL evidence
[14d[39m(B[m09.event:
[15d09.input:
[16d09.source:
[17d09.tautology:
[18d09.normal:
[20d(B[0;1m[33m## 10 Binary inspection
[21d[39m(B[m10.magic:
[22d10.entry:
[23d10.machine:
[24d10.marker:
[25d10.hash:
[27d(B[0;1m[33m## 11 Memory evidence
[28d[39m(B[m11.boundary:
[29d11.return:
[30d11.nops:
[31d11.outside:
[32d11.marker:
[34d(B[0;1m[33m## 12 Reverse engineering
[35d[39m(B[m12.magic:
[36d12.network:
[37d12.path:
[38d12.decoded:
[39d12.hash:
[41d(B[0;1m[33m## 13 Ledger evidence
[42d[39m(B[m13.hash:
[43d13.total:
[44d13.unmatched:
[45d13.confirmations:
[46d13.fee:
[2d[?12l[?25h[?25l[?12l[?25h[?25l[?12l[?25h[3d[?25l[?12l[?25h[4d[?25l[?12l[?25h[5d[?25l[?12l[?25h[6d[?25l[?12l[?25h[7d[?25l[?12l[?25h[8d[?25l[?12l[?25h[9d[?25l[?12l[?25h[10d[?25l[?12l[?25h[11d[?25l[?12l[?25h[12d[?25l[?12l[?25h[13d[?25l[?12l[?25h[14d[?25l[?12l[?25h[15d[?25l[?12l[?25h[16d[?25l[?12l[?25h[17d[?25l[?12l[?25h[18d[?25l[?12l[?25h[19d[?25l[?12l[?25h[A[?25l[60d[K[?12l[?25h[17d[?25l[?12l[?25h[A[?25l[?12l[?25h[A[?25l[?12l[?25h[A[?25l[?12l[?25h0[?25l[?12l[?25h9[?25l[?12l[?25h.[?25l[?12l[?25he[?25l[?12l[?25hv[?25l[?12l[?25he[?25l[?12l[?25hn[?25l[?12l[?25ht[?25l[?12l[?25h:[?25l[?12l[?25h
[15d[?25l[?12l[?25h0[?25l[?12l[?25h9[?25l[?12l[?25h.[?25l[?12l[?25h[?25l[?12l[?25h[?25l[?12l[?25h[?25l[?12l[?25h[14;10H[?25l[1;147H(B[0;7m*[269G(B[m[?12l[?25h[14;11H[?25l142477[?12l[?25h[?25l[?12l[?25h
[15d[?25l[?12l[?25h[16d[?25l[?12l[?25h0[?25l[?12l[?25h[A[?25l[?12l[?25h9[?25l[?12l[?25h.[?25l[?12l[?25hi[?25l[?12l[?25hn[?25l[?12l[?25hp[?25l[?12l[?25hu[?25l[?12l[?25ht[?25l[?12l[?25h:[?25l[?12l[?25h
[16d[?25l[?12l[?25h[15;10H[?25l[?12l[?25h [62;1H[?1049l[23;0;0t
[?1l>[?1049h[22;0;0t[1;60r[?12l[?25h[39;49m(B[m[4l[?7h[H[2J[?2004h[?1h=[?1h=(B[0;7m  GNU nano 8.7.1 [115bfinal-exam.md * [121b [1;269H(B[m
[2d(B[0;1m[33m# Final exam
[4d[39m(B[mExam ID: MHS-F26-X2L6P4H9
[6d(B[0;1m[33m## 08 Web traffic
[7d[39m(B[m08.status: 302
[8d08.cookie: MHS_X2L6
[9d08.token: 388d2a6f07221f72384549e0
[10d08.redirect: /portal/x2l6p4h9
[11d08.missing: Secure
[13d(B[0;1m[33m## 09 SQL evidence
[14d[39m(B[m09.event: 142477
[15d09.input:
[16d09.source:
[17d09.tautology:
[18d09.normal:
[20d(B[0;1m[33m## 10 Binary inspection
[21d[39m(B[m10.magic:
[22d10.entry:
[23d10.machine:
[24d10.marker:
[25d10.hash:
[27d(B[0;1m[33m## 11 Memory evidence
[28d[39m(B[m11.boundary:
[29d11.return:
[30d11.nops:
[31d11.outside:
[32d11.marker:
[34d(B[0;1m[33m## 12 Reverse engineering
[35d[39m(B[m12.magic:
[36d12.network:
[37d12.path:
[38d12.decoded:
[39d12.hash:
[41d(B[0;1m[33m## 13 Ledger evidence
[42d[39m(B[m13.hash:
[43d13.total:
[44d13.unmatched:
[45d13.confirmations:
[46d13.fee:
[59d(B[0;7m^G(B[m Help[59;19H(B[0;7m^O(B[m Write Out[37G(B[0;7m^F(B[m Where Is[55G(B[0;7m^K(B[m Cut[59;73H(B[0;7m^T(B[m Execute[59;91H(B[0;7m^C(B[m Location[109G(B[0;7mM-U(B[m Undo[59;127H(B[0;7mM-A(B[m Set Mark[145G(B[0;7mM-](B[m To Bracket    (B[0;7mM-B(B[m Previous[181G(B[0;7mLeft(B[m Back[59;199H(B[0;7m^Left(B[m Prev Word   (B[0;7m^A(B[m Home[59;235H(B[0;7m^P(B[m Prev Line[253G(B[0;7mM-Up(B[m Scroll Up
[60d(B[0;7m^X(B[m Exit[60;19H(B[0;7m^R(B[m Read File[37G(B[0;7m^\(B[m Replace[60;55H(B[0;7m^U(B[m Paste[60;73H(B[0;7m^J(B[m Justify[60;91H(B[0;7m^/(B[m Go To Line     (B[0;7mM-E(B[m Redo[60;127H(B[0;7mM-6(B[m Copy[60;145H(B[0;7m^B(B[m Where Was[163G(B[0;7mM-F(B[m Next[60;181H(B[0;7mRight(B[m Forward     (B[0;7m^Right(B[m Next Word  (B[0;7m^E(B[m End[60;235H(B[0;7m^N(B[m Next Line[253G(B[0;7mM-Down(B[m Scroll Dow[?7ln[?7h[?25l[?12l[?25h[15;11H[?25l[?12l[?25h[?25l' UNION SELECT NULL,7739,NULL --[?12l[?25h[?25l[?12l[?25h[16;11H[?25l[?12l[?25h [?25l192.0.2.183[?12l[?25h[?25l[?12l[?25h[17;14H[?25l[?12l[?25h [?25l800677[?12l[?25h[?25l[?12l[?25h[18;11H[?25l[?12l[?25h [?25l[?12l[?25h[44m  [49m(B[m[?25l  608132[?12l[?25h[?25l[?12l[?25h[?25l[?12l[?25h[?25l[?12l[?25h[?25l[?12l[?25h[?25l[?12l[?25h[?25l[?12l[?25h[?25l[?12l[?25h[?25l[?12l[?25h[1P[?25l[?12l[?25h [?25l[?12l[?25h6[?25l[?12l[?25h
[19d[?25l[?12l[?25h[20;13H[?25l[?12l[?25h[21;10H[?25l[?12l[?25h [?25l[59;19H [11b[37G [10b[55G(B[0;7mM-D(B[m DOS Format[14X[59;91H [10b[59;111H(B[0;7mA(B[m Append[59;127H [11b[145G[14X[59;167HBackup File [11b[59;199H[18X[59;217H(B[0;7m^T(B[m Browse[K[60;2H(B[0;7mC(B[m Cancel[60;19H [11b[37G [9b[60;55H(B[0;7mM-M(B[m Mac Format[14X[60;91H [12b[111G(B[0;7mP(B[m Prepend[127G [7b[60;145H [11b[163G(B[0;7m^Q(B[m Discard buffer[K[59;226H
[A(B[0;7mWrite to File: final-exam.md [240b [58;29H(B[m[?12l[?25h[?25l[?12l[?25h[?25l[58;128H[1K (B[0;7m[ Writing... ](B[m[K[1;147H(B[0;7m [269G(B[m[58;127H(B[0;7m[ Wrote 45 lines ](B[m[59;19H(B[0;7m^O(B[m Write Out[37G(B[0;7m^F(B[m Where Is[55G(B[0;7m^K(B[m Cut [11b(B[0;7m^T(B[m Execute[59;91H(B[0;7m^C(B[m Location[59;111H(B[0;7mU(B[m Undo  [59;127H(B[0;7mM-A(B[m Set Mark[145G(B[0;7mM-](B[m To Bracket[59;167HPrevious      (B[0;7mLeft(B[m Back[59;199H(B[0;7m^Left(B[m Prev Word   (B[0;7m^A(B[m Home  [59;235H(B[0;7m^P(B[m Prev Line[253G(B[0;7mM-Up(B[m Scroll Up[60;2H(B[0;7mX(B[m Exit  [60;19H(B[0;7m^R(B[m Read File[37G(B[0;7m^\(B[m Replace[60;55H(B[0;7m^U(B[m Paste [9b(B[0;7m^J(B[m Justify[60;91H(B[0;7m^/(B[m Go To Line[111G(B[0;7mE(B[m Redo   [127G(B[0;7mM-6(B[m Copy[60;145H(B[0;7m^B(B[m Where Was[163G(B[0;7mM-F(B[m Next [9b(B[0;7mRight(B[m Forward     (B[0;7m^Right(B[m Next Word  (B[0;7m^E(B[m End[60;235H(B[0;7m^N(B[m Next Line[253G(B[0;7mM-Down(B[m Scroll Dow[?7ln[?7h[?12l[?25h[21;11H[?25l
[58d[J[60d[?12l[?25h[60;1H[?1049l[23;0;0t
[?1l>[?2004l[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ ^C[?2004l
[?2004h[?2004l

[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mcat final-exam.md[27mcat final-exam.md
[?2004l
# Final exam

Exam ID: MHS-F26-X2L6P4H9

## 08 Web traffic
08.status: 302
08.cookie: MHS_X2L6
08.token: 388d2a6f07221f72384549e0
08.redirect: /portal/x2l6p4h9
08.missing: Secure

## 09 SQL evidence
09.event: 142477
09.input: ' UNION SELECT NULL,7739,NULL --
09.source: 192.0.2.183
09.tautology: 800677
09.normal: 608132

## 10 Binary inspection
10.magic: 
10.entry:
10.machine:
10.marker:
10.hash:

## 11 Memory evidence
11.boundary:
11.return:
11.nops:
11.outside:
11.marker:

## 12 Reverse engineering
12.magic:
12.network:
12.path:
12.decoded:
12.hash:

## 13 Ledger evidence
13.hash:
13.total:
13.unmatched:
13.confirmations:
13.fee:
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mfile evidence/monitor.elf[27mfile evidence/monitor.elf
[?2004l
evidence/monitor.elf: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=c7072c653525b02d0cc4545d16df07589494922e, for GNU/Linux 3.2.0, not stripped
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mxxd -p -l 4 evidence/monitor.elf[27mxxd -p -l 4 evidence/monitor.elf
[?2004l
7f454c46
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mreadelf -h evidence/monitor.elf[27mreadelf -h evidence/monitor.elf
[?2004l
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              EXEC (Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Version:                           0x1
  Entry point address:               0x401020
  Start of program headers:          64 (bytes into file)
  Start of section headers:          13832 (bytes into file)
  Flags:                             0x0
  Size of this header:               64 (bytes)
  Size of program headers:           56 (bytes)
  Number of program headers:         14
  Size of section headers:           64 (bytes)
  Number of section headers:         28
  Section header string table index: 27
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mstrings evidence/monitor.elf | grep MHS-BIN-[27mstrings evidence/monitor.elf | grep MHS-BIN-
[?2004l
[01;31m[KMHS-BIN-[m[Kb7775220328f810b
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7msha256sum evidence/monitor.elf[27msha256sum evidence/monitor.elf
[?2004l
39548e7429e8605b7260799766bd314b54b04ac7d07d9e339f48f9199a9076d6  evidence/monitor.elf
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mnano final-exam.md[27mnano final-exam.md
[?2004l
[?2004h[?1049h[22;0;0t[1;60r(B[m[4l[?7h[39;49m[?1h=[?1h=[?25l[39;49m(B[m[H[2J[58;129H(B[0;7m[ Reading... ](B[m[58;127H(B[0;7m[ Read 45 lines ](B[m[H(B[0;7m  GNU nano 8.7.1 [115bfinal-exam.md [123b [1;269H(B[m
[59d(B[0;7m^G(B[m Help[59;19H(B[0;7m^O(B[m Write Out[37G(B[0;7m^F(B[m Where Is[55G(B[0;7m^K(B[m Cut[59;73H(B[0;7m^T(B[m Execute[59;91H(B[0;7m^C(B[m Location[109G(B[0;7mM-U(B[m Undo[59;127H(B[0;7mM-A(B[m Set Mark[145G(B[0;7mM-](B[m To Bracket    (B[0;7mM-B(B[m Previous[181G(B[0;7mLeft(B[m Back[59;199H(B[0;7m^Left(B[m Prev Word   (B[0;7m^A(B[m Home[59;235H(B[0;7m^P(B[m Prev Line[253G(B[0;7mM-Up(B[m Scroll Up
[60d(B[0;7m^X(B[m Exit[60;19H(B[0;7m^R(B[m Read File[37G(B[0;7m^\(B[m Replace[60;55H(B[0;7m^U(B[m Paste[60;73H(B[0;7m^J(B[m Justify[60;91H(B[0;7m^/(B[m Go To Line     (B[0;7mM-E(B[m Redo[60;127H(B[0;7mM-6(B[m Copy[60;145H(B[0;7m^B(B[m Where Was[163G(B[0;7mM-F(B[m Next[60;181H(B[0;7mRight(B[m Forward     (B[0;7m^Right(B[m Next Word  (B[0;7m^E(B[m End[60;235H(B[0;7m^N(B[m Next Line[253G(B[0;7mM-Down(B[m Scroll Dow[?7ln[?7h
[2d(B[0;1m[33m# Final exam
[4d[39m(B[mExam ID: MHS-F26-X2L6P4H9
[6d(B[0;1m[33m## 08 Web traffic
[7d[39m(B[m08.status: 302
[8d08.cookie: MHS_X2L6
[9d08.token: 388d2a6f07221f72384549e0
[10d08.redirect: /portal/x2l6p4h9
[11d08.missing: Secure
[13d(B[0;1m[33m## 09 SQL evidence
[14d[39m(B[m09.event: 142477
[15d09.input: ' UNION SELECT NULL,7739,NULL --
[16d09.source: 192.0.2.183
[17d09.tautology: 800677
[18d09.normal: 608132
[20d(B[0;1m[33m## 10 Binary inspection
[21d[39m(B[m10.magic:
[22d10.entry:
[23d10.machine:
[24d10.marker:
[25d10.hash:
[27d(B[0;1m[33m## 11 Memory evidence
[28d[39m(B[m11.boundary:
[29d11.return:
[30d11.nops:
[31d11.outside:
[32d11.marker:
[34d(B[0;1m[33m## 12 Reverse engineering
[35d[39m(B[m12.magic:
[36d12.network:
[37d12.path:
[38d12.decoded:
[39d12.hash:
[41d(B[0;1m[33m## 13 Ledger evidence
[42d[39m(B[m13.hash:
[43d13.total:
[44d13.unmatched:
[45d13.confirmations:
[46d13.fee:
[2d[?12l[?25h[?25l[?12l[?25h[3d[?25l[?12l[?25h[4d[?25l[?12l[?25h[5d[?25l[?12l[?25h[6d[?25l[?12l[?25h[7d[?25l[?12l[?25h[8d[?25l[?12l[?25h[9d[?25l[?12l[?25h[10d[?25l[?12l[?25h[11d[?25l[?12l[?25h[12d[?25l[?12l[?25h[13d[?25l[?12l[?25h[14d[?25l[?12l[?25h[15d[?25l[?12l[?25h[16d[?25l[?12l[?25h[17d[?25l[?12l[?25h[18d[?25l[?12l[?25h[19d[?25l[?12l[?25h[20d[?25l[?12l[?25h[21d[?25l[58d[K[?12l[?25h[22d[?25l[?12l[?25h[23d[?25l[?12l[?25h[24d[?25l[?12l[?25h[25d[?25l[?12l[?25h[A[?25l[?12l[?25h[A[?25l[?12l[?25h[A[?25l[?12l[?25h[A[?25l[?12l[?25h1[?25l[?12l[?25h0[?25l[?12l[?25h.[?25l[?12l[?25hm[?25l[?12l[?25ha[?25l[?12l[?25hg[?25l[?12l[?25hi[?25l[?12l[?25hc[?25l[?12l[?25h:[?25l[?12l[?25h [?25l[1;147H(B[0;7m*[269G(B[m[21;11H7f454c46[?12l[?25h[?25l[?12l[?25h[22;10H[?25l[?12l[?25h [?25l0x401020[?12l[?25h[?25l[?12l[?25h[23;12H[?25l[?12l[?25h [?25lAdvanced Micro Devices X86-64[?12l[?25h[?25l[?12l[?25h[24;11H[?25l[?12l[?25h [?25lMHS-BIN-b7775220328f810b[?12l[?25h[?25l[?12l[?25h[25;9H[?25l[?12l[?25h [?25l[?12l[?25hV[?25l[?12l[?25h [?25l39548e74[?12l[?25h[?25l[59;19H [11b[37G [10b[55G(B[0;7mM-D(B[m DOS Format[14X[59;91H [10b[59;111H(B[0;7mA(B[m Append[59;127H [11b[145G[14X[59;167HBackup File [11b[59;199H[18X[59;217H(B[0;7m^T(B[m Browse[K[60;2H(B[0;7mC(B[m Cancel[60;19H [11b[37G [9b[60;55H(B[0;7mM-M(B[m Mac Format[14X[60;91H [12b[111G(B[0;7mP(B[m Prepend[127G [7b[60;145H [11b[163G(B[0;7m^Q(B[m Discard buffer[K[59;226H
[A(B[0;7mWrite to File: final-exam.md [240b [58;29H(B[m[?12l[?25h[?25l[58;128H[1K (B[0;7m[ Writing... ](B[m[K[1;147H(B[0;7m [269G(B[m[58;127H(B[0;7m[ Wrote 45 lines ](B[m[59;19H(B[0;7m^O(B[m Write Out[37G(B[0;7m^F(B[m Where Is[55G(B[0;7m^K(B[m Cut [11b(B[0;7m^T(B[m Execute[59;91H(B[0;7m^C(B[m Location[59;111H(B[0;7mU(B[m Undo  [59;127H(B[0;7mM-A(B[m Set Mark[145G(B[0;7mM-](B[m To Bracket[59;167HPrevious      (B[0;7mLeft(B[m Back[59;199H(B[0;7m^Left(B[m Prev Word   (B[0;7m^A(B[m Home  [59;235H(B[0;7m^P(B[m Prev Line[253G(B[0;7mM-Up(B[m Scroll Up[60;2H(B[0;7mX(B[m Exit  [60;19H(B[0;7m^R(B[m Read File[37G(B[0;7m^\(B[m Replace[60;55H(B[0;7m^U(B[m Paste [9b(B[0;7m^J(B[m Justify[60;91H(B[0;7m^/(B[m Go To Line[111G(B[0;7mE(B[m Redo   [127G(B[0;7mM-6(B[m Copy[60;145H(B[0;7m^B(B[m Where Was[163G(B[0;7mM-F(B[m Next [9b(B[0;7mRight(B[m Forward     (B[0;7m^Right(B[m Next Word  (B[0;7m^E(B[m End[60;235H(B[0;7m^N(B[m Next Line[253G(B[0;7mM-Down(B[m Scroll Dow[?7ln[?7h[?12l[?25h[25;18H[?25l
[58d[J[60d[?12l[?25h[60;1H[?1049l[23;0;0t
[?1l>[?2004l[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mcat evidence/memory-layout.txt[27mcat evidence/memory-layout.txt
[?2004l
Buffer starts at offset 0, capacity 96 bytes. Four saved frame bytes follow buffer. Next four bytes are saved return address, little endian. Remaining bytes are captured evidence. Do not execute bytes.
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mcat evidence/memory.hex[27mcat evidence/memory.hex
[?2004l
90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 42 42 42 42 13 83 1a 15 39 30 65 32 33 35 37 66
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mgrep capacity evidence/memory-layout.txt[27mgrep capacity evidence/memory-layout.txt
[?2004l
Buffer starts at offset 0, [01;31m[Kcapacity[m[K 96 bytes. Four saved frame bytes follow buffer. Next four bytes are saved return address, little endian. Remaining bytes are captured evidence. Do not execute bytes.
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mpython3 -c 'import struct; d=bytes.fromhex(open("evidence/memory.hex").read()); print(hex(struct.unpack_from("<I",d,100)[0]))'[27m
]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ python3 -c 'import struct; d=bytes.fromhex(open("evidence/memory.hex").read()); print(hex(struct.unpack_from("<I",d,100)[0]))'
[?2004l
0x151a8313
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [K[7mpython3 -c 'd=bytes.fromhex(open("evidence/memory.hex").read()); print(len(d)-len(d.lstrip(b"\x90")))'[27mpython3 -c 'd=bytes.fromhex(open("evidence/memory.hex").read()); print(len(d)-len(d.lstrip(b"\x90")))'
[?2004l
21
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [K[7mpython3 -c 'print(len(bytes.fromhex(open("evidence/memory.hex").read()))-96)'[27mpython3 -c 'print(len(bytes.fromhex(open("evidence/memory.hex").read()))-96)'
[?2004l
16
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [K[7mpython3 -c 'print(bytes.fromhex(open("evidence/memory.hex").read())[-8:].decode())'[27mpython3 -c 'print(bytes.fromhex(open("evidence/memory.hex").read())[-8:].decode())'
[?2004l
90e2357f
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [K^C[?2004l
[?2004h[?2004l

[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ ^[[200~cat final-exam.md~                       [K[7mcat final-exam.md[27mcat final-exam.md
[?2004l
# Final exam

Exam ID: MHS-F26-X2L6P4H9

## 08 Web traffic
08.status: 302
08.cookie: MHS_X2L6
08.token: 388d2a6f07221f72384549e0
08.redirect: /portal/x2l6p4h9
08.missing: Secure

## 09 SQL evidence
09.event: 142477
09.input: ' UNION SELECT NULL,7739,NULL --
09.source: 192.0.2.183
09.tautology: 800677
09.normal: 608132

## 10 Binary inspection
10.magic: 7f454c46
10.entry: 0x401020
10.machine: Advanced Micro Devices X86-64
10.marker: MHS-BIN-b7775220328f810b
10.hash: 39548e74

## 11 Memory evidence
11.boundary:
11.return:
11.nops:
11.outside:
11.marker:

## 12 Reverse engineering
12.magic:
12.network:
12.path:
12.decoded:
12.hash:

## 13 Ledger evidence
13.hash:
13.total:
13.unmatched:
13.confirmations:
13.fee:
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ ^C[?2004l
[?2004h[?2004l

[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ nano [7mfinal-exam.md[27mfinal-exam.md
[?2004l
[?2004h[?1049h[22;0;0t[1;60r(B[m[4l[?7h[39;49m[?1h=[?1h=[?25l[39;49m(B[m[H[2J[58;129H(B[0;7m[ Reading... ](B[m[58;127H(B[0;7m[ Read 45 lines ](B[m[H(B[0;7m  GNU nano 8.7.1 [115bfinal-exam.md [123b [1;269H(B[m
[59d(B[0;7m^G(B[m Help[59;19H(B[0;7m^O(B[m Write Out[37G(B[0;7m^F(B[m Where Is[55G(B[0;7m^K(B[m Cut[59;73H(B[0;7m^T(B[m Execute[59;91H(B[0;7m^C(B[m Location[109G(B[0;7mM-U(B[m Undo[59;127H(B[0;7mM-A(B[m Set Mark[145G(B[0;7mM-](B[m To Bracket    (B[0;7mM-B(B[m Previous[181G(B[0;7mLeft(B[m Back[59;199H(B[0;7m^Left(B[m Prev Word   (B[0;7m^A(B[m Home[59;235H(B[0;7m^P(B[m Prev Line[253G(B[0;7mM-Up(B[m Scroll Up
[60d(B[0;7m^X(B[m Exit[60;19H(B[0;7m^R(B[m Read File[37G(B[0;7m^\(B[m Replace[60;55H(B[0;7m^U(B[m Paste[60;73H(B[0;7m^J(B[m Justify[60;91H(B[0;7m^/(B[m Go To Line     (B[0;7mM-E(B[m Redo[60;127H(B[0;7mM-6(B[m Copy[60;145H(B[0;7m^B(B[m Where Was[163G(B[0;7mM-F(B[m Next[60;181H(B[0;7mRight(B[m Forward     (B[0;7m^Right(B[m Next Word  (B[0;7m^E(B[m End[60;235H(B[0;7m^N(B[m Next Line[253G(B[0;7mM-Down(B[m Scroll Dow[?7ln[?7h
[2d(B[0;1m[33m# Final exam
[4d[39m(B[mExam ID: MHS-F26-X2L6P4H9
[6d(B[0;1m[33m## 08 Web traffic
[7d[39m(B[m08.status: 302
[8d08.cookie: MHS_X2L6
[9d08.token: 388d2a6f07221f72384549e0
[10d08.redirect: /portal/x2l6p4h9
[11d08.missing: Secure
[13d(B[0;1m[33m## 09 SQL evidence
[14d[39m(B[m09.event: 142477
[15d09.input: ' UNION SELECT NULL,7739,NULL --
[16d09.source: 192.0.2.183
[17d09.tautology: 800677
[18d09.normal: 608132
[20d(B[0;1m[33m## 10 Binary inspection
[21d[39m(B[m10.magic: 7f454c46
[22d10.entry: 0x401020
[23d10.machine: Advanced Micro Devices X86-64
[24d10.marker: MHS-BIN-b7775220328f810b
[25d10.hash: 39548e74
[27d(B[0;1m[33m## 11 Memory evidence
[28d[39m(B[m11.boundary:
[29d11.return:
[30d11.nops:
[31d11.outside:
[32d11.marker:
[34d(B[0;1m[33m## 12 Reverse engineering
[35d[39m(B[m12.magic:
[36d12.network:
[37d12.path:
[38d12.decoded:
[39d12.hash:
[41d(B[0;1m[33m## 13 Ledger evidence
[42d[39m(B[m13.hash:
[43d13.total:
[44d13.unmatched:
[45d13.confirmations:
[46d13.fee:
[2d[?12l[?25h[?25l[?12l[?25h[3d[?25l[?12l[?25h[2;13H[?25l[?12l[?25h
[3d[?25l[?12l[?25h[4;13H[?25l[?12l[?25h
[5d[?25l[?12l[?25h[6;13H[?25l[?12l[?25h[7d[?25l[?12l[?25h[8d[?25l[?12l[?25h[9d[?25l[?12l[?25h[10d[?25l[?12l[?25h[11d[?25l[?12l[?25h
[12d[?25l[?12l[?25h[13;13H[?25l[?12l[?25h[14d[?25l[?12l[?25h[15d[?25l[?12l[?25h[16d[?25l[?12l[?25h[17d[?25l[?12l[?25h[18d[?25l[?12l[?25h
[19d[?25l[58d[K[?12l[?25h[20;13H[?25l[?12l[?25h[21d[?25l[?12l[?25h[22d[?25l[?12l[?25h[23d[?25l[?12l[?25h[24d[?25l[?12l[?25h[25d[?25l[?12l[?25h
[26d[?25l[?12l[?25h[27;13H[?25l[?12l[?25h[28d[?25l[?12l[?25h[29d[?25l[?12l[?25h[30d[?25l[?12l[?25h[31;12H[?25l[?12l[?25h[32d[?25l[?12l[?25h[A:[?25l[?12l[?25h[A[?25l[?12l[?25h[An:[?25l[?12l[?25h[Ay:[?25l[?12l[?25h[A[?25l[?12l[?25h[28d[?25l[1;147H(B[0;7m*[269G(B[m[?12l[?25h[28;14H[?25l96[?12l[?25h[?25l[?12l[?25h[29;11H[?25l[?12l[?25h [?25l0x151a8313[?12l[?25h[?25l[?12l[?25h[30;9H[?25l[?12l[?25h [?25l21[?12l[?25h[?25l[1;265H(B[0;7mM   (B[m[?12l[?25h
[31d(B[0;7m11.outside:(B[m[?25l
11.outside: [?12l[?25h[?25l[?12l[?25h1[?25l[?12l[?25h6[?25l7[32;58r8
[32dM[1;60r[32;1H[?12l[?25h[?25l[32;58r[58;1H
[1;60r[31;15H[?12l[?25h[?25l7[32;58r8
[32dM[1;60r[32;1H[?12l[?25h[?25l[32;58r[58;1H
[1;60r[31;15H[?12l[?25h[?25l[?12l[?25h[32;11H[?25l[?12l[?25h [?25l90e2357f[?12l[?25h[?25l[59;19H [11b[37G [10b[55G(B[0;7mM-D(B[m DOS Format[14X[59;91H [10b[59;111H(B[0;7mA(B[m Append[59;127H [11b[145G[14X[59;167HBackup File [11b[59;199H[18X[59;217H(B[0;7m^T(B[m Browse[K[60;2H(B[0;7mC(B[m Cancel[60;19H [11b[37G [9b[60;55H(B[0;7mM-M(B[m Mac Format[14X[60;91H [12b[111G(B[0;7mP(B[m Prepend[127G [7b[60;145H [11b[163G(B[0;7m^Q(B[m Discard buffer[K[59;226H
[A(B[0;7mWrite to File: final-exam.md [240b [58;29H(B[m[?12l[?25h[?25l[58;128H[1K (B[0;7m[ Writing... ](B[m[K[1;147H(B[0;7m [265G    (B[m[58;127H(B[0;7m[ Wrote 45 lines ](B[m[59;19H(B[0;7m^O(B[m Write Out[37G(B[0;7m^F(B[m Where Is[55G(B[0;7m^K(B[m Cut [11b(B[0;7m^T(B[m Execute[59;91H(B[0;7m^C(B[m Location[59;111H(B[0;7mU(B[m Undo  [59;127H(B[0;7mM-A(B[m Set Mark[145G(B[0;7mM-](B[m To Bracket[59;167HPrevious      (B[0;7mLeft(B[m Back[59;199H(B[0;7m^Left(B[m Prev Word   (B[0;7m^A(B[m Home  [59;235H(B[0;7m^P(B[m Prev Line[253G(B[0;7mM-Up(B[m Scroll Up[60;2H(B[0;7mX(B[m Exit  [60;19H(B[0;7m^R(B[m Read File[37G(B[0;7m^\(B[m Replace[60;55H(B[0;7m^U(B[m Paste [9b(B[0;7m^J(B[m Justify[60;91H(B[0;7m^/(B[m Go To Line[111G(B[0;7mE(B[m Redo   [127G(B[0;7mM-6(B[m Copy[60;145H(B[0;7m^B(B[m Where Was[163G(B[0;7mM-F(B[m Next [9b(B[0;7mRight(B[m Forward     (B[0;7m^Right(B[m Next Word  (B[0;7m^E(B[m End[60;235H(B[0;7m^N(B[m Next Line[253G(B[0;7mM-Down(B[m Scroll Dow[?7ln[?7h[?12l[?25h[32;20H[?25l
[58d[J[60d[?12l[?25h[60;1H[?1049l[23;0;0t
[?1l>[?2004l[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ 
[?2004l
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ 
[K
]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/s
saved_files/final-exam$ 
[K
[A[K
]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mxxd -p -l 4 evidence/pharma.elf[27mxxd -p -l 4 evidence/pharma.elf
[?2004l
7f454c46
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mstrings evidence/pharma.elf | grep https[27mstrings evidence/pharma.elf | grep https
[?2004l
[01;31m[Khttps[m[K://node-x2l6p4h9.example.invalid/update
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ V [7mstrings evidence/pharma.elf | grep /tmp/[27mstrings evidence/pharma.elf | grep /tmp/
[?2004l
[01;31m[K/tmp/[m[K.x2l6p4h9.pid
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mstrings evidence/pharma.elf | grep ENC:[27mstrings evidence/pharma.elf | grep ENC:
[?2004l
[01;31m[KENC:[m[KTUhTLVJFVi1mOGRlNGJhYWM1MzQxZGMy
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mstrings evidence/pharma.elf | grep ENC: | cut -d: -f2- | base64 -d[27mstrings evidence/pharma.elf | grep ENC: | cut -d: -f2- | base64 -d
[?2004l
MHS-REV-f8de4baac5341dc2[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [K[7mecho[27mecho
[?2004l

[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7msha256sum evidence/pharma.elf[27msha256sum evidence/pharma.elf
[?2004l
16d2c5537cefabde5a039438da003913e5c854bd3c7a72823270a7b05dde2bc1  evidence/pharma.elf
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mnano final-exam.md[27mnano final-exam.md
[?2004l
[?2004h[?1049h[22;0;0t[1;60r(B[m[4l[?7h[39;49m[?1h=[?1h=[?25l[39;49m(B[m[H[2J[58;129H(B[0;7m[ Reading... ](B[m[58;127H(B[0;7m[ Read 45 lines ](B[m[H(B[0;7m  GNU nano 8.7.1 [115bfinal-exam.md [123b [1;269H(B[m
[59d(B[0;7m^G(B[m Help[59;19H(B[0;7m^O(B[m Write Out[37G(B[0;7m^F(B[m Where Is[55G(B[0;7m^K(B[m Cut[59;73H(B[0;7m^T(B[m Execute[59;91H(B[0;7m^C(B[m Location[109G(B[0;7mM-U(B[m Undo[59;127H(B[0;7mM-A(B[m Set Mark[145G(B[0;7mM-](B[m To Bracket    (B[0;7mM-B(B[m Previous[181G(B[0;7mLeft(B[m Back[59;199H(B[0;7m^Left(B[m Prev Word   (B[0;7m^A(B[m Home[59;235H(B[0;7m^P(B[m Prev Line[253G(B[0;7mM-Up(B[m Scroll Up
[60d(B[0;7m^X(B[m Exit[60;19H(B[0;7m^R(B[m Read File[37G(B[0;7m^\(B[m Replace[60;55H(B[0;7m^U(B[m Paste[60;73H(B[0;7m^J(B[m Justify[60;91H(B[0;7m^/(B[m Go To Line     (B[0;7mM-E(B[m Redo[60;127H(B[0;7mM-6(B[m Copy[60;145H(B[0;7m^B(B[m Where Was[163G(B[0;7mM-F(B[m Next[60;181H(B[0;7mRight(B[m Forward     (B[0;7m^Right(B[m Next Word  (B[0;7m^E(B[m End[60;235H(B[0;7m^N(B[m Next Line[253G(B[0;7mM-Down(B[m Scroll Dow[?7ln[?7h
[2d(B[0;1m[33m# Final exam
[4d[39m(B[mExam ID: MHS-F26-X2L6P4H9
[6d(B[0;1m[33m## 08 Web traffic
[7d[39m(B[m08.status: 302
[8d08.cookie: MHS_X2L6
[9d08.token: 388d2a6f07221f72384549e0
[10d08.redirect: /portal/x2l6p4h9
[11d08.missing: Secure
[13d(B[0;1m[33m## 09 SQL evidence
[14d[39m(B[m09.event: 142477
[15d09.input: ' UNION SELECT NULL,7739,NULL --
[16d09.source: 192.0.2.183
[17d09.tautology: 800677
[18d09.normal: 608132
[20d(B[0;1m[33m## 10 Binary inspection
[21d[39m(B[m10.magic: 7f454c46
[22d10.entry: 0x401020
[23d10.machine: Advanced Micro Devices X86-64
[24d10.marker: MHS-BIN-b7775220328f810b
[25d10.hash: 39548e74
[27d(B[0;1m[33m## 11 Memory evidence
[28d[39m(B[m11.boundary: 96
[29d11.return: 0x151a8313
[30d11.nops: 21
[31d11.outside: 16
[32d11.marker: 90e2357f
[34d(B[0;1m[33m## 12 Reverse engineering
[35d[39m(B[m12.magic:
[36d12.network:
[37d12.path:
[38d12.decoded:
[39d12.hash:
[41d(B[0;1m[33m## 13 Ledger evidence
[42d[39m(B[m13.hash:
[43d13.total:
[44d13.unmatched:
[45d13.confirmations:
[46d13.fee:
[2d[?12l[?25h[?25l[?12l[?25h[3d[?25l[?12l[?25h[4d[?25l[?12l[?25h[5d[?25l[?12l[?25h[6d[?25l[?12l[?25h[7d[?25l[?12l[?25h[8d[?25l[?12l[?25h[9d[?25l[?12l[?25h[10d[?25l[?12l[?25h[11d[?25l[?12l[?25h[12d[?25l[?12l[?25h[13d[?25l[?12l[?25h[14d[?25l[?12l[?25h[15d[?25l[?12l[?25h[16d[?25l[?12l[?25h[17d[?25l[?12l[?25h[18d[?25l[?12l[?25h[19d[?25l[?12l[?25h[20d[?25l[?12l[?25h[21d[?25l[58d[K[?12l[?25h[22d[?25l[?12l[?25h[23d[?25l[?12l[?25h[24d[?25l[?12l[?25h[25d[?25l[?12l[?25h[26d[?25l[?12l[?25h[27d[?25l[?12l[?25h[28d[?25l[?12l[?25h[29d[?25l[?12l[?25h[30d[?25l[?12l[?25h[31d[?25l[?12l[?25h[32d[?25l[?12l[?25h[33d[?25l[?12l[?25h[34d[?25l[?12l[?25h[35d[?25l[?12l[?25h1[?25l[?12l[?25h2[?25l[?12l[?25h.[?25l[?12l[?25hm[?25l[?12l[?25ha[?25l[?12l[?25hg[?25l[?12l[?25hi[?25l[?12l[?25hc[?25l[?12l[?25h:[?25l[1;147H(B[0;7m*[269G(B[m[?12l[?25h[35;11H[?25l7f454c46[?12l[?25h[?25l[?12l[?25h[36;12H[?25l[?12l[?25h [?25l[?12l[?25hV[?25l[?12l[?25h [?25lhttps://node-x2l6p4h9.example.invalid/update[?12l[?25h[?25l[?12l[?25h[37;9H[?25l[?12l[?25h [?25l/tmp/.x2l6p4h9.pid[?12l[?25h[?25l[?12l[?25h[38;12H[?25l[?12l[?25h [?25lMHS-REV-f8de4baac5341dc2[?12l[?25h[?25l[?12l[?25h[39;9H[?25l[?12l[?25h [?25l16d2c553[?12l[?25h[?25l[59;19H [11b[37G [10b[55G(B[0;7mM-D(B[m DOS Format[14X[59;91H [10b[59;111H(B[0;7mA(B[m Append[59;127H [11b[145G[14X[59;167HBackup File [11b[59;199H[18X[59;217H(B[0;7m^T(B[m Browse[K[60;2H(B[0;7mC(B[m Cancel[60;19H [11b[37G [9b[60;55H(B[0;7mM-M(B[m Mac Format[14X[60;91H [12b[111G(B[0;7mP(B[m Prepend[127G [7b[60;145H [11b[163G(B[0;7m^Q(B[m Discard buffer[K[59;226H
[A(B[0;7mWrite to File: final-exam.md [240b [58;29H(B[m[?12l[?25h[?25l[58;128H[1K (B[0;7m[ Writing... ](B[m[K[1;147H(B[0;7m [269G(B[m[58;127H(B[0;7m[ Wrote 45 lines ](B[m[59;19H(B[0;7m^O(B[m Write Out[37G(B[0;7m^F(B[m Where Is[55G(B[0;7m^K(B[m Cut [11b(B[0;7m^T(B[m Execute[59;91H(B[0;7m^C(B[m Location[59;111H(B[0;7mU(B[m Undo  [59;127H(B[0;7mM-A(B[m Set Mark[145G(B[0;7mM-](B[m To Bracket[59;167HPrevious      (B[0;7mLeft(B[m Back[59;199H(B[0;7m^Left(B[m Prev Word   (B[0;7m^A(B[m Home  [59;235H(B[0;7m^P(B[m Prev Line[253G(B[0;7mM-Up(B[m Scroll Up[60;2H(B[0;7mX(B[m Exit  [60;19H(B[0;7m^R(B[m Read File[37G(B[0;7m^\(B[m Replace[60;55H(B[0;7m^U(B[m Paste [9b(B[0;7m^J(B[m Justify[60;91H(B[0;7m^/(B[m Go To Line[111G(B[0;7mE(B[m Redo   [127G(B[0;7mM-6(B[m Copy[60;145H(B[0;7m^B(B[m Where Was[163G(B[0;7mM-F(B[m Next [9b(B[0;7mRight(B[m Forward     (B[0;7m^Right(B[m Next Word  (B[0;7m^E(B[m End[60;235H(B[0;7m^N(B[m Next Line[253G(B[0;7mM-Down(B[m Scroll Dow[?7ln[?7h[?12l[?25h[39;18H[?25l
[58d[J[60d[?12l[?25h[60;1H[?1049l[23;0;0t
[?1l>[?2004l[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mcat evidence/wallet_history.csv[27mcat evidence/wallet_history.csv
[?2004l
id,type,amount_sats,height,receipt_ref,fee_sats

RX2L61,receipt,81373,900590,,0

RX2L62,receipt,42391,900591,,0

RX2L63,receipt,81026,900592,,0

TX2L61,transfer,81128,900595,RX2L61,245

TX2L62,transfer,42191,900596,RX2L62,200

[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mcat evidence/ledger-tip.txt[27mcat evidence/ledger-tip.txt
[?2004l
900600
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7msha256sum evidence/wallet_history.csv[27msha256sum evidence/wallet_history.csv
[?2004l
24dba475d7bc57d949cd7ab3da6bfc4393d4920f2aaff1ff479d21fcdc81d7c8  evidence/wallet_history.csv
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mecho $((81373+42391+81026))[27mecho $((81373+42391+81026))
[?2004l
204790
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mcat evidence/wallet_history.csv[27mcat evidence/wallet_history.csv
[?2004l
id,type,amount_sats,height,receipt_ref,fee_sats

RX2L61,receipt,81373,900590,,0

RX2L62,receipt,42391,900591,,0

RX2L63,receipt,81026,900592,,0

TX2L61,transfer,81128,900595,RX2L61,245

TX2L62,transfer,42191,900596,RX2L62,200

[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mecho $((900600-900592+1))[27mecho $((900600-900592+1))
[?2004l
9
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mgrep transfer evidence/wallet_history.csv[27mgrep transfer evidence/wallet_history.csv
[?2004l
TX2L61,[01;31m[Ktransfer[m[K,81128,900595,RX2L61,245

TX2L62,[01;31m[Ktransfer[m[K,42191,900596,RX2L62,200

[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7msha256sum evidence/wallet_history.csv[27msha256sum evidence/wallet_history.csv
[?2004l
24dba475d7bc57d949cd7ab3da6bfc4393d4920f2aaff1ff479d21fcdc81d7c8  evidence/wallet_history.csv
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mnano final-exam.md[27mnano final-exam.md
[?2004l
[?2004h[?1049h[22;0;0t[1;60r(B[m[4l[?7h[39;49m[?1h=[?1h=[?25l[39;49m(B[m[H[2J[58;129H(B[0;7m[ Reading... ](B[m[58;127H(B[0;7m[ Read 45 lines ](B[m[H(B[0;7m  GNU nano 8.7.1 [115bfinal-exam.md [123b [1;269H(B[m
[59d(B[0;7m^G(B[m Help[59;19H(B[0;7m^O(B[m Write Out[37G(B[0;7m^F(B[m Where Is[55G(B[0;7m^K(B[m Cut[59;73H(B[0;7m^T(B[m Execute[59;91H(B[0;7m^C(B[m Location[109G(B[0;7mM-U(B[m Undo[59;127H(B[0;7mM-A(B[m Set Mark[145G(B[0;7mM-](B[m To Bracket    (B[0;7mM-B(B[m Previous[181G(B[0;7mLeft(B[m Back[59;199H(B[0;7m^Left(B[m Prev Word   (B[0;7m^A(B[m Home[59;235H(B[0;7m^P(B[m Prev Line[253G(B[0;7mM-Up(B[m Scroll Up
[60d(B[0;7m^X(B[m Exit[60;19H(B[0;7m^R(B[m Read File[37G(B[0;7m^\(B[m Replace[60;55H(B[0;7m^U(B[m Paste[60;73H(B[0;7m^J(B[m Justify[60;91H(B[0;7m^/(B[m Go To Line     (B[0;7mM-E(B[m Redo[60;127H(B[0;7mM-6(B[m Copy[60;145H(B[0;7m^B(B[m Where Was[163G(B[0;7mM-F(B[m Next[60;181H(B[0;7mRight(B[m Forward     (B[0;7m^Right(B[m Next Word  (B[0;7m^E(B[m End[60;235H(B[0;7m^N(B[m Next Line[253G(B[0;7mM-Down(B[m Scroll Dow[?7ln[?7h
[2d(B[0;1m[33m# Final exam
[4d[39m(B[mExam ID: MHS-F26-X2L6P4H9
[6d(B[0;1m[33m## 08 Web traffic
[7d[39m(B[m08.status: 302
[8d08.cookie: MHS_X2L6
[9d08.token: 388d2a6f07221f72384549e0
[10d08.redirect: /portal/x2l6p4h9
[11d08.missing: Secure
[13d(B[0;1m[33m## 09 SQL evidence
[14d[39m(B[m09.event: 142477
[15d09.input: ' UNION SELECT NULL,7739,NULL --
[16d09.source: 192.0.2.183
[17d09.tautology: 800677
[18d09.normal: 608132
[20d(B[0;1m[33m## 10 Binary inspection
[21d[39m(B[m10.magic: 7f454c46
[22d10.entry: 0x401020
[23d10.machine: Advanced Micro Devices X86-64
[24d10.marker: MHS-BIN-b7775220328f810b
[25d10.hash: 39548e74
[27d(B[0;1m[33m## 11 Memory evidence
[28d[39m(B[m11.boundary: 96
[29d11.return: 0x151a8313
[30d11.nops: 21
[31d11.outside: 16
[32d11.marker: 90e2357f
[34d(B[0;1m[33m## 12 Reverse engineering
[35d[39m(B[m12.magic: 7f454c46
[36d12.network: https://node-x2l6p4h9.example.invalid/update
[37d12.path: /tmp/.x2l6p4h9.pid
[38d12.decoded: MHS-REV-f8de4baac5341dc2
[39d12.hash: 16d2c553
[41d(B[0;1m[33m## 13 Ledger evidence
[42d[39m(B[m13.hash:
[43d13.total:
[44d13.unmatched:
[45d13.confirmations:
[46d13.fee:
[2d[?12l[?25h[?25l[?12l[?25h[3d[?25l[?12l[?25h[4d[?25l[?12l[?25h[5d[?25l[?12l[?25h[6d[?25l[?12l[?25h[7d[?25l[?12l[?25h[8d[?25l[?12l[?25h[9d[?25l[?12l[?25h[10d[?25l[?12l[?25h[11d[?25l[?12l[?25h[12d[?25l[?12l[?25h[13d[?25l[?12l[?25h[14d[?25l[?12l[?25h[15d[?25l[?12l[?25h[16d[?25l[?12l[?25h[17d[?25l[?12l[?25h[18d[?25l[?12l[?25h[19d[?25l[?12l[?25h[20d[?25l[?12l[?25h[21d[?25l[58d[K[?12l[?25h[22d[?25l[?12l[?25h[23d[?25l[?12l[?25h[24d[?25l[?12l[?25h[25d[?25l[?12l[?25h[26d[?25l[?12l[?25h[27d[?25l[?12l[?25h[28d[?25l[?12l[?25h[29d[?25l[?12l[?25h[30d[?25l[?12l[?25h[31d[?25l[?12l[?25h[32d[?25l[?12l[?25h[33d[?25l[?12l[?25h[34d[?25l[?12l[?25h[35d[?25l[?12l[?25h[36d[?25l[?12l[?25h[37d[?25l[?12l[?25h[38d[?25l[?12l[?25h[39d[?25l[?12l[?25h[40d[?25l[?12l[?25h[41d[?25l[?12l[?25h[42d[?25l[?12l[?25h[43d[?25l[?12l[?25h1[?25l[?12l[?25h[A[?25l[?12l[?25h3[?25l[?12l[?25h.[?25l[?12l[?25hh[?25l[?12l[?25ha[?25l[?12l[?25hs[?25l[?12l[?25hh[?25l[?12l[?25h:[?25l[?12l[?25h
[43d[?25l[?12l[?25h[42;9H[?25l[1;147H(B[0;7m*[269G(B[m[?12l[?25h[42;10H[?25l24dba475[?12l[?25h[?25l[?12l[?25h[43;10H[?25l[?12l[?25h [?25l204790[?12l[?25h[?25l[?12l[?25h[44;14H[?25l[?12l[?25h [?25lRX2L63[?12l[?25h[?25l[?12l[?25h[45;18H[?25l[?12l[?25h [?25l9[?12l[?25h[?25l[?12l[?25h[46;8H[?25l[?12l[?25h [?25l[?12l[?25h2[?25l[?12l[?25h4[?25l[?12l[?25h5[?25l[59;19H [11b[37G [10b[55G(B[0;7mM-D(B[m DOS Format[14X[59;91H [10b[59;111H(B[0;7mA(B[m Append[59;127H [11b[145G[14X[59;167HBackup File [11b[59;199H[18X[59;217H(B[0;7m^T(B[m Browse[K[60;2H(B[0;7mC(B[m Cancel[60;19H [11b[37G [9b[60;55H(B[0;7mM-M(B[m Mac Format[14X[60;91H [12b[111G(B[0;7mP(B[m Prepend[127G [7b[60;145H [11b[163G(B[0;7m^Q(B[m Discard buffer[K[59;226H
[A(B[0;7mWrite to File: final-exam.md [240b [58;29H(B[m[?12l[?25h[?25l[58;128H[1K (B[0;7m[ Writing... ](B[m[K[1;147H(B[0;7m [269G(B[m[58;127H(B[0;7m[ Wrote 45 lines ](B[m[59;19H(B[0;7m^O(B[m Write Out[37G(B[0;7m^F(B[m Where Is[55G(B[0;7m^K(B[m Cut [11b(B[0;7m^T(B[m Execute[59;91H(B[0;7m^C(B[m Location[59;111H(B[0;7mU(B[m Undo  [59;127H(B[0;7mM-A(B[m Set Mark[145G(B[0;7mM-](B[m To Bracket[59;167HPrevious      (B[0;7mLeft(B[m Back[59;199H(B[0;7m^Left(B[m Prev Word   (B[0;7m^A(B[m Home  [59;235H(B[0;7m^P(B[m Prev Line[253G(B[0;7mM-Up(B[m Scroll Up[60;2H(B[0;7mX(B[m Exit  [60;19H(B[0;7m^R(B[m Read File[37G(B[0;7m^\(B[m Replace[60;55H(B[0;7m^U(B[m Paste [9b(B[0;7m^J(B[m Justify[60;91H(B[0;7m^/(B[m Go To Line[111G(B[0;7mE(B[m Redo   [127G(B[0;7mM-6(B[m Copy[60;145H(B[0;7m^B(B[m Where Was[163G(B[0;7mM-F(B[m Next [9b(B[0;7mRight(B[m Forward     (B[0;7m^Right(B[m Next Word  (B[0;7m^E(B[m End[60;235H(B[0;7m^N(B[m Next Line[253G(B[0;7mM-Down(B[m Scroll Dow[?7ln[?7h[?12l[?25h[46;12H[?25l
[58d[J[60d[?12l[?25h[60;1H[?1049l[23;0;0t
[?1l>[?2004l[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mcat final-exam.md[27mcat final-exam.md
[?2004l
# Final exam

Exam ID: MHS-F26-X2L6P4H9

## 08 Web traffic
08.status: 302
08.cookie: MHS_X2L6
08.token: 388d2a6f07221f72384549e0
08.redirect: /portal/x2l6p4h9
08.missing: Secure

## 09 SQL evidence
09.event: 142477
09.input: ' UNION SELECT NULL,7739,NULL --
09.source: 192.0.2.183
09.tautology: 800677
09.normal: 608132

## 10 Binary inspection
10.magic: 7f454c46
10.entry: 0x401020
10.machine: Advanced Micro Devices X86-64
10.marker: MHS-BIN-b7775220328f810b
10.hash: 39548e74

## 11 Memory evidence
11.boundary: 96
11.return: 0x151a8313
11.nops: 21
11.outside: 16
11.marker: 90e2357f

## 12 Reverse engineering
12.magic: 7f454c46
12.network: https://node-x2l6p4h9.example.invalid/update
12.path: /tmp/.x2l6p4h9.pid
12.decoded: MHS-REV-f8de4baac5341dc2
12.hash: 16d2c553

## 13 Ledger evidence
13.hash: 24dba475
13.total: 204790
13.unmatched: RX2L63
13.confirmations: 9
13.fee: 245
[?2004h]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ 
[K
]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/s
saved_files/final-exam$ 
[K
[A[K
]0;matthewhansen-academy@webshell: ~/saved_files/final-exammatthewhansen-academy@webshell:~/saved_files/final-exam$ [7mexit[27mexit
[?2004l
exit

Script done on 2026-12-08 01:52:53+00:00 [COMMAND_EXIT_CODE="0"]
