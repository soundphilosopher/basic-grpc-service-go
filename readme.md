# 🚀 Basic gRPC Service

[![Go Version](https://img.shields.io/github/go-mod/go-version/soundphilosopher/basic-grpc-service-go)](https://golang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Go Report Card](https://goreportcard.com/badge/github.com/soundphilosopher/basic-grpc-service-go)](https://goreportcard.com/report/github.com/soundphilosopher/basic-grpc-service-go)
[![ConnectRPC](https://img.shields.io/badge/ConnectRPC-v1.21.1-blue.svg)](https://connectrpc.com/)
[![HTTP/3](https://img.shields.io/badge/HTTP%2F3-supported-green.svg)](https://tools.ietf.org/html/rfc9114)

A modern, high-performance gRPC service built with Go, featuring ConnectRPC, dual HTTP/2 and HTTP/3 support, and comprehensive observability.

## ✨ Features

- **Modern gRPC**: Built with [ConnectRPC](https://connectrpc.com/) for better developer experience
- **Dual Protocol Support**: HTTP/2 and HTTP/3 on the same port
- **CloudEvents Integration**: All responses wrapped in CloudEvents for better event-driven architecture
- **TLS Security**: Local development certificates with mkcert
- **Health Checks**: Built-in gRPC health checking
- **Service Reflection**: Automatic service discovery and introspection
- **Streaming Support**: Bidirectional streaming capabilities
- **Background Processing**: Asynchronous task processing with state management
- **Fan-out/Fan-in Pattern**: Demonstrates concurrent service calls and response aggregation
- **Configurable Address**: Command-line flag support for server address configuration

## 🛠️ Tech Stack

- **Language**: Go 1.26+
- **RPC Framework**: ConnectRPC
- **Protocol Buffers**: buf CLI for code generation
- **TLS**: mkcert for local certificate management
- **HTTP/3**: QUIC protocol support
- **State Management**: Custom in-memory state manager
- **Observability**: Structured logging and health monitoring

## 📋 Prerequisites

The recommended way is [mise](https://mise.jdx.dev/), which installs the pinned toolchain from `mise.toml` (Go, buf, mkcert, grpcurl) and provides tasks for all common workflows.

Without mise, make sure you have:

- Go 1.26 or later (`go.mod` pins a patched toolchain, which the `go` command downloads automatically with the default `GOTOOLCHAIN=auto`)
- [buf CLI](https://buf.build/docs/installation)
- [mkcert](https://github.com/FiloSottile/mkcert) for local TLS certificates
- [grpcurl](https://github.com/fullstorydev/grpcurl) (optional) for testing

## 🚀 Quick Start

### With mise

```bash
git clone https://github.com/soundphilosopher/basic-grpc-service-go
cd basic-grpc-service-go
mise trust          # allow mise to load the project's mise.toml
mise run setup      # install tools, create certs, generate code, download modules
mise run run        # start the server on 127.0.0.1:8443
```

In a second terminal:

```bash
mise run hello      # call BasicService/Hello via grpcurl
```

> `mise run setup` calls `mkcert -install` on first run, which adds a local CA to your system trust store and may ask for your password.

#### Available Tasks

| Task | Description |
|------|-------------|
| `setup` | Full project setup: tools, certificates, generated code, Go modules |
| `certs` | Create the local CA and TLS certificates (skipped if they already exist) |
| `generate` | Generate Go code from protobuf definitions (`buf generate --clean`) |
| `run` | Run the server (address from `SERVER_ADDR`, default `127.0.0.1:8443`) |
| `build` | Build the `grpc-server` binary |
| `test` | Run Go tests |
| `lint` | `buf lint` and `go vet` |
| `fmt` | `buf format -w` and `go fmt` |
| `deps` | Update and verify Go dependencies |
| `vulncheck` | Check for known vulnerabilities with govulncheck |
| `list` | List services via gRPC reflection |
| `health` | Query the gRPC health endpoint |
| `hello` | Call `BasicService/Hello` |

Run `mise tasks` to see this list in your terminal. To use a different address, override the variable: `SERVER_ADDR=127.0.0.1:9000 mise run run`.

### Manual Setup

#### 1. Clone

```bash
git clone https://github.com/soundphilosopher/basic-grpc-service-go
cd basic-grpc-service-go
```

#### 2. Generate TLS Certificates

```bash
# Install mkcert (if not already installed)
# On macOS: brew install mkcert
# On Linux: see mkcert installation docs

# Create local CA
mkcert -install

# Generate certificates for localhost
mkdir -p certs
mkcert -key-file certs/local.key -cert-file certs/local.crt localhost 127.0.0.1 0.0.0.0 ::1
```

#### 3. Generate Protocol Buffer Code

```bash
buf generate
```

#### 4. Install Dependencies

```bash
go mod tidy
```

#### 5. Run the Service

```bash
# Run with default address (127.0.0.1:8443)
go run main.go

# Run with custom address
go run main.go -server-addr "0.0.0.0:9090"
```

The service will start with both HTTP/2 and HTTP/3 support.

#### 6. Test the Service

```bash
curl --http2 -X POST https://localhost:8443/basic.v1.BasicService/Hello \
  -H "Content-Type: application/json" \
  -d '{"message":"World"}'

# or with grpcurl (uses server reflection)
grpcurl -d '{"message":"World"}' localhost:8443 basic.v1.BasicService/Hello
```

## ⚙️ Configuration

### Command Line Flags

- **`-server-addr`**: Server bind address (default: `127.0.0.1:8443`)

```bash
# Examples
./grpc-server -server-addr "0.0.0.0:8080"    # Bind to all interfaces on port 8080
./grpc-server -server-addr "localhost:9443"   # Bind to localhost on port 9443
./grpc-server -h                               # Show help with available flags
```

## 🏗️ Project Structure

```text
├── certs/              # TLS certificates
├── examples/           # Usage examples and demos
├── internal/           # Private application code
│   ├── talk/          # Conversation logic
│   └── utils/         # Utility functions
├── proto/             # Protocol buffer definitions
│   ├── basic/         # Service definitions
│   └── io/            # CloudEvents definitions
├── sdk/               # Generated gRPC code
├── buf.gen.yaml       # Buf code generation config
├── buf.yaml           # Buf project config
├── go.mod             # Go dependencies
├── main.go            # Application entry point
└── mise.toml          # Toolchain versions and tasks
```

## 🔧 Development

Each command below has a mise task equivalent (`mise run build`, `generate`, `deps`, `vulncheck`, `fmt`, `lint`); see [Available Tasks](#available-tasks).

### Build

```bash
go build -o grpc-server .
```

### Regenerate Protocol Buffers

```bash
buf generate --clean
```

### Update Dependencies

```bash
go get -u ./...
go mod tidy
go mod verify
```

### Check for Vulnerabilities

```bash
go run golang.org/x/vuln/cmd/govulncheck@latest ./...
```

### Format and Lint

```bash
go fmt ./...
go vet ./...
```

## 🚦 Health Monitoring

The service includes comprehensive health checking:

- **Health Check Endpoint**: Standard gRPC health checking
- **Service Reflection**: Automatic API documentation
- **TLS Status**: Secure connections monitoring
- **State Management**: Background task status tracking

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.

## 🆘 Troubleshooting

### Certificate Issues

If you encounter TLS certificate errors:

```bash
# Regenerate certificates
rm -rf certs/
mkdir certs
mkcert -key-file certs/local.key -cert-file certs/local.crt localhost 127.0.0.1 0.0.0.0 ::1
```

### Port Configuration

Change the server address using the command-line flag:

```bash
go run main.go -server-addr "127.0.0.1:9000"
```

### Protocol Buffer Generation Fails

Ensure buf CLI is properly installed and run:

```bash
buf dep update
buf generate
```

## 🔗 Useful Links

- [ConnectRPC Documentation](https://connectrpc.com/docs/)
- [Protocol Buffers Guide](https://protobuf.dev/)
- [buf CLI Reference](https://buf.build/docs/)
- [gRPC Health Checking](https://github.com/grpc/grpc/blob/master/doc/health-checking.md)
- [HTTP/3 Specification](https://tools.ietf.org/html/rfc9114)

---

**Built with ❤️ and Go**
