CLASS ASSINGMENT

Google Gruyere Class Activity
Objective:
You're going to spend this activity attacking a website on purpose.
Google built Gruyere speciﬁcally to be full of security holes, and
your job is to ﬁnd them, exploit them, and ﬁgure out how you'd ﬁx
them if they were real. By the end, you'll have hands-on experience
with the same kinds of bugs that show up in actual data breaches.
⬟ Heads up: Only attack the Gruyere instance you start
for this activity! Don't try any of this on a real site, app,
or account that isn't yours. That's illegal, even if it seems
harmless.
Instructions:
Key terms
A few words show up over and over below. If you blank on what
one means, just come back to this list.
Session cookie A small piece of data a website hands your
browser after you log in, so you're not
typing your password on every single page.
If someone gets an exact copy of that
cookie, they can pretend to be you.
XSS (Cross-Site
Scripting)
Getting a website to run a script someone
else wrote, inside a completely different
person's browser.
CSRF (Cross-Site
Request Forgery)
Tricking a logged-in user's browser into
doing something on a website that they
never meant to do.
XSSI (Cross-Site
Script Inclusion)
A website hands out private data in a
format that another site can read.
Source code The programming behind a website. This is
not what shows up when you view a page,
but the instructions that build it.
Black-box vs.
white-box
Black-box means you're only clicking
around like a regular visitor. White-box
means you're allowed to read the site's
source code to hunt for the bug.
Template engine How a website builds a page.
Privilege/admin How much access an account has. An
"admin" account can usually do a lot more
than a regular one.
Path/directory
traversal
Getting a website to hand over a ﬁle it was
never supposed to give you, usually by
messing with the ﬁle path (think .. /).
Part 1: Open Gruyere
1. In a web browser, navigate to
https://google-gruyere.appspot.com/. Click "Continue" at the
bottom of the page, and keep this page open in a tab, since
it's Gruyere's own walkthrough and it's got hints and
solutions for extra challenges later on.
2. In a new tab, open https://google-gruyere.appspot.com/start
and click the start button. Gruyere spins up a private,
sandboxed copy of the app just for you and redirects you to a
URL like
https://google-gruyere.appspot.com/<a-long-instance-id>/.
3. Write down your instance ID somewhere handy: a sticky note,
a scratch doc, whatever works. You'll be pasting it into a lot of
URLs below, and nobody wants to retype that number from
memory.
582471924387877202817842623307598322909
4. Click "Sign up" in the top right corner of Gruyere. Create two
accounts with basic, memorable credentials. You'll use both
later on.
5. Sign in to one of your accounts and click "New Snippet" in the
top toolbar. Post a snippet with a simple sentence about
anything, just so you get a feel for how the app normally
works.
Part 2: Guided Challenges
Complete all 9 challenges below in order. Each one walks you
through what the bug is, why it actually matters in the real world,
and the exact steps to pull it off yourself.
We'll get started in class, but you're not expected to ﬁnish all 9
during the period. Treat class time as your head start and ﬁnish the
rest as homework. You're welcome to work together, so talk
through the tricky ones with a classmate if that helps.
Submit everything as one combined document, not a separate ﬁle
per challenge. For every challenge, I'll need:
• A screenshot of every step you take, with a quick description
under each one so I can follow along with what you did.
• A screenshot of the result of your "attack."
• Answers to the three reﬂection questions at the end of each
challenge (these might take a little outside digging, and
that's expected!).
One more thing before you dive in: next to each challenge title,
you'll see either [black-box] or [white-box]. Black-box means you
can ﬁnd the bug just by poking around like a normal user.
White-box means the bug isn't visible anywhere in the app itself.
You would have to read Gruyere's source code to ﬁnd it. That
source is browsable, separate from your own instance, at:
https://google-gruyere.appspot.com/code/
Bookmark that too. A couple of challenges below will send you
straight to a speciﬁc ﬁle in there.
Challenge 1: File Upload XSS [black-box] (2 points)
What it is: We trust ﬁles more than we probably should. If a
website lets your browser run an uploaded ﬁle as if it belongs to
the site, what stops you from uploading malicious code?
⬟ Why this matters: This attack vector keeps showing up
in content-management systems, forums, and ticketing
tools that serve uploads from the same address as the
main site.
1. Open a plain text editor (Notepad, TextEdit, VS Code,
whatever you've got) and create a new ﬁle named poc.html
with exactly this in it:
<script>
alert(document.cookie);
</script>
2. In Gruyere, click "Upload" in the top menu and upload
poc.html.
3. Gruyere will give you a conﬁrmation page with a direct link to
your ﬁle, something like
https://google-gruyere.appspot.com/<instance-id>/<your-user
name>/poc.html.
⬟ Screenshot: The upload conﬁrmation page showing
that
4. Open that link directly in a separate tab.
⬟ Screenshot: The alert box that pops up. It should show
a long string that looks like
GRUYERE=...|yourusername|...
That string is your session cookie, meaning the thing keeping you
logged in without retyping your password every time. Since your
uploaded ﬁle ran as if it were part of Gruyere itself and read that
cookie, you've just proven a ﬁle you uploaded can run with the full
access of whoever's logged in, not just you.
Reﬂection questions
Which OWASP Top 10 category (or categories) does this ﬁt into?
(owasp.org/Top10)
The category that this fits into is A05:2025 Injection.
What kind of impact could this vulnerability have?
An attacker could steal session cookies to take over accounts, deface the website, or redirect users to malicious
phishing pages. Because the uploaded script runs within the context of the application, it bypasses standard browser
security implications.
How would you ﬁx this vulnerability?
Host user-uploaded files on a separate domain. Also force files to download rather than display in the browser by
using the HTTP header and strictly validate all file extensions before saving them to the server.
Challenge 2: Reﬂected XSS [black-box] (2 points)
What it is: some pages grab a value straight out of the URL and
print it right back onto the page, no questions asked. If the site
doesn't clean that value up ﬁrst, whatever you put in the URL runs
as code in the browser of whoever opens the link.
⬟ Why this matters: eBay's own site had a bug like this
back in 2014. Someone could craft a link that dropped a
convincing fake login form right over a real eBay page.
Anyone who clicked it and typed in their password
handed it straight over.
1. Visit this URL (swap in your own instance ID):
https://google-gruyere.appspot.com/<instance-id>/snippets.gtl?uid=doesnotexis
t123
⬟ Screenshot: The resulting page: look for your made-up
value ("doesnotexist123") echoed back somewhere on it.
2. Now try this URL instead:
https://google-gruyere.appspot.com/<instance-id>/snippets.gtl?uid=<script>ale
rt(document.cookie)</script>
⬟ Screenshot: The alert box that pops up, showing your
live session cookie.
Nothing was uploaded this time, and nothing got saved anywhere.
The script ran the second the page loaded, straight off the URL. If
someone texted or emailed you this link, or hid it behind a
shortened URL, it'd work the same way.
Reﬂection questions
Which OWASP Top 10 category (or categories) does this ﬁt into?
(owasp.org/Top10)
A05:2025 Injection.
What kind of impact could this vulnerability have?
If an attacker tricks a user into clicking a specially crafted link, the attacker can execute scripts in the victim's
browser. This allows them to steal session cookie , harvest credentials in fake injections, or perform actions on the
site that look like they were done on the victim's behalf.
How would you ﬁx this vulnerability?
After doing some research, implementing strict context-aware output encoding. Any data taken from the URL or
user input must be escaped into safe HTML entities before being reflected onto the page.
Challenge 3: Stored XSS [black-box] (2 points)
What it is: this time the malicious script gets saved to the
database, so it shows up for every future visitor. No link to click, no
upload, nothing. Whoever looks at the page next just becomes a
victim automatically.
⬟ Why this matters: The 2005 "Samy" worm on MySpace is
the classic story here. One proﬁle carried a script that
added "Samy is my hero" to the page and copied itself
into anyone who viewed it. It hit over a million proﬁles in
about 20 hours.
1. Log in with your ﬁrst account and create a new snippet
(Gruyere allows a limited set of HTML tags in snippets; that's
the whole attack surface here). Instead of ordinary text, post
exactly this as the snippet content:
<b onmouseover="alert(document.cookie)">hover over me</b>
2. Log in with your second account and view the snippet.
3. Hover your mouse over the bolded text. Don't click, just hover.
⬟ Screenshot: The snippet as it appears on the page,
then the alert box that ﬁres when you hover over it.
Notice what's different from Challenge 2? Nobody had to click a
crafted link this time. The payload just sits there, waiting for the
next person to look, which in a real app could easily be an
administrator moderating ﬂagged content.
Reﬂection questions
Which OWASP Top 10 category (or categories) does this ﬁt into?
(owasp.org/Top10)
I think this type of OWASP is also A05:2025 Injection.
What kind of impact could this vulnerability have?
This could lead to mass account compromise. Stored XSS doesn't require a victim to click a malicious link; anyone
who simply views the infected page automatically executes the payload. If an admin views the infected snippet, the
attacker could steal their admin session cookie.
How would you ﬁx this vulnerability?
You can try to prevent this by using an HTML sanitization library on the server side to strip out dangerous tags and
attributes before saving the user input to the database.
Challenge 4: Elevation of Privilege [white-box] (2 points)
What it is: some apps let your browser tell the server what role you
have instead of the server keeping track itself. If you can edit the
message your browser sends, you might be able to edit your own
permissions right along with it.
⬟ Why this matters: First American Financial Corp.
exposed roughly 885 million real-estate and mortgage
documents back in 2019. This included bank account
numbers, Social Security numbers, wire transfer
records- all of it. Its document viewer trusted a number
in the URL with no check that the requester actually
owned that document.
1. Log in and open your proﬁle edit page ("Proﬁle" in the menu).
Notice the form only has ﬁelds for name, password, icon,
website, color, and a private snippet, nothing about being an
admin.
2. So if a hidden "admin" setting exists, it isn't in this form. It has
to live in the code that handles the request when you hit
Update. Go pull up Gruyere's published source and open this
ﬁle directly:
https://google-gruyere.appspot.com/code/resources/editprofile.gtl
3. Use Ctrl+F (or Cmd+F) and search that page for is_admin.
You'll ﬁnd code checking whether _cookie.is_admin is true,
and further down, a hidden form ﬁeld the admin version of
this page includes that yours doesn't.
⬟ Screenshot: The part(s) of the source code where
is_admin shows up.
4. Now visit this URL (swap in your own instance ID):
https://google-gruyere.appspot.com/<instance-id>/saveprofile?action=upda
te&is_admin=True
5. Nothing will look different right away. Your current session
cookie still says you're not an admin. Log out and back in to
grab a fresh one.
⬟ Screenshot: Your proﬁle page after logging back in:
look for a new admin-only option like "Manage the
server."
The page never showed you that ﬁeld. It was not hidden, not
grayed out, just not there at all. The only way to ﬁnd it was to read
the server's own source code, not to inspect the page harder.
That's really the whole difference between black-box and
white-box testing.
Reﬂection questions
Which OWASP Top 10 category (or categories) does this ﬁt into?
(owasp.org/Top10)
A01:2025 Broken Access Control.
What kind of impact could this vulnerability have?
A user can manually promote their own account to an admin by manipulating the URL. This gives them full control
over the application they are now an admin of.
How would you ﬁx this vulnerability?
Never trust the client to change its own permission level. The server must ignore any role parameters sent from the
browser, such as is_admin=True during profile updates. Instead, roles should be managed in the backend database
and only modifiable by other admins.
Challenge 5: Cross-Site Script Inclusion (XSSI) [white-box] (2
points)
What it is: some endpoints hand back data dressed up to look like
a JavaScript ﬁle. Browsers don't restrict who can load a <script
src=...> tag the way they lock down other kinds of requests, so if
that "script" happens to contain your own private data, any other
page that knows the URL can pull it in and read it.
⬟ Why this matters: This same pattern (private data
served in a format any page can execute and read)
keeps turning up in real APIs as an "open by default"
leak, handing account data to whatever page bothers
to ask.
1. Go to your proﬁle and create a private snippet. Make sure to
save!
2. While logged in, open this URL directly in your browser (swap
in your instance ID):
https://google-gruyere.appspot.com/<instance-id>/feed.gtl
3. Take a look at what comes back: it should contain your
snippet data, formatted like a script instead of a normal web
page.
⬟ Screenshot: The raw output of feed.gtl showing your
private snippet data.
This one's a little different from Challenges 1 through 3. Nobody
injected anything into Gruyere. Gruyere's own, totally legitimate
response is the leak. The problem is it never checks who's asking
before handing back private data in a format anyone can run.
Reﬂection questions
Which OWASP Top 10 category (or categories) does this ﬁt into?
(owasp.org/Top10)
This fits into A01:2025 Broken Access Control and maybe A02:2025 Security Misconfiguration.
What kind of impact could this vulnerability have?
Silent data theft: if a logged-in user visits an unrelated malicious website, that malicious site can use a script to
request the user's private data. Because the data is formatted as a script rather than a standard web page, the browser
executes it, allowing the malicious site to read the private snippet.
How would you ﬁx this vulnerability?
You could add a non-executable preﬁx to the beginning of the server's response. This causes
the browser to throw an error and stop execution if a malicious site tries to load it.
Challenge 6: Path Traversal (Information Disclosure) [black-box
/ white-box] (2 points)
What it is: if a ﬁlename comes from something you typed or
clicked, and the server just tacks it onto a folder path without
double-checking it, then ".." (which just means "go up one folder")
can walk your request right out of the folder it was supposed to
stay in.
⬟ Why this matters: Citrix's ADC and Gateway appliances
shipped with a path traversal bug (CVE-2019-19781,
disclosed in December 2019) that let an
unauthenticated attacker plant and run their own code
on the device. It got mass-exploited within weeks and
became a favorite way in for ransomware crews.
1. Gruyere ships a ﬁle called secret.txt one folder above the
public ﬁles it normally serves.
2. Visit this URL directly (swap in your instance id):
https://google-gruyere.appspot.com/<instance-id>/..%2fsecret.txt
⬟ Heads up: That %2f is an encoded slash, on purpose. If
you type a literal .. / into the address bar, your browser
"cleans up" the URL and strips it out before the request
is sent.
⬟ Screenshot: The contents of secret.txt showing up in
your browser, a ﬁle the app was never supposed to let
you near.
Reﬂection questions
Which OWASP Top 10 category (or categories) does this ﬁt into?
(owasp.org/Top10)
A01:2025 Broken Access Control
What kind of impact could this vulnerability have?
Exposure of highly sensitive backend files that the web server was never meant to share. An attacker could read
passwords and other things, which provides a way to compromise the server.
How would you ﬁx this vulnerability?
Avoid using direct file names from user input entirely; instead, use an indirect mapping system such as an ID
number in a database that points to a specific safe file.
Challenge 7: Conﬁguration / Information Disclosure [white-box]
(2 points)
What it is: debug pages that were handy for a developer during
testing sometimes get left in the app when it ships, and they
usually show way more than any normal page would.
⬟ Why this matters: Forgotten debug and admin consoles
(exposed database pages, unauthenticated
dashboards, debug endpoints nobody remembered to
turn off) show up constantly in real breach reports and
bug-bounty writeups.
1. Visit this URL on your own instance (swap in your instance
ID):
https://google-gruyere.appspot.com/<instance-id>/dump.gtl
⬟ Screenshot: The full contents of the database this page
dumps out, including other users' usernames and
passwords in plaintext.
This wasn't some complicated exploit. It's just a page a developer
built for debugging and never locked down. Most real-world
information disclosure looks exactly like this… nothing fancy, just
something somebody forgot to switch off.
Reﬂection questions
Which OWASP Top 10 category (or categories) does this ﬁt into?
(owasp.org/Top10)
A02:2025 security misconfiguration
What kind of impact could this vulnerability have?
A data breach: an attacker can download the entire application, including passwords and user details, with a single
HTTP request to a forgotten testing endpoint.
How would you ﬁx this vulnerability?
Remove all debug, testing, and database dumping endpoints before deploying code to the website. If an admin
dashboard must exist, it needs to be locked behind strict authentication checks.
Challenge 8: Code Execution (Template Injection) [white-box]
(2 points)
What it is: Gruyere builds its pages with a template engine,
basically a system that ﬁlls blanks in a page with real data. Gruyere
has a speciﬁc bug where a piece of that ﬁlled-in data gets run back
through the template process a second time. So if what you typed
happens to look like a template instruction, it gets carried out as
one. Plain text you typed turns into a command the server runs.
This whole bug class is called server-side template injection, and
it's behind some of the nastiest real-world remote code execution
vulnerabilities out there.
⬟ Why this matters: The 2017 Equifax breach is the big
example here: attackers used a known,
already-patched code-execution bug in the Apache
Struts framework to run their own code on Equifax's
servers, eventually exposing sensitive data (including
Social Security numbers) for about 143 million people.
1. Log in and open your proﬁle edit page.
2. In the "Private Snippet" box, instead of ordinary text, type
exactly this:
{{_db:pprint}}
3. Click Update to save it.
4. Go back to your proﬁle page and take another look.
⬟ Screenshot: Your proﬁle page showing the entire
database printed out, instead of your snippet text.
Every challenge up to this point got an attacker something out of
the app,p whether it’s a cookie, a deleted snippet, a ﬁle. This one's
different… The plain text you typed became an instruction the
server followed. That's the real line between "the app leaked data"
and "the attacker is now running code as the app."
Reﬂection questions
Which OWASP Top 10 category (or categories) does this ﬁt into?
(owasp.org/Top10)
A05:2025 injection
What kind of impact could this vulnerability have?
Remote code execution. An attacker can force the server to execute system commands, giving them complete
control over the web server and the underlying operating system.
How would you ﬁx this vulnerability?
Never pass user-supplied data into a template execution context. Use secure template engines that automatically treat
all user input as plain text rather than executable directives, or securely sandbox the template so it has no access.
Challenge 9: Denial of Service (Quit the Server) [white-box] (2
points)
What it is: some admin or maintenance actions are just sitting
there as ordinary links, with no extra conﬁrmation or login check. If
anyone can visit that link, anyone can use it to take the whole app
down for every user on that instance.
⬟ Why this matters: The October 2016 Mirai botnet attack
on Dyn's DNS infrastructure is the large-scale version of
this same idea: by ﬂooding one piece of shared
infrastructure with more trafﬁc than it could handle,
attackers knocked Twitter, Netﬂix, Reddit, and a bunch
of other major sites ofﬂine for hours.
⬟ Heads up: Save this one for LAST! It ends your Gruyere
instance. You won't be able to go back and redo an
earlier challenge afterward without spinning up a
brand-new instance from
https://google-gruyere.appspot.com/start.
1. Log in as an admin (from Challenge 4) and open the server
management page.
2. Notice a "quit the server" link sitting right next to "reset the
server; both are just links, no extra login step, no conﬁrmation.
3. Go ahead and click "quit the server."
⬟ Screenshot: The management page showing the "quit
the server" link before you click it, then the error or
blank page you get afterward when you try to reload
Gruyere.
This is the simplest bug in the activity, and honestly one of the
most damaging in the real world too. A destructive action that
should've needed authentication and a conﬁrmation step, and
instead was just... a link.
Reﬂection questions
Which OWASP Top 10 category (or categories) does this ﬁt into?
(owasp.org/Top10)
A01:2025
What kind of impact could this vulnerability have?
Complete application downtime. Any user who comes across the link can shut down the web server, knocking the
site offline for every user.
How would you ﬁx this vulnerability?
This should never be accessible via a simple HTTP link. It must require an HTTP POST request, verify that the user
is an authenticated admin, and require a confirmation step like a 2-step verification.
Wrap-Up
Once you've wrapped up all 9 challenges, look back over your
reﬂection answers and chew on these:
• Which of these ten bugs could a teammate have caught just
by reviewing the code, before the app ever shipped?
The white-box vulnerabilities, speciﬁcally the elevation of privilege.
A teammate reading the source code would immediately spot that
a debug page was left public or that a critical server action was
missing authentication.
• Which ones would only ever show up by actually running and
attacking the app?
The various forms of XXS are much easier to ﬁnd. They involve
running complex interactions between user input, browsing
rendering engines, etc.
• If you could only add one ﬁx to Gruyere's codebase to wipe
out the most bugs at once, what would it be, and why?
Implement an output encoding library across the entire
application. If every single piece of user input data was checked on
the way in and escaped on the way out, it would simultaneously
neutralise all 3 variants of XSS and stop the server-side template
injection
Want more practice? The Gruyere codelab you bookmarked in
Part 1 has several more challenges we didn't get to here: Cookie
Manipulation, Stored XSS via HTML Attribute or AJAX, Reﬂected
XSS via AJAX, Denial of Service by Overloading, and a few more
conﬁguration and AJAX bugs. They each come with their own
hints and solutions on the ofﬁcial site, so dig in if you want extra
credit or just want to keep going.








Chapeter 7 notes:

ntent: Malicious software (Malware) is designed to cause harm, often for financial gain, revenge, cyber warfare, or simply to exploit system loopholes.

The Vulnerability Gap: Rapid technological advancements often prioritize speed to market over security, leaving flaws like "non-validated inputs" unpatched.

User Ignorance: Hackers heavily exploit a lack of user awareness. Many users ignore browser certificate errors, blindly trust app stores, use pirated or "free" software, and fail to update their anti-virus programs.

Covert Channels: Attackers frequently misuse authorized communication channels to hide their activities. For example, steganography can be used to hide malicious code or stolen data inside a normal-looking image file.

2. The 7 Primary Types of Malware
Spyware: Operates in stealth mode to track and monitor user activities, stealing data like passwords and bank details. Examples: Tracking Cookies, Keyloggers.

<img width="650" height="570" alt="image" src="https://github.com/user-attachments/assets/cb114c8a-a2d9-4e88-8e1a-41d92d515261" />


Adware: Often bundled with websites or freeware to generate revenue via pop-ups. It can secretly track user behavior or act as a gateway for malicious downloads.

Trojans (Trojan Horses): Malicious code disguised as a legitimate, useful program (like a game or utility). It performs the expected function in the foreground while compromising the system in the background.

Viruses: Malicious software that attaches itself to genuine executable files (it requires a "carrier"). They self-replicate and infect other files only when the user executes the carrier program.

Worms: Self-replicating software that does not require a carrier file. They are self-propelling and can automatically spread across networks to infect other systems.

Backdoors: Software installed to provide an attacker with unauthorized, secret access to a system at a later date.

Botnets: A network of compromised "zombie" computers controlled by an attacker to launch large-scale attacks, such as Distributed Denial of Service (DDoS)

Function: Monitors interactions, screen activity, and keystrokes. It can also maliciously alter browser/firewall settings, redirect web traffic, and degrade system performance.

Mitigation:

Only download from trusted, authenticated sites.

Use virtual keyboards (like the Windows On-screen Keyboard) to enter critical passwords.

Regularly delete history, cookies, and cache.

Do not reuse passwords across multiple applications. This seems like common sense, but many people reuse the same password across applications, which can leave all of them vulnerable if someone figures out your password.


Rootkits
Function: Rootkits are highly evasive malware designed to hide their own presence, as well as the presence of other malicious tools (like sniffers and backdoors), from the user and the operating system.

Types of Rootkits:

Kernel-Level: Replaces core OS code or device drivers.

Hypervisor-Level: Modifies the boot sequence to run before the OS or Virtual Machine.

Others: Firmware, Boot Loader-Level, Library-Level, and Application-Level.

Detection & Mitigation:

Because they intercept system calls to hide themselves, they are extremely difficult to detect.

If infected, the most secure remediation is to completely reinstall the OS with a clean copy.

Defend against them by restricting user administrative privileges, ensuring systems are hardened/patched, and using specific anti-rootkit tools (e.g., TDSSKiller, UnHackMe).

<img width="544" height="406" alt="image" src="https://github.com/user-attachments/assets/5a898733-a78f-452d-95af-62823c7fd29c" />


Viruses and Worms
Mechanism: Viruses inject their code into genuine executables. They spread via email attachments, malicious scripts, pirated software, and compromised websites, replicating only when the user triggers the infected carrier file.

