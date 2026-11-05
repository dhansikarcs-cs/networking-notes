# Networking Notes

I learned networking by building small things and breaking them, not by
watching videos. Seven projects, one idea each, and then one tool that puts
them all together. I wrote these notes for a friend who knows a little Python
and nothing about networks. If that's you, you can read this top to bottom and
come out the other side understanding what really happens when you open a
website.

I'm not pretending I got it right the first time. Most of what I actually
learned came from things going wrong, so the mistakes are in here too. They
were usually the interesting part anyway.

## The whole picture, before the details

When you type a name like google.com into a browser, a lot happens before a
single pixel shows up. First your computer has to turn that name into a number,
an IP address, because numbers are what machines use to find each other. That
lookup is DNS, the internet's phonebook.

Once it has the number, it opens a connection to that machine on a specific
port. Think of the IP address as a building and the port as a room number
inside it. That connection is usually TCP, and TCP's whole job is to make the
conversation reliable and in order. If something gets lost on the way, TCP
quietly sends it again.

Then the two sides talk by sending bytes back and forth. What those bytes mean
depends on the protocol they agreed on. HTTP is how you ask for a web page.
TLS is the layer that scrambles the conversation so nobody sitting in the
middle can read or change it.

Every project below is one part of that story.

## 1. Making two programs talk

The first project was the simplest possible network conversation. One program
waits for a connection, the other connects, and whatever one sends comes
straight back. It's the networking version of shouting into a canyon and
hearing your own voice.

The waiting side is called a server. It takes a socket, which is basically a
phone, and binds it to an address and a port, which is like claiming a room and
sitting next to the phone in it. Then it listens, and when a client calls, it
accepts. The client does the easy part: it creates a socket, connects, and
starts talking.

What really clicked for me was that the server has to already be listening
before the client tries to connect. If it isn't, the client gets "connection
refused." That's not a bug. That's the network telling you nobody was home.

One thing surprised me. On this laptop, trying to connect to a closed port
takes about two seconds before the refusal comes back. Two whole seconds just
to hear no. That little detail bit me later, because if a test only waits one
second, it decides the port is invisible when really it just hadn't answered
yet.

The bigger lesson was about waiting. Receiving data just sits there until
something arrives. That means one slow client can freeze a whole server, unless
you give each client its own worker to handle it.

## 2. When one client isn't enough

The next step was turning the echo into a chat room. Same idea, except a
message from one person goes to everyone else instead of back to the sender.
The server keeps a list of who is connected, and whenever someone speaks it
passes the message along to the rest.

Now there are several workers running at once, one per connected person. The
moment you have several workers sharing a list, you have a new problem. If two
of them edit that list at the same moment, they can trip over each other and
corrupt it. The fix is a lock, which is just a "one at a time" sign. Whoever
holds the lock gets to touch the list, and everyone else waits their turn.

The client needed two workers as well, one to type and one to listen. That's
because receiving blocks. If your only worker is sitting there waiting to
receive, it can't also let you type, so you'd be stuck. Giving receiving its
own worker keeps the typing responsive.

This is also where I hit my best bug. I forgot the encode step. In Python
3, text and raw bytes are two different types, and the network only understands
bytes. I handed the send function a piece of text, it threw an error, and my
error handling was only catching network errors, so the error slipped past it
and that worker quietly died.

Here's the nasty part. A dead worker doesn't crash the program. It just stops.
So the server cheerfully announced that Alice had left the chat, even though
Alice was still sitting right there. That taught me something I still think
about: silent failures are the worst kind. When something weird happens for no
reason, check whether a worker actually died without telling anyone.

## 3. Turning names into numbers

Somewhere before any of that can happen, the name has to become an address.
This project does that lookup, does the reverse, times it, and asks different
DNS servers what they think.

DNS is the phonebook. You give it a name, it gives you a number. Nobody
memorises IP addresses. They memorise names and let DNS fill in the rest. Most
of the time DNS uses UDP, which is worth understanding now because it behaves
completely differently from TCP.

UDP is a postcard. You scribble your question, drop it in the mail, and hope
for an answer. There's no handshake, no tracking, no guarantee it arrives, and
nobody tells you if it got lost. It's fast and cheap, and for a short question
like "what is the address of this name" that trade is worth it.

The thing that genuinely surprised me was this. The same domain gives different
IP addresses depending on which DNS server you ask. That's not a mistake.
Big sites hand out different addresses so you get sent to a server that's
nearby. It's called load balancing, and you can watch it happen from your own
terminal just by asking a few different servers the same question.

The lesson I took away is that before anything else happens on the internet, a
name lookup happens first. It's the quiet first step nobody thinks about, right
up until it breaks, and then nothing works at all.

## 4. Knocking on doors

A port scanner is a simple idea with a satisfying result. Try connecting to a
bunch of ports and see which ones answer. An open port answers right away. A
closed one refuses you. And some just say nothing at all.

That third case is the sneaky one. When nothing answers, it could be a firewall
quietly dropping your knock, or it could just be a slow machine. From the
outside those two look exactly the same, which is a real trap: a slow refusal
looks just like a wall.

What made this project click was speed. Scanning twenty five ports one at a
time took about fifty seconds, because of that two second delay I mentioned.
Scanning them all at once with fifty workers took about two seconds. The
slowest worker sets the pace, not the sum of all of them. That's why every real
scanner fires lots of connections at the same time.

I also had the scanner grab the little greeting some services send as soon as
you connect, which is called a banner. A fake mail server said hello right away
and the scanner caught it. A fake web server said nothing, because web servers
wait for you to ask first.

One thing I want to be clear about: every connection attempt is a real
handshake, so it shows up in the target's logs. Scanning machines you don't
own is illegal in most places. This one is for your own laptop and localhost.
Honestly, that's the most useful version anyway, because it tells you what you
are accidentally exposing.

## 5. How fast, and what gets lost

This one was about the other transport, UDP, and how it differs from TCP when
you actually measure it instead of just reading about it. It sends probes over
both, times the round trip, and counts how many disappear or arrive out of
order.

Round trip time is exactly what it sounds like: how long a message takes to go
and come back. Jitter is how much that time wobbles from one message to the
next. Packet loss is a message that never arrived at all. A phone call or a
game cares a lot about jitter, because a jumpy connection makes voices break
up.

I managed to fool myself badly here, and I'm keeping the story in because it's
the most useful thing I learned. My first measurement said UDP was about a
hundred times slower than TCP. That made no sense. The problem was my method. I
fired three hundred probes in one burst and only then started collecting the
replies, so the first probe's "round trip" quietly included the time it took to
send all the others. Once I switched to sending one and waiting for it, both
landed around a twentieth of a millisecond. The lesson is that you measure your
measuring method, not just the network.

The second surprise was that on my own laptop TCP was just as fast as UDP,
sometimes faster. The famous "UDP is faster" advantage is about real networks
with distance and loss, not about two programs on the same machine.

The third surprise was my own bug again. My reorder simulator didn't actually
reorder anything. It always sent the older packet first, which is still in
order. The analyzer correctly reported zero reordering, and that's how I caught
it. Once I made it sometimes send the newer packet first, it flagged half the
packets as out of order.

And this is where the difference between the two transports really landed for
me. TCP promises order and delivery. UDP promises nothing, so anything you need
has to be built on top. That's also why the UDP server was tiny, just one loop
with no accepting and no threads, while the TCP server needed all that extra
machinery to keep its promises.

## 6. The language of the web

Next I wanted to see what a web page really is. So I built a tiny curl by hand,
using nothing but sockets.

The answer is that HTTP is just a text conversation. You send a line like
"GET /page HTTP/1.1", then a few headers, and the host header is required, then
a blank line, then the body if there is one. The reply is a status line like
"200 OK" or "404 Not Found", more headers, a blank line, and then the body.

HTTPS is the exact same conversation, just wrapped in encryption. Nothing about
the text changes. The tube around it changes.

What clicked is that a web page isn't magic. It's a few lines of text travelling
over a connection I already knew how to make. Once I'd written the request by
hand, the whole web felt a lot less mysterious.

## 7. Reading the certificate

To understand HTTPS, I didn't try to build encryption. That's a whole subject
on its own and a bad idea to invent yourself. Instead I looked at what the TLS
handshake already tells you, because it hands over a lot.

TLS is the sealed tube around the connection. Everything inside is scrambled,
so nobody in between can read it or change it. To prove it's really talking to
the right server, the server shows a certificate, which is basically an ID
card. It says "I really am example.com," and a company your computer already
trusts has signed it. Browsers check that signature, check the name matches,
and check the card hasn't expired, all before they trust a single byte.

The surprise here was a Python quirk. When you turn certificate checking off,
the function that should give you the certificate hands back an empty
dictionary. It turns out Python only parses the certificate after a successful
check. So to inspect a broken one, you have to grab the raw bytes and decode
them yourself. That's also how I got to see that a self signed certificate has
the same name as its issuer, because it vouched for itself.

In real life I pointed it at example.com and it showed a strong modern setup,
TLS 1.3 with a good cipher and a certificate valid for a few more months. Then
I pointed it at a site with an expired certificate and it printed a big warning
and showed minus four thousand days left. That number alone taught me more
about certificate checks than any explanation could.

## 8. Putting it all in one box

The last project wasn't really a new idea. It was a way to prove the others fit
together. One command with subcommands for DNS, scanning, latency, HTTP and
TLS, plus pointers to the interactive chat and echo servers.

It doesn't copy any of the earlier code. It imports each project and runs it,
which is the whole point. When one tool can drive all of them, you know the
pieces were actually modular instead of seven unrelated scripts.

## The map, now that it's done

If you want to remember the shape of it, here's the short version in words.

TCP is the reliable, ordered transport, and that's what the echo and chat
projects taught. UDP is the fire and forget one, and the latency project and
the raw DNS question taught that. DNS is naming, turning names into addresses.
Port scanning is about probing which doors are open. HTTP is the language of
the web sitting on top of TCP. TLS is the security layer wrapped around it. And
the capstone is just one door onto all of it.

Read that paragraph again slowly and you've got the shape of basic networking.
Names get resolved, connections get made, bytes get moved reliably or not,
protocols get spoken, and trust gets layered on top.

## How I know it actually worked

I didn't just write code and assume it was fine. Every project has real tests
that run against real sockets on this machine. Four for echo, five for chat,
six for DNS, twelve for the scanner, seven for latency, three for HTTP, six for
TLS, plus a quick end to end check for the capstone.

When those tests pass, it's because a real server answered a real socket. Not
because I hoped it would.

## If you're learning this too

A few things I'd genuinely pass on.

First, build the smallest thing that works, then break it on purpose. I learned
more from the missing encode call and the fake reorder than from anything that
worked the first time.

Second, measure instead of assuming. Everyone says UDP is faster than TCP. On
my own laptop it wasn't. The only way to know is to time it yourself.

Third, watch out for silent failures. A dead worker, a dropped packet, a timed
out port. None of them shout at you. Learn what "nothing happened" looks like,
because that's usually where the real problem is hiding.

And fourth, only point these tools at machines you own or have permission to
test. The scanner and the probes are for learning on localhost. The moment you
point them somewhere else, you've crossed from curious to something else.

## Where the road goes next

Basic networking is done. The next tier is a different kind of work: capturing
packets, using raw sockets, understanding NAT and firewalls, load balancing,
and IoT protocols like MQTT. But everything after this still rests on the same
handful of ideas above. Names, connections, bytes, protocols, and trust.
