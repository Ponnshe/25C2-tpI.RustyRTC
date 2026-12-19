# RustyRTC

A WebRTC-style real-time communication stack written from scratch in Rust: peer-to-peer video and audio calls and file transfer, with its own signaling server and a desktop app.

Built by a team of four for *Taller de Programación I* at FIUBA (University of Buenos Aires), second semester of 2025.

![Video call between two RustyRTC clients](docs/images/call.png)

## Highlights

- **Built from the protocols up:** SDP offer/answer, ICE with STUN, DTLS handshake, SRTP encryption, and RTP/RTCP with sender and receiver reports, NACK and PLI.
- **Adaptive video:** a congestion controller reads RTCP feedback and reconfigures the H.264 encoder bitrate during the call.
- **Multithreaded media pipeline:** camera capture, encoding, packetization, depacketization and decoding run in separate workers connected by channels.
- **Audio** capture and playback alongside video.
- **File transfer** between peers over SCTP, with dedicated reader and writer workers and burst sending.
- **Secure signaling server** over TLS, with user accounts, presence and call sessions.
- **Desktop app** built with egui/eframe that renders YUV frames on the GPU with wgpu.
- **Quality gates:** CI builds, runs the tests and runs Clippy with warnings as errors, and `unwrap()` is denied by lint.

## Architecture

```mermaid
flowchart LR
    subgraph Client[Desktop client]
        UI[App / GUI<br/>egui + wgpu] --> Engine[Core engine]
        Engine --> Media[Media agent<br/>camera, audio, H.264]
        Media --> RTP[Media transport<br/>RTP/RTCP sessions]
        RTP --> CC[Congestion controller]
        CC -. target bitrate .-> Media
        Engine --> Files[File handler<br/>SCTP]
        RTP --> Secure[Secure transport<br/>DTLS, SRTP, ICE]
        Files --> Secure
    end
    Engine <-- TLS --> Sig[Signaling server<br/>auth, presence, sessions]
    Secure <-- UDP --> Peer[Remote peer]
```

| Module | Responsibility |
| --- | --- |
| `sdp` | Parse and build session descriptions (offers and answers) |
| `ice` | Candidate gathering, STUN, connectivity checks and pairing |
| `dtls`, `srtp` | Handshake, key derivation and encrypted media |
| `rtp`, `rtcp`, `rtp_session` | Packets, reports and per-stream send/receive sessions |
| `media_agent` | Camera, audio, H.264 encoder and decoder workers |
| `media_transport` | Event loops that move media between the agent and the network |
| `congestion_controller` | Bandwidth estimation from RTCP and bitrate control |
| `sctp`, `file_handler` | Reliable file transfer between peers |
| `signaling`, `signaling_client` | TLS signaling server and its client |
| `app` | Desktop GUI and GPU video renderer |

## Getting started

### Prerequisites

- Rust (stable, edition 2024), from [rustup.rs](https://rustup.rs)
- OpenSSL development packages (DTLS/SRTP)
- OpenCV (camera capture)
- Clang/LLVM (needed by bindgen)

On Debian or Ubuntu:

```bash
sudo apt-get install -y libssl-dev libopencv-dev llvm-dev libclang-dev clang
```

### Build

```bash
git clone https://github.com/Ponnshe/25C2-tpI.RustyRTC.git
cd 25C2-tpI.RustyRTC
cargo build --release
```

### Certificates

The repository ships only public certificates. Generate your own key pairs before running:

```bash
# DTLS certificate for media
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout certs/dtls/key.pem -out certs/dtls/cert.pem -subj "/CN=rustyrtc"

# Signaling server certificate (its name must match tls_domain, default signal.internal)
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout certs/signaling/key.pem -out certs/signaling/cert.pem \
  -subj "/CN=signal.internal" -addext "subjectAltName=DNS:signal.internal"
```

### Configure

Copy the default configs and set the addresses for your network:

```bash
cp server_default.conf server_roomrtc.conf   # set [Signaling] listen_address
cp client_default.conf client_roomrtc.conf   # set [Signaling] server_address
```

The client config also sets the frame rate, bitrate range, keyframe interval, camera, STUN server and file storage path.

### Run

```bash
# 1. Start the signaling server
cargo run --release --bin signaling_server

# 2. Start a client on each machine (or pass a config path as the first argument)
cargo run --release --bin rustyrtc
```

Sign in on both clients and start a call. For more detailed logs, build with `--features log-debug` or `--features log-trace`.

## Tests

```bash
cargo test --all-features
```

The project has more than 200 unit and integration tests, and CI runs them on every push to `main`.

## Team

Tom Pinargote ([@tompivel](https://github.com/tompivel)), Nervo Olalla ([@Ponnshe](https://github.com/Ponnshe)), Alexander Villa and Nicolas Cazal ([@NicoCoronelCaz](https://github.com/NicoCoronelCaz)).

### My part (Nervo Olalla)

- RTP/RTCP session layer, sender reports and RTCP packet types
- Camera capture, H.264 decoding and the local and remote video views
- Adaptive bitrate driven by RTCP feedback, with live encoder reconfiguration
- Multithreaded media transport: packetizer, depacketizer, encoder and decoder workers
- Peer-to-peer file transfer over SCTP, including throughput tuning
- SDP data structures and their tests
- Configuration module and CI pipeline

## Documentation

The final project report (in Spanish) is in [`Informe Final Room RTC 2025.pdf`](Informe%20Final%20Room%20RTC%202025.pdf), and the midterm report is in `docs/`.

## License

MIT
