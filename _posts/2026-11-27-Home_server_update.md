---
layout: post
title: "Home server update"
date: 2026-11-27
---

### Nearly a year later

As the title says, that's almost a year since my original post about my server project which means it has been a year I've been running it.

Quite a lot has changed since the original Pi based set up - most notably the transition to a new server machine. The 4GB Pi worked fine for a modest range of containers but one I really wanted to run was Immich which was somewhat more RAM demanding.

I picked up a Dell Optiplex Mini PC second hand from CEX for just over £100. It has a i5-8500T CPU and 16GB DDR4 RAM. It came with a 256GB NVMe SSD which I installed the OS onto - again headless Ubuntu Server. I then added an external SATA drive docking station and a 4TB 3.5" HDD. The second bay is ready for another similar drive whenever I need it.

So, a big upgrade on the Raspberry Pi!

I used the same simple architecture I had previously employed - Docker running on the base OS and all the services running as Docker containers.

One significant change was though to move from a single `docker-compose.yml` for all services to a file *per service. Eg:

```
calum@optiplex:/srv/docker/bentopdf$ cat docker-compose.yml 
services:
  bentopdf:
    image: ghcr.io/alam00000/bentopdf-simple:latest
    container_name: bentopdf
    restart: unless-stopped

    ports:
      - "3001:8080"

    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://localhost:8080"]
      interval: 30s
      timeout: 10s
      retries: 3
```

In addition to Immich, I took advantage of the extra hardware capacity to add a number of useful services. You can see above BentoPDF is one example. (How many people happily upload PDFs to some random website to sign / edit them? Not exactly a secure practice - self hosting such a service fits in nicely with my goal of taking greater control over my data privacy.)

Although I had retired it from its duty as the actual server, I had plans for the Pi! I repurposed it as a dedicated backup node to the new main server. I have detailed this process in this [repo](https://github.com/calumcraig/pi-node-backup). I installed a spare 500GB SSD in the Pi which is more than sufficient - I only backup data from the server, *not media. So, Nextcloud files, Immich images, Gitea data etc. I am developing a visual novel which I host on the Gitea instance so that may rise to a few GBs of data and my Immich library will no doubt grow over time but for the foreseeable that 500GB will be plenty of space.

In addition to the Glances dashboard I had on the previous Pi iteration of the server I added some more monitoring. I have an Uptime Kuma instance running which is set up to send alert emails to me about any failed containers. I even added a small script which monitors default Docker events and alerts me via a Telegram bot:

```
calum@optiplex:/srv/docker/docker-events$ cat watcher.sh 
#!/bin/sh

docker events \
  --filter event=die \
  --filter event=kill \
  --filter event=oom \
  --format '{{json .}}' |
while read -r line; do

  name=$(echo "$line" | jq -r '.Actor.Attributes.name')
  project=$(echo "$line" | jq -r '.Actor.Attributes["com.docker.compose.project"]')
  action=$(echo "$line" | jq -r '.Action')

  text="Docker event: ${project} / ${name} / ${action}"

  curl -fsS \
    -X POST "https://api.telegram.org/bot${BOT_TOKEN}/sendMessage" \
    --data-urlencode "chat_id=${CHAT_ID}" \
    --data-urlencode "text=${text}" \
    >/dev/null

done
```

Probably the other noticeably improvement is the addition of a landing page for the server. The server itself resolves at `http://optiplex.local` and each service lives at a different port. Of course it is entirely possible to bookmark them individually but I decided to create a home page and simply bookmark that in my PCs' browsers. After some searching I found [Homer](https://github.com/homer-dashboard/homer) which fitted the bill perfectly. It's ridiculously simple to set up, it's all determined by one `config.yml`. For example, here is mine:

```
calum@optiplex:/srv/docker/homer/assets$ cat config.yml 
title: "OptiPlex Server"
subtitle: "Home Services Dashboard"

services:
  - name: Media
    items:
      - name: Jellyfin
        url: http://optiplex.local:8096/
        icon: fas fa-play

  - name: Cloud
    items:
      - name: Nextcloud
        url: http://optiplex.local:8080/apps/dashboard/
        icon: fas fa-cloud

  - name: Photos
    items:
      - name: Immich
        url: http://optiplex.local:2283/
        icon: fas fa-images

  - name: Development
    items:
      - name: Gitea
        url: http://optiplex.local:3000/
        icon: fas fa-code

  - name: Notes
    items:
      - name: Memos
        url: http://optiplex.local:5230/
        icon: fas fa-sticky-note

  - name: Observability
    items:
      - name: Glances
        url: http://optiplex.local:61208/
        icon: fas fa-heartbeat

  - name: Torrenting
    items:
      - name: qBittorrent
        url: http://optiplex.local:8090/
        icon: fas fa-cloud-download-alt

  - name: Reading
    items:
      - name: Kavita
        url: http://optiplex.local:5000/
        icon: fas fa-book-open

  - name: PDF Editing
    items:
      - name: BentoPDF
        url: http://optiplex.local:3001/
        icon: fas fa-file-pdf

  - name: Monitoring
    items:
      - name: Uptime Kuma
        url: http://optiplex.local:3002/
        icon: fas fa-heartbeat
```

So, looking back at the [Future considerations](https://calumcraig.github.io/2025/12/02/Home_server_project.html#future-considerations) section of my original blogpost I have covered most of the points I previously flagged. Fan control is no longer an issue since the migration to the new hardware. Documenting the full set up remains outstanding. I would like to do this using Ansible - as I have done for the (albeit much simpler) Pi-node to make the server project fully infrastructure as code. Maybe one for my Christmas / New Year break!