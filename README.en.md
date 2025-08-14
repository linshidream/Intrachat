<p align="center">
  <img src="static/logo.png" width="400">
</p>


### 📦 Project Introduction

IntraChat is an open-source, self-hostable enterprise-grade instant messaging (IM) system, designed to rival the internal communication architecture of WeChat and DingTalk. The IM server is built on **Spring WebFlux + Netty** and features the following:

- Supports **WebSocket / TCP** dual-channel communication
- Custom **TLV protocol**, with length-frame decoding (handling packet fragmentation and sticking)
- Supports **one-on-one chat / group chat**, with online forwarding + offline message mechanisms
- Supports **HTTP message sending and WS online push isolation architecture**
- Built-in **multi-device support** (a single user can connect multiple clients)
- Supports **distributed cluster routing and node forwarding** (protocol layer extensible to HTTP + MQ dual protocols)
- Built-in routing management, user status registration, node registration, and forwarding mechanism

------

### 🧠 Technology Stack

**Language & Framework**: Java 8, Spring WebFlux, Netty

**Protocol Support**: HTTP, WebSocket, Custom TCP (TLV protocol)

**Database**: MySQL, MongoDB, Elasticsearch

**Cache & Registry**: Redis

**Message Middleware**: RocketMQ

**Object Storage**: MinIO

------

### 🏗️ Communication Protocol (TLV Structure)

```text
| Magic Code | MsgType | BodyLength | MessageBody        |
| 2 bytes    | 1 byte  | 4 bytes    | variable length    |
```

------

### 🚀 Startup Instructions

```bash
# Build and start the SpringBoot project (includes embedded Netty Server)
./mvn clean package
java -jar target/intrachat-0.0.1-SNAPSHOT.jar
```

------

### ✅ Roadmap

- Offline message storage / self-destructing messages
- File messages (images / videos)
- Add MQ-based message distribution (Kafka / RocketMQ)
- Distributed load balancing and disaster recovery
- Web frontend chat panel (React / Vue)

------

### 💬 Community Support & Contribution

Welcome to use, star, create issues, or submit PRs!
 Future plans include:

- **Cloud-based history synchronization** (seamless cross-device message syncing, supports timeline search and pagination)
- **End-to-end encrypted private chat mode** (inspired by Telegram Secret Chat; messages are only decrypted on the sender and receiver devices, not stored on the server)

------

### 📄 License

This project is released under the **Apache License 2.0** [LICENSE](https://chatgpt.com/c/LICENSE)

------

### 🧙‍♂️ Developer

> Lin Shimeng 👨‍💻

GitHub / Xiaohongshu / WeChat Official Account: **@林是梦**

**A public tech community will be opened in the future...**

------

### 📜 Disclaimer

- Any direct or indirect consequences arising from the use of this project are the sole responsibility of the user, and the project authors and contributors are not liable.
- Before deploying or using this project, please ensure that running and using such software is permitted in your region and that you comply with relevant regulatory and filing requirements.
- If you do not agree with any of the above terms, please refrain from using this project.