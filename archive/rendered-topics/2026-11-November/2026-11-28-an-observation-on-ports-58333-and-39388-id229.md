# An observation on ports (58333 and 39388)

naiyoma | 2026-11-30 15:56:30 UTC | #1

Since around October, watching the  addresses my node receives, I've noticed a few distinct, non-standard ports that keep showing up.

### :58333

- I've received **30561 distinct addresses** on this port, scattered across many /16s. I never see them announce themselves, every one reaches me second-hand, gossiped by roughly **2300 of my ordinary peers**.
- A uniform, pruned fleet: almost all carry the same service flags, **3081** = NET + WITNESS + LIMITED+ V2.
- By AS they skew to **residential ISPs** the single biggest is **Starlink (AS14593), around 21%**, followed by Comcast, Deutsche Telekom and the like. Almost no cloud hosting.

### **:39388**

- **9,100 distinct addresses**, reaching me the same way gossiped by my peers, never announcing themselves again a uniform pruned fleet, **3080** = WITNESS + LIMITED + V2, the same as :58333 but **without NET**.
- By AS these are the **opposite** of :58333: they cluster on **cloud/VPS hosting** (Cogent, Lunanode, Hetzner, DigitalOcean).

### **Behaviour**

from log history, I tried connecting to these addresses over 2,500 times, 

1255 to :58333, 1249 to:39388,  and not one connection ever succeeded. Every attempt timed out, was refused, or otherwise failed.

-------------------------

b10c | 2026-11-30 15:54:16 UTC | #2

I remember seeing port 39388 a few years ago too. I had not looked into 58333.

Port 39388 might be BTCPay Server 

https://github.com/btcpayserver/btcpayserver-docker/blob/83efeecf5bc7a9cadefa2ffe91b2e5caa4147502/docker-compose-generator/docker-fragments/bitcoincore.yml#L17-L26

and 58333 might be Start9 / StartOS 

https://github.com/Start9Labs/bitcoin-core-startos/blob/b135a9247610ec7ef7c88ff9e1fbb7326be64f41/startos/utils.ts#L45-L46

---

I'm not sure if they know that this leaks. Maybe opening an issue there would be good to let them know.

-------------------------

b10c | 2026-11-30 19:25:20 UTC | #3

I had a look at address-relay data we've been collecting and it seems to me we can get an estimate of how many Start9 and BTCPayServer nodes are on the network. This is interesting to me as we don't really have any feeling or numbers of the size of these node-in-a-box setups. This looks at the number of the addresses we learned about in relay per day and might be significantly under- or over reporting. Still, it gives us a rough picture.  

For Start9, this was introduced in https://github.com/Start9Labs/bitcoin-core-startos/commit/f3698775fecca0eec82a76f14e972ec42016f18d#diff-ee3ddc39d185e66cebea5137836ceb65ca0b2bce2fde81097877525b09e1c800R12 and released sometime in late July 2026.


![image|690x358](upload://hK77AcdN2Ixb3J0PwpBgy0l97E9.png)


![image|690x358](upload://6gbOOY9gQ5rUbNLFgUqljGDpPy2.png)


[quote="naiyoma, post:1, topic:229"]
1255 to :58333, 1249 to :39388, and not one connection ever succeeded. Every attempt timed out, was refused, or otherwise failed.
[/quote]


If they are listening, I assume they might be able to accept inbound connections on 8333 (as that's the port the 58333 port is mapped to). My recommendation would be to fix the leak and fix not being able to accept inbound connections on the announced 58333 port by switching to 8333 all together.

-------------------------

b10c | 2026-11-30 19:28:30 UTC | #4

[quote="b10c, post:3, topic:229"]
If they are listening, I assume they might be able to accept inbound connections on 8333 (as that’s the port the 58333 port is mapped to).
[/quote]

There seem to be about 1500 IPs where the 8333 port is gossiped and reachable, when I also have an 58333 (unreachable) port for the IP.

-------------------------

b10c | 2026-11-30 19:46:08 UTC | #5

Opened https://github.com/Start9Labs/bitcoin-core-startos/issues/417

-------------------------

deadmanoz | 2026-12-01 03:08:52 UTC | #6

I've also been looking at this (and addrman generally) on the side in the last few weeks and have been writing a post about it, should get around to finishing it now :face_with_tongue: 

I have opened a PR on BTCPay too, covers the non-Bitcoin nodes configurations too: https://github.com/btcpayserver/btcpayserver-docker/pull/1278

-------------------------

