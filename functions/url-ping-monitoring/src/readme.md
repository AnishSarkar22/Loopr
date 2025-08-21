# 🚀 Built Loopr: Open-Source URL Monitoring & Webhook Automation Platform

Hey Reddit! 👋 

I've been working on **Loopr** for the past few months and finally decided to share it with the community. It's a comprehensive, self-hostable URL monitoring and webhook automation platform that I built to solve real monitoring pain points.

## 🔍 What is Loopr?

Loopr is an intelligent URL & API monitoring service with automated webhook scheduling. Think of it as a combination of Uptime Robot + Zapier webhooks, but fully open-source and self-hostable.

**Key Features:**
- ⚡ Real-time URL/API monitoring with custom ping intervals
- 🔄 Automated webhook scheduling and delivery
- 📊 Advanced analytics with response time tracking
- 🚨 Smart alerting system with email notifications
- 🏗️ Distributed worker architecture for high availability
- 📱 Modern, responsive dashboard built with SvelteKit

## 🛠️ Technical Architecture

**Frontend:** SvelteKit + TailwindCSS + DaisyUI  
**Backend:** Appwrite BaaS + Node.js serverless functions  
**Database:** MariaDB with Redis caching  
**Infrastructure:** Docker + Traefik reverse proxy

The coolest part is the **distributed monitoring system** - it uses multiple worker nodes to distribute monitoring tasks, preventing single points of failure and optimizing resource usage.

## 🎯 What Makes It Special?

1. **Intelligent Load Balancing**: Automatically redistributes monitoring tasks based on node performance
2. **Adaptive Batch Processing**: Batch sizes adjust dynamically based on function timeouts and system load
3. **Fault Tolerance**: Individual failures don't stop the entire monitoring pipeline
4. **Resource Optimization**: Efficient database sharding and query patterns for scalability
5. **Webhook Automation**: Built-in webhook scheduler with retry mechanisms and delivery tracking

## 📈 Performance Optimizations

- Parallel processing with configurable chunk sizes
- Smart querying with offset-based pagination
- Connection pooling for database efficiency
- Memory-efficient operations to prevent resource exhaustion
- Time-aware execution with intelligent timeout handling

## 🐳 Easy Self-Hosting

One-command deployment with Docker Compose:

```bash
git clone https://github.com/AnishSarkar22/Loopr.git
cd Loopr
cp .env.example .env
# Configure your settings
docker-compose up -d
```

The setup includes everything: Appwrite backend, MariaDB, Redis, Traefik proxy, and automatic SSL with Let's Encrypt.

## 🔓 Open Source & Community

Released under **AGPL-3.0** license - fully open source with strong copyleft protections. I believe monitoring tools should be transparent and community-driven.

**GitHub**: https://github.com/AnishSarkar22/Loopr

## 🤔 Why I Built This

I was frustrated with existing monitoring solutions being either:
- Too expensive for small projects
- Limited in webhook automation capabilities  
- Closed-source with vendor lock-in
- Lacking advanced analytics and distributed architecture

Loopr solves all these issues while being completely self-hostable.

## 🎭 What's Next?

- Mobile app for on-the-go monitoring
- Prometheus/Grafana integrations
- Advanced notification channels (Slack, Discord, etc.)
- Multi-region monitoring nodes
- API rate limiting and advanced security features

## 💭 Looking for Feedback!

I'd love to hear your thoughts:
- What monitoring challenges do you face?
- What features would you find most valuable?
- Any architecture improvements you'd suggest?

**Try it out** and let me know what you think! Always happy to discuss technical details or help with setup.

---

**Tech Stack**: SvelteKit, Appwrite, Node.js, MariaDB, Redis, Docker, Traefik  
**License**: AGPL-3.0  
**Status**: Production-ready, actively maintained

#webdev #opensource #monitoring #selfhosted #svelte #nodejs #docker