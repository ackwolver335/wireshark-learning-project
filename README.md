# My Wireshark Learning Project 🦈

**Hi! I'm learning about networks and this is my first project!**

## What's This About?

I used Wireshark to capture and analyze my network traffic. Basically, I wanted to see what happens when I browse the internet, and learn how all these protocols work.

This was my first time doing anything like this, so if you're also a beginner - welcome! We're learning together! 😊

---

## What I Did

- ✅ Installed Wireshark
- ✅ Captured 7,043 packets (sounds like a lot, right?)
- ✅ Analyzed HTTP traffic (websites)
- ✅ Tested DNS (how websites get their addresses)
- ✅ Found some network problems
- ✅ Learned about TCP, HTTPS, and more!

---

## Quick Look at My Results

### HTTP Traffic
I visited http://neverssl.com and captured everything. You can actually READ the website's response because HTTP isn't encrypted!

**Cool things I found:**
- Websites send back compressed data
- Status codes: 200 = success, 301 = redirect
- My browser tells websites A LOT about itself

### DNS Lookups
I looked up google.com, facebook.com, and amazon.com.

**What I learned:**
- DNS is super fast (less than 50ms!)
- Amazon uses multiple IP addresses (load balancing)
- Every website visit starts with DNS

### Problems I Found
- Some packets got lost and had to be resent (0.51% - pretty good!)
- A few "zero window" issues when my computer was busy
- But overall, my network is pretty healthy!

---

## Screenshots

I took 15 screenshots showing:
- HTTP requests and responses
- DNS queries
- TCP handshakes
- Network problems
- HTTPS traffic
- Ping tests
- And more!

Check them out in the `/screenshots` folder!

---

## Files in This Project

```
my-wireshark-project/
│
├── README.md                    (← You are here!)
├── REPORT.md                    (My full learning report)
│
├── screenshots/                 (All my screenshots)
│   ├── 01_http_traffic.png
│   ├── 02_tcp_handshake.png
│   └── ... (15 total)
│
├── data/
│   ├── http_requests.txt       (HTTP data I captured)
│   ├── dns_results.txt         (DNS lookup results)
│   └── stats.csv               (My statistics)
│
├── filters/
│   └── useful_filters.txt      (Filters that helped me)
│
└── captures/                    (Actual capture files - optional)
    └── my_traffic.pcapng
```

---

## How I Did This

### Step 1: Install Wireshark
Downloaded from wireshark.org and installed it.
**Windows tip:** Run as Administrator!

### Step 2: Pick Interface
I chose "Wi-Fi" from the list (that's my network card).

### Step 3: Start Capturing
Clicked the blue shark fin button and watched packets fly by! 🦈

### Step 4: Do Stuff
- Visited some websites
- Ran ping tests
- Did DNS lookups

### Step 5: Stop & Analyze
Clicked the red square, then used filters to find interesting stuff.

---

## Filters I Used

These really helped me find what I was looking for:

```
http                        Show only websites
dns                         Show DNS lookups
tcp.port == 443            Show HTTPS traffic
icmp                        Show ping tests
tcp.analysis.retransmission Show problems
ip.addr == 192.168.0.103   Show my computer's traffic
```

**Tip:** Type these in the green filter bar at the top!

---

## My Stats

| Thing | Number |
|-------|--------|
| Total Packets | 7,043 |
| Time | 85 seconds |
| HTTP Requests | 3 |
| DNS Queries | 39 |
| Problems Found | 36 retransmissions |
| Ping Success | 100%! |

---

## What I Learned

### The Technical Stuff
- How websites communicate (HTTP)
- What DNS does (like a phonebook)
- TCP handshakes (the "hello" before talking)
- Why HTTPS is encrypted (can't see the data)
- Networks aren't perfect (packets get lost sometimes)

### The Surprising Stuff
- DNS is REALLY fast
- My browser shares lots of info
- Big websites use multiple servers
- Even encrypted traffic shows some information
- Wireshark shows EVERYTHING happening on the network

### Skills I Gained
- Reading packet captures
- Using filters effectively
- Troubleshooting network issues
- Understanding protocols
- Technical documentation

---

## Challenges I Faced

### 😰 Problem: Too Many Packets!
**Solution:** Use filters! Don't try to read everything at once.

### 😰 Problem: Everything Looks Confusing
**Solution:** Start with one protocol (HTTP is easiest), then move to others.

### 😰 Problem: Can't See HTTP Content
**Solution:** Right-click packet → Follow → HTTP Stream

### 😰 Problem: No Interfaces Showing
**Solution:** Run Wireshark as Administrator (Windows)

---

## Want to Try This Too?

Here's what you need:

**Requirements:**
- A computer (Windows/Mac/Linux)
- Wireshark (free!)
- Internet connection
- About 2-3 hours
- Patience! 😊

**Steps:**
1. Install Wireshark from wireshark.org
2. Pick your network interface (Wi-Fi or Ethernet)
3. Click the shark fin to start
4. Visit http://neverssl.com
5. Stop capture after 30 seconds
6. Use filter: `http`
7. Explore!

---

## Helpful Resources

These helped me a LOT:

**Videos:**
- NetworkChuck on YouTube (search "Wireshark tutorial")
- David Bombal's networking videos

**Websites:**
- wireshark.org (official documentation)
- wiki.wireshark.org (sample captures to practice)

**Practice Sites:**
- neverssl.com (safe HTTP site for testing)

---

## What's Next?

Things I want to learn:
- [ ] Wireless packet capture
- [ ] VPN traffic analysis
- [ ] Finding security issues
- [ ] More advanced filters
- [ ] Maybe get certified?

---

## Questions?

I'm still learning too! But if you have questions:
- Open an issue on GitHub
- We can figure it out together!

---

## Notes for Other Beginners

**Don't get overwhelmed!** Wireshark shows A LOT of information. That's normal.

**Start small:** Capture for 30 seconds, not 30 minutes.

**Use filters:** This is the most important skill!

**Follow tutorials:** NetworkChuck and David Bombal are great.

**Practice:** The more you do it, the easier it gets.

**Ask questions:** The Wireshark community is friendly!

---

## About Me

I'm a beginner learning about networking and cybersecurity. This project took me about 3 hours to complete (plus many more hours watching tutorials 😄).

If I can do this, you can too!

---

## License

Feel free to use this project to learn! MIT License.

---

## Thanks To

- **NetworkChuck** for making networking fun
- **Wireshark community** for great docs
- **My internet** for not dying during testing
- **You** for checking out my project!

---

**Project Status:** ✅ Complete and working!  
**Difficulty:** Beginner-Friendly (but challenging)  
**Time to Complete:** 3 hours + tutorials  
**Fun Rating:** 8/10 ⭐⭐⭐⭐⭐⭐⭐⭐  

---

*Made with ☕ and lots of patience by a networking beginner in January 2026*

**Let's learn together! 🚀**