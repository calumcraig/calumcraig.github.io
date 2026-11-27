---
layout: post
title: "Home server update"
date: 2026-11-TBC
---

### Nearly a year later

As the title says, that's almost a year since my original post about my server project which means it has been a year I've been running it.

Quite a lot has changed since the original Pi based set up - most notably the transition to a new server machine. The 4GB Pi worked fine for a modest range of container but one I really wanted to run was Immich which was somewhat more demanding.

I picked up a Dell Optiplex Mini PC second hand from CEX for just over £100. It has a i5-8500T CPU and 16GB DDR4 RAM. It came with a 256GB NVMe SSD which I installed the OS onto - again headless Ubuntu Server. I then added an external SATA drive docking station and a 4TB 3.5" HDD. The second bay is ready for another similar drive whenever I need it.

So, a big upgrade on the Raspberry Pi!

I used the same simple architecture I had previously employed - Docker running on the base OS and all the services running as Docker containers. 