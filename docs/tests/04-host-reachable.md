# 04-host-reachable

Verifies that the agent CAN reach the gateway service ports on the bridge IP.
This is the **positive** test: it confirms the proxy port stays reachable from
inside agent containers.

## What it does

1. A simple HTTP server (socat) runs on `$BRIDGE_IP:8080` (10.99.0.1:8080),
   standing in for the HTTP proxy on its default port.
2. From inside the agent namespace, `curl` fetches `http://10.99.0.1:8080/`.
3. If the request succeeds and returns the expected body, the test passes.
   If it fails, the test fails.

## Why this is correct behavior

Traffic from the agent to the bridge's own IP (10.99.0.1) is LOCAL delivery,
so the kernel routes it through the INPUT hook rather than FORWARD. outcalld's
`input_from_agents` chain accepts only the DNS listener and the proxy port on
the gateway from the bridge and drops every other IPv4 and IPv6 packet, so
port 8080 is reachable because it is the proxy port, not because local
delivery is unfiltered. Any other port on the gateway is blocked.

The agent API is not a network service: `agent.sock` is a Unix socket
bind-mounted into managed containers.

## How to run

```bash
make test-e2e    # runs all tests including this one
```

## Network path

```
agent1 namespace (10.99.0.2)
  → TCP to 10.99.0.1:8080
  → outcall0 bridge (local address)
  → input_from_agents chain   ← proxy port accepted, delivered locally
  → socat HTTP server responds
```

## Script

`scripts/e2e/tests/04-host-reachable.sh`
