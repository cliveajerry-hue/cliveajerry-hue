Systems Design Engineering @ Waterloo, building AI, backend and cloud projects. 

## Featured projects

**AlertSense**: AI alert triage for cloud monitoring. Cut alerts from 55 to 9 and raised precision from 0.40 to 0.89 on 10 public AWS CPU series with an LLM agent (Claude) and RAG.  
Python, PyTorch, FastAPI, FAISS, Docker, Azure  
[Live demo](https://alertsense.livelymushroom-8227da08.canadacentral.azurecontainerapps.io) | [Repo](https://github.com/cliveajerry-hue/alertsense)

**ServeBench**: LLM inference service on a laptop CPU, with a FastAPI gateway in front of llama.cpp, an asyncio load tester and an eval harness. Tuned serving gave 2.5x throughput and cut median time to first token from 35.5 s to 1.5 s at 8 users, with 76.6% accuracy on 500 held-out AG News questions.\
Python, FastAPI, llama.cpp, Prometheus, pytest\
[Repo](https://github.com/cliveajerry-hue/servebench)

**SeatOps**: runs LastSeat on a 3-node Kubernetes (k3s) cluster in Azure and breaks it on purpose under load. With the main database machine off, 3 PostgreSQL copies took bookings again in 98.5 s (median of 3 runs), while a single copy stayed down for the 8 minutes the machine was off. 23,542 confirmed bookings, none lost.\
Terraform, Azure, Kubernetes, PostgreSQL, Prometheus, Grafana, k6\
[Repo](https://github.com/cliveajerry-hue/seatops)

**LastSeat**: ticket booking API that reproduces a double-booking race and fixes it. With 200 users going for 10 seats, 88 of 100 seats were double-booked over 10 runs. With PostgreSQL row locks it was 0.\
Python, FastAPI, PostgreSQL, Redis, k6, Docker\
[Repo](https://github.com/cliveajerry-hue/lastseat)

**TaxiCast:** forecasts ground traffic at Toronto Pearson with a PyTorch U-Net and routes landing aircraft around busy taxiways. On 5 held-out test days, CNN-guided routes met 33% less congestion than shortest paths (simulation).\
Python, PyTorch, NumPy, networkx, GitHub Actions\
[Repo](https://github.com/cliveajerry-hue/taxicast)

**Munchie**: co-built at a hackathon with one teammate. Cloud browser agents sign into fast food rewards accounts and pull deals into one app.  
Node.js, Express, Playwright, Steel.dev, Claude API  
[Repo](https://github.com/cliveajerry-hue/munchie)

## Experience

- Cloud Systems Administrator Co-op at OpenText (Fall 2026)
- Network Analyst Intern at Maple Leaf Foods (Winter 2026)

## Contact

[LinkedIn](https://linkedin.com/in/clive-jerry-57814b331)
