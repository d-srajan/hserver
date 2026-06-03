# Homeserver Usecases Master List
*Dell Wyse 5070 — 107 usecases discussed and curated*

---

## 📸 Photos & Media

1. **Immich** — your own Google Photos, auto-backup every phone photo the moment you're on home WiFi
2. **Google Photos migration** — one-time import of your entire Google Photos history with metadata preserved
3. **Jellyfin** — Netflix-like streaming UI for your own movie/TV library, no subscription ever
4. **Sonarr** — set-and-forget TV show automation, new episodes appear automatically
5. **Radarr** — add a movie once, it downloads, organizes, and appears in Jellyfin automatically
6. **Prowlarr** — the indexer brain that connects Radarr/Sonarr to torrent sites
7. **qBittorrent** — torrent client hidden behind Surfshark VPN, ISP sees nothing
8. **Audiobookshelf** — self-hosted Audible with offline sync, sleep timer, chapter support
9. **Navidrome** — stream your own music library everywhere, your personal Spotify
10. **Kavita** — ebook/manga/comic server with direct Kindle OPDS support
11. **Calibre-Web** — manage and send books to any device, full library management
12. **RomM** — organize your ROM collection with cover art, play retro games directly in browser
---

## 🤖 AI Agents & Automation

13. **Hermes agent** — your existing Telegram bot doing daily briefings and security explainers, migrated from GCE to home server
14. **ZeroClaw** — lightweight Rust-based autonomous agent, 4MB RAM, runs scheduled tasks and sends Telegram messages
15. **n8n** — visual workflow automation gluing all home server apps together, self-hosted Zapier
16. **Activepieces** — simpler n8n alternative for automating workflows without code
17. **Huginn** — autonomous agent that monitors the web and chains actions without LLM
18. **AnythingLLM** — all-in-one local AI with RAG, agents, MCP, document chat
19. **Open WebUI** — polished ChatGPT-like UI connected to OpenRouter/any API, always-on personal AI
20. **Flowise** — visual LangChain agent builder for RAG pipelines and multi-agent workflows
21. **Dify** — production-ready LLM workflow builder with scheduling and API endpoints
22. **Ollama** — run small local LLMs (Phi-3, Gemma) directly on the Wyse, zero API costs

---

## 💰 Finance & Productivity

23. **Firefly III** — full Mint replacement with budgets, rules engine, bank import
24. **Actual Budget** — YNAB-style zero-sum budgeting, local-first, polished UI
25. **Ghostfolio** — track stocks, ETFs, Indian mutual funds, crypto in one dashboard
26. **Wallos** — subscription tracker showing exactly what you're paying monthly
27. **Receipt Wrangler** — AI-powered receipt scanning and auto-categorization
28. **Paperless-ngx** — scan tax docs/insurance papers, OCR extracts text, auto-tags everything
29. **Vaultwarden** — self-hosted Bitwarden password manager for your whole family
30. **Baserow** — visual Airtable alternative for structured data without spreadsheets

---

## 🏋️ Health, Food & Family

31. **wger** — full workout tracker with exercises, weight, measurements, nutrition, REST API
32. **FitTrackee** — self-hosted Strava for outdoor runs/rides/hikes with maps
33. **Mealie** — recipe manager with meal planning and auto-generated grocery lists
34. **Bar Assistant** — manage your home cocktail recipes and ingredient inventory
35. **Baby Buddy** — track your child's sleep, feedings, diaper changes, milestones privately
36. **Tandoor Recipes** — advanced Mealie alternative with nutritional info and scaling

---

## 🎮 Gaming & Entertainment

37. **Sunshine + Moonlight** — stream games from your gaming PC to any device at 4K/120fps, your own GeForce NOW
38. **Pterodactyl/Pelican** — run dedicated multiplayer game servers (Minecraft, Valheim) with web dashboard
39. **LinuxGSM** — CLI tool managing 120+ dedicated game servers on Linux

---

## 🌐 Network & Security

40. **Pihole** — DNS-level ad blocker covering every device on your home network
41. **AdGuard Home** — alternative to Pihole with more filtering options
42. **Tailscale** — zero-config VPN giving you access to all home server services from anywhere
43. **Gluetun + Surfshark** — VPN tunnel specifically for qBittorrent, kill switch prevents IP leaks
44. **beelzebub** — honeypot that detects and logs real attack attempts against your server
45. **Uptime Kuma** — monitors all your services 24/7, Telegram alert the moment anything goes down

---

## 🖥️ Server Management

46. **Portainer** — Docker GUI to manage all containers visually without SSH
47. **Homarr** — unified dashboard linking every service with live widgets showing download progress, now playing
48. **Watchtower** — auto-updates all Docker containers silently overnight
49. **Cronicle** — web UI for cron job management with live logs and history
50. **OliveTin** — web UI for running predefined shell commands without SSH
51. **Healthchecks** — monitors your cron jobs, alerts if a scheduled task silently fails
52. **Ntfy** — self-hosted push notifications triggered from any script or automation
53. **Speedtest Tracker** — runs hourly internet speed tests, graphs ISP actual vs advertised speeds

---

## 📚 Knowledge & Notes

54. **Joplin Server** — self-hosted encrypted personal journal/notes with markdown
55. **Standard Notes** — encrypted private diary with long-term privacy focus
56. **Blinko** — AI-assisted lightweight note tool, good for daily capture
57. **AFFiNE** — Notion + Miro alternative with docs, planning, whiteboards in one
58. **Karakeep** — AI-powered bookmark manager with full-text search
59. **ArchiveBox** — save articles/research/job postings locally before they disappear

---

## 📡 SDR & Radio (RTL-SDR)

60. **ADS-B aircraft tracking** — watch every plane overhead in real time, feed FlightAware
61. **Weather satellite imaging** — auto-capture NOAA/Meteor-M2 passes, get actual cloud photos of California
62. **ACARS decoding** — decode aircraft text messages transmitted between planes and ground
63. **AIS ship tracking** — track every vessel on the Bay and Pacific coast
64. **POCSAG/FLEX pager decoding** — intercept pager traffic still widely used by hospitals
65. **Trunked radio monitoring** — follow unencrypted P25/DMR public safety communications
66. **Hydrogen line radio astronomy** — detect the 1420 MHz cosmic signature of hydrogen in the galaxy
67. **GOES geostationary Earth imagery** — pull full-disk Earth photos from weather satellites
68. **FT8/WSPR DXing** — bounce digital signals off the ionosphere and reach the other side of the planet
69. **Passive radar** — use FM broadcast signals as illuminators to detect aircraft without transmitters
70. **Radiosonde balloon chasing** — track NOAA weather balloons, predict landing zones, physically recover them
71. **TPMS car sensor decoding** — detect your own car approaching home 2 minutes before arrival
72. **Neighborhood weather aggregation** — silently decode every neighbor's 433MHz weather station into one hyperlocal map
73. **Smart meter monitoring** — decode PG&E's 915MHz ERT broadcasts for real-time power consumption
74. **Schumann resonance monitoring** — measure the electromagnetic heartbeat of the entire planet at 7.83 Hz
75. **Solar flare radio burst detection** — watch the ionosphere get slammed by X-class solar flares in real time
76. **Meteor scatter monitoring** — detect meteors burning up by the brief radio mirror they create
77. **Cosmic ray detection** — count muons passing through your apartment with a Geiger counter
78. **Lightning detection network node** — contribute real-time lightning data to the global Blitzortung map
79. **Earthquake early warning node** — USB seismometer makes your Sunnyvale apartment a ShakeNet node
80. **Gravitational wave precursor monitoring** — fluxgate magnetometer looking for theorized pre-event EM signatures
81. **Neutrino shadow detection** — two Geiger counters detecting directional cosmic ray flux asymmetry
82. **Global ship traffic intelligence** — cross-reference AIS, dark vessel RF anomalies, VLF submarine comms
83. **Infrasound monitoring** — barometric pressure sensor detecting distant earthquakes, rocket launches, storms
84. **Starlink satellite monitoring** — passively visualize Starlink beam handoffs and constellation passes overhead

---

## 🏠 Smart Home

85. **Home Assistant** — the everything hub, connects every smart device and sensor with automation
86. **ha-floorplan** — overlay device states on your actual apartment floor plan
87. **Zigbee USB dongle** — control smart bulbs and sensors wirelessly without cloud
88. **Plant sensors** — Xiaomi sensors tracking soil moisture, light, temperature per plant
89. **Smart plugs** — per-device power monitoring and automation triggers
90. **433MHz doorbell/motion alerts** — cheap wireless sensors decoded by RTL-SDR into Telegram pings
91. **TPMS home arrival trigger** — car sensor decoded to trigger home automations before you walk in

---

## 🌍 Content & Social

92. **Postiz/Mixpost** — self-hosted social media scheduler for your content automation project
93. **Listmonk** — self-hosted newsletter manager, your own Mailchimp
94. **Umami/Plausible** — privacy-first web analytics for your portfolio/side projects
95. **Owncast** — self-hosted live streaming server
96. **Gitea** — self-hosted GitHub for personal projects

---

## 🔧 Dev & Infrastructure

97. **Appwrite** — self-hosted Firebase replacement for your side projects
98. **Appsmith** — build internal dashboards and admin panels with drag-and-drop
99. **Metabase** — point-and-click SQL dashboards for your ML experiment data
100. **SearXNG** — self-hosted private search engine aggregating Google/Bing without tracking
101. **Stirling PDF** — self-hosted Swiss Army knife for PDFs
102. **Filebrowser** — web UI to browse and manage server files remotely
103. **Remotely** — self-hosted remote desktop, access any home computer from browser
104. **Frigate NVR** — AI security camera system with person/car detection using Intel QuickSync
105. **Whisper transcription server** — local speech-to-text for meetings and voice memos, no OpenAI
106. **Stable Diffusion** — local image generation on CPU, free forever

---

*Hardware: Dell Wyse 5070 — Ubuntu Server 24.04 LTS — Docker Compose*
*Storage: 480GB SSD (photos) + 2x 1TB HDD (media, mergerfs pool)*
*Network: Ethernet 1Gbps + Tailscale remote access*
*Last updated: June 2026*
