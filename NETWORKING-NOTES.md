# Networking Notes

These are my notes from learning networking the slow way — by building seven
small things and breaking them, instead of watching videos. Each project
added one idea, and each idea built on the one before it.

I wrote this for a friend who knows a little Python but nothing about networks.
If that's you, you should be able to read it top to bottom and come out the
other side actually understanding what happens when you open a website.

I'm not going to pretend I knew all this going in. A lot of it I learned from
things that broke, and I've written those bits down too, because the mistakes
were usually the interesting part.

---

## The big picture first

Here's the whole journey in one picture. Everything below this is just detail.

```
   you type                  the machine does
   ---------                 ----------------
   "google.com"
        |
        |  1. DNS looks up the name ......... "what number is google.com?"
        v                                          -> 142.250.x.x
   an IP address
        |
        |  2. open a connection to that IP on a port (TCP)
        v
   a connection
        |
        |  3. send bytes one way, receive bytes back
        v
   a conversation
        |
        |  4. speak a protocol: HTTP asks for a page,
        v      TLS wraps it in encryption
   a web page
```

Every project below is one box in that picture. That was the whole plan.

---

## 1. tcp-echo — the "hello world" of networking

**The one-line idea:** two programs. One waits for a connection, the other
connects, and whatever you send comes right back. Like shouting into a canyon.

**What I built:** a small server and client in plain Python. The server can
handle several people at once (each in its own thread), and there are four
tests.

**The words, in plain English:**

- A **socket** is like a phone. You make one, and it can talk to another one.
- An **IP address** is a building's address. A **port** is the room number
  inside it. A server "listens" on one room number.
- The server **binds** to an address and port (claims the room), **listens**
  (sits by the phone), and **accepts** (picks up when someone calls).

**What actually clicked:** a server has to be listening *before* the client
tries to connect. If it isn't, the client gets "connection refused" — that's
not a bug, that's the network telling you nobody was home.

**What surprised me:** on this laptop, connecting to a closed port takes about
two seconds before it says "refused." Two whole seconds to hear "no." That
mattered later — if a test only waits one second, it thinks the port is
invisible when really it just hadn't answered yet.

**The lesson:** `recv()` just sits there and waits until data arrives. That's
why one slow client can freeze a whole server — unless you give each client
its own thread.

---

## 2. tcp-chat — when one client isn't enough

**The one-line idea:** same as echo, except a message from one person goes to
*everyone else* instead of back to the sender. A chat room.

**What I built:** a threaded server that keeps a list of connected people and
broadcasts each message to all of them except the sender. It announces when
someone joins or leaves. The client uses two threads — one for typing, one for
listening — so you can do both at the same time.

**The words:**

- A **thread** is a worker inside the program. Several threads = several
  workers, all running at once.
- A **lock** is a "one at a time" sign on a shared thing. If two threads edit
  the same list at once, they can trip over each other and corrupt it. The
  lock makes them take turns.

**What broke (the best part):** I forgot one `.encode()`. In Python 3, text
("strings") and raw bytes are different types, and the network only speaks
bytes. I handed `sendall` a string, it threw a `TypeError`, my error handler
was only catching network errors (`OSError`), so the exception escaped and
**that thread quietly died.** The server then happily announced "Alice left"
even though Alice was still sitting there.

**What I learned from it:** a dead thread says nothing. It doesn't crash the
program, it just stops. So when you see weird behaviour like someone "leaving"
for no reason, check whether a worker actually died silently. Also: in Python 3,
strings are not bytes, and mixing them up is one of the most common networking
bugs.

**Why the client needs two threads:** because `recv()` blocks. If your one and
only thread is waiting to receive, it can't also let you type. Give receiving
its own worker and the typing stays responsive.

---

## 3. dns-lookup — turning names into numbers

**The one-line idea:** how does "google.com" become an IP address? This tool
does that lookup, does the reverse (IP back to a name), times it, and asks
different DNS servers what they think.

**What I built:** a command-line tool that resolves a domain, does reverse
lookups, shows timing, and can send a raw DNS question over UDP to compare
Google (8.8.8.8), Cloudflare (1.1.1.1), and the local resolver.

**The words:**

- **DNS** is the internet's phonebook. You give it a name, it gives you a
  number. Nobody memorises IP addresses; they memorise names and let DNS fill
  in the rest.
- **UDP** is the transport DNS usually uses. Think of it as a postcard: you
  scribble a question, drop it in the mail, and hope for an answer. No
  handshake, no tracking, no guarantee. It's fast and cheap.
- **`getaddrinfo()`** is how you ask your operating system "what addresses does
  this name have?" It does the DNS work for you.

**What surprised me:** the same domain gives *different* IP addresses
depending on which DNS server you ask. That's not a mistake — big sites hand
out different addresses so you get routed to a nearby server. That's called
load balancing, and you can watch it happen from your own terminal.

**The lesson:** before any connection is made, a name lookup almost always
happens first. DNS is that quiet first step nobody thinks about — until it
fails, and then nothing works.

---

## 4. port-scanner — knocking on doors

**The one-line idea:** try connecting to a bunch of ports and see which ones
answer. Open doors answer, closed ones don't.

**What I built:** a scanner that fires lots of connection attempts at once
(50 by default), sorts each port into open / closed / timeout, labels
well-known services (80 = http, 443 = https, 22 = ssh), and can grab the
"banner" a service says when you connect.

**The words:**

- **Open port:** someone's in that room. The connection completes.
- **Closed port:** the room is empty. The network refuses you.
- **Timeout:** nobody says anything at all. Could be a firewall quietly
  dropping your knock — you can't tell the difference between "silent" and
  "slow" from the outside.

**What surprised me:** 25 ports scanned in about 2 seconds with threads, versus
roughly 50 seconds if you did them one at a time. And a *slow* refusal looks
exactly like a *firewall* — same "no answer in time." That's a real-world trap:
scanners get fooled by slow networks.

**The lesson:** each connection attempt is a real TCP handshake, so it shows up
in the target's logs. Scanning machines you don't own is illegal in most
places. This one is for your own laptop and localhost only — checking what
you're accidentally exposing is a genuinely useful, defensive habit.

---

## 5. latency-analyzer — how fast, and what gets lost

**The one-line idea:** send probes over UDP and over TCP, measure how long the
round trip takes, and count how many vanish or arrive out of order.

**What I built:** two echo servers (one UDP, one TCP) and a client that reports
the minimum, average, maximum, and median round-trip time, plus *jitter* (how
much the timing wobbles) and packet loss. It even draws a little text
histogram. The UDP server can simulate a bad network so you can watch loss and
reordering happen.

**The words:**

- **RTT (round-trip time):** time for a message to go and come back.
- **Jitter:** how much that time jumps around. Steady is good for calls and
  games; jumpy is bad.
- **Packet loss:** a message that never arrived. TCP retries silently; UDP
  does not.

**What surprised me #1 (my own bug):** my first measurement said UDP was a
hundred times slower than TCP. That was nonsense. I had fired all 300 probes
in one burst and *then* started collecting replies, so the first probe's
"round trip" secretly included the time it took to send all the others. Once I
switched to send-one-wait-one, both landed around 0.04–0.06 milliseconds. The
lesson: **you measure your measuring method, not just the network.**

**What surprised me #2:** on loopback (same machine), TCP was just as fast as
UDP — sometimes faster. The famous "UDP is faster" advantage only shows up on
real networks with distance and loss, not inside your own computer.

**What surprised me #3:** my first "reorder" simulator didn't reorder anything.
It always sent the older packet first, which is still in order. The analyzer
correctly reported zero reordering — that's how I caught it. I fixed the
simulator to sometimes send the newer one first, and then it flagged half the
packets as out of order.

**The lesson:** TCP promises order and delivery; UDP promises nothing and lets
you build what you need on top. That's also why the UDP server is tiny — one
loop, no accept, no threads — while the TCP server needs all that machinery.

---

## 6. http-tool — the language of the web

**The one-line idea:** build a tiny `curl` by writing HTTP by hand, to see that
it's just text over a TCP connection.

**What I built:** GET, HEAD, and HTTPS requests, plus a throwaway local server
for testing. No `requests` library — just sockets.

**The words:**

- **HTTP** is a text conversation. You send a line like
  `GET /page HTTP/1.1`, then some headers (the `Host` header is required),
  then a blank line, then the body. The reply is a status line
  (`200 OK`, `404 Not Found`), more headers, a blank line, and the body.
- **HTTPS** is the exact same conversation, just wrapped in encryption (TLS).

**What clicked:** a web page is not magic. It's a few lines of text travelling
over a TCP connection you already know how to make. Once you've written the
request by hand, the whole web feels a lot less mysterious.

---

## 7. tls-inspector — reading the certificate

**The one-line idea:** HTTPS is HTTP inside TLS. Instead of *building*
encryption (a huge topic on its own), look at what the TLS handshake already
tells you.

**What I built:** a tool that connects to any HTTPS host and prints the
negotiated protocol (TLS 1.2 or 1.3), the cipher in use, and the certificate's
subject, issuer, validity dates, and the list of names it's valid for. It also
flags bad certificates.

**The words:**

- **TLS** is the sealed tube around your TCP connection. Everything inside is
  scrambled, so nobody in between can read or change it.
- A **certificate** is the server's ID card. It says "I really am example.com"
  and it's signed by a company your computer already trusts (a Certificate
  Authority).
- **SAN** (Subject Alternative Name) is the list of names the ID card covers —
  modern browsers trust this, not the old "Common Name" field.
- **Expiry** is when the ID card stops being valid. Past that date, browsers
  refuse to trust it.

**What surprised me:** when you turn certificate checking *off* in Python,
`getpeercert()` hands you back an empty dictionary. The certificate is only
parsed *after* a successful verification. So to inspect a broken certificate
you have to grab the raw bytes and decode them yourself. (That's also how I
got to see that a self-signed certificate has the same name as its issuer —
it vouched for itself.)

**What I saw in real life:** `example.com` used TLS 1.3 with a strong cipher,
its certificate valid for a few more months. `expired.badssl.com` failed
verification because its certificate expired back in 2015 — the tool printed
a big warning and showed *minus four thousand days* left.

---

## 8. net-capstone — putting it all in one box

**The one-line idea:** one command that can do all of the above.

**What I built:** `net` — a single command-line tool with subcommands: `dns`,
`scan`, `latency`, `http`, `tls`, plus pointers to the interactive
`echo` and `chat` servers. It doesn't copy code; it imports each project and
runs it.

**What it proved:** the projects really are modular. The whole stack —
name lookup, connection, probing, measuring, web requests, encryption — can
live behind one interface. That's the real point of the capstone: not that
it's hard, but that it shows everything fits together.

---

## The map, now that it's done

```
Layer                What it's about              Which project
---------------------------------------------------------------
transport (TCP)      reliable, ordered stream     tcp-echo, tcp-chat
transport (UDP)      fire and forget              latency-analyzer, dns-lookup
naming               names -> IP addresses        dns-lookup
probing              which doors are open         port-scanner
application          the language of the web      http-tool
security             encryption + identity        tls-inspector
glue                 one door for everything      net-capstone
```

Read that top to bottom and you've got the shape of basic networking:
names get resolved, connections get made, bytes get moved (reliably or not),
protocols get spoken, and security gets layered on top.

---

## How I know it actually worked

I didn't just write code and assume. Every project has real tests running
against real sockets on this machine:

| Project | Tests | What they check |
|---|---|---|
| tcp-echo | 4 | echoes back, multiple clients, refusals |
| tcp-chat | 5 | broadcast, no self-echo, join/leave, errors |
| dns-lookup | 6 | resolution, reverse, bad names, raw UDP |
| port-scanner | 12 | open/closed detection, banners, parsing |
| latency-analyzer | 7 | loss, reorder, ordering, stats |
| http-tool | 3 | request building, response parsing, GET |
| tls-inspector | 6 | cert decoding, dates, verified/unverified |
| net-capstone | smoke | runs the real projects end to end |

If a test passes, it's because a real server answered a real socket, not
because I hoped it would.

---

## If you're learning this too

A few things I'd pass on, honestly:

1. **Build the smallest thing that works, then break it on purpose.** I
   learned more from the missing `.encode()` and the fake "reorder" than from
   anything that worked first try.
2. **Measure instead of assuming.** Textbooks say UDP is faster than TCP. On
   my own laptop it wasn't. The only way to know is to time it yourself.
3. **Silent failures are the worst kind.** A dead thread, a dropped packet, a
   timed-out port — none of them shout at you. Learn what "nothing happened"
   looks like.
4. **Only point tools at your own machines** unless you have permission. The
   scanner and the probes are for learning on localhost.

## What's next (not required, just where the road goes)

Basic networking is done. The next tier is different: capturing packets,
working with raw sockets, understanding NAT and firewalls, load balancing, and
IoT protocols like MQTT. But everything after this still rests on the same
handful of ideas above — names, connections, bytes, protocols, trust.
